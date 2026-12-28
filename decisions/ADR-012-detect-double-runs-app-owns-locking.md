# ADR-012: Jobplane detects double runs; the application owns the lock

## Status
Proposed

## Date
2026-12-17

## Context
A Spring service usually runs several copies. A `@Scheduled` job without a lock runs once per copy, which can double-charge customers or send duplicate emails. Jobplane's starter already wraps every scheduled run and receives desired state on every copy, so it could also act as a distributed lock or pick one copy to run each job. The question is whether it should.

## Decision
Jobplane identifies double runs and never provides the lock that prevents them.

- **Before the first double run:** `DUPLICATE_RISK` when two or more live copies (or a Deployment allowing more than one replica) report a run-once job with no single-run guard. Also when two jobs sharing a work key are active without one shared lock. Copies count once they've been there for 5 minutes, so a rolling deploy raises nothing. Quartz's `@DisallowConcurrentExecution` isn't a guard, because without clustering it works only inside one copy.
- **When one happens:** `DUPLICATE_RUN` when two copies (or two jobs of one work group) run a cron job for the same due time, or each keep a rhythm of their own for an interval job. Two starts close together aren't enough, because copies that share a lock take turns ([LLD §10.3](../architecture/03-low-level-design.md#103-double-runs)).
- **When the guard can't hold:** `GUARD_MISCONFIGURED` when ShedLock's `lockAtLeastFor` is shorter than the measured clock gap between copies, or `lockAtMostFor` is shorter than the job's runtime.
- **Jobplane's own actions:** "run now" is claimed by one copy, refused with `409 RUN_IN_PROGRESS` while a run-once job is running, and never repeated when its outcome is unknown.

Prevention stays in the application: ShedLock or clustered Quartz, work claimed with `SKIP LOCKED` for jobs every copy may run, and idempotent effects as the last safety net. Findings recommend these.

## Alternatives Considered

### Jobplane as a distributed lock
- Pros: one product fixes the problem; no extra library in the app.
- Cons: every run waits on a network call to Jobplane. If Jobplane is down, jobs either stop (unsafe) or run unlocked (duplicates again). A lock outside the app's database can't share the transaction with the work it protects.
- Rejected: it breaks fail-open and host-app safety, and is weaker than a lock in the app's own database.

### Jobplane assigns each job to one copy (desired state)
- Pros: reuses the existing desired-state channel; no lock table.
- Cons: failover waits for silence detection (90 s), so runs are missed. During a network partition the old owner keeps running while a new one is chosen, which is exactly a double run.
- Rejected: weaker guarantees than ShedLock, with Jobplane on the correctness path.

## Consequences
- Jobplane stays an observer: an outage of Jobplane never stops or duplicates a job.
- Teams still have to add a lock. Jobplane makes that need visible early and specific ("3 copies, no lock, runs at 02:00").
- Run tracking must sit inside any lock interception, or a copy that loses the lock would look like a double run. So the starter puts its step right before the job's method ([LLD §11.2](../architecture/03-low-level-design.md#112-spring-boot-starter)). The connector spike still has to confirm this with the real ShedLock.
- A gap of about a second remains for "run now" against a scheduled run starting on another unlocked copy. The app's own guard or idempotency covers it.
