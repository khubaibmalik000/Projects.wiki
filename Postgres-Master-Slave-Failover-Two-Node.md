# PostgreSQL Master-Slave Failover & Recovery — Two-Node Variant

A scripted version of a two-node PostgreSQL 16 failover runbook: when the primary goes down, the streaming standby is promoted to take writes, and — critically — the old primary is safely folded back in afterward as a standby of the new one, using `pg_rewind` instead of a full re-sync. The interesting engineering isn't the promotion (`pg_promote()` is a one-liner); it's the rejoin, which is where split-brain and data-loss risk actually live.

This is the adaptation of the [[Docker lab|Postgres-Master-Slave-Failover-Docker-Lab]] for two real/virtual Ubuntu hosts over SSH instead of two containers — same mechanics, real networking and `systemctl` instead of `docker exec`. Code lives in [`two-node/`](https://github.com/khubaibmalik000/Projects/tree/main/postgres-master-slave-failover/two-node) of the project.

**Superseded by the [[VPS-Verified edition|Postgres-Master-Slave-Failover-VPS-Verified]]**, a separate project where this exact runbook was run for real against two Ubuntu VPS hosts and found to have 5 unhandled Debian/Ubuntu packaging gaps (`pg_rewind` off `PATH`, config split from `PGDATA`, `kill -9` undone by systemd, and more). This page still documents the reasoning behind the mechanics; the VPS-Verified project is the one to actually run.

```
NODE_A (primary)  ── streaming replication ──▶  NODE_B (standby)
     port 5432                                       port 5432
```

## The core risk this is designed around

After NODE_A crashes and NODE_B is promoted, NODE_A cannot simply be restarted and left running — on disk, it still believes it's the primary. If it comes back up while still configured that way, and anything routes writes to it (a stale connection string, a load balancer that hasn't failed over, a human running `psql` against the wrong host), you get two nodes both accepting writes with no way to reconcile them afterward. `06-rejoin-as-standby.sh` exists specifically to close that window: it never lets NODE_A come back as anything other than a standby of NODE_B.

## Why `pg_rewind`, not a fresh `pg_basebackup`

The naive fix after a failover is to wipe the old primary and re-run the standby setup from scratch — that's `02-setup-standby.sh`, and it works, but it re-copies the entire cluster over the network. `pg_rewind` instead:

```bash
sudo -u postgres pg_rewind --target-pgdata="${PGDATA}" \
  --source-server="host=${NEW_PRIMARY_HOST} port=5432 user=${REPLICATOR_USER} password=${REPLICATOR_PASSWORD} dbname=postgres" \
  -R -P
```

finds the last WAL checkpoint the two nodes still share, and copies over only the data pages that changed on either side since then. For a large `PGDATA`, that's the difference between a rejoin measured in seconds and one measured in however long a full base backup takes. The `-R` flag writes `standby.signal` and `primary_conninfo` automatically — the same mechanism `pg_basebackup -R` uses in `02-setup-standby.sh` — so the moment `pg_rewind` finishes, the node is already wired to stream from the new primary; no manual recovery config.

## Why the target must be cleanly shut down first

```bash
sudo systemctl start postgresql
sleep 5
sudo journalctl -u postgresql -n 10 --no-pager
sudo systemctl stop postgresql

sudo -u postgres pg_rewind --target-pgdata="${PGDATA}" ...
```

`06-rejoin-as-standby.sh` starts NODE_A, waits, and stops it again *before* running `pg_rewind` at all — that's not a no-op. `pg_rewind` requires its target to be in a cleanly shut-down state: it needs the control file to reflect a consistent state to compute the divergence point from. Since NODE_A was `kill -9`'d (simulating a crash, not a graceful stop), it's left mid-recovery — the brief start/stop cycle lets Postgres finish crash recovery and write a clean shutdown checkpoint, which is what `pg_rewind` then reads. Skip this and `pg_rewind` fails outright rather than silently doing the wrong thing.

## Why `pg_rewind` needs a permissions grant at all

```bash
GRANT EXECUTE ON FUNCTION pg_read_binary_file(text) TO ${REPLICATOR_USER};
GRANT EXECUTE ON FUNCTION pg_read_binary_file(text, bigint, bigint) TO ${REPLICATOR_USER};
GRANT EXECUTE ON FUNCTION pg_read_binary_file(text, bigint, bigint, boolean) TO ${REPLICATOR_USER};
GRANT EXECUTE ON FUNCTION pg_ls_dir(text, boolean, boolean) TO ${REPLICATOR_USER};
GRANT EXECUTE ON FUNCTION pg_stat_file(text, boolean) TO ${REPLICATOR_USER};
```

`replicator` is a replication-only role, not a superuser — deliberately, per the principle of least privilege. But `pg_rewind` runs against `--source-server` over a normal libpq connection and needs to read raw files and directory listings on the *source* (the new primary) to figure out what changed. Without this exact grant it fails with `permission denied for function pg_read_binary_file`. `05-grant-rewind-permissions.sh` grants only these five functions — the minimum `pg_rewind` needs — rather than reaching for superuser, which would undermine the reason `replicator` was scoped down in the first place.

## Safety checks baked into the scripts, not left to the runbook reader

A few scripts refuse to run rather than silently doing something destructive on the wrong node:

- **`04-promote-standby.sh`** checks `pg_is_in_recovery()` first and aborts if the node is already a primary — promoting an already-writable node is a no-op at best and a sign you're pointed at the wrong host at worst.
- **`02-setup-standby.sh`** wipes `PGDATA` before taking a base backup, so it requires an explicit `--yes` argument — there's no implicit destructive default.
- **`01-setup-primary.sh`** and the role/database creation steps check for existing state (`grep` on `postgresql.conf`, `SELECT 1 FROM pg_roles`) before appending or creating, so the setup scripts are safe to re-run rather than needing to track "have I already done this."

## The orchestrator: making the drill actually repeatable

The runbook this is based on is written as a sequence of "SSH into NODE_A, run this; SSH into NODE_B, run that." That's fine once, under supervision — it's not something you can run as a regular game-day exercise without it becoming its own maintenance burden. `two-node/orchestrate/failover-drill.sh` collapses the whole sequence into one command run from a control machine:

```bash
deploy_scripts "$NODE_A_HOST"
deploy_scripts "$NODE_B_HOST"
run_on "$NODE_A_HOST" "bash 03-verify-replication.sh"
# ... write canary row, kill -9 NODE_A, promote NODE_B, write second canary row,
# grant rewind permissions, rejoin NODE_A, verify both canary rows landed on NODE_A
```

It `scp`s the scripts to both nodes rather than duplicating their logic inline over SSH — the same `06-rejoin-as-standby.sh` that a human would run by hand is what the drill runs remotely, so there's exactly one implementation of the rejoin logic instead of two that could drift apart. The two canary rows (one written before the simulated crash, one written on the newly-promoted primary) are the actual assertion at the end: if both are present on NODE_A after rejoining, the whole chain — promotion, rewind, restart as standby, replication catch-up — worked.

## Gotchas and failure modes

- **`pg_rewind` only works if the source has `wal_log_hints = on` or data checksums enabled.** `01-setup-primary.sh` sets `wal_log_hints = on` as part of initial primary setup for exactly this reason — without it, `pg_rewind` fails outright when you actually need it during an incident, not at setup time when it's cheap to fix.
- **The drill script's `kill -9` step is real, not simulated-safe.** It's gated behind an explicit `--yes` on the whole script, but it does actually kill PostgreSQL on `NODE_A` — this should only be pointed at staging/test nodes, per the runbook's own hardening notes.
- **`config.env` holds `REPLICATOR_PASSWORD` in plaintext** and is deliberately git-ignored (`two-node/.gitignore`) rather than committed — the `.example` file is the only thing checked in.
- **`wal_keep_size = 512MB` is a fixed buffer, not WAL archiving.** If NODE_A is down long enough that NODE_B recycles WAL past that point before NODE_A rejoins, `pg_rewind` can still work (it doesn't need continuous WAL, just the divergence point), but a genuinely stale rejoin is a case where WAL archiving (pgBackRest/WAL-G) is the more robust answer — noted in the production-hardening section of the README, not solved by these scripts.

## Requirements

Two Ubuntu 22.04 hosts on the same PostgreSQL major version, reachable on TCP 5432 and SSH from a control machine · SSH key access for `two-node/orchestrate/failover-drill.sh` · `wal_log_hints = on` on the primary (set automatically by `01-setup-primary.sh`).

## Production hardening

- Automate with **repmgr** or **Patroni** instead of manual/scripted SSH runbooks — this repo is a reference implementation of the underlying mechanics (`pg_promote`, `pg_rewind`, `standby.signal`), not a substitute for a cluster manager during a real incident.
- `sslmode=verify-full` and real certificates — replication between real hosts should never be plaintext.
- Restrict `pg_hba.conf` and firewall rules to exact peer IPs, never `0.0.0.0/0`.
- Monitor `pg_stat_replication` and lag; alert on WAL receiver disconnects.
- Run `two-node/orchestrate/failover-drill.sh` regularly against staging — a failover procedure that's only ever been read, not run, is untested.

---
[[Home]]
