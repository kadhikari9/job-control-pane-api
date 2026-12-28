# Job control plane (working name)

_Idea one-pager · 2026-12-17 · status: exploring, not committed_

Design docs: [architecture overview](architecture/README.md) (system architecture, high-level design, low-level design, decisions). Working name in those docs: "Jobplane".

## Problem statement

How might we give a team one place to see and control every scheduled job it runs, in any language and on any platform, without moving those jobs to a new scheduler?

## Recommended direction

Build an open-source, self-hosted **control plane** that watches and controls jobs where they already live. It is not a scheduler: teams keep Quartz, Spring `@Scheduled`, Celery beat, Kubernetes CronJobs, cron and the rest. The product is an open protocol plus connectors of increasing depth, so any language can join at the level it can support.

**Why now**

- Spring Cloud Data Flow, the main open-source way to manage jobs across Spring services, stopped being open source in April 2025.
- Language-neutral job monitors (Healthchecks, Cronitor, Sentry Crons) only watch. They can't pause, re-run or reschedule a job, and they only know jobs you register by hand.
- Kubernetes CronJob dashboards (Kronic, kubernetes-job-ui, sk8l) cover Kubernetes only and are early-stage.
- Orchestrators (Rundeck, Kestra, Airflow) run jobs themselves, so adopting them means moving jobs into them.
- OpenTelemetry has no standard for describing a scheduled-job run (the closest is its CI/CD conventions). Proposing one is a chance to shape a standard.

**The gap:** no open-source tool finds the jobs you already run, in any language, and lets you control them from one screen.

## How it plugs into any app

| Connector | Works with | What it sees | What it can control |
|---|---|---|---|
| Check-in API (HTTP) | Any language, even `curl` | Runs, failures, duration | Nothing (watch only) |
| Wrapper CLI: `jobctl run <job> -- <command>` | cron, systemd, scripts | Also exit code, output, host | Skips runs while paused, blocks overlapping runs |
| Kubernetes agent | Any CronJob, any language | Finds every CronJob, run history, logs | Pause/resume (`spec.suspend`), change schedule, and run now where you allow it (Job from the CronJob template), with no code changes |
| In-app adapters | Java first (Spring `@Scheduled`, Quartz), then Python (Celery beat, APScheduler) and Node | Finds jobs at startup, every run, logs per run | Pause, run now, reschedule, where the framework allows |

Apps that already emit OpenTelemetry spans can be observed without any connector.

**Design ideas that hold it together**

- **Capabilities (Strategy pattern):** each connector declares what it can do (watch, pause, run now, reschedule, cancel). The UI offers only the actions a job supports, so a new language plugs in without server changes.
- **Pulled commands:** connectors fetch commands from the server, so apps need no open inbound port. Every command carries an ID, so receiving it twice has no extra effect.
- **Interval jobs are first-class:** "missed run" means "no run within interval × tolerance", not only "cron time passed".
- **Summaries for high-frequency jobs:** a 5-second job runs about 17,000 times a day. Keep per-minute summaries and a few of the failed and slow runs, not one row per run.
- **Double-run risk is flagged before it happens:** a job with no lock, in a service running more than one copy.

## Evidence from Aurora Forge's own repos (2026-12-17)

- 20 scheduled jobs across 3 Java services (`af-helix-engine` 16, `af-helix-notification` 3, `af-helix-ats` 1), plus 1 scheduled GitHub Actions workflow. No Kubernetes CronJobs.
- 19 of the 20 are interval jobs (outbox relays every 5 s, session expiry every 60 s, retention sweeps). Only one is a nightly cron (`0 0 2 * * *`).
- None uses a lock such as ShedLock, and every service runs one replica. Scaling any of them to two replicas would run each job twice, unless the code locks rows itself (not checked).

## Stress test

- **Painkiller or vitamin?** A painkiller for teams with dozens of jobs, where a missed run costs money (payments, reports, data sync). A vitamin for teams with five. Target the first group.
- **Hardest part:** deciding correctly that a job "should have run by now" across cron formats (Unix 5-field, Quartz/Spring with seconds), time zones and daylight-saving days. Let Spring's and Quartz's own classes read their expressions, write only the five-field format ourselves, and test DST edge cases hard.
- **Biggest trap:** "generic" turning into SDKs for six languages. The API, CLI and Kubernetes agent already cover every language. Write only the Java adapter, then Python to prove the protocol.
- **What could kill it:** Healthchecks or Sentry adding control features; platform teams refusing an agent that can change CronJobs; teams wanting only alerts, not control.

## Key assumptions to validate

- [ ] **Teams want control, not just alerts.** Ask 5 engineering leads what they did the last time a job misbehaved. If the answer is always "fixed the code and redeployed", control matters less.
- [ ] **Platform teams will install a Kubernetes agent.** Write the minimal RBAC role it needs and show it to 2 platform engineers.
- [ ] **"Missed run" detection is accurate.** Write property-based tests covering daylight-saving days and time zones before building any UI.
- [ ] **Others can write connectors.** Write the Python adapter using only the protocol docs. If it takes more than a day, simplify the protocol.
- [ ] **Storage holds up under high-frequency jobs.** Run 100 jobs at 5-second intervals for a week on PostgreSQL.

## MVP scope

**In**

- Server: Spring Boot, PostgreSQL, React UI, OIDC login (Keycloak), audit log.
- Connectors: check-in API, Java adapter (dogfooded on Helix's 20 jobs), Kubernetes agent.
- Detection: missed, failed, overrunning, double runs, double-run risk (raised minutes after the copies start), lock settings that can't prevent double runs, and work groups that link jobs doing the same work across services.
- Alerts: Slack, Discord or email webhooks.

**Next release**

- Wrapper CLI (native binary via GraalVM).
- Python adapter.
- OpenTelemetry span intake, and a proposed semantic convention for job runs.
- Read-only MCP server so AI agents can ask "what failed last night and why?"

## Not doing (and why)

- **Running or scheduling jobs itself:** Rundeck, Kestra and Airflow do that. The pitch is "keep your scheduler".
- **Job dependencies or workflows (DAGs):** orchestrator territory; the scope would explode.
- **SDKs for every language:** too much to maintain, and the protocol and connectors already cover any language.
- **Kafka or other required infrastructure:** self-hosters want one database; PostgreSQL is enough at this scale.
- **Hosted SaaS and billing:** a business comes after self-hosted users exist.
- **AI features in v1:** the core has to earn trust first.

## Open questions

- Name, and license: Apache 2.0 helps adoption, while a source-available license would protect a future business.
- How to recognize "the same job" across replicas, renames and redeploys.
- HTTP long-polling or gRPC streaming for commands.
- Hours per week available, which sets the time box.

## Sources

- [Spring Cloud Data Flow end of open source](https://spring.io/blog/2025/04/21/spring-cloud-data-flow-commercial)
- [Healthchecks vs Cronitor](https://healthchecks.io/docs/healthchecks_cronitor_comparison/)
- [Cron monitoring tools comparison](https://betterstack.com/community/comparisons/cronjob-monitoring-tools)
- [Kronic](https://github.com/mshade/kronic), [kubernetes-job-ui](https://github.com/lhopki01/kubernetes-job-ui), [sk8l-ui](https://github.com/danroux/sk8l-ui)
- [OpenTelemetry CI/CD spans](https://opentelemetry.io/docs/specs/semconv/cicd/cicd-spans/), [How to write OpenTelemetry conventions](https://opentelemetry.io/docs/specs/semconv/how-to-write-conventions/)
- [robfig/cron](https://github.com/robfig/cron), which works out the times of Kubernetes CronJobs
