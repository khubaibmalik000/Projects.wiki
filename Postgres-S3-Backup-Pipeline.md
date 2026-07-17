# Postgres → S3 Backup Pipeline

A backup pipeline that combines **weekly full backups** with **continuous WAL (Write-Ahead Log) archiving**, shipping both to S3 for durable, off-site, point-in-time-recoverable storage. The core design idea is that a full backup alone only gets you back to the last backup window — WAL archiving is what fills the gap and makes point-in-time recovery (PITR) possible between full backups.

## How the two halves fit together

PostgreSQL's WAL is the append-only log every write goes through before it's applied — archiving every segment as it's generated means you have a continuous record of every change since the last full backup. `pg_backup.sh` implements the two independent halves of this:

```bash
DATE=$(date +%Y-%m-%d)
DAY=$(date +%u)   # 1=Monday ... 6=Saturday

# FULL BACKUP (SATURDAY ONLY)
if [ "$DAY" -eq 6 ]; then
    sudo -u postgres pg_basebackup -D "$BACKUP_PATH" -Ft -z -P
    tar -czf "$FILE" -C "$BACKUP_DIR" "full_$DATE"
    aws s3 cp "$FILE" "$S3_BUCKET/full/"
fi

# WAL INCREMENTAL SYNC (every run)
for file in "$WAL_DIR"/*; do
    FILE_NAME=$(basename "$file")
    if aws s3 ls "$S3_BUCKET/wal/$FILE_NAME" >/dev/null 2>&1; then
        echo "[SKIP] $FILE_NAME already exists"
    else
        aws s3 cp "$file" "$S3_BUCKET/wal/"
    fi
done
```

The `DAY -eq 6` gate means the expensive `pg_basebackup` step (a full copy of the entire cluster, compressed with `-z`, using `-P` for progress reporting) only runs once a week. The WAL sync loop runs on every invocation (intended to be daily via cron) and is what actually gets called most often.

## Why the WAL sync checks before uploading

```bash
if aws s3 ls "$S3_BUCKET/wal/$FILE_NAME" >/dev/null 2>&1; then
    echo "[SKIP] $FILE_NAME already exists"
else
    aws s3 cp "$file" "$S3_BUCKET/wal/"
fi
```

This is what makes repeated runs of the script idempotent and safe to overlap: WAL segments in the local archive directory accumulate over time (Postgres doesn't delete them once archived — that's `archive_command`'s job to guarantee, and cleanup is a separate concern), so without the existence check, every run would re-upload every WAL file ever archived locally, not just the new ones since the last run. The check-before-upload pattern trades one extra `aws s3 ls` call per file for avoiding that.

## `set -e` and what it actually protects

The script starts with `set -e` — any command that returns non-zero aborts the script immediately. Combined with `tee -a "$LOG_FILE"` on every status line, this means a failure (say, `pg_basebackup` failing because the archive directory is full, or `aws s3 cp` failing on expired credentials) stops the script rather than silently continuing into a WAL sync against a backup that didn't actually complete — the log file records exactly where it stopped.

## Setup: enabling WAL archiving

This is the prerequisite the backup script depends on — it doesn't configure Postgres itself:

```
wal_level = replica
archive_mode = on
archive_command = 'cp %p /var/lib/postgresql/wal_archive/%f'
```

`archive_command` here is deliberately the simplest possible implementation — a local `cp`. Postgres guarantees it will retry `archive_command` until it succeeds (returns 0) before considering a WAL segment archived and eligible for recycling, which is what makes even this simple version safe: a transient failure (disk momentarily full, permissions issue) doesn't lose the segment, it just delays archiving until the command succeeds. Verification is a one-liner:

```bash
sudo -u postgres psql -c "SELECT pg_switch_wal();"
ls /var/lib/postgresql/wal_archive
```

`pg_switch_wal()` forces a segment switch immediately rather than waiting for one to fill naturally, so you can confirm the archive pipeline works without waiting or generating real write load.

## Gotchas and failure modes

- **This only works while `WAL_DIR` accumulates unbounded local files.** The script uploads WAL segments to S3 but never deletes the local copies in `$WAL_DIR` — over time, disk usage on the Postgres host grows unless something else (not in this repo) prunes archived-and-uploaded segments. This is worth watching in production; the README doesn't claim local cleanup as a feature.
- **`sudo -u postgres pg_basebackup`** requires the invoking user to have passwordless sudo to the `postgres` OS user — a real operational dependency called out explicitly in the requirements.
- **The full backup is calendar-gated, not size- or change-gated.** If Saturday's cron run fails or the host is down, that week silently has no full backup and you don't find out until you need to restore — worth pairing with monitoring on the log file or the S3 `full/` prefix.
- **PITR still requires the full backup + all subsequent WAL segments together.** Losing a portion of the WAL chain between full backups breaks PITR for that whole window even if individual segments after the gap are fine.

## How to run this

```bash
# 1. Enable WAL archiving in postgresql.conf (see above), then:
sudo mkdir -p /var/lib/postgresql/wal_archive
sudo chown postgres:postgres /var/lib/postgresql/wal_archive
sudo systemctl restart postgresql

# 2. Configure AWS CLI with S3 access, and create the target bucket

# 3. Set S3_BUCKET in pg_backup.sh, then:
chmod +x pg_backup.sh
./pg_backup.sh

# 4. Schedule daily (full-backup logic only fires on Saturdays):
0 2 * * * /path/to/pg_backup.sh
```

## Requirements

PostgreSQL with WAL archiving enabled · AWS CLI configured with S3 access · `sudo` access to run as the `postgres` user

---
[[Home]]
