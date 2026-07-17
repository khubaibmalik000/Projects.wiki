# k3d Observability Stack

A full self-hosted observability stack — Prometheus (metrics), Loki + Promtail (logs), Grafana (dashboards), Node Exporter (host metrics) — deployed to a local [k3d](https://k3d.io/) (k3s-in-Docker) cluster. The purpose is explicitly stated in the README: this is a **sandbox** for designing and testing Grafana dashboards against realistic, synthetic log/metric data before pointing the same manifests at a real cluster — the manifests are meant to be portable, not local-only toys.

## Cluster topology and why it's sized this way

`k3d-cluster-config.yaml`:

```yaml
apiVersion: k3d.io/v1alpha5
kind: Simple
servers: 2
agents: 5
ports:
  - port: 30090:9090    # Prometheus
  - port: 3000:3000     # Grafana
  - port: 3100:3100     # Loki
```

Two server nodes and five agents is a deliberately larger-than-minimal topology for a local sandbox — a single-server k3d cluster would work for basic testing, but this shape more closely resembles a real multi-node cluster, which matters for a stack whose whole purpose is validating DaemonSet behavior (Node Exporter and Promtail both run per-node) and dashboards before they hit production nodes.

## Deployment order and the dependency chain

```bash
k3d cluster create --config k3d-cluster-config.yaml

kubectl apply -f node-exporter-daemonset.yaml
kubectl apply -f prometheus.yaml
kubectl apply -f loki.yaml
kubectl apply -f promtail.yaml
kubectl apply -f grafana.yaml

kubectl apply -f test-workload.yaml
```

This order isn't arbitrary — it mirrors the actual data-flow dependency graph:

```
node-exporter (host metrics)  ─┐
                                ├─→ prometheus (scrapes both) ─┐
loki (log storage)  ──→ promtail (ships logs to loki) ─────────┤
                                                                 ├─→ grafana (queries both as data sources)
                                                                 │
                                            test-workload ───────┘  (generates the logs promtail ships)
```

Grafana is deployed last because it's the consumer of both Prometheus and Loki as data sources — deploying it earlier wouldn't break anything (Kubernetes Services resolve regardless of deploy order once DNS is up), but the sequence documents the logical dependency for a human reading the runbook.

## Prometheus: scraping with basic auth to Node Exporter

`prometheus.yaml` scrapes Node Exporter targets through file-based service discovery rather than static targets, and requires basic auth to reach them:

```yaml
scrape_configs:
  - job_name: 'node-exporter-production'
    file_sd_configs:
      - files:
          - /home/KHU/production.json
    basic_auth:
      username: admin
      password_file: /etc/prometheus/secrets/node-exporter-password
```

The credential is mounted from a `Secret` (`node-exporter-password`) rather than embedded in the ConfigMap, and referenced via `password_file` rather than an inline `password` — this keeps the credential itself out of the scrape config text, even though both ultimately land in the pod's filesystem. `file_sd_configs` (rather than a hardcoded `static_configs` target list) means target lists can be updated by dropping a new JSON file into that path without restarting or reconfiguring Prometheus — a common pattern for environments where the fleet of scrape targets changes independent of the Prometheus config itself.

## Loki: filesystem storage, not a distributed backend

`loki.yaml` runs Loki as a single replica with `boltdb-shipper` + local filesystem storage — appropriate for a sandbox, not what you'd run in production at scale (which would typically use object storage like S3/GCS for chunks). Two details worth understanding:

- **`replication_factor: 1` with an in-memory ring** (`kvstore: { store: inmemory }`) means this Loki instance has no redundancy and loses its ring state on restart — fine for a single-replica sandbox deployment, a real blocker if you tried to scale this to multiple Loki replicas as-is.
- **An init container fixes ownership before Loki starts**: `initContainers` runs as root (`runAsUser: 0`) specifically to `chown -R 10001:10001 /loki`, then the main Loki container runs as the unprivileged `10001` (`securityContext.runAsUser: 10001` at the pod level). This two-step dance exists because the PVC-backed volume needs to be writable by the non-root user Loki actually runs as, but a fresh PVC mount is typically owned by root — a common Kubernetes pattern for services that refuse to run as root but need write access to a persistent volume.

## Promtail: label-based filtering with a pipeline stage

`promtail.yaml`'s scrape config includes a pipeline stage that actively drops logs from two of the five synthetic containers:

```yaml
pipeline_stages:
  - match:
      selector: '{job="dummy-app"}'
      stages:
        - drop:
            expression: 'Container: (app2|app3)'
  - regex:
       expression: 'Pod: (?P<pod>[\w-]+) Container: (?P<container>[\w-]+)'
  - labels:
        pod:
        container:
```

This demonstrates a real Promtail capability that matters at scale: filtering *before* ingestion into Loki, not after. Dropping noisy/uninteresting log streams (`app2`, `app3`) at the Promtail level means Loki never stores them, which is the cheaper place to filter than querying them out later. The `regex` + `labels` stages then extract `pod` and `container` as first-class Loki labels from the log line text itself, making them queryable/filterable in Grafana instead of being buried in unstructured log text.

Promtail also runs with `hostPath` access to `/var/log/pods` and `allowPrivilegeEscalation: true` as root — this is the standard, necessary privilege level for a log-shipping DaemonSet that needs to read every pod's log files on the host filesystem, not a config oversight.

## The synthetic workload: purpose-built to exercise the pipeline

`test-workload.yaml` deploys `dummy-apps`, a five-container pod where each container writes structured `[INFO]`/`[ERROR]` lines to stdout. Two of the five containers (`app1`, `app4`) are scripted to flip from `[INFO]` to `[ERROR]` after a 180-second elapsed-time threshold:

```sh
if [ $elapsed -ge 180 ]; then
  echo "[ERROR] Pod: $HOSTNAME Container: app1 Count: $i Time: $(date) - Simulated error after 3 min"
else
  echo "[INFO] Pod: $HOSTNAME Container: app1 Count: $i Time: $(date) - Processing request"
fi
```

This isn't incidental — it's what makes the whole stack testable end-to-end without waiting for a real production error. `dashboards/loki-logs-dashboard.json`'s "Error Alerts" and "Error Logs" panels query specifically for `Container: (app1|app4)` errors, meaning the synthetic workload and the dashboard were built together: the workload exists to produce exactly the log pattern the dashboard is designed to surface, so you can verify the whole path (container stdout → Promtail → Loki → Grafana panel) actually works before trusting it against real application logs.

## The dashboard as a working example, not a finished product

`dashboards/loki-logs-dashboard.json` includes a "Panel Title" gauge panel that was clearly never renamed (`"title": "Panel Title"`), and its LogQL queries reference a specific, non-portable Loki datasource UID (`a8c588fc-5280-4573-8b0b-7ce46c92d80d`) instead of exclusively using the `${LokiDS}` template variable it also defines. Worth flagging plainly rather than glossing over: this dashboard is a working example carried over from active iteration, not a polished, ready-to-import artifact — re-point the datasource UID and rename the placeholder panel before treating it as a template for your own dashboards.

## Gotchas

- **All passwords are `CHANGE_ME_PASSWORD` placeholders** — Grafana admin, Node Exporter basic auth. None of this is safe to deploy beyond a local sandbox without setting real values via `Secret`/env vars first.
- **`auth_enabled: true` in Loki's config** means every push/query needs a tenant ID — Promtail's config sets `tenant_id: promtail` to satisfy this; if you add another log shipper later, it needs a matching tenant configuration or its pushes will be rejected.
- **PersistentVolume uses `hostPath`** (`/mnt/grafana-data` on the host) — this ties Grafana's dashboard storage to a specific node in a multi-node k3d cluster; if the Grafana pod gets rescheduled to a different node, it won't see the same data unless the hostPath is actually shared/available on every node.

## How to run this

```bash
k3d cluster create --config k3d-cluster-config.yaml
kubectl apply -f node-exporter-daemonset.yaml
kubectl apply -f prometheus.yaml
kubectl apply -f loki.yaml
kubectl apply -f promtail.yaml
kubectl apply -f grafana.yaml
kubectl apply -f test-workload.yaml
```

Then open Grafana at `http://localhost:3000`, add Prometheus (`http://prometheus.prometheus:9090`) and Loki (`http://loki.loki:3100`) as data sources, and import the dashboard from `dashboards/`.

## Requirements

Docker · [k3d](https://k3d.io/) · `kubectl`

---
[[Home]]
