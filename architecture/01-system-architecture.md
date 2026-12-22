# Jobplane: System Architecture

> **Runtime, deployment, network, security, data and operational architecture for Jobplane, the open-source control plane for scheduled jobs. This document realises the logical design in the [high-level design](02-high-level-design.md) as a concrete, deployable system, down to every component.**

| Field | Value |
|---|---|
| Document | System Architecture |
| Version | 3.0 |
| Status | Draft for review. Working name "Jobplane", CLI "jobctl"; rename before publishing |
| Date | 2026-12-18 |
| Audience | Architects, platform and DevOps engineers, engineering leads, security reviewers, contributors |
| Stack | Server: Java 25, Spring Boot 4, Spring Modulith, React + TypeScript. Connectors: Java 11+, Spring Boot 2.7 to 4. Data: PostgreSQL 16+. Runtime: Kubernetes 1.27+ (or Docker Compose for trials) |
| Derived from | [Idea one-pager](../job-control-plane.md), [high-level design](02-high-level-design.md), [low-level design](03-low-level-design.md) |
| Companion docs | [Decision records ADR-001 to ADR-013](../decisions/) |

---

## Table of contents

1. [Introduction](#1-introduction)
2. [System Context (C4 Level 1)](#2-system-context-c4-level-1)
3. [Container Architecture (C4 Level 2)](#3-container-architecture-c4-level-2)
4. [Component Architecture (C4 Level 3)](#4-component-architecture-c4-level-3)
5. [Deployment Architecture](#5-deployment-architecture)
6. [Network & Security Architecture](#6-network--security-architecture)
7. [Data Architecture](#7-data-architecture)
8. [Runtime Integration Architecture](#8-runtime-integration-architecture)
9. [Scalability & Performance](#9-scalability--performance)
10. [Availability & Resilience](#10-availability--resilience)
11. [Observability](#11-observability)
12. [CI/CD & Provisioning](#12-cicd--provisioning)
13. [Security & Compliance Summary](#13-security--compliance-summary)
14. [Capacity & Sizing Assumptions](#14-capacity--sizing-assumptions)
15. [Risks & Assumptions](#15-risks--assumptions)
16. [Developer Quick Reference](#16-developer-quick-reference)
17. [Appendix: Technology Inventory](#17-appendix-technology-inventory)
18. [Appendix: Glossary](#18-appendix-glossary)

---

## 1. Introduction

### 1.1 Purpose and scope

The high-level design answers *how the system is structured logically*: domain model, modules, flows and rules. The low-level design answers *what the contracts are*: schema, APIs and algorithms. This document answers *how it is built, deployed, secured, scaled and operated*: the containers and their components, the deployment topology, network and security zones, the data and persistence architecture, the runtime integration mechanics, scalability and resilience, observability, and CI/CD.

In scope: everything from the container boundary down to the infrastructure, plus a component view of every deployable. Out of scope: feature behaviour and algorithms (HLD and LLD), referenced here only where they drive an infrastructure decision.

### 1.2 Platform assumption

Jobplane is self-hosted and **provider-neutral**. It needs any conformant Kubernetes 1.27 or later (for the agent's use of CronJob `timeZone`) and PostgreSQL 16 or later. A Docker Compose setup covers trials. Section 5 shows a concrete **AWS reference implementation** (EKS, RDS for PostgreSQL, ALB with WAF, Secrets Manager with KMS), and §5.4 maps it to GCP, Azure and self-hosted Kubernetes. The provider is an installation choice, not an architectural constraint.

### 1.3 Architecturally significant requirements

Seven requirements shape the infrastructure more than any others:

| Requirement | Infrastructure consequence |
|---|---|
| A connector must never hurt the application it lives in | Connectors open outbound HTTPS only, buffer in bounded memory, never block a job thread and fail open; no inbound ports, no third-party runtime dependencies |
| One person can install and run Jobplane | PostgreSQL is the only infrastructure dependency ([ADR-002](../decisions/ADR-002-postgresql-only-infrastructure.md)); one server image; Helm chart and Docker Compose |
| A control plane can stop or start production work | Three separate credential planes, environment-scoped agent tokens, control limited to existing jobs ([ADR-011](../decisions/ADR-011-control-limited-to-defined-jobs.md)), namespace-scoped Kubernetes permissions, full audit |
| Connectors run behind NAT and firewalls in many networks | Pull-based protocol: connectors long-poll one HTTPS endpoint (`/connect/v1`) for instructions ([ADR-006](../decisions/ADR-006-long-poll-with-postgres-notify.md)) |
| Missed-run alerts within grace + 15 s, with several server replicas | Replicas share work through PostgreSQL (`SKIP LOCKED`, advisory locks) and wake each other with `LISTEN/NOTIFY`; no leader election |
| Jobs that run every few seconds (about 17,000 runs a day each) | Server-side sampling, time-partitioned tables, hot state kept apart from definitions ([ADR-004](../decisions/ADR-004-thin-connectors-server-side-sampling.md)) |
| Legacy applications on Java 11 and Spring Boot 2.7 | Connector libraries on a separate Java 11 baseline; server on Java 25 ([ADR-013](../decisions/ADR-013-connector-compatibility-java11.md)) |

### 1.4 Goals and quality attributes

**Goals (first release):** discover scheduled jobs automatically (Spring `@Scheduled`, Quartz, Kubernetes CronJobs) and accept any language through a check-in API; detect missed, failed, overrunning and double runs, double-run risk and lock settings that can't prevent double runs ([ADR-012](../decisions/ADR-012-detect-double-runs-app-owns-locking.md)); show every instance running each job and tell errors from crashes and interruptions; pause, resume, run now and reschedule without code changes. **Non-goals:** scheduling or running jobs ([ADR-001](../decisions/ADR-001-control-plane-not-scheduler.md)), job workflows, SDKs for every language at launch, multi-tenant SaaS ([ADR-009](../decisions/ADR-009-single-tenant-per-install.md)).

| Rank | Quality attribute | Main tactics |
|---|---|---|
| 1 | Host-app safety | Bounded buffers, non-blocking hand-off, fail-open (§4.2) |
| 2 | Security | Least privilege, control limited to existing jobs, audit, encrypted secrets (§6) |
| 3 | Detection correctness | Framework-reported next fire time, per-dialect calculators, silent-service suppression |
| 4 | Operability | PostgreSQL only, one image, Helm and Compose (§5) |
| 5 | Extensibility | Open protocol, capability model, thin connectors (§8) |

### 1.5 Jobplane in one picture

Everything in this document serves two loops. **Observe** carries facts from jobs to people; **control** carries decisions from people back to jobs. Connectors sit on both loops, and the server is the only place where anything is decided.

```mermaid
flowchart TB
    subgraph OBSERVE["Observe: from jobs to people"]
        direction LR
        O1["1 · Jobs run where<br/>they always did<br/>@Scheduled · Quartz ·<br/>CronJobs · scripts"] --> O2["2 · Connectors<br/>report every run<br/>starter · agent ·<br/>check-ins"] --> O3["3 · jobplane-server<br/>stores and decides<br/>ingest → detection<br/>→ alerting"] --> O4["4 · People are told<br/>Slack · email ·<br/>webhooks · UI"]
    end
    subgraph CONTROL["Control: from people to jobs"]
        direction LR
        C1["5 · People act<br/>in the UI<br/>pause · resume ·<br/>run now · reschedule"] --> C2["6 · jobplane-server<br/>records it<br/>desired state or<br/>one-shot command"] --> C3["7 · Connectors<br/>pull it<br/>long-poll · apply on<br/>every instance"] --> C4["8 · Jobs change<br/>skipped while paused ·<br/>run once now"]
    end
    OBSERVE --> CONTROL
```

| Step | Where it's described |
|---|---|
| 1–2 Connectors report runs | §4.2 (in-app connector), §4.3 (Kubernetes agent), §8.1 (lifecycle) |
| 3 The server decides | §4.1 (modules, detection pipeline), §8.9 (detection timing) |
| 4 People are told | §4.1 (`alerting`, `notification`), §8.5 flow 4 |
| 5–6 People act, the server records | §8.8 (desired state versus commands) |
| 7–8 Connectors apply it | §4.2 (control path), §4.3 (command executor) |

---

## 2. System Context (C4 Level 1)

> **In short:** Jobplane is one self-hosted system that sits beside the schedulers a team already runs; it never runs jobs itself. People use it to see every scheduled job in one place, get alerts, and pause or re-run jobs. Small connectors inside the team's apps report each run and pick up instructions. Apart from its own database, Jobplane relies on only two outside services: the company's sign-in provider and its alert channels.

**Key points**

- **Who uses it:** engineering leads and on-call engineers watch jobs and act on them, platform engineers install and configure it, and automation manages its settings from code.
- **What it watches:** Spring Boot apps (`@Scheduled` and Quartz) through a starter library, Kubernetes CronJobs through an agent in the cluster, and anything else (scripts, cron entries, CI jobs, in any language) through a check-in URL.
- **Every connection is opened toward Jobplane.** People, automation and connectors call Jobplane; Jobplane never calls into a team's app, so apps open no inbound ports. Instructions such as "pause" come back on a request the connector keeps open (a long-poll).
- **Jobs never wait for Jobplane.** If it's down, schedulers keep running jobs with the last instructions they had, and connectors hold run reports in a bounded buffer until it's back ([§10.3](#103-failure-mode-matrix)).
- **Separate doors, separate keys.** People use the web UI, automation the management API, and connectors their own API with a token that works in one environment only. A leaked connector token can't open the UI or reach another environment.

```mermaid
flowchart LR
    subgraph PEOPLE["People and automation"]
        LEAD["Engineering lead<br/>on-call engineer"]
        ADMIN["Platform engineer"]
        AUTO["Automation<br/>CI · infrastructure as code"]
        AIAG["AI agent<br/>next release"]
    end
    subgraph JOBS["Team's jobs + connectors"]
        SPRING["Spring Boot apps<br/>starter in the app"]
        KCRON["Kubernetes CronJobs<br/>agent in the cluster"]
        SCRIPTS["Scripts · cron · CI jobs<br/>check-in URL"]
    end
    JP["Jobplane<br/>self-hosted server<br/>and its PostgreSQL"]
    subgraph DEPS["Services Jobplane calls"]
        IDP["Identity provider<br/>company sign-in"]
        CHN["Slack · email · webhooks<br/>alerts"]
    end
    LEAD -->|"watch · pause · run now"| JP
    ADMIN -->|"set up · grant access"| JP
    AUTO -->|"manage settings"| JP
    AIAG -.->|"read-only questions"| JP
    SPRING -->|"report runs ·<br/>fetch instructions"| JP
    KCRON -->|"report runs ·<br/>fetch instructions"| JP
    SCRIPTS -->|"report runs"| JP
    JP -->|"sign people in"| IDP
    JP -->|"send alerts"| CHN
    style JP stroke-width:3px
    style AIAG stroke-dasharray: 5 5
```

Read it left to right: everything on the left connects in to Jobplane, and Jobplane connects out only to the services on the right.

**Who connects to Jobplane**

| Who | Uses Jobplane to | Connects through |
|---|---|---|
| Engineering leads, on-call engineers | See every job and run, get alerts, pause, resume, run now | Web UI · company sign-in (viewer or operator role) |
| Platform engineers | Install Jobplane, connect apps, manage access and alert channels | Web UI · company sign-in (admin role) |
| Automation (CI, infrastructure as code) | Manage settings from code | Management API `/api/v1` · token from the company identity provider |
| Connectors (Spring starter, Kubernetes agent, check-in scripts) | Report runs and fetch instructions | Connector API `/connect/v1` · Jobplane token for one environment |
| AI agent (next release) | Answer questions about jobs, read-only | MCP endpoint · acts as the signed-in user |

**What Jobplane depends on**

| System | Jobplane uses it to | If it's unavailable |
|---|---|---|
| Its own PostgreSQL (part of every install) | Store everything; it's the only infrastructure Jobplane needs | Jobplane stops; jobs keep running and connectors buffer their reports |
| Company identity provider (any OIDC provider, such as Okta, Entra ID or Keycloak) | Sign people in and check automation tokens | New sign-ins fail; current sessions, unexpired automation tokens and all connectors keep working |
| Slack, email, webhooks | Send alerts | Alerts still appear in the UI, and delivery is retried |
| Kubernetes API in each cluster (called by the agent, not the server) | Watch CronJobs and their runs; apply pause, schedule changes and run now | The agent can't see or change that cluster's CronJobs until it's back |

**How a job is named.** Every job has one identity made of three parts: environment, service and job key, for example `prod` / `billing-api` / `com.example.billing.InvoiceJob#closeDay`. Runs from every kind of connector are matched to their job by this identity. Each run also carries the job's own trace ID, so a run links to the app's traces and logs ([§11](#11-observability)).

---

## 3. Container Architecture (C4 Level 2)

> **In short:** Open the Jobplane box from §2 and there are only two things to run: `jobplane-server`, one Spring Boot application that serves the web UI and both APIs and holds all the logic, and its PostgreSQL database. The connectors live next to the jobs, in three forms: a library inside Spring apps, an agent in each Kubernetes cluster, and a check-in URL for scripts. All of them talk to the server through the same connector API.

**Key points**

- **Two things to run.** The server and PostgreSQL are the whole backend. There's no message broker, cache or second service.
- **More copies, not more services.** For high availability, run two or more identical server copies behind a load balancer. They share work through PostgreSQL.
- **Three kinds of connector, one protocol.** The Spring Boot starter, the Kubernetes agent and check-in scripts all report through the connector API (`/connect/v1`).
- **Two APIs, kept apart.** The web UI and automation use the management API (`/api/v1`); connectors use the connector API. Each has its own credentials and limits.
- **Only the server touches the database.** Browsers, automation and connectors never connect to PostgreSQL.

```mermaid
flowchart LR
    subgraph CALLERS["People and automation"]
        BROWSER["Web browser<br/>runs the React UI"]
        AUTO["Automation<br/>CI · infrastructure as code"]
    end
    subgraph CONNECTORS["Connectors, next to the jobs"]
        STARTER["Spring Boot starter<br/>library in each Spring app<br/>Java 11+"]
        AGENT["Kubernetes agent<br/>one per cluster · Java 25<br/>uses the Kubernetes API"]
        CHECKIN["Scripts · cron · CI jobs<br/>check-ins over HTTP"]
    end
    subgraph INSTALL["Jobplane install"]
        SERVER["jobplane-server<br/>Java 25 · Spring Boot 4<br/>web UI · both APIs · all logic<br/>2+ identical copies"]
        PG[("PostgreSQL 16+<br/>all data")]
    end
    subgraph OUTSIDE["Outside services"]
        IDP["Identity provider<br/>sign-in"]
        CHN["Slack · email · webhooks<br/>alerts"]
    end
    CALLERS -->|"management API<br/>/api/v1"| SERVER
    CONNECTORS -->|"connector API<br/>/connect/v1"| SERVER
    SERVER -->|"JDBC over TLS"| PG
    SERVER -->|"OIDC"| IDP
    SERVER -->|"HTTPS · SMTP"| CHN
    style SERVER stroke-width:3px
```

Read it left to right, like §2: callers on the left, the two containers you run in the middle, outside services on the right. §4 opens up each container.

**Why one application, not microservices.** One person must be able to install and run Jobplane, so the backend is a single deployable with strict internal modules, a "modular monolith" ([ADR-003](../decisions/ADR-003-modular-monolith-server.md)). Spring Modulith checks the module boundaries on every build, so the code stays as cleanly separated as microservices without the cost of running a distributed system. If run reports ever outgrow one application, the `ingest` module is the first to split out.

**The containers**

| Container | What it is, and where it runs | What it does | What it never does |
|---|---|---|---|
| **Web UI** | React app that runs in the user's browser; the server serves its files | Shows jobs, runs, instances and alerts; offers pause, resume and run now, but only the actions the job's connector supports | Hold tokens or decide who may do what; the server checks every request |
| **`jobplane-server`** | One Spring Boot application (Java 25), run as two or more identical copies | Keeps the job catalogue, takes in run reports, spots problems such as missed, failed or double runs, sends alerts, records pause and run-now requests, keeps history and the audit trail, and deletes old data on schedule. It's the only writer to the database | Run or schedule jobs; call into a team's app; accept a script, command or image to run; store secrets unencrypted |
| **PostgreSQL 16+** | The only database | Stores all data, including sign-in sessions; lets server copies share work and wake each other | Hold business logic (apart from one small helper function, `add_int_arrays`); accept connections from anything but the server |
| **In-app connector** (Spring Boot starter) | Library added to each Spring app; works on Java 11+ and Spring Boot 2.7 to 4 | Finds `@Scheduled` and Quartz jobs, reports every run and each app instance, applies pause and run now inside the app, removes secrets from log excerpts | Slow down, block or fail a job; open a port; fail the app's health check; pull in other libraries |
| **Kubernetes agent** | Small service, one per cluster (a second copy can wait as a standby); Java 25 | Watches CronJobs and the Jobs and pods they start, reports each run with its pod and node, pauses, reschedules, runs now and cancels, and counts app copies to flag double-run risk | Create a Job from anything but an existing CronJob; watch namespaces it wasn't given; run as two active copies |
| **Check-in API** | A URL on the server (`/connect/v1/check-ins`), not a separate program | Lets any script, in any language, report a run with one HTTP call | Pause or trigger anything; it only reports |
| **`jobctl`** (next release) | Command-line tool that wraps one command | Reports the run, skips it while the job is paused, refuses to start an overlapping run | Schedule jobs |

**How they talk**

| From → to | Protocol and credential |
|---|---|
| Browser → server | HTTPS + JSON on `/api/v1`; session cookie plus a CSRF header |
| Automation → server | HTTPS + JSON on `/api/v1`; JWT from the identity provider |
| Connectors → server | HTTPS + JSON on `/connect/v1`; agent token. Run events go in batches, and one long-poll stays open for instructions |
| Server → PostgreSQL | JDBC over TLS through a connection pool, plus one listening connection per server copy for wake-ups |
| Server → identity provider | OIDC |
| Server → alert channels | HTTPS webhooks or SMTP, with an SSRF guard that blocks calls to internal addresses |
| Agent → Kubernetes API | The cluster's own API, using the agent's service account |

Everything reaches the server through a load balancer that handles TLS, a WAF and rate limits ([§5](#5-deployment-architecture)). Nothing ever connects in to a connector.

---

## 4. Component Architecture (C4 Level 3)

> **In short:** This section opens each container from §3 and names the parts inside. The server is ten modules in one application, each with a single job, such as taking in run reports, spotting problems or sending alerts. The in-app connector is a thin layer inside the team's Spring app: it records each run and applies pause and run now, while its own background threads do all the network work. The Kubernetes agent does the same for CronJobs by watching the Kubernetes API. A few small shared pieces sit beside them.

**Key points**

- **The server is ten modules in one application**, each with a single job. A check on every build keeps them from reaching into each other's internals.
- **Run reports flow one way through the server:** `ingest` takes them in, `detection` spots problems, `alerting` opens alerts and `notification` tells people. Alerts travel as stored events, so a slow Slack call never holds up a run report.
- **Connectors can't hurt the app they live in.** The job's own thread only makes a quick in-memory hand-off; all network work happens on the connector's own threads.
- **The Kubernetes agent never runs job code.** It watches what the CronJob controller does, reports it, and makes changes only through the Kubernetes API.
- **Server copies never talk to each other.** They coordinate only through PostgreSQL.

| Part | What's inside | Read it to learn |
|---|---|---|
| [4.1 jobplane-server](#41-jobplane-server) | Ten modules, background work, the detection pipeline, how server copies cooperate | Where each feature lives in the server |
| [4.2 In-app connector](#42-in-app-connector) | The Spring Boot starter and the connector core | How a run gets recorded, and how pause and run now reach a job |
| [4.3 Kubernetes agent](#43-kubernetes-agent) | The agent that watches CronJobs | How CronJob runs become Jobplane runs |
| [4.4 Shared and edge components](#44-shared-and-edge-components) | Protocol library, check-in API, web UI, `jobctl`, MCP server | The smaller pieces |

### 4.1 jobplane-server

> **In short:** The server is one Spring Boot application split into ten modules, each with a single job. Every request enters through `access`, which checks who is calling. Run reports go to `ingest`, `detection` turns them into findings, and `alerting` and `notification` tell people. `control` holds pause and run-now requests until connectors collect them. `history`, `audit` and `maintenance` serve the screens, record who did what and clean up old data.

**Key points**

- **Boundaries are checked on every build.** Each box below is a Spring Modulith module, and `ApplicationModules.verify()` fails the build on a cycle or on access to another module's internals. Package root: `io.jobplane.server`; layout in [LLD §3](03-low-level-design.md#3-server-package-structure).
- **Direct calls for what must happen now, events for the rest.** Storing a run report and checking it for failures and double runs happen in one transaction; alerts and notifications follow as stored events.
- **Each module writes only its own tables**, except two tables updated on almost every run, whose columns each have exactly one writer ([§7.4](#74-ownership-and-shared-hot-tables)).
- **Every server copy runs the same background work**, and PostgreSQL makes sure each piece is done once.

```mermaid
flowchart TB
    subgraph EDGE2["Entry: every request"]
        ACC["access<br/>sign-in · tokens · roles"]
    end
    subgraph WRITE["Take in and control"]
        ING["ingest<br/>run reports · check-ins"]
        CAT["catalog<br/>services · instances · jobs"]
        CTL["control<br/>pause · run now · long-poll"]
    end
    subgraph DECIDE["Decide and tell people"]
        DET["detection<br/>spots missed, failed<br/>and double runs"]
        ALR["alerting<br/>opens and closes alerts"]
        NTF["notification<br/>Slack · email · webhooks"]
    end
    subgraph READ["Screens and housekeeping"]
        HIS["history<br/>job lists · run history"]
        AUD["audit<br/>who did what"]
        MNT["maintenance<br/>cleanup · retention"]
        MCP["MCP server<br/>next release"]
    end
    ACC -->|"/connect/v1"| ING
    ACC -->|"/connect/v1 · /api/v1"| CTL
    ACC -->|"/api/v1"| HIS
    ING --> CAT
    CTL --> CAT
    ING -->|"run signals"| DET
    DET -.->|"finding raised or cleared"| ALR
    ALR -.->|"alert opened or resolved"| NTF
    CTL -.->|"changes to record"| AUD
    ALR -.->|"alert acknowledged"| AUD
    MCP -.-> HIS
    HIS ~~~ MNT
    style MCP stroke-dasharray: 5 5
```

Solid arrows are direct calls to another module's public API; dotted arrows are stored domain events, listed in [§8.3](#83-internal-domain-events). Labels on the arrows from `access` show which API reaches each module. Not drawn: `shared` (errors, pagination, tracing), which every module uses.

**What each module does**

| Module | What it does |
|---|---|
| `access` | Checks every request: signs people in, verifies automation and connector tokens, and enforces each person's role in each environment |
| `catalog` | Keeps the list of environments, services, app instances and jobs; updates it whenever a connector registers; marks jobs that have disappeared as stale |
| `ingest` | Takes in registrations, run reports, check-ins and log excerpts, and stores each batch exactly once. For jobs that run more than once a minute it keeps summaries, failures and slow runs instead of every run |
| `control` | Stores each job's pause and schedule settings and one-off commands such as run now, and hands them to connectors over the long-poll |
| `detection` | Runs the rules that spot missed, failed, overrunning and double runs, double-run risk, lock settings that can't prevent double runs, and silent services |
| `alerting` | Opens, acknowledges and resolves alerts, keeping at most one open alert per job and problem type |
| `notification` | Sends alerts to Slack, email or webhooks, with timeouts, retries and a guard against calls to internal addresses |
| `history` | Answers the screens: job lists with health, run history per instance, logs and charts. It only reads |
| `audit` | Keeps a permanent, append-only record of who did what |
| `maintenance` | Creates and drops table partitions, deletes data past its retention period, rolls minute statistics into hourly ones and learns typical run times |
| `shared` | Helpers every module uses: the error format, pagination, ETags, the clock, IDs and tracing |

<details>
<summary>Developer detail: responsibilities, key classes, tables and specs for each module</summary>

| Component | Responsibilities | Key classes | Primary tables | Spec |
|---|---|---|---|---|
| `access` | Three filter chains (connector, UI and API, actuator); OIDC login as backend-for-frontend with sessions in PostgreSQL; JWT resource server; agent tokens (issue, hash, verify, revoke); role bindings; per-environment permission checks | `SecurityConfig`, `AgentTokenAuthenticationFilter`, `AgentTokenCodec`, `AgentPrincipal`, `JobplanePermissionEvaluator` | `agent_token`, `role_binding`, Spring Session tables | [LLD §12](03-low-level-design.md#12-security-implementation) |
| `catalog` | Environments, services, instances, jobs; reconciles each registration; marks jobs `STALE`; job settings | `CatalogService`, `DiscoveryReconciler` | `environment`, `service`, `agent`, `agent_service`, `job` | [HLD §6.1](02-high-level-design.md#61-registration-and-discovery) |
| `ingest` | Registrations, event batches, check-ins, run logs; claims each batch once; sampling; writes in-flight runs, runs, summaries, hot state, per-instance counters; second redaction pass | `EventBatchService`, `CheckInService`, `SamplingPolicy`, `RedactionService`, `InstanceAccumulator` | `ingest_batch`, `run_in_flight`, `run`, `run_log`, `run_rollup_minute` | [LLD §10.1](03-low-level-design.md#101-event-batch-ingest) |
| `control` | Desired state with one global sequence; commands with idempotency keys, `RUN_IN_PROGRESS` check and pinned instances; long-poll; cross-replica wake-ups; lease and expiry sweep | `DesiredStateService`, `CommandService`, `InstructionService`, `LongPollRegistry`, `ControlNotifier`, `ControlNotificationListener` | `command`, `job` desired-state columns | [LLD §10.8](03-low-level-design.md#108-long-poll-and-listennotify) |
| `detection` | Evaluator; time-driven rules (missed run, double-run risk, lock settings); event-driven rules (failure, double run, recovery); overrun and liveness scanners; schedule calculators; change-only finding events | `JobEvaluator`, `MissedRunRule`, `DuplicateRiskRule`, `GuardSettingsRule`, `FailureRule`, `DuplicateRunRule`, `RecoveryRule`, `OverrunScanner`, `AgentLivenessScanner`, `FindingTransitionService` | `service_activity` | [HLD §7](02-high-level-design.md#7-detection-rules) |
| `alerting` | Alert lifecycle; one active alert per job and type; acknowledge and resolve with `If-Match` | `AlertService` | `alert` | [LLD §9.3](03-low-level-design.md#93-alert) |
| `notification` | Channels, routes, delivery records; sends with timeouts, retries and a circuit breaker per channel; SSRF guard; encrypted settings; signed webhooks | `NotificationDispatcher`, `RouteResolver`, `ChannelService`, `NotificationSender`s, `OutboundUrlValidator`, `ChannelConfigCipher` | `notification_channel`, `notification_route`, `notification_delivery` | [LLD §12.6](03-low-level-design.md#126-outbound-calls) |
| `history` | Read side: job lists with health, run history by instance, logs, time series, Instances tab | Query services | Reads only | [HLD §12](02-high-level-design.md#12-user-interface) |
| `audit` | Append-only audit trail from domain events | `AuditEventListener` | `audit_event` | [HLD §3](02-high-level-design.md#3-server-modules) |
| `maintenance` | Partitions ahead and dropped; retention; minute-to-hour downsampling; learned p95; purges; event re-publication | `PartitionMaintenance`, `RetentionService`, `RollupDownsampler`, `DurationLearner` | `run_rollup_hour` | [LLD §10.11](03-low-level-design.md#1011-partitions-retention-and-downsampling) |
| `shared` | RFC 9457 errors, pagination, ETags, `Clock`, `Uuid7`, tracing helpers | `GlobalExceptionHandler` | — | [LLD §8](03-low-level-design.md#8-error-handling) |

</details>

**Background work.** Every server copy runs the same background jobs, and none of them needs a leader. The last column shows how copies avoid doing the same work twice.

| Background job | How often | How copies share it |
|---|---|---|
| Evaluator: checks which jobs are due or late | Every 5 s | Each copy claims a different batch of up to 200 due jobs (`FOR UPDATE SKIP LOCKED`), for at most 2 s per round |
| Overrun scanner | Every 15 s | The same row claiming, on in-flight runs (`SKIP LOCKED`) |
| Instance-liveness scanner | Every 15 s | One `UPDATE … RETURNING`: only the copy that changed an instance's status handles its runs |
| Command expiry sweep | Every 15 s | A conditional `UPDATE` on the command's status |
| `LISTEN/NOTIFY` listener | Always on | One dedicated database connection per copy, outside the pool |
| Notification dispatcher | On each alert event | Stored event publication plus a unique row per delivery |
| Partitions, retention, downsampling | Hourly and at startup | Whichever copy gets the advisory lock runs it (`pg_try_advisory_xact_lock`) |
| Duration learner, lock-settings check | Nightly | Advisory lock |
| Event re-publication | Every 5 minutes | Advisory lock |

#### Detection pipeline

Every rule feeds one service, `FindingTransitionService`, which turns rule results into findings and publishes an event only when a finding actually changes. That's why a job failing every 5 seconds produces one alert, not thousands. Event-driven rules run inside the transaction that stores a run report; time-driven rules run on timers that every server copy shares.

```mermaid
flowchart TB
    SIG["Run signals<br/>from ingest"]
    CLK["Timers on<br/>every replica"]
    subgraph EVT["Event-driven (in the ingest transaction)"]
        direction LR
        FR["Failure"] ~~~ DR["Double run"] ~~~ RC["Recovery"]
    end
    subgraph TIM["Time-driven (shared with SKIP LOCKED)"]
        direction LR
        MR["Missed run"] ~~~ RK["Double-run risk"] ~~~ GS["Lock settings"] ~~~ OS["Overrun"] ~~~ LS["Liveness"]
    end
    FT["FindingTransitionService<br/>publishes only on change"]
    AL2["alerting<br/>one active alert per job and type"]
    NT2["notification<br/>routes to channels"]
    SIG --> EVT
    CLK --> TIM
    EVT --> FT
    TIM --> FT
    FT -->|"FindingRaised / Cleared"| AL2
    AL2 -->|"AlertOpened / Resolved"| NT2
```

| Rule (class) | Catches | When it runs | Result |
|---|---|---|---|
| Failure (`FailureRule`) | A run that failed or was lost | Every finished run, and every run ended as `LOST` | Raises `FAILED_RUN` |
| Double run (`DuplicateRunRule`) | Two instances starting the same scheduled run | Every scheduled run start, under an advisory lock per job or work group | Raises `DUPLICATE_RUN` |
| Recovery (`RecoveryRule`) | A job that is running normally again | Every run event | Clears `MISSED_RUN` and `OVERRUN` |
| Missed run (`MissedRunRule`) | A run that didn't start in time | The evaluator, every 5 s; at once on a Quartz misfire | Raises `MISSED_RUN` |
| Double-run risk (`DuplicateRiskRule`) | A run-once job on several instances with nothing to stop double runs | The evaluator, and every registration | Raises `DUPLICATE_RISK` |
| Lock settings (`GuardSettingsRule`) | A lock whose settings can't prevent double runs | Every registration, and nightly | Raises `GUARD_MISCONFIGURED` |
| Overrun (`OverrunScanner`) | A run in flight longer than its maximum duration | Every 15 s | Raises `OVERRUN`; ends unfinished check-ins as `LOST` |
| Liveness (`AgentLivenessScanner`) | Instances silent for 90 s | Every 15 s | Ends their runs as `LOST`; raises `SERVICE_SILENT` when every instance of a service is silent |

#### How replicas cooperate

All server copies (replicas) are equal, and they never talk to each other directly. PostgreSQL is the only place they coordinate, using the four features below.

```mermaid
flowchart TB
    CHG["A change on any replica<br/>pause · run now"]
    W1["Replica 1 · workers"]
    W2["Replica 2 · workers"]
    subgraph PGX["PostgreSQL: the only coordination point"]
        direction LR
        SKIP["SKIP LOCKED<br/>due jobs · in-flight runs ·<br/>commands"] ~~~ ADV["Advisory locks<br/>maintenance runs once"] ~~~ NTF["LISTEN / NOTIFY<br/>jobplane_control"] ~~~ SES["Sessions<br/>event log"]
    end
    P1["Replica 1 · long-polls"]
    P2["Replica 2 · long-polls"]
    CHG -->|"pg_notify in the<br/>same transaction"| PGX
    W1 -->|"claims batch A"| PGX
    W2 -->|"claims batch B"| PGX
    PGX -->|"wake"| P1
    PGX -->|"wake"| P2
```

- **Shared work** (evaluator, overrun scanner, command claims): `FOR UPDATE SKIP LOCKED` hands each replica a different batch of rows. If a replica crashes, its rows unlock when its transaction ends, and another replica picks them up.
- **Run-once tasks** (partitions, downsampling, learning, re-publication): each round, the replica that gets the advisory lock (`pg_try_advisory_xact_lock`) runs the task, and the others skip that round.
- **Wake-ups:** a change such as a pause calls `pg_notify` inside its own transaction. After the commit, every replica's `LISTEN` connection receives it and answers the long-polls it holds for the affected connectors. Each long-poll checks once more right after it's registered, so a change committed just before is never missed.
- **Sessions and the event log** are in PostgreSQL too, so any request or event can be handled by any replica.

### 4.2 In-app connector

> **In short:** The in-app connector is the library a team adds to a Spring app. It has two parts. The Spring Boot starter is a set of thin adapters that hook into `@Scheduled`, Quartz and Logback. The connector core is a framework-neutral engine, and the only part that talks to the server. The job's own thread just records each run's start and end in memory; one background thread sends the reports, and another collects pause and run-now instructions.

**Key points**

- **No code changes in the app.** Adding the starter and its connection settings is enough; it finds `@Scheduled` and Quartz jobs by itself.
- **The job's thread never waits on Jobplane.** It makes one in-memory pause check and two hand-offs to a buffer that never block; everything else happens on the connector's own threads.
- **Bounded and fail-open.** It holds at most 10,000 events and 50 log buffers of 64 KB. If the server stays unreachable long enough to fill the buffer, the oldest events are dropped, and jobs keep running throughout.
- **One artifact for old and new apps:** Java 11 to 25 and Spring Boot 2.7 to 4, with no third-party libraries that could clash with the app's own ([ADR-013](../decisions/ADR-013-connector-compatibility-java11.md)).

Detail: [LLD §11.1](03-low-level-design.md#111-connector-core) (core) and [LLD §11.2](03-low-level-design.md#112-spring-boot-starter) (starter).

#### Structure

The connector has three layers, and only the bottom one uses the network:

| Layer | What it does | Main parts |
|---|---|---|
| Host application | Runs jobs as it always did; its code doesn't change | `@Scheduled` beans, Quartz, Logback, Actuator |
| Starter: adapters | Hook into Spring and Quartz: find jobs, check pause, record each run, capture log lines, report health | `ScheduledJobAspect`, `SpringScheduledJobSource`, `QuartzJobSource`, Logback appender, health indicator |
| Core: engine | Buffers events, sends them, and long-polls for instructions | `RunReporter`, `EventBuffer`, `EventShipper`, `ControlLoop`, `JobplaneHttpClient` |

The diagram shows every part. Read it top to bottom: arrows always point down, except the `JobSource` link, which the control loop uses in both directions.

```mermaid
flowchart TB
    subgraph HOST["Host application · its code is unchanged"]
        SCH["@Scheduled beans<br/>Spring TaskScheduler"]
        QZ["Quartz scheduler"]
        LGA["Logback · Actuator"]
    end
    subgraph STARTER["jobplane-spring-boot-starter · adapters (Spring Boot 2.7 to 4)"]
        ASP["ScheduledJobAspect<br/>pause gate · run tracking · MDC"]
        SJS["SpringScheduledJobSource<br/>scanner · guards · ManualTriggerExecutor"]
        QJS["QuartzJobSource<br/>+ JobplaneQuartzListener"]
        LHA["Logback appender<br/>health indicator (always UP)"]
    end
    subgraph CORE["jobplane-connector-core · framework-neutral engine (Java 11+)"]
        RR["RunReporter<br/>runId · timing"]
        DSS["DesiredStateStore<br/>lock-free isPaused"]
        JSI["JobSource<br/>interface"]
        LOGB["RunLogBuffers<br/>+ LogRedactor"]
        CONN["JobplaneConnector<br/>lifecycle · InstanceAttributes"]
        BUF["EventBuffer<br/>10,000 · drops oldest"]
        CTRL["ControlLoop<br/>thread jobplane-control"]
        SHIP["EventShipper<br/>thread jobplane-shipper"]
        HTTP["JobplaneHttpClient<br/>+ ProtocolJson"]
    end
    SRV["jobplane-server · /connect/v1"]

    SCH -->|"every fire"| ASP
    SCH -.->|"beans scanned"| SJS
    QZ -->|"callbacks"| QJS
    LGA --> LHA
    ASP --> RR
    ASP -->|"paused?"| DSS
    QJS --> RR
    SJS -->|"pause state"| DSS
    SJS -.->|"implements"| JSI
    QJS -.->|"implements"| JSI
    SJS -->|"jobs found"| CONN
    LHA --> LOGB
    LHA -.->|"reads state"| CONN
    JSI <-->|"apply state · trigger"| CTRL
    CONN --> CTRL
    RR --> BUF
    BUF --> SHIP
    CONN --> SHIP
    LOGB --> SHIP
    SHIP --> HTTP
    CTRL --> HTTP
    HTTP -->|"HTTPS · agent token · outbound only"| SRV
```

#### Component map

Every part of the connector, the module it lives in, and the thread it runs on.

<details>
<summary>Show the component table</summary>

| Component | Module | Responsibility | Runs on |
|---|---|---|---|
| `JobplaneConnector` | core | Registers in the background; on stop reports in-progress runs as `INTERRUPTED`, flushes for at most 2 s, deregisters | Startup, shutdown |
| `RunReporter` | core | Run IDs (`Uuid7`), wall-clock start, monotonic duration, run events | The job's thread, non-blocking |
| `EventBuffer` | core | 10,000 events; `offer` never blocks; oldest dropped and counted when full | — |
| `EventShipper` | core | Batches of up to 200 events or every second; retries the same `batchId` with backoff from 1 s to 60 s | Daemon thread `jobplane-shipper` |
| `ControlLoop` | core | Long-polls, applies desired state, runs commands, reports results, re-registers on request | Daemon thread `jobplane-control` |
| `DesiredStateStore` | core | Desired state per job key and the applied sequence; lock-free `isPaused` | — |
| `RunLogBuffers`, `LogRedactor` | core | First 100 and last 400 lines per run (64 KB), at most 50 buffers; secrets redacted | Job threads, shipper |
| `InstanceAttributes` | core | Instance ID, host, process ID, version, pod, node, namespace (Downward API), merged with `OTEL_RESOURCE_ATTRIBUTES` | Startup |
| `JobplaneHttpClient`, `ProtocolJson` | core | JDK `HttpClient` (2 s connect, 10 s request); vendored Gson streaming JSON | Shipper, control loop |
| `ScheduledMethodScanner` | starter | Finds `@Scheduled` methods with public Spring API only | Startup |
| `ScheduledJobAspect` | starter | Skips paused runs (`RUN_SKIPPED`), tracks the rest, rethrows the job's own exception; sits inside ShedLock interception | The job's thread |
| `SpringScheduledJobSource` | starter | Discovery, next fire time from Spring's `CronExpression`, pause, run now; `PAUSE`, `TRIGGER`, `TARGETED_TRIGGER` | Control loop |
| `ManualTriggerExecutor` | starter | Run-now through the bean proxy; queue of 10; refuses when the job is already running here | One thread, created on the first run-now |
| `QuartzJobSource`, `JobplaneQuartzListener` | starter | Quartz discovery, pause, run now, reschedule; job and misfire callbacks | Quartz threads, control loop |
| `GuardDetector` | starter | ShedLock (with lock settings), clustered Quartz, `@DisallowConcurrentExecution`, declared guards | Startup |
| `JobplaneLogbackAppender` | starter | Captures lines whose MDC carries the run ID | Job threads |
| `JobplaneHealthIndicator` | starter | Connection details; always `UP` | Actuator |

</details>

#### Reporting path: from a scheduled fire to the server

The job's own thread does almost nothing extra: one in-memory pause check, two hand-offs to a buffer that never block, and the job's result passed back untouched. All network work happens later, on the connector's own shipper thread.

```mermaid
sequenceDiagram
    autonumber
    participant T as Scheduler thread
    participant A as Aspect
    participant J as Job method
    participant B as EventBuffer
    participant S as EventShipper
    participant P as jobplane-server
    T->>A: fire closeDay()
    A->>A: not paused · new runId · MDC
    A->>B: RUN_STARTED (offer, never blocks)
    A->>J: proceed()
    J-->>A: return or throw
    A->>B: RUN_FINISHED (status, duration)
    A-->>T: return, or rethrow the job's exception
    Note over T,B: job thread work ends here: no network, no locks
    loop every 1 s or 200 events (own thread)
        S->>B: drain up to 200 events
        S->>P: POST event-batches (batchId)
        alt accepted
            P-->>S: 202
        else 429, 503 or network error
            S->>S: back off 1 s to 60 s, same batchId
        end
    end
```

#### Control path: pause and run now

Instructions arrive on the control loop's long-poll, in two kinds. Desired state, here a pause, changes what happens at the job's next scheduled fire. A one-shot command, here run now, runs the job once through the same Spring proxy, so it's tracked like any other run.

```mermaid
sequenceDiagram
    autonumber
    participant C as ControlLoop
    participant P as jobplane-server
    participant SRC as JobSource (Spring)
    participant D as DesiredStateStore
    participant M as ManualTrigger
    participant J as Job method
    C->>P: poll (sinceSeq 41, wait 30 s)
    P-->>C: closeDay paused (seq 42)
    C->>SRC: applyDesiredState
    SRC->>D: paused, appliedSeq 42
    Note over D,J: next scheduled fire: aspect skips it (RUN_SKIPPED)
    C-)P: JOB_STATE appliedSeq 42 (via buffer)
    C->>P: poll (sinceSeq 42)
    P-->>C: TRIGGER closeDay (commandId)
    C->>SRC: trigger(closeDay, commandId)
    SRC->>M: submit (queue of 10)
    M->>J: invoke through the proxy (MANUAL), even while paused
    M-->>C: runId once started
    C->>P: command result SUCCEEDED, runId
```

#### Threads

The connector starts two threads of its own, and a third only when the first run-now command arrives. The app's own scheduler threads just hand events over.

| Thread | Created by | Does | Never does |
|---|---|---|---|
| App scheduler threads (Spring `TaskScheduler`, Quartz workers) | The application | Run jobs; the aspect or Quartz listener records starts and finishes and hands events to the buffer | Make network calls or wait on Jobplane |
| `jobplane-shipper` | Connector core, at startup | Drains the buffer, sends batches, uploads log excerpts, retries with backoff | Touch job state |
| `jobplane-control` | Connector core, at startup | Holds the long-poll, applies desired state, dispatches commands, reports results | Run job code itself |
| `jobplane-manual-trigger` | Starter, on the first run-now command | Runs one manual run at a time through the bean proxy (queue of 10) | Start a manual run while the same run-once job is running in this JVM |

#### Connection states

The connector's connection to the server moves through these states. **In every state, jobs keep running**: the states only change whether events are delivered now, later, or (once the buffer is full) partly dropped.

```mermaid
stateDiagram-v2
    state "Registering (in the background)" as Registering
    state "Connected" as Connected
    state "Retrying (backoff 1 s to 60 s)" as Retrying
    state "Buffer full (oldest events dropped)" as Overflowing
    state "Token rejected (shipping paused)" as TokenRejected
    state "Stopping" as Stopping
    [*] --> Registering: application ready
    Registering --> Registering: server unreachable
    Registering --> Connected: agentId and desired state received
    Connected --> Retrying: 429, 503 or network error
    Retrying --> Connected: batch accepted
    Retrying --> Overflowing: 10,000 events buffered
    Overflowing --> Connected: server reachable again
    Connected --> Registering: 404 AGENT_NOT_FOUND
    Connected --> TokenRejected: 401
    TokenRejected --> Registering: retry every 5 minutes
    Connected --> Stopping: application shutdown
    Stopping --> [*]: report INTERRUPTED, flush up to 2 s, deregister
```

#### Host-app safety contract

The rules that make the connector safe to put in any app, and how each one is enforced.

| Rule | How it's enforced |
|---|---|
| Never block a job thread | Non-blocking `offer`; lock-free pause check |
| Bounded memory | 10,000-event buffer; at most 50 log buffers of 64 KB |
| Never throw into job code | Only the job's own exception is rethrown; Jobplane failures are caught and counted |
| Never delay startup | Registration and all network calls are in the background |
| Never fail the app's health | Health indicator always `UP` |
| Fail open | Server unreachable: jobs run; restart while unreachable: jobs run until desired state arrives |
| Few threads | Two daemon threads, plus one created only for run-now |
| No dependency conflicts | No third-party runtime dependency; JSON vendored and relocated |
| One artifact for Java 11–25 and Spring Boot 2.7, 3.x, 4.x | Only APIs that didn't change; no `javax.*` or `jakarta.*` ([ADR-013](../decisions/ADR-013-connector-compatibility-java11.md)) |

### 4.3 Kubernetes agent

> **In short:** The Kubernetes agent is a small Spring Boot application (Java 25), installed once per cluster. It watches CronJobs, the Jobs they create and their pods through the Kubernetes API, and turns what it sees into run reports. It reuses the in-app connector's core, so it speaks exactly the same protocol. When someone pauses, reschedules or runs a CronJob now, or cancels one of its runs, the agent makes the change through the Kubernetes API.

**Key points**

- **It never runs job code.** The CronJob controller runs the jobs. Run now creates a Job from the CronJob's own template, as `kubectl create job --from=cronjob/<name>` does.
- **One active copy per cluster.** A second copy can wait as a standby; a Kubernetes Lease decides which copy leads.
- **Only the namespaces it's given.** It watches and changes nothing outside them; its permissions are in [§6.3](#63-kubernetes-network-policies-and-permissions).
- **Restarts are safe.** Each run's ID is its Job's UID, so a restarted agent never creates duplicate runs.

Detail: [LLD §11.3](03-low-level-design.md#113-kubernetes-agent).

```mermaid
flowchart TB
    KAPI3["Kubernetes API"]
    subgraph POD["jobplane-agent-kubernetes pod (Java 25)"]
        LE["LeaderElector<br/>Lease jobplane-agent · 15 s<br/>only the leader runs what follows"]
        subgraph INF["Informers (allowed namespaces only)"]
            ICJ["CronJobs"]
            IJ["Jobs"]
            IP["Pods"]
            IDH["Deployments · HPAs"]
        end
        MAP["Mappers<br/>job · run · executor · end reason · topology"]
        LF["Log fetcher<br/>failed pod tail · redacted"]
        KJS["KubernetesJobSource<br/>PAUSE · TRIGGER · RESCHEDULE · CANCEL"]
        CORE2["connector-core<br/>EventShipper · ControlLoop"]
        EXE["Command executor<br/>suspend · schedule · create Job · delete Job"]
    end
    SRV3["jobplane-server"]
    KAPI3 -->|"watch"| ICJ & IJ & IP & IDH
    ICJ & IJ & IDH --> MAP
    IP --> MAP
    IP --> LF
    MAP --> KJS --> CORE2
    LF --> CORE2
    CORE2 -->|"HTTPS · agent token"| SRV3
    CORE2 -->|"commands"| EXE
    EXE -->|"merge patch · create · delete"| KAPI3
```

How Kubernetes objects map to Jobplane's terms:

| Kubernetes | Jobplane |
|---|---|
| CronJob `<namespace>/<name>` | Job key |
| `app.kubernetes.io/part-of`, then `app.kubernetes.io/name`, then `app`, else namespace (`jobplane.io/service` overrides) | Service |
| `spec.schedule`, `spec.timeZone`, `spec.suspend` | Cron schedule (`UNIX`), actual paused state |
| `concurrencyPolicy: Allow` / `Forbid`, `Replace` | `ALLOWED` / `SINGLE_EXPECTED` (guard `K8S_CONTROLLER`) |
| Annotations `jobplane.io/owner`, `jobplane.io/work-key` | Owner, work key |
| Job UID; Job's pod and node | Run ID; run executor |
| Pod termination reason, Job condition reason | End reason (`OOM_KILLED`, `EVICTED`, `EXIT_CODE`, `DEADLINE_EXCEEDED`, `BACKOFF_LIMIT`) |
| Deployment `spec.replicas`, HPA `maxReplicas` | Replica hint for double-run risk |

What the agent can do to a CronJob: pause, run now, reschedule and cancel (`PAUSE`, `TRIGGER`, `RESCHEDULE`, `CANCEL`). It never offers run now on a chosen pod (`TARGETED_TRIGGER`), because Kubernetes picks the pod. In read-only mode it offers none of these. Its Kubernetes permissions are in §6.3.

#### From a CronJob to run events

The agent never runs anything itself: it watches what the CronJob controller does and reports it. The Job's UID becomes the run ID, so a restarted agent that sees the same Job again reports the same run, and the server stores it once.

```mermaid
sequenceDiagram
    autonumber
    participant CC as CronJob controller
    participant K as Kubernetes API
    participant A as Kubernetes agent
    participant S as jobplane-server
    CC->>K: create Job (scheduled time in its name)
    K-->>A: Job added (informer)
    A->>A: runId = Job UID · scheduledFor
    K-->>A: startTime set · pod on node-3
    A->>S: RUN_STARTED (executor pod, node)
    alt Job condition Complete
        K-->>A: Complete
        A->>S: RUN_FINISHED SUCCEEDED
    else Job condition Failed
        K-->>A: Failed (BackoffLimitExceeded, DeadlineExceeded)
        A->>K: read last 400 lines of the failed pod
        A->>S: RUN_FINISHED FAILED (end reason, exit code) + log
    end
```

### 4.4 Shared and edge components

> **In short:** The smaller pieces: the protocol library that defines every message between connectors and the server, the check-in API for scripts, the web UI, and two pieces planned for the next release, the `jobctl` command-line tool and a read-only MCP server for AI agents.

**Key points**

- **The protocol library is the contract.** The server and every connector use the same message classes and JSON Schemas. Within v1, changes only add things; a breaking change would mean a new `/connect/v2` running alongside v1.
- **The check-in API is the simplest way in:** one HTTP call per run, from any language. It only reports; it can't pause or trigger anything.
- **The web UI shows only the actions a job supports**, based on what its connector declared.

| Component | What it is | Key rules |
|---|---|---|
| **`jobplane-protocol`** | Java 11 library with every protocol message (Lombok `@Value` classes), its enums, `Uuid7` IDs and the generated JSON Schemas (`schemas/v1`) | Contracts only, no logic; no runtime dependencies; within v1, changes only add things; a breaking change means `/connect/v2` alongside v1 |
| **Check-in API** | `POST /connect/v1/check-ins`, handled by the `ingest` module. Fields: `job`, `service`, `status` (`STARTED`, `SUCCEEDED`, `FAILED`), `runId`, and optionally `schedule`, `exitCode`, `log` ([LLD §6.5](03-low-level-design.md#65-check-ins)) | A job name it hasn't seen before creates the job; sending a `runId` makes retries safe; report only, no control; a run that never reports its end is marked `LOST` (`NO_REPORT`) after 24 hours, or after 10 times its maximum duration if that's longer |
| **React UI** | The screens: overview, jobs, job detail with the Instances tab, run detail, alerts, agents and admin ([HLD §12](02-high-level-design.md#12-user-interface)) | Session cookie plus a CSRF header; shows only the actions a job's connector supports; shows logs as plain text; shows trace and log links only when URL templates are configured |
| **`jobctl`** (next release) | `jobctl run <job> -- <command>`: a native binary (Java 25, built with GraalVM) | Reports the run; skips it while the job is paused; refuses to start an overlapping run; never schedules anything |
| **MCP server** (next release) | Read-only tools for AI agents, in the `history` module | Acts with the signed-in user's permissions; no tool can change anything |

---

## 5. Deployment Architecture

### 5.1 Topology (AWS reference)

The reference spreads every tier across two availability zones. Application subnets have no inbound route from the internet; data subnets have no internet route at all.

```mermaid
flowchart TB
    USERS(["Browsers · automation ·<br/>external connectors"])
    ALB["ALB + AWS WAF<br/>HTTPS 443 · both zones"]
    subgraph VPC["AWS region · VPC"]
        subgraph AZA["Availability zone A"]
            subgraph APPA["App subnet A · EKS"]
                SRVA["server<br/>replica 1"]
                WLA["apps · agent<br/>(leader)"]
            end
            subgraph DATAA["Data subnet A"]
                RDSA[("RDS primary")]
            end
            subgraph PUBA["Public subnet A"]
                NATA["NAT A"]
            end
        end
        subgraph AZB["Availability zone B"]
            subgraph APPB["App subnet B · EKS"]
                SRVB["server<br/>replica 2"]
                WLB["apps · agent<br/>(standby)"]
            end
            subgraph DATAB["Data subnet B"]
                RDSB[("RDS standby<br/>sync replica")]
            end
            subgraph PUBB["Public subnet B"]
                NATB["NAT B"]
            end
        end
    end
    EXTD(["IdP · Slack · Discord · SMTP"])
    USERS --> ALB
    ALB -->|"8080"| SRVA
    ALB -->|"8080"| SRVB
    WLA -->|"8080"| SRVA
    WLB -->|"8080"| SRVB
    SRVA -->|"5432 TLS"| RDSA
    SRVB -->|"5432 TLS"| RDSA
    SRVB -.->|"after failover"| RDSB
    SRVA --> NATA
    SRVB --> NATB
    NATA --> EXTD
    NATB --> EXTD
```

| Element | Reference configuration |
|---|---|
| Load balancer | ALB with AWS WAF, HTTPS listener with an ACM certificate, HTTP→HTTPS redirect, idle timeout above the 30 s long-poll (60 s) |
| Compute | EKS managed node groups in two AZs; `jobplane-server` Deployment with 2+ replicas, topology spread across zones, PodDisruptionBudget `minAvailable: 1` |
| Kubernetes agent | One Deployment per cluster (1 replica, or 2 for a warm standby); Lease-based leadership |
| Database | RDS for PostgreSQL 16+, Multi-AZ, encrypted with KMS, automated backups with point-in-time recovery, `rds.force_ssl=1` |
| Secrets | Secrets Manager (database credentials, OIDC client secret, encryption key, initial admins), synced into Kubernetes Secrets by External Secrets Operator |
| Egress | NAT gateway per AZ; optional egress proxy that allow-lists the identity provider, Slack, Discord and SMTP hosts |
| Images | ECR, scanned on push |

### 5.2 What the Helm charts install

Two charts. The server chart is installed once per Jobplane installation; the agent chart once per cluster whose CronJobs should be watched.

```mermaid
flowchart TB
    subgraph SC["Chart jobplane-server · namespace jobplane"]
        direction LR
        ING["Ingress"] --> SVC1["Service<br/>8080 · 8081"] --> DEP["Deployment<br/>2+ replicas"]
        PDB["PodDisruptionBudget"] -.-> DEP
        DEP --> SEC1["Secret / ExternalSecret<br/>DB · OIDC · key"]
        NP1["NetworkPolicies"] -.-> DEP
    end
    subgraph AC["Chart jobplane-agent-kubernetes · one per cluster"]
        direction LR
        DEP2["Deployment<br/>1 or 2 replicas"] --> SA2["ServiceAccount"]
        SA2 --> RB["RoleBinding per<br/>watched namespace"] --> CR["ClusterRole"]
        SA2 --> LRB["Role · leases"]
        DEP2 --> SEC2["Secret<br/>agent token"]
    end
    SC ~~~ AC
```

| Object | Chart | Notes |
|---|---|---|
| Deployment, Service, Ingress | Server | Service exposes 8080 (application) and 8081 (management); the Ingress routes only 8080 |
| PodDisruptionBudget | Server | `minAvailable: 1`, so node drains never take every replica |
| Secret or ExternalSecret | Server | Database credentials, OIDC client secret, encryption key, initial admins |
| NetworkPolicies | Server | Default deny plus the policies in §6.3 |
| ServiceMonitor (optional) | Server | Prometheus scraping of 8081 |
| Deployment, ServiceAccount | Agent | 1 replica, or 2 for a warm standby |
| ClusterRole + RoleBindings | Agent | Bound only in the watched namespaces (§6.3); read-only variant available |
| Role + RoleBinding for leases | Agent | Leader election in the agent's own namespace |
| ValidatingAdmissionPolicy (optional) | Agent | Rejects Jobs the agent creates unless a CronJob owns them |

### 5.3 Environments

| Environment | Purpose | Notable differences from production |
|---|---|---|
| **Local** | Trials and demos (`deploy/compose`) | Docker Compose: PostgreSQL, Keycloak demo realm, server, Spring demo app, cron container using `curl`; single instance; HTTP allowed |
| **Development** | Feature work and connector testing | Single AZ, one server replica, small database, test identity-provider realm, notifications to a test channel |
| **Staging** | Pre-release verification, upgrade rehearsals, end-to-end tests | Production-like topology at reduced size; real identity provider; kind or real clusters with the agent |
| **Production** | The team's real jobs | Multi-AZ, 2+ server replicas, Multi-AZ database with PITR, WAF, full alerting |

All environments are installed from the same Helm chart (and, for cloud resources, the same infrastructure-as-code). Differences are values files, not divergent templates.

### 5.4 Provider mapping

| Role | AWS (reference) | GCP | Azure | Self-hosted Kubernetes |
|---|---|---|---|---|
| Kubernetes | EKS | GKE | AKS | Any conformant cluster |
| PostgreSQL 16+ | RDS for PostgreSQL (Multi-AZ) | Cloud SQL for PostgreSQL (HA) | Azure Database for PostgreSQL Flexible Server (zone-redundant HA) | CloudNativePG or Crunchy operator |
| Edge | ALB + AWS WAF | Cloud Load Balancing + Cloud Armor | Application Gateway + WAF | Traefik or NGINX ingress, ModSecurity |
| Secrets | Secrets Manager + KMS | Secret Manager + Cloud KMS | Key Vault | Vault or Sealed Secrets |
| Egress | NAT gateway | Cloud NAT | NAT gateway | Egress gateway or firewall |
| Registry | ECR | Artifact Registry | ACR | Harbor |
| Delivery | Helm, Argo CD or Flux | Same | Same | Same |

### 5.5 Topology options

| Topology | How |
|---|---|
| Single cluster | Server, agent and applications in one cluster; connectors use the internal Service |
| Several clusters | One agent per cluster, each reporting to the one server through the load balancer |
| Outside Kubernetes | Starter-based apps and `jobctl` on VMs reach the server through the load balancer |
| Server outside Kubernetes | Possible (container or JAR plus PostgreSQL), but without the agent's cluster features |

### 5.6 Operational notes

- **Probes** run on the management port (8081 by chart default), which the load balancer doesn't expose. Readiness stays down until partitions for the next 7 days exist.
- **Database connections:** each replica holds its pool plus one dedicated `LISTEN` connection; size `max_connections` for both.
- **No sticky sessions:** sessions live in PostgreSQL.
- **Graceful shutdown:** open long-polls complete with `204`, so connectors reconnect to another replica.
- **Required configuration** (startup fails without it): database, OIDC client, public URL, encryption key, initial admins.
- **Argo CD and Flux:** add `ignoreDifferences` for `/spec/suspend` (and `/spec/schedule` if reschedule is used), or self-heal undoes pauses ([HLD §13](02-high-level-design.md#13-gitops-interplay)).
- **Instance identity:** app Deployments should expose `POD_NAME`, `NODE_NAME` and `POD_NAMESPACE` through the Downward API.

---

## 6. Network & Security Architecture

### 6.1 Trust zones

Six zones with strict boundaries. Nothing in the data zone has internet ingress or egress, and the application zone reaches the outside only through controlled egress.

```mermaid
flowchart TB
    subgraph Z0["Zone 0 · Untrusted (Internet and other networks)"]
        BRW["Browsers"]
        AUTZ["Automation"]
        EXCZ["External connectors"]
    end
    subgraph Z1["Zone 1 · Edge"]
        EDGEZ["WAF + load balancer<br/>TLS 1.2+ · HSTS · rate limits ·<br/>optional IP allow-list for UI and /api"]
        INGZ["Ingress controller"]
    end
    subgraph Z2["Zone 2 · Workload (team's applications)"]
        INCZ["In-cluster connectors<br/>starter · Kubernetes agent"]
    end
    subgraph Z3["Zone 3 · Application (private, namespace jobplane)"]
        SRVZ["jobplane-server pods<br/>:8080 app · :8081 management"]
    end
    subgraph Z4["Zone 4 · Data (isolated, no internet route)"]
        DBZ[("PostgreSQL :5432<br/>TLS · encrypted at rest")]
    end
    subgraph Z5["Zone 5 · Controlled egress"]
        EGZ["NAT / egress gateway<br/>allow-listed destinations"]
    end
    DEST["Identity provider · Slack · Discord · SMTP · webhooks"]
    BRW & AUTZ & EXCZ -->|"HTTPS 443"| EDGEZ
    EDGEZ --> INGZ
    INGZ -->|"8080 (mesh mTLS optional)"| SRVZ
    INCZ -->|"8080 · allowed namespaces only"| SRVZ
    SRVZ -->|"5432 · TLS verify-full"| DBZ
    SRVZ -->|"443 · 587"| EGZ
    DBZ ~~~ EGZ
    EGZ --> DEST
```

### 6.2 Network flows and ports

| # | From | To | Port, protocol | Credential | Notes |
|---|---|---|---|---|---|
| 1 | Browser | Load balancer | 443, HTTPS | Session cookie + CSRF header | UI and `/api/v1`; may be limited to the corporate network |
| 2 | Automation | Load balancer | 443, HTTPS | Bearer JWT | `/api/v1` |
| 3 | External connector | Load balancer | 443, HTTPS | Agent token | `/connect/v1`; idle timeout above 30 s for long-polls |
| 4 | Load balancer / ingress | Server pods | 8080, HTTP (TLS optional via mesh) | Passes through | Health of targets checked on 8081 |
| 5 | In-cluster connector | Server Service | 8080, HTTP (mesh mTLS recommended) | Agent token | Allowed only from namespaces labelled `jobplane.io/connectors=true` |
| 6 | Server | PostgreSQL | 5432, TLS (`verify-full`) | Database credentials | Pool plus one `LISTEN` connection per replica |
| 7 | Server | Identity provider | 443, HTTPS | OIDC client secret | Discovery, code exchange, JWKS |
| 8 | Server | Slack, Discord, webhooks | 443, HTTPS | Per-channel URL or signing secret | Through controlled egress; SSRF guard in the app |
| 9 | Server | SMTP relay | 587 (STARTTLS) or 465 | SMTP credentials | Through controlled egress |
| 10 | Kubernetes agent | Kubernetes API | 443, HTTPS | Service account token | Watches and changes allowed namespaces only |
| 11 | Prometheus, kubelet | Server pods | 8081, HTTP | NetworkPolicy | Metrics and probes; never routed by the load balancer |

Agent tokens must never cross an untrusted network in plaintext: outside the cluster HTTPS is mandatory, and inside the cluster a service mesh with mTLS (or TLS on the server port) is recommended.

### 6.3 Kubernetes network policies and permissions

| Policy | Applies to | Allows |
|---|---|---|
| `default-deny` | Every pod in namespace `jobplane` | Nothing, unless another policy allows it |
| `server-ingress` | `jobplane-server` pods | 8080 from the ingress controller's namespace and from namespaces labelled `jobplane.io/connectors=true`; 8081 from the monitoring namespace |
| `server-egress` | `jobplane-server` pods | DNS (53); PostgreSQL (5432); 443 and 587 to the egress gateway or NAT |
| `agent-egress` | Agent pods | DNS; Kubernetes API (443); the server Service (8080) |

The agent's ClusterRole is bound with a RoleBinding in each watched namespace, never cluster-wide:

| Resource | Verbs | Why |
|---|---|---|
| `cronjobs` | get, list, watch, patch | Discover; pause, resume, reschedule |
| `jobs` | get, list, watch, create, delete | Runs; run now; cancel |
| `pods`, `pods/log` | get, list, watch; get | Executor, end reasons; failure logs |
| `deployments`, `horizontalpodautoscalers` | get, list, watch | Replica hints |
| `leases` (agent's own namespace) | get, create, update | Leader election |

Read-only mode drops `patch`, `create` and `delete`. An optional `ValidatingAdmissionPolicy` rejects any Job the agent creates unless a CronJob owns it.

### 6.4 Controls by layer

| Layer | Controls |
|---|---|
| **Edge** | TLS 1.2+ with HSTS; WAF managed rules; rate-based rules on `/login` and `/connect/v1`; request size cap; optional IP allow-list for the UI and `/api/v1` while `/connect/v1` stays reachable for connectors |
| **Application** | Three filter chains, deny by default; roles per environment; CSRF on browser changes; `__Host-` session cookie (HttpOnly, Secure, SameSite=Lax); body limits before parsing (1 MB connector, 256 KB management); JSON depth and string limits; per-token rate limits; security headers (CSP `default-src 'self'`, `frame-ancestors 'none'`); RFC 9457 errors without internals; audit of every change |
| **Data** | Private subnet, reachable only from the server (security group or NetworkPolicy); TLS `verify-full`; encryption at rest including backups and snapshots; least-privilege database role that owns only the Jobplane schema |
| **Secrets** | Secret store, never images or config files; agent tokens stored as SHA-256 hashes; channel settings in AES-256-GCM with a key-ID byte for rotation; database credential rotation through the secret store |
| **Egress** | SSRF guard (HTTPS only, resolve at send time, block private, loopback, link-local and metadata addresses, no redirects); network allow-list as a second line |

### 6.5 Credential planes

```mermaid
flowchart TB
    subgraph PL1["Plane 1 · People (OIDC, backend-for-frontend)"]
        direction LR
        U1["Lead · on-call · admin"] -->|"session cookie + CSRF header"| S1["jobplane-server<br/>UI and /api/v1"]
        S1 -->|"authorization code exchange"| I1["Identity provider"]
    end
    subgraph PL2["Plane 2 · Automation"]
        direction LR
        U2["Scripts · CI · IaC"] -->|"bearer JWT from the same IdP"| S2["jobplane-server<br/>/api/v1"]
    end
    subgraph PL3["Plane 3 · Connectors"]
        direction LR
        U3["Starter · agent · jobctl · check-ins"] -->|"bearer jp_agt_ token<br/>one environment · INGEST / CONTROL"| S3["jobplane-server<br/>/connect/v1"]
    end
    PL1 ~~~ PL2 ~~~ PL3
```

People need single sign-on without tokens in the browser; automation needs non-interactive credentials from the same provider; connectors are machines across many hosts and need credentials that can be revoked one at a time and reach one environment only ([ADR-008](../decisions/ADR-008-authentication-bff-and-agent-tokens.md)). Sessions end at logout or expiry, JWTs by short lifetime, agent tokens immediately on revocation.

### 6.6 Authorization

| Action | `VIEWER` | `OPERATOR` | `ADMIN` |
|---|---|---|---|
| View jobs, runs, statistics, instances, alerts | Yes | Yes | Yes |
| View job logs in production environments | No | Yes | Yes |
| Pause, resume, reschedule, run now, cancel; acknowledge alerts; job settings | No | Yes | Yes |
| Tokens, channels, routes, role bindings, environments, audit log | No | No | Yes |

Roles bind to users or identity-provider groups, per environment or for all; no binding means no access ([HLD §10](02-high-level-design.md#10-access-model)).

### 6.7 Most exposed surfaces

| Surface or input | Threat | Containment |
|---|---|---|
| `/connect/v1` and check-ins (reachable from many networks) | Token guessing, flooding, oversized or crafted payloads | Tokens with 256 random bits and a checksum (garbage rejected before any database lookup); WAF and per-token rate limits; size limits; timestamp window; parameterized SQL; environment scoping |
| Job log excerpts | Secrets or personal data stored; script injection in the UI | Redacted twice; 64 KB cap; shown as text; `OPERATOR` in production; 14-day retention |
| Webhook URLs | SSRF to internal services or cloud metadata | SSRF guard plus egress allow-list |
| Cron expressions (reschedule) | Malformed schedules | Validated in the job's own dialect |
| Job keys, labels, instance attributes | Oversized values, script injection | Length and count limits; escaped in the UI |

A leaked agent token reaches one environment, can be revoked at once, and can only report runs or apply controls to jobs that already exist.

### 6.8 Blast-radius controls

- **No arbitrary execution:** control actions only pause, resume, re-run or reschedule existing jobs ([ADR-011](../decisions/ADR-011-control-limited-to-defined-jobs.md)).
- **Capabilities come from connectors**, so the server can't grant itself one.
- **Environment isolation** for agent tokens; other environments answer `404`.
- **Kubernetes:** namespace-scoped bindings, read-only mode, optional admission policy.
- **Audit** of every control action, configuration change, token change and registration.

---

## 7. Data Architecture

### 7.1 Persistence choice

PostgreSQL is the only store, for four reasons that map to requirements ([ADR-002](../decisions/ADR-002-postgresql-only-infrastructure.md)): strong consistency for desired state, commands and alerts; unique constraints that make idempotency atomic; native time-range partitioning for run history; and built-in coordination primitives (`SKIP LOCKED`, advisory locks, `LISTEN/NOTIFY`) that replace a message broker and a lock service. Aggregates use JPA; high-volume paths use `JdbcClient` with explicit SQL ([ADR-010](../decisions/ADR-010-hybrid-persistence-jpa-and-jdbc.md)). Full schema: [LLD §5](03-low-level-design.md#5-database-schema).

### 7.2 Logical data model

**Catalogue, instances and runs:**

```mermaid
erDiagram
    ENVIRONMENT ||--o{ SERVICE : contains
    ENVIRONMENT ||--o{ AGENT : "registers in"
    SERVICE ||--|| SERVICE_ACTIVITY : "silence state"
    AGENT ||--o{ AGENT_SERVICE : reports
    SERVICE ||--o{ AGENT_SERVICE : "reported by"
    SERVICE ||--o{ JOB : owns
    JOB ||--|| JOB_ACTIVITY : "hot state"
    AGENT ||--o{ AGENT_JOB_STATE : "applies and runs"
    JOB ||--o{ AGENT_JOB_STATE : "per instance"
    JOB ||--o{ RUN_IN_FLIGHT : "running now"
    JOB ||--o{ RUN : history
    RUN ||--o| RUN_LOG : "log excerpt"
    JOB ||--o{ RUN_ROLLUP_MINUTE : "per minute"
    JOB ||--o{ RUN_ROLLUP_HOUR : "per hour"
    AGENT ||--o{ INGEST_BATCH : sends

    ENVIRONMENT {
        uuid id PK
        string name UK
        boolean is_production
    }
    SERVICE {
        uuid id PK
        uuid environment_id FK
        string name
        int max_replicas_hint
    }
    AGENT {
        uuid id PK
        uuid instance_id UK
        string connector_type
        jsonb attributes
        string status
        timestamptz last_seen_at
    }
    JOB {
        uuid id PK
        uuid service_id FK
        string job_key
        string schedule_kind
        string concurrency
        string single_run_guard
        string work_key
        boolean desired_paused
        bigint desired_state_seq
    }
    JOB_ACTIVITY {
        uuid job_id PK
        timestamptz last_scheduled_activity_at
        timestamptz next_check_at
        bigint learned_p95_ms
        string[] active_findings
    }
    AGENT_JOB_STATE {
        uuid agent_id PK
        uuid job_id PK
        string[] capabilities
        bigint applied_state_seq
        string last_status
        int runs_total
        int lost_total
    }
    RUN_IN_FLIGHT {
        uuid run_id PK
        uuid job_id FK
        uuid agent_id
        timestamptz started_at
    }
    RUN {
        uuid id PK
        timestamptz started_at PK
        uuid job_id FK
        uuid agent_id
        string status
        string end_reason
        jsonb executor
        string kept_because
    }
    RUN_ROLLUP_MINUTE {
        uuid job_id PK
        timestamptz bucket PK
        int runs
        int failures
        int lost
        int[] duration_hist
    }
```

**Control, alerting, notification and access:**

```mermaid
erDiagram
    JOB ||--o{ COMMAND : receives
    AGENT |o--o{ COMMAND : "claims or is pinned"
    SERVICE ||--o{ ALERT : raises
    JOB |o--o{ ALERT : raises
    ALERT ||--o{ NOTIFICATION_DELIVERY : "sent as"
    NOTIFICATION_CHANNEL ||--o{ NOTIFICATION_DELIVERY : delivers
    NOTIFICATION_CHANNEL ||--o{ NOTIFICATION_ROUTE : "target of"
    ENVIRONMENT |o--o{ NOTIFICATION_ROUTE : "filters by"
    ENVIRONMENT ||--o{ AGENT_TOKEN : issues
    ENVIRONMENT |o--o{ ROLE_BINDING : scopes

    COMMAND {
        uuid id PK
        uuid job_id FK
        string type
        string status
        string idempotency_key
        uuid target_agent_id
        uuid claimed_by_agent_id
        timestamptz lease_expires_at
    }
    ALERT {
        uuid id PK
        uuid service_id FK
        uuid job_id FK
        string type
        string severity
        string status
        int occurrences
    }
    NOTIFICATION_CHANNEL {
        uuid id PK
        string type
        bytea config_encrypted
    }
    NOTIFICATION_ROUTE {
        uuid id PK
        uuid environment_id FK
        string min_severity
        uuid channel_id FK
    }
    NOTIFICATION_DELIVERY {
        uuid id PK
        uuid alert_id FK
        uuid channel_id FK
        string event
        string status
    }
    AGENT_TOKEN {
        uuid id PK
        uuid environment_id FK
        bytea token_hash UK
        string[] scopes
        timestamptz revoked_at
    }
    ROLE_BINDING {
        uuid id PK
        string subject
        string role
        uuid environment_id FK
    }
    AUDIT_EVENT {
        uuid id PK
        timestamptz occurred_at PK
        string actor
        string action
        string target_id
    }
```

### 7.3 Data lifecycle

```mermaid
flowchart LR
    EVT["Run events<br/>from connectors"] --> INGT["ingest<br/>one transaction per batch"]
    INGT --> INF["run_in_flight<br/>while running"]
    INGT --> RUNT["run<br/>NORMAL: every run<br/>HIGH: failures, slow, manual, samples"]
    INGT --> RMIN["run_rollup_minute<br/>every run"]
    INGT --> HOTT["job_activity · agent_job_state<br/>hot state"]
    LOGIN["Log excerpts"] --> RLOG["run_log"]
    RMIN -->|"downsampled after each hour"| RHOUR["run_rollup_hour"]
    MNTT["maintenance (hourly)"] -->|"drop partitions past retention"| RUNT & RLOG & RMIN & RHOUR
    HISR["history: UI and API"] -.->|"reads"| RUNT & RMIN & RHOUR & HOTT & INF
```

| Table | Partitioning | Retention | Removed by |
|---|---|---|---|
| `run` | Daily on `started_at` | 30 days | Partition drop |
| `run_log` | Daily | 14 days | Partition drop |
| `run_rollup_minute` | Daily on `bucket` | 30 days | Partition drop |
| `run_rollup_hour` | Monthly | 400 days | Partition drop |
| `audit_event` | Monthly | 365 days | Partition drop |
| `ingest_batch` | None | 7 days | Chunked deletes |
| `command` | None | 90 days | Chunked deletes |
| Resolved `alert` | None | 400 days | Chunked deletes |
| Gone `agent` | None | 7 days after gone | Delete (cascades to its instance state) |

### 7.4 Ownership and shared hot tables

Each module writes only its own tables (§4.1), except two tables updated on almost every run, whose columns each have exactly one writer:

| Table | Columns | Written by |
|---|---|---|
| `job_activity` | Last start, finish and outcome; last scheduled activity; consecutive counters; observed runs; last sampled; reported next fire time | `ingest` |
| `job_activity` | Next check, last expected check, active findings, duplicate and single windows | `detection` |
| `job_activity` | Learned p95 | `maintenance` |
| `agent_job_state` | Row creation, capabilities | `catalog` |
| `agent_job_state` | Actual paused and schedule, applied sequence (from `JOB_STATE`); last start; last run; lifetime counters | `ingest` |

### 7.5 Isolation model

One organization per installation ([ADR-009](../decisions/ADR-009-single-tenant-per-install.md)). The isolation boundary inside an installation is the **environment**:

1. Every agent token belongs to one environment; every connector query filters by it, and other environments' resources answer `404`.
2. Role bindings are per environment (or all), so a user can be `OPERATOR` in staging and `VIEWER` in production.
3. Notification routes filter by environment and service.

Row-level security isn't used: with one organization per installation, application-layer scoping with tests is the agreed control. It can be added later as a backstop if multi-tenancy ever arrives.

### 7.6 Backup, retention, and privacy

- **Backups:** automated daily backups with point-in-time recovery on the managed database (self-hosted: the operator's WAL archiving to object storage), encrypted at rest.
- **What matters most:** configuration tables (environments, tokens, role bindings, channels, routes, job settings, desired state) are small and critical; history tables are large and only matter going forward.
- **Encryption key:** back it up in the secret store separately. A database backup without it can't decrypt channel settings, by design.
- **Restore behaviour:** connectors heal on their own. An unknown agent ID gets `AGENT_NOT_FOUND`, so the connector registers again and receives the restored desired state. Commands in flight at the time of the failure may end `UNKNOWN`.
- **Privacy:** personal data is minimal: user identifiers in role bindings, `requested_by`, `acknowledged_by` and audit actors, plus whatever job logs contain. Job logs are redacted twice and kept 14 days. Removing a person deletes their role bindings; audit actor IDs stay for 365 days as a security record.

### 7.7 Data classification

| Data | Sensitivity | Protection | Kept for |
|---|---|---|---|
| Agent tokens | Secret | SHA-256 hash only; prefix shown | Until revoked or expired |
| Channel settings (webhook URLs, SMTP passwords, signing secrets) | Secret | AES-256-GCM; key from the secret store | Until deleted |
| Job log excerpts | May contain personal data or secrets | Redacted twice; 64 KB cap; `OPERATOR` in production | 14 days |
| Run rows (errors, hosts, trace IDs) | Internal | Role-based access | 30 days |
| Summaries | Internal | Role-based access | 30 / 400 days |
| Instance attributes | Internal | Role-based access | Instance life + 7 days |
| User identifiers | Personal data | Role-based access; never in application logs | Audit: 365 days |

### 7.8 Rules every migration is reviewed against

1. Flyway only; library tables (Spring Modulith, Spring Session) are copied into migrations too.
2. Time series are partitioned and dropped by partition, never deleted row by row.
3. Anything updated per run lives in a narrow table with a lower fill factor.
4. Idempotency is a unique constraint (batch IDs, idempotency keys, one active alert, one delivery per alert, channel and event).
5. No plaintext secrets.
6. Parameterized SQL only.

---

## 8. Runtime Integration Architecture

The most important runtime decision: **connectors pull and the server never calls them.** A connector registers, ships events in batches, and keeps one long-poll open for instructions. The server answers each long-poll as soon as there's work, or after 30 s.

### 8.1 Connector lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant C as Connector (starter, agent or jobctl)
    participant S as jobplane-server
    participant DB as PostgreSQL
    C->>S: POST /connect/v1/registrations (instance attributes, jobs, capabilities)
    S->>DB: upsert service, agent, jobs, instance state
    S-->>C: agentId, desired state, stateSeq
    par Reporting
        loop every second or 200 events
            C->>S: POST /connect/v1/event-batches (batchId, events)
            S->>DB: claim batchId, write runs and summaries in one transaction
            S-->>C: 202 accepted (202 duplicate on a replay)
        end
    and Control
        loop until shutdown
            C->>S: POST /connect/v1/agents/{id}/polls (sinceSeq, wait 30 s)
            S-->>C: desired-state changes and claimed commands, or 204
            C->>S: PUT /connect/v1/commands/{id}/result
        end
    end
    C->>S: DELETE /connect/v1/agents/{id} (graceful shutdown)
```

**Resilience properties:** event delivery is at least once and storage is exactly once, because each `batchId` is claimed in the same transaction as its writes and retries reuse the same `batchId`. The long-poll is also the heartbeat. Instances silent for 90 s are marked `SILENT` and their in-flight runs end `LOST`. If the server is slow or down, applications are unaffected: connectors buffer and fail open. Run-now commands are claimed by exactly one instance and never repeated when their outcome is unknown.

### 8.2 Connector protocol

All under `/connect/v1` ([LLD §6](03-low-level-design.md#6-connector-protocol-contract)).

| Message | Purpose | Idempotency |
|---|---|---|
| `POST /registrations` | Instance attributes, jobs, capabilities; returns agent ID and desired state | Same instance ID, same agent |
| `POST /event-batches` | `RUN_STARTED`, `RUN_FINISHED`, `RUN_SKIPPED`, `JOB_STATE`, `SERVICE_TOPOLOGY` | `batchId` claimed once |
| `POST /agents/{id}/polls` | Desired-state changes and claimable commands; heartbeat | Level-based state; commands claimed once |
| `PUT /commands/{id}/result` | Command outcome | Same result again is a no-op |
| `PUT /runs/{id}/log` | Redacted log excerpt | Replace |
| `DELETE /agents/{id}` | Graceful shutdown | Idempotent |
| `POST /check-ins` | Simplest integration | Safe to retry with `runId` |

Limits: 1 MB bodies, 500 events per batch, 64 KB logs, 2,000 jobs per registration. Rate limits per token: 50 batches and 20 check-ins per second; 2 polls per second per agent.

### 8.3 Internal domain events

Spring Modulith persisted events, for low-volume facts only; run signals are direct calls from `ingest` to `detection`.

| Event | Producer → consumers | Purpose |
|---|---|---|
| `JobDiscovered`, `JobStale`, `AgentRegistered` | `catalog` → `audit` | Catalogue history |
| `DesiredStateChanged`, `CommandRequested`, `CommandCompleted` | `control` → `audit` | Who changed or ran what |
| `FindingRaised`, `FindingCleared` | `detection` → `alerting` | Open, count, resolve alerts |
| `AlertOpened`, `AlertResolved` | `alerting` → `notification` | Deliver to matching routes |
| `AlertAcknowledged` | `alerting` → `audit` | Who acknowledged what |
| `AgentTokenCreated`, `AgentTokenRevoked` | `access` → `audit` | Token lifecycle |

### 8.4 External integrations

| System | Called by | Timeouts and retries | When it fails |
|---|---|---|---|
| Identity provider | `access` | Explicit connect and read timeouts (values set in the specs); JWKS cached | New sign-ins fail; sessions continue |
| Slack, Discord, webhooks, SMTP | `notification` | 5 s; retries with backoff; circuit breaker per channel | Delivery `FAILED`, re-published later |
| Kubernetes API | Agent | fabric8 defaults; informer resync | Agent silent; CronJobs keep running |
| PostgreSQL | Server | Pool timeouts (set in the specs) | Readiness fails; connectors back off |

### 8.5 The flows that matter

| # | Flow | Components, in order | Contract points | Diagram |
|---|---|---|---|---|
| 1 | Sign-in and UI requests | Browser → `access` → identity provider → module controller | No session `401`; CSRF on changes; role per environment; no role `403` | §8.6 |
| 2 | Connector startup | Starter → `ingest` → `catalog` → `control` | Same instance ID, same agent; startup never waits; paused jobs start paused | [HLD §6.1](02-high-level-design.md#61-registration-and-discovery) |
| 3 | Run reporting | Aspect → buffer → shipper → `ingest` → `detection` | One transaction per batch; replays are no-ops; job threads never block | [HLD §6.2](02-high-level-design.md#62-run-reporting-and-sampling) |
| 4 | Missed run to notification | Evaluator → rules → `alerting` → `notification` | Alert within grace + 15 s; one active alert; silent services suppress | [HLD §6.3](02-high-level-design.md#63-missed-run-alert-and-notification) |
| 5 | Pause across instances | UI → `control` → `pg_notify` → long-polls → connectors | `If-Match`; new instances start paused; GitOps reverts visible | [HLD §6.4](02-high-level-design.md#64-pause-across-several-instances-desired-state) |
| 6 | Run now | UI → `control` → claim by one agent → result | One claimer; `UNKNOWN` never re-queued; pinning needs `TARGETED_TRIGGER` | [HLD §6.5](02-high-level-design.md#65-run-now-one-shot-command) |
| 7 | Instance crash mid-run | Liveness scanner → run `LOST` → `FAILED_RUN` | About 90 s; watcher silence never marks runs lost | [HLD §6.7](02-high-level-design.md#67-an-instance-crashes-mid-run) |
| 8 | Double run | `ingest` → `DuplicateRunRule` → alert | Risk at registration; lock losers report nothing | [HLD §7.1](02-high-level-design.md#71-double-runs) |
| 9 | Silent service | Liveness scanner → `SERVICE_SILENT` → suppression | Rolling deploys under 2 minutes raise nothing | [HLD §6.6](02-high-level-design.md#66-a-service-goes-silent) |

### 8.6 Sign-in and every UI request

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser (React UI)
    participant S as jobplane-server (access)
    participant IdP as Identity provider
    participant DB as PostgreSQL
    B->>S: GET /api/v1/me (no session)
    S-->>B: 401
    B->>S: GET /oauth2/authorization/jobplane
    S-->>B: redirect to the identity provider (authorization code flow)
    B->>IdP: sign in
    IdP-->>B: redirect back with a code
    B->>S: GET /login/oauth2/code/jobplane
    S->>IdP: exchange the code for tokens (server side)
    S->>DB: store the session (Spring Session JDBC)
    S-->>B: session cookie (HttpOnly, Secure, SameSite=Lax) and CSRF cookie
    B->>S: PUT /api/v1/jobs/{id}/desired-state (cookie, CSRF header, If-Match)
    S->>S: user and groups to a role in this job's environment (cached 60 s)
    S-->>B: 200, or 403 without the role, or 412 if the state changed meanwhile
```

### 8.7 State machines

| Machine | States | Moved by | Spec |
|---|---|---|---|
| Run | `RUNNING` → `SUCCEEDED`, `FAILED`, `INTERRUPTED`, `LOST`; or `SKIPPED` | Connector reports; liveness scanner; late reports replace `LOST` | [LLD §9.1](03-low-level-design.md#91-run) |
| Command | `PENDING` → `CLAIMED` → `SUCCEEDED`, `FAILED`, `REJECTED`, `UNKNOWN`; or `EXPIRED` | `control`; agent result; late run evidence | [LLD §9.2](03-low-level-design.md#92-command) |
| Alert | `OPEN` → `ACKNOWLEDGED` → `RESOLVED` | Finding transitions; operators | [LLD §9.3](03-low-level-design.md#93-alert) |
| Desired state per instance | Not applied → applied, or reverted by another controller | `JOB_STATE` reports | [LLD §9.4](03-low-level-design.md#94-desired-state-convergence) |
| Instance | `ACTIVE` → `SILENT` (90 s) → `GONE` (24 h) → purged (7 days) | Polls, liveness scanner, deregistration | [LLD §10.7](03-low-level-design.md#107-agent-liveness-and-silent-services) |
| Job | `ACTIVE` → `STALE` (24 h unreported) | Registrations, maintenance | [HLD §6.1](02-high-level-design.md#61-registration-and-discovery) |

### 8.8 Desired state versus one-shot commands

Every control action takes one of two paths ([ADR-005](../decisions/ADR-005-desired-state-and-one-shot-commands.md)). Anything that must hold on **every** instance, including ones that start later, is desired state. Anything that must happen **once** is a command.

```mermaid
flowchart TB
    subgraph DS["Desired state: pause · resume · reschedule"]
        direction TB
        DS1["PUT /desired-state<br/>If-Match"] --> DS2["desired columns updated<br/>seq = next · pg_notify"]
        DS2 --> DS3["every instance's long-poll<br/>gets changes since its seq"]
        DS3 --> DS4["each instance applies<br/>and reports appliedSeq"]
        DS4 --> DS5["UI: 3 of 3 applied ·<br/>new pods start paused"]
    end
    subgraph CMD["One-shot command: run now · cancel"]
        direction TB
        CM1["POST /commands<br/>Idempotency-Key"] --> CM2["PENDING · RUN_IN_PROGRESS<br/>check · pg_notify"]
        CM2 --> CM3["exactly one instance claims it<br/>SKIP LOCKED · 60 s lease"]
        CM3 --> CM4["that instance runs the job<br/>once and reports"]
        CM4 --> CM5["SUCCEEDED · FAILED · REJECTED<br/>or UNKNOWN (never re-queued)"]
    end
```

| | Desired state | One-shot command |
|---|---|---|
| Reaches | Every instance, now and later | Exactly one instance |
| Delivery | Re-sent until applied (level-based) | Claimed once, with a 60 s lease |
| If an instance misses it | It receives it on its next poll or registration | It expires, or ends `UNKNOWN` if the claimer went quiet |
| Concurrency guard | `If-Match` on the sequence | `Idempotency-Key`, plus `RUN_IN_PROGRESS` for run-once jobs |
| Shown in the UI as | Convergence per instance | Command status and the resulting run |

### 8.9 Detection timing: when is a run "missed"?

For an hourly job due at 10:00, grace is 10% of the period (6 minutes, clamped between 60 s and 15 minutes). A scheduled start counts from 1 minute before the expected time. The evaluator checks at 10:06; if nothing started, `MISSED_RUN` opens, and the next scheduled start clears it.

```mermaid
gantt
    title Hourly job due at 10:00 (grace 6 min, early tolerance 1 min)
    dateFormat HH:mm
    axisFormat %H:%M
    section Schedule
    Expected start               :milestone, m1, 10:00, 0m
    Early tolerance              :t1, 09:59, 1m
    Grace window                 :g1, 10:00, 6m
    section Evaluator
    Check at expected + grace    :milestone, m2, 10:06, 0m
    MISSED_RUN alert open        :crit, a1, 10:06, 54m
    section Recovery
    Next scheduled start clears it :milestone, m3, 11:00, 0m
```

| Job kind | Deadline | Example |
|---|---|---|
| Cron | Expected start + grace (grace = 10% of the period, 60 s to 15 minutes) | Daily 02:00 job: checked at 02:15 |
| Fixed delay | Last finish + interval + grace (grace = larger of 3 intervals and 30 s) | Every 5 s after the previous run: missed about 35 s after the last finish |
| Fixed rate | Last scheduled start + interval + grace | Every 60 s: missed after 4 minutes |
| Whole service silent | No missed-run checks; one `SERVICE_SILENT` instead | All pods of a service gone for 90 s |

Details and the exact algorithm: [LLD §10.5](03-low-level-design.md#105-missed-runs).

---

## 9. Scalability & Performance

The realistic first deployments are one team or one company with tens of services; the architecture is sized for graceful growth, not premature scale.

| Dimension | Strategy |
|---|---|
| **Server tier** | Stateless, identical replicas behind the load balancer; horizontal scaling on CPU and request metrics. Sessions and coordination live in PostgreSQL, so any replica serves any request |
| **Ingest** | Batched events, one transaction per batch, per-minute summaries aggregated inside the batch, sampling for high-frequency jobs |
| **Detection** | `SKIP LOCKED` batches spread the evaluator across replicas; each tick is capped at 2 s |
| **Long-polls** | One open request per connector, handled with servlet async support and virtual threads |
| **Reads** | Paginated, index-backed queries; charts from summaries, never from raw runs |
| **Storage** | Time partitions keep indexes small; retention drops whole partitions |
| **Later** | A read replica for `history`; extracting `ingest` along its module seam above about 10,000 events per second |

| Target (first release) | Value |
|---|---|
| Jobs, connected instances | 5,000; 1,000 |
| Ingest | 1,000 events/s sustained; 3,000 events/s for one minute |
| Missed-run alert latency | Grace + 15 s |
| Run-now delivery | p95 under 2 s |
| UI lists | p95 under 300 ms |

The capacity estimate behind these targets is in [HLD §11](02-high-level-design.md#11-non-functional-requirements-and-capacity).

---

## 10. Availability & Resilience

### 10.1 High availability

| Component | Approach |
|---|---|
| `jobplane-server` | 2+ replicas across zones; PodDisruptionBudget; readiness gates; graceful shutdown; no leader to fail over |
| PostgreSQL | Multi-AZ standby with automatic failover; the pool reconnects; the `LISTEN` connection reconnects and wakes every waiter |
| Kubernetes agent | One active replica, optional warm standby; leadership moves within one Lease period (15 s) |
| Connectors | 10,000-event buffer, reconnect with backoff, fail open |
| Edge | Managed, multi-AZ load balancer |

**The principle inherited from the design: an outage of Jobplane is a visibility outage, never a job outage.**

### 10.2 Backup and disaster recovery

| Item | Target |
|---|---|
| Recovery-point objective | A few minutes (point-in-time recovery), confirmed per installation |
| Recovery-time objective | About one hour (restore the database, redeploy the chart), confirmed per installation |
| During recovery | Jobs keep running; connectors buffer; after restore they re-register and receive the restored desired state |
| Rebuild | Helm values plus infrastructure-as-code rebuild any environment; the encryption key comes from the secret store |

### 10.3 Failure-mode matrix

| Failure | Keeps working | Degrades | What people see | Recovery |
|---|---|---|---|---|
| **One server replica down** | Everything | Long-polls on that replica drop | Nothing | Connectors reconnect; Kubernetes restarts the pod |
| **All server replicas down** | **Every job**; connectors buffer | Visibility, alerts, control | UI down; no alerts | Restart; buffered events arrive; only the latest expected run is checked, so no alert burst |
| **PostgreSQL down** | Jobs; connectors buffer | Server readiness; connector API `503` + `Retry-After` | UI down | Failover or restore; connectors resend |
| **Identity provider down** | Sessions, unexpired JWTs, all connectors | New sign-ins | Sign-in errors | Restore the identity provider |
| **Channel or SMTP down** | Detection; alerts in the UI | Delivery to that channel | Late alerts or `FAILED` deliveries | Retries; circuit breaker; re-publication |
| **`LISTEN` connection lost** | Everything | Instructions wait up to 30 s | Slower pause or run-now | Reconnect, then wake all waiters |
| **Kubernetes agent down** | CronJobs | Their reporting and control | `SERVICE_SILENT` for those services | Restart; informers report real outcomes |
| **App instance crashes mid-run** | Other instances | That run's outcome | Run `LOST` (`INSTANCE_SILENT`) in about 90 s; alert; Instances tab shows the pod | Late reports correct `LOST` |
| **App shuts down mid-run** | Everything | That run | Run `INTERRUPTED` (`SHUTDOWN`); no alert | — |
| **Network loss app ↔ Jobplane** | The app and its jobs | Reports and control | Under 90 s: nothing; longer: instance silent, runs `LOST` | Buffered events arrive; late reports correct |
| **App restarts while Jobplane unreachable** | The app; jobs run | Pause not applied yet | A paused job may run once | Fail-open by design ([ADR-005](../decisions/ADR-005-desired-state-and-one-shot-commands.md)) |
| **Connector buffer full** | The app | Oldest events dropped | History gaps; dropped-events metric | Ends when the server is reachable |
| **Clock skew on a host** | Everything | Lock-settings check | `GUARD_MISCONFIGURED` when skew beats `lockAtLeastFor` | Fix NTP |
| **Partition maintenance failing** | Everything for up to 7 days | Inserts after the ahead window | Readiness down at next restart | Maintenance alert fires well before |

---

## 11. Observability

Three pillars plus audit, all centralised:

- **Logs:** structured JSON, carrying `traceId`, `spanId`, `environment`, `agentId`, `jobId`, `runId`; shipped to the cluster's log store. Tokens, channel settings and job log excerpts are never logged.
- **Metrics:** Micrometer, scraped by Prometheus on the management port ([LLD §14](03-low-level-design.md#14-observability)).
- **Tracing:** OpenTelemetry spans for every API call, batch, evaluator batch and delivery. Connectors forward each job's own trace ID, so a run page links to the job's trace.
- **Audit:** `audit_event` for every change, queryable by admins.

| Area | Metric | Suggested alert |
|---|---|---|
| Ingest | `jobplane.ingest.events` (rejected), `jobplane.ingest.lag`, `jobplane.ingest.batch.duration` | Rejected above 1% for 10 minutes; lag p95 above 30 s |
| Detection | `jobplane.evaluator.tick.duration`, `jobplane.findings` | Tick above 2 s for 10 minutes |
| Control | `jobplane.control.longpoll.waiters`, `jobplane.control.notify.reconnects`, `jobplane.control.commands` | Waiters drop over 20% in 5 minutes; reconnect loop |
| Notifications | `jobplane.notifications.deliveries` (failed) | Failures on a channel for 15 minutes |
| Instances | `jobplane.agents.connected` | Drop over 20% in 5 minutes |
| Maintenance | `jobplane.maintenance.last_success` | Any task older than 2 hours |
| Connector (in the app) | `jobplane.connector.buffer.size`, `jobplane.connector.events.dropped`, `jobplane.connector.ship.failures` | Buffer above 80%; any dropped events |

---

## 12. CI/CD & Provisioning

```mermaid
flowchart TB
    subgraph VERIFY["1 · Every pull request"]
        direction LR
        PR["Pull request"] --> BUILD["Build · unit tests<br/>Modulith verify"] --> ITEST["Integration tests<br/>local PostgreSQL<br/>JaCoCo 90%"] --> MATRIX["Connector matrix<br/>Boot 2.7 · 3.5 · 4.0<br/>Java 11 to 25"] --> SEC["Supply chain<br/>dependencies · images"]
    end
    subgraph RELEASE["2 · Main branch and release tags"]
        direction LR
        E2E["End-to-end<br/>Compose · Playwright ·<br/>kind · Gatling"] --> ART["Artifacts<br/>images · jars ·<br/>charts · schemas"] --> REL["Publish<br/>Maven Central ·<br/>registry · Helm repo"]
    end
    subgraph INSTALL["3 · Installations"]
        direction LR
        INST["Helm or GitOps<br/>Argo CD · Flux"]
    end
    VERIFY --> RELEASE --> INSTALL
```

| Gate | Why it's a gate, not a review |
|---|---|
| Module boundaries (`ApplicationModules.verify()`) | Keeps the monolith splittable |
| Coverage target (90% line and branch, JaCoCo) | Team standard, enforced in CI |
| Connector compatibility matrix | A starter that fails to load breaks someone's app |
| Protocol compatibility (server N with connectors N−1 and N) | Connectors upgrade on their own schedule |
| Dependency and image scanning | Known-vulnerable dependencies block the release |
| End-to-end flows (happy and failure paths) | Every business flow has an end-to-end test ([LLD §15](03-low-level-design.md#15-testing-strategy)) |

**Provisioning:** the project ships Helm charts (server, agent) and a Compose stack. Installations deploy them with Helm or GitOps. Cloud resources (database, secrets, load balancer, WAF) come from the installer's infrastructure-as-code; an AWS reference module is planned.

**Upgrades and compatibility:**

| Component | How it upgrades | What keeps it safe |
|---|---|---|
| `jobplane-server` | Rolling update, one new pod at a time (`maxUnavailable: 0`) | Flyway migrates at startup under its own lock, so only one replica migrates. Migrations are expand-then-contract: a release only adds, and columns are dropped one release after code stops using them, so old and new pods can run side by side |
| Connectors | With each application, on its own schedule | Server N accepts connectors N−1 and N (a CI gate); changes within protocol v1 are additive |
| Kubernetes agent | Rolling update | Leadership moves through the Lease within 15 s; the new leader re-reads Jobs from the API, so no run is lost |
| UI | Ships inside the server image | Always the same version as the API it calls |
| PostgreSQL major version | Managed upgrade in a maintenance window | Jobplane is unavailable meanwhile (visibility only); jobs keep running and connectors buffer |

---

## 13. Security & Compliance Summary

| Area | Control |
|---|---|
| **Authentication** | OIDC backend-for-frontend for people; JWT for automation; opaque, hashed, environment-scoped agent tokens for connectors |
| **Authorization** | `VIEWER`, `OPERATOR`, `ADMIN` per environment; deny by default; capabilities declared by connectors |
| **Isolation** | One organization per installation; environment scoping enforced on every connector query |
| **Control safety** | Existing jobs only; namespace-scoped Kubernetes permissions; read-only mode; admission policy option |
| **Data protection** | TLS in transit; encryption at rest including backups; hashed tokens; AES-256-GCM channel settings |
| **Secrets** | Secret store only; key-ID byte for key rotation; credential rotation through the store |
| **Privacy** | Minimal personal data; log redaction in two places; 14-day log retention; retention per table |
| **Edge** | WAF, rate limits, optional IP allow-list for UI and API |
| **Egress** | SSRF guard plus network allow-list |
| **Supply chain** | No third-party runtime dependencies in connectors; dependency and image scanning in CI |
| **Auditability** | Append-only audit trail for every change, kept 365 days |

---

## 14. Capacity & Sizing Assumptions

Sized for the first-release targets in §9: 5,000 jobs and 1,000 connected instances.

| Part | Size |
|---|---|
| `jobplane-server` | 2 replicas, 1 vCPU and 1 GiB each |
| PostgreSQL | 2 vCPU, 4 GiB RAM, about 20 GB disk at steady state |
| Kubernetes agent | One small pod per cluster; requests set in the chart |
| In-app connector | Under 10 MB heap, under 1% CPU at 10 events/s |
| Load balancer | Idle timeout 60 s (above the 30 s long-poll) |

Steady-state storage is about 15 GB (summaries about 9 GB at the upper bound, runs about 2.4 GB, logs about 1.1 GB). The architecture scales horizontally beyond this without redesign; sizing is revisited against real usage, not fixed in advance.

---

## 15. Risks & Assumptions

**Assumptions:** installations have Kubernetes 1.27+ (for the agent) and PostgreSQL 16+; an OIDC identity provider exists; the server can reach notification channels through controlled egress; connectors can reach the server over HTTPS; hosts keep their clocks in sync with NTP.

| Risk | Mitigation |
|---|---|
| GitOps tools undo a CronJob pause or schedule change | `ignoreDifferences` snippet; "not converged" shown in the UI |
| Expected-time calculation differs from the real scheduler on daylight-saving days | Prefer the framework's own next fire time; characterization tests against Spring, Quartz and Kubernetes |
| Platform teams refuse an agent that can change CronJobs | Namespace-scoped bindings; read-only mode |
| One starter artifact can't stay on stable APIs across Spring Boot 2.7 to 4 | Early spike; fall back to one artifact per Spring Boot generation ([ADR-013](../decisions/ADR-013-connector-compatibility-java11.md)) |
| Agent tokens sent in plaintext inside a cluster | Mesh mTLS or server-side TLS recommended; HTTPS mandatory outside the cluster |
| Scope creep into a scheduler | [ADR-001](../decisions/ADR-001-control-plane-not-scheduler.md) and the one-pager's "not doing" list |

Open questions carried into the specs: product name and license; job identity across renames; exact JSON Schemas for protocol v1; identity-provider and database timeout values ([LLD §16](03-low-level-design.md#16-open-items-for-the-specs)).

---

## 16. Developer Quick Reference

### 16.1 Where does X belong?

| You're building | It goes in | Pattern to copy |
|---|---|---|
| A connector for another language or platform | A new connector speaking protocol v1 | `jobplane-connector-core`: bounded buffer, stable `batchId`, long-poll loop, fail-open |
| A new detection rule | `detection.rule` (`TimeDrivenRule` or `RunSignalRule`) | Publish only through `FindingTransitionService`; new alert type needs a migration and an HLD §7 row |
| A new notification channel | `notification.client`, a `NotificationSender` | Timeout, retry, circuit breaker, SSRF guard, encrypted settings |
| A new control action | A connector capability plus `control` | Check [ADR-011](../decisions/ADR-011-control-limited-to-defined-jobs.md) first |
| A new field from connectors | `jobplane-protocol`, its JSON Schema, `ingest` mapping | Additive and optional only |
| A new screen | `jobplane-ui` plus `history` read endpoints | Paginated, permission-checked, capability-aware |
| A new table | The owning module's Flyway migration | Partition time series; retention in `maintenance` |
| A new background task | `maintenance` or `detection` | `SKIP LOCKED` or advisory lock; idempotent; `last_success` metric |

### 16.2 Patterns you must not reinvent

1. **Claim with a unique constraint**; never check, then insert.
2. **Share work with `SKIP LOCKED`; advisory locks for singletons**; no leader election on the server.
3. **`pg_notify` in the same transaction as the change, plus a re-check**; `NOTIFY` isn't durable.
4. **Desired state** for anything that must hold on every instance; **one-shot commands** for anything that must happen once.
5. **Connectors fail open** and never block a job thread.
6. **Hot state in narrow tables; time series in partitions** that are dropped, not deleted.
7. **Permissions per environment**; agents asking about another environment get `404`.

### 16.3 Traceability index

| This document | High-level design | Low-level design | Decisions |
|---|---|---|---|
| §2, §3 context and containers | §1, §3 | §2 | ADR-001, ADR-002, ADR-003 |
| §4 components | §3, §4 | §3, §4, §11 | ADR-004, ADR-010, ADR-013 |
| §5 deployment | §11, §13 | §13 | ADR-002 |
| §6 network and security | §10 | §12 | ADR-008, ADR-011 |
| §7 data | §2.3, §8 | §5, §10.11 | ADR-002, ADR-009, ADR-010 |
| §8 runtime integration | §4, §6, §9 | §6, §9, §10 | ADR-005, ADR-006, ADR-012 |
| §9 to §14 operations | §11 | §14, §15 | — |

---

## 17. Appendix: Technology Inventory

| Concern | Technology | Role |
|---|---|---|
| Server runtime | Java 25 (LTS), Spring Boot 4.0.x | Modular-monolith compute |
| Module boundaries | Spring Modulith 2.x | Enforced modules, persisted event log |
| Persistence | PostgreSQL 16+, Flyway, Spring Data JPA, `JdbcClient` | System of record, coordination |
| Sessions | Spring Session JDBC | Sessions shared by every replica |
| Schedules | cron-utils | Cron parsing and next-time calculation |
| Security | Spring Security 7 | OIDC login, JWT resource server, agent tokens |
| Resilience | Resilience4j | Retries, circuit breakers, rate limits |
| Observability | Micrometer, OpenTelemetry, Actuator, structured logs | Metrics, traces, probes |
| API docs | springdoc-openapi | OpenAPI for both APIs |
| Boilerplate | Lombok, MapStruct; records (server), `@Value` classes (connectors) | Immutable types, mapping |
| UI | React, TypeScript, Vite, TanStack Query, a chart library | All screens |
| Kubernetes agent | Java 25, Spring Boot 4, fabric8 kubernetes-client | Informers, leader election, commands |
| Connector libraries | Java 11, JDK `HttpClient`, vendored Gson streaming JSON | In-app integration with no runtime dependencies |
| Build and quality | Maven, JaCoCo, Spotless, OWASP Dependency-Check | Build, coverage, formatting, vulnerability gates |
| Tests | JUnit 5, Mockito, AssertJ, Awaitility, jqwik, fabric8 mock server, Gatling, Playwright | Unit to end-to-end |
| Packaging | OCI images (Spring Boot buildpacks), Helm charts, Maven Central | Distribution |
| Edge (reference) | ALB + AWS WAF, or Traefik / NGINX ingress | TLS, routing, edge protection |
| Secrets (reference) | Secrets Manager + KMS, or Vault | Credentials, encryption key |

---

## 18. Appendix: Glossary

| Term | Meaning |
|---|---|
| Agent (instance) | One running connector: one pod of an app with the starter, or one Kubernetes agent. Has an instance ID and OpenTelemetry-style attributes |
| Alert | The user-facing record of a finding, with a lifecycle (`OPEN`, `ACKNOWLEDGED`, `RESOLVED`) and notifications |
| Capability | What a connector can do to a job: `PAUSE`, `TRIGGER`, `TARGETED_TRIGGER`, `RESCHEDULE`, `CANCEL` |
| Check-in | A run reported over plain HTTP by a script, without a connector library |
| Command | A one-shot instruction (`TRIGGER`, `CANCEL_RUN`) claimed by exactly one instance |
| Concurrency | `SINGLE_EXPECTED` (run once per fire across all instances) or `ALLOWED` (every instance may run it) |
| Connector | A kind of integration: Spring starter, Kubernetes agent, `jobctl`, check-in API |
| Desired state | What Jobplane wants for a job on every instance: paused or not, schedule override |
| End reason | Why a run ended other than successfully: `EXCEPTION`, `EXIT_CODE`, `OOM_KILLED`, `SHUTDOWN`, `INSTANCE_SILENT` and others |
| Environment | A deployment stage such as `dev` or `prod`; the boundary for tokens and permissions |
| Finding | A condition a detection rule found, such as a missed run; becomes an alert |
| Frequency class | `HIGH` for jobs that run more than once a minute (sampled storage), otherwise `NORMAL` |
| Grace | How long after the expected start a run may begin before it counts as missed |
| Job key | A job's identity inside its service, such as `com.example.billing.InvoiceJob#closeDay` or `billing/ledger-export` |
| Long-poll | A connector request the server holds open for up to 30 s until there is something to send |
| Run | One execution of a job, with the instance that ran it, a status and an end reason |
| Service | A deployable application inside an environment |
| Single-run guard | What stops a job running on two instances at once: ShedLock, clustered Quartz, the CronJob controller, or a declared guard |
| Work group | Jobs in different services linked by a shared work key, checked for double runs as one job |

---

**Related documents:**

- [Idea one-pager](../job-control-plane.md): problem, gap, scope, "not doing" list
- [High-level design](02-high-level-design.md): domain model, modules, flows, rules, guarantees, capacity
- [Low-level design](03-low-level-design.md): schema, API contracts, state machines, algorithms, configuration, tests
- [Decisions](../decisions/): ADR-001 to ADR-013
