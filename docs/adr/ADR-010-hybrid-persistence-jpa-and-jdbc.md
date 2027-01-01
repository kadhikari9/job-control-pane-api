# ADR-010: JPA for aggregates, JdbcClient for high-volume paths

## Status
Proposed

## Date
2026-12-17

## Context
Most tables hold slowly changing aggregates with behaviour: environments, services, job definitions, alerts, commands, channels, tokens and role bindings. A few paths are high-volume and PostgreSQL-specific: batch ingest with `ON CONFLICT` upserts, array arithmetic on histograms, `SKIP LOCKED` claims, advisory locks, partition DDL and `NOTIFY`. Hibernate handles the first group well and the second poorly.

## Decision
- Spring Data JPA (Hibernate) for aggregates with low write rates.
- Spring's `JdbcClient` with explicit, parameterized SQL for ingest, summaries, in-flight runs, work claims, maintenance and notifications.
- Each repository states which style it uses in its Javadoc. Both are tested against a real PostgreSQL instance.

## Alternatives Considered

### JPA everywhere
- Pros: one style.
- Cons: awkward or impossible for upserts, `SKIP LOCKED`, array functions and partition DDL; overhead at 1,000 events per second.
- Rejected.

### jOOQ
- Pros: type-safe SQL, excellent PostgreSQL support.
- Cons: another dependency and a code-generation step.
- Rejected for now: the hot paths are few enough for plain SQL.

### Spring Data JDBC everywhere
- Pros: simpler than JPA.
- Cons: still no help for the PostgreSQL-specific statements; less convenient for the aggregates.
- Rejected.

## Consequences
- Two persistence styles in one codebase, kept apart by module and documented.
- All SQL stays parameterized. No string concatenation, ever.
- Integration tests must cover every hand-written statement, including concurrent claims.
