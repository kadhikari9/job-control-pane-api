# ADR-001: Control plane for existing schedulers, not a new scheduler

## Status
Proposed

## Date
2026-12-17

## Context
Teams already run jobs with Quartz, Spring `@Scheduled`, Kubernetes CronJobs, cron, Celery beat and others. Moving jobs into a new tool is the biggest barrier to adopting one. Orchestrators that run jobs themselves (Rundeck, Kestra, Airflow) and job libraries with dashboards (JobRunr, db-scheduler-ui) already exist. Monitoring tools (Healthchecks, Cronitor, Sentry Crons) watch jobs but cannot control them.

## Decision
Jobplane watches and controls jobs where they already run. It never schedules or executes work itself. Connectors integrate with each scheduler, and the server holds the shared view, detection, alerting and control.

## Alternatives Considered

### Build a scheduler with a UI
- Pros: full control over execution semantics; every feature is possible.
- Cons: competes with mature tools; requires teams to migrate jobs.
- Rejected: crowded space, and migration kills adoption.

### Monitoring only
- Pros: simplest; works with any language through pings.
- Cons: no pause, run now or reschedule; little difference from existing tools.
- Rejected: control is the main differentiator.

## Consequences
- Capabilities vary by connector, so the UI must show only what each job supports.
- Control depends on each framework's APIs. Some actions are impossible for some sources (for example, reschedule for `@Scheduled`).
- Adoption costs one dependency and a token, not a migration.
- Scope creep toward a scheduler must be refused (see the "not doing" list in the one-pager).
