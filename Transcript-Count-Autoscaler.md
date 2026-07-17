# Transcript Count Autoscaler

A bash-based custom autoscaler for a Kubernetes deployment that processes call-recording transcripts. Instead of scaling on CPU/memory like the standard Horizontal Pod Autoscaler, it scales based on a **backlog metric pulled directly from MySQL** — the count of recordings still pending transcription. This is the core design insight worth understanding: CPU/memory usage on a transcription worker pod doesn't necessarily correlate with how much work is actually queued up — a worker can be CPU-idle while a huge backlog sits in the database, or busy while the backlog is nearly empty. Scaling on the real backlog metric instead of a proxy metric is what makes this autoscaler actually track the thing that matters.

## The core scaling formula

```bash
QUERY="SELECT COUNT(*) FROM call_recordings WHERE transcript_status NOT IN ('failed','done');"
COUNT=$($MYSQL --batch --skip-column-names -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" "$DB_NAME" -e "$QUERY")

REQUIRED_PODS=$(( (COUNT + COUNT_PER_POD - 1) / COUNT_PER_POD ))
```

`(COUNT + COUNT_PER_POD - 1) / COUNT_PER_POD` is integer ceiling division in bash, where there's no native `ceil()` — this pattern (`(numerator + denominator - 1) / denominator`) rounds up rather than truncating down, meaning a backlog of 50,001 with `COUNT_PER_POD=50000` correctly requires 2 pods, not 1 (which plain integer division would give). The query itself excludes both `failed` and `done` as terminal states — meaning failed transcriptions don't count toward backlog (they're not going to be retried by adding capacity) but also don't silently vanish from tracking; they're just excluded from the scaling calculation specifically.

## Guardrails before any scaling action happens

The script runs through several checks before touching the deployment, each one a distinct failure mode:

```bash
# 1. Tooling exists
if [ ! -x "$MYSQL" ]; then ... exit 1; fi
if ! command -v kubectl >/dev/null 2>&1; then ... exit 1; fi

# 2. The query actually returned something valid
COUNT=$(echo "$COUNT" | xargs)
if [[ -z "$COUNT" || ! "$COUNT" =~ ^[0-9]+$ ]]; then ... exit 1; fi

# 3. Cooldown hasn't been violated
if [ -f "$COOLDOWN_FILE" ]; then
    DIFF=$(( $(date +%s) - $(cat "$COOLDOWN_FILE") ))
    if [ "$DIFF" -lt "$COOLDOWN_SECONDS" ]; then
        exit 0   # not an error — just skip this run
    fi
fi
```

The count validation (`^[0-9]+$` regex check) is a real safety net: if the MySQL query fails silently, returns an error string instead of a number, or the connection drops mid-query, `$COUNT` could contain garbage — scaling a production deployment based on an unparseable value would be a serious bug. Validating the shape of the result before using it in arithmetic (`REQUIRED_PODS=$(( (COUNT + ...) / ... ))`) prevents that from ever reaching the scaling logic.

The cooldown check is what prevents thrashing — the classic failure mode for any autoscaler polling on a schedule. Because this script is meant to run every minute via cron, without a cooldown a slowly-fluctuating backlog count right at a scaling threshold boundary could cause the deployment to scale up and down every single minute. The cooldown file (`/tmp/transcript-autoscaler.lock`) just stores a Unix timestamp of the last successful scaling action; `COOLDOWN_SECONDS=60` means no new scaling action can happen within 60 seconds of the last one, even if the cron job itself runs every minute — worth noting these two intervals are close enough together that a naive change to `COOLDOWN_SECONDS` above roughly a minute would effectively skip every-other cron run.

## No-op detection avoids unnecessary Kubernetes API calls

```bash
CURRENT_PODS=$($KUBECTL get deployment "$DEPLOYMENT" -n "$NAMESPACE" -o jsonpath='{.spec.replicas}')

if [ "$CURRENT_PODS" -eq "$REQUIRED_PODS" ]; then
    log_message "No scaling needed. Pending=$COUNT Replicas=$CURRENT_PODS"
    exit 0
fi
```

This check exists so that on the (presumably common) case where the backlog hasn't crossed a pod-count threshold since the last run, the script exits cleanly without touching the deployment or resetting the cooldown timer — meaning the cooldown window only starts counting from an *actual* scaling action, not from every cron invocation.

## Retry-with-backoff on the scaling action itself

```bash
for ((i=1; i<=RETRY_COUNT; i++))
do
    $KUBECTL scale deployment "$DEPLOYMENT" --replicas="$REQUIRED_PODS" -n "$NAMESPACE"
    if [ $? -eq 0 ]; then
        SUCCESS=1
        date +%s > "$COOLDOWN_FILE"
        $KUBECTL rollout status deployment "$DEPLOYMENT" -n "$NAMESPACE" --timeout=60s
        ...
        exit 0
    fi
    sleep "$RETRY_DELAY"
done
```

`kubectl scale` can fail transiently — an API server hiccup, a momentary connectivity blip — so the script retries up to `RETRY_COUNT` (3) times with a fixed `RETRY_DELAY` (5s) between attempts before giving up and alerting. Note the cooldown timestamp is written *immediately after a successful scale call*, before rollout verification — meaning the cooldown window starts from when the scale command was accepted, not from when the rollout finished. This is a subtle but sensible ordering: even if the subsequent rollout check fails or times out, the scaling action itself did happen, and re-triggering another scale attempt within the cooldown window against a deployment that's still rolling out from the first attempt would be the wrong response.

## Telegram as the escalation channel, at every real failure point

Every guard clause in the script — missing tooling, invalid count, unfetchable replica count, rollout failure, exhausted retries — sends a distinct Telegram message rather than failing silently into a cron log nobody reads:

```bash
send_telegram() {
    curl -s -X POST "https://api.telegram.org/bot${BOT_TOKEN}/sendMessage" \
        -d chat_id="${CHAT_ID}" -d text="${MESSAGE}" >/dev/null 2>&1
}
```

This mirrors the same pattern as [[MySQL-Uptime-Watchdog]] in this portfolio — Telegram as a zero-infrastructure alerting channel — but applied to a broader set of failure modes specific to an autoscaling loop (query failure, replica-fetch failure, rollout failure, retry exhaustion) rather than just up/down state.

## Design rationale: why bash + cron over a real Kubernetes custom controller

A "proper" Kubernetes-native version of this would be a custom metrics adapter feeding the standard HPA, or a full custom controller watching the deployment. This script is the pragmatic alternative: a cron-scheduled bash script that directly queries MySQL and calls `kubectl scale` is far less infrastructure to build, deploy, and operate than a custom metrics pipeline — at the cost of losing the HPA's smoother, continuously-reconciling scaling behavior in favor of discrete, minute-by-minute steps. The `USE_MOCK_DB` flag exists specifically to let this logic be tested and iterated on without needing a live database connection for every test run — a lightweight substitute for a proper test harness.

## Gotchas

- **`MAX_PODS=25` is a hard ceiling** — if the true required pod count based on backlog exceeds this, the script caps at 25 and the backlog will keep growing until it drains, rather than the autoscaler ever exceeding the configured maximum. This is a deliberate cost/capacity ceiling, not a bug, but it means a backlog spike beyond `MAX_PODS * COUNT_PER_POD` won't be fully absorbed by autoscaling alone.
- **This scales down as eagerly as it scales up.** There's no separate, more conservative scale-down threshold (a common HPA pattern to avoid flapping) — the same formula drives both directions, relying entirely on the cooldown window to prevent thrashing.
- **A stuck cooldown lock file would block all future scaling** until it either ages past `COOLDOWN_SECONDS` or is manually removed — worth being aware of if debugging "why isn't this scaling" during an incident.

## How to run this

```bash
chmod +x transcript-autoscaler.sh
# via cron, every minute:
*/1 * * * * /path/to/transcript-autoscaler.sh
```

## Configuration

| Variable | Description | Default |
|---|---|---|
| `DB_HOST`/`DB_USER`/`DB_PASS`/`DB_NAME` | MySQL connection details | placeholders / `reporting_db` |
| `NAMESPACE` / `DEPLOYMENT` | Target Kubernetes deployment | `test` / `recor` |
| `MAX_PODS` | Upper bound on replica count | `25` |
| `COUNT_PER_POD` | Pending transcripts each pod can handle | `50000` |
| `COOLDOWN_SECONDS` | Minimum time between scaling actions | `60` |
| `BOT_TOKEN` / `CHAT_ID` | Telegram bot token and chat ID | placeholders |

## Requirements

`mysql` client · `kubectl` with cluster access · a Telegram bot token and chat ID

---
[[Home]]
