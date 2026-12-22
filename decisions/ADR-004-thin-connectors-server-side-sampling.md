# ADR-004: Thin connectors; the server decides what to store

## Status
Proposed

## Date
2026-12-17

## Context
Connectors will exist in several languages, some written by the community. Some jobs run every few seconds: a 5-second job runs about 17,000 times a day. Storing one row per run for such jobs would dominate storage, but their failures and slow runs still matter.

## Decision
Connectors report every run event, batched (up to 200 events or every second). The server decides what to keep:

- per-minute summaries (counts and a duration histogram) for every job;
- every run for jobs that run at most once a minute;
- for more frequent jobs, only failures, slow runs, manual runs and one success per 10-minute window.

## Alternatives Considered

### Aggregate in the connectors
- Pros: less network traffic and ingest load.
- Cons: the same logic in every language; sampling settings must be pushed to connectors; community adapters get harder to write.
- Rejected: connector simplicity matters more than bandwidth at the target scale.

### Store every run
- Pros: simplest model, full history.
- Cons: storage grows by millions of rows a day for a few hundred frequent jobs.
- Rejected: summaries answer the questions people actually ask.

## Consequences
- Ingest handles about 400 events per second at the targets, within PostgreSQL's reach with batching.
- Sampling rules change in one place, without connector releases.
- A new language connector needs only HTTP and JSON: register, send events, long-poll.
- Run history for frequent jobs is sampled, which the UI must make clear.
