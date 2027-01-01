# Design

## Context

See `proposal.md` for the reasons and `specs/` for the behaviour. Nothing is built yet.

The finished product is described in the [low-level design](../../../docs/low-level-design.md) (LLD). This change builds one thin part of it. So this document only says what's different from the LLD, and what the LLD leaves open. Everything else is done as the LLD says.

## Goals / Non-Goals

**Goals:**

- One path works all the way: from a real app, through the server and PostgreSQL, to the page.
- What's expensive to change later is right from the start: the messages of the connectors, and the rule that every report counts once.
- We find out early whether one starter really works with Spring Boot 2.7 to 4 without disturbing the app.

**Non-Goals:**

- The speed that the finished product needs. There's no load test yet.
- A page that looks finished. It has to be clear and usable, not beautiful.
- Container images and a release.

## Decisions

### 1. A thin path first, not one module after the other

Each group of tasks adds the next piece of the path. The alternative was to finish the server first and then the connector. But then we'd find out at the very end whether they fit together.

### 2. The contract files come before the code

Both APIs are written by hand in `contracts/openapi/`, and tests compare the code with them. [ADR-016](../../../docs/adr/ADR-016-api-contracts-written-by-hand.md) has the reasons and the alternatives.

### 3. Only what this change needs

Tables, columns and steps that nothing uses yet are left out. Each comes with the change that needs it:

| In the finished product | In this change | Comes with |
|---|---|---|
| People sign in, and every endpoint checks their role ([§12](../../../docs/low-level-design.md#12-security-implementation)) | Nobody signs in, and only the same computer gets in (decision 6) | `add-sign-in`, the next change |
| Tokens can have an end date, and can be revoked ([§12.2](../../../docs/low-level-design.md#122-agent-tokens)) | A token has a name and belongs to an environment | `add-sign-in` |
| Tokens have scopes | Every token may report jobs and runs | Pausing a job |
| An audit trail says who changed what ([§10.13](../../../docs/low-level-design.md#1013-audit-trail)) | None, because there's no name to write down | `add-audit-trail`, right after `add-sign-in` |
| Connectors poll, so the server notices when one goes silent ([§10.7](../../../docs/low-level-design.md#107-agent-liveness-and-silent-services)) | They register when the app starts and when the server asks for it | Noticing crashed apps |
| Of very frequent jobs, only some runs are kept, plus totals ([§10.2](../../../docs/low-level-design.md#102-sampling-decision)) | Every run gets a row | Keeping the history small |
| The run tables are split by day, and old days are dropped | One plain table, and nothing is deleted | Keeping the history small |
| `job_activity` holds the latest run of each job | The query looks it up, with an index | Alerts |
| Every instance has its own state of each job (`agent_job_state`) | An instance belongs to one service, and the latest registration counts | Pausing a job |
| The server reads cron expressions and works out when a job is due ([§10.5](../../../docs/low-level-design.md#105-missed-runs)) | It stores them as text | Missed runs |
| Saves lock the jobs in a fixed order, and run again after a deadlock ([§10.14](../../../docs/low-level-design.md#1014-lock-order-and-deadlocks)) | Not needed: a registration locks its service first, and two instances never report the same run | Alerts |
| Health and metrics have a port of their own ([§14](../../../docs/low-level-design.md#14-observability)) | Only the health check, on the same port | The container image |

The alternative was to create the complete schema at once. It's all designed already. But most of its 22 tables would stay empty for a long time, and nobody could tell whether they really work.

### 4. Seven tables

They're one Flyway migration. Names and types are the same as in [LLD §5](../../../docs/low-level-design.md#5-database-schema). As long as there's no release, each change adds a migration of its own, and the database can be thrown away. Before the first release, they're merged into one.

```sql
CREATE TABLE environment (
    id    uuid         PRIMARY KEY,
    name  varchar(64)  NOT NULL UNIQUE CHECK (name ~ '^[a-z0-9][a-z0-9-]{0,62}$')
);

CREATE TABLE agent_token (
    id              uuid          PRIMARY KEY,
    environment_id  uuid          NOT NULL REFERENCES environment (id),
    name            varchar(128)  NOT NULL,
    token_hash      bytea         NOT NULL UNIQUE        -- SHA-256, never the token itself
);

CREATE TABLE service (
    id              uuid          PRIMARY KEY,
    environment_id  uuid          NOT NULL REFERENCES environment (id),
    name            varchar(128)  NOT NULL,
    UNIQUE (environment_id, name)
);

CREATE TABLE agent (                                     -- one running copy of an app
    id                 uuid          PRIMARY KEY,
    environment_id     uuid          NOT NULL REFERENCES environment (id),
    service_id         uuid          NOT NULL REFERENCES service (id),
    instance_id        uuid          NOT NULL,
    connector_type     varchar(32)   NOT NULL CHECK (connector_type ~ '^[A-Z][A-Z0-9_]*$'),
    connector_version  varchar(32)   NOT NULL,
    host               varchar(255)  NOT NULL,
    attributes         jsonb         NOT NULL,
    UNIQUE (environment_id, instance_id)
);

CREATE TABLE job (
    id                uuid          PRIMARY KEY,
    service_id        uuid          NOT NULL REFERENCES service (id),
    job_key           varchar(512)  NOT NULL,
    display_name      varchar(256)  NOT NULL,
    source_type       varchar(32)   NOT NULL CHECK (source_type ~ '^[A-Z][A-Z0-9_]*$'),
    schedule_kind     varchar(16)   NOT NULL CHECK (schedule_kind IN ('CRON', 'FIXED_DELAY', 'FIXED_RATE', 'NONE')),
    cron_expression   varchar(128),
    cron_dialect      varchar(16)   CHECK (cron_dialect IN ('SPRING', 'QUARTZ', 'UNIX')),
    time_zone         varchar(64),
    interval_ms       bigint,
    untracked_reason  varchar(16)   CHECK (untracked_reason IN ('METHOD_CLOSED', 'CLASS_CLOSED', 'REACTIVE', 'OTHER')),
    UNIQUE (service_id, job_key),
    CONSTRAINT job_schedule_shape CHECK (
           (schedule_kind = 'CRON' AND num_nonnulls(cron_expression, cron_dialect, time_zone) = 3 AND interval_ms IS NULL)
        OR (schedule_kind IN ('FIXED_DELAY', 'FIXED_RATE') AND interval_ms > 0
            AND num_nonnulls(interval_ms, cron_expression, cron_dialect, time_zone) = 1)
        OR (schedule_kind = 'NONE' AND num_nonnulls(cron_expression, cron_dialect, time_zone, interval_ms) = 0))
);

CREATE TABLE run (
    id             uuid           PRIMARY KEY,           -- made by the connector
    job_id         uuid           NOT NULL REFERENCES job (id),
    agent_id       uuid           NOT NULL REFERENCES agent (id),
    status         varchar(16)    NOT NULL CHECK (status IN ('RUNNING', 'SUCCEEDED', 'FAILED', 'INTERRUPTED')),
    started_at     timestamptz    NOT NULL,
    finished_at    timestamptz,
    duration_ms    bigint         CHECK (duration_ms >= 0),
    host           varchar(255)   NOT NULL,
    error_type     varchar(256),
    error_message  varchar(2048),                        -- secrets are already removed
    CONSTRAINT run_shape CHECK (
           (status = 'RUNNING' AND finished_at IS NULL AND duration_ms IS NULL)
        OR (status <> 'RUNNING' AND finished_at IS NOT NULL AND duration_ms IS NOT NULL))
);
CREATE INDEX run_job_started_idx ON run (job_id, started_at DESC, id DESC);

CREATE TABLE ingest_batch (                              -- the last batch of each instance
    agent_id      uuid    PRIMARY KEY REFERENCES agent (id),
    batch_seq     bigint  NOT NULL CHECK (batch_seq > 0),
    request_hash  bytea   NOT NULL                       -- SHA-256 of the request body
);
```

- **`attributes`, `connector_type` and `connector_version`** aren't shown anywhere yet. They're stored all the same, because "which version of the connector was that?" is the first question when something looks wrong.
- **The latest run** comes from a lateral join, which reads one entry of `run_job_started_idx` for each job. The query picks the 50 jobs of the page first, in a subquery. Otherwise, PostgreSQL would look up the latest run of every job there is, and only then throw most of them away.

### 5. How a batch is saved

This is [LLD §10.1](../../../docs/low-level-design.md#101-event-batch-ingest) without everything that belongs to alerts, totals and polls:

```text
check the token, the version header, the size of the body, the number of events   -- 401, 400, 413, 400
in one transaction:
    agent = the instance with this agentId, in the token's environment           -- otherwise 404
    claim the batch number (the statement in §10.1, without received_at)         -- otherwise 202 duplicate, 409 or 422
    jobs  = the jobs that the events name, if they belong to the agent's service
    for each event, in order:
        a field is missing, or has a value that's unknown   → reject it: INVALID_EVENT
        it happened outside the allowed time                → reject it: TIMESTAMP_OUT_OF_RANGE
        its job isn't in jobs                               → reject it: UNKNOWN_JOB, and ask for a new registration
        remove secrets from its error, and shorten it afterwards
        save the run with the statement below
        if no row has changed and the run belongs to another job → reject it: INVALID_EVENT
answer 202, with the rejected events
```

```sql
INSERT INTO run AS r (id, job_id, agent_id, status, started_at, finished_at, duration_ms, host, error_type, error_message)
VALUES (:id, :jobId, :agentId, :status, :startedAt, :finishedAt, :durationMs, :host, :errorType, :errorMessage)
ON CONFLICT (id) DO UPDATE SET
    status = EXCLUDED.status, finished_at = EXCLUDED.finished_at, duration_ms = EXCLUDED.duration_ms,
    error_type = EXCLUDED.error_type, error_message = EXCLUDED.error_message
WHERE r.job_id = EXCLUDED.job_id          -- a token can't touch a run of somebody else
  AND r.status = 'RUNNING'                -- a run ends only once
  AND EXCLUDED.status <> 'RUNNING';       -- a late start changes nothing
```

One statement covers every order in which events can arrive, so the code needs no cases for it. The tables and this statement have been tried out on PostgreSQL 16, also with the same batch arriving twice at the same moment. The time limits for the database are needed from the start ([LLD §10.15](../../../docs/low-level-design.md#1015-database-time-limits)). Without them, an outage doesn't end in a `503`, and the connector waits for nothing.

### 6. Who can reach the server

Until `add-sign-in`, everyone who reaches the server may do everything. Three things keep others out, and none of them has a setting:

1. **The server listens on `127.0.0.1` only.** This is set in the code. If `server.address` names any other address, the server doesn't start.
2. **It answers only to the names `localhost` and `127.0.0.1`.** A page on another website can point a name of its own at `127.0.0.1` (*DNS rebinding*), and the browser would then let it read everything. Spring Security's `StrictHttpFirewall` checks the name with `setAllowedHostnames`. Its refusal goes through the same error handler as everything else, so it has the usual form.
3. **It reads only JSON, and allows no other website to call it (no CORS).** A browser then doesn't let a page of another website send such a request.

The filter chains of [LLD §12.1](../../../docs/low-level-design.md#121-filter-chains) are there from the start: one for `/connect/**` that checks the token, one for `/api/**` and the page, and one that refuses everything else. So `add-sign-in` only has to close the second one.

The alternative was a single password from a setting. That's quickly done, but it would be thrown away with the next change, and until then it looks like protection that isn't there.

This has a consequence: in a container, nobody could reach the server from outside. So in this change, only PostgreSQL runs in Docker, and the server runs directly on the computer.

### 7. One thread in the connector

In [LLD §11.1](../../../docs/low-level-design.md#111-connector-core), one thread sends events, and another one polls and registers. Without polls, one is enough: `jobplane-shipper` registers first and then sends one batch after the other. If it has to register again, it does that in between. So the two can't get in each other's way, and nothing has to be locked. When polls come, registering moves to the second thread.

Job threads only put events into the buffer. They never wait, and they never see an exception from Jobplane.

### 8. One set of tests for three versions of Spring Boot

The tests of the starter exist once. Three small Maven modules run them, and differ only in their versions:

| Module | Java | Spring Boot |
|---|---|---|
| `starter-tests/boot-2.7` | 11 | 2.7 |
| `starter-tests/boot-3.5` | 17 | 3.5 |
| `starter-tests/boot-4.2` | 25 | 4.2 |

Maven starts each one's tests with the right JDK (`jdkToolchain` in the Surefire plugin), so all three run in one build. The alternative was one build for each version on GitHub only. But then nobody would notice on their own computer that they've broken the oldest one.

### 9. The page

React, TypeScript and TanStack Query, built with Vite into one file that the server delivers ([LLD §16.5](../../../docs/low-level-design.md#165-the-ui-during-an-upgrade)). Two things are simpler for now:

- **No router library.** There are two addresses, `/` and `/jobs/{jobId}`, and a small hook can tell them apart.
- **Types written by hand.** The page needs about 50 lines of them. The usual generator, `openapi-typescript`, works only with TypeScript 5, and the current version is 7. Instead, the page's tests get their data from the examples in the contract. If a field changes there, a test fails.

It asks for new data every 10 seconds while it's visible. The alternative was a connection that stays open, so the server could send changes at once. That's more work on both sides, and nobody needs to see a run within a second.

### 10. Every scenario has a test with its name

A test's display name says which scenario it proves, for example `history / List the runs of a job / No runs yet`. So a small script can list the scenarios that no test covers. Without that, nobody would notice a forgotten one among about 120.

### 11. PostgreSQL for development and tests

`compose.yaml` starts PostgreSQL 16, the oldest version that Jobplane supports, on port 5433, so it doesn't get in the way of another one. It can only be reached from the same computer. Tests use a database of their own and empty its tables before each test. The password comes from a file that isn't in the repository.

## Corrections to the design documents

Writing the contracts has shown these gaps. They're corrected in this change:

| Where in the LLD | What was wrong | How it is now |
|---|---|---|
| [§5](../../../docs/low-level-design.md#5-database-schema), table `agent` | `instance_id` was unique across all environments. With the ID of another environment's instance, a token could take it over or cause an error | It's unique within its environment |
| [§5](../../../docs/low-level-design.md#5-database-schema), table `run` | The duration wasn't stored, although the connector measures it exactly | There's a column `duration_ms` |
| [§5](../../../docs/low-level-design.md#5-database-schema), table `job` | Every job needed a time zone, although it means nothing for a fixed interval | Only cron jobs have one |
| [§6](../../../docs/low-level-design.md#6-connector-protocol-contract) | The version was in the header and again in the registration | It's only in the header |
| [§6](../../../docs/low-level-design.md#6-connector-protocol-contract) | It didn't say what a warning looks like, or what happens if a registration has the same key twice | The contract says both |
| [§6](../../../docs/low-level-design.md#6-connector-protocol-contract), [§8](../../../docs/low-level-design.md#8-error-handling) | Too many events in a batch ended in a `413` | That's a `400`. A `413` means more than 1 MB |
| [§7](../../../docs/low-level-design.md#7-management-api-contract) | The latest run of a job was two separate fields | It's one object, as it already was for each instance |
| [§10.1](../../../docs/low-level-design.md#101-event-batch-ingest) | A run wasn't tied to its job. Whoever knew the ID of another environment's run could end it | The statements change a run only for the same job |
| [§11.1](../../../docs/low-level-design.md#111-connector-core) | If the server left out a job, each of its runs would have led to a new registration, once a minute and forever | The connector doesn't report these runs |

## Risks / Trade-offs

- [The starter changes how an app behaves] → It's off until someone turns it on. The same tests run in three versions of Spring Boot, and group 2 of the tasks tries it with the real ShedLock before anything is built on it.
- [Someone uses this version as if it were finished] → It can't be reached from other computers, and there's no release.
- [Every run is stored, and nothing is deleted] → A job that runs every 5 seconds adds about 17,000 rows a day, which takes about 5 MB. That's fine for weeks, and the database can be thrown away.
- [A crashed app leaves runs that are "running" forever] → The proposal says so, and the README will too. Noticing crashed apps is one of the next changes.
- [Code and contract drift apart] → Every test that calls the server also checks the request and the answer against the contract.
- [The page asks again and again] → One request every 10 seconds, and none while nobody is looking.

## Migration Plan

Nothing is installed anywhere yet, so there's nothing to migrate. Until the first release, whoever tries it out throws the database away when it changes.

## Open Questions

- Which name does a job get if its class has a very long one? The starter shortens it to 256 characters. Whether the beginning or the end matters more shows when we see real names.
