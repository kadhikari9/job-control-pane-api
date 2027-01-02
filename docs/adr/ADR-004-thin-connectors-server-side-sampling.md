# ADR-004: Thin connectors; the server decides what to store

## Status
Proposed

## Date
2026-12-17

## Context
Connectors will exist in several languages, some written by the community. Some jobs run every few seconds: a 5-second job runs about 17,000 times a day. Storing one row per run for such jobs would dominate storage, but their failures and slow runs still matter.

## Decision
Connectors report every run event, batched (up to 200 events or every second). The server decides what to keep:

- per-minute summaries (counts, and how long the runs took) for every job;
- every run for jobs that run at most once a minute;
- for more frequent jobs, a few runs out of every 10 minutes: the first 3 that failed, the first 3 that were slow, and one normal one. Manual and lost runs are always kept;
- the logs of these picked runs, for every job. The answer to a batch says which logs the server wants, so connectors don't upload the others.

## Alternatives Considered

### Aggregate in the connectors
- Pros: less network traffic and ingest load.
- Cons: the same logic in every language; sampling settings must be pushed to connectors; community adapters get harder to write.
- Rejected: connector simplicity matters more than bandwidth at the target scale.

### Store every run
- Pros: simplest model, full history.
- Cons: storage grows by millions of rows a day for a few hundred frequent jobs.
- Rejected: summaries answer the questions people actually ask.

### Keep every failed run and its log
- Pros: no failure is missing from the history.
- Cons: a job that fails every 5 seconds on two instances leaves 35,000 rows and 570 MB of logs a day. If a database that many jobs share goes down, they all do that at once, and the disk is full within hours.
- Rejected: the first failures show the cause, and the summaries count the rest.

## Consequences
- Ingest handles about 400 events per second at the targets, within PostgreSQL's reach with batching.
- Sampling rules change in one place, without connector releases.
- A new language connector needs only HTTP and JSON: register, send events, long-poll, and upload the logs it's asked for. It needs no new version of the server either, because the server has no list of connectors or kinds of jobs ([ADR-014](ADR-014-one-version-number-and-compatibility.md)).
- Run history for frequent jobs is a selection, also of their failed runs. The UI must make that clear.
- However often a job fails, it adds about 100 MB of logs at most, at 16 KB each.
