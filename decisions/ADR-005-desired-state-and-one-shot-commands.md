# ADR-005: Pause and schedule are desired state; run-now and cancel are one-shot commands

## Status
Proposed

## Date
2026-12-17

## Context
A service often runs several instances, and new instances start during deploys and scale-ups. A pause must apply to every instance, including ones that don't exist yet. "Run now" must happen on exactly one instance, and a duplicate run can be worse than none (for example, a payment batch).

## Decision
- **Desired state** for pause, resume and schedule overrides. Each change gets the next value of a global sequence. Agents receive changes since the last sequence they saw, apply them, and report the sequence they applied. New instances get the full desired state at registration. This works like Kubernetes reconciliation.
- **One-shot commands** for run now and cancel. Exactly one eligible agent claims a command, with a 60-second lease. Spring-side runs are at-most-once: if the lease ends without a result, the command becomes `UNKNOWN` and is never re-queued. Kubernetes runs are effectively-once, because the Job name comes from the command ID.

## Alternatives Considered

### Everything as commands
- Pros: one mechanism.
- Cons: new instances miss earlier pauses; replicas race; retries can double-apply.
- Rejected: pause is a state, not an event.

### Everything as state
- Pros: one mechanism, naturally idempotent.
- Cons: "run once now" isn't a state; modelling it as one invites repeated runs.
- Rejected.

## Consequences
- The UI shows convergence per instance ("2 of 3 instances paused").
- Commands have three outcomes (succeeded, failed, unknown), and the UI must explain `UNKNOWN`.
- If an app restarts while the server is unreachable, it runs jobs normally until it receives the desired state (fail-open). This is documented.
- GitOps tools can undo changes in Kubernetes. Convergence tracking makes that visible, and [HLD §13](../architecture/02-high-level-design.md#13-gitops-interplay) says how to set the tools up so that a pause holds.
