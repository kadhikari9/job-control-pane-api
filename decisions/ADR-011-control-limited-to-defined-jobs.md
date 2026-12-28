# ADR-011: Control actions can only act on jobs that already exist

## Status
Proposed

## Date
2026-12-17

## Context
A control plane can stop and start production work. If Jobplane, an operator account or an agent token were compromised, the damage must stay limited. Tools that can run arbitrary commands on many hosts are prime targets for attackers.

## Decision
- No API accepts a command line, script, container image or new job definition.
- "Run now" runs the job's existing method or CronJob template, nothing else.
- Reschedule accepts only a cron expression that validates in the job's own dialect.
- Connectors declare capabilities, and enforce them on their side. The server can't grant itself a capability the connector didn't declare.
- For Kubernetes, the agent creates Jobs only from CronJob templates. Kubernetes can't enforce that, because the right to create Jobs covers every container. So three things limit what someone could do who took over the agent:
  - **Run now for CronJobs is off by default.** The right to create Jobs is a role of its own, bound only in the namespaces that the setting `run-now-namespaces` names.
  - **An admission policy comes with the chart.** It refuses any change to what a CronJob runs or who owns it, and deleting a Job that no CronJob owns.
  - **Read-only mode** takes away every right to change something.

## Alternatives Considered

### Ad-hoc commands (as in runbook tools)
- Pros: convenient for operators.
- Cons: makes Jobplane a remote-code-execution tool across every connected host.
- Rejected: out of scope and unsafe.

### Run now with free-form parameters
- Pros: useful for re-running a job for a past date.
- Cons: parameters can change what code does in unsafe ways.
- Deferred: may return later as parameters the job itself declares with a schema.

### An admission policy that allows only Jobs made from a CronJob's template
- Pros: run now could be on everywhere.
- Cons: Kubernetes can't do it. A policy sees only the request. It can check that a new Job names a CronJob as its owner, but whoever creates the Job fills that in. The policy can load CronJobs as its parameters, but then every one of them would have to match, not just one.
- Rejected: it would only look like protection.

### Run now by changing the schedule for a moment
- Pros: Kubernetes creates the Job itself, so the agent doesn't need the right to.
- Cons: the run starts up to a minute late. If the agent stops before it has put the schedule back, the job runs every minute.
- Rejected.

### A second component that only creates Jobs
- Pros: it takes nothing but the name of a CronJob and has no connection to the outside, so it's much harder to take over.
- Cons: one more deployment per cluster, with an identity and upgrades of its own.
- Deferred: worth another look if many teams want run now for all their CronJobs.

## Consequences
- The worst a compromised Jobplane server can do is pause, resume, re-run or reschedule existing jobs. That's serious but bounded, and every such action is audited.
- Someone who takes over the Kubernetes agent itself can do the same, and can read the logs of all pods in the watched namespaces. Where run now is allowed, they can also run any container, and so read the secrets there. What they do this way isn't in Jobplane's audit trail, only in the audit log of Kubernetes, if that's switched on.
- Run now for CronJobs takes one more setting. Teams will notice the missing button, so the docs have to explain why.
- The agent needs Kubernetes 1.30 or later, because this kind of policy is stable since then.
- Some convenient features are deliberately missing.
