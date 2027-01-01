# ADR-002: PostgreSQL is the only infrastructure dependency

## Status
Proposed

## Date
2026-12-17

## Context
Self-hosters want to run as few moving parts as possible. Jobplane needs durable storage, time-series summaries, work distribution between server replicas, cross-replica wake-ups for long-polls, HTTP sessions, and a persistent event log. First-release targets are 5,000 jobs and 1,000 events per second.

## Decision
Use PostgreSQL 16 or later for everything:

- relational data and time-partitioned run, summary, log and audit tables;
- `FOR UPDATE SKIP LOCKED` to share evaluator and command work between replicas;
- `LISTEN/NOTIFY` to wake long-polls on other replicas;
- Spring Session JDBC for browser sessions;
- Spring Modulith's JDBC event publication log.

## Alternatives Considered

### Kafka for ingest
- Pros: very high throughput, replay.
- Cons: a second system to run and secure; overkill at 1,000 events per second.
- Rejected: PostgreSQL handles the target load with batching.

### Redis for sessions and pub/sub
- Pros: simple fan-out, fast sessions.
- Cons: another dependency; pub/sub is fire-and-forget.
- Rejected: `LISTEN/NOTIFY` and Spring Session JDBC cover the need.

### TimescaleDB for summaries
- Pros: automatic partitioning, compression, continuous aggregates.
- Cons: an extension that some managed PostgreSQL services don't offer.
- Rejected for now: native partitioning is enough. Revisit if summary volume grows.

## Consequences
- Vertical scaling sets the ceiling, around several thousand events per second. Revisit above 10,000.
- The server must maintain partitions (create ahead, drop expired).
- Each replica holds one dedicated connection for `LISTEN`.
- Operators back up one database and get everything.
