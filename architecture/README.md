# Jobplane architecture

_Working name "Jobplane", CLI "jobctl". Rename before publishing._

Read in this order:

1. [Idea one-pager](../job-control-plane.md): the problem, the gap, scope and what is deliberately left out.
2. [System architecture](01-system-architecture.md): how Jobplane is built, deployed, secured and operated. System context, container and component architecture, deployment (AWS reference, environments, provider mapping), network and security (trust zones, ports, policies), data (logical model, lifecycle, backup and privacy), runtime integration, scalability, availability, observability, CI/CD, security summary, sizing, risks and technology inventory.
3. [High-level design](02-high-level-design.md): domain model, server modules, APIs, key flows, detection rules, storage, guarantees, capacity.
4. [Low-level design](03-low-level-design.md): packages, key types, database schema, API contracts, state machines, algorithms, connector internals, security, configuration, tests, releases and upgrades.
5. [Decisions](../decisions/): one record per decision that would be expensive to reverse.

| ADR | Decision |
|---|---|
| [ADR-001](../decisions/ADR-001-control-plane-not-scheduler.md) | Control plane for existing schedulers, not a new scheduler |
| [ADR-002](../decisions/ADR-002-postgresql-only-infrastructure.md) | PostgreSQL is the only infrastructure dependency |
| [ADR-003](../decisions/ADR-003-modular-monolith-server.md) | One server deployable with enforced modules (Spring Modulith) |
| [ADR-004](../decisions/ADR-004-thin-connectors-server-side-sampling.md) | Thin connectors; the server decides what to store |
| [ADR-005](../decisions/ADR-005-desired-state-and-one-shot-commands.md) | Pause and schedule are desired state; run-now and cancel are one-shot commands |
| [ADR-006](../decisions/ADR-006-long-poll-with-postgres-notify.md) | HTTP long-poll, with replicas woken by `LISTEN/NOTIFY` |
| [ADR-007](../decisions/ADR-007-connector-compatibility-java17.md) | Superseded by ADR-013 (was: connectors on Java 17) |
| [ADR-008](../decisions/ADR-008-authentication-bff-and-agent-tokens.md) | Backend-for-frontend sessions; opaque connector tokens |
| [ADR-009](../decisions/ADR-009-single-tenant-per-install.md) | One organization per installation |
| [ADR-010](../decisions/ADR-010-hybrid-persistence-jpa-and-jdbc.md) | JPA for aggregates, `JdbcClient` for high-volume paths |
| [ADR-011](../decisions/ADR-011-control-limited-to-defined-jobs.md) | Control can only act on jobs that already exist |
| [ADR-012](../decisions/ADR-012-detect-double-runs-app-owns-locking.md) | Jobplane detects double runs; the application owns the lock |
| [ADR-013](../decisions/ADR-013-connector-compatibility-java11.md) | Connectors on Java 11 and Spring Boot 2.7+; server and Kubernetes agent on Java 25 |
| [ADR-014](../decisions/ADR-014-one-version-number-and-compatibility.md) | One version number for everything; connectors of any age keep working |
| [ADR-015](../decisions/ADR-015-each-schedulers-own-code-for-due-times.md) | Each scheduler's own code works out when its jobs are due |

All decisions are **Proposed** until the idea is committed to.
