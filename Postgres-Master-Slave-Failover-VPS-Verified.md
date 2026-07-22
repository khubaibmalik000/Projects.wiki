# PostgreSQL Master-Slave Failover — VPS-Verified Edition

The gap-fixed, live-verified edition of the failover runbook: same mechanics as [[the Docker Lab|Postgres-Master-Slave-Failover-Docker-Lab]] and [[the earlier Two-Node adaptation|Postgres-Master-Slave-Failover-Two-Node]], but run for real against two independent Ubuntu 24.04 VPS hosts on 2026-07-22, with the failures that only show up on a real Debian/Ubuntu package install found and fixed. Code lives in [`postgres-master-slave-failover-vps/`](https://github.com/khubaibmalik000/Projects/tree/main/postgres-master-slave-failover-vps).

The headline finding: **the Postgres mechanics were never the problem.** `pg_promote()`, `pg_rewind`, `standby.signal` — all worked exactly as documented. Every gap found was the runbook's Docker-shaped assumptions colliding with how Debian/Ubuntu actually lays out a `postgresql-16` package install.

## Gap 1: only the primary was ever taught to accept connections

The original runbook's Section 3 (configure primary) sets `listen_addresses`/`pg_hba.conf` on `NODE_A` only. That's fine right up until failover — once `NODE_B` is promoted and `NODE_A` needs to rewind *from* it, `pg_rewind` tries to connect to `NODE_B` and gets `Connection refused`, because `NODE_B` was still running the packaged default `listen_addresses = 'localhost'`. It had only ever needed to make *outbound* connections to `NODE_A` before (as a standby pulling WAL); nothing had ever required it to accept inbound connections, so the gap was invisible until the exact moment it mattered.

This is a structural gap, not a one-off command someone forgot — the runbook's config step is asymmetric by construction (only the primary gets configured), but the roles are not permanently fixed (that's the entire point of failover). `scripts/01-setup-node.sh` fixes this by being the thing that runs on *both* nodes before either one is designated primary — every node ends up able to accept inbound replication and rewind connections from its peer, regardless of which way roles end up flipping.

## Gap 2: `pg_basebackup` as root leaves root-owned files

```
Deviation noted: the runbook's command runs pg_basebackup as "sudo -u postgres".
In this test it was run as root, which left files owned by root — a manual
"chown -R postgres:postgres" was required afterward before Postgres would start.
```

Small, but the kind of thing that turns a scripted procedure into a manual one under incident pressure. `scripts/02-clone-as-standby.sh` runs `pg_basebackup` via `sudo -u postgres env PGPASSWORD=... pg_basebackup ...` unconditionally, so there's no root-owned-files failure mode to hit in the first place.

## Gap 3: `pg_rewind` wants config files that Debian doesn't keep in `PGDATA`

This was the deepest issue, and the one that took the most steps to fully resolve:

```
postgres single-user mode in target cluster failed
```

`pg_rewind` doesn't just copy files — it launches Postgres directly in single-user mode against `--target-pgdata` to inspect and repair the target. That startup expects `postgresql.conf` (and anything it `include_dir`s, plus `pg_hba.conf`) to live inside `PGDATA`. On the Docker image this runbook was originally written against, that's likely true — a single-directory layout is normal for containers. On Debian/Ubuntu's `postgresql-16` package, configuration is deliberately split out to `/etc/postgresql/16/main/`, and `pg_basebackup` only ever copies `PGDATA` itself — so the target directory `pg_rewind` needs to boot from is missing its config entirely.

The fix has two halves, both in `scripts/07-rejoin-as-standby.sh`:

```bash
sudo cp "${PG_CONF_DIR}/postgresql.conf" "${PGDATA}/"
sudo cp "${PG_CONF_DIR}/pg_hba.conf" "${PGDATA}/"
[ -d "${PG_CONF_DIR}/conf.d" ] && sudo cp -r "${PG_CONF_DIR}/conf.d" "${PGDATA}/"
sudo chown -R postgres:postgres "${PGDATA}/postgresql.conf" "${PGDATA}/pg_hba.conf"
```

stages copies into `PGDATA` before running `pg_rewind` — and afterward:

```bash
sudo rm -f "${PGDATA}/postgresql.conf" "${PGDATA}/pg_hba.conf"
sudo rm -rf "${PGDATA}/conf.d"
```

removes them again. The cleanup isn't just tidiness — Debian actually starts the cluster via `pg_ctlcluster`, which reads config from `/etc/postgresql/16/main/`, not `PGDATA`. Leaving the staged copies behind would create two config sources that could silently drift apart: a future edit to `/etc/postgresql/16/main/postgresql.conf` wouldn't take effect, because the stale copy in `PGDATA` — irrelevant to normal startup, but not to the *next* `pg_rewind` — would still be sitting there.

The `include_dir 'conf.d'` detail matters too: the staged `postgresql.conf` references `conf.d`, so without also staging that directory, `pg_rewind`'s single-user-mode Postgres fails a second time on a missing-directory error — hit and fixed in the same pass during verification, and folded into `07-rejoin-as-standby.sh` as an existence check (`[ -d ... ] && cp -r ...`) rather than an unconditional copy, since not every install has a populated `conf.d`.

## Gap 4: `pg_rewind` isn't on `PATH`

The Docker image apparently puts it there; Ubuntu's `postgresql-16` package doesn't. `scripts/07-rejoin-as-standby.sh` resolves it via `PG_REWIND_BIN` (default `/usr/lib/postgresql/16/bin/pg_rewind`), with a one-line override back to plain `pg_rewind` if it's actually on `PATH`:

```bash
PG_REWIND_BIN="${PG_REWIND_BIN:-/usr/lib/postgresql/${PG_VERSION}/bin/pg_rewind}"
command -v pg_rewind >/dev/null 2>&1 && PG_REWIND_BIN=pg_rewind
```

## Gap 5: `kill -9` doesn't simulate an outage under systemd

```
NODE_B's log showed the WAL stream break ("could not receive data from WAL
stream: SSL error: unexpected eof"), but NODE_A's systemd unit auto-restarted
Postgres within seconds, and NODE_B silently reconnected.
```

This is the gap most likely to produce a false-positive drill: `kill -9` looks destructive, the standby's log shows a real disconnect, and it's easy to conclude the outage was simulated correctly — except systemd's default restart policy on the `postgresql` unit brings it straight back up before anyone gets to the promotion step, so nothing about promotion or rewind actually gets exercised. The fix isn't a different kill signal; it's not relying on the process being dead to mean the *service* is down:

```bash
if [[ "${1:-}" == "--crash" ]]; then
  sudo kill -9 "$(pgrep -f "postgres: ${PG_VERSION}/main")" || true
fi
sudo systemctl stop postgresql
```

`scripts/04-simulate-outage.sh` takes an optional `--crash` flag to still exercise the crash-recovery path (useful if you want `07-rejoin-as-standby.sh`'s start/sleep/stop cycle to have real crash-recovery WAL to work through), but the `systemctl stop` that follows is what actually guarantees the node stays down for the duration of the drill.

## The minor sixth issue: a stray postmaster from debugging the peer

While fixing gap 1 on `NODE_B`, an earlier `systemctl restart` incidentally left `NODE_A`'s own Postgres running too — invisible until the "clean shutdown" precondition for `pg_rewind` silently wasn't met. `07-rejoin-as-standby.sh` now stops the service unconditionally at the very start, before its start/sleep/stop cycle, rather than assuming the node is already down:

```bash
sudo systemctl stop postgresql || true
sudo systemctl start postgresql
sleep 5
...
sudo systemctl stop postgresql
```

## What this confirms about the mechanics themselves

With all five gaps fixed, the actual failover confirms the same thing the Docker lab did — no data loss, no split-brain, full catch-up:

```
id  | note
----+------------------------------------------
133 | written after failover, on promoted node
101 | bulk entry 100
100 | bulk entry 99
```

Row 133 — written on the new primary *after* promotion — is present on the rejoined old primary. The 52 MB / 78 MB `pg_rewind` copy ratio observed here is close to what the Docker lab saw too, reinforcing that the rewind's efficiency isn't an artifact of the container environment.

## Requirements

Two Ubuntu 22.04+ hosts reachable on TCP 5432 and SSH — public IPs are fine, no shared LAN required, since `pg_hba.conf` is scoped to exact peer `/32` addresses rather than a subnet · SSH key access from the control machine for `orchestrate/failover-drill.sh`.

---
[[Home]]
