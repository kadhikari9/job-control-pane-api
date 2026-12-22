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
- For Kubernetes, the agent creates Jobs only from CronJob templates. The chart can install an admission policy that rejects any other Job created by the agent's service account.

## Alternatives Considered

### Ad-hoc commands (as in runbook tools)
- Pros: convenient for operators.
- Cons: makes Jobplane a remote-code-execution tool across every connected host.
- Rejected: out of scope and unsafe.

### Run now with free-form parameters
- Pros: useful for re-running a job for a past date.
- Cons: parameters can change what code does in unsafe ways.
- Deferred: may return later as parameters the job itself declares with a schema.

## Consequences
- The worst a compromised Jobplane can do is pause, resume, re-run or reschedule existing jobs. That's serious but bounded, and every such action is audited.
- Some convenient features are deliberately missing.
