# Projects Wiki

A collection of DevOps / infrastructure automation projects — backup pipelines, database maintenance tooling, monitoring/observability stacks, CI/CD runbooks, and infrastructure-as-code. Each page below goes deeper than its project README: real code/config walkthroughs, design rationale grounded in what the code actually does, and gotchas visible in the implementation.

Two projects are richer case studies of real production work — **[[APM Enablement|APM-Enablement]]** (Datadog APM rollout for First Dollar) and **[[Chef to Ansible Migration|Chef-to-Ansible-Migration]]** (HPC estate re-platform for Eli Lilly) — and are the deepest pages in this wiki. The rest are smaller, self-contained ops/scripting projects.

## AIOps & Anomaly Detection

| Page | What it covers |
|---|---|
| [[AIOps Incident Intelligence Platform|AIOps-Incident-Intelligence-Platform]] | EWMA/z-score + Isolation Forest anomaly detection, Drain-inspired log template mining, dependency-graph alert correlation with root-cause ranking, and a dry-run-by-default remediation engine — FastAPI + SQLAlchemy/Postgres server plus a standalone node agent for real metric/log collection, 53 tests, Docker Compose, Kubernetes manifests |

## Observability & APM

| Page | What it covers |
|---|---|
| [[APM Enablement|APM-Enablement]] | Datadog `dd-trace` agentless tracing rolled out across 4 production services on GCP App Engine Flex — no sidecar support available |
| [[K3d Observability Stack|K3d-Observability-Stack]] | Prometheus + Grafana + Loki + Promtail + Node Exporter on a local k3d cluster, with a synthetic log-generating workload |
| [[Ansible Node Exporter Installer|Ansible-Node-Exporter-Installer]] | Bulk Node Exporter install with Basic Auth via Ansible `raw` tasks (no Python required on targets) |
| [[Node Exporter Bulk Installer|Node-Exporter-Bulk-Installer]] | The SSH-loop / no-config-management-tool alternative to the Ansible installer |

## Database Operations

| Page | What it covers |
|---|---|
| [[DB Slow Query Monitor|DB-Slow-Query-Monitor]] | Reports slow, stuck, and lock-blocked MySQL/MariaDB queries — diagnosis only, never auto-kills |
| [[Postgres S3 Backup Pipeline|Postgres-S3-Backup-Pipeline]] | WAL archiving + weekly full backups shipped to S3 for point-in-time recovery |
| [[Postgres Master Slave Failover — Docker Lab|Postgres-Master-Slave-Failover-Docker-Lab]] | The original, actually-tested two-container failover lab: promote a streaming standby, then safely rejoin the old primary via `pg_rewind` without split-brain |
| [[Postgres Master Slave Failover — Two-Node|Postgres-Master-Slave-Failover-Two-Node]] | Same runbook adapted to two real/virtual Ubuntu hosts over SSH instead of two containers |
| [[Postgres Master Slave Failover — VPS-Verified|Postgres-Master-Slave-Failover-VPS-Verified]] | The two-node runbook run for real against two Ubuntu VPS hosts — 5 Debian/Ubuntu packaging gaps found and fixed (pg_rewind off PATH, config split from PGDATA, systemd undoing `kill -9`, and more) |
| [[MariaDB Date Based Cleanup|MariaDB-Date-Based-Cleanup]] | Interactive preview-then-confirm script for safely purging old rows |
| [[MySQL Uptime Watchdog|MySQL-Uptime-Watchdog]] | Bash daemon pinging MySQL/MariaDB, Telegram alerts on state transitions only |

## Kubernetes & Scaling

| Page | What it covers |
|---|---|
| [[Transcript Count Autoscaler|Transcript-Count-Autoscaler]] | Custom autoscaler that scales a deployment on a MySQL backlog count instead of CPU/memory |
| [[CICD K8s Deployment Pipeline|CICD-K8s-Deployment-Pipeline]] | Jenkins + GitLab CI pipelines building, scanning, and deploying to Kubernetes via Helm |

## CI/CD

| Page | What it covers |
|---|---|
| [[CICD GitLab Jenkins SonarQube|CICD-GitLab-Jenkins-SonarQube]] | Runbook wiring GitLab → Jenkins webhook triggers, gated by a SonarQube quality gate |
| [[CICD K8s Deployment Pipeline|CICD-K8s-Deployment-Pipeline]] | Ready-to-use Jenkins/GitLab CI pipeline definitions and the Helm chart they deploy |

## Infrastructure as Code

| Page | What it covers |
|---|---|
| [[Terraform AWS EKS Platform|Terraform-AWS-EKS-Platform]] | Modular Terraform provisioning a production-grade AWS EKS platform — VPC/IAM/EKS modules, dev/prod environments, remote state, CI validation |
| [[GCP Disaster Recovery Strategy Guide|GCP-Disaster-Recovery-Strategy-Guide]] | Cloud SQL HA vs. cross-region DR tradeoffs, and a hot-standby DR strategy for a Firebase application stack |

## Config Management

| Page | What it covers |
|---|---|
| [[Chef to Ansible Migration|Chef-to-Ansible-Migration]] | In-progress re-platform of a 186-cookbook HPC estate from Chef to Ansible — reuse-ordered migration tiers, Molecule testing on real EC2 |

## Remote Access

| Page | What it covers |
|---|---|
| [[RustDesk Docker Server|RustDesk-Docker-Server]] | Self-hosted RustDesk remote-desktop server (ID/relay + web admin console) via Docker Compose |

---

Each project also has its own README in the [main repository](https://github.com/khubaibmalik000/Projects) with quick setup/usage details — these wiki pages are for going deeper into how and why each one works.
