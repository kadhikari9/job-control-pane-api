# Jobplane: high-level design

_Status: draft for review · 2026-12-17_

Companion documents: [system architecture](system-architecture.md) · [low-level design](low-level-design.md) · [decisions](adr/)

## 1. Scope

This document breaks the system into modules, defines the domain model, outlines both APIs, and walks through the main flows, detection rules, storage strategy, control guarantees, access model and capacity. Exact schemas, payloads and algorithms are in the [low-level design](low-level-design.md).

## 2. Domain model

### 2.1 Concepts

| Concept | Meaning |
|---|---|
| Environment | A deployment stage, such as `dev`, `sit` or `prod`. Top-level grouping; tokens and permissions are scoped to it |
| Service | A deployable application within an environment, such as `billing-api` in `prod` |
| Connector | A kind of integration, such as the Spring starter, the Kubernetes agent, the check-in API or `jobctl`. One for another language or platform needs no change to the server ([§4](#4-connector-protocol)) |
| Agent (instance) | One running connector instance, such as one pod of `billing-api` with the starter, or one Kubernetes agent. Identified by an instance ID plus OpenTelemetry-style attributes: host, pod, node, process ID, service version |
| Job | A scheduled unit of work, identified by `(service, jobKey)` |
| Run | One execution of a job, recording the instance that ran it, a status (`RUNNING`, `SUCCEEDED`, `FAILED`, `INTERRUPTED`, `LOST`, `SKIPPED`) and an end reason ([§6.7](#67-an-instance-crashes-mid-run)) |
| Capability | What a connector can do to a job: `PAUSE`, `TRIGGER`, `TARGETED_TRIGGER` (run now on a chosen instance), `RESCHEDULE`, `CANCEL`. Watching needs none |
| Desired state | What Jobplane wants for a job (paused or not, schedule override). Agents reconcile toward it |
| Actual state | What each agent reports it applied |
| Command | A one-shot instruction (`TRIGGER`, `CANCEL_RUN`) that exactly one agent claims |
| Finding | A condition detected by a rule, such as a missed run |
| Alert | The user-facing record of a finding, with its own lifecycle and notifications |
| Frequency class | `HIGH` when a job runs more often than once a minute, otherwise `NORMAL`. Drives storage ([§8](#8-run-storage-and-sampling)) |
| Concurrency | `SINGLE_EXPECTED` (default) when a job should run once per fire across all copies; `ALLOWED` when every copy may run it safely, such as a work-queue job claiming rows with `SKIP LOCKED` |
| Single-run guard | What stops a job running on two copies at once: ShedLock, clustered Quartz, the CronJob controller, or a guard the team declares. Quartz's `@DisallowConcurrentExecution` alone isn't one ([§7](#7-detection-rules)) |
| Work group | Jobs in different services that do the same work, linked by a shared `workKey`. Checked for double runs as if they were one job |

### 2.2 Job identity

A job is identified by its service and a key that the connector derives:

| Source | `jobKey` | Example |
|---|---|---|
| Spring `@Scheduled` | `<fully qualified class>#<method>`, or `@JobplaneJob(key = …)` | `com.example.billing.InvoiceSweeper#sweep` |
| Quartz | `<job group>.<job name>` | `reports.nightly-ledger` |
| Kubernetes CronJob | `<namespace>/<cronjob name>` | `billing/ledger-export` |
| Check-in API, `jobctl` | A slug chosen by the user (`[a-z0-9._-]{1,128}`) | `nightly-report` |
| A connector for another platform | A name of its choice that stays the same, such as the ID of an APScheduler job in Python | `sync-invoices` |

Renaming a class or method changes the key and creates a new job. The old one goes `STALE`, and is still checked until someone removes it ([§6.1](#61-registration-and-discovery)). `@JobplaneJob(key = …)` keeps identity across renames. Better rename handling is an open question for the specs.

Every copy of a service reports the same key for the same job, so three pods of `billing-api` show up as one job reported by three agents. That's what makes double runs visible ([§7.1](#71-double-runs)).

Jobs in *different* services can do the same work, for example an old and a new service both closing invoices during a migration. Their keys differ, so Jobplane can't link them on its own. A shared **work key** links them into a work group, set with `@JobplaneJob(workKey = "invoice-close-day")`, the CronJob annotation `jobplane.io/work-key`, or job settings in the UI. If the code and the UI say different things about a job, the UI counts ([LLD §6.1](low-level-design.md#61-registration)). A work key names one group within an environment and matches `[a-z0-9._-]{1,128}`.

For Kubernetes, the service defaults to the first label found among `app.kubernetes.io/part-of`, `app.kubernetes.io/name` and `app`, and falls back to the namespace. The annotation `jobplane.io/service` overrides it.

### 2.3 Entities

The main tables, in three groups. On the lines, a fork means *many*, a circle means *possibly none*, and a double bar means *exactly one*. [System architecture §7.2](system-architecture.md#72-logical-data-model) shows the main columns and explains every table.

**What exists**

```mermaid
erDiagram
    ENVIRONMENT ||--o{ AGENT_TOKEN : issues
    ENVIRONMENT ||--o{ SERVICE : contains
    ENVIRONMENT ||--o{ AGENT : connects
    SERVICE ||--o{ JOB : owns
    SERVICE }o--o{ AGENT : "reported by"
    JOB ||--o{ AGENT_JOB_STATE : "applied by"
    AGENT ||--o{ AGENT_JOB_STATE : applies
```

**What ran**

```mermaid
erDiagram
    JOB ||--|| JOB_ACTIVITY : "hot state"
    JOB ||--o{ RUN_IN_FLIGHT : "running now"
    JOB ||--o{ RUN : "history (sampled)"
    JOB ||--o{ RUN_ROLLUP_MINUTE : summarized
    RUN ||--o| RUN_LOG : "log excerpt"
```

**What people asked for, and what went wrong**

```mermaid
erDiagram
    JOB ||--o{ COMMAND : receives
    JOB |o--o{ ALERT : raises
    SERVICE ||--o{ ALERT : raises
    ALERT ||--o{ NOTIFICATION_DELIVERY : "sent as"
    NOTIFICATION_CHANNEL ||--o{ NOTIFICATION_DELIVERY : delivers
    NOTIFICATION_CHANNEL ||--o{ NOTIFICATION_ROUTE : "target of"
```

Two design choices show up here:

- **Definition and hot state are separate.** `JOB` changes rarely; `JOB_ACTIVITY` changes on every run. Keeping them apart avoids rewriting the wide job row thousands of times a day.
- **In-flight runs have their own small table.** It powers overrun and duplicate detection without storing every run of high-frequency jobs.

## 3. Server modules

`jobplane-server` is one deployable split into Spring Modulith modules ([ADR-003](adr/ADR-003-modular-monolith-server.md)). Modules talk through public service interfaces or domain events. Cycles fail the build.

```mermaid
flowchart LR
    ingest["ingest"] --> catalog["catalog"]
    ingest --> detection["detection"]
    control["control"] --> catalog
    history["history"] --> catalog
    maintenance["maintenance"] --> catalog
    detection --> catalog
    detection -. "FindingRaised<br/>FindingCleared" .-> alerting["alerting"]
    alerting -. "AlertOpened<br/>AlertResolved" .-> notification["notification"]
    subgraph every["Serve every module"]
        access["access<br/>checks each request"]
        audit["audit<br/>records each change"]
    end
    catalog ~~~ access
    catalog ~~~ audit
```

Solid arrows are synchronous calls to a module's API. Dotted arrows are domain events. To keep the picture readable, the events that `audit` listens to aren't drawn: they come from `catalog`, `control`, `alerting`, `notification` and `access` ([LLD §10.13](low-level-design.md#1013-audit-trail)). `detection` also listens to `JobRemoved` from `catalog`. `access` (security) and `shared` (errors, time, due times, IDs) are used by all modules. `detection` never calls `ingest` or `alerting`: where it needs something from them, it declares a small interface that they implement ([LLD §3](low-level-design.md#3-server-package-structure)).

| Module | Responsibility | Publishes |
|---|---|---|
| `catalog` | Environments, services, agents, jobs; reconciles discovered jobs with stored ones | `JobDiscovered`, `JobStale`, `JobRemoved`, `AgentRegistered`, `ConfigurationChanged` |
| `ingest` | Connector API: registration, event batches, check-ins, run logs. Applies sampling and writes runs and summaries | None at high volume ([§8](#8-run-storage-and-sampling)) |
| `control` | Desired state, commands, long-poll instructions, `LISTEN/NOTIFY` wake-ups | `DesiredStateChanged`, `CommandRequested`, `CommandCompleted` |
| `detection` | Time-driven rules (evaluator) and event-driven rules (called by `ingest`) | `FindingRaised`, `FindingCleared` (on change only) |
| `alerting` | Alert lifecycle: open, acknowledge, resolve, one active alert per job and type | `AlertOpened`, `AlertAcknowledged`, `AlertResolved` |
| `notification` | Channels, routes, senders, one stored row per message (Transactional Outbox), SSRF guard | `ConfigurationChanged` |
| `history` | Read side: runs, run logs, per-minute and per-hour statistics | None |
| `access` | OIDC login, JWT validation, agent tokens, role bindings, permission checks, ending sign-ins | `AgentTokenCreated`, `AgentTokenRevoked`, `SignInsEnded`, `ConfigurationChanged` |
| `audit` | Writes audit events by listening to domain events | None |
| `maintenance` | Partitions, retention, minute-to-hour downsampling, learned durations, marking stale jobs, submitting unfinished events again | None |

High-volume run signals never travel as persisted events. `ingest` calls `detection` directly inside its transaction, and detection only publishes when a finding changes state. That keeps the event log small.

## 4. Connector protocol

All connector endpoints live under `/connect/v1` and use `Authorization: Bearer jp_agt_…`. Full payloads are in [LLD §6](low-level-design.md#6-connector-protocol-contract).

| Endpoint | Purpose | Idempotency |
|---|---|---|
| `POST /connect/v1/registrations` | Agent says hello: service, instance attributes (OpenTelemetry names), connector type and version, whether its runs go on without it, discovered jobs and their capabilities, and runs still in progress. Returns `agentId`, the desired state for its jobs, and the current state sequence | Same `instanceId` returns the same `agentId` |
| `POST /connect/v1/event-batches` | Run events (`RUN_STARTED`, `RUN_FINISHED`, `RUN_SKIPPED`), job state reports (`JOB_STATE`), and replica hints from the Kubernetes agent (`SERVICE_TOPOLOGY`). The answer names the runs whose logs the server wants | Each instance numbers its batches (`batchSeq`), and each number is stored once; run rows upserted by `(runId, startedAt)` |
| `POST /connect/v1/agents/{agentId}/polls` | Long-poll (30 s) for desired-state changes and claimable commands. Also the agent's heartbeat | Desired state is level-based; commands are claimed once |
| `PUT /connect/v1/commands/{commandId}/result` | Agent reports a command's outcome | Repeating the same result is a no-op |
| `PUT /connect/v1/runs/{runId}/log` | Uploads a redacted log excerpt (64 KB max) that the server has asked for | Replace semantics |
| `DELETE /connect/v1/agents/{agentId}` | Graceful shutdown: the instance signs off and is `GONE` at once | Idempotent |
| `POST /connect/v1/check-ins` | Simplest integration: report `STARTED`, `SUCCEEDED` or `FAILED` for a job by slug | Safe to retry only with `runId`; documented as such |

Protocol rules:

- Every request carries `Jobplane-Protocol-Version`. Registration returns the versions the server supports.
- Connectors choose the names for their own type and for the kinds of jobs they find. The server has no list of them. What it has to know about a job, such as what people can do with it, is in fields of its own. So a connector for another language or platform works without a new version of the server ([LLD §6](low-level-design.md#6-connector-protocol-contract)).
- Changes within v1 are additive. Connectors ignore unknown fields, and the server rejects unknown event types per event without failing the batch.
- Every connector that speaks v1 works with every server that offers v1, however old it is. A v2 would run next to v1 for at least two years ([LLD §16.1](low-level-design.md#161-versions)).
- Connectors generate run IDs (UUIDv7) so that every event for one run carries the same ID and start time.
- A registration runs out after 90 s without a poll. The connector is then told to register again and gets a fresh copy of its settings. That's how every instance recovers after an outage or a database restore ([LLD §10.12](low-level-design.md#1012-registering-again-outages-and-restores)).
- When the list of jobs changes while a connector is running, it registers again with the new list within about a minute.
- A connector sends a batch again until the server has stored it. It drops one only if the server refuses it as invalid or fails on it ten times, because one bad batch would otherwise hold up every report behind it. Single events that the server turns down aren't sent again either ([LLD §11.1](low-level-design.md#111-connector-core)).
- Errors use one shape everywhere ([LLD §8](low-level-design.md#8-error-handling)).

## 5. Management API

Used by the UI (session cookie) and by automation (JWT). Base path `/api/v1`. Lists are paginated (`page`, `size`, `sort`) and return `{ data, page }`. Full contract in [LLD §7](low-level-design.md#7-management-api-contract).

The last column names the role that's needed in the environment concerned. An `OPERATOR` and an `AUDITOR` can also do what a `VIEWER` can, and an `ADMIN` can do everything ([§10](#10-access-model)).

| Resource | Operations | Role |
|---|---|---|
| `/me` | `GET` who the caller is for Jobplane, and their roles | None, but signed in or with a valid JWT |
| `/environments` | `GET` list, `POST` create, `PATCH` display name and whether it's production, `DELETE` one that nothing has ever belonged to | View: `VIEWER`; change: `ADMIN` for all environments |
| `/services` | `GET` list with health roll-up | `VIEWER` |
| `/jobs`, `/jobs/{id}` | `GET` list with filters, `GET` detail, `PATCH` settings (owner, grace, max duration, concurrency, work key, mute), `DELETE` to remove a job that's gone for good | View: `VIEWER`; settings and removal: `OPERATOR` |
| `/jobs/{id}/desired-state` | `GET` with per-instance convergence, `PUT` pause or schedule override (requires `If-Match`) | View: `VIEWER`; change: `OPERATOR` |
| `/jobs/{id}/commands` | `POST` run now (optionally on a chosen instance) or cancel (requires `Idempotency-Key`) | `OPERATOR` |
| `/jobs/{id}/instances` | `GET` every instance reporting the job: what it's running now, its last run and outcome, its counts, and gone instances from the last 7 days | `VIEWER` |
| `/commands/{id}` | `GET` status | `VIEWER` |
| `/jobs/{id}/runs`, `/runs/{id}` | `GET` history (filterable by instance) and detail | `VIEWER` |
| `/runs/{id}/log` | `GET` log excerpt | `VIEWER`, or `OPERATOR` in production environments |
| `/jobs/{id}/stats` | `GET` time series (minute or hour steps) | `VIEWER` |
| `/alerts`, `/alerts/{id}` | `GET` list and detail, `PATCH` acknowledge or resolve (requires `If-Match`) | View: `VIEWER`; change: `OPERATOR` |
| `/alerts/{id}/deliveries` | `GET` the messages about an alert, with their status and last error | `VIEWER` |
| `/agents` | `GET` connected instances, versions, last seen, clock skew | `VIEWER` |
| `/agent-tokens` | `GET`, `POST` (token shown once), `DELETE` (revoke) | View: `AUDITOR`; change: `ADMIN` |
| `/notification-routes` | `GET`, `POST`, `DELETE`. To change a route, add a new one and delete the old one | View: `AUDITOR`; change: `ADMIN` where the route counts |
| `/notification-channels` | `GET`, `POST`, `PATCH`, `DELETE` (only while no route names it), plus `POST …/{id}/test-deliveries`. The settings of a channel are never returned | View: `AUDITOR`; change: `ADMIN` for all environments |
| `/role-bindings` | `GET`, `POST`, `DELETE` | View: `AUDITOR`; change: `ADMIN` where the role counts |
| `/sign-outs` | `POST` ends all sign-ins of one person | `ADMIN` for all environments |
| `/audit-events` | `GET` with filters | `AUDITOR` |

## 6. Key flows

### 6.1 Registration and discovery

```mermaid
sequenceDiagram
    autonumber
    participant App as Spring app<br/>(starter)
    participant S as jobplane-server
    participant DB as PostgreSQL
    App->>App: find @Scheduled<br/>methods and<br/>Quartz jobs
    App->>S: POST /connect/v1/registrations<br/>(instanceId, service, jobs, capabilities)
    S->>DB: upsert service, agent, jobs,<br/>agent_job_state
    S->>DB: create job_activity rows for new jobs,<br/>set first next_check_at
    S-->>App: agentId, desired state for its jobs,<br/>stateSeq, server time
    App->>App: apply desired state<br/>(a paused job<br/>is paused again)
    loop forever
        App->>S: POST /connect/v1/agents/{agentId}/polls<br/>(sinceSeq)
        S-->>App: instructions, or 204 after 30 s
    end
```

**When a job disappears.** If no instance heard from in the last 24 hours has a job, it becomes `STALE`. Jobplane can't tell whether that was on purpose, so it keeps checking the job: a monthly job that a release dropped by accident still raises `MISSED_RUN` when it's due. If the job is gone for good, an operator removes it. That stops the checks, closes its alerts and hides it from the list, and its history stays. A stale or removed job that's reported again becomes `ACTIVE` again.

Check-in jobs don't belong to an instance, so they never become `STALE`. A script that has been retired is removed the same way ([LLD §9.6](low-level-design.md#96-job)).

**When the starter can't see into a job.** Spring's scheduler calls each `@Scheduled` job through a wrapper, which records the run. The rest of the app doesn't notice, because it keeps its own beans. Where no wrapper can be built, for example for a `final` class, the job runs as it always did. The starter then registers it with the reason. Nobody can see its runs or pause it, and it never counts as missed ([LLD §11.2](low-level-design.md#112-spring-boot-starter)).

### 6.2 Run reporting and sampling

```mermaid
sequenceDiagram
    participant Sch as App scheduler
    participant A as Starter
    participant Buf as Event buffer
    participant S as jobplane-server
    participant DB as PostgreSQL
    Sch->>A: fires sweep()
    A->>A: paused? no.<br/>New runId (UUIDv7),<br/>set MDC
    A->>Buf: RUN_STARTED<br/>(non-blocking offer)
    A->>A: proceed()<br/>runs the job
    A->>Buf: RUN_FINISHED<br/>(status, duration,<br/>error)
    Note over Buf: flush every 1 s<br/>or 200 events
    Buf->>S: POST /connect/v1/<br/>event-batches<br/>(batchSeq, events)
    Note over S,DB: all writes below share<br/>one database transaction
    S->>DB: claim batchSeq
    S->>DB: in-flight insert and<br/>delete, summary upsert,<br/>job_activity update
    S->>DB: insert a run row only if<br/>NORMAL job, manual run,<br/>or picked (see §8)
    S->>S: event-driven rules:<br/>failure, duplicate run,<br/>recovery
    S-->>Buf: 202 accepted,<br/>with the logs it wants
    Buf->>S: PUT /connect/v1/<br/>runs/…/log<br/>(only those)
```

### 6.3 Missed run, alert and notification

```mermaid
sequenceDiagram
    participant E as Evaluator<br/>(any replica)
    participant DB as PostgreSQL
    participant AL as alerting
    participant N as notification
    participant C as Slack or<br/>webhook
    loop every 5 s
        E->>DB: claim due jobs<br/>(next_check_at <= now)<br/>with SKIP LOCKED
        E->>E: are its instances<br/>all silent? then skip<br/>(SERVICE_SILENT)
        E->>E: expected start T,<br/>any scheduled start in<br/>the window around T?
        E->>DB: next_check_at =<br/>next expected start<br/>+ grace
        E-->>AL: FindingRaised(MISSED_RUN), only on change
    end
    AL->>DB: insert alert<br/>(unique while active<br/>per job and type)
    AL-->>N: AlertOpened<br/>(persisted event)
    N->>DB: delivery row per matching route<br/>(unique per alert, channel, event)
    N->>C: send, and if that<br/>fails, try again for<br/>up to 24 hours
```

The alert resolves on its own when the next scheduled run starts, and `AlertResolved` is sent to the same channels.

### 6.4 Pause across several instances (desired state)

```mermaid
sequenceDiagram
    participant P1 as app pod A
    participant S1 as server replica 1
    participant DB as PostgreSQL
    participant S2 as server replica 2
    participant P2 as app pod B
    P1->>S1: long-poll waiting
    P2->>S2: long-poll waiting
    Note over S1: Operator pauses the job:<br/>PUT /api/v1/jobs/{id}/<br/>desired-state, paused=true<br/>(If-Match)
    S1->>DB: update desired state,<br/>seq = next value,<br/>audit, pg_notify
    DB-->>S1: NOTIFY
    DB-->>S2: NOTIFY
    S1-->>P1: job paused<br/>(seq 42)
    S2-->>P2: job paused<br/>(seq 42)
    Note over P1: gate closed,<br/>next fire reported<br/>as RUN_SKIPPED
    Note over P2: gate closed
    P1->>S1: JOB_STATE applied<br/>seq 42 (in next<br/>event batch)
    P2->>S2: JOB_STATE applied<br/>seq 42
    Note over S1: Operator's UI shows<br/>"2 of 2 instances paused"
```

New pods receive the desired state when they register, so the pause reaches them too, moments after they start. That's why pause is state, not a message ([ADR-005](adr/ADR-005-desired-state-and-one-shot-commands.md)).

### 6.5 Run now (one-shot command)

```mermaid
sequenceDiagram
    actor U as Operator
    participant S as jobplane-server
    participant DB as PostgreSQL
    participant A as Agent (app pod<br/>or Kubernetes<br/>agent)
    participant K as Kubernetes API
    U->>S: POST /api/v1/<br/>jobs/{id}/commands<br/>TRIGGER<br/>(Idempotency-Key)
    S->>DB: run-once job already<br/>running on any copy?<br/>Then answer 409<br/>RUN_IN_PROGRESS
    S->>DB: insert command<br/>PENDING (unique per<br/>job and key), pg_notify
    S-->>U: 202 command
    A->>S: poll wakes up
    S->>DB: claim one PENDING<br/>command with SKIP<br/>LOCKED, 60 s lease
    S-->>A: TRIGGER, commandId
    alt Spring starter
        A->>A: run the job method<br/>once, run tagged<br/>MANUAL with<br/>commandId
    else Kubernetes agent
        A->>K: create Job from the<br/>CronJob template,<br/>name derived<br/>from commandId
        K-->>A: created, or<br/>AlreadyExists<br/>(already done)
    end
    A->>S: PUT /connect/v1/commands/{id}/result<br/>SUCCEEDED, runId
```

Only one agent can claim the command, so only one instance runs the job. For a job with `concurrency = SINGLE_EXPECTED`, the server also refuses "run now" with `409 RUN_IN_PROGRESS` while any copy is running it (for a work group, while any job in the group is running), so a manual run never overlaps a scheduled one. The agent repeats the check locally when it receives the command, because a scheduled run may start in between.

The operator can also pin "run now" to one instance from the Instances tab. Only that instance can claim the command, and the run's record names it. Connectors offer this (`TARGETED_TRIGGER`) only where they can guarantee where the run executes: the Spring starter and non-clustered Quartz, but not clustered Quartz or Kubernetes, which pick the node or pod themselves.

### 6.6 A service goes silent

A service can have two groups of agents: the copies of its app, and agents that watch jobs from outside, such as the Kubernetes agents for its CronJobs. They fail independently, so each group is looked at on its own. When every agent of a group stops polling for 90 s (crash, network loss, or all pods gone), Jobplane raises one `SERVICE_SILENT` alert for the service and stops checking that group's jobs for missed runs. The other group's jobs are still checked. When an agent of the group reports again, the alert resolves and missed-run checks resume from the current time, so the gap doesn't produce a burst of stale alerts. Graceful shutdown (`DELETE /agents/{id}`) during a rolling deploy doesn't count as silence until 2 minutes have passed with no replacement. Until then, jobs that no live instance has aren't checked for missed runs either, so restarting a service's only instance raises no alert. The exception is a cron job that was due in that gap: nothing ran it, so it counts as missed.

### 6.7 An instance crashes mid-run

```mermaid
sequenceDiagram
    participant P as app pod B (starter)
    participant S as jobplane-server
    participant DB as PostgreSQL
    participant AL as alerting
    P->>S: RUN_STARTED closeDay,<br/>run r-17,<br/>instance 9e8f7a6b
    S->>DB: run_in_flight r-17<br/>on agent 9e8f7a6b
    Note over P: pod is OOM-killed,<br/>nothing more is sent
    loop every 15 s
        S->>DB: agents not seen for<br/>90 s become SILENT
    end
    S->>DB: end r-17 as LOST<br/>(INSTANCE_SILENT), count<br/>it on instance 9e8f7a6b
    S-->>AL: FindingRaised(FAILED_RUN) for closeDay
    Note over S,DB: a late report from the pod<br/>would replace LOST with<br/>the real outcome
```

How each ending is told apart:

| What happened | Run status | End reason | Detected by |
|---|---|---|---|
| Job threw an exception or exited non-zero | `FAILED` | `EXCEPTION`, `EXIT_CODE` | The instance reports it |
| Pod killed by Kubernetes | `FAILED` | `OOM_KILLED`, `EVICTED`, `DEADLINE_EXCEEDED`, `BACKOFF_LIMIT` | Kubernetes agent reads the pod and Job status |
| Instance shut down mid-run (deploy, scale-down) | `INTERRUPTED` | `SHUTDOWN` | The starter reports it while shutting down; the server ends any unreported run at deregistration |
| Someone cancelled the run | `INTERRUPTED` | `CANCELLED` | The cancel command's result |
| Instance stopped reporting mid-run (crash, out-of-memory kill in the JVM, network loss) | `LOST` | `INSTANCE_SILENT` | The instance has been silent for 90 s |
| A check-in started and never finished | `LOST` | `NO_REPORT` | Time limit (24 hours, or 10 × maximum duration) |
| The report of a run's end was lost (dropped by the connector, or gone in a database restore) | `LOST` | `NO_REPORT` | The instance registers again and doesn't list the run as in progress |

`FAILED_RUN` counts `FAILED` and `LOST` runs. `INTERRUPTED` runs never raise alerts, so routine deploys stay quiet. Runs that an agent only watches from outside aren't marked lost when it goes silent, because they go on without it. The Kubernetes agent is one of these: the pods keep running, and it reports their real outcome when it returns.

## 7. Detection rules

| Rule | Driven by | Raises when | Clears when | Default severity |
|---|---|---|---|---|
| `MISSED_RUN` | Time | The expected start plus grace has passed with no scheduled start. The job isn't paused or removed, its runs can be seen, and the agents that report it aren't all silent | The next scheduled start arrives, or someone pauses or removes the job | Critical |
| `FAILED_RUN` | Run event | `NORMAL` job: first failure. `HIGH` job: 3 failures in a row. A `LOST` run counts as a failure; an `INTERRUPTED` run doesn't | `NORMAL`: next success. `HIGH`: 10 successes in a row | Critical |
| `OVERRUN` | Time | A run has been in flight longer than its maximum duration | The run finishes, or is marked `LOST` | Warning |
| `DUPLICATE_RUN` | Run event | A `SINGLE_EXPECTED` job runs more than once. Cron: two agents ran it for the same due time. Interval: for 5 minutes or three intervals, whichever is longer, two or more agents each kept a rhythm of their own. The jobs of a work group count as one job | Cron: three clean runs in a row, over at least 5 minutes. Interval: 5 minutes or six intervals without a double run, whichever is longer | Critical |
| `DUPLICATE_RISK` | Time | A `SINGLE_EXPECTED` job has no single-run guard, and either two or more agents have had it for at least 5 minutes, or the Kubernetes agent sees its Deployment allows more than one replica. Also when two or more jobs of one work group are active and they don't share one ShedLock lock name | A guard is detected, the job is marked `ALLOWED`, or only one copy (or one job of the group) has been there for 5 minutes | Warning |
| `GUARD_MISCONFIGURED` | Time | A ShedLock lock is set up so it can still let a double run through: it's free again before the clock gap between the job's copies plus 1 s is over, or for a job with an interval, before half of the interval is. Or `lockAtMostFor` is shorter than how long the job runs (configured maximum, else learned p95) | Settings fixed, or skew and duration back within the limits | Warning |
| `SERVICE_SILENT` | Time | Every copy of a service's app has been silent for 90 s, or every agent that watches its jobs from outside, such as the Kubernetes agents | An agent of each silent group reports again, or the group's last job is removed | Critical |

Defaults:

- **Grace:** cron jobs use 10% of the period, clamped between 60 s and 15 minutes. Interval jobs use the larger of 3 intervals and 30 s. Configurable per job.
- **Maximum duration:** the configured value, or else the larger of 3 × learned p95 and 60 s, once at least 20 runs have been seen.
- **Expected start:** when the connector reports the framework's own next fire time (Spring's `CronExpression`, Quartz's `getNextFireTime()`), that wins over Jobplane's calculation. This matches the scheduler's real daylight-saving behaviour. Otherwise the server works it out, and reads the expression as the job's own scheduler does ([ADR-015](adr/ADR-015-each-schedulers-own-code-for-due-times.md)). Check-ins report no such time. When the clocks go back, one hour comes twice, and one run in it is enough for them, as it is for kinds of jobs that the server doesn't know ([LLD §10.5](low-level-design.md#105-missed-runs)).
- **Fresh start:** the checks begin anew when a pause ends, when a job gets another schedule, and when a silent group of agents is back. Nothing that was due before then counts as missed.
- **Single-run guards** detected automatically: ShedLock's `@SchedulerLock` (with its lock name, `lockAtMostFor` and `lockAtLeastFor`), clustered Quartz, and the CronJob controller. Quartz's `@DisallowConcurrentExecution` alone doesn't count: unless Quartz is clustered, each copy knows only its own runs, so three copies run the job three times. Jobs designed to run on every replica (for example, outbox relays using `SKIP LOCKED`) are marked `concurrency = ALLOWED`.
- **Clock skew:** each agent's clock offset is measured on every poll. The gap between copies is the largest offset minus the smallest.
- **Muting:** a muted job still records findings but sends no notifications until the mute ends.

### 7.1 Double runs

Preventing double runs belongs in the application, where a lock can sit next to the data and share its transaction. Jobplane identifies them, at three points, and never causes one itself ([ADR-012](adr/ADR-012-detect-double-runs-app-owns-locking.md)).

Two starts close together don't prove a double run, because copies that share a lock take turns. That's why the rule goes by the due time or the rhythm, and why the warning waits until the copies have been there for 5 minutes. Otherwise, a job that runs every minute would raise a false alarm with a working lock, and every rolling deploy would raise a warning ([LLD §10.3](low-level-design.md#103-double-runs)).

| When | Finding | Example |
|---|---|---|
| Before the first double run | `DUPLICATE_RISK` | "`InvoiceJob.closeDay` is registered by 3 copies with no lock; it will run 3 times at 02:00." Raised about 5 minutes after the copies start, hours before a nightly job fires |
| When it happens | `DUPLICATE_RUN` | Pod A and pod B both started the 02:00 run, even if pod A had already finished |
| When the guard can't hold | `GUARD_MISCONFIGURED` | `lockAtLeastFor = 0` for a job that takes 50 ms, while the pods' clocks differ by 800 ms, so it runs once per pod. Or `lockAtLeastFor = 1m` for a job that runs every 10 minutes, so each pod gets the lock in turn. Or `lockAtMostFor = 10m` for a job that usually takes 25 minutes, so the lock expires mid-run |
| Jobplane's own actions | (prevented) | "Run now" is claimed by one copy, refused while a run-once job is running, and marked unknown rather than repeated. Pause applies to every copy |

What Jobplane recommends in each finding:

| Approach | Use when |
|---|---|
| ShedLock with the app's own database | Most `@Scheduled` jobs |
| Clustered Quartz (JDBC job store) | The app already uses Quartz. `@DisallowConcurrentExecution` alone isn't enough |
| Claim work rows with `FOR UPDATE SKIP LOCKED`, and mark the job `ALLOWED` | Work-queue jobs that every copy can run safely |
| Only mark the job `ALLOWED` | It already takes a lock inside its own method. Jobplane can't see that, and would report a double run |
| An idempotent effect, such as a unique key per business action | Always, as the last safety net. Locks can expire; only idempotency makes a double run harmless |

Run tracking must sit *inside* the lock. Otherwise a copy that lost the lock and skipped would still report a start, and Jobplane would raise a false `DUPLICATE_RUN`. The starter puts its own step right before the job's method, so it's always inside the lock ([LLD §11.2](low-level-design.md#112-spring-boot-starter)).

## 8. Run storage and sampling

Connectors send every event. The server decides what to keep ([ADR-004](adr/ADR-004-thin-connectors-server-side-sampling.md)).

| Data | `NORMAL` jobs | `HIGH` jobs (more than once a minute) | Kept for |
|---|---|---|---|
| In-flight run | Yes | Yes | Until finished or lost |
| Run row | Every run | Picked runs only | 30 days |
| Per-instance last run and counts | Yes | Yes | While the instance exists, plus 7 days after it's gone |
| Per-minute summary (runs, failures, lost, interrupted, skips, duration histogram) | Yes | Yes | 30 days |
| Per-hour summary | Yes | Yes | 400 days |
| Log excerpt | Picked runs only. By default, just the failed ones among them; the others too if the connector is set to capture all | The same | 14 days |

**Picked runs:** out of every 10 minutes, the first 3 runs of a job that failed or were interrupted, the first 3 slow ones, and one normal one. Manual runs are always kept, and so are the ones the server ends itself, such as lost runs. So a job that keeps failing can't fill the disk: at 16 KB for each log, it adds about 100 MB at most. The totals still count every run ([LLD §10.2](low-level-design.md#102-sampling-decision)).

A run is "slow" when it takes more than twice the learned p95. The UI draws charts from summaries, and lists runs from run rows.

## 9. Control semantics and delivery guarantees

| Path | Guarantee | How |
|---|---|---|
| Run events, connector to server | At-least-once delivery, stored once | The batch's number is stored in the same transaction as the writes; run rows upserted. Events are dropped only when the connector's buffer is full, or when the server turns them down or can't process their batch, and every drop is counted |
| Check-in without `runId` | At-least-once, may double-count | Documented; send `runId` to make retries safe |
| Desired state to agents | Eventually consistent, reconciled until applied | Global sequence number; agents report the sequence they applied. An agent that was out of touch for 90 s registers again and gets everything |
| Run now, Spring starter | At most once | Single claim with a lease; on lease expiry the command becomes `UNKNOWN`, never re-queued |
| Run now on a chosen instance | At most once, on that instance only | Only the chosen instance can claim it. Offered only where the connector can guarantee where the run executes (Spring starter, non-clustered Quartz). Expires if the instance goes silent first |
| Run now, Kubernetes agent | Effectively once | Job name derived from `commandId`; `AlreadyExists` counts as success. Offered only in namespaces where it's switched on, because it needs the right to create Jobs ([LLD §11.3](low-level-design.md#113-kubernetes-agent)) |
| Alerts to channels | At least once, for up to 24 hours | Each message is a stored row, tried again until it gets through ([LLD §10.16](low-level-design.md#1016-sending-notifications)); a crash right after sending can resend |

Every command has three possible outcomes: succeeded, failed, or unknown. `UNKNOWN` turns into `SUCCEEDED` if a run tagged with that `commandId` arrives later.

## 10. Access model

| Action | `VIEWER` | `OPERATOR` | `AUDITOR` | `ADMIN` |
|---|---|---|---|---|
| View jobs, runs, statistics, alerts, agents | Yes | Yes | Yes | Yes |
| View run logs, non-production | Yes | Yes | Yes | Yes |
| View run logs, production | No | Yes | No | Yes |
| Pause, resume, reschedule, run now, cancel | No | Yes | No | Yes |
| Acknowledge or resolve alerts; change job settings; remove jobs | No | Yes | No | Yes |
| Read the audit log, the roles, and the lists of tokens, channels and routes | No | No | Yes | Yes |
| Change tokens, channels, routes, role bindings and environments; end sign-ins | No | No | No | Yes |

- A role binding gives a role to a user (email), an IdP group or a script (the `sub` of its JWT), for one environment or for all of them. Several roles add up.
- A role for one environment covers only what belongs to it. Channels, environments, and anything that counts for all environments need a role for all of them. So an admin of one environment can't give anyone a role in another ([LLD §12.3](low-level-design.md#123-authorization)).
- With no role at all, everything except `/me` gives `403`. Whatever belongs to an environment where the caller has no role gives `404`, as if it didn't exist.
- Every endpoint names the permission it needs. If one doesn't, the server doesn't start, so nobody can forget the check unnoticed ([LLD §12.3](low-level-design.md#123-authorization)).
- The first admins come from required configuration, and stay admins for as long as they're listed there.
- A sign-in ends after 8 hours at the latest, or when an admin ends it ([LLD §12.8](low-level-design.md#128-how-long-a-sign-in-lasts)). A script's JWT has to be made for Jobplane ([LLD §12.1](low-level-design.md#121-filter-chains)).
- Agent tokens are environment-scoped with the scopes `INGEST` (registration, events, check-ins) and `CONTROL` (polls, command results). An agent can't see or affect another environment. The starter and the Kubernetes agent send them only over HTTPS, unless someone allows plain HTTP for a network that encrypts by itself ([LLD §12.2](low-level-design.md#122-agent-tokens)).

## 11. Non-functional requirements and capacity

| Requirement | First-release target |
|---|---|
| Jobs, agents | 5,000 jobs, 1,000 connected agents |
| Ingest | 1,000 events/s sustained, 3,000 events/s for one minute |
| Missed-run alert latency | Within grace + 15 s |
| Command delivery | p95 under 2 s from click to agent |
| UI API latency | p95 under 300 ms for paginated lists |
| Server footprint | 2 replicas, 1 vCPU and 1 GiB each |
| Kubernetes agent footprint | 0.25 vCPU and 768 MiB in each cluster, for up to about 3,000 CronJobs. A standby needs the same again. For more CronJobs, 1 GiB |
| Database | 2 vCPU, 4 GiB RAM, about 30 GB disk at the targets below |
| Database connections | 10 per replica, plus 1 for wake-ups. Two replicas need `max_connections` of at least 36 ([LLD §10.15](low-level-design.md#1015-database-time-limits)) |
| Connector overhead | Under 10 MB heap, 2 daemon threads (plus one created on the first run-now command), under 1% CPU at 10 events/s |
| Availability | Server 99.5% (self-hosted). Connectors fail open |

**The Helm charts set these sizes** as requests and as limits, so a replica in your cluster gets what the load test has used ([LLD §15](low-level-design.md#15-testing-strategy)). Only the agent may use up to 1 vCPU, because Java needs more while it starts. If you change the memory, keep a limit: the image divides it among heap, threads and code, and without one it assumes 1 GiB.

**Capacity estimate** (5,000 jobs, 10% `HIGH` at 5-second intervals, 2 replicas each):

- **Events:** 500 `HIGH` jobs × 2 events per run ÷ 5 s ≈ 200 events/s per replica set, so about 400 events/s. `NORMAL` jobs add little. The 1,000 events/s target leaves headroom.
- **Per-minute summaries:** 500 × 1,440 + about 4,500 × 24 ≈ 830,000 rows a day. At about 230 bytes each, index included, that's about 190 MB a day, or about 5.7 GB for 30 days.
- **Per-hour summaries:** at most 120,000 rows a day, about 11 GB for 400 days (upper bound).
- **Run rows:** about 108,000 `NORMAL` runs + about 72,000 sampled `HIGH` runs + failures, roughly 200,000 rows a day at about 400 bytes, so about 2.4 GB for 30 days.
- **Log excerpts:** about 5,000 a day at 16 KB average, about 1.1 GB for 14 days. If every job failed for a whole day, it would be about 5 GB, because only picked runs keep their log ([§8](#8-run-storage-and-sampling)).
- **Everything else:** the audit trail, alerts, and a few rows per job and instance, under 1 GB.
- **Total:** about 20 GB at steady state. A 30 GB disk leaves room for dead rows, the write-ahead log and growth. Row sizes are calculated from the column types, not measured.

## 12. User interface

| Screen | Content |
|---|---|
| Overview | Health per environment and service, open alerts, jobs needing attention |
| Jobs | Filterable list: health, schedule, last run, next expected run, owner, paused. Removed jobs are hidden unless you filter for them |
| Job detail | Schedule and source, runs, failures, lost and interrupted runs chart, duration percentiles, recent runs, control buttons (only for declared capabilities; where run now is switched off for a CronJob, or the connector can't see into a job, the page says why), settings, and Remove once no live instance has the job |
| Job detail: Instances tab | One row per instance: short ID, pod or host and node, state (active, silent, gone), what it's running now and for how long, last run with status and end reason, its run, failure, lost and interrupted counts, whether it applied the desired state, and "Run on this instance" where supported. Gone instances stay for 7 days, marked as shut down or as lost. Clicking an instance filters run history to it |
| Run detail | Status and end reason, timings, trigger, the instance that ran it (pod and node for CronJobs), error, log excerpt (or why there's none), links to the trace and to that pod's logs |
| Alerts | List with filters, acknowledge and resolve, timeline with the messages sent |
| Agents | Every instance across all jobs: attributes, connector and protocol version, last seen, clock skew |
| Admin | Environments, tokens, channels, routes, role bindings, audit log, and signing someone out everywhere. An `AUDITOR` sees it without the buttons |
| About | The versions of the server and of the open page, and the license texts of the packages in the UI |

Job health is derived from active findings and desired state: `HEALTHY`, `FAILING`, `LATE`, `RUNNING_LONG`, `DUPLICATED`, `AT_RISK` (double-run risk or a misconfigured lock), `SILENT`, `PAUSED`, or `UNKNOWN` when there is no history yet, or the job's runs can't be seen.

**Charts** are drawn with Recharts. Its charts are React components, you can move through them with the keyboard, and they fit the UI's strict content security policy ([LLD §12.1](low-level-design.md#121-filter-chains)).

**Browsers:** the UI works in Chrome and Edge from version 111, Firefox from 114, and Safari from 16.4, also on iPhones and iPads. All of these are from the first half of 2023.

## 13. GitOps interplay

Argo CD, Flux and Helm put a cluster back to what's in Git or in a chart. Jobplane pauses a CronJob by setting `spec.suspend`, and reschedules it by setting `spec.schedule`. So one of these tools can undo that, although nobody decided to.

**For pauses, leave `suspend` out of the CronJob's file.** A tool only looks after the fields that are in its files, so it leaves a pause alone. This works with all three, as long as the tool doesn't replace whole objects (`Replace=true` in Argo CD). Take the field out while the job isn't paused, because the next update removes it from the cluster once, and that would end a pause.

**If `suspend` has to stay in the file,** tell the tool to ignore it:

| Tool | Setting | Good to know |
|---|---|---|
| Argo CD | `ignoreDifferences`, and the sync option `RespectIgnoreDifferences=true` | Without the option, the next sync still writes the value from Git |
| Flux, plain files | `ignore` in the `Kustomization` | Needs Flux 2.9 or newer |
| Flux, Helm charts | `driftDetection.ignore` in the `HelmRelease` | Needed only if drift detection is on. An upgrade still writes the chart's value |
| Helm or `kubectl apply` by hand | None | Every update writes the value. Helm 4 can also stop with a conflict, because the agent has changed the same field |

```yaml
# Argo CD: in the Application
spec:
  ignoreDifferences:
    - group: batch
      kind: CronJob
      jsonPointers: [/spec/suspend]
  syncPolicy:
    syncOptions: [RespectIgnoreDifferences=true]
```

```yaml
# Flux 2.9 or newer: in the Kustomization
spec:
  ignore:
    - paths: [/spec/suspend]
      target:
        kind: CronJob
```

A tool that ignores the field also ignores it when someone changes it in Git later, for every CronJob that's already in the cluster.

**Change schedules in Git, not in Jobplane.** The schedule is always in the file, and a tool that ignored it would never bring a new one from Git. So a schedule set in Jobplane only lasts until the tool's next update. To keep it, undo it in Jobplane first, then change it in Git.

**Jobplane never fights back.** It applies a change once, and again only after the agent has registered again ([LLD §11.3](low-level-design.md#113-kubernetes-agent)). If another tool has undone it, the job shows "not converged: reverted by another controller", so nobody is misled.

**Later:** an option to propose the change as a pull request to the GitOps repository instead of patching the cluster.

## 14. Deferred to later releases

- `jobctl` CLI and the Python adapter (protocol already supports them).
- OpenTelemetry span intake, and a proposed semantic convention for job runs.
- Read-only MCP server for AI agents.
- Root-cause hints, such as "missed runs are likely caused by job X holding the only scheduler thread".
- Spring Batch support, Log4j2 log capture, per-job severity overrides.
- Proposing CronJob changes as GitOps pull requests.
- Back-channel logout, so that the identity provider can end a sign-in by itself.
