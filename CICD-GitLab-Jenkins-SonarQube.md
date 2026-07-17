# CI/CD Pipeline: GitLab + Jenkins + SonarQube

A step-by-step runbook for wiring up a CI/CD pipeline where GitLab triggers Jenkins builds via webhook, and SonarQube gates deployments on code quality — bugs, vulnerabilities, code smells, duplication. Unlike the other CI/CD project in this portfolio ([[CICD-K8s-Deployment-Pipeline]], which ships ready-to-use pipeline definition files), this one is a runbook: the value is in the sequence of integration steps and *why* each one has to happen in that order, since getting GitLab, Jenkins, and SonarQube talking to each other correctly is mostly about credential and webhook plumbing that's easy to get wrong.

## The dependency chain between the three tools

The three systems only work together if configured in a specific order, because each later step depends on infrastructure the earlier step created:

```
Jenkins installed & running
        │
        ▼
SonarQube installed & running  ──┐
        │                        │
        ▼                        │
SonarQube Scanner plugin          │
installed in Jenkins              │
        │                        │
        ▼                        │
SonarQube Server registered      │
in Jenkins (token auth)  ◄───────┘
        │
        ▼
SSH keypair generated on Jenkins,
public key added as GitLab deploy key
        │
        ▼
GitLab Plugin installed in Jenkins,
GitLab connection configured (API token)
        │
        ▼
Jenkins pipeline job created,
pointed at the Jenkinsfile in the repo
        │
        ▼
GitLab webhook configured,
pointed at the Jenkins job URL
        │
        ▼
SonarQube webhook configured,
pointed back at Jenkins (quality gate callback)
        │
        ▼
Quality Gate rules defined and
assigned to the SonarQube project
```

The two webhooks point in opposite directions and are easy to conflate: the **GitLab → Jenkins** webhook is what triggers a build on push; the **SonarQube → Jenkins** webhook is a separate, later addition that reports the quality gate result back to Jenkins so the pipeline knows whether to proceed. Missing the second one means Jenkins triggers a SonarQube scan but never learns the result — the pipeline would need to poll or would proceed regardless of quality gate status.

## Authentication mechanisms, and why each one is what it is

- **Jenkins → GitLab (Git operations)**: a dedicated SSH keypair (`ssh-keygen -t rsa -b 4096 -C "jenkins@gitlab" -f ~/.ssh/jenkins_rsa_gitlab`), generated specifically for Jenkins rather than reusing a personal key — standard practice for service-to-service auth, since it can be revoked/rotated independently of any individual's credentials. The public key is added as a GitLab **Deploy Key** with write access (needed if the pipeline ever pushes back to the repo, e.g., tagging a release), and the private key is stored in Jenkins' credential store as an "SSH Username with private key" credential rather than dropped in a file on disk.
- **Jenkins → GitLab (API calls)**: separate from the SSH key — a GitLab **personal/project access token with `api` scope**, used for the GitLab Plugin's connection test and any API-driven interactions (like posting build status back to a merge request). SSH handles code checkout; the API token handles GitLab API interactions — two different credential types for two different interaction surfaces.
- **Jenkins → SonarQube**: a SonarQube-generated authentication token (from *My Account → Security → Generate Token*), configured once under *Configure System → SonarQube Servers* — this is what lets the Jenkins SonarQube Scanner plugin submit analysis results without SonarQube requiring interactive login.

## The quality gate: what actually blocks a deployment

The runbook's example quality gate rules:

| Metric | Condition | Value |
|---|---|---|
| Bugs | is greater than | 0 |
| Vulnerabilities | is greater than | 0 |
| Code Smells | is greater than | 5 |
| Duplicated Lines (%) | is greater than | 3 |
| Security Hotspots Reviewed | is less than | 100% |

The mechanism that makes this actually gate anything (rather than just being informational) is the SonarQube webhook pointed at `http://<JENKINS_IP>:8080/sonarqube-webhook/`: once SonarQube finishes analyzing a build and evaluates it against these rules, it calls back to Jenkins with pass/fail, and the pipeline can branch on that result — stopping the deployment stage if the gate fails, rather than deploying code that just failed its own quality bar. Without the webhook wired up, SonarQube analysis would run and produce a report, but nothing would stop a failing build from deploying anyway — the gate would exist only as a dashboard, not an actual pipeline control.

## Design rationale: why GitLab-triggers-Jenkins, not GitLab CI natively

The runbook is explicit about this choice in its own build-trigger configuration section: there are two ways to fire a Jenkins pipeline from a GitLab push (a manual "trigger build remotely" URL, or the GitLab Plugin's "Build when a change is pushed to GitLab" webhook trigger), and the webhook path is the one actually used — because production needs the build to fire automatically on every push, not require someone to manually trigger it. This is the same automation-over-manual-step principle that shows up elsewhere in this portfolio (e.g., the DR guide's "a DR plan that's never tested isn't a DR plan").

## Gotchas

- **Webhook test response codes are the primary debugging signal.** The runbook calls out checking for a `200 OK` from GitLab's webhook test button, and Jenkins' Last Delivery status starting as "Never" until the first successful analysis — these are the concrete checkpoints for diagnosing a broken integration rather than guessing which of the three systems isn't talking to the others.
- **Java version compatibility matters and is stated explicitly**: "Jenkins 2.401+ works best with Java 17" — a mismatch here is a common, easy-to-hit setup failure that has nothing to do with the GitLab/SonarQube integration itself but will block everything downstream.
- **SonarQube's embedded H2 database** (used by `sonar.sh start` in this runbook) is fine for evaluation/small setups but is explicitly not recommended by SonarQube for production use — worth swapping for a real database (Postgres) before relying on this for anything beyond a demo/small team setup.
- **The SSH private key must have an empty passphrase** for Jenkins to use it non-interactively — a passphrase-protected key would block Jenkins mid-pipeline waiting for input that never comes.

## How to use this runbook

Follow the sections in order: install Jenkins → install SonarQube → install the SonarQube Scanner plugin in Jenkins and register the SonarQube server → generate the Jenkins↔GitLab SSH key and register it both places → install the GitLab plugin and register the GitLab connection (API token) → build the Jenkins pipeline job pointing at your `Jenkinsfile` → configure the GitLab webhook → configure the SonarQube webhook → define and assign a Quality Gate.

## Requirements

A Jenkins server (Java 17) · a SonarQube instance (Java 17) · a GitLab project (gitlab.com or self-hosted) · network reachability between all three

---
[[Home]]
