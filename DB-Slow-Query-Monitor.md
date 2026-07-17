# DB Slow Query Monitor

A bash script (`monitor.sh`) that reports on the current health of a MySQL/MariaDB server by inspecting its process list. It deliberately does **not** auto-kill anything — it's a diagnostic tool that hands you the exact `KILL` command to run yourself, not an automated remediation daemon.

## What it reports

- **Connection check** — a `SELECT 1;` before anything else runs, so a failed connection produces a clear `[ERROR] Cannot connect to MariaDB` instead of a wall of empty tables.
- **Total active queries** — count of non-`Sleep` connections, a quick "is anything even happening" gut check.
- **Slow queries** — queries running longer than `SLOW_THRESHOLD` (default 60s) that are *not* already blocked on a lock.
- **Stuck/locked queries** — queries currently in a `Locked`, `Waiting for lock`, `Waiting for table metadata lock`, or `System lock` state.
- **Lock chain** — which transaction is blocking which, via `INNODB_LOCK_WAITS`, with the exact wait time and a ready-to-paste `KILL` command.

## How the queries actually work

The slow-query and stuck-query tables are two views over the same `information_schema.PROCESSLIST`, split by a mutually exclusive `STATE` filter:

```sql
-- Slow queries: running long, but NOT lock-blocked
SELECT ID, CONCAT(USER,'@',HOST), TIME, STATE, SUBSTRING(IFNULL(INFO,'—'),1,30)
FROM information_schema.PROCESSLIST
WHERE COMMAND != 'Sleep'
  AND TIME >= $SLOW_THRESHOLD
  AND STATE NOT IN ('Locked','Updating','Waiting for lock',
                    'Waiting for table metadata lock','System lock')
ORDER BY TIME DESC;

-- Stuck queries: any of those lock states, regardless of TIME
SELECT ID, CONCAT(USER,'@',HOST), TIME, SUBSTRING(IFNULL(INFO,'—'),1,40)
FROM information_schema.PROCESSLIST
WHERE COMMAND != 'Sleep'
  AND STATE IN ('Locked','Updating','Waiting for lock',
                'Waiting for table metadata lock','System lock')
ORDER BY TIME DESC;
```

This split matters for triage: a query that's slow because it's doing real work needs a different response (optimize the query, add an index) than a query that's slow because it's *waiting on a lock held by something else* (find and possibly kill the blocker instead). Lumping both into one table would point you at the wrong fix.

The lock chain report is the most useful part for actually resolving contention — it joins `INNODB_LOCK_WAITS` against `INNODB_TRX` twice (once for the waiting transaction, once for the blocker) to answer "who is blocking whom":

```sql
SELECT r.trx_mysql_thread_id,
       b.trx_mysql_thread_id,
       TIMESTAMPDIFF(SECOND, r.trx_wait_started, NOW())
FROM information_schema.INNODB_LOCK_WAITS w
JOIN information_schema.INNODB_TRX r ON w.requesting_trx_id = r.trx_id
JOIN information_schema.INNODB_TRX b ON w.blocking_trx_id   = b.trx_id;
```

The script then prints `KILL <blocking_id>;` directly in the output row — the operator still has to decide and act, but doesn't have to hand-derive the thread ID from a lock wait chain under pressure.

## Output mechanics worth knowing

- `log()` does double duty — `tee -a "$LOG_FILE"` both prints to the terminal and appends to a timestamped log file (`query_report_<date>_<time>.log`), so a report generated during an incident is automatically preserved for a postmortem without extra steps.
- The `$MYSQL` invocation uses `--batch --skip-column-names`, which produces tab-separated output the script parses with `IFS=$'\t' read -r`. This is a deliberate choice over `--table` — batch mode is stable to parse in a loop; the box-drawing table formatting is done by the script itself, not by the `mysql` client.
- The lock-chain query is run with `2>/dev/null` — on MariaDB, `INNODB_LOCK_WAITS`/`INNODB_TRX` behave slightly differently across versions, and the script tolerates that table being unavailable rather than aborting the whole report over it.

## Gotchas

- **No auto-kill is a deliberate design boundary, not a missing feature.** An automated killer that misjudges "long-running but legitimate" vs. "actually stuck" is a bigger risk than a human occasionally being slow to act — this script hands you the diagnosis and the exact command, and stops there.
- **Socket auth is the default** (`DB_PASS=""`), meaning it assumes it runs as the OS user with local root MySQL access — a common pattern for a script meant to run directly on the DB host, but you'll need to set `DB_PASS` explicitly for remote/non-socket auth.
- **`SUBSTRING(...,1,30)` on the query text** in the slow-queries table is a deliberate truncation for table-width reasons — if you need the full query text, look at the `STUCK` table's 40-char truncation or query `PROCESSLIST` directly.

## Usage

```bash
chmod +x monitor.sh
./monitor.sh
```

## Configuration

| Variable | Description | Default |
|---|---|---|
| `DB_USER` | MySQL user | `root` |
| `DB_PASS` | MySQL password (empty for socket auth) | *(empty)* |
| `SLOW_THRESHOLD` | Seconds before a query is flagged slow | `60` |
| `LOG_DIR` | Directory for report logs | `/root/logs` |

## Requirements

`bash` · `mysql` client with access to `information_schema`

---
[[Home]]
