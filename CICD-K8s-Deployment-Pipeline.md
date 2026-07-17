# CI/CD Kubernetes Deployment Pipeline

End-to-end CI/CD pipeline templates implemented twice — once for Jenkins, once for GitLab CI — that take a containerized application from commit to a running Kubernetes deployment via Helm. Unlike [[CICD-GitLab-Jenkins-SonarQube]] (a runbook for wiring the tools together), this project ships the actual pipeline definition files and the Helm chart they deploy, showing the same six-stage pipeline shape implemented natively in both CI systems side by side.

## The pipeline shape, identical in both implementations

```
Checkout → Lint & Unit Tests → Build Image → Security Scan (Trivy) → Push to Registry → Deploy (Helm) → Smoke Test
```

Both `Jenkinsfile` and `.gitlab-ci.yml` implement this same stage order, and the ordering itself encodes a fail-fast philosophy: lint/test failures are cheap and fast to detect, so they run first and abort before any Docker build happens at all. The security scan runs *between* build and push — deliberately after the image exists (Trivy needs an actual image to scan) but *before* it's pushed to the registry, so a vulnerable image never reaches the registry in the first place, rather than being pushed and then flagged.

## Trivy as a hard gate, not an advisory scan

Both pipelines run Trivy with `--exit-code 1 --severity HIGH,CRITICAL`:

```groovy
// Jenkinsfile
sh "trivy image --exit-code 1 --severity HIGH,CRITICAL ${REGISTRY}/${IMAGE_NAME}:${params.IMAGE_TAG}"
```

```yaml
# .gitlab-ci.yml
script:
  - trivy image --input image.tar --exit-code 1 --severity HIGH,CRITICAL
```

`--exit-code 1` is what turns this from a report into a gate — without it, Trivy would print findings but exit 0 regardless, and the pipeline would proceed to push and deploy a vulnerable image anyway. Scoping to `HIGH,CRITICAL` only (not `LOW,MEDIUM`) is a deliberate signal-to-noise tradeoff: gating on every finding at every severity would likely make the pipeline fail constantly on low-impact issues, training the team to ignore or bypass the gate — restricting to the two highest severities keeps the gate meaningful.

One structural difference between the two implementations here: GitLab CI scans a saved image archive (`docker save ... -o image.tar`, then `trivy image --input image.tar`) passed between jobs as a pipeline artifact, because each GitLab CI job stage can run in a fresh, isolated runner/container — there's no guarantee the image built in the `build` stage is available in the `scan` stage's Docker daemon otherwise. Jenkins' declarative pipeline, by contrast, scans the image directly by tag (`trivy image ... ${REGISTRY}/${IMAGE_NAME}:${TAG}`) because a single Jenkins pipeline typically runs its stages on the same agent/workspace, where the image built earlier is still present in the local Docker daemon.

## Credential handling: two different mechanisms for the same problem

Neither pipeline hardcodes registry or cluster credentials — both source them from their platform's credential store, but the mechanisms differ in a way worth understanding if you're moving between the two systems:

```groovy
// Jenkinsfile — credentials bound as environment variables
REGISTRY_CREDS  = credentials('registry-credentials')   // exposes _USR / _PSW suffixes
KUBECONFIG_CRED = 'kubeconfig-cred'
...
withCredentials([file(credentialsId: "${KUBECONFIG_CRED}", variable: 'KUBECONFIG')]) {
    sh 'helm upgrade --install ...'
}
```

```yaml
# .gitlab-ci.yml — credentials as CI/CD variables, cluster access via GitLab's Kubernetes integration
- echo "$REGISTRY_PASSWORD" | docker login "$REGISTRY" -u "$REGISTRY_USER" --password-stdin
```

Jenkins' `credentials('registry-credentials')` binding auto-generates `REGISTRY_CREDS_USR`/`REGISTRY_CREDS_PSW` environment variables from a single stored credential object, and `withCredentials([file(...)])` writes a stored kubeconfig file to a temp path and exports `$KUBECONFIG` pointing at it for the scope of that block — the credential material only exists on disk for the duration of the step. GitLab CI instead expects `REGISTRY_USER`/`REGISTRY_PASSWORD` as separately defined CI/CD variables, and expects cluster access to come through GitLab's own Kubernetes integration rather than a manually managed kubeconfig secret.

## Production deploy is gated behind a manual step — but only in GitLab CI

```yaml
deploy_production:
  stage: deploy
  ...
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
```

`when: manual` means the deploy stage appears in the pipeline but doesn't execute until a human clicks to run it — a real, deliberate control point for production, distinct from every earlier stage which runs automatically. The Jenkins pipeline, by contrast, uses a `DEPLOY_ENV` build parameter (`choice(name: 'DEPLOY_ENV', choices: ['dev', 'staging', 'prod'])`) selected at build-trigger time rather than a manual-approval gate mid-pipeline — meaning the human decision point in the Jenkins version happens *before* the pipeline starts (choosing which environment to target), whereas in GitLab CI it happens *mid-pipeline* (approving the already-queued production deploy). Worth noting as a real behavioral difference if you're picking one pattern over the other, not just a syntax difference.

## The Helm chart: deliberately generic

`helm/app/` is a minimal chart — Deployment, Service, HorizontalPodAutoscaler — meant to be a swap-in target for both pipelines rather than a finished application chart. `templates/deployment.yaml` wires almost every field to a `values.yaml` default:

```yaml
livenessProbe:
  httpGet:
    path: {{ .Values.livenessProbe.path }}
    port: {{ .Values.service.targetPort }}
  initialDelaySeconds: {{ .Values.livenessProbe.initialDelaySeconds }}
  periodSeconds: {{ .Values.livenessProbe.periodSeconds }}
```

and the HPA template is conditionally rendered entirely on a values flag:

```yaml
{{- if .Values.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
...
{{- end }}
```

`values.yaml`'s defaults (`minReplicas: 2`, `maxReplicas: 10`, `targetCPUUtilizationPercentage: 70`) are meant to be overridden per environment via `--set` flags or a values file, which is exactly what both pipelines do at deploy time:

```bash
helm upgrade --install app helm/app \
  --namespace dev --create-namespace \
  --set image.repository=your-registry.example.com/app \
  --set image.tag=v1.2.3
```

`helm upgrade --install` (rather than separate `install`/`upgrade` logic) is what makes this idempotent across environments and repeated pipeline runs — the same command works whether the release already exists or not, without the pipeline needing to check first.

## The smoke test is what actually confirms the deploy worked

Both pipelines finish with:

```bash
kubectl rollout status deployment/${HELM_RELEASE} -n ${DEPLOY_ENV} --timeout=120s
```

This matters because `helm upgrade --install` (even with `--wait`) reporting success only means Helm successfully *applied* the manifests — it doesn't guarantee the new pods actually became ready and are serving traffic. `kubectl rollout status` blocks until the rollout genuinely completes (new ReplicaSet fully available) or times out, which is the actual confirmation that the deployment is healthy, not just accepted.

## Gotchas

- **`REGISTRY` and `IMAGE_NAME` are placeholder values** (`your-registry.example.com`) in both pipeline files — the README is explicit these need updating before either pipeline is usable against a real registry.
- **The Jenkins `post { always { docker logout ... } }` block** cleans up registry auth state regardless of pipeline outcome — worth noting as good hygiene that the GitLab CI version doesn't have an equivalent for (each GitLab job typically runs in an ephemeral container anyway, so the login doesn't persist between jobs the same way).
- **`disableConcurrentBuilds()` in the Jenkinsfile** prevents two pipeline runs from racing to deploy the same environment simultaneously — a real race condition this guards against, since a Helm release being upgraded by two concurrent pipeline runs could produce unpredictable results.

## How to run this

```bash
helm upgrade --install app helm/app \
  --namespace dev --create-namespace \
  --set image.repository=your-registry.example.com/app \
  --set image.tag=v1.2.3
```

Both `Jenkinsfile` and `.gitlab-ci.yml` run this same pattern automatically as their deploy stage once wired into their respective CI systems.

## Requirements

Jenkins with Docker, Kubernetes CLI, and Credentials Binding plugins — or a GitLab Runner with Docker-in-Docker enabled · `helm`, `kubectl`, `trivy` on the runner/agent

---
[[Home]]
