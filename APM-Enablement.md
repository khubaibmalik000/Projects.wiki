# APM Enablement — GCP App Engine (Datadog dd-trace)

**Client: First Dollar. Ticket: HORIZON-11017.**

End-to-end application performance monitoring rolled out from zero for four production Node.js services (API, Consumer, Manager, Admin) on GCP App Engine Flex. Before this work the only visibility was Sentry error logs — no trace IDs, no spans, no latency percentiles, no way to tell which downstream call or DB query was actually slow. This page walks through the actual mechanism (not just the outcome) and the constraint that shaped every decision: **App Engine Flex does not support sidecar containers**, which rules out the standard Datadog Agent deployment pattern.

## The three options that were actually on the table

| Option | Approach | Verdict |
|---|---|---|
| A | Datadog `dd-trace` in agentless mode | Chosen |
| B | OpenTelemetry → Datadog via OTLP | Considered — more portable, more setup, no org-wide standardization decision made yet |
| C | GCP Cloud Trace | Eliminated — diverges from the org's Datadog-first observability strategy |

The deciding factors for A over B were concrete, not aesthetic: the org already had a provisioned Datadog API key and live Postgres monitoring, and `dd-trace` auto-instruments Express routes, GraphQL resolvers, the Postgres client, and outbound HTTP (Plaid, Stripe, Twilio) with a single call. OTel would be the right call *if* the org standardizes on OTel end-to-end across metrics and traces — that decision hadn't been made, so adopting it here would have meant running two observability paradigms in parallel for no immediate benefit.

## How the actual init works — `src/tracing.ts`

```typescript
import tracer from 'dd-trace';

tracer.init({
  logInjection: true, // stitches trace_id/span_id into log lines automatically
});

export default tracer;
```

Two details here matter more than they look:

- **Import order is load-bearing.** The comment in the file is explicit about why: `dd-trace` has to be the *first* import in each service's entry point, before Express or GraphQL initialize. `dd-trace` works by monkey-patching the modules it instruments (Express's router, the `pg` driver, `http`) at `require()` time. If those modules are already loaded and bound elsewhere before `tracer.init()` runs, their internals are already captured by other references and can't be retroactively wrapped — so instrumentation silently fails on some paths instead of throwing an error. This is why `package.json`'s start script is `node -r ./dist/tracing.js dist/index.js`: `-r` (require) forces the tracing module to load before Node even reaches the app's own entry point, rather than trusting a source-level `import` ordering that a bundler or transpiler could reorder.
- **`logInjection: true`** isn't cosmetic — it's what makes a Datadog log line and a Datadog trace clickable into each other. Without it you have two separate, unlinked observability surfaces (logs and traces) that both exist but can't be correlated during an incident.

## Config layering: identifiers vs. secrets

`config/app.admin.dev.yaml` and `config/app.admin.prod.yaml` are structurally identical except for `DD_ENV`:

```yaml
runtime: nodejs24
env: flex

env_variables:
  DD_SERVICE: fd-backend-admin
  DD_ENV: dev            # prod.yaml: DD_ENV: prod
  DD_VERSION: "{{ GIT_SHA }}"
  DD_SITE: datadoghq.com
  DD_TRACE_ENABLED: "true"
  DD_LOGS_INJECTION: "true"

# DD_API_KEY is intentionally absent from every checked-in config file.
```

`DD_API_KEY` never appears in either file — that's not an oversight, it's the pattern. Secrets live in GCP Secret Manager and are appended to `app.yaml` at deploy time by CI, scoped per environment. `ci/deploy.yml` shows the mechanism directly:

```yaml
- name: Inject Datadog API key
  run: echo "  DD_API_KEY: ${{ secrets.DATADOG_API_KEY }}" >> apps/admin/app.prod.yaml

- name: Deploy to App Engine Flex
  run: gcloud app deploy apps/admin/app.prod.yaml --quiet
```

This means the checked-in config is safe to read, diff, and review in a PR — the only thing injected out-of-band is the one value that must never be. It follows the org's existing convention (the README notes this mirrors the pattern already used for Postgres monitoring credentials), so there was no new secrets-handling model to design or get reviewed — just reuse of one that had already been vetted.

## Monitors and dashboards are code, not click-ops

`datadog/monitors.json` defines three alerts per service, all using the same underlying `trace.express.request.*` metrics that `dd-trace` emits automatically:

- **p95 latency** — `avg(last_10m):p95:trace.express.request.duration{service:fd-backend-admin,env:prod} > 1.5`, warning at 1.0s, critical at 1.5s, `renotify_interval: 30` so an unresolved incident keeps paging rather than going silent after the first alert.
- **Error rate spike** — a ratio metric (`errors.as_count() / hits.as_count() > 0.05`) rather than a raw error count, so the threshold means the same thing regardless of traffic volume.
- **Throughput anomaly** — `anomalies(...) >= 1` using Datadog's basic anomaly-detection algorithm over a 4-hour window, catching silent traffic drops (a symptom of upstream failures) that a static threshold wouldn't.

`datadog/dashboards.json` wires the same metrics into a per-service dashboard — p95/p99 latency, error rate, and throughput timeseries, plus a `servicemap` widget scoped to `env:prod` that renders the live cross-service dependency graph `dd-trace` derives from span parent/child relationships.

Both files are deployed via the same PR-based CI pattern used for the code itself — a monitor threshold change is a diffable, reviewable pull request, not a change made silently in the Datadog UI that nobody can trace back to a decision.

## Rollout order and why it's sequenced this way

| Stage | Service | Why |
|---|---|---|
| Pilot | Admin (~184K req/mo, lowest traffic) | Lowest blast radius to validate traces/spans/metrics land correctly before scaling up |
| Roll out | Consumer → Manager → API | Increasing order of traffic and complexity |
| Monitor | All 4 services, 7 environments | Dashboards + alerting live everywhere |

The logic is the same principle used elsewhere in this portfolio (see the nginx pilot in the Chef→Ansible migration): validate the full pipeline — init → traces → dashboard → alert — against the service where a mistake costs the least, before repeating the same steps against higher-traffic services where a misconfigured tracer or a noisy alert would actually page someone unnecessarily.

## Gotchas worth knowing if you're doing this yourself

- **Sidecar-free agentless mode is a constraint, not a preference.** If App Engine Flex ever adds sidecar support, or if the workload moves to GKE/Cloud Run, the standard Datadog Agent pattern becomes viable again and might be worth revisiting — this design is specifically shaped around the current platform's limitation, not a universal best practice.
- **Import-order bugs in Node tracing are silent, not loud.** If `dd-trace` loads after Express, you don't get an error — you get partial instrumentation that looks like it's working (some spans show up) while missing exactly the ones you'd need to debug the incident you're using it for. The `-r` flag in `package.json`'s start script exists specifically to make this failure mode structurally impossible rather than relying on developers remembering an import-order rule.
- **`DD_VERSION: "{{ GIT_SHA }}"` is a templated placeholder**, not literal YAML — the real deploy pipeline substitutes the actual commit SHA at deploy time so that a regression can be attributed to the exact commit that introduced it, directly from the trace metadata.

## How to run/adapt this

1. Add `dd-trace` as a dependency and create a `tracing.ts` entry module that calls `tracer.init({ logInjection: true })` — nothing else needs to run before it.
2. Point your process's start script at the tracing module with `node -r`, so instrumentation happens before your framework initializes: `"start": "node -r ./dist/tracing.js dist/index.js"`.
3. Set `DD_SERVICE`, `DD_ENV`, `DD_VERSION`, `DD_SITE`, `DD_TRACE_ENABLED`, `DD_LOGS_INJECTION` as non-secret env vars in your deploy config.
4. Inject `DD_API_KEY` at deploy time from your secret store — never commit it.
5. Define monitors/dashboards as JSON and deploy them from CI (`datadog/monitors.json`, `datadog/dashboards.json` are ready-to-adapt templates).
6. Pilot on your lowest-traffic service first; only widen the rollout once traces, dashboards, and alerts are confirmed working end to end.

## Repo layout

| File | Purpose |
|---|---|
| `src/tracing.ts` | The `dd-trace` init module, imported first in each service's entry point |
| `config/app.admin.dev.yaml`, `config/app.admin.prod.yaml` | Per-environment App Engine config — non-secret Datadog identifiers only |
| `ci/deploy.yml` | Illustrative GitHub Actions deploy workflow showing secret injection at deploy time |
| `datadog/monitors.json` | Monitors-as-code: p95 latency, error rate, throughput-anomaly alerts |
| `datadog/dashboards.json` | Dashboard-as-code: latency, error rate, throughput, and service map widgets |
| `package.json` | Dependency + start-script fragment showing how the tracer is loaded before the app |

Config values, service names, and monitor thresholds are illustrative examples reflecting the real production pattern, not a copy of the client's proprietary source.

## Stack

Node.js on GCP App Engine Flex · Express + GraphQL · Datadog `dd-trace` v5 (agentless) · Datadog APM (US1) · GCP Secret Manager · GitHub Actions

---
[[Home]]
