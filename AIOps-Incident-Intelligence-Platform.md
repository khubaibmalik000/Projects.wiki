# AIOps Incident Intelligence Platform

A real, tested implementation of the core AIOps loop — **detect →
correlate → rank root cause → remediate** — over streaming metric and log
telemetry. No managed ML platform, no vendor agent: plain Python
(FastAPI + SQLAlchemy + scikit-learn), 53 tests across the server and a
standalone node agent, Docker Compose, and Kubernetes manifests. This page
goes deeper than the
[project README](https://github.com/khubaibmalik000/Projects/tree/main/aiops-incident-intelligence-platform)
into why each algorithm is built the way it is, and a couple of gotchas
that only showed up once real (synthetic but realistic) data was run
through it.

## The shape of the problem

A single root-cause failure fans out into independent alerts: a metric
crosses a threshold on the failing service, error logs spike there and on
every downstream caller, and downstream metrics degrade a few seconds
later as the failure propagates. Without correlation that's five-plus
pages for one incident. This platform ingests raw telemetry, detects
anomalies in it, and correlates related anomalies — by time proximity
*and* a real service dependency graph — into one incident with a ranked
probable root cause, before a human looks at it.

## Detection: two detectors, on purpose

**EWMA/z-score** (`aiops.anomaly.statistical.EwmaZScoreDetector`) tracks
each `entity:metric` series independently: a Welford warmup phase builds
a stable mean/variance from the first N samples, then steady state scores
each new value against the *current* baseline before updating it —
scoring after updating would let a spike absorb itself into its own
baseline. Anomalous points update the baseline with a damped alpha
(`alpha * anomalous_update_damping`) so a sustained spike doesn't drag the
mean up and make the detector stop flagging its own ongoing anomaly a few
samples later.

**The alpha default is not the EWMA-textbook value, and there's a real
reason why.** The first pass at this used `alpha=0.3` (a common
control-chart default) and a stable-series test asserting zero
anomalies over 200 samples of plain Gaussian noise. The test failed —
repeatably, not flakily — with **16 anomalies including a critical** out
of 300 samples of pure noise. The cause: at alpha=0.3 the EWMA variance
estimate only has ~5-6 effective samples of memory (`2/alpha - 1`), so
the variance estimate itself is noisy enough that a single large random
deviation temporarily shrinks the tracked variance, making the *next*
ordinary-sized deviation look anomalous — a small self-reinforcing burst
from nothing but chance. Dropping the default to `alpha=0.1` (~19
effective samples) cut that same 300-sample run down to single digits
with no criticals. This is documented in the class docstring, not just
fixed silently — the tradeoff (slower drift adaptation for a much lower
false-positive rate) is a real design decision, not a magic number.

**Isolation Forest** (`aiops.anomaly.ml.IsolationForestDetector`) catches
what per-metric z-scores structurally can't: anomalies visible only
*across* a combination of metrics. Since sklearn's `IsolationForest` has
no online/partial-fit mode, each entity keeps a bounded sliding-window
buffer and the model is refit every `retrain_interval` observations.

The demo scenario for this
(`aiops.generators.scenario.resource_pressure_scenario`) is deliberately
adversarial to the univariate detector: a worker's CPU and queue depth
are normally *anti-correlated* (busier workers drain the queue faster).
In the injected anomaly window both start rising *together* — each value
individually stays inside its historical range the whole time, so no
z-score ever fires, but the joint pattern is off the correlation manifold
the forest learned.

**Gotcha found building this**: an early test tried to detect a giant
single-feature magnitude outlier (`a=1000` against a `~10±1` baseline)
diluted by 1-2 pure-noise feature dimensions, on a ~40-sample training
window, and it was **not reliably flagged** — sometimes predicted as an
inlier outright. Digging into it: sklearn's `IsolationForest` chooses
split thresholds *within the training data's own range at each node*, so
an extreme test point doesn't get an unusually short isolation path the
way naive intuition suggests — it just keeps following the "high value"
branch alongside genuine upper-tail training points, taking a similar
number of splits to isolate as a real tail point would. Noise dimensions
make this worse by diluting how often splits land on the informative
feature. The fix was empirical, not guessed: a debug sweep across sample
sizes and feature counts (see the reasoning trail — this is a case where
"the math looks right, run it and see" beat hand-tracing) showed reliable
detection needs `n_train >= 100` with few/no irrelevant dimensions. The
platform's default `min_samples_to_fit=30` is fine for the correlated
2-feature case; a caller adding more feature dimensions should raise it.

## Log noise reduction: Drain-inspired template mining

`aiops.logs.drain.LogTemplateMiner` implements a simplified version of
the Drain fixed-depth parse-tree algorithm: mask variables (`mask_variables`
replaces UUIDs, IPv4s, hex, and numbers with `<*>`), bucket by
`(token_count, first_token)`, then match against existing cluster
templates by positional token similarity — a match above threshold merges
the line in (diverging positions become `<*>`), no match creates a new
cluster. The pipeline only turns an `error`/`critical` event into a
correlatable signal when it's a *new* template or has occurred `<= 3`
times — the knob that turns "10,000 log lines/sec" into "a handful of
signals."

**Gotcha**: the first number-masking regex used `\b\d+(?:\.\d+)?\b` —
looks reasonable, fails silently on numbers glued directly to a unit
(`"4321ms"`, `"42s"`), which is how almost every real log timing value is
written. `\b` requires a transition between a word char and a non-word
char, and both a digit and a following letter are word characters, so
there's no boundary between `1` and `m` in `4321ms` for the trailing `\b`
to match on — the whole token silently fails to mask. Two lines differing
only by their duration value (`"...after 4321ms"` vs `"...after 892ms"`)
would cluster as different templates instead of the same one, quietly
defeating the entire point of masking. Fixed by replacing the trailing
`\b` with a leading negative lookbehind (`(?<!\w)\d+(?:\.\d+)?`), which
still correctly leaves things like `v1` in `/api/v1/orders` untouched
(the `1` there is preceded by the word character `v`, so the lookbehind
excludes it) while masking numbers followed by letters.

## Correlation and root-cause ranking

`aiops.correlation.engine.CorrelationEngine` merges an incoming signal
into the most recent open incident if it was last updated within
`correlation_window_seconds` (default 120s) *and* the signal's entity is
either already in the incident or within `related_max_hops` (default 2)
of one, per `aiops.correlation.dependency_graph.ServiceDependencyGraph` —
a plain directed graph with bounded-hop BFS. Root cause is ranked as
whichever affected entity is upstream (via the graph) of the most *other*
affected entities, ties broken toward the earliest signal.

**Gotcha**: a test asserted that two signals 500 seconds apart (with a
30-second correlation window) produce two separate *open* incidents.
It failed — but not because correlation was broken. `close_after_seconds`
defaults to 300s, and `ingest()` expires stale incidents *before*
checking correlation candidates, so by the time the second signal arrived
at t=500 the first incident (last seen at t=0, 500s ago) had already
auto-closed. The result was correct (the two signals genuinely don't
correlate) but landed in `closed_incidents` + a fresh `open_incidents`
entry rather than two open incidents — the test's assumption was wrong,
not the code. This is a good example of why "does the test fail" and
"is the code wrong" are different questions worth checking separately
before changing anything.

## Remediation: dry-run by default, no shell strings

`aiops.remediation` maps incident signatures (severity, entity prefix,
description substring) to a named action — `restart_service`,
`scale_deployment`, `clear_cache`, `notify_only` — via a declarative
`RemediationRuleBook`. Actions are plain Python callables registered by
name in an `ActionRegistry`, not shell strings, so there's no
command-injection surface to secure in the first place. Per-rule
cooldowns (keyed by `rule_name + probable_root_cause`) stop one noisy
entity from re-triggering the same action faster than the cooldown, while
other entities remain unaffected. `dry_run=True` is the default at every
layer (`RemediationExecutor`, the `AIOPS_REMEDIATION_DRY_RUN` env var,
the Kubernetes manifest) — flipping it requires an explicit, deliberate
choice, not a config that happens to be unset.

## A thread-safety bug that only showed up under the API, not the engine

The pytest suite passed for every module in isolation, then failed
specifically under `TestClient` requests with `sqlite3.OperationalError:
no such table: incidents` — despite the exact same in-memory-SQLite setup
working fine in a direct pipeline test one file over. The difference:
FastAPI/Starlette runs synchronous path-operation functions in a worker
thread pool. Plain `sqlite:///:memory:` databases are per-*connection*,
and without an explicit `StaticPool`, SQLAlchemy's default pooling for a
memory URL hands out a different connection — and therefore a different,
empty, table-less database — per thread. `aiops.db.make_engine` now
detects the in-memory URL and forces `StaticPool` so every thread shares
the one real connection. Worth knowing if you ever reach for
`sqlite:///:memory:` in your own SQLAlchemy + threaded-framework project.

## Connecting real servers: the node agent

The API only ever accepts data that's pushed to it — it has no scraper
and doesn't discover anything on its own. `agent/` is a standalone
package (`psutil` + stdlib only — no FastAPI/SQLAlchemy/scikit-learn, so
it doesn't drag the whole platform onto an edge node) that runs on a real
server: it collects CPU/memory/disk metrics on an interval, optionally
tails a log file, and forwards both to a running API instance via
`urllib`-based HTTP with linear-backoff retry so a brief network blip or
API restart doesn't kill the agent loop.

It was verified against a genuinely running API instance, not just its
own mocked unit tests: a live `uvicorn` process on one port, the real
`aiops-node-agent` console script pointed at it, and the server's access
log showing a string of real `POST /v1/metrics 200 OK` entries carrying
this sandbox's actual CPU/memory/disk numbers. Zero incidents were raised
in that run, which is the *correct* outcome — the sandbox was idle, so
nothing crossed an anomaly threshold — but "zero incidents" alone doesn't
distinguish "detector correctly saw nothing anomalous" from "the agent's
data never arrived," so the check that mattered was the server's own
request log, not the incidents endpoint.

Wiring multiple agents into one correlated picture just means giving each
one a distinct `AIOPS_AGENT_ENTITY` and having any one of them register
`AIOPS_AGENT_TOPOLOGY_EDGES` matching those names — edges are additive
across agents, and the names have to line up exactly with what the
correlation engine (above) sees, or two genuinely related services won't
get merged into one incident.

## Verifying it end-to-end

`python -m aiops.demo` replays both scenarios above through the real
pipeline (isolated in-memory DB, no server) and prints what came out —
including whether the cascading-failure scenario's root cause was
correctly identified. A live run against `db-primary` →
`orders-api` → `checkout-web` correctly named `db-primary` as the root
cause, with the incident carrying signals from all three services. The
FastAPI service was also exercised directly (health check, topology
registration, a metric spike, incident list/detail) against a running
`uvicorn` instance before this was pushed, not just through the test
suite.

## Requirements

Python 3.11+ · FastAPI · SQLAlchemy 2.x · scikit-learn · SQLite (dev) or
Postgres (Docker Compose / Kubernetes) · Docker + Docker Compose
(optional) · a Kubernetes cluster (optional, for `deploy/k8s/`)

---
[[Home]]
