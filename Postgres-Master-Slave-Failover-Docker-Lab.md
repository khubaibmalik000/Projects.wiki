# PostgreSQL Master-Slave Failover & Recovery — Docker Lab

The original, actually-tested version of the failover runbook: two PostgreSQL 16 containers (`pg-master`, `pg-slave`) on a private Docker bridge network, verified end-to-end on 2026-07-20 — old master rejoined as standby, streamed from the new primary, and caught up on all data written during the outage. The [[two-node variant|Postgres-Master-Slave-Failover-Two-Node]] adapts this same procedure to two real hosts over SSH; code for both lives in [`postgres-master-slave-failover/`](https://github.com/khubaibmalik000/Projects/tree/main/postgres-master-slave-failover) (`docker-lab/` and `two-node/`).

```
pg-master (5433→5432)  ── streaming replication ──▶  pg-slave (5434→5432)
```

## Why the slave needs a custom entrypoint

The official `postgres` image runs `initdb` automatically the first time it sees an empty `PGDATA` — which is exactly wrong for a standby, whose data directory needs to come from `pg_basebackup` against the master, not from a fresh `initdb`. `slave/slave-entrypoint.sh` intercepts that:

```bash
if [ -z "$(ls -A "$PGDATA" 2>/dev/null)" ]; then
  echo ">>> PGDATA empty. Taking base backup from master..."
  until PGPASSWORD="$REPL_PASSWORD" pg_basebackup -h pg-master -D "$PGDATA" -U replicator -v -P -R --wal-method=stream
  do
    echo ">>> Waiting for master to become available..."
    sleep 2
  done
  chmod 0700 "$PGDATA"
fi

exec docker-entrypoint.sh postgres
```

The `until` loop matters more than it looks: `pg-slave` depends on `pg-master` via `depends_on`, but Compose's `depends_on` only waits for the container to *start*, not for Postgres inside it to finish its own `initdb`/startup sequence and start accepting connections. Without the retry loop, `pg_basebackup` would race the master's boot and fail on the first attempt most of the time. Once `PGDATA` is populated, this block is skipped entirely and it falls through to the normal `docker-entrypoint.sh` — so restarting `pg-slave` later doesn't re-run the base backup.

`-R` is doing double duty here, same as in the two-node scripts: it writes both `standby.signal` and `primary_conninfo` into `postgresql.auto.conf`, so the container boots directly into standby/recovery mode with no separate configuration step.

## Why `wal_log_hints=on` is set from the start

```yaml
command: >
  postgres
  -c wal_level=replica
  -c max_wal_senders=10
  -c max_replication_slots=10
  -c hot_standby=on
  -c wal_log_hints=on
```

This is set on `pg-master` before anything else happens — not added later when the rewind step needs it. `pg_rewind` requires either `wal_log_hints = on` or data checksums enabled on the *source* server at the time the WAL it needs was generated; turning it on only after a failover is too late; it must be there from before the divergence happened. Baking it into `docker-compose.yml`'s `command:` means every lab run has it by construction.

## The actual divergence, observed

After promotion, the row counts on `pg-master` (old primary, now stopped) and `pg-slave` (new primary) differ by exactly the writes that happened after the crash:

```
 id |                   note
----+------------------------------------------
  1 | hello from master
 34 | written after failover, on promoted node
```

That gap between id `1` and id `34` is auto-increment sequence advancement from other test activity, not lost rows — but it's the concrete thing `pg_rewind` has to reconcile: `pg-master`'s on-disk state stops at the pre-crash checkpoint, while `pg-slave` has continued forward on its own timeline since promotion. `pg_rewind`'s job is to find the last point their histories agree (the last common checkpoint) and make `pg-master` look like it forked from there, discarding only the pre-crash writes that never made it to the replica.

## Why `pg_rewind` runs from a throwaway container

```bash
docker run --rm -it \
  --network pg-failover-lab_pgnet \
  -v pg-failover-lab_master-data:/var/lib/postgresql/data \
  --user postgres \
  postgres:16 \
  pg_rewind --target-pgdata=/var/lib/postgresql/data \
    --source-server="host=pg-slave port=5432 user=replicator password=replpass dbname=postgres" \
    -R -P
```

`pg_rewind` needs direct filesystem access to the *target* (the old master's data directory) plus a live libpq connection to the *source* (the new primary). Rather than exec into the stopped `pg-master` container (which has no running Postgres to `docker exec` into once it's cleanly stopped), the lab mounts `pg-master`'s named volume into a disposable `postgres:16` container on the same `pgnet` network and runs `pg_rewind` there. This is the one place the Docker and two-node variants genuinely differ in mechanism, not just tooling: on real hosts (see the two-node page) there's no shared volume to mount, so `pg_rewind` just runs locally on the node itself, pointed at the peer over the network. In Docker, the volume-mount trick is what stands in for "running locally on the node," since the node's filesystem lives in a volume rather than directly on the host.

## Observed `pg_rewind` output

```
pg_rewind: connected to server
pg_rewind: servers diverged at WAL location 0/307ED68 on timeline 1
pg_rewind: rewinding from last common checkpoint at 0/307ECB8 on timeline 1
pg_rewind: need to copy 52 MB (total source directory size is 78 MB)
54136/54136 kB (100%) copied
pg_rewind: creating backup label and updating control file
pg_rewind: syncing target data directory
pg_rewind: Done!
```

52 MB copied out of a 78 MB data directory — roughly a third of the cluster, not the whole thing. That ratio is exactly why `pg_rewind` exists instead of always falling back to a fresh `pg_basebackup`: the more of the data directory that's unchanged since the last common checkpoint, the more a full re-clone wastes.

## The permission grant this test actually hit

```
error: could not fetch remote file "global/pg_control": ERROR: permission denied for function pg_read_binary_file
```

This is the failure `pg_rewind` produces the first time you point it at a `replicator` role that only has `REPLICATION LOGIN` — which is correct and expected, not a bug to work around by escalating to superuser. `pg_rewind` needs to read raw files and directory listings on the source over a normal SQL connection, which means specific functions, not the replication protocol:

```sql
GRANT EXECUTE ON FUNCTION pg_read_binary_file(text) TO replicator;
GRANT EXECUTE ON FUNCTION pg_read_binary_file(text, bigint, bigint) TO replicator;
GRANT EXECUTE ON FUNCTION pg_read_binary_file(text, bigint, bigint, boolean) TO replicator;
GRANT EXECUTE ON FUNCTION pg_ls_dir(text, boolean, boolean) TO replicator;
GRANT EXECUTE ON FUNCTION pg_stat_file(text, boolean) TO replicator;
```

Five functions, all read-only, all scoped to exactly what `pg_rewind` calls — the least-privilege alternative to the "just make it superuser" shortcut.

## Why the old master gets started and stopped before rewinding

```bash
docker start pg-master
sleep 5
docker logs --tail 10 pg-master
docker stop pg-master
```

`pg-master` was `docker kill`ed to simulate a crash, so its data directory is left mid-recovery, not cleanly shut down. `pg_rewind` requires a cleanly-shut-down target because it reads the control file's shutdown state to establish where to start comparing WAL history. The brief start lets Postgres run its own crash recovery and come up standalone (still unaware it's been superseded, running on its old timeline) — then the stop writes a clean `DB_SHUTDOWNED` state to `pg_control`, which is what `pg_rewind` then reads. Skipping this step is the second most common way to hit an outright `pg_rewind` failure, after the permission grant.

## `failover-drill.sh`: the whole lab as one command

The runbook above is a sequence of individually-run `docker` commands with manual observation in between. `failover-drill.sh` in `docker-lab/` automates the entire thing — build, start, wait for streaming to establish (polling `pg_stat_replication` rather than a fixed sleep), write a canary row, kill, promote, write a second canary row, grant permissions, resolve the running network and volume names via `docker inspect` rather than hardcoding the Compose project prefix, rewind, restart, and verify. Resolving the network/volume dynamically (instead of assuming `pg-failover-lab_pgnet` / `pg-failover-lab_master-data`, which depend on whatever directory name Compose was invoked from) is what makes the script portable across checkouts instead of tied to one specific folder name.

## Gotchas and failure modes

- **`docker kill` is a `SIGKILL`, not a graceful stop** — deliberate, since the whole point is simulating an ungraceful crash. `docker stop` would let Postgres shut down cleanly, which is a different (much easier) recovery scenario than what this lab tests.
- **The lab's `pg_hba.conf` uses `0.0.0.0/0` and plaintext `md5`.** That's acceptable only because `pgnet` is an isolated Docker bridge network with no external routing — the [[two-node variant|Postgres-Master-Slave-Failover-Two-Node]] locks this down to real peer IPs, which is mandatory once containers become real hosts.
- **Volume/network names are Compose-project-prefixed.** Running `pg_rewind` by hand (rather than via `failover-drill.sh`) requires knowing the actual prefix Compose picked, which depends on the directory name at `docker compose up` time — `failover-drill.sh` resolves this with `docker inspect` instead of assuming a fixed name.
- **`docker compose down -v` in the reset step removes volumes**, i.e. all data — intentional for a full lab reset, not something to run against anything you want to keep.

## Requirements

Docker + Docker Compose v2 (`docker compose`, not the standalone `docker-compose`) · ports 5433/5434 free on the host.

---
[[Home]]
