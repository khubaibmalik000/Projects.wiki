# MariaDB Date-Based Cleanup

An interactive bash script (`cleanup_before_date.sh`) for safely purging old rows from a MariaDB database. The core design principle is **preview before you commit**: the script shows you exactly what will be deleted, table by table, before asking for explicit confirmation — and it aborts cleanly unless you type the literal word `yes`.

## The five-step flow, and how the code implements each step

The script is structured as one function per step, called in order from `main()`:

```bash
main() {
  print_banner
  check_connection
  ask_date
  preview_counts
  confirm_deletion
  run_deletions
  print_summary
}
```

### 1. Connection check fails loud, early

```bash
check_connection() {
  if ! mysql_cmd -e "SELECT 1;" &>/dev/null; then
    echo "ERROR: Cannot connect to MariaDB!"
    exit 1
  fi
}
```

Nothing downstream runs against a database the script can't actually reach — no partial state, no confusing errors three steps later.

### 2. Date validation is two-layered, not just regex

```bash
if [[ "$CUTOFF_DATE" =~ ^[0-9]{4}-[0-9]{2}-[0-9]{2}$ ]]; then
  VALID=$(date -d "$CUTOFF_DATE" +%Y-%m-%d 2>/dev/null)
  if [[ -n "$VALID" ]]; then
    break
  fi
fi
```

The regex only checks *shape* (`YYYY-MM-DD`) — it would happily accept `2025-02-30`, a date that doesn't exist. The second check pipes the string through `date -d`, which actually parses it as a calendar date and fails (empty output) on anything invalid. Relying on the regex alone would let a malformed cutoff date silently pass through to a `DELETE ... WHERE date_col < '2025-02-30'`, which MySQL would likely just treat as an unmatched/odd comparison rather than erroring — catching this at input time avoids a confusing wrong-scope deletion.

### 3. Preview runs the same comparison the DELETE will use, before deleting

```sql
SELECT 'orders' AS `table`, COUNT(*) AS total_rows,
       SUM(created_at < '${CUTOFF_DATE}') AS rows_to_delete
FROM orders
UNION ALL ...
```

This is the safety-critical design decision in the script: the preview query uses the *exact same predicate* (`created_at < '${CUTOFF_DATE}'`) that the deletion step will use later. If the preview and the deletion used different comparisons (e.g., preview shows `<=` but delete runs `<`), the operator would be confirming a count that doesn't match what actually gets deleted — a classic source of "the script did more/less than I approved" incidents. Keeping them structurally identical is what makes the preview trustworthy.

### 4. Confirmation requires the literal string `yes`

```bash
read -rp "  Type 'yes' to confirm, anything else to abort: " CONFIRM
if [[ "$CONFIRM" != "yes" ]]; then
    echo "Aborted by user. No data was deleted."
    exit 0
fi
```

Anything other than exactly `yes` — including `y`, `Yes`, empty input, or a stray keypress — aborts. This is deliberately unforgiving: a destructive, irreversible operation should require an unambiguous, intentional confirmation rather than accepting anything that "looks like" agreement.

### 5. Deletion loop tracks per-table results for the summary

```bash
for ENTRY in "${TABLES[@]}"; do
    TABLE="${ENTRY%%:*}"
    DATE_COL="${ENTRY##*:}"
    mysql_cmd -e "DELETE FROM \`${TABLE}\` WHERE \`${DATE_COL}\` < '${CUTOFF_DATE}';"
    ROWS=$(mysql_cmd -sN -e "SELECT ROW_COUNT();")
    DELETED_ROWS[$TABLE]=$ROWS
    GRAND_TOTAL=$((GRAND_TOTAL + ROWS))
done
```

The `TABLE:DATE_COLUMN` pairs (`"orders:created_at"`, etc.) are parsed with bash parameter expansion (`%%:*` / `##*:`) rather than a more complex data structure — a pragmatic choice for a fixed, small table list. `SELECT ROW_COUNT()` immediately after each `DELETE` captures exactly how many rows that specific statement affected, which feeds directly into the final summary report (per-table delete counts, plus remaining row counts after cleanup).

## Design rationale: why interactive, not fire-and-forget

Unlike the other DB scripts in this portfolio (the uptime watchdog, the transcript autoscaler) which are meant to run unattended on a schedule, this one is built around a human in the loop by design — every step from date entry through confirmation assumes a person is watching the terminal. That's the right shape for a destructive, hard-to-reverse operation like bulk row deletion, where the cost of a mistake (data gone, no undo) is much higher than the cost of requiring a human to be present.

## Gotchas

- **No transaction wrapping.** Each `DELETE` runs and commits independently per table — if the script is killed mid-loop (e.g., between table 2 and table 3), tables already processed stay deleted and the rest don't run. There's no all-or-nothing guarantee across the five tables.
- **No batching on large deletes.** A `DELETE FROM ... WHERE date_col < X` with no `LIMIT` will lock and delete however many rows match in one statement — on a very large table this could be a long-running, lock-heavy operation. Pairing this with `db-slow-query-monitor` to watch for lock contention during a run on a large table is a reasonable practice.
- **Table/column list is hardcoded in the script**, not read from a config file — adding or removing a table means editing the `TABLES` array directly.
- **Default credentials are test placeholders** (`DB_USER=testuser`, `DB_NAME=dummy_testdb`) — this is explicitly a script meant to be pointed at a real environment via env vars, not run against its defaults in production.

## Usage

```bash
chmod +x cleanup_before_date.sh
DB_HOST=10.0.0.5 DB_USER=admin DB_PASS=yourpassword ./cleanup_before_date.sh
```

You'll be prompted for a cutoff date, shown a preview, and asked to confirm before any row is deleted.

## Configuration

| Variable | Description | Default |
|---|---|---|
| `DB_HOST` | Database host | `127.0.0.1` |
| `DB_PORT` | Database port | `3306` |
| `DB_USER` | Database user | `testuser` |
| `DB_PASS` | Database password | *(test default)* |

`DB_NAME` and the `TABLES` array (table:date-column pairs) are set directly in the script — currently `orders`, `user_events`, `logs`, `audit_trail`, `notifications`.

## Requirements

`bash` · `mysql` client · MariaDB/MySQL access with `DELETE` privileges on the target tables

---
[[Home]]
