# GCP Disaster Recovery Strategy Guide

Reference documentation covering high-availability and disaster-recovery design for two common GCP-based stacks: a Cloud SQL relational database, and a full Firebase application stack (Auth, Firestore, Web/Mobile apps, Cloud Functions). The organizing idea, stated directly in the README, is that HA and DR are commonly conflated but answer genuinely different questions — designing for one doesn't automatically give you the other, and this guide exists to make the tradeoffs (consistency vs. latency, automatic vs. manual failover, cost vs. recovery speed) explicit enough that the right mechanism gets chosen on purpose.

## HA vs. DR — the distinction this whole guide is built around

| | HA (zonal) | DR (regional) |
|---|---|---|
| Replication | Synchronous | Asynchronous |
| Failover | Automatic | Manual promotion |
| Data loss on failover | None | Possible (depends on lag) |
| Scope | Survives a zone outage | Survives a full region outage |
| Speed | Fast | Slower, more operational overhead |

**HA** answers "can we survive losing a zone, automatically, in seconds?" **DR** answers "can we survive losing an entire region, and how much data/time do we lose doing it?" These aren't different tiers of the same mechanism — they're built on fundamentally different replication models, which is why one document (`cloud-sql-ha-dr.md`) treats them as genuinely separate topics rather than a single HA-then-DR continuum.

## `cloud-sql-ha-dr.md`: why synchronous vs. asynchronous replication is the crux

Cloud SQL's zonal HA runs a primary and standby in different zones within the same region, connected by **synchronous** disk replication — every write is confirmed on both zones before it's acknowledged to the client. This is what makes automatic, zero-data-loss failover possible: the standby is *always* caught up, by construction, so failover doesn't require a decision about how much data might be missing.

Cross-region DR replicas use **asynchronous** replication instead, and the doc is explicit about why: synchronous replication across regions would add unacceptable write latency (every write would have to round-trip to a different region before being acknowledged). Accepting asynchronous replication is what makes cross-region replication practical at all — but it has a direct, unavoidable consequence: replicas always carry some replication lag, and higher primary TPS means more lag. This lag isn't a failure state; it's inherent to the asynchronous model, and it directly drives the two DR metrics that matter:

| Metric | What lag does to it |
|---|---|
| RPO (data you can afford to lose) | Higher lag = more recent writes missing if you fail over |
| RTO (how long recovery takes) | The replica may need to catch up/reconcile before promotion is safe |

### The split-brain risk, spelled out mechanically

Regional failover is manual — an operator must explicitly promote the replica. The doc walks through the actual risk this introduces: if the old primary comes back online *after* a promotion (for example, because what looked like a region failure was actually a transient network partition), you can end up with two primaries simultaneously accepting writes. That's a genuine split-brain scenario, and the resulting data inconsistency has to be manually reconciled after the fact — there's no automatic mechanism that prevents or detects this once it happens. This is presented as a real operational risk of manual regional failover, not a hypothetical edge case, and it's the reason the doc doesn't recommend treating cross-region replica promotion as a routine or lightly-automated action.

### When Cloud SQL isn't the right tool at all

The doc's closing recommendation is concrete rather than hedged: if cross-region *synchronous* replication with automatic failover and no split-brain risk is a hard requirement, Cloud Spanner is the better fit — built for globally consistent, horizontally scalable transactions with automatic multi-region failover, at the cost of a different (and pricier) operating model than Cloud SQL. This is presented as a genuine architectural fork, not a footnote: Cloud SQL HA+DR and Cloud Spanner solve the consistency-vs-availability tradeoff differently, and picking between them should be a deliberate decision based on which failure mode you can tolerate.

## `firebase-dr-strategy.md`: a hot-standby pattern built around one repeated principle

The Firebase DR strategy is built around a **separate GCP/Firebase project**, provisioned through the same standard infrastructure process used for production — explicitly *not* a manual, one-off setup, because a manually-configured DR environment drifts from production over time in ways that only get discovered during an actual incident.

| Component | Recovery approach | Frequency |
|---|---|---|
| Firebase Auth (Users) | Daily backups, restored via automated GitHub workflow | Daily |
| Web / Mobile Apps | Redeployed directly from GitHub on every commit | Every commit |
| Cloud Functions | Redeployed directly from GitHub on every commit | Every commit |
| Firestore | Multi-region (`nam5`) + daily backups restorable from GCS | Multi-region live + daily backup |

### Why source-controlled redeploy, not snapshot/image restore

This is the single recurring design principle across the whole doc: web apps, mobile apps, and Cloud Functions are redeployed straight from the GitHub repository rather than restored from a stored artifact or image snapshot. The reasoning given is specifically about maintenance burden — since every commit already triggers a build/deploy in the normal day-to-day pipeline, bringing the DR project to the latest known-good state uses the *exact same process* already exercised constantly in normal operations, rather than a separate DR-specific deployment tool that would only ever run during a real incident (and would therefore be the least-tested, least-trusted part of the whole recovery plan). A DR mechanism that's exercised only during actual disasters is a DR mechanism nobody has verified works.

### Firestore's two-layer resilience

Firestore already runs multi-region (`nam5`), which gives it resilience to a single-region outage at the database layer without any DR-specific action needed. Daily backups to GCS exist as a *separate* protection layer on top of that — specifically for failure modes multi-region replication doesn't cover, like data corruption or accidental deletion, where the corrupted/deleted state would otherwise just replicate everywhere just as reliably as good data does. This is a useful distinction: multi-region protects against infrastructure failure, backups protect against application/operator failure — conflating the two would leave a real gap.

### The one piece that can't be automated

Custom domain DNS validation and SSL certificate reconfiguration is called out explicitly as the piece of this strategy that can't be fully automated — because domain ownership verification is inherently tied to DNS control, and pre-provisioning that verification on the standby project isn't possible without pointing production traffic at the standby prematurely (which would defeat the purpose of having a standby in the first place). This is a genuine constraint of how domain verification works, not a gap in the plan's execution.

### Operational practices that keep a DR plan actually usable

The doc closes with a direct line worth preserving: "a DR plan that's never tested isn't a DR plan — it's a hope." The recommendations that follow are specifically aimed at the gap between a DR plan that looks complete on paper and one that actually works during a real incident:

- **Recovery testing** — periodically exercising the actual restore/redeploy process, not reviewing the plan.
- **Monitoring on both primary and standby** — so a failure is detected quickly enough for the DR window to matter at all.
- **IAM scoped the same as production on the standby** — a looser-permissioned DR environment is a security gap, not a shortcut.
- **Credential rotation on the same cadence as production** — service accounts/API keys on the standby shouldn't be a forgotten, stale exception to normal rotation policy.
- **Written runbooks, not tribal knowledge.**
- **Regular DR drills that actually fail over to the standby** — proving the automation works before it's needed for real, not just documenting that it should.

## Why this pairing of documents makes sense together

Cloud SQL and Firebase represent two structurally different approaches to the HA/DR problem within GCP: Cloud SQL's model is built around a single database engine's replication mechanics (synchronous within-region, asynchronous cross-region), while the Firebase strategy is built around orchestrating several independently-recoverable services (Auth, Firestore, Functions, apps) through a shared redeploy/backup discipline. Reading them together is useful precisely because they show that "disaster recovery" isn't one pattern — it's a set of tradeoffs (replication consistency, automation vs. manual promotion, redeploy vs. restore) that get resolved differently depending on what you're actually protecting.

## Contents

- **[cloud-sql-ha-dr.md](cloud-sql-ha-dr.md)** — Cloud SQL zonal HA vs. cross-region DR, RTO/RPO drivers, the split-brain risk of manual failover, and when to reach for Cloud Spanner instead.
- **[firebase-dr-strategy.md](firebase-dr-strategy.md)** — the hot-standby pattern for a full Firebase stack: source-controlled redeploy, Firestore multi-region + backup, Auth backup/restore, and the operational discipline needed to keep it usable.

---
[[Home]]
