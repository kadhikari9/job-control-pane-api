# Jobplane documents

_Working name "Jobplane", CLI "jobctl". Rename before publishing._

These documents describe the finished product. What's being built right now is in [`openspec/changes/`](../openspec/changes/), the [roadmap](roadmap.md) says in which order, and both APIs are in [`contracts/openapi/`](../contracts/openapi/).

Read in this order:

1. [Idea one-pager](one-pager.md): the problem, the gap, scope and what is deliberately left out.
2. [System architecture](system-architecture.md): how Jobplane is built, deployed, secured and operated. System context, container and component architecture, deployment (AWS reference, environments, provider mapping), network and security (trust zones, ports, policies), data (logical model, lifecycle, backup and privacy), runtime integration, scalability, availability, observability, CI/CD, security summary, sizing, risks and technology inventory.
3. [High-level design](architecture.md): domain model, server modules, APIs, key flows, detection rules, storage, guarantees, capacity.
4. [Low-level design](low-level-design.md): packages, key types, database schema, API contracts, state machines, algorithms, connector internals, security, configuration, tests, releases and upgrades.
5. [Decisions](adr/): one record per decision that would be expensive to reverse.

| ADR | Decision |
|---|---|
| [ADR-001](adr/ADR-001-control-plane-not-scheduler.md) | Control plane for existing schedulers, not a new scheduler |
| [ADR-002](adr/ADR-002-postgresql-only-infrastructure.md) | PostgreSQL is the only infrastructure dependency |
| [ADR-003](adr/ADR-003-modular-monolith-server.md) | One server deployable with enforced modules (Spring Modulith) |
| [ADR-004](adr/ADR-004-thin-connectors-server-side-sampling.md) | Thin connectors; the server decides what to store |
| [ADR-005](adr/ADR-005-desired-state-and-one-shot-commands.md) | Pause and schedule are desired state; run-now and cancel are one-shot commands |
| [ADR-006](adr/ADR-006-long-poll-with-postgres-notify.md) | HTTP long-poll, with replicas woken by `LISTEN/NOTIFY` |
| [ADR-007](adr/ADR-007-connector-compatibility-java17.md) | Superseded by ADR-013 (was: connectors on Java 17) |
| [ADR-008](adr/ADR-008-authentication-bff-and-agent-tokens.md) | Backend-for-frontend sessions; opaque connector tokens |
| [ADR-009](adr/ADR-009-single-tenant-per-install.md) | One organization per installation |
| [ADR-010](adr/ADR-010-hybrid-persistence-jpa-and-jdbc.md) | JPA for aggregates, `JdbcClient` for high-volume paths |
| [ADR-011](adr/ADR-011-control-limited-to-defined-jobs.md) | Control can only act on jobs that already exist |
| [ADR-012](adr/ADR-012-detect-double-runs-app-owns-locking.md) | Jobplane detects double runs; the application owns the lock |
| [ADR-013](adr/ADR-013-connector-compatibility-java11.md) | Connectors on Java 11 and Spring Boot 2.7+; server and Kubernetes agent on Java 25 |
| [ADR-014](adr/ADR-014-one-version-number-and-compatibility.md) | One version number for everything; connectors of any age keep working |
| [ADR-015](adr/ADR-015-each-schedulers-own-code-for-due-times.md) | Each scheduler's own code works out when its jobs are due |
| [ADR-016](adr/ADR-016-api-contracts-written-by-hand.md) | API contracts are written by hand, before the code |

All decisions are **Proposed** until the idea is committed to.
