# Jobplane: System Architecture

> **Runtime, deployment, network, security, data and operational architecture for Jobplane, the open-source control plane for scheduled jobs. This document realises the logical design in the [high-level design](02-high-level-design.md) as a concrete, deployable system, down to every component.**

| Field | Value |
|---|---|
| Document | System Architecture |
| Version | 3.0 |
| Status | Draft for review. Working name "Jobplane", CLI "jobctl"; rename before publishing |
| Date | 2026-12-18 |
| Audience | Architects, platform and DevOps engineers, engineering leads, security reviewers, contributors |
| Stack | Server: Java 25, Spring Boot 4.2, Spring Modulith, React + TypeScript. Connectors: Java 11+, Spring Boot 2.7 to 4. Data: PostgreSQL 16+. Runtime: Kubernetes 1.30+ (or Docker Compose for trials) |
| Derived from | [Idea one-pager](../job-control-plane.md), [high-level design](02-high-level-design.md), [low-level design](03-low-level-design.md) |
| Companion docs | [Decision records ADR-001 to ADR-015](../decisions/) |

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

Jobplane is self-hosted and **provider-neutral**. It needs any conformant Kubernetes 1.30 or later (for the policy that limits what the agent may change) and PostgreSQL 16 or later. A Docker Compose setup covers trials. Section 5 shows a concrete **AWS reference implementation** (EKS, RDS for PostgreSQL, ALB with WAF, Secrets Manager with KMS), and §5.4 maps it to GCP, Azure and self-hosted Kubernetes. The provider is an installation choice, not an architectural constraint.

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
| Company identity provider (any OIDC provider, such as Okta, Entra ID or Keycloak) | Sign people in and check automation tokens | New sign-ins fail; current sessions (up to 8 hours), unexpired automation tokens and all connectors keep working |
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
        direction LR
        BROWSER["Web browser<br/>runs the<br/>React UI"]
        AUTO["Automation<br/>CI pipelines ·<br/>infrastructure<br/>as code"]
    end
    subgraph CONNECTORS["Connectors, next to the jobs"]
        direction LR
        STARTER["Spring Boot<br/>starter<br/>library in each<br/>Spring app<br/>Java 11+"]
        AGENT["Kubernetes<br/>agent · Java 25<br/>one per cluster<br/>uses the<br/>Kubernetes API"]
        CHECKIN["Scripts · cron ·<br/>CI jobs<br/>check-ins over<br/>HTTP"]
    end
    subgraph INSTALL["Jobplane install"]
        SERVER["jobplane-server<br/>Java 25 ·<br/>Spring Boot 4.2<br/>web UI · 2 APIs ·<br/>all the logic<br/>2+ copies"]
        PG[("PostgreSQL 16+<br/>all data")]
    end
    subgraph OUTSIDE["Outside services"]
        IDP["Identity<br/>provider<br/>sign-in"]
        CHN["Slack · email ·<br/>webhooks<br/>alerts"]
    end
    CALLERS -->|"management API<br/>/api/v1"| SERVER
    CONNECTORS -->|"connector API<br/>/connect/v1"| SERVER
    SERVER -->|"JDBC over TLS"| PG
    SERVER --->|"OIDC"| IDP
    SERVER --->|"HTTPS · SMTP"| CHN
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
| **In-app connector** (Spring Boot starter) | Library added to each Spring app; works on Java 11+ and Spring Boot 2.7 to 4 | Finds `@Scheduled` and Quartz jobs, reports every run and each app instance, applies pause and run now inside the app, removes secrets from logs and error messages | Slow down, block or fail a job; open a port; fail the app's health check; pull in other libraries |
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
- **Each module writes only its own tables**, except three shared ones, in which every column has exactly one writer ([§7.4](#74-ownership-and-shared-hot-tables)).
- **Every server copy runs the same background work**, and PostgreSQL makes sure each piece is done once.

```mermaid
flowchart TB
    subgraph EDGE2["Entry: every request"]
        ACC["access<br/>sign-in<br/>tokens · roles"]
    end
    subgraph WRITE["Take in and control"]
        ING["ingest<br/>run reports<br/>check-ins"]
        CAT["catalog<br/>services<br/>instances · jobs"]
        CTL["control<br/>pause · run now<br/>long-poll"]
    end
    subgraph DECIDE["Decide and tell people"]
        DET["detection<br/>spots missed,<br/>failed and<br/>double runs"]
        ALR["alerting<br/>opens and<br/>closes alerts"]
        NTF["notification<br/>Slack · email<br/>webhooks"]
    end
    subgraph READ["Screens and housekeeping"]
        HIS["history<br/>job lists<br/>run history"]
        AUD["audit<br/>who did what,<br/>in every module"]
        MNT["maintenance<br/>cleanup<br/>retention"]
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
    MCP -.-> HIS
    HIS ~~~ AUD
    HIS ~~~ MNT
    style MCP stroke-dasharray: 5 5
```

Solid arrows are direct calls to another module's public API; dotted arrows are stored domain events, listed in [§8.3](#83-internal-domain-events). Labels on the arrows from `access` show which API reaches each module.

Three things aren't drawn, to keep the picture readable: the events that `audit` records, because they come from every module in which people can change something; the calls from `detection` and `maintenance` to `catalog`; and `shared` (errors, pagination, tracing), which every module uses.

**What each module does**

| Module | What it does |
|---|---|
| `access` | Checks every request: signs people in, verifies automation and connector tokens, and enforces each person's role in each environment |
| `catalog` | Keeps the list of environments, services, app instances and jobs, with each job's settings; updates it whenever a connector registers; marks jobs that have disappeared as stale; removes a job when someone says it's gone for good |
| `ingest` | Takes in registrations, run reports, check-ins and log excerpts, and stores each batch exactly once. For jobs that run more than once a minute it keeps summaries and a few single runs instead of every run |
| `control` | Stores each job's pause and schedule settings and one-off commands such as run now, and hands them to connectors over the long-poll |
| `detection` | Runs the rules that spot missed, failed, overrunning and double runs, double-run risk, lock settings that can't prevent double runs, and silent services |
| `alerting` | Opens, acknowledges and resolves alerts, keeping at most one open alert per job and problem type |
| `notification` | Sends alerts to Slack, email or webhooks, with timeouts, retries and a guard against calls to internal addresses |
| `history` | Answers the screens: job lists with health, run history per instance, logs and charts. It only reads |
| `audit` | Keeps an append-only record of who changed what, for 365 days |
| `maintenance` | Creates and drops table partitions, deletes data past its retention period, rolls minute statistics into hourly ones, learns typical run times, and tries internal events again that weren't handled |
| `shared` | Helpers every module uses: the error format, pagination, ETags, the clock, the calculation of due times, IDs and tracing |

<details>
<summary>Developer detail: responsibilities, key classes, tables and specs for each module</summary>

| Component | Responsibilities | Key classes | Primary tables | Spec |
|---|---|---|---|---|
| `access` | Three filter chains (connectors; UI and API; everything else, where only health checks and metrics are allowed); OIDC login as backend-for-frontend with sessions in PostgreSQL; a limit on how long a sign-in lasts, and ending sign-ins; JWT resource server with an audience check; agent tokens (issue, hash, verify, revoke); role bindings; per-environment permission checks, and a check at startup that no endpoint lacks one | `SecurityConfig`, `SessionMaxAgeFilter`, `SignOutService`, `IdentityProviderClient`, `AgentTokenAuthenticationFilter`, `AgentTokenCodec`, `AgentPrincipal`, `CallerSubjects`, `RoleBindingService`, `JobplanePermissionEvaluator`, `EndpointPermissionCheck` | `agent_token`, `role_binding`, Spring Session tables | [LLD §12](03-low-level-design.md#12-security-implementation) |
| `catalog` | Environments, services, instances, jobs; reconciles each registration; job settings; marks jobs `STALE`, and `REMOVED` on request | `CatalogService`, `DiscoveryReconciler` | `environment`, `service`, `agent`, `agent_service`, `job` | [HLD §6.1](02-high-level-design.md#61-registration-and-discovery), [LLD §9.6](03-low-level-design.md#96-job) |
| `ingest` | Registrations, event batches, check-ins, run logs; claims each batch once; sampling; writes in-flight runs, runs, summaries, hot state, per-instance counters; second redaction pass | `EventBatchService`, `CheckInService`, `SamplingPolicy`, `RedactionService`, `InstanceAccumulator` | `ingest_batch`, `run_in_flight`, `run`, `run_log`, `run_rollup_minute` | [LLD §10.1](03-low-level-design.md#101-event-batch-ingest) |
| `control` | Desired state with one global sequence; commands with idempotency keys, `RUN_IN_PROGRESS` check and pinned instances; long-poll; cross-replica wake-ups; lease and expiry sweep | `DesiredStateService`, `CommandService`, `InstructionService`, `LongPollRegistry`, `ControlNotifier`, `ControlNotificationListener` | `command`, `job` desired-state columns | [LLD §10.8](03-low-level-design.md#108-long-poll-and-listennotify) |
| `detection` | Evaluator; time-driven rules (missed run, double-run risk, lock settings); event-driven rules (failure, double run, recovery); overrun and liveness scanners; change-only finding events | `JobEvaluator`, `MissedRunRule`, `DuplicateRiskRule`, `GuardSettingsRule`, `FailureRule`, `DuplicateRunRule`, `RecoveryRule`, `OverrunScanner`, `AgentLivenessScanner`, `FindingTransitionService` | `service_activity` | [HLD §7](02-high-level-design.md#7-detection-rules) |
| `alerting` | Alert lifecycle; one active alert per job and type; acknowledge and resolve with `If-Match` | `AlertService` | `alert` | [LLD §9.3](03-low-level-design.md#93-alert) |
| `notification` | Channels and routes; stores each message, then sends it (*Transactional Outbox*), with timeouts, retries for 24 hours and a circuit breaker per channel; SSRF guard; encrypted settings, with keys that can be changed; signed webhooks | `NotificationDispatcher`, `DeliverySender`, `RouteResolver`, `ChannelService`, `NotificationSender`s, `OutboundUrlValidator`, `ChannelConfigCipher`, `ChannelKeyRotation` | `notification_channel`, `notification_route`, `notification_delivery` | [LLD §10.16](03-low-level-design.md#1016-sending-notifications), [§12.6](03-low-level-design.md#126-outbound-calls) |
| `history` | Read side: lists of services and jobs with their health, run history by instance, logs, time series, Instances tab | Query services | Reads only | [HLD §12](02-high-level-design.md#12-user-interface) |
| `audit` | Append-only audit trail from the domain events of every module in which people can change something | `AuditEventListener` | `audit_event` | [LLD §10.13](03-low-level-design.md#1013-audit-trail) |
| `maintenance` | Creates missing partitions and drops expired ones; retention; hourly check for stale jobs; minute-to-hour downsampling; learned p95; purges; tries internal events again that weren't handled | `PartitionMaintenance`, `RetentionService`, `RollupDownsampler`, `DurationLearner`, `EventRepublisher` | `run_rollup_hour` | [LLD §10.11](03-low-level-design.md#1011-partitions-retention-and-downsampling), [§10.17](03-low-level-design.md#1017-internal-events-that-arent-handled) |
| `shared` | RFC 9457 errors, pagination, ETags, `Clock`, schedule calculators, `Uuid7`, tracing helpers, the event for changed settings, the lock order for saves, the database's time limits | `GlobalExceptionHandler`, `ScheduleCalculatorFactory`, `ConfigurationChanged`, `JobLocks`, `DatabaseLimits` | — | [LLD §8](03-low-level-design.md#8-error-handling), [§10.5](03-low-level-design.md#105-missed-runs), [§10.15](03-low-level-design.md#1015-database-time-limits) |

</details>

**Background work.** Every server copy runs the same background jobs, and none of them needs a leader. The last column shows how copies avoid doing the same work twice.

| Background job | How often | How copies share it |
|---|---|---|
| Evaluator: checks which jobs are due or late | Every 5 s | Each copy claims a different batch of up to 200 due jobs (`FOR UPDATE SKIP LOCKED`), for at most 2 s per round |
| Overrun scanner | Every 15 s | It locks the job of each run that takes too long, and skips jobs another copy has locked (`SKIP LOCKED`) |
| Instance-liveness scanner | Every 15 s | One `UPDATE … RETURNING`: only the copy that changed an instance's status handles its runs |
| Command expiry sweep | Every 15 s | A conditional `UPDATE` on the command's status |
| `LISTEN/NOTIFY` listener | Always on | One dedicated database connection per copy, outside the pool |
| Notification dispatcher: decides who gets a message | On each alert event | Stored event publication plus a unique row for each message |
| Delivery sender: sends the messages | At once, and every 15 s for retries | Each copy claims different messages (`SKIP LOCKED`) |
| Partitions, retention, downsampling, stale jobs | Hourly and at startup | Whichever copy gets the advisory lock runs it (`pg_try_advisory_xact_lock`) |
| Duration learner | Nightly | Advisory lock |
| Encrypting channel settings with the newest key | Nightly | It locks one channel at a time, and skips those another copy has locked (`SKIP LOCKED`) |
| Submitting unfinished events again | Every minute | Advisory lock |

#### Detection pipeline

Every rule feeds one service, `FindingTransitionService`, which turns rule results into findings and publishes an event only when a finding actually changes. That's why a job failing every 5 seconds produces one alert, not thousands. Event-driven rules run inside the transaction that stores a run report; time-driven rules run on timers that every server copy shares.

```mermaid
flowchart TB
    SIG["Run signals<br/>from ingest"]
    CLK["Timers on<br/>every replica"]
    EVT["<b>Event-driven</b><br/>Failure<br/>Double run<br/>Recovery"]
    TIM["<b>Time-driven</b><br/>Missed run<br/>Double-run risk<br/>Lock settings<br/>Overrun<br/>Liveness"]
    FT["FindingTransitionService<br/>publishes only<br/>on change"]
    AL2["<b>alerting</b><br/>one active alert<br/>per job and type"]
    NT2["<b>notification</b><br/>routes to<br/>channels"]
    SIG -->|"in the ingest<br/>transaction"| EVT
    CLK -->|"shared with<br/>SKIP LOCKED"| TIM
    EVT --> FT
    TIM --> FT
    FT -->|"FindingRaised / Cleared"| AL2
    AL2 -->|"AlertOpened / Resolved"| NT2
```

| Rule (class) | Catches | When it runs | Result |
|---|---|---|---|
| Failure (`FailureRule`) | A run that failed or was lost | Every finished run, and every run ended as `LOST` | Raises `FAILED_RUN` |
| Double run (`DuplicateRunRule`) | Two instances starting the same scheduled run, or each running an interval job at its own pace | Every scheduled run start. Starts of the same job or work group are checked one after the other | Raises `DUPLICATE_RUN` |
| Recovery (`RecoveryRule`) | A job that is running normally again | Every run event | Clears `MISSED_RUN` and `OVERRUN` |
| Missed run (`MissedRunRule`) | A run that didn't start in time | The evaluator, every 5 s; at once on a Quartz misfire | Raises `MISSED_RUN` |
| Double-run risk (`DuplicateRiskRule`) | A run-once job on several instances with nothing to stop double runs | The evaluator. New instances count once they've been there for 5 minutes | Raises `DUPLICATE_RISK` |
| Lock settings (`GuardSettingsRule`) | A lock whose settings can't prevent double runs | The evaluator, in the same way | Raises `GUARD_MISCONFIGURED` |
| Overrun (`OverrunScanner`) | A run in flight longer than its maximum duration | Every 15 s | Raises `OVERRUN`; ends unfinished check-ins as `LOST` |
| Liveness (`AgentLivenessScanner`) | Instances silent for 90 s | Every 15 s | Ends their runs as `LOST`; raises `SERVICE_SILENT` when all copies of a service's app are silent, or all agents that watch its jobs from outside, such as the Kubernetes agents |

#### How replicas cooperate

All server copies (replicas) are equal, and they never talk to each other directly. PostgreSQL is the only place they coordinate, using the four features below.

```mermaid
flowchart TB
    CHG["A change on any replica<br/>pause · run now"]
    W1["Replica 1 · workers"]
    W2["Replica 2 · workers"]
    subgraph PGX["PostgreSQL: the only coordination point"]
        direction LR
        SKIP["SKIP LOCKED<br/>due jobs, long<br/>runs, commands,<br/>messages"] ~~~ ADV["Advisory locks<br/>maintenance runs once"] ~~~ NTF["LISTEN / NOTIFY<br/>jobplane_control"] ~~~ SES["Sessions<br/>event log"]
    end
    P1["Replica 1 · long-polls"]
    P2["Replica 2 · long-polls"]
    CHG -->|"pg_notify in the<br/>same transaction"| PGX
    W1 -->|"claims batch A"| PGX
    W2 -->|"claims batch B"| PGX
    PGX -->|"wake"| P1
    PGX -->|"wake"| P2
```

- **Shared work** (evaluator, overrun scanner, command claims, messages to send): `FOR UPDATE SKIP LOCKED` hands each replica a different batch of rows. If a replica crashes, its rows unlock when its transaction ends, and another replica picks them up.
- **Run-once tasks** (partitions, downsampling, learning, unfinished events): each round, the replica that gets the advisory lock (`pg_try_advisory_xact_lock`) runs the task, and the others skip that round.
- **Wake-ups:** a change such as a pause calls `pg_notify` inside its own transaction. After the commit, every replica's `LISTEN` connection receives it and answers the long-polls it holds for the affected connectors. Each long-poll checks once more right after it's registered, so a change committed just before is never missed.
- **Sessions and the event log** are in PostgreSQL too, so any request or event can be handled by any replica.

**When two replicas save reports for the same jobs,** one waits a few milliseconds for the other. Every save locks its jobs in the same order before it writes, so two of them can't block each other ([LLD §10.14](03-low-level-design.md#1014-lock-order-and-deadlocks)).

### 4.2 In-app connector

> **In short:** The in-app connector is the library a team adds to a Spring app. It has two parts. The Spring Boot starter is a set of thin adapters that hook into `@Scheduled`, Quartz and Logback. The connector core is a framework-neutral engine, and the only part that talks to the server. The job's own thread just records each run's start and end in memory; one background thread sends the reports, and another collects pause and run-now instructions.

**Key points**

- **No code changes in the app.** Adding the starter and its connection settings is enough; it finds `@Scheduled` and Quartz jobs by itself.
- **The app keeps working as before.** Only Spring's scheduler calls a job through Jobplane's wrapper; the rest of the app keeps its own beans. A job that can't be wrapped, for example in a `final` class, still runs. Jobplane then can't see its runs, and the job's page says why.
- **The job's thread never waits on Jobplane.** It makes one in-memory pause check and two hand-offs to a buffer that never block; everything else happens on the connector's own threads.
- **Bounded and fail-open.** It holds at most 10,000 events and 50 log buffers of 64 KB. If the server stays unreachable long enough to fill the buffer, the oldest events are dropped, and jobs keep running throughout.
- **One artifact for old and new apps:** Java 11 to 25 and Spring Boot 2.7 to 4, with no third-party libraries that could clash with the app's own ([ADR-013](../decisions/ADR-013-connector-compatibility-java11.md)).

Detail: [LLD §11.1](03-low-level-design.md#111-connector-core) (core) and [LLD §11.2](03-low-level-design.md#112-spring-boot-starter) (starter).

#### Structure

The connector has three layers, and only the bottom one uses the network:

| Layer | What it does | Main parts |
|---|---|---|
| Host application | Runs jobs as it always did; its code doesn't change | `@Scheduled` beans, Quartz, Logback, Actuator |
| Starter: adapters | Hook into Spring and Quartz: find jobs, check pause, record each run, capture log lines, report health | `ScheduledJobProcessor`, `ScheduledJobInterceptor`, `SpringScheduledJobSource`, `QuartzJobSource`, Logback appender, health indicator |
| Core: engine | Buffers events, sends them, and long-polls for instructions | `RunReporter`, `EventBuffer`, `EventShipper`, `ControlLoop`, `JobplaneHttpClient` |

The diagram shows how the main parts connect; the [component map](#component-map) below has the details. Read it top to bottom: the left column finds the jobs and carries out instructions, the middle one records each run, and the right one collects log lines. On the arrows with two heads, the job list goes down and instructions come back up. The starter is the module `jobplane-spring-boot-starter`, the core `jobplane-connector-core`.

```mermaid
flowchart TB
    subgraph HOST["Host application"]
        JOBS["@Scheduled<br/>and Quartz jobs"]
        LGA["Logback<br/>Actuator"]
    end
    subgraph STARTER["Starter: adapters"]
        SRC["<b>Find and run jobs</b><br/>ScheduledJobProcessor<br/>SpringScheduledJobSource<br/>QuartzJobSource"]
        REC["<b>Record each run</b><br/>ScheduledJobInterceptor<br/>JobplaneQuartzListener"]
        LHA["<b>Logs and health</b><br/>JobplaneLogbackAppender<br/>JobplaneHealthIndicator"]
    end
    subgraph CORE["Core: engine"]
        JSI["JobSource<br/>interface"]
        DSS["DesiredStateStore<br/>pause settings"]
        RR["RunReporter<br/>run ID, timing"]
        CONN["JobplaneConnector<br/>starts and stops<br/>both threads"]
        BUF["EventBuffer<br/>10,000 events"]
        LOGB["RunLogBuffers<br/>SecretRedactor"]
        CTRL["ControlLoop<br/>own thread"]
        SHIP["EventShipper<br/>own thread"]
        HTTP["JobplaneHttpClient<br/>ProtocolJson"]
    end
    SRV["jobplane-server<br/>/connect/v1"]

    JOBS <-->|"job list,<br/>run now"| SRC
    JOBS -->|"every run"| REC
    LGA --> LHA
    SRC -.->|"implements"| JSI
    SRC -->|"pause setting"| DSS
    REC -->|"paused?"| DSS
    REC -->|"start, end"| RR
    LHA -->|"log lines"| LOGB
    DSS ~~~ CONN
    RR --> BUF
    JSI <-->|"job list, pause,<br/>run now"| CTRL
    CONN --> CTRL
    CONN --> SHIP
    BUF --> SHIP
    LOGB --> SHIP
    CTRL --> HTTP
    SHIP --> HTTP
    HTTP -->|"HTTPS, agent token,<br/>outbound only"| SRV
```

Only `@Scheduled` jobs are checked against `DesiredStateStore` before they run. Quartz jobs are paused in Quartz itself.

#### Component map

Every part of the connector, the module it lives in, and the thread it runs on.

<details>
<summary>Show the component table</summary>

| Component | Module | Responsibility | Runs on |
|---|---|---|---|
| `JobplaneConnector` | core | Registers in the background; on stop reports in-progress runs as `INTERRUPTED`, flushes for at most 2 s, deregisters | Startup, shutdown |
| `RunReporter` | core | Run IDs (`Uuid7`), wall-clock start, monotonic duration, run events | The job's thread, non-blocking |
| `EventBuffer` | core | 10,000 events; `offer` never blocks; oldest dropped and counted when full | — |
| `EventShipper` | core | Batches of up to 200 events or every second; numbers each batch and retries the same one with backoff from 1 s to 60 s; drops it only if the server refuses it or fails on it 10 times. Then uploads the logs that the server asked for | Daemon thread `jobplane-shipper` |
| `ControlLoop` | core | Long-polls, applies desired state, runs commands, reports results, re-registers on request | Daemon thread `jobplane-control` |
| `DesiredStateStore` | core | Desired state per job key and the applied sequence; lock-free `isPaused` | — |
| `RunLogBuffers`, `SecretRedactor` | core | First 100 and last 400 lines per run (64 KB), at most 50 buffers; a finished log waits there until the server has said whether it wants it; secrets removed from logs, error messages and the results of commands | Job threads, shipper |
| `ConnectorStats`, `ConnectorMetrics` | core | Count events waiting, events dropped and failed sends; show them as metrics if the app has Micrometer | — |
| `InstanceAttributes` | core | Instance ID, host, process ID, version, pod, node, namespace (Downward API), merged with `OTEL_RESOURCE_ATTRIBUTES` | Startup |
| `JobplaneHttpClient`, `ProtocolJson` | core | JDK `HttpClient` (2 s connect, 10 s request); vendored Gson streaming JSON | Shipper, control loop |
| `ScheduledJobProcessor`, `ScheduledJobProcessorRegistrar` | starter | Take the place of Spring's own class that finds `@Scheduled` methods. Note each job, and let the scheduler call it through a wrapper | Startup |
| `ScheduledJobProxyFactory` | starter | Builds that wrapper, or says why it can't, for example because the class is `final` | Startup |
| `ScheduledJobInterceptor` | starter | Skips paused runs (`RUN_SKIPPED`), tracks the rest, rethrows the job's own exception. It's the last step before the job's method, so it's always inside a ShedLock lock | The job's thread |
| `RunTraceId` | starter | Reads the run's trace ID, if the app has one: from the MDC, or from OpenTelemetry | The job's thread |
| `SpringScheduledJobSource` | starter | Discovery, next fire time from Spring's `CronExpression`, pause, run now; `PAUSE`, `TRIGGER`, `TARGETED_TRIGGER` | Control loop |
| `ManualTriggerExecutor` | starter | Run-now, through a wrapper that knows the command; queue of 10; refuses when the job is already running here, or when its lock is taken | One thread, created on the first run-now |
| `QuartzJobSource`, `JobplaneQuartzListener` | starter | Quartz discovery, pause, run now, reschedule; job and misfire callbacks | Quartz threads, control loop |
| `GuardDetector` | starter | ShedLock (with lock settings), clustered Quartz, declared guards. Quartz's `@DisallowConcurrentExecution` doesn't count, because it works only inside one copy | Startup |
| `JobplaneLogbackAppender` | starter | Captures lines whose MDC carries the run ID | Job threads |
| `JobplaneHealthIndicator` | starter | Connection details; always `UP` | Actuator |

</details>

#### Reporting path: from a scheduled fire to the server

The job's own thread does almost nothing extra: one in-memory pause check, two hand-offs to a buffer that never block, and the job's result passed back untouched. All network work happens later, on the connector's own shipper thread.

**1 · On the job's own thread**

```mermaid
sequenceDiagram
    autonumber
    participant T as Scheduler<br/>thread
    participant A as Interceptor
    participant J as Job method
    participant B as EventBuffer
    T->>A: fire closeDay()
    A->>A: not paused,<br/>new runId, MDC
    A->>B: RUN_STARTED (offer, never blocks)
    A->>J: proceed()
    J-->>A: return or throw
    A->>B: RUN_FINISHED (status, duration)
    A-->>T: return, or rethrow<br/>the job's exception
    Note over T,B: job thread work ends here: no network, no locks
```

**2 · Later, on the shipper's own thread**

```mermaid
sequenceDiagram
    autonumber
    participant B as EventBuffer
    participant S as EventShipper
    participant P as jobplane-server
    loop every 1 s or 200 events (own thread)
        S->>B: drain up to<br/>200 events
        S->>P: POST event-batches<br/>(batchSeq)
        alt accepted
            P-->>S: 202, and which<br/>logs it wants
            S->>P: send only these logs
        else 429, 5xx or no answer
            S->>S: back off 1 s to 60 s,<br/>same batch
        end
    end
```

#### Control path: pause and run now

Instructions arrive on the control loop's long-poll, in two kinds. Desired state, here a pause, changes what happens at the job's next scheduled fire. A one-shot command, here run now, runs the job once, through a wrapper of its own, so it's tracked like any other run.

**Pause, a desired state**

```mermaid
sequenceDiagram
    autonumber
    participant P as jobplane-server
    participant C as ControlLoop
    participant SRC as JobSource<br/>(Spring)
    participant D as DesiredStateStore
    C->>P: poll (sinceSeq 41,<br/>wait 30 s)
    P-->>C: closeDay paused<br/>(seq 42)
    C->>SRC: applyDesiredState
    SRC->>D: paused,<br/>appliedSeq 42
    C-)P: JOB_STATE<br/>appliedSeq 42<br/>(via buffer)
    Note over SRC,D: next scheduled fire:<br/>the interceptor<br/>skips it<br/>(RUN_SKIPPED)
```

**Run now, a one-shot command**

```mermaid
sequenceDiagram
    autonumber
    participant P as jobplane-server
    participant C as ControlLoop
    participant SRC as JobSource<br/>(Spring)
    participant M as ManualTriggerExecutor
    participant J as Job method
    C->>P: poll (sinceSeq 42)
    P-->>C: TRIGGER closeDay<br/>(commandId)
    C->>SRC: trigger(closeDay,<br/>commandId)
    SRC->>M: submit<br/>(queue of 10)
    M->>J: invoke through its<br/>own proxy (MANUAL),<br/>even while paused
    M-->>C: runId once started
    C->>P: command result<br/>SUCCEEDED, runId
```

#### Threads

The connector starts two threads of its own, and a third only when the first run-now command arrives. The app's own scheduler threads just hand events over.

| Thread | Created by | Does | Never does |
|---|---|---|---|
| App scheduler threads (Spring `TaskScheduler`, Quartz workers) | The application | Run jobs; the interceptor or Quartz listener records starts and finishes and hands events to the buffer | Make network calls or wait on Jobplane |
| `jobplane-shipper` | Connector core, at startup | Drains the buffer, sends batches, uploads the log excerpts that the server asks for, retries with backoff | Touch job state |
| `jobplane-control` | Connector core, at startup | Holds the long-poll, applies desired state, dispatches commands, reports results, registers again when the job list changes | Run job code itself |
| `jobplane-manual-trigger` | Starter, on the first run-now command | Runs one manual run at a time (queue of 10) | Start a manual run while the same run-once job is running in this JVM |

#### Connection states

The connector's connection to the server moves through these states. **In every state, jobs keep running**: the states only change whether events are delivered now, later or, in two rare cases, not at all.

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
    Connected --> Retrying: 429, 5xx or no answer
    Retrying --> Connected: batch accepted or dropped
    Retrying --> Overflowing: 10,000 events buffered
    Overflowing --> Connected: server reachable again
    Connected --> Registering: asked to, jobs changed or report dropped
    Connected --> TokenRejected: 401 or 403
    TokenRejected --> Registering: retry every 5 minutes
    Connected --> Stopping: application shutdown
    Stopping --> [*]: report INTERRUPTED, flush up to 2 s, deregister
```

**Events are dropped in only three cases:** the buffer is full, the server refuses a batch as invalid or fails on it 10 times, or it turns down a single event, for example because the host's clock is wrong. Without the second rule, one bad batch would hold up every report behind it. Every drop is logged and counted. If the end of a run may have been lost this way, the connector registers again, so the server learns which runs are still going ([LLD §11.1](03-low-level-design.md#111-connector-core)).

#### Host-app safety contract

The rules that make the connector safe to put in any app, and how each one is enforced.

| Rule | How it's enforced |
|---|---|
| Never block a job thread | Non-blocking `offer`; lock-free pause check |
| Bounded memory | 10,000-event buffer; at most 50 log buffers of 64 KB |
| Never throw into job code | Only the job's own exception is rethrown; Jobplane failures are caught and counted |
| Never change the app's own beans | Only the scheduler gets a wrapped version of a job. If a job can't be wrapped, Spring runs it directly, as it does without Jobplane |
| Never delay startup | Registration and all network calls are in the background |
| Never fail the app's health | Health indicator always `UP` |
| Fail open | Server unreachable: jobs run; restart while unreachable: jobs run until desired state arrives |
| Few threads | Two daemon threads, plus one created only for run-now |
| No dependency conflicts | No third-party runtime dependency; JSON vendored and relocated |
| One artifact for Java 11–25 and Spring Boot 2.7, 3.x, 4.x | Only APIs that didn't change; no `javax.*` or `jakarta.*` ([ADR-013](../decisions/ADR-013-connector-compatibility-java11.md)) |

**One thing does keep an app from starting: wrong settings.** That's the case if the connector is switched on without a server address or a token, or with an address that starts with `http://` ([§6.2](#62-network-flows-and-ports)). The message says what to change, so you notice it at the first deployment, not weeks later.

### 4.3 Kubernetes agent

> **In short:** The Kubernetes agent is a small Spring Boot application (Java 25), installed once per cluster. It watches CronJobs, the Jobs they create and their pods through the Kubernetes API, and turns what it sees into run reports. It reuses the in-app connector's core, so it speaks exactly the same protocol. When someone pauses, reschedules or runs a CronJob now, or cancels one of its runs, the agent makes the change through the Kubernetes API.

**Key points**

- **It never runs job code.** The CronJob controller runs the jobs. Run now creates a Job from the CronJob's own template, as `kubectl create job --from=cronjob/<name>` does.
- **Run now is off by default.** It needs the right to start any container in a namespace, so you switch it on only where you want it ([§6.3](#63-kubernetes-network-policies-and-permissions)).
- **One active copy per cluster.** A second copy can wait as a standby; a Kubernetes Lease decides which copy leads.
- **Only the namespaces it's given.** It watches and changes nothing outside them; its permissions are in [§6.3](#63-kubernetes-network-policies-and-permissions).
- **Restarts and handovers are safe.** Each run's ID is its Job's UID, so a restarted agent or a standby never creates duplicate runs. Runs in progress stay open until their real outcome is known.

Detail: [LLD §11.3](03-low-level-design.md#113-kubernetes-agent).

Read the diagram top to bottom. The Kubernetes API appears twice: at the top is what the agent reads, at the bottom what it changes. The pod runs `jobplane-agent-kubernetes`.

```mermaid
flowchart TB
    KR["<b>Kubernetes API</b><br/>what the agent<br/>reads"]
    subgraph POD["Agent pod (Java 25)"]
        INF["<b>Informers</b><br/>CronJobs, Jobs,<br/>Pods, HPAs,<br/>Deployments"]
        LE["<b>LeaderElector</b><br/>only the leader<br/>runs the rest"]
        MAP["<b>Mappers</b><br/>job, run, executor,<br/>end reason,<br/>topology"]
        LF["<b>Log fetcher</b><br/>end of the log,<br/>redacted"]
        KJS["<b>KubernetesJobSource</b><br/>PAUSE, TRIGGER,<br/>RESCHEDULE, CANCEL"]
        CORE2["<b>connector-core</b><br/>EventShipper<br/>ControlLoop"]
        EXE["<b>Command<br/>executor</b><br/>suspend, schedule,<br/>create Job,<br/>delete Job"]
    end
    SRV3["jobplane-server"]
    KW["<b>Kubernetes API</b><br/>what the agent<br/>changes"]
    KR -->|"watch, allowed<br/>namespaces only"| INF
    KR <-->|"Lease<br/>jobplane-agent, 15 s"| LE
    INF --> MAP
    INF -->|"failed pods"| LF
    MAP --> KJS
    KJS --> CORE2
    LF --> CORE2
    CORE2 -->|"HTTPS,<br/>agent token"| SRV3
    CORE2 -->|"commands"| EXE
    EXE -->|"merge patch,<br/>create, delete"| KW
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

What the agent can do to a CronJob: pause, reschedule and cancel (`PAUSE`, `RESCHEDULE`, `CANCEL`), and run now (`TRIGGER`) in the namespaces where you've switched it on. It never offers run now on a chosen pod (`TARGETED_TRIGGER`), because Kubernetes picks the pod. In read-only mode it offers none of these. Its Kubernetes permissions are in §6.3.

The agent itself answers only two kinds of calls, both on port 8081: health checks from Kubernetes, and your monitoring when it collects the agent's metrics.

#### From a CronJob to run events

The agent never runs anything itself: it watches what the CronJob controller does and reports it. The Job's UID becomes the run ID, so a restarted agent that sees the same Job again reports the same run, and the server stores it once.

```mermaid
sequenceDiagram
    autonumber
    participant CC as CronJob<br/>controller
    participant K as Kubernetes<br/>API
    participant A as Kubernetes<br/>agent
    participant S as jobplane-server
    CC->>K: create Job<br/>(scheduled time<br/>in its name)
    K-->>A: Job added (informer)
    A->>A: runId = Job UID,<br/>scheduledFor
    K-->>A: startTime set,<br/>pod on node-3
    A->>S: RUN_STARTED<br/>(executor pod, node)
    alt Job condition Complete
        K-->>A: Complete
        A->>S: RUN_FINISHED<br/>SUCCEEDED
    else Job condition Failed
        K-->>A: Failed<br/>(BackoffLimitExceeded,<br/>DeadlineExceeded)
        A->>K: read last 400 lines<br/>of the failed pod
        A->>S: RUN_FINISHED FAILED<br/>(end reason, exit code)
        A->>S: the log, if the<br/>server wants it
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
| **`jobplane-protocol`** | Java 11 library with every protocol message (Lombok `@Value` classes), its enums, `Uuid7` IDs and the JSON Schemas (`schemas/v1`), which describe every message for connectors in other languages | Contracts only, no logic; no runtime dependencies; within v1, changes only add things; a breaking change means `/connect/v2` alongside v1 |
| **Check-in API** | `POST /connect/v1/check-ins`, handled by the `ingest` module. Fields: `job`, `service`, `status` (`STARTED`, `SUCCEEDED`, `FAILED`), `runId`, and optionally `schedule`, `exitCode`, `log` ([LLD §6.5](03-low-level-design.md#65-check-ins)) | A job name it hasn't seen before creates the job; sending a `runId` makes retries safe; report only, no control; a run that never reports its end is marked `LOST` (`NO_REPORT`) after 24 hours, or after 10 times its maximum duration if that's longer |
| **React UI** | The screens: overview, jobs, job detail with the Instances tab, run detail, alerts, agents and admin ([HLD §12](02-high-level-design.md#12-user-interface)) | Session cookie plus a CSRF header; shows only the actions a job's connector supports; shows logs as plain text; shows trace and log links only when URL templates are configured |
| **`jobctl`** (next release) | `jobctl run <job> -- <command>`: a native binary (Java 25, built with GraalVM) | Reports the run; skips it while the job is paused; refuses to start an overlapping run; never schedules anything |
| **MCP server** (next release) | Read-only tools for AI agents, in the `history` module | Acts with the signed-in user's permissions; no tool can change anything |

---

## 5. Deployment Architecture

> **In short:** A production install is two or more copies of the server and a PostgreSQL database with a standby, spread over two availability zones (separate data centres in one region) behind a load balancer. Two Helm charts install it on Kubernetes: one for the server, one for the agent. AWS is the worked example here; GCP, Azure and self-hosted Kubernetes follow the same design with their own services.

**Key points**

- **It survives losing a zone.** The server copy in the other zone keeps working, and the database switches to its standby if the primary was in the lost zone.
- **Only the load balancer accepts traffic from the internet.** The servers can only call out, and the database has no internet access at all.
- **Two charts to install.** The server chart goes in once; the agent chart goes in once per cluster whose CronJobs should be watched.
- **The same charts everywhere.** Development, staging and production differ only in their settings. Local trials use Docker Compose instead.
- **If Jobplane goes down, jobs keep running.** An outage costs you the view and the controls, never the jobs ([§10.1](#101-high-availability)).

| Part | The question it answers |
|---|---|
| [5.1 Topology](#51-topology-aws-reference) | Where does each piece run, and what happens if a zone fails? |
| [5.2 Helm charts](#52-what-the-helm-charts-install) | What gets installed in my cluster? |
| [5.3 Environments](#53-environments) | How do local, development, staging and production differ? |
| [5.4 Provider mapping](#54-provider-mapping) | What do I use on GCP, Azure or my own cluster? |
| [5.5 Topology options](#55-topology-options) | Can one server watch several clusters, or apps on virtual machines? |
| [5.6 Operational notes](#56-operational-notes) | What do I need to know before going to production? |

### 5.1 Topology (AWS reference)

> **In short:** The server, the database and the way out to the internet each exist in two availability zones. One load balancer takes in all outside traffic and shares it between the server copies. Both copies use the same primary database, and if it fails, the standby in the other zone takes over.

**Key points**

- **From outside:** browsers, automation and connectors in other networks come in through the load balancer over HTTPS.
- **From the same cluster:** apps and the agent can call the server directly, through its internal Kubernetes Service, which picks either copy. For that, the server needs a certificate, or the cluster a service mesh ([§6.2](#62-network-flows-and-ports)).
- **Going out:** calls to the identity provider (sign-in), Slack, Discord and email leave through a NAT gateway in each zone.

```mermaid
flowchart TB
    USERS(["Browsers<br/>Automation<br/>Connectors in<br/>other networks"])
    ALB["Load balancer +<br/>web firewall<br/>ALB · AWS WAF"]
    subgraph AZA["Availability zone A"]
        WLA["Your apps ·<br/>agent (active)"]
        SRVA["jobplane-server<br/>copy 1"]
        NATA["NAT gateway<br/>way out"]
        RDSA[("PostgreSQL<br/>primary")]
    end
    subgraph AZB["Availability zone B"]
        SRVB["jobplane-server<br/>copy 2"]
        WLB["Your apps ·<br/>agent (standby)"]
        RDSB[("PostgreSQL<br/>standby")]
        NATB["NAT gateway<br/>way out"]
    end
    EXTD(["Sign-in provider<br/>Slack · Discord<br/>Email"])
    USERS -->|"HTTPS"| ALB
    WLA -->|"in-cluster"| SRVA
    ALB --> SRVA
    ALB --> SRVB
    WLB -->|"in-cluster"| SRVB
    SRVA --> NATA
    SRVA --> RDSA
    SRVB --> RDSA
    SRVB --> NATB
    SRVB -.->|"after failover"| RDSB
    NATA --> EXTD
    NATB --> EXTD
```

Read it top to bottom: who calls, the load balancer, the two zones, then the outside services. After a database failover, the server copies use the standby instead (dotted arrow). Every port is listed in [§6.2](#62-network-flows-and-ports).

**Three kinds of subnet in each zone**

| Subnet | What's in it | Internet access |
|---|---|---|
| Public | The load balancer's endpoint and the NAT gateway | In through the load balancer, out through NAT |
| App | EKS nodes running the server, your apps and the agent | Out only, through NAT |
| Data | PostgreSQL | None |

**What each piece is on AWS**

| Piece | Setup |
|---|---|
| Load balancer | ALB with AWS WAF, a web firewall. HTTPS with an ACM certificate. Plain HTTP is redirected for browsers, and refused under `/connect/v1` ([§6.2](#62-network-flows-and-ports)). Idle timeout of 60 s, because connectors hold a request open for up to 30 s |
| Compute | EKS managed node groups in both zones. `jobplane-server` runs 2+ copies, kept in different zones by topology spread, and a PodDisruptionBudget (`minAvailable: 1`) keeps at least one up while nodes are drained |
| Kubernetes agent | One Deployment per cluster, with one copy, or two for a warm standby. A Kubernetes Lease decides which copy is active |
| Database | RDS for PostgreSQL 16+, Multi-AZ, encrypted with KMS, TLS required (`rds.force_ssl=1`), automated backups with point-in-time recovery |
| Secrets | Kept in Secrets Manager (database credentials, OIDC client secret, encryption keys, first admins) and copied into Kubernetes Secrets by External Secrets Operator |
| Way out (egress) | One NAT gateway per zone. Optionally, an egress proxy that allows only the identity provider, Slack, Discord and SMTP hosts |
| Images | ECR, scanned on push |

### 5.2 What the Helm charts install

> **In short:** The server chart is installed once and brings the way in, the server copies, their secrets and the network rules. The agent chart is installed once in each cluster whose CronJobs should be watched, and brings the agent with only the permissions it needs.

**Key points**

- **Two ports, one of them private.** The application answers on 8080. Health checks and metrics answer on 8081, which the Ingress never exposes.
- **Node maintenance never stops every copy.** The PodDisruptionBudget keeps at least one server running.
- **The agent can only touch the namespaces you list.** Its permissions are granted namespace by namespace, run now is off until you switch it on, and there's a read-only version.

```mermaid
flowchart TB
    subgraph SC["Server chart: jobplane-server · installed once"]
        direction LR
        ING["Ingress<br/>the way in"] --> SVC1["Service<br/>8080 · 8081"] --> DEP["Deployment<br/>2+ server copies"]
        PDB["PodDisruptionBudget<br/>keeps one copy up"] -.-> DEP
        NP1["NetworkPolicies<br/>allowed traffic"] -.-> DEP
        DEP --> SEC1["Secret or<br/>ExternalSecret<br/>passwords · keys"]
    end
    subgraph AC["Agent chart: jobplane-agent-kubernetes · once per cluster"]
        direction LR
        DEP2["Deployment<br/>1 or 2 copies"] --> SA2["ServiceAccount<br/>agent identity"]
        SA2 --> RB["RoleBinding<br/>per namespace"] --> CR["ClusterRole<br/>what it may do"]
        SA2 --> LRB["Role for leases<br/>one active copy"]
        DEP2 --> SEC2["Secret<br/>agent token"]
    end
    SC ~~~ AC
```

Solid arrows mean "uses" or "sends traffic to"; dotted arrows mean "protects".

| Chart | Object | What it's for |
|---|---|---|
| Server | Deployment | Runs two or more server copies in the size from [§14](#14-capacity--sizing-assumptions), and gives a new one 10 minutes to update the database (startup probe) |
| Server | Service, Ingress | The Service exposes 8080 (application) and 8081 (management); the Ingress routes only 8080 |
| Server | PodDisruptionBudget | `minAvailable: 1`, so draining nodes never takes every copy |
| Server | Secret or ExternalSecret | Database credentials, OIDC client secret, encryption keys, first admins |
| Server | TLS Secret (optional) | A certificate for the server's own port, if connectors in the same cluster should call it directly over HTTPS ([§6.2](#62-network-flows-and-ports)) |
| Server | NetworkPolicies | Block everything by default, then allow only what [§6.3](#63-kubernetes-network-policies-and-permissions) lists |
| Server | ServiceMonitor (optional) | Lets Prometheus collect metrics from 8081 |
| Agent | Deployment, ServiceAccount | Runs one copy, or two for a warm standby, in the size from [§14](#14-capacity--sizing-assumptions) and under its own identity |
| Agent | Secret | The agent token it uses to call the server |
| Agent | NetworkPolicies | Let the agent reach only DNS, the Kubernetes API and the server, and let only your monitoring reach the agent (`agent-egress` and `agent-ingress` in [§6.3](#63-kubernetes-network-policies-and-permissions)) |
| Agent | PodMonitor (optional) | Lets Prometheus collect the agent's metrics from 8081 |
| Agent | ClusterRoles + RoleBindings | What the agent may do, granted only in the watched namespaces, and the right to start Jobs only where run now is switched on ([§6.3](#63-kubernetes-network-policies-and-permissions)); a read-only version is available |
| Agent | Role + RoleBinding for leases | Lets two copies agree on which one is active, in the agent's own namespace |
| Agent | ValidatingAdmissionPolicy + binding | Lets the agent change when a CronJob runs, but never what it runs ([§6.3](#63-kubernetes-network-policies-and-permissions)) |

**With a certificate** (chart value `server.tls.secretName`), port 8080 answers over HTTPS only, so the load balancer has to call it that way too. Port 8081 doesn't change. When the certificate is renewed, the server takes over the new one without a restart.

### 5.3 Environments

> **In short:** Four environments, from a laptop demo to production. Local runs on Docker Compose. The other three use the same Helm charts (and, for cloud resources, the same infrastructure-as-code) and differ only in their values files.

| Environment | What it's for | How it differs from production |
|---|---|---|
| **Local** | Trials and demos (`deploy/compose`) | Docker Compose with PostgreSQL, a Keycloak demo realm, one server, a Spring demo app and a cron container that uses `curl`. Plain HTTP is allowed here (`jobplane.http.allow-unencrypted`) |
| **Development** | Feature work and connector testing | One zone, one server copy, a small database, a test identity-provider realm; notifications go to a test channel |
| **Staging** | Checking a release, rehearsing upgrades, end-to-end tests | Laid out like production but smaller. Real identity provider; `kind` (Kubernetes in Docker) or real clusters with the agent |
| **Production** | The team's real jobs | The full setup from [§5.1](#51-topology-aws-reference): two zones, 2+ server copies, a Multi-AZ database with point-in-time recovery, WAF and full alerting |

### 5.4 Provider mapping

> **In short:** Jobplane needs seven standard things from wherever it runs. The table names the usual choice for each one on every platform.

| What Jobplane needs | AWS (reference) | GCP | Azure | Self-hosted Kubernetes |
|---|---|---|---|---|
| Kubernetes | EKS | GKE | AKS | Any conformant cluster |
| PostgreSQL 16+ | RDS for PostgreSQL (Multi-AZ) | Cloud SQL for PostgreSQL (HA) | Azure Database for PostgreSQL Flexible Server (zone-redundant HA) | CloudNativePG or Crunchy operator |
| Way in: load balancer and web firewall | ALB + AWS WAF | Cloud Load Balancing + Cloud Armor | Application Gateway + WAF | Traefik or F5's NGINX Ingress Controller, ModSecurity |
| Secret store and encryption keys | Secrets Manager + KMS | Secret Manager + Cloud KMS | Key Vault | Vault or Sealed Secrets |
| Way out (egress) | NAT gateway | Cloud NAT | NAT gateway | Egress gateway or firewall |
| Image registry | ECR | Artifact Registry | ACR | Harbor |
| Installing and updating | Helm, Argo CD or Flux | Same | Same | Same |

### 5.5 Topology options

> **In short:** One Jobplane server can watch jobs in many places. Connectors in the same cluster can call it directly; everything else comes in through the load balancer.

| Where things run | How they connect |
|---|---|
| Everything in one cluster | Connectors call the server through its internal Service, or use its public address like everyone else. [§6.2](#62-network-flows-and-ports) helps you choose |
| Several clusters | One agent per cluster, each reporting to the one server through the load balancer |
| Apps outside Kubernetes | Apps with the starter, and `jobctl` (next release), run on virtual machines and go through the load balancer |
| The server outside Kubernetes | Possible, as a container or JAR with PostgreSQL. You then set up the way in, the secrets and the network rules yourself. Agents in your clusters still report to it through the load balancer |

### 5.6 Operational notes

> **In short:** Five things to set up before production, and three things the server already handles.

**Set these up**

- **Required settings.** The server refuses to start without its database, OIDC client, public URL, an encryption key and the first admins.
- **Database connections.** Each server copy uses up to 10, plus one that listens for wake-ups (`LISTEN`). With the reserve for an upgrade, two copies need 36. PostgreSQL allows 100 by default, which is enough for seven copies. Connect directly, not through a pooler such as PgBouncer ([LLD §10.15](03-low-level-design.md#1015-database-time-limits)).
- **An HTTPS address for connectors.** They don't send their token over plain HTTP. If they use the load balancer, there's nothing to do. If they should call the server directly, [§6.2](#62-network-flows-and-ports) shows how.
- **Argo CD, Flux and Helm.** They put a CronJob back to what its file says, and that can end a pause. So leave `suspend` out of the file. If it has to stay in, [HLD §13](02-high-level-design.md#13-gitops-interplay) has the right setting for each tool. Change schedules in Git, not in Jobplane. If a tool does undo a change, the job's page says so.
- **Pod and node names.** Give your app Deployments `POD_NAME`, `NODE_NAME` and `POD_NAMESPACE` through the Kubernetes Downward API, so Jobplane can show which pod and node ran a job.

**Already handled**

- **Health checks** use the management port (8081 by chart default), which the load balancer doesn't expose. A new copy first has 10 minutes to update the database ([§12](#12-cicd--provisioning)). It isn't marked ready until every database partition exists, up to 7 days ahead, and it gets no requests while it can't reach the database. Kubernetes doesn't restart it for that, because a restart wouldn't bring the database back ([LLD §14](03-low-level-design.md#14-observability)).
- **No sticky sessions.** Sign-in sessions live in PostgreSQL, so any copy can serve any request.
- **Clean shutdown.** A copy that's stopping answers its open long-polls with `204` (nothing new), and the connectors reconnect to another copy.

---

## 6. Network & Security Architecture

> **In short:** Jobplane can pause and start production jobs, so it's built to limit three things: who can reach it, what each caller may do, and how much harm a stolen credential could cause. The network is split into six zones, and each accepts only the traffic it needs. People, automation and connectors each have their own kind of credential.

**Key points**

- **One door from the internet.** Outside traffic enters only through the load balancer, which handles HTTPS and adds a web firewall and rate limits. The database can't be reached from the internet at all.
- **Connectors always call in.** Jobplane never opens a connection into a team's app, so your apps don't have to open a port for it.
- **No role, no access.** People and automation can do only what their role allows, and roles are granted per environment.
- **An agent token opens very little.** It works only on the connector API, in one environment, and can be revoked on its own.
- **The worst case is limited.** Through Jobplane, people can only act on jobs that already exist, and every action is recorded. Only where you switch on run now for CronJobs could someone who took over the Kubernetes agent do more ([§6.3](#63-kubernetes-network-policies-and-permissions)).

| Part | The question it answers |
|---|---|
| [6.1 Trust zones](#61-trust-zones) | Which parts of the network may talk to each other? |
| [6.2 Network flows and ports](#62-network-flows-and-ports) | Which ports need to be open, and for whom? |
| [6.3 Kubernetes network policies and permissions](#63-kubernetes-network-policies-and-permissions) | What can each pod reach, and what may the agent do in my cluster? |
| [6.4 Controls by layer](#64-controls-by-layer) | What protects Jobplane at each layer? |
| [6.5 Credential planes](#65-credential-planes) | How does each caller prove who it is? |
| [6.6 Authorization](#66-authorization) | What can each role do? |
| [6.7 Most exposed surfaces](#67-most-exposed-surfaces) | Where would an attacker start, and what stops them? |
| [6.8 Blast-radius controls](#68-blast-radius-controls) | If something is compromised, how far does it get? |

### 6.1 Trust zones

> **In short:** A zone is a part of the network with its own rules about who may connect to it. There are six. The closer a zone is to the data, the fewer callers it accepts, and the database accepts only the server.

```mermaid
flowchart TB
    Z0["0 · UNTRUSTED<br/>Browsers<br/>Automation<br/>Connectors in<br/>other networks"]
    Z1["1 · EDGE<br/>Load balancer<br/>or ingress, with<br/>a web firewall"]
    Z2["2 · YOUR APPS<br/>Connectors in<br/>the same cluster"]
    Z3["3 · APPLICATION<br/>jobplane-server"]
    Z4[("4 · DATA<br/>PostgreSQL")]
    Z5["5 · WAY OUT<br/>NAT gateway or<br/>egress proxy"]
    EXT(["Sign-in provider<br/>Slack · Discord<br/>Email<br/>Webhooks"])
    Z0 -->|"443 · HTTPS"| Z1
    Z1 -->|"8080"| Z3
    Z2 -->|"8080, allowed<br/>namespaces"| Z3
    Z3 -->|"5432 · TLS"| Z4
    Z3 -->|"443 · 587 · 465"| Z5
    Z5 --> EXT
    style Z3 stroke-width:3px
```

Read it top to bottom. Each numbered box is a zone, and each arrow is allowed traffic with its port.

| Zone | What's in it | Who can connect to it |
|---|---|---|
| **0 · Untrusted** | Everything on the internet or in other networks | Not controlled by Jobplane |
| **1 · Edge** | The load balancer or ingress, with a web firewall | Anyone, over HTTPS only |
| **2 · Your apps** | Connectors in the same cluster: the starter inside your apps, and the Kubernetes agent | Nothing from Jobplane, because connectors only call out. Your monitoring can collect the Kubernetes agent's metrics |
| **3 · Application** | The server, in a private subnet and its own namespace, `jobplane` | The edge, connectors in allowed namespaces, and monitoring |
| **4 · Data** | PostgreSQL, with no route to or from the internet | The server only |
| **5 · Way out (egress)** | A NAT gateway or egress proxy | The server only |

### 6.2 Network flows and ports

> **In short:** Jobplane's traffic is twelve connections: five bring requests in, four stay inside, and three go out. Use these tables to set up firewalls and security groups.

**Key points**

- **Only port 443 faces the outside.** The server's own ports, 8080 and 8081, stay private.
- **Agent tokens always travel encrypted.** The starter and the Kubernetes agent refuse an address that starts with `http://`. You can allow one, but only do so where the network encrypts by itself, as a service mesh does.

**Coming in**

| From → to | Port | Credential | Good to know |
|---|---|---|---|
| Browser → load balancer | 443, HTTPS | Session cookie + CSRF header | Web UI and `/api/v1`. You can limit both to the company network |
| Automation → load balancer | 443, HTTPS | JWT | `/api/v1` |
| Connector in another network → load balancer | 443, HTTPS | Agent token | `/connect/v1`. The idle timeout must be above 30 s, because connectors hold a request open that long |
| Load balancer or ingress → server | 8080, HTTP | Passes the caller's on | HTTPS, if you've given the server a certificate of its own. The load balancer checks the server's health on 8081 |
| Connector in the same cluster → server | 8080, HTTPS | Agent token | Allowed only from namespaces labelled `jobplane.io/connectors=true`. HTTP only in a service mesh |

**Three ways to give connectors in the same cluster an encrypted connection**

| Way | What you do | Good to know |
|---|---|---|
| **They use the public address** | Nothing | The simplest way. Their requests go through the load balancer, like those from outside |
| **The server gets a certificate** | Give one to the Helm chart ([§5.2](#52-what-the-helm-charts-install)), and your own CA's certificate to the connectors (`jobplane.http.ca-file`) | It has to be made for the internal address, such as `jobplane-server.jobplane.svc`. Public CAs don't issue those, so it comes from your own, for example with cert-manager |
| **A service mesh encrypts the traffic** | Allow `http://` in the connectors (`jobplane.http.allow-unencrypted=true`) | Only right where the mesh covers both sides, because the connectors no longer check it |

**Scripts don't check the address.** `curl` sends the token wherever it points, also over plain HTTP. So the load balancer should refuse plain HTTP under `/connect/v1`, or leave port 80 closed. A redirect isn't enough: `curl` doesn't follow it and doesn't call it an error, so nobody notices that the token has travelled unencrypted. If that has happened, replace the token.

**Inside**

| From → to | Port | Credential | Good to know |
|---|---|---|---|
| Server → PostgreSQL | 5432, TLS (`verify-full`) | Database credentials | Up to 10 connections per server copy, plus one for `LISTEN` |
| Kubernetes agent → Kubernetes API | 443, HTTPS | Service account token | Watches and changes only the namespaces it was given |
| Prometheus and kubelet → server, Kubernetes agent | 8081, HTTP | None; limited by network policy | Metrics and health checks. The load balancer never sends requests from outside to this port |
| Server → trace viewer (optional) | 4318, HTTP | None; limited by network policy | Only if you set its address ([§11](#11-observability)). One outside the cluster is called on 443, usually with a key |

**Going out, through zone 5**

| From → to | Port | Credential | Good to know |
|---|---|---|---|
| Server → identity provider | 443, HTTPS | OIDC client secret | Completes sign-ins, and fetches the provider's settings (discovery) and the keys that verify JWTs (JWKS) |
| Server → Slack, Discord, webhooks | 443, HTTPS | Each channel's own URL or signing secret | The server refuses to call internal addresses (the SSRF guard, [§6.4](#64-controls-by-layer)) |
| Server → mail server | 587 (STARTTLS) or 465 | SMTP credentials | Email alerts |

### 6.3 Kubernetes network policies and permissions

> **In short:** Kubernetes enforces two sets of rules. Network policies decide which pods may connect to which, and they block everything that isn't listed. Permissions decide what the agent may do in your cluster, and they're granted one namespace at a time. A policy makes sure that it never changes what a CronJob runs.

**Network policies**

| Policy | Applies to | What it allows |
|---|---|---|
| `default-deny` | Every pod in the `jobplane` namespace | Nothing, unless another policy allows it |
| `server-ingress` | Server pods | 8080 from the ingress controller's namespace and from namespaces labelled `jobplane.io/connectors=true`; 8081 from the monitoring namespace |
| `server-egress` | Server pods | DNS (53); PostgreSQL (5432); 443, 587 and 465 to the outside, through the egress gateway or NAT; 4318 to the monitoring namespace, if you send traces there |
| `agent-ingress` | Agent pods | 8081 from the monitoring namespace |
| `agent-egress` | Agent pods | DNS; the Kubernetes API (443); the server, on 8080 inside the cluster or on 443 through the load balancer |

**With a cloud load balancer that sends traffic straight to the pods,** as an AWS ALB can, there's no ingress namespace to allow. Allow the load balancer's subnets in `server-ingress` instead: 8080 for requests, and 8081 for its health checks.

**What the agent may do**

| Kubernetes resource | Allowed verbs | What the agent uses it for |
|---|---|---|
| `cronjobs` | get, list, watch, patch | Find CronJobs; pause, resume and reschedule them |
| `jobs` | get, list, watch, delete | Follow runs; cancel |
| `jobs`, only in namespaces with run now | create | Run now |
| `pods` | get, list, watch | See where a run executed and how it ended |
| `pods/log` | get | Fetch the log of a failed run |
| `deployments`, `horizontalpodautoscalers` | get, list, watch | See how many copies an app may have, to warn about double runs |
| `leases`, in the agent's own namespace only | get, create, update | Decide which agent copy is active |

- **One namespace at a time.** The agent's ClusterRoles are bound with a RoleBinding in each namespace, never cluster-wide.
- **A policy limits what it may change.** The chart installs a `ValidatingAdmissionPolicy`, and Kubernetes checks every change the agent makes against it. The agent may change when a CronJob runs, but never what it runs. It may delete only Jobs that belong to a CronJob.
- **Run now is off by default.** It needs the right to create Jobs, and a Job can run any container. Kubernetes can't limit that right to the containers of your CronJobs. So you name the namespaces where run now is allowed, and the agent gets the right only there.
- **Read-only mode** takes away every permission to change your jobs: `patch` on CronJobs, and `create` and `delete` on Jobs.

**If someone took over the agent**

| Where | The worst they could do |
|---|---|
| In read-only mode | Send false reports, and read the logs of every pod in the watched namespaces. If you turn off log capture, the agent doesn't get that right |
| By default | Also pause, reschedule and cancel CronJobs |
| In a namespace with run now | Also run any container, and with it read the secrets there. That's why this list should be short |

The exact rules are in [LLD §11.3](03-low-level-design.md#113-kubernetes-agent).

### 6.4 Controls by layer

> **In short:** Every request passes several independent checks, so one mistake doesn't open everything.

| Layer | What it does |
|---|---|
| **Edge** | Encrypts traffic, blocks known attack patterns, slows down floods and refuses oversized requests. You can limit the web UI and management API to the company network while connectors still get through |
| **Application** | Refuses anything not explicitly allowed and checks the caller's role in each environment. Protects browser sessions from theft and forged requests, and ends them after 8 hours at the latest. Limits request sizes and rates, keeps internals out of error messages, and records every change |
| **Data** | Accepts connections only from the server, over TLS. Everything is encrypted at rest, backups included. The server's database user owns only the Jobplane schema |
| **Secrets** | Kept in a secret store, never in images or config files. Agent tokens are stored only as hashes, and alert-channel settings are encrypted, with a key you can change. Secrets are removed from job logs and error messages |
| **Egress** | By default, webhooks can call only public HTTPS addresses, never internal ones (the SSRF guard). A network allow-list can back this up |

<details>
<summary>Developer detail: the exact controls in each layer</summary>

| Layer | Controls |
|---|---|
| **Edge** | TLS 1.2+ with HSTS; plain HTTP redirected for browsers, refused under `/connect/v1`; WAF managed rules; rate-based rules on `/login` and `/connect/v1`; request size cap; optional IP allow-list for the UI and `/api/v1` while `/connect/v1` stays reachable for connectors |
| **Application** | Three filter chains, which refuse every path that isn't listed; a permission check on every endpoint, without which the server doesn't start; roles per environment; CSRF on browser changes; `__Host-` session cookie (HttpOnly, Secure, SameSite=Lax); a sign-in ends after 30 minutes without a request, and after 8 hours at the latest; a JWT has to name Jobplane as its audience; body limits before parsing (1 MB connector, 256 KB management); JSON depth and string limits; rate limits per token and per instance; security headers (CSP `default-src 'self'` plus the hashes of the UI's own script and styles, `frame-ancestors 'none'`); RFC 9457 errors without internals; audit of every change |
| **Data** | Private subnet, reachable only from the server (security group or NetworkPolicy); TLS `verify-full`; encryption at rest including backups and snapshots; least-privilege database role that owns only the Jobplane schema |
| **Secrets** | Secret store, never images or config files; agent tokens stored as SHA-256 hashes; channel settings in AES-256-GCM, with numbered keys so that they can be changed; database credential rotation through the secret store; logs, error messages and command results cleaned in the connector and again on the server |
| **Egress** | SSRF guard (HTTPS only; no private, loopback, link-local or metadata addresses, which the HTTP client checks again while it connects; no redirects); optional network allow-list as a second line |

Implementation details are in [LLD §12](03-low-level-design.md#12-security-implementation).

</details>

### 6.5 Credential planes

> **In short:** There are three kinds of caller, each with its own kind of credential. People sign in through your identity provider and get a browser session. Automation uses a short-lived JWT from the same provider. Connectors use an agent token that Jobplane issues.

```mermaid
flowchart LR
    PEOPLE["People<br/>lead · on-call ·<br/>admin"]
    AUTO["Automation<br/>scripts · CI"]
    CONN["Connectors<br/>starter · agent ·<br/>check-ins"]
    subgraph SRV["jobplane-server: two doors"]
        MGMT["Management API<br/>and web UI<br/>/api/v1"]
        CAPI["Connector API<br/>/connect/v1"]
    end
    IDP["Identity<br/>provider"]
    PEOPLE -->|"session cookie"| MGMT
    AUTO -->|"short-lived JWT"| MGMT
    CONN -->|"agent token"| CAPI
    MGMT -->|"signs people in,<br/>checks JWTs"| IDP
```

Read it left to right: who calls, with which credential, and which door it opens.

| Caller | Credential | What it opens | When it stops working |
|---|---|---|---|
| **People** | Session cookie plus a CSRF header, after signing in with OIDC | The web UI and `/api/v1`, as far as their role allows | At logout, after 30 minutes without a request, or after 8 hours at the latest. An admin can end it at once |
| **Automation** (scripts, CI, infrastructure as code) | JWT from the same identity provider, made for Jobplane | `/api/v1`, as far as its role allows | When it expires, after a short time |
| **Connectors** (starter, agent, check-in scripts, and `jobctl` in the next release) | Agent token (`jp_agt_…`) for one environment, allowed to report (`INGEST`), take instructions (`CONTROL`) or both | `/connect/v1`, in that environment only | As soon as it's revoked, or when it expires |

**Why three kinds.** People need single sign-on without tokens in the browser, where a malicious script could steal them. So the server completes the sign-in and keeps the tokens (a "backend-for-frontend"). Automation needs a credential that works with nobody present. Connectors are machines spread over many hosts, so each token must reach one environment only and be revocable on its own ([ADR-008](../decisions/ADR-008-authentication-bff-and-agent-tokens.md)).

**When someone leaves,** close their account at the identity provider. They can't sign in again, and their last sign-in ends within 8 hours. An admin can also end it at once. Groups are read at every sign-in, so a change there counts after 8 hours at the latest ([LLD §12.8](03-low-level-design.md#128-how-long-a-sign-in-lasts)).

**A script needs a token that was made for Jobplane.** One for another app doesn't work here, so that app can't use it to act as you. A script gets a role of its own, and the audit trail names it ([LLD §12.1](03-low-level-design.md#121-filter-chains)).

### 6.6 Authorization

> **In short:** There are four roles, granted per environment. A `VIEWER` can look, an `OPERATOR` can also control jobs, an `AUDITOR` can look and also read the audit trail, and an `ADMIN` can do everything.

| Action | `VIEWER` | `OPERATOR` | `AUDITOR` | `ADMIN` |
|---|---|---|---|---|
| View jobs, runs, statistics, instances and alerts | Yes | Yes | Yes | Yes |
| View job logs | Outside production only | Yes | Outside production only | Yes |
| Pause, resume, reschedule, run now and cancel; acknowledge or resolve alerts; change job settings; remove jobs that are gone for good | No | Yes | No | Yes |
| Read the audit trail, the roles, and the lists of tokens, channels and routes | No | No | Yes | Yes |
| Change tokens, channels, routes, roles and environments; end someone's sign-ins | No | No | No | Yes |

- **Who can have a role:** a person, a group from the identity provider, or a script. If several roles apply, they add up. With no role, there's no access.
- **A role counts only where it was given,** in one environment or in all of them. An admin of staging can't give anyone access to production, not even themselves. Channels, environments, and anything else that belongs to all environments, need an admin for all of them.
- **You see only what's yours.** Lists leave out the environments where you have no role. If you open something from there directly, the answer is `404`, as if it didn't exist.
- **Nobody can forget a check.** Every endpoint says which permission it needs. If one doesn't, the server doesn't start.
- **The first admins come from the server's settings.** They're admins everywhere, for as long as they're listed there.

Detail: [HLD §10](02-high-level-design.md#10-access-model), [LLD §12.3](03-low-level-design.md#123-authorization).

### 6.7 Most exposed surfaces

> **In short:** These are the places where outside input reaches Jobplane, so an attacker would start here. Each has several protections, so none has to be perfect on its own.

| What's exposed | What could go wrong | What stops it |
|---|---|---|
| **The connector API and check-ins** (`/connect/v1`), reachable from many networks | Someone guesses tokens, floods the API, or sends huge or malformed requests | Tokens hold 256 random bits, plus a checksum that rejects garbage before any database lookup. Rate limits apply at the firewall, per token and per instance. Request sizes are capped, and events dated more than 7 days back or 5 minutes ahead are refused. SQL is parameterized, and a token sees only its own environment |
| **Job logs and error messages** | Secrets or personal data get stored, or a line carries a script into the UI | Secrets are removed twice, in the connector and on the server. Both are shown as plain text, and alert messages quote neither. Logs are capped at 64 KB and deleted after 14 days. In production, only an `OPERATOR` or `ADMIN` can read them |
| **Webhook addresses** | Someone points a webhook at an internal service or cloud metadata (SSRF) | The SSRF guard, with an optional network allow-list behind it |
| **Cron expressions**, when rescheduling | A malformed schedule, or one that's never due, such as 30 February | Checked against the rules of the job's own scheduler |
| **Job keys, labels and instance attributes** | Oversized values, or scripts carried into the UI | Length and count limits; escaped in the UI |

**If an agent token leaks,** whoever has it can send false reports, or take instructions meant for connectors, in that one environment. They can't pause or start a job, or open the UI. Revoking the token stops them at once.

### 6.8 Blast-radius controls

> **In short:** If part of Jobplane is compromised, these limits decide how far the damage can spread.

- **No new code.** Jobplane can only pause, resume, run now, reschedule or cancel jobs that already exist. Nobody can send it a command, script or container image to run ([ADR-011](../decisions/ADR-011-control-limited-to-defined-jobs.md)).
- **Connectors set the limits.** Each connector declares which actions its jobs allow, and the server can't grant itself more.
- **Environments are separate.** An agent token works in one environment, and people have their roles per environment. For anything in another, the server answers `404`, as if it didn't exist. An admin of one environment can't give anyone access to another.
- **Kubernetes permissions are narrow.** They cover only the namespaces you list. A policy keeps the agent from changing what a CronJob runs, and run now is off until you switch it on. What someone could still do who took over the agent is in [§6.3](#63-kubernetes-network-policies-and-permissions).
- **Everything is recorded.** The audit trail keeps every control action, configuration change, token change and registration, with who made it. Secrets such as webhook addresses and tokens never appear in it ([LLD §10.13](03-low-level-design.md#1013-audit-trail)).

---

## 7. Data Architecture

> **In short:** Everything Jobplane knows is in one PostgreSQL database: which jobs exist, what ran, what people asked for, and who may do what. Details of each run are kept for weeks and totals for over a year, then deleted automatically. That leaves one database to back up, plus one encryption key.

**Key points**

- **One database, nothing else to run.** PostgreSQL stores the data, shares work between server copies, and wakes them when something changes. There's no message broker, cache or lock service.
- **Everything hangs off the job.** An environment contains services, a service owns jobs, and a job has runs, commands and alerts.
- **Details for weeks, totals for a year.** Runs are kept for 30 days and log excerpts for 14. Hourly totals stay for 400 days, so long-term charts still work.
- **One writer for everything.** Each table belongs to one module. Three tables are shared on purpose, and in those every column has exactly one writer.
- **Tokens and channel settings can't be read from the database.** Agent tokens are stored only as hashes. Channel settings, such as webhook addresses, are encrypted with a key that's kept elsewhere.

| Part | The question it answers |
|---|---|
| [7.1 Persistence choice](#71-persistence-choice) | Why only PostgreSQL? |
| [7.2 Logical data model](#72-logical-data-model) | What is stored, and how does it fit together? |
| [7.3 Data lifecycle](#73-data-lifecycle) | How long is each thing kept? |
| [7.4 Ownership and shared hot tables](#74-ownership-and-shared-hot-tables) | Which module may write what? |
| [7.5 Isolation model](#75-isolation-model) | What keeps environments apart? |
| [7.6 Backup, retention, and privacy](#76-backup-retention-and-privacy) | What do I back up, and what happens after a restore? |
| [7.7 Data classification](#77-data-classification) | How sensitive is each kind of data, and what protects it? |
| [7.8 Rules every migration is reviewed against](#78-rules-every-migration-is-reviewed-against) | What must every schema change follow? |

### 7.1 Persistence choice

> **In short:** PostgreSQL 16 or later is the only store. It already covers what teams often add a message broker, a cache or a lock service for, so there's one thing to run, secure and back up.

| Jobplane needs | What PostgreSQL offers |
|---|---|
| Settings, commands and alerts that are never half-saved | Transactions, with strong consistency |
| A report or a click that arrives twice to count once | Unique constraints, which make idempotency atomic |
| A cheap way to clear out old runs | Tables split by time (partitions), so a whole day can be dropped at once |
| Server copies that share work and wake each other | `SKIP LOCKED`, advisory locks and `LISTEN/NOTIFY` |

The server talks to the database in two ways ([ADR-010](../decisions/ADR-010-hybrid-persistence-jpa-and-jdbc.md)): JPA for data that changes rarely, such as jobs and alerts, and hand-written SQL through `JdbcClient` for busy paths, such as saving runs. The reasons for choosing only PostgreSQL are in [ADR-002](../decisions/ADR-002-postgresql-only-infrastructure.md).

### 7.2 Logical data model

> **In short:** An environment contains services, and a service owns jobs. Each running copy of a service is an *instance*, and each time a job executes is a *run*. People's requests (*commands*) and problems (*alerts*) are attached to the job.

**One example**

```mermaid
flowchart LR
    ENV["Environment<br/>production"] --> SVC["Service<br/>billing-api"]
    SVC --> JOB["Job<br/>close the day,<br/>daily at 02:00"]
    SVC --> INS["Instance<br/>one running<br/>billing-api pod"]
    JOB --> CMD["Command<br/>run it now"]
    JOB --> ALT["Alert<br/>missed run"]
    JOB --> RUN["Run<br/>today at 02:00,<br/>succeeded"]
    INS -->|"ran it"| RUN
    style JOB stroke-width:3px
```

Read it left to right: in production, the `billing-api` service has a job that closes the day at 02:00. One of its instances ran it today. Someone can ask for another run, and a missed run raises an alert.

**The same model as tables,** in four groups. The diagrams show only the main columns; [LLD §5](03-low-level-design.md#5-database-schema) has the full schema. On the lines, a fork means *many*, a circle means *possibly none*, and a double bar means *exactly one*.

**1 · What exists**

```mermaid
erDiagram
    ENVIRONMENT ||--o{ SERVICE : contains
    ENVIRONMENT ||--o{ AGENT : "registers in"
    SERVICE ||--o{ JOB : owns
    SERVICE ||--o{ AGENT_SERVICE : "reported by"
    AGENT ||--o{ AGENT_SERVICE : reports
    JOB ||--o{ AGENT_JOB_STATE : "per instance"
    AGENT ||--o{ AGENT_JOB_STATE : "applies and runs"

    ENVIRONMENT {
        uuid id PK
        string name UK
        boolean is_production
    }
    SERVICE {
        uuid id PK
        uuid environment_id FK
        string name
    }
    AGENT {
        uuid id PK
        uuid instance_id UK
        string status
        timestamptz last_seen_at
    }
    JOB {
        uuid id PK
        uuid service_id FK
        string job_key
        string schedule_kind
        boolean desired_paused
        bigint desired_state_seq
    }
    AGENT_JOB_STATE {
        uuid agent_id PK
        uuid job_id PK
        bigint applied_state_seq
        string last_status
    }
```

| Table | One row is |
|---|---|
| `environment` | A place where jobs run, such as production or staging |
| `service` | One app in one environment |
| `service_activity` | Whether all copies of that service's app have gone silent, or all agents that watch its jobs from outside, such as the Kubernetes agents |
| `agent` | One instance: a running copy of an app, or a Kubernetes agent. It also records the host, pod, node and version |
| `agent_service` | A link: this instance reports for this service |
| `job` | One scheduled job: its schedule and settings, plus any pause or schedule change people asked for |
| `agent_job_state` | One job on one instance: what the instance can do and has applied, its last run, and its run counts |

**How a pause reaches every instance:** each change people make gives the job a new, higher `desired_state_seq`. Each instance reports the last number it applied as `applied_state_seq`, so Jobplane can see which instances are up to date.

**2 · What ran**

```mermaid
erDiagram
    JOB ||--|| JOB_ACTIVITY : "latest state"
    JOB ||--o{ RUN_IN_FLIGHT : "running now"
    JOB ||--o{ RUN : history
    JOB ||--o{ RUN_ROLLUP_MINUTE : "per minute"
    RUN_IN_FLIGHT |o--o| RUN : "ends as"
    RUN ||--o| RUN_LOG : "log excerpt"
    RUN_ROLLUP_MINUTE }o--|| RUN_ROLLUP_HOUR : "added up into"

    JOB_ACTIVITY {
        uuid job_id PK
        timestamptz last_started_at
        timestamptz next_check_at
        bigint learned_p95_ms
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
    }
    RUN_LOG {
        uuid run_id PK
        timestamptz started_at PK
        text content
    }
    RUN_ROLLUP_MINUTE {
        uuid job_id PK
        timestamptz bucket PK
        int runs
        int failures
        int lost
    }
    RUN_ROLLUP_HOUR {
        uuid job_id PK
        timestamptz bucket PK
        int runs
        int failures
        int lost
    }
```

Read it from the top: while a job is running, it has a row in `run_in_flight`. When it ends, that row is removed, the result is stored in `run`, and the run is added to the total for its minute.

| Table | One row is |
|---|---|
| `job_activity` | The latest state of one job, such as its last run and when to check it next. It's separate from `job` so that frequent runs don't keep rewriting the bigger row |
| `run_in_flight` | One run that's happening right now |
| `run` | One run: when it started, which instance ran it, and how it ended |
| `run_log` | The log excerpt of one run. By default, only failed runs have one, and if a job fails again and again, only a few of them |
| `run_rollup_minute`, `run_rollup_hour` | One job's totals for a minute or an hour: runs, failures, lost runs and how long they took |
| `ingest_batch` | The number of the last batch of events received from one instance, so a resend isn't counted twice |

**3 · What people asked for, and what went wrong**

```mermaid
erDiagram
    JOB ||--o{ COMMAND : receives
    JOB |o--o{ ALERT : raises
    SERVICE ||--o{ ALERT : raises
    ALERT ||--o{ NOTIFICATION_DELIVERY : "sent as"
    NOTIFICATION_CHANNEL ||--o{ NOTIFICATION_DELIVERY : delivers
    NOTIFICATION_CHANNEL ||--o{ NOTIFICATION_ROUTE : "target of"

    COMMAND {
        uuid id PK
        uuid job_id FK
        string type
        string status
        string idempotency_key
    }
    ALERT {
        uuid id PK
        uuid service_id FK
        uuid job_id FK
        string type
        string status
    }
    NOTIFICATION_CHANNEL {
        uuid id PK
        string type
        bytea config_encrypted
    }
    NOTIFICATION_ROUTE {
        uuid id PK
        uuid channel_id FK
        uuid environment_id FK
        string min_severity
    }
    NOTIFICATION_DELIVERY {
        uuid id PK
        uuid alert_id FK
        uuid channel_id FK
        string status
        timestamptz next_attempt_at
    }
```

| Table | One row is |
|---|---|
| `command` | One "run now" or "cancel" request, which instance claimed it, and what came of it. It can be pinned to one instance |
| `alert` | One problem with a job, or with a whole service that has gone silent |
| `notification_channel` | One place to send alerts, such as a Slack webhook. Its settings are encrypted |
| `notification_route` | One rule for which alerts go to which channel, by environment, service and severity |
| `notification_delivery` | One message about one alert to one channel: whether it was sent, and if not, when it's tried again |

**4 · Who may do what**

```mermaid
erDiagram
    ENVIRONMENT ||--o{ AGENT_TOKEN : issues
    ENVIRONMENT |o--o{ ROLE_BINDING : scopes
    ENVIRONMENT |o--o{ AUDIT_EVENT : scopes

    AGENT_TOKEN {
        uuid id PK
        uuid environment_id FK
        bytea token_hash UK
        string[] scopes
        timestamptz revoked_at
    }
    ROLE_BINDING {
        uuid id PK
        uuid environment_id FK
        string subject_type
        string subject
        string role
    }
    AUDIT_EVENT {
        uuid id PK
        timestamptz occurred_at PK
        uuid environment_id FK
        string actor
        string action
        string target_id
    }
```

| Table | One row is |
|---|---|
| `agent_token` | One token for connectors, stored only as a hash |
| `role_binding` | One role for one person, group or script, in one environment or in all of them |
| `audit_event` | One entry in the record of who did what. It names the environment, unless it's about all of them |

Two more sets of tables come from libraries: sign-in sessions (Spring Session), and events waiting to be handled (Spring Modulith).

### 7.3 Data lifecycle

> **In short:** Each report from a connector updates a few tables at once. The detailed rows are deleted after weeks, while the hourly totals stay for over a year.

```mermaid
flowchart LR
    REP["Run events<br/>and log excerpts<br/>from connectors"] --> ING["ingest<br/>saves them"]
    ING --> NOW["Running now<br/>until it ends"]
    ING --> LAT["Latest state<br/>overwritten<br/>each time"]
    ING --> ROW["Run rows<br/>30 days"]
    ING --> LOG["Log excerpts<br/>14 days"]
    ING --> MIN["Minute totals<br/>30 days"]
    MIN -->|"added up<br/>every hour"| HRS["Hour totals<br/>400 days"]
```

Read it left to right. The times show how long each thing is kept.

- **One batch, one transaction.** If saving fails halfway, nothing is kept, and the connector can safely send the batch again. Log excerpts arrive separately.
- **Every run is counted, but not every run gets a row.** Jobs that run more than once a minute (`HIGH`) would fill the database. For those, the server keeps a few runs out of every 10 minutes: the first 3 that failed, the first 3 that were slow, and one normal one. Manual and lost runs are always kept. All other jobs (`NORMAL`) keep every run.
- **Logs have the same limit, for every job.** So a job that fails again and again can't fill the disk.
- **Late reports still count.** Every hour, the last 48 hours of hour totals are added up again from the minute totals, and every night the last 8 days.
- **The UI uses both.** Lists of runs come from the run rows, and charts come from the totals.
- **Old history is dropped in whole pieces.** An hourly task drops expired daily or monthly partitions, which is far cheaper than deleting rows one by one.

| What | Table | Kept for | How it's removed |
|---|---|---|---|
| Runs in progress | `run_in_flight` | Until they end or are marked lost | Row deleted |
| Latest state | `job_activity` | As long as the job; overwritten on each run | — |
| Runs | `run` | 30 days | Daily partitions dropped |
| Log excerpts | `run_log` | 14 days | Daily partitions dropped |
| Minute totals | `run_rollup_minute` | 30 days | Daily partitions dropped |
| Hour totals | `run_rollup_hour` | 400 days | Monthly partitions dropped |
| Audit trail | `audit_event` | 365 days | Monthly partitions dropped |
| Last batch number | `ingest_batch` | As long as the instance; overwritten by each batch | Deleted with the instance |
| Commands | `command` | 90 days | Deleted in small batches |
| Resolved alerts | `alert`, with its `notification_delivery` rows | 400 days | Deleted together, in small batches |
| Stored events | Spring Modulith's `event_publication` | Until they've been handled. One that keeps failing stays until someone fixes the cause ([§8.3](#83-internal-domain-events)) | Deleted right after |
| Instances that are gone | `agent`, with its `agent_service` and `agent_job_state` rows | 7 days after they're marked gone | Deleted together |

Runs, log excerpts and totals are split by start time. Settings, such as environments, jobs, channels and roles, have no time limit.

### 7.4 Ownership and shared hot tables

> **In short:** Each module writes only its own tables ([§4.1](#41-jobplane-server)), and other modules go through it. Three tables are shared on purpose, and in those every column has exactly one writer.

`job_activity` and `agent_job_state` are the *hot* tables: they change on almost every run.

| Table | Columns | Written by |
|---|---|---|
| `job` | **What the job is:** its key, schedule and settings | `catalog` |
| `job` | **What people asked for:** paused, schedule override and sequence number | `control` |
| `job_activity` | **What happened:** last start, finish and outcome; last scheduled activity; consecutive counters; observed runs; how many runs of the current 10 minutes were kept; reported next fire time | `ingest` |
| `job_activity` | **What to check:** next check, last expected check, active findings, and what the double-run rule remembers | `detection` |
| `job_activity` | **How long it usually takes:** learned p95 | `maintenance` |
| `agent_job_state` | **What the instance can do:** the row itself and its capabilities | `catalog` |
| `agent_job_state` | **What the instance reports:** actual paused state and schedule, applied sequence (from `JOB_STATE`), last scheduled run, last run of any kind, lifetime counters | `ingest` |

The one general exception is clean-up: `maintenance` removes expired rows from other modules' tables.

### 7.5 Isolation model

> **In short:** One installation serves one organization ([ADR-009](../decisions/ADR-009-single-tenant-per-install.md)). Inside it, the **environment** is the boundary: a connector can touch only its own environment, and people get their roles per environment.

- **Connectors:** every agent token belongs to one environment, and every connector query filters by it. Anything in another environment answers `404`, as if it didn't exist.
- **People:** a role is given for one environment, or for all of them. The same person can be an `OPERATOR` in staging and a `VIEWER` in production. Lists show only environments where they have a role, and anything else answers `404` for them too. An admin of staging can't give anyone access to production.
- **Alerts:** a notification route can be limited to one environment and one service.

**Row-level security isn't used.** With one organization per installation, checks in the application, covered by tests, are the agreed control. PostgreSQL's row-level security can be added later as a second barrier if one installation ever serves several organizations.

### 7.6 Backup, retention, and privacy

> **In short:** Back up one database and, separately, its encryption key. Jobs keep running during an outage and a restore. After a restore, every connector registers again by itself and gets the restored settings, so check anything people changed after the backup.

**Backups**

- **How:** daily automated backups with point-in-time recovery, encrypted at rest. A managed database does this for you. If you host PostgreSQL yourself, archive its change log (WAL) to object storage.
- **What matters most:** the settings, which are small but critical: environments, tokens, role bindings, channels, routes, job settings and pauses. Run history is much larger, and Jobplane can work without it.
- **The encryption key:** keep a copy in your secret store, apart from the database backup. A backup can't reveal channel settings without the key. That's intended, but it also means that losing the key loses those settings. If you change the key, keep the old one for as long as you keep backups from its time ([LLD §12.5](03-low-level-design.md#125-secrets-at-rest)).
- **Targets:** how much could be lost and how long a restore takes are in [§10.2](#102-backup-and-disaster-recovery).

**After a restore**

- **Every instance registers again by itself.** A registration runs out after 90 seconds without contact, so in a restored database they have all run out. The instance then swaps the settings it holds for the restored ones ([LLD §10.12](03-low-level-design.md#1012-registering-again-outages-and-restores)).
- **Changes made after the backup point are gone.** A pause from that time ends, a new token stops working, and a revoked token works again. Check pauses, tokens and roles first.
- **Checks wait 90 seconds.** That gives connectors time to reconnect and send what they buffered, so healthy instances don't look silent. A few jobs can still show one false alert, because run reports received after the backup point are gone too.
- **Commands** that were in progress when the database failed may end as `UNKNOWN`.

**Privacy**

- **Little personal data is stored:** user identifiers, such as email addresses. They appear in role bindings, sign-in sessions and the audit trail, and on rows that show who created, requested, acknowledged or resolved something.
- **Job logs and error messages** can hold more, because they contain whatever your apps write. Secrets are removed from both, once in the connector and once on the server. Logs are deleted after 14 days, and error messages together with their run, after 30.
- **To remove a person,** delete their role bindings and end their sign-ins. Their identifier stays in the audit trail for 365 days as a security record, and on rows they created or acted on until those are deleted.

### 7.7 Data classification

> **In short:** Three kinds of secrets are stored: agent tokens, channel settings and sign-in sessions. Log excerpts come next, because an app can write anything into them. The rest is internal data, protected by roles. Everything is encrypted at rest, backups included.

| Data | Sensitivity | Protection | Kept for |
|---|---|---|---|
| Agent tokens | Secret | Only a SHA-256 hash is stored; the UI shows a short prefix | No time limit, but useless once revoked or expired |
| Channel settings (webhook URLs, SMTP passwords, signing secrets) | Secret | Encrypted with AES-256-GCM; the keys come from the secret store | Until deleted |
| Sign-in sessions | Secret | Stay on the server; the browser gets only a cookie that scripts can't read | Until logout, and 8 hours at most |
| Job log excerpts | May contain personal data or secrets | Secrets removed twice; at most 64 KB; `OPERATOR` or higher in production | 14 days |
| Runs (errors, hosts, trace IDs) | Internal; error messages can quote app data | Role-based access; secrets removed from error messages twice | 30 days |
| Minute and hour totals | Internal | Role-based access | 30 and 400 days |
| Instance details (host, pod, node, version) | Internal | Role-based access | As long as the instance exists, plus 7 days |
| User identifiers | Personal data | Role-based access; never in application logs | 365 days in the audit trail |

### 7.8 Rules every migration is reviewed against

> **In short:** Every change to the schema is checked against seven rules. They keep changes traceable, clean-up cheap, duplicates out and upgrades safe.

1. **Flyway only.** Nobody changes the schema by hand. Tables that libraries need (Spring Modulith, Spring Session) are copied into the migrations too.
2. **Drop history by partition.** Tables that grow with time are split by time and dropped piece by piece, never deleted row by row.
3. **Keep busy rows small.** Anything updated on every run lives in a narrow table with a lower fill factor, which leaves room on each page for cheap updates.
4. **Let the database stop duplicates.** One statement checks and stores an instance's batch number. Unique constraints do the rest: on idempotency keys, on one active alert per job and type, and on one delivery per alert, channel and event.
5. **No plaintext secrets.**
6. **Parameterized SQL only.** Values are never pasted into a query's text.
7. **Add first, remove one release later.** Old and new server copies share the database during an upgrade. So a change adds only what the old ones can ignore, it's done completely or not at all, and it takes less than a minute ([LLD §16.3](03-low-level-design.md#163-updating-the-database)).

---

## 8. Runtime Integration Architecture

> **In short:** This section shows how the parts work together at run time. Connectors always call the server, and the server never calls them. Each connector registers, and then does two things until its app shuts down: it sends run reports, and it keeps one request open to receive instructions. If Jobplane is slow or down, jobs carry on and the reports arrive later.

**Key points**

- **Your apps only make outgoing calls.** Connectors fetch their instructions from the server, so an app needs no open port for Jobplane.
- **Instructions arrive almost at once.** The server answers the open request (a *long-poll*) as soon as there's something to do, or after 30 seconds if there isn't.
- **Retrying is safe.** Networks fail, so connectors send things again, and the server recognises the copy. The one exception is a check-in without a run ID ([§8.2](#82-connector-protocol)).
- **A pause and a "run now" travel differently.** A pause reaches every instance and stays. A "run now" goes to exactly one instance and happens once.
- **Silence is noticed too.** Jobplane spots a run that never started, and an instance that hasn't been in contact for 90 seconds.

| Part | The question it answers |
|---|---|
| [8.1 Connector lifecycle](#81-connector-lifecycle) | What does a connector do from startup to shutdown? |
| [8.2 Connector protocol](#82-connector-protocol) | Which messages does it send, and what if one arrives twice? |
| [8.3 Internal domain events](#83-internal-domain-events) | How do the server's modules tell each other what happened? |
| [8.4 External integrations](#84-external-integrations) | What do you lose while an outside system is down? |
| [8.5 The flows that matter](#85-the-flows-that-matter) | What are the main things Jobplane does, and what must always hold? |
| [8.6 Sign-in and every UI request](#86-sign-in-and-every-ui-request) | What happens when someone signs in or clicks a button? |
| [8.7 State machines](#87-state-machines) | Which statuses are there, and what changes them? |
| [8.8 Desired state versus one-shot commands](#88-desired-state-versus-one-shot-commands) | Why do a pause and a "run now" work differently? |
| [8.9 Detection timing](#89-detection-timing-when-is-a-run-missed) | When exactly does a run count as missed? |

### 8.1 Connector lifecycle

> **In short:** A connector registers when its app starts. Then two loops run side by side: one sends reports, the other waits for instructions. When the app shuts down, the connector signs off.

```mermaid
sequenceDiagram
    autonumber
    participant C as Connector
    participant S as Jobplane server
    participant DB as PostgreSQL
    C->>S: register: this is me, these are my jobs
    S->>DB: save the instance and its jobs
    S-->>C: your ID, plus any pauses and schedule changes
    par Reporting
        loop every second, or every 200 events
            C->>S: a batch of run events
            S->>DB: save the batch once, all or nothing
            S-->>C: received
        end
    and Instructions
        loop until the app shuts down
            C->>S: anything for me?
            S-->>C: a change or a command, or nothing after 30 s
            C->>S: how the command went
        end
    end
    C->>S: signing off
```

Read it top to bottom. The two loops run at the same time.

**What makes this reliable**

- **Nothing is counted twice.** Each instance numbers its batches, and the number is saved together with the events. If a connector isn't sure a batch arrived, it sends the same one again, and the server ignores the copy.
- **Nothing gets lost without a trace.** While the server is busy or down, the connector sends the same batch again, for as long as it takes. It gives up only if the server refuses the batch as invalid or fails on it 10 times, so one bad batch can't hold up the reports behind it. The server can also turn down a single report, for example because the host's clock is wrong. Both are logged and counted, and a run whose end is lost this way shows as `LOST`.
- **The app never waits.** While the server is slow or down, the connector keeps up to 10,000 events in memory, and jobs run as usual.
- **Asking for instructions also shows the instance is alive.** After 90 seconds without contact, it's marked `SILENT`, and the runs it was executing end as `LOST`. When it comes back, it has to register again ([LLD §10.12](03-low-level-design.md#1012-registering-again-outages-and-restores)).
- **"Run now" is never repeated.** If nobody can tell whether the job ran, the command ends as `UNKNOWN` instead of being tried again.

How this looks from inside the connector is in [Connection states](#connection-states) (§4.2).

### 8.2 Connector protocol

> **In short:** Seven messages cover everything a connector and the server say to each other. The exact contract is in [LLD §6](03-low-level-design.md#6-connector-protocol-contract).

| Message | What it's for | Endpoint, under `/connect/v1` | If it's sent twice |
|---|---|---|---|
| **Register** | Says which instance this is, which jobs it has, and what can be done with them. Sent again when its jobs change. The answer holds its ID and its settings | `POST /registrations` | The same instance keeps the same ID |
| **Report** | Runs that started, finished or were skipped, and the actual state of each job | `POST /event-batches` | The copy is ignored |
| **Ask** | Waits up to 30 seconds for a changed setting or a command | `POST /agents/{id}/polls` | No harm: settings can be read again, and each command is handed out only once |
| **Answer** | How a command went | `PUT /commands/{id}/result` | The same answer again changes nothing |
| **Log** | The log excerpt of a run, with secrets removed. Sent only if the answer to a report asks for it | `PUT /runs/{id}/log` | The new copy replaces the old one |
| **Sign off** | The instance is shutting down | `DELETE /agents/{id}` | Nothing more happens |
| **Check in** | For scripts without a connector: started, succeeded or failed | `POST /check-ins` | Safe with a run ID. Without one, each copy counts as a run of its own |

**Limits:**

- **Size:** 1 MB per request, 500 events per batch, 64 KB per log excerpt, 2,000 jobs per registration.
- **Rate:** 5 batches and 2 polls a second for each instance, and 500 batches and 20 check-ins for each token. Every server copy counts for itself. Above that, the server answers `429` and says when to try again.

<details>
<summary>Developer detail: the five event types in a report</summary>

| Event | Sent when |
|---|---|
| `RUN_STARTED` | A run starts |
| `RUN_FINISHED` | A run ends, with its status, its duration and, if it didn't succeed, the reason |
| `RUN_SKIPPED` | A scheduled run didn't happen: the job was paused, the previous run was still going, or the scheduler missed its time |
| `JOB_STATE` | A job's actual state changed: paused or not, its schedule, and the last setting it applied. Repeated every 10 minutes |
| `SERVICE_TOPOLOGY` | Kubernetes agent only: how many replicas a service can have |

</details>

### 8.3 Internal domain events

> **In short:** When something rare but important happens, such as a new alert, the module in charge saves an *event* in the database, and the modules that care about it react. Because the event is saved, a crash can't lose it.

| When this happens | Event | Saved by | What follows |
|---|---|---|---|
| A problem appears or goes away | `FindingRaised`, `FindingCleared` | `detection` | `alerting` opens or resolves the alert |
| An alert opens or is resolved | `AlertOpened`, `AlertResolved` | `alerting` | `notification` sends the messages. If a person resolved it, `audit` records who |
| Someone acknowledges an alert | `AlertAcknowledged` | `alerting` | `audit` records who did it |
| Someone pauses, resumes or reschedules a job | `DesiredStateChanged` | `control` | `audit` records who changed what |
| A run or a cancel is requested, and later completed | `CommandRequested`, `CommandCompleted` | `control` | `audit` records who asked, and the outcome |
| A job or instance appears, or a job is no longer reported | `JobDiscovered`, `AgentRegistered`, `JobStale` | `catalog` | `audit` records it |
| Someone removes a job that's gone for good | `JobRemoved` | `catalog` | `detection` stops checking it, so its alerts close. `audit` records who removed it |
| Someone changes a setting: of a job, a channel, a route, a role or an environment | `ConfigurationChanged` | The module the setting belongs to: `catalog`, `notification` or `access` | `audit` records who changed what. A secret, such as a webhook address, is recorded by name only |
| An agent token is created or revoked | `AgentTokenCreated`, `AgentTokenRevoked` | `access` | `audit` records it |
| An admin ends someone's sign-ins | `SignInsEnded` | `access` | `audit` records who did it |

**Run reports don't travel this way.** There are far too many, so `ingest` calls `detection` directly, in the same transaction that saves the runs. The stored events are Spring Modulith's persisted events, and each one is deleted once it has been handled.

**If handling an event fails,** the server tries again after 1, 5 and 15 minutes, then every hour, for 24 hours. After that, the event is set aside in the database, so it isn't lost, and a new version of the server tries it once more. The alert for a stuck step ([§11](#11-observability)) tells you after 10 minutes ([LLD §10.17](03-low-level-design.md#1017-internal-events-that-arent-handled)).

### 8.4 External integrations

> **In short:** Jobplane relies on four other systems. Every call to them has a time limit, and an outage of one never stops jobs inside your apps. The last column shows what you lose until it's back.

| System | Called by | Time limits and retries | While it's down |
|---|---|---|---|
| **Identity provider** | Server (`access`) | 2 seconds to connect and 5 for the answer. The server keeps the provider's signing keys, and uses them for up to 24 hours if it can't load them again ([LLD §12.7](03-low-level-design.md#127-when-the-identity-provider-is-down)) | Nobody can sign in. People who are signed in carry on until their sign-in ends, after 8 hours at the latest, and automation until its token runs out |
| **Slack, Discord, webhooks, email** | Server (`notification`) | 5 seconds per call. After a failure, Jobplane tries again after 1, 5 and 15 minutes, then every hour, for 24 hours ([LLD §10.16](03-low-level-design.md#1016-sending-notifications)). A channel that keeps failing is left alone for a while (a *circuit breaker*) | Messages arrive late. After 24 hours, or at once if trying again can't help, they're marked `FAILED`. The alert still shows in the UI |
| **Kubernetes API** | Kubernetes agent | The defaults of its client library (fabric8), which reconnects and catches up by itself | CronJobs can't be watched or controlled, and their services raise `SERVICE_SILENT`. Kubernetes can't start new runs either, but pods that are already running carry on |
| **PostgreSQL** | Server | Every step has a limit: 2 seconds to get a connection, 5 for a whole save, 7 for an answer ([LLD §10.15](03-low-level-design.md#1015-database-time-limits)) | The UI and alerts stop. Connectors keep their reports and try again |

### 8.5 The flows that matter

> **In short:** Nine flows cover nearly everything Jobplane does. For each one, the table says what happens and what must always hold. Those rules are what the integration tests check.

| # | Flow, linked to its details | What happens | What must always hold |
|---|---|---|---|
| 1 | [Sign-in and UI requests](#86-sign-in-and-every-ui-request) | Someone signs in through the identity provider, then works in the UI | Without a session or the right role, nothing is shown or changed. A sign-in ends after 8 hours at the latest |
| 2 | [Connector startup](02-high-level-design.md#61-registration-and-discovery) | The connector registers its jobs and gets its settings back | The app's startup never waits. A paused job is paused again as soon as the settings arrive, and runs normally until then |
| 3 | [Run reporting](02-high-level-design.md#62-run-reporting-and-sampling) | Each run is noted in memory, then sent in batches | A job never waits for Jobplane, and a batch that arrives twice counts once |
| 4 | [Missed run to notification](02-high-level-design.md#63-missed-run-alert-and-notification) | A run doesn't start, so an alert opens and people are told | The alert comes within grace + 15 seconds. A job has only one open alert per problem |
| 5 | [Pause across instances](02-high-level-design.md#64-pause-across-several-instances-desired-state) | One click pauses the job on every instance | Instances that start later are paused too. Two people can't overwrite each other's change. If a GitOps tool undoes the pause, the UI says so |
| 6 | [Run now](02-high-level-design.md#65-run-now-one-shot-command) | One click runs the job once, on one instance | Only one instance takes the command, and it's never repeated. Choosing the instance is offered only where it can be guaranteed. For CronJobs, run now is offered only where you've switched it on |
| 7 | [Instance crash mid-run](02-high-level-design.md#67-an-instance-crashes-mid-run) | The instance goes quiet, so its run is marked `LOST` and an alert opens | It shows within about 90 seconds. Runs that the Kubernetes agent only watches are never marked lost because the agent went quiet |
| 8 | [Double run](02-high-level-design.md#71-double-runs) | Two instances run a job that should run once, and an alert opens | The risk is flagged about 5 minutes after the instances start. For a nightly job, that's long before the first double run. An instance that didn't get the lock reports nothing |
| 9 | [Silent service](02-high-level-design.md#66-a-service-goes-silent) | Every copy of a service's app is gone, or every Kubernetes agent that watches its CronJobs | One alert, instead of one for each missed run. A deploy or a clean restart raises none if a new instance is up within 2 minutes |

<details>
<summary>Developer detail: the components each flow crosses, and its contract points</summary>

| # | Components, in order | Contract points |
|---|---|---|
| 1 | Browser → `access` → identity provider → module controller | No session, or one older than 8 hours: `401`; CSRF on changes; role per environment; no role at all `403`; something from an environment without a role `404` |
| 2 | Starter → `ingest` → `catalog` → `control` | Same instance ID, same agent; registration runs in the background; desired state applied when the response arrives |
| 3 | Interceptor → buffer → shipper → `ingest` → `detection` | One transaction per batch; replays are no-ops; job threads never block |
| 4 | Evaluator → rules → `alerting` → `notification` | Alert within grace + 15 s; one active alert per job and type; silent services suppress; a message is tried for 24 h |
| 5 | UI → `control` → `pg_notify` → long-polls → connectors | `If-Match`; new instances get the pause at registration; GitOps reverts visible |
| 6 | UI → `control` → claim by one agent → result | One claimer; `UNKNOWN` never re-queued; pinning needs `TARGETED_TRIGGER` |
| 7 | Liveness scanner → run `LOST` → `FAILED_RUN` | About 90 s; runs that the Kubernetes agent watches aren't marked lost when it goes silent |
| 8 | `ingest` → `DuplicateRunRule` → alert | Risk about 5 minutes after the instances start; lock losers report nothing |
| 9 | Liveness scanner → `SERVICE_SILENT` → suppression | Deploys and clean restarts under 2 minutes raise nothing; an app and its CronJobs are judged separately |

</details>

### 8.6 Sign-in and every UI request

> **In short:** People sign in through your identity provider. The server handles the sign-in and keeps the tokens, so the browser only ever holds a session cookie. After that, the server checks every request: is this person signed in, and may they do this? A sign-in lasts 8 hours at most.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant S as Jobplane server
    participant IdP as Identity provider
    participant DB as PostgreSQL
    Note over B,DB: Signing in, once
    B->>S: open Jobplane
    S-->>B: not signed in: go to the identity provider
    B->>IdP: sign in
    IdP-->>B: back to Jobplane, with a one-time code
    B->>S: here's the code
    S->>IdP: exchange the code for tokens
    S->>DB: save the session
    S-->>B: a session cookie, never the tokens
    Note over B,DB: Every change after that, such as a pause
    B->>S: pause this job
    S->>S: check the role in the job's environment
    S-->>B: done, or one of the errors below
```

| Answer | What it means |
|---|---|
| `401` | Not signed in, or the sign-in has ended. The page then goes back to step 2. If the identity provider still knows the person, they don't have to type anything |
| `403` | Signed in, but the role doesn't allow it, or the request lacks the CSRF header that proves it came from Jobplane's own page |
| `404` | The job doesn't exist, or it's in an environment where you have no role. The answer doesn't say which |
| `412` | Someone else changed the job in the meantime. Reload it and try again |

<details>
<summary>Developer detail: the exact requests</summary>

| Step | Request |
|---|---|
| Is there a session? | `GET /api/v1/me` answers `401` without one |
| Start signing in | `GET /oauth2/authorization/jobplane` redirects to the identity provider (authorization code flow) |
| Come back with the code | `GET /login/oauth2/code/jobplane`. The server exchanges the code for tokens and stores the session (Spring Session JDBC) |
| Cookies set | Session cookie (HttpOnly, Secure, SameSite=Lax) and CSRF cookie |
| Make a change | `PUT /api/v1/jobs/{id}/desired-state` with the session cookie, the CSRF header and `If-Match` |
| Role check | The user's email address and groups give their roles in this job's environment, cached for 60 s |

</details>

### 8.7 State machines

> **In short:** Six things in Jobplane have a status that changes over time. The table shows the usual path of each, how else it can end, and what changes it.

| What | Usual path | Other outcomes | What changes it | Spec |
|---|---|---|---|---|
| **Run** | `RUNNING` → `SUCCEEDED` | `FAILED`: it went wrong. `INTERRUPTED`: shut down or cancelled. `LOST`: nobody reported how it ended. `SKIPPED`: it never started, for example because the job was paused | The connector's reports, or the server when an instance goes silent. A late report replaces `LOST` | [LLD §9.1](03-low-level-design.md#91-run) |
| **Command** | `PENDING` → `CLAIMED` → `SUCCEEDED` | `REJECTED`: the instance couldn't do it. `FAILED`: it tried and got an error. `EXPIRED`: nobody took it within 10 minutes. `UNKNOWN`: taken, but no answer within 60 seconds | The instance that took it. If the run shows up after all, `UNKNOWN` becomes `SUCCEEDED` | [LLD §9.2](03-low-level-design.md#92-command) |
| **Alert** | `OPEN` → `ACKNOWLEDGED` → `RESOLVED` | Straight from `OPEN` to `RESOLVED` | The problem going away, or an operator | [LLD §9.3](03-low-level-design.md#93-alert) |
| **Setting on one instance** | Not applied → applied | Reverted by another controller, such as Argo CD | The instance's state reports | [LLD §9.4](03-low-level-design.md#94-desired-state-convergence) |
| **Instance** | `ACTIVE` while it stays in contact → `GONE` as soon as it signs off | If it just goes quiet: `SILENT` after 90 seconds, `GONE` after 24 hours. Either way, deleted 7 days later | Registering, polling, going silent or signing off | [LLD §9.5](03-low-level-design.md#95-instance) |
| **Job** | `ACTIVE` while an instance has it, or a script checks in for it | `STALE`: no instance has had it for 24 hours. It's still checked. `REMOVED`: someone said it's gone for good. It's no longer checked, but its history stays | Registrations, check-ins, the `maintenance` module, or an operator | [LLD §9.6](03-low-level-design.md#96-job) |

For "run now", `SUCCEEDED` means that the job was *started*. How the job went is the status of its run.

### 8.8 Desired state versus one-shot commands

> **In short:** People can ask for two kinds of things. A *setting*, such as a pause, must hold on every instance until someone changes it. A *command*, such as "run now", must happen once. Mixing them up would mean a pause that some instances never hear about, or a job that runs twice ([ADR-005](../decisions/ADR-005-desired-state-and-one-shot-commands.md)).

```mermaid
flowchart TB
    subgraph DS["Setting (desired state): pause · resume · reschedule"]
        direction LR
        D1["Someone pauses<br/>a job"] --> D2["The server<br/>saves it with<br/>a new number"] --> D3["Every instance<br/>picks it up"] --> D4["All of them<br/>confirm:<br/>3 of 3 applied"]
    end
    subgraph CMD["Command (one-shot): run now · cancel"]
        direction LR
        C1["Someone clicks<br/>Run now"] --> C2["The server saves<br/>one command"] --> C3["One instance<br/>takes it"] --> C4["It starts the job<br/>and reports it"]
    end
    DS ~~~ CMD
```

Read each row left to right.

| | Setting (desired state) | Command |
|---|---|---|
| **Who gets it** | Every instance, also ones that start later | Exactly one instance |
| **If an instance misses it** | It gets it with its next poll or registration | After 10 minutes it expires. If the instance that took it goes quiet, it ends as `UNKNOWN` |
| **If two people click at once** | The second one is told that the job has changed | Each click is its own command, but one click never counts twice. A job that should run once isn't started again while it's running |
| **What the UI shows** | How many instances have applied it | The command's status, and the run it started |

<details>
<summary>Developer detail: how each step works</summary>

| Step | Setting (desired state) | Command |
|---|---|---|
| Request | `PUT /jobs/{id}/desired-state` with `If-Match`, the sequence number the change is based on | `POST /jobs/{id}/commands` with an `Idempotency-Key` |
| Save | The job's desired columns, with the next sequence number | A `PENDING` command, unless a run-once job is already running (`409 RUN_IN_PROGRESS`) |
| Wake up | `pg_notify`, so every server replica answers its waiting long-polls | The same |
| Pick up | Every instance gets the changes after the last number it saw, again and again until it has them (level-based) | One instance claims it (`SKIP LOCKED`) and has 60 s to report back (a *lease*) |
| Report | Each instance sends the number it applied (`appliedSeq`) | `SUCCEEDED`, `FAILED` or `REJECTED`. Without an answer in time it's `UNKNOWN`, and never re-queued |

</details>

### 8.9 Detection timing: when is a run "missed"?

> **In short:** Every scheduled job gets some extra time, called *grace*. If the expected start plus grace has passed and nothing has started, an alert opens. It closes by itself when the next scheduled run starts.

**Example: an hourly job that's due at 10:00**

```mermaid
flowchart LR
    A["09:59<br/>a start counts<br/>from here on"] --> B["10:00<br/>the run is due"]
    B -->|"6 minutes<br/>of grace"| C["10:06<br/>nothing started:<br/>alert opens"]
    C -->|"alert<br/>stays open"| D["11:00<br/>next run starts:<br/>alert closes"]
```

Read it left to right. A start counts from 1 minute before the expected time. Grace is 10% of the time between runs, which makes 6 minutes for an hourly job.

| Kind of job | When it counts as missed | Example |
|---|---|---|
| **Cron** | Expected start + grace. Grace is 10% of the time between runs, but at least 60 seconds and at most 15 minutes | Daily at 02:00: checked at 02:15 |
| **Fixed delay** (waits after each run) | End of the last run + interval + grace. Grace is 3 intervals, but at least 30 seconds | 5 seconds after each run: missed about 35 seconds after the last one ended |
| **Fixed rate** (starts at a steady pace) | Start of the last run + interval + grace, with the same grace as above | Every 60 seconds: missed 4 minutes after the last start |
| **Any job whose instances are all silent** | Not checked. One `SERVICE_SILENT` alert covers them all | All pods of an app gone for 90 seconds. Its CronJobs are still checked, because the Kubernetes agent watches those |
| **A job whose runs Jobplane can't see** | Not checked, because nobody can tell whether it ran | A job in a `final` class ([§4.2](#42-in-app-connector)) |

**Good to know**

- **A paused job is never missed.** When the pause ends, or when a job gets another schedule, the checks begin anew. Nothing that was due before then counts as missed.
- **A job that disappears is still checked.** If a release drops a job by accident, you find out when its next run is due. If it's gone for good, remove it in Jobplane, and the checks stop.
- **A clean restart isn't a missed run.** If the only instance shuts down, the checks wait up to 2 minutes for a new one. A run that was due just then does count, because nothing ran it.
- **You can set the grace yourself,** for each job.
- **When the clocks go back, one hour comes twice.** Spring and Kubernetes run a job from that hour twice, so Jobplane expects two runs. For a script, one is enough, because Linux `cron` runs it only once. The same goes for kinds of jobs that the server doesn't know. The price: once a year, a missing run of such a job is noticed up to an hour later.
- **Quartz can report a miss itself.** When it does (Quartz calls it a *misfire*), the alert opens at once, without waiting for the grace.
- **An outage of Jobplane doesn't set off a burst of alerts.** Checks first wait 90 seconds for late reports, then look only at the latest expected run.

The exact algorithm is in [LLD §10.5](03-low-level-design.md#105-missed-runs).

---

## 9. Scalability & Performance

> **In short:** Jobplane is sized for one team or one company: 5,000 jobs on 1,000 app instances, with two server copies and one small database. It keeps up by taking reports in batches, counting frequent jobs instead of storing every run, and sharing the work between server copies. If you outgrow that, you add server copies first, then a bigger database. The figures are targets, not measurements; load tests check them before each release ([§12](#12-cicd--provisioning)).

**Key points**

- **Start small, grow later.** The first installs will likely be one team or one company with tens of services. The design can grow from there, but nothing is built for a scale nobody needs yet.
- **Reports come in batches.** Each connector sends what happened in the last second in one request, and the server saves it in one go.
- **Frequent jobs are counted, not stored run by run.** They cause almost all of the load, so this is what keeps the history small.
- **Any server copy can do any work.** Sign-in sessions and shared work live in PostgreSQL, so more capacity means starting another copy.
- **The database is the first real limit.** Server copies can be added, but there's only one main database. A bigger one should handle several thousand events a second; the target size needs about 400.

**The targets for the first release**

| What | Target |
|---|---|
| Size | 5,000 jobs and 1,000 connected instances |
| Run events saved | 1,000 a second all day, and 3,000 a second for one minute, for example when connectors catch up after an outage |
| Saving one batch | 95% within 200 ms |
| Checking for missed runs | All 5,000 jobs within one round; a round starts every 5 seconds |
| Alert for a missed run | Within the job's grace time + 15 seconds |
| "Run now" reaching the app | 95% within 2 seconds |
| Lists in the UI | 95% within 300 ms |
| Cost to your app | Under 10 MB of memory, and under 1% of a CPU at 10 events a second |

The estimate behind these targets is in [HLD §11](02-high-level-design.md#11-non-functional-requirements-and-capacity), and the server and database sizes are in [§14](#14-capacity--sizing-assumptions).

**What a frequent job leaves behind**

The estimate assumes that one job in ten runs every 5 seconds. Those jobs cause almost all of the 400 events a second. This is what one of them, running on one instance, adds to the history in a day:

```mermaid
flowchart LR
    JOB["One job,<br/>every 5 seconds"] -->|"17,280 runs<br/>a day"| SRV["Server<br/>counts every run"]
    SRV --> MIN["Minute totals<br/>1,440 rows"]
    SRV --> OK1["One normal run<br/>per 10 minutes<br/>144 rows"]
    SRV --> BAD["At most 3 failed<br/>and 3 slow ones<br/>per 10 minutes"]
    MIN -->|"added up"| HRS["Hour totals<br/>24 rows"]
```

Read it left to right: 17,280 runs become about 1,600 rows. If every run failed, it would be about 1,900. The counts stay exact, because every run is in the totals.

**How each kind of work stays fast**

| Work | How it stays fast |
|---|---|
| **Saving run reports** | A connector sends its events as soon as it has 200, or after a second. The server adds up each job's totals first and writes them once per batch, not once per run |
| **Jobs that run every few seconds** | Every run is counted, but only a few out of every 10 minutes get a row. That's true for failed runs and their logs too, so a job that always fails can't fill the disk |
| **Checking for missed runs** | Each job has a time for its next check, so the server reads only the jobs that are due. The copies split them up, and each works for at most 2 seconds per round |
| **Connectors waiting for instructions** | Each connector keeps one request open. A waiting request doesn't hold a thread, so 1,000 of them cost little |
| **Lists and charts** | Lists load one page at a time, at most 200 rows. Charts read the totals, never the single runs |
| **Old history** | Runs and totals are split by day or month. That keeps the indexes small, and old data is dropped in whole pieces ([§7.3](#73-data-lifecycle)) |

<details>
<summary>Developer detail: the mechanism behind each row</summary>

| Work | Mechanism | Spec |
|---|---|---|
| Saving run reports | One transaction per batch, which locks its jobs in a fixed order first, so two batches can't block each other. `RollupAccumulator` adds up each job's minute and `InstanceAccumulator` each instance's counters; both are written once per batch | [LLD §10.1](03-low-level-design.md#101-event-batch-ingest), [§10.14](03-low-level-design.md#1014-lock-order-and-deadlocks) |
| Frequent jobs | `SamplingPolicy`, with a counter per job for each kind of run. A job is `HIGH` when its schedule's period is under 60 s | [LLD §10.2](03-low-level-design.md#102-sampling-decision) |
| Checks | Index on `job_activity.next_check_at`; `FOR UPDATE SKIP LOCKED` in batches of 200; one tick every 5 s, capped at 2 s | [LLD §10.4](03-low-level-design.md#104-evaluator-loop) |
| Waiting connectors | `LongPollRegistry` with servlet async support (`DeferredResult`) and virtual threads | [LLD §10.8](03-low-level-design.md#108-long-poll-and-listennotify), [ADR-006](../decisions/ADR-006-long-poll-with-postgres-notify.md) |
| Lists and charts | Paginated queries backed by indexes such as `run_job_started_idx`; charts read `run_rollup_minute` and `run_rollup_hour` | [LLD §7](03-low-level-design.md#7-management-api-contract) |
| Old history | Daily or monthly partitions by start time | [LLD §10.11](03-low-level-design.md#1011-partitions-retention-and-downsampling) |
| Server copies | Stateless. Spring Session JDBC holds the sessions; `LISTEN/NOTIFY` wakes the long-polls held by other copies | [§4.1](#how-replicas-cooperate) |

</details>

**When you outgrow it**

```mermaid
flowchart TB
    subgraph NOW["In the first release: change a setting"]
        direction LR
        S1["Start<br/>2 server copies<br/>1 database"] -->|"servers<br/>busy"| S2["More<br/>server copies"] -->|"database<br/>busy"| S3["Bigger<br/>database"]
    end
    subgraph LATER["Later: needs new work in Jobplane"]
        direction LR
        S4["Read replica<br/>for history"] -->|"over 10,000<br/>events a second"| S5["Own service for<br/>run reports"]
    end
    NOW -->|"charts slow the<br/>database down"| LATER
    style LATER stroke-dasharray: 5 5
```

Start at the top left, and take only the steps you need. The words on each arrow say when to take the next one.

| Step | You'd notice | What to do |
|---|---|---|
| **More server copies** | The servers' CPU stays high | Raise the number of copies in the Helm values. For more than seven, PostgreSQL has to allow more connections ([§5.6](#56-operational-notes)). The chart has no autoscaler |
| **Bigger database** | The database's CPU or disk stays busy, or the alerts for late reports and slow checks fire ([§11](#11-observability)) | Give PostgreSQL more CPU, memory and faster disk. One database should handle several thousand events a second ([ADR-002](../decisions/ADR-002-postgresql-only-infrastructure.md)) |
| **Read replica for history** (later) | Charts and run lists slow down everything else | Let `history` read from a second, read-only copy of the database. It never writes, so it can move on its own |
| **Own service for run reports** (later) | More than about 10,000 events a second | Split `ingest` out along its module boundary ([ADR-003](../decisions/ADR-003-modular-monolith-server.md)). The database is the limit by then, so the PostgreSQL-only choice ([ADR-002](../decisions/ADR-002-postgresql-only-infrastructure.md)) is reviewed at the same time |

---

## 10. Availability & Resilience

> **In short:** Your jobs don't depend on Jobplane. If it goes down, you lose the view, the alerts and the controls until it's back. Every job keeps running, and connectors keep their reports and send them later. Two things make an outage rare: at least two copies of the server, and a standby database that takes over by itself. If the database is ever lost, you restore it from a backup.

**Key points**

- **An outage of Jobplane never stops a job.** Your apps and Kubernetes run the jobs themselves. Jobplane only watches them and passes on instructions.
- **No server copy is special.** Everything they share is in PostgreSQL, so if one copy fails, the others carry on.
- **Connectors keep what they can't send.** Each one holds up to 10,000 events in memory, which usually lasts for hours or days.
- **Most failures repair themselves.** People are needed to restore a lost database, fix a bug, replace a token or correct a clock.
- **Jobplane can't tell you that it's down itself.** Let your own monitoring watch it ([§11](#11-observability)).

| Part | The question it answers |
|---|---|
| [10.1 High availability](#101-high-availability) | What takes over when a part fails, and what happens if Jobplane is down anyway? |
| [10.2 Backup and disaster recovery](#102-backup-and-disaster-recovery) | If the database is lost, how much is gone, and how long does it take to get back? |
| [10.3 Failure-mode matrix](#103-failure-mode-matrix) | What would I notice when something breaks, and how does it get better? |

### 10.1 High availability

> **In short:** The parts that must always work have a second one ready. If one fails, the other takes over: within seconds for the server, and within a minute or two for the database. The target for the server is 99.5%, which leaves room for about 3.6 hours of downtime a month ([HLD §11](02-high-level-design.md#11-non-functional-requirements-and-capacity)).

**What takes over**

| Part | What's ready | How long it takes |
|---|---|---|
| **Server** | Two or more copies in different zones. Kubernetes keeps at least one running during planned work, and replaces a copy that fails | Seconds, because the other copies are already working |
| **PostgreSQL** | A standby in another zone, which takes over by itself | Typically 1 to 2 minutes on Amazon RDS |
| **Kubernetes agent** | One copy does the work. A second one can wait as a standby | About 15 seconds with a standby. Without one, as long as Kubernetes needs to restart it |
| **Load balancer** | In a cloud, the provider runs it in several zones | Handled by the provider |
| **Connector** | Nothing, because it's part of your app. It keeps its reports and tries again | At most a minute after the server is back |

**If Jobplane is down anyway**

```mermaid
sequenceDiagram
    participant J as Your job
    participant C as Connector<br/>in your app
    participant S as Jobplane
    J->>C: ran at 10:00
    C->>S: reports the 10:00 run
    Note over S: goes down
    J->>C: ran at 11:00
    C--xS: no answer, so it tries again,<br/>at most a minute apart
    Note over J,C: The job runs as usual.<br/>The connector keeps the report.
    Note over S: comes back
    C->>S: registers again, if they were<br/>out of touch for 90 seconds
    S-->>C: current pauses and schedules
    C->>S: reports the 11:00 run
    Note over S: 90 seconds after its return,<br/>checks for missed runs<br/>start again
```

Read it top to bottom. The job never notices the outage.

- **What stops:** the UI, the alerts, and new requests to pause a job or run it now. A job that's already paused stays paused.
- **What waits:** the run reports. One job that runs every 5 seconds fills a connector's 10,000 events in about 7 hours, ten hourly jobs in about 5 days. After that, the oldest events are dropped first.
- **What gets lost:** check-ins from scripts, unless the script sends them again, and the reports an app was still keeping when it restarts.
- **What comes after:** checks wait 90 seconds for late reports, then look only at the latest expected run of each job. So there's no burst of alerts, but a nightly run that really was missed is still found.

<details>
<summary>Developer detail: how each part stays available</summary>

| Part | Mechanism | Spec |
|---|---|---|
| Server | Topology spread across zones; PodDisruptionBudget (`minAvailable: 1`); a copy gets traffic only once it's ready; a copy that shuts down answers its open long-polls with `204`. There's no leader to replace: `SKIP LOCKED` and advisory locks share out the work | [§5.1](#51-topology-aws-reference), [§4.1](#how-replicas-cooperate) |
| PostgreSQL | Multi-AZ standby with automatic failover. Time limits make sure that dead connections are noticed within seconds. Then the connection pool reconnects, and so does the `LISTEN` connection, which wakes every waiting connector | [LLD §10.8](03-low-level-design.md#108-long-poll-and-listennotify), [§10.15](03-low-level-design.md#1015-database-time-limits) |
| Kubernetes agent | Leader election with a Lease (15 s). The new leader reads all Jobs from the Kubernetes API again | [LLD §11.3](03-low-level-design.md#113-kubernetes-agent) |
| Load balancer | Managed and Multi-AZ | [§5.1](#51-topology-aws-reference) |
| Connector | `EventBuffer` for 10,000 events; the wait between two tries grows from 1 s to 60 s, with jitter; fails open | [LLD §11.1](03-low-level-design.md#111-connector-core) |
| Checks after an outage | A copy starts them once it has reached the database for 90 s without a failure (`agent-silent-after`) | [LLD §10.4](03-low-level-design.md#104-evaluator-loop), [§10.5](03-low-level-design.md#105-missed-runs) |

</details>

### 10.2 Backup and disaster recovery

> **In short:** If the database is lost, restore it from the backup and start the server with it. Plan for about an hour, and for losing the last few minutes of changes. Jobs keep running all the while. Both figures are targets, so try a restore once to confirm them for your installation.

```mermaid
flowchart LR
    B["Last point<br/>in the backup"] -->|"a few minutes:<br/>changes made here<br/>are lost"| F["Database<br/>is lost"]
    F -->|"about an hour:<br/>jobs keep running,<br/>reports wait"| R["Jobplane<br/>is back"]
```

Read it left to right. Recovery plans call the first gap the *recovery-point objective* (RPO) and the second one the *recovery-time objective* (RTO).

**What to do**

1. **Restore the database** to the latest point the backup allows (*point-in-time recovery*).
2. **Deploy the server chart again,** with the address of the restored database and the same encryption key. If you've changed the key since the backup, add the old one too. Every connector then registers again by itself and gets the restored settings.
3. **Check what people changed after that point.** Start with tokens, because one that was revoked since then works again. Then check pauses and roles. [§7.6](#76-backup-retention-and-privacy) explains what a restore can't bring back.

**What to keep outside the database**

- **The encryption key,** in your secret store, and older ones for as long as you keep backups from their time. Without the right key, nobody can read the channel settings in a backup.
- **The Helm values and the infrastructure code.** Together they rebuild everything else in an environment.

### 10.3 Failure-mode matrix

> **In short:** These tables list what can fail, sorted by where it happens, with what you'd notice and how it gets better. Jobs keep running in almost every case. The exceptions are a run whose own app goes down, and CronJobs that are due while Kubernetes itself is down.

**In Jobplane itself**

| What fails | What you notice | How it gets better |
|---|---|---|
| **One server copy** | Nothing, or a request that fails once | Connectors move to another copy, and Kubernetes starts a new one |
| **All server copies** | The UI is down, and no alerts go out. Your own monitoring has to tell you ([§11](#11-observability)) | By itself, once a copy runs again ([§10.1](#101-high-availability)) |
| **PostgreSQL** | The same, because the server can't work without it | The standby takes over, or you restore a backup ([§10.2](#102-backup-and-disaster-recovery)). Connectors then send what they kept |
| **The wake-up connection** between server and database | A pause or "run now" can take up to 30 seconds to reach the app | The server notices it within 20 seconds, reconnects and wakes every waiting connector |
| **Saving one batch of reports,** because of a bug | A gap in the history. Runs whose end was in that batch show as `LOST` | After 10 tries, the connector drops the batch, so later reports get through. To find the bug, look for the trace ID that both sides logged |
| **A step inside the server** that keeps failing, because of a bug | An alert or an entry in the audit trail can be missing. Your own monitoring tells you after 10 minutes ([§11](#11-observability)) | Deploy a version with the fix. The step's event is still in the database, so the server catches up by itself |
| **Creating the daily history tables** | Nothing for up to 7 days, because they're created in advance. After that, reports can't be saved | Fix the cause. The alert for late maintenance ([§11](#11-observability)) gives you days to do it. Until then, a copy that restarts doesn't become ready |

**In the systems around it**

| What fails | What you notice | How it gets better |
|---|---|---|
| **Identity provider** | Nobody can sign in. People who are signed in carry on until their sign-in ends, after 8 hours at the latest. Automation carries on until its token runs out, because only the provider can issue a new one. Connectors aren't affected | By itself, when the provider is back |
| **Slack, Discord, a webhook or email** | Messages arrive late. The alerts show in the UI right away | Jobplane tries again for 24 hours. After that, or if the channel's address is wrong, it marks the message `FAILED` |
| **Kubernetes API** | CronJobs can't be watched or controlled, and their services raise a `SERVICE_SILENT` alert. Kubernetes can't start new runs either, but pods that are already running carry on | The agent catches up by itself, when the API is back |

**In your apps and clusters**

| What fails | What you notice | How it gets better |
|---|---|---|
| **An app instance crashes** during a run | After about 90 seconds, the run shows as `LOST` and counts as failed, which can open an alert. The Instances tab shows which pod it was | If a late report arrives, it replaces `LOST` with the real outcome |
| **An app shuts down** during a run | The run shows as `INTERRUPTED`. That raises no alert | Nothing to do |
| **The network** between an app and Jobplane | Nothing, if it's back within 90 seconds. After that, the instance shows as silent and its runs as `LOST` | The reports it kept arrive and correct the history |
| **An app restarts** while it can't reach Jobplane | It starts without its pauses and schedule changes, so a paused job runs on its normal schedule. The reports it was still keeping are gone | Pauses and changes apply again as soon as it reaches Jobplane |
| **A connector's memory is full** | Gaps in the history. The connector counts the events it dropped | By itself, when it reaches the server again |
| **A connector's token** is revoked or runs out | The app's jobs keep running, but its instances show as silent | Give the app a new token |
| **The Kubernetes agent** | CronJobs still run, but Jobplane can't watch or control them. If the agent doesn't come back soon, each of their services raises a `SERVICE_SILENT` alert | Kubernetes restarts it, or the standby takes over. It then reports how the runs really ended |
| **A host's clock is wrong** | The run times it reports are off. If it's more than 5 minutes fast, the server turns its reports down. If the copies of an app differ too much for a job's lock, you get a `GUARD_MISCONFIGURED` warning, because the job could run twice | Correct the clock (NTP) |

<details>
<summary>Developer detail: the mechanism behind each failure</summary>

| What fails | Mechanism | Spec |
|---|---|---|
| One server copy | Its long-polls end, and the connectors poll again. PostgreSQL releases the locks of a connection that has ended, so another copy picks up the work. If the copy vanished without closing its connections, that takes 15 s at most | [LLD §10.4](03-low-level-design.md#104-evaluator-loop), [§10.8](03-low-level-design.md#108-long-poll-and-listennotify), [§10.15](03-low-level-design.md#1015-database-time-limits) |
| All server copies, PostgreSQL | Connectors get no answer, or `503` with `Retry-After`, and send the same batch again for as long as it takes. Without PostgreSQL, no copy is ready, so the load balancer answers in their place. After 90 s without a poll, a registration runs out, and the connector registers again | [LLD §10.12](03-low-level-design.md#1012-registering-again-outages-and-restores), [§11.1](03-low-level-design.md#111-connector-core) |
| Wake-up connection | It uses `LISTEN` and `NOTIFY`. When it has been quiet for 10 s, the server tests it with `SELECT 1`. Until it's back, a connector finds changes with its next poll, so after 30 s at most | [LLD §10.8](03-low-level-design.md#108-long-poll-and-listennotify) |
| One batch | The server answered `500` ten times, over about 2 minutes. The connector then registers again, and the server ends the missing runs as `LOST` (`NO_REPORT`). `jobplane.connector.events.dropped` counts the events | [LLD §11.1](03-low-level-design.md#111-connector-core) |
| A step inside the server | Its event stays in `event_publication`. `EventRepublisher` tries it again after 1, 5 and 15 minutes, then every hour, for 24 hours, and once more after each start. `jobplane.events.oldest_unfinished` shows its age | [LLD §10.17](03-low-level-design.md#1017-internal-events-that-arent-handled) |
| Daily history tables | `PartitionMaintenance` runs hourly and when a copy starts. It creates every missing partition, from the oldest day still kept to 7 days ahead. So runs from before the install have a place too | [LLD §10.11](03-low-level-design.md#1011-partitions-retention-and-downsampling) |
| Identity provider | Sessions are in PostgreSQL, and still end when their time is up. JWTs are checked with the provider's signing keys. The server loads them again after 5 minutes, and if it can't, it uses the old ones for up to 24 hours. It asks for the provider's settings on first use, so a copy can start during the outage. Such a copy has no keys yet and answers automation with `503`. Connectors use tokens that Jobplane issues itself | [§6.5](#65-credential-planes), [LLD §12.7](03-low-level-design.md#127-when-the-identity-provider-is-down) |
| Channels | Each message is a stored row. `DeliverySender` tries it again after 1, 5 and 15 minutes, then every hour. A circuit breaker for each channel keeps a dead one from slowing down the others. If the server stops before it has written that row, another copy does it within about 2 minutes | [LLD §10.16](03-low-level-design.md#1016-sending-notifications), [§10.17](03-low-level-design.md#1017-internal-events-that-arent-handled) |
| Kubernetes API | The agent can't renew its Lease, so it signs off and restarts until the API answers. Then it reads all Jobs again | [LLD §11.3](03-low-level-design.md#113-kubernetes-agent) |
| Crash, lost network | `AgentLivenessScanner` marks the instance `SILENT` and ends its runs as `LOST` (`INSTANCE_SILENT`) | [LLD §10.7](03-low-level-design.md#107-agent-liveness-and-silent-services) |
| Shutdown | The connector reports `INTERRUPTED` (`SHUTDOWN`), then signs off | [LLD §11.1](03-low-level-design.md#111-connector-core) |
| Restart without Jobplane | Failing open is a design choice ([ADR-005](../decisions/ADR-005-desired-state-and-one-shot-commands.md)). A pause on a CronJob stays, because it's stored in the cluster | [LLD §10.12](03-low-level-design.md#1012-registering-again-outages-and-restores) |
| Full memory | `EventBuffer` drops its oldest event for each new one, and counts it in the same metric | [LLD §11.1](03-low-level-design.md#111-connector-core) |
| Token | On `401` or `403`, the connector keeps its batch and tries again every 5 minutes | [LLD §11.1](03-low-level-design.md#111-connector-core) |
| Kubernetes agent | Its runs stay in flight while it's silent. After a restart, it reports the Jobs it can see, up to 7 days back. Reports the server already has change nothing | [LLD §10.7](03-low-level-design.md#107-agent-liveness-and-silent-services), [§11.3](03-low-level-design.md#113-kubernetes-agent) |
| Clock | Every poll carries the instance's time. The warning is raised when ShedLock's `lockAtLeastFor` is shorter than the gap between two copies plus 1 s | [LLD §10.3](03-low-level-design.md#103-double-runs) |

</details>

---

## 11. Observability

> **In short:** Jobplane watches your jobs, and your own monitoring should watch Jobplane. The server gives it what it needs: health checks, metrics, logs and traces. A fifth record, the audit trail, shows who changed what. If you set up only two alerts, choose these: no server copy answers, and the checks for missed runs have stopped.

**Key points**

- **Jobplane can't report its own outage.** While it's down, it can't send alerts. That's why the alerts below belong in your own monitoring.
- **It fits the tools you have.** Metrics come in the format that Prometheus reads, logs are JSON, and traces use OpenTelemetry. Jobplane doesn't need a monitoring tool of its own.
- **One ID ties everything together.** Each request to the server gets a trace ID. You find it in the error message, in the log lines and in the trace.
- **A run can link to your app's own trace and logs.** Tell Jobplane where your tools are, and the links appear on the run's page.
- **Secrets and names stay out.** Tokens, channel settings, job logs and the names of people never appear in the server's logs. Metrics don't name single jobs.

**Who watches what**

```mermaid
flowchart LR
    APP["<b>Your apps</b><br/>with the connector"]
    SRV["<b>Jobplane server</b><br/>every copy"]
    TEAM["<b>Your teams</b><br/>Slack, email"]
    subgraph TOOLS["Your own tools"]
        direction TB
        KUBE["<b>Kubernetes</b><br/>restarts a copy<br/>that hangs"]
        LOGS["<b>Log store</b><br/>such as Loki"]
        TRC["<b>Trace viewer</b><br/>such as Tempo"]
        MON["<b>Monitoring</b><br/>such as Prometheus"]
    end
    OPS["<b>Whoever runs<br/>Jobplane</b>"]
    APP -->|"run<br/>reports"| SRV
    SRV ==>|"alerts<br/>about<br/>your jobs"| TEAM
    SRV -->|"health<br/>checks"| KUBE
    SRV -->|"logs"| LOGS
    SRV -->|"traces"| TRC
    SRV -->|"metrics"| MON
    APP -->|"the connector's<br/>metrics"| MON
    MON ==>|"alerts<br/>about<br/>Jobplane"| OPS
```

Read it left to right. The arrows show where the information goes, and the two thick ones are alerts. Jobplane sends the alerts about your jobs, and your monitoring sends the alerts about Jobplane.

**What each one tells you**

| What | The question it answers | Where you find it |
|---|---|---|
| **Health checks** | Is this copy running, and is it ready for requests? | On the management port (8081 by chart default). Kubernetes and the load balancer check it regularly |
| **Metrics** | How much, how fast, and how often does something fail? | On the same port, where Prometheus collects them |
| **Logs** | What happened, step by step? | In your log store. The server writes one JSON entry per line |
| **Traces** | Where did the time go in one request? | In your trace viewer, once you've told the server its address |
| **Audit trail** | Who changed what, and when? | In Jobplane itself. Admins can search it, for 365 days |

**The alerts to set up**

The first two matter most. The numbers are a starting point, so adjust them to your installation.

| Alert when | What it means | Look first at |
|---|---|---|
| **No server copy answers** for 2 minutes | Jobplane is down. There's no UI, and nobody is told about failed or missed runs | The server's pods |
| **The checks have stopped:** no copy has finished a round for 5 minutes | Jobplane runs, but it doesn't notice missed runs | The database, because without it no check can run |
| **Slow checks:** for 10 minutes, a round has taken more than 2 seconds on average | The checks can't keep up, so alerts for missed runs come late | "When you outgrow it" in [§9](#9-scalability--performance) |
| **Late reports:** for 10 minutes, more than 5% have taken over 30 seconds to arrive | The server can't keep up, or connectors are still catching up after an outage | The load on the server and the database |
| **Turned-down reports:** for 10 minutes, the server has turned down more than 1% | These runs are missing from the history. Often, a host's clock is wrong | The reason, which the metric names. For a wrong clock, see [§10.3](#103-failure-mode-matrix) |
| **Undelivered messages:** one has been waiting for more than 15 minutes, or has failed for good | Slack, email or a webhook is down, or its address is wrong | The alert's page in Jobplane, which shows each message and its last error |
| **Missing connectors:** more than 20% of them disappear within 5 minutes | Many apps lost contact at the same time | The load balancer, the network, and whether a token ran out |
| **An unstable wake-up connection:** more than 3 reconnects in 10 minutes | A pause or "run now" can take up to 30 seconds to reach the app | The network between server and database |
| **Late maintenance:** an hourly task hasn't finished for 2 hours, or a nightly one for 26 | No harm at first. But without new daily tables, reports can't be saved after about 7 days | The server's error log |
| **A stuck step:** an internal event hasn't been handled for 10 minutes | The server does some work in a second step, such as opening an alert or writing the audit trail ([§8.3](#83-internal-domain-events)). That step keeps failing, often because of a bug | The server's error log |
| **Server errors:** any answer with status `500` | A bug in Jobplane. After 10 such answers, a connector drops that batch of reports | The error log and its trace ID |
| **Deadlocks:** any at all | Two saves blocked each other. The server tries again by itself, but it's still a bug in Jobplane | The error log |
| **A connector under pressure:** its memory is 80% full, or it drops events. This one belongs in the app's own monitoring | The app can't deliver its reports, so the history gets gaps | The reason, which the metric names, and whether the app can reach Jobplane |

**Good to know**

- **No Prometheus?** An uptime check inside your network can cover the first alert. Let it call `/actuator/health/readiness` on the management port. It notices a database outage too, because a copy without its database isn't ready.
- **Only one request in ten leaves a trace,** so the ID from a log line often leads to none. While you're looking for a bug, record every request (`management.tracing.sampling.probability`).
- **The Kubernetes agent needs no alert here.** If it goes quiet, Jobplane itself raises `SERVICE_SILENT`.
- **Watch the database's disk, too.** If it fills up, Jobplane stops. Your database provider measures it, but Jobplane doesn't.
- **In a small installation,** one restarted app can already be 20% of all connectors. Choose a higher number there.

**From an alert to its cause**

1. **Metrics** show when it began, and whether one copy is affected or all of them.
2. **Logs** from that time say what went wrong. Each error comes with its trace ID.
3. **The trace** with that ID, if one was recorded, shows which step failed or took so long.
4. **The audit trail** shows whether someone changed something just before.

If an app team reports a problem, start with the logs: when a connector gives up on a batch of reports, it writes the server's trace ID into the app's own log.

<details>
<summary>Developer detail: the metric behind each alert</summary>

| Alert | Metric | Condition |
|---|---|---|
| No server copy answers | `up`, which Prometheus sets for everything it collects from | `absent(up{job="jobplane-server"} == 1)` for 2 minutes, with the job name from your setup. It also fires when there's no copy left to ask |
| The checks have stopped | `jobplane.evaluator.last_success` | `time() - max(jobplane_evaluator_last_success_seconds) > 300`. The newest time of all copies counts |
| Slow checks | `jobplane.evaluator.tick.duration` | Average above 2 s for 10 minutes. A round that's behind uses up its 2 s ([LLD §10.4](03-low-level-design.md#104-evaluator-loop)) |
| Late reports | `jobplane.ingest.lag` | The share that took over 30 s, added up over all copies: `1 - sum(rate(jobplane_ingest_lag_seconds_bucket{le="30.0"}[10m])) / sum(rate(jobplane_ingest_lag_seconds_count[10m])) > 0.05` |
| Turned-down reports | `jobplane.ingest.events` | `outcome="rejected"` above 1% of all events for 10 minutes. The tag `code` says why, for example `TIMESTAMP_OUT_OF_RANGE` |
| Undelivered messages | `jobplane.notifications.oldest_waiting`, `jobplane.notifications.deliveries` | The first one above 900 (seconds), or any `outcome="failed"` in the second ([LLD §10.16](03-low-level-design.md#1016-sending-notifications)) |
| Missing connectors | `jobplane.agents.connected`, `jobplane.control.longpoll.waiters` | Either drops by more than 20% within 5 minutes |
| Unstable wake-up connection | `jobplane.control.notify.reconnects` | More than 3 in 10 minutes |
| Late maintenance | `jobplane.maintenance.last_success`, one for each `task` | `partitions`, `retention` and `downsampling`: 2 hours. `learning` and `keys`: 26 hours. `republish`, which runs every minute: 10 minutes. The newest time of all copies counts |
| A stuck step | `jobplane.events.oldest_unfinished` | Above 600 (seconds). The highest number of all copies counts ([LLD §10.17](03-low-level-design.md#1017-internal-events-that-arent-handled)) |
| Server errors | `jobplane.api.errors` | Any increase. The tag `api` says which one was called: `connect` or `management` |
| Deadlocks | `jobplane.db.deadlocks` | Any increase ([LLD §10.14](03-low-level-design.md#1014-lock-order-and-deadlocks)) |
| Connector under pressure | `jobplane.connector.buffer.size`, `jobplane.connector.events.dropped` | Above 8,000 of 10,000 events, or any dropped. The tag `reason` says why. `jobplane.connector.ship.failures` counts the tries that failed |

Useful for charts, without an alert: `jobplane.ingest.batch.duration`, `jobplane.evaluator.jobs.checked`, `jobplane.findings`, `jobplane.alerts.active` and `jobplane.control.commands`. The full list with all tags is in [LLD §14](03-low-level-design.md#14-observability).

Prometheus changes the names a little: dots become underscores, and counters end in `_total`. So `jobplane.ingest.events` becomes `jobplane_ingest_events_total`. Every counter is there from the start, at 0. That way, an alert also catches the first case of something rare, such as a deadlock.

</details>

<details>
<summary>Developer detail: where each signal comes from</summary>

| Signal | How it's made | Spec |
|---|---|---|
| Health checks | Spring Boot Actuator, on the management port: `/actuator/health/liveness` (restart this copy?) and `/actuator/health/readiness` (send it requests?). Only the second one looks at the database | [§5.6](#56-operational-notes), [LLD §14](03-low-level-design.md#14-observability) |
| Metrics | Micrometer, at `/actuator/prometheus` on the same port. The server chart can install a ServiceMonitor for it, and the agent chart a PodMonitor for the agent | [§5.2](#52-what-the-helm-charts-install), [LLD §14](03-low-level-design.md#14-observability) |
| Logs | Spring Boot's structured logging, as JSON. Lines carry `traceId`, `spanId`, `environment`, `agentId`, `jobId` and `runId`. Major events are logged at info, failures at error | [LLD §14](03-low-level-design.md#14-observability) |
| Traces | OpenTelemetry spans for each API call, event batch, batch of checks and notification. The server sends them to `management.opentelemetry.tracing.export.otlp.endpoint`, over HTTP. Without that setting, it sends none | [LLD §13](03-low-level-design.md#13-configuration-properties), [§14](03-low-level-design.md#14-observability) |
| Links from a run | An in-app connector sends the job's own `traceId` with its report, if the app uses Micrometer Tracing, Spring Cloud Sleuth or OpenTelemetry. `jobplane.server.ui.trace-url-template` and `jobplane.server.ui.logs-url-template` turn it and the pod's name into links. Without them, the links are hidden. A link leads somewhere only if the app has recorded that trace | [LLD §11.2](03-low-level-design.md#112-spring-boot-starter), [§13](03-low-level-design.md#13-configuration-properties) |
| Audit trail | A row in `audit_event` for every change. Admins read it in the UI or through `/api/v1/audit-events` | [LLD §10.13](03-low-level-design.md#1013-audit-trail) |
| Connector, in your app | Its metrics, `jobplane.connector.*`, appear next to the app's own, if the app uses Micrometer. It also adds an entry to the app's health check. That entry always says `UP`, so an outage of Jobplane never makes your app look ill | [LLD §11.1](03-low-level-design.md#111-connector-core), [§11.2](03-low-level-design.md#112-spring-boot-starter) |
| Kubernetes agent | Health checks and the same `jobplane.connector.*` metrics, on a port of its own (8081) | [LLD §11.3](03-low-level-design.md#113-kubernetes-agent) |

</details>

---

## 12. CI/CD & Provisioning

> **In short:** Every change to Jobplane is tested automatically before it's merged. Then the whole system is tested together, and only what passes becomes a release, once a maintainer has approved it. You install a release with Helm, or with a GitOps tool such as Argo CD. An upgrade replaces one server copy at a time, so Jobplane stays up, and your jobs don't notice.

**Key points**

- **A failed check stops the change.** The build checks the rules that matter most, so nobody has to remember them in a review.
- **The connector is tested in 13 setups,** because it runs inside other teams' apps. The setups range from Spring Boot 2.7 on Java 11 to Spring Boot 4.2 on Java 25.
- **Old and new versions work together.** Two versions of the server can run side by side, so an upgrade needs no downtime, and you can go back. Upgrade the server first, because it understands every older connector. Each app gets the new one with its own next release, whenever its team is ready.
- **You can check where a release comes from.** Everything in it is signed, and only an approved workflow can publish it.
- **Jobplane brings the charts, and you bring the cloud.** The database, the secrets and the load balancer come from your own infrastructure code.

**From a change to your installation**

```mermaid
flowchart TB
    subgraph S1["1 · Every pull request"]
        direction LR
        A1["Build and<br/>unit tests,<br/>module checks"] ~~~ A2["Tests with a<br/>real PostgreSQL"] ~~~ A3["Connector tests<br/>in 13 setups"] ~~~ A4["Security scan:<br/>libraries, images"]
    end
    subgraph S2["2 · Main branch"]
        direction LR
        B1["Whole system,<br/>from the app<br/>to the alert"] ~~~ B2["UI in a<br/>real browser"] ~~~ B3["Upgrade from<br/>the last release,<br/>and back"] ~~~ B4["Every night:<br/>the agent in a<br/>real cluster"]
    end
    subgraph S3["3 · Release"]
        direction LR
        C1["All of that<br/>again, plus<br/>load tests"] --> C2["A maintainer<br/>approves it"] --> C3["Sign and publish<br/>images, charts<br/>and libraries"]
    end
    subgraph S4["4 · Your installation"]
        direction LR
        D1["Staging"] --> D2["Production"]
    end
    S1 -->|"merge"| S2 -->|"version tag"| S3 -->|"Helm or GitOps"| S4
```

Read it top to bottom. Each row has to pass before the next one starts.

**What each check prevents**

| Check | When | What it prevents |
|---|---|---|
| **Module boundaries** | Every pull request | Parts of the server that grow together. They stay separate, so one could become a service of its own later |
| **Tests with 90% coverage** | Every pull request | Code that nobody has tested |
| **Connector tests** | Every pull request | A starter that breaks someone's app |
| **Messages of every older connector** | Every pull request | A server that no longer understands an app with an older connector |
| **Security scan** | Every pull request, and every night on the newest release | A known vulnerability in a library of the server, the UI or the agent, or anywhere else in the images. At night, also one that became known only after the release |
| **Whole system** | Main branch and every release | Parts that work alone but not together. Each flow is tested when it works and when it fails |
| **Upgrade and back** | Main branch and every release | An upgrade that loses reports, sends false alerts or can't be undone |
| **Agent in a real cluster** | Every night and every release | Surprises from Kubernetes itself, because the other tests only imitate it |
| **Load tests** | Every release | A version that misses the targets in [§9](#9-scalability--performance), or needs more than the sizes in [§14](#14-capacity--sizing-assumptions) |

**What a release contains**

| What | Who needs it | Where it's published | How you can check it |
|---|---|---|---|
| **Container images:** the server with its UI, and the Kubernetes agent | Whoever runs Jobplane | GitHub's container registry | A signed record says where it was built |
| **Helm charts:** one for the server, one for the agent | Whoever runs Jobplane | GitHub's container registry | A signed record says where it was built |
| **Java libraries:** the Spring Boot starter, and the two libraries it's built on | App teams | Maven Central | Signed with the project's key |
| **API descriptions:** OpenAPI for both APIs, and JSON Schemas for the connectors' messages | Anyone who writes a script or a connector | The release page on GitHub | GitHub signs the list of files, and nobody can change them later |
| **Lists of libraries** (SBOM): one each for the server, the UI and the Kubernetes agent | Security teams | The release page on GitHub | GitHub signs the list of files, and nobody can change them later |

`jobctl`, the command-line tool, follows in the next release. A library on Maven Central can't be changed or taken back, so a mistake there needs a new version.

**How a release gets out**

- **Only one workflow can publish it,** and a maintainer has to approve that first. Nobody publishes from their own computer.
- **The keys are out of reach.** Only the approved publishing step can read them.
- **It's still watched afterwards.** A library can turn out to be vulnerable weeks later. The nightly scan notices that, and you get a patch release and a security notice on GitHub.

**What the version number tells you**

| Step | What's in it | How to install it |
|---|---|---|
| **Patch,** such as 1.4.2 to 1.4.3 | Only fixes | Any time, and you can skip some |
| **Minor version,** such as 1.4 to 1.5 | Something new. It may update the database | One after the other |
| **Major version,** such as 1.9 to 2.0 | Something goes away that you may rely on | After the steps in its release notes |

Everything in a release has the same number, so you never have to look up what fits together. These promises start with version 1.0. Only the newest release gets fixes, so don't fall far behind.

**How the server is upgraded**

```mermaid
flowchart LR
    subgraph U1["1 · A new copy starts"]
        direction TB
        A5["Copy A<br/>old version"] ~~~ B5["Copy B<br/>old version"] ~~~ C5["<b>Copy C</b><br/>new version,<br/>no requests yet"]
    end
    subgraph U2["2 · An old copy stops"]
        direction TB
        B6["Copy B<br/>old version"] ~~~ C6["<b>Copy C</b><br/>new version"]
    end
    subgraph U3["3 · Once more, and done"]
        direction TB
        C7["<b>Copy C</b><br/>new version"] ~~~ D7["<b>Copy D</b><br/>new version"]
    end
    U1 --> U2 --> U3
    style C5 stroke-width:3px
    style C6 stroke-width:3px
    style C7 stroke-width:3px
    style D7 stroke-width:3px
```

Read it left to right. The boxes with a thick border run the new version. At every moment, at least two copies answer requests.

- **A new copy updates the database first,** while the old ones keep working. That's safe, because an update adds only what the old copies can ignore, and removes only what they no longer use. It normally takes less than a minute, and the copy has 10 minutes for it.
- **It gets requests only once it's ready.** Then one old copy stops, and its connectors move to another copy by themselves.
- **Removing something takes two releases.** The first one stops using it, and the second one removes it.

**How each part is upgraded**

| Part | How | What keeps it safe |
|---|---|---|
| **Server** | One copy at a time, as shown above | The old copies keep working until a new one is ready |
| **UI** | Together with the server, because it's part of the server's image | The whole UI is one file, so a page is always complete, whichever copy sends it. A page that's already open keeps working, and offers to reload once the upgrade is over |
| **Connectors** | With each app, whenever its team releases it. They can skip releases | The server understands every older connector, because protocol v1 only grows. If there's ever a v2, the server speaks both for at least two years |
| **Kubernetes agent** | A new copy starts, and takes over within about 15 seconds | It reads the recent runs from Kubernetes again, so none gets lost |
| **PostgreSQL,** to a new major version | In a maintenance window, by your provider or your database team | Jobplane is down meanwhile: no UI and no alerts. Your jobs keep running, and connectors keep their reports ([§10.1](#101-high-availability)) |

**If an upgrade goes wrong**

- **A new copy that doesn't get ready stops the upgrade.** The old copies keep working, so you have time to read its log.
- **A failed database update leaves nothing half done.** Each step is done completely or not at all, and the next try goes on with the one that failed.
- **You can go back one minor version,** with `helm rollback` or by undoing the change in Git. The database can stay as it is. To go back further, you'd need a backup ([§10.2](#102-backup-and-disaster-recovery)).
- **Don't skip a minor version.** If you're several behind, install them one after another. If you skip one by mistake, the new copy changes nothing and tells you which version to install first.
- **If you use `helm upgrade --wait`, add `--timeout 15m`.** By default, Helm gives up after 5 minutes, and a slow database update can take longer.

**What you need, and where it comes from**

| What you need | Where it comes from |
|---|---|
| **Server and Kubernetes agent** | Jobplane's two Helm charts. Each environment has its own values file ([§5.2](#52-what-the-helm-charts-install), [§5.3](#53-environments)) |
| **Database, secrets, load balancer, web firewall (WAF)** | Your own infrastructure code, for example Terraform. A ready-made module for AWS is planned |
| **Sign-in** | Your company's identity provider |
| **Connector in an app** | The starter from Maven Central, and an agent token that an admin creates in Jobplane |
| **A trial on a laptop** | Docker Compose. It brings a database, a sign-in provider and demo jobs |

<details>
<summary>Developer detail: the tools behind each check</summary>

| Check | How it's built | Spec |
|---|---|---|
| Module boundaries | `ApplicationModules.verify()` in `ModularityTests` | [LLD §3](03-low-level-design.md#3-server-package-structure) |
| A permission check on every endpoint | `EndpointPermissionCheck` stops the server's start if an endpoint has none. `EndpointPermissionTest` calls each one as five different callers, from someone who isn't signed in to someone with the right role | [LLD §12.3](03-low-level-design.md#123-authorization) |
| Unit and integration tests | JUnit, Mockito and AssertJ, with a real local PostgreSQL. JaCoCo requires 90% of lines and branches in each module | [LLD §15](03-low-level-design.md#15-testing-strategy) |
| Formatting | Spotless | [§17](#17-appendix-technology-inventory) |
| Connector matrix | Spring Boot 2.7 on Java 11 and 17; Spring Boot 3.5, 4.0 and 4.2 on Java 17, 21 and 25; `jobplane-connector-core` alone on Java 11 and 25 | [ADR-013](../decisions/ADR-013-connector-compatibility-java11.md) |
| Older connectors | Every release adds the messages of its connectors to the test data. Every build sends all of them to the server, and checks them against the JSON Schemas | [LLD §15](03-low-level-design.md#15-testing-strategy), [§6](03-low-level-design.md#6-connector-protocol-contract) |
| Security scan | Grype, for the three lists of libraries and both images. It needs no key, so it also works for pull requests from forks. Every night, the same for the newest release, and OWASP Dependency-Check as a second opinion on the Java libraries | [LLD §16.4](03-low-level-design.md#164-publishing-a-release), [§13](#13-security--compliance-summary) |
| Whole system and UI | Every business flow on the Docker Compose stack: the happy path and the main failure path. Playwright drives the UI in Chromium, Firefox and WebKit | [LLD §15](03-low-level-design.md#15-testing-strategy) |
| Kubernetes agent | On pull requests against fabric8's mock server, and every night on `kind`, a small real cluster | [LLD §15](03-low-level-design.md#15-testing-strategy) |
| Upgrade and back | The newest release on the Docker Compose stack, upgraded while reports keep coming in, and then taken back. Before a release, with a database of about 20 GB | [LLD §15](03-low-level-design.md#15-testing-strategy) |
| Load tests | Gatling, with 1,000 simulated app instances on the sizes from [§14](#14-capacity--sizing-assumptions). In one step a server copy stops, and in another every run fails. This test and the upgrade test need a bigger machine than GitHub's free ones | [LLD §15](03-low-level-design.md#15-testing-strategy) |
| Publishing | A GitHub Actions workflow with a protected environment. Artifact attestations for images and charts, a GPG signature for Maven Central, and immutable releases | [LLD §16.4](03-low-level-design.md#164-publishing-a-release) |
| Images | Spring Boot's buildpacks, told to keep memory free for 50 threads instead of 250 | [LLD §2](03-low-level-design.md#2-maven-modules-and-dependencies) |

</details>

<details>
<summary>Developer detail: why two versions can run side by side</summary>

| What makes it work | How |
|---|---|
| One new copy at a time | A rolling update with `maxUnavailable: 0` and `maxSurge: 1` |
| Only one copy updates the database | Flyway runs when a copy starts, and takes a lock in PostgreSQL. Other new copies wait for it, for as long as it takes (`lock-retry-count: -1`) |
| A long update isn't cut off | The chart's startup probe gives a copy 10 minutes before Kubernetes restarts it ([LLD §16.3](03-low-level-design.md#163-updating-the-database)) |
| No update is left half done | Every migration runs in one transaction. If it's cut off, PostgreSQL undoes it |
| Nobody skips a version by mistake | A new copy checks the age of the database before it changes anything. Otherwise it could remove something that the old copies still use |
| The update doesn't disturb old copies | The *expand, then contract* pattern: a release only adds, and a column is dropped one release after the code has stopped using it. Status values and stored internal events follow the same rule ([LLD §16.2](03-low-level-design.md#162-what-two-versions-share)) |
| An old copy can start on a newer database | Flyway ignores migrations that are newer than the ones it knows (`*:future`, its default) |
| The update doesn't hold up reports | A migration waits 2 s at most for a lock ([LLD §10.15](03-low-level-design.md#1015-database-time-limits)). If it doesn't get it, the copy stops, and Kubernetes starts it again |
| Server and connector can differ | Both ignore fields they don't know. An event of an unknown type is turned down alone, and the rest of its batch is stored ([HLD §4](02-high-level-design.md#4-connector-protocol)). A breaking change would mean `/connect/v2` next to v1 |
| An open page can differ from the server | The management API only grows, too. Every answer names the server's version, so the page notices the upgrade ([LLD §16.5](03-low-level-design.md#165-the-ui-during-an-upgrade)) |
| The Kubernetes agent hands over | Leader election with a Lease of 15 s ([LLD §11.3](03-low-level-design.md#113-kubernetes-agent)) |

</details>

---

## 13. Security & Compliance Summary

> **In short:** Jobplane can pause and start production jobs, so every request passes several checks, and every change is recorded. You run it yourself, so your data stays with you. That also means part of the protection is yours: the firewall, encrypted disks, backups and the rules for signing in. This section shows who takes care of what, and what you can show an auditor.

**Key points**

- **Nobody acts without a role.** People sign in through your identity provider, and a role decides what they may do in each environment.
- **Nobody can send it code to run.** Through Jobplane, people can only act on jobs that already exist.
- **Your data stays with you.** It's in your own database. Alerts go to the channels you've chosen, and nothing goes to the people who make Jobplane.
- **Every change leaves an entry.** The audit trail shows who changed what and when, for 365 days.
- **Run now for CronJobs is off by default.** It needs the right to start any container in a namespace, so you switch it on only where you accept that ([§6.3](#63-kubernetes-network-policies-and-permissions)).

**What happens when someone pauses a job**

```mermaid
flowchart TB
    START["Someone clicks<br/><b>Pause</b>"]
    subgraph S1["Four checks"]
        direction LR
        A1["<b>1 · Harmless?</b><br/>HTTPS only,<br/>no attacks,<br/>not too big"] --> A2["<b>2 · Who is it?</b><br/>signed in, and<br/>clicked on<br/>Jobplane's page"] --> A3["<b>3 · Allowed?</b><br/>OPERATOR or<br/>ADMIN in this<br/>environment"] --> A4["<b>4 · Possible?</b><br/>only if the job's<br/>connector has<br/>said so"]
    end
    subgraph S2["Taking effect"]
        direction LR
        C1["<b>5 · Save it</b><br/>together with<br/>who did it"] --> C2["<b>6 · Apply it</b><br/>the connector<br/>fetches it with<br/>its own token"]
    end
    START --> S1 --> S2
```

Read it from the top, and each row left to right. The first check is your firewall's, the others are Jobplane's. If one of them says no, the request stops there and nothing changes.

**Who takes care of what**

| Area | What Jobplane does | Your part |
|---|---|---|
| **Signing in** | Lets people in only through your identity provider, keeps their tokens out of the browser, and ends every sign-in after 8 hours at the latest. Scripts use a short-lived token from the same provider, which has to be made for Jobplane. Connectors use tokens that Jobplane issues | Rules such as a second factor, and closing the accounts of people who leave |
| **Permissions** | Allows nothing without a role. There are four, given per environment, and an admin of one environment can't give anyone access to another | Deciding who gets which role |
| **Separation** | Serves one organization per installation. A connector reaches only its own environment | A token for each service, so you can revoke one without stopping the others |
| **Power over jobs** | Acts only on jobs that exist, and only in the ways their connector allows. In Kubernetes, a policy keeps the agent from changing what a CronJob runs | In Kubernetes, the list of namespaces the agent may change, and of those with run now. Or read-only mode |
| **Stored data** | Keeps agent tokens only as hashes, and encrypts the settings of alert channels, with a key you can change | Encrypted disks for the database and its backups |
| **Data on its way** | Encrypts its connection to the database, and everything it sends out of your network. Its connectors don't send their token over plain HTTP | HTTPS for everything that comes in. If connectors in the cluster should call the server directly, a certificate or a service mesh ([§6.2](#62-network-flows-and-ports)) |
| **Secrets** | Never puts them into images, config files, logs or the audit trail | A secret store, and a copy of the encryption key that's kept apart from the backups |
| **Privacy** | Stores little personal data, and removes secrets from job logs and error messages twice. History is deleted after a set time, job logs after 14 days | Keeping personal data out of job logs and error messages. An app can also turn log capture off |
| **Requests from outside** | Limits how big a request can be, and how many a connector can send | A web firewall. If you like, open the UI and the management API only to the company network |
| **Calls to the outside** | By default, webhooks reach only public HTTPS addresses, never internal ones | If you like, a list of allowed addresses in your network |
| **The software itself** | Scans every change, and every night the newest release, for known vulnerabilities. Signs each release. The library inside your apps brings no others along | Installing new releases, because only the newest one gets fixes |
| **The record of changes** | Keeps every change people make for 365 days. Nobody can edit or delete an entry through Jobplane | Limiting who can open the database directly, because they could change entries there |

**What an auditor may ask**

| Question | What you can show |
|---|---|
| **Who can change production jobs?** | The roles that apply in production, which an `ADMIN` or an `AUDITOR` sees in Jobplane. If a role belongs to a group, its members are in your identity provider |
| **Who changed what, and when?** | The audit trail, with the values before and after. For a secret, it shows only that it changed |
| **How do you take access away?** | If you close the account at your identity provider, the person can't sign in again, and their last sign-in ends within 8 hours. An admin can also end it at once. Removing a role in Jobplane works within a minute, and revoking an agent token at once. Whatever is done in Jobplane is in the audit trail |
| **Where is the data, and who else gets it?** | It's in your own database and its backups. Alerts go to your channels, and traces to your trace viewer if you've set one up |
| **Which personal data do you keep?** | User identifiers, such as email addresses. Job logs can hold more. What's stored where, and for how long, is in [§7.6](#76-backup-retention-and-privacy) and [§7.7](#77-data-classification) |
| **How do you deal with vulnerabilities?** | The nightly scan, the security notices on GitHub, and the lists of libraries (SBOM) that come with each release ([§12](#12-cicd--provisioning)) |
| **Who controls changes to the software?** | Every change is tested before it's merged, and a maintainer approves each release ([§12](#12-cicd--provisioning)) |
| **Can you recover from a disaster?** | Your backups, and the result of your last test restore ([§10.2](#102-backup-and-disaster-recovery)) |

- **An auditor can look for themselves.** The role `AUDITOR` shows the audit trail, the roles and the list of tokens, and can't change anything.
- **The audit trail covers changes made in Jobplane, and nothing else.** You won't find who read a job log there, who changed a job some other way, such as with `kubectl`, or who changed the server's own settings, such as the first admins. Sign-ins are in your identity provider's log.
- **Removing secrets has its limits.** Jobplane knows them by their shape, so a password that stands alone in a sentence stays. That's why only an `OPERATOR` or `ADMIN` can read job logs in production, and why alert messages quote neither logs nor error messages ([LLD §12.9](03-low-level-design.md#129-secrets-in-what-jobs-write)).
- **Jobplane has no certificate of its own,** such as SOC 2 or ISO 27001. You run it yourself, so it becomes part of your own audit.

<details>
<summary>Developer detail: the exact controls, and where they're specified</summary>

| Area | Controls | Spec |
|---|---|---|
| Authentication | OIDC through a backend-for-frontend for people, with sign-ins of 8 hours at most (`SessionMaxAgeFilter`); JWT with an audience check for automation; opaque agent tokens for connectors, stored as SHA-256 hashes and limited to one environment | [LLD §12.1](03-low-level-design.md#121-filter-chains), [§12.2](03-low-level-design.md#122-agent-tokens), [§12.8](03-low-level-design.md#128-how-long-a-sign-in-lasts), [ADR-008](../decisions/ADR-008-authentication-bff-and-agent-tokens.md) |
| Authorization | `VIEWER`, `OPERATOR`, `AUDITOR` and `ADMIN` per environment; every endpoint names the permission it needs, or the server doesn't start; whatever belongs to all environments needs a role for all of them; capabilities declared by connectors | [LLD §12.3](03-low-level-design.md#123-authorization), [HLD §10](02-high-level-design.md#10-access-model) |
| Isolation | One organization per installation; connectors get only what belongs to their token's environment, and people only what belongs to environments where they have a role. Anything else answers `404` | [§7.5](#75-isolation-model), [ADR-009](../decisions/ADR-009-single-tenant-per-install.md) |
| Control safety | Existing jobs only; Kubernetes permissions bound per namespace; the right to create Jobs only in namespaces with run now; `ValidatingAdmissionPolicy` for the agent; read-only mode | [LLD §11.3](03-low-level-design.md#113-kubernetes-agent), [ADR-011](../decisions/ADR-011-control-limited-to-defined-jobs.md) |
| Data protection | TLS `verify-full` to PostgreSQL; HTTPS, STARTTLS or TLS for calls to the outside; connectors refuse an `http://` address unless their settings allow it; AES-256-GCM for channel settings; encryption at rest by the database platform, backups included | [§6.2](#62-network-flows-and-ports), [LLD §12.5](03-low-level-design.md#125-secrets-at-rest) |
| Secrets | Secret store only; database credentials are changed there; numbered encryption keys, and `ChannelKeyRotation` encrypts everything again with the newest one | [§6.4](#64-controls-by-layer), [LLD §12.5](03-low-level-design.md#125-secrets-at-rest) |
| Privacy | `SecretRedactor` in the connector and `RedactionService` on the server, for logs, error messages and command results; log excerpts kept for 14 days; retention settings for each kind of history | [§7.6](#76-backup-retention-and-privacy), [LLD §12.9](03-low-level-design.md#129-secrets-in-what-jobs-write), [§13](03-low-level-design.md#13-configuration-properties) |
| Edge | Web firewall (WAF) with rate-based rules; optional IP allow-list for the UI and `/api/v1`; in the server, body limits, and a Resilience4j `RateLimiter` per token and per instance | [§6.4](#64-controls-by-layer), [LLD §12.4](03-low-level-design.md#124-input-limits) |
| Egress | `OutboundUrlValidator`, and an address filter in the HTTP client (SSRF guard); optional network allow-list | [LLD §12.6](03-low-level-design.md#126-outbound-calls) |
| Supply chain | No third-party runtime dependencies in the in-app connector; Grype on every pull request and every night, and OWASP Dependency-Check every night; artifact attestations and GPG signatures; an SBOM each for the server, the UI and the Kubernetes agent | [LLD §16.4](03-low-level-design.md#164-publishing-a-release) |
| Auditability | Rows in `audit_event`, written from events that are stored together with the change; an integration test finds any endpoint that changes something without leaving an entry; `retention.audit` is 365 days | [LLD §10.13](03-low-level-design.md#1013-audit-trail) |

</details>

---

## 14. Capacity & Sizing Assumptions

> **In short:** Two small server copies and one small database with a 30 GB disk should be enough for 5,000 jobs on 1,000 app instances. The connector inside your apps takes almost nothing. The disk is calculated from a few assumptions about your jobs. CPU and memory are estimates, until the load test before the first release has confirmed them ([§12](#12-cicd--provisioning)).

**Key points**

- **Frequent jobs decide the CPU.** Jobs that run every few seconds cause almost all of the events.
- **The number of jobs, and how long you keep their history, decide the disk.** More than half of it holds the hour totals, which stay for 400 days.
- **The disk fills slowly.** After a month it holds about 10 GB, and every month after that adds a little less than 1 GB. After 400 days it stays at about 20 GB, because old data leaves as fast as new data arrives.
- **A job that keeps failing can't fill it.** Every run is counted, but only a few of the failed ones keep their log.
- **In production, run two server copies,** even if you have few jobs. The second one is there for when the first one fails ([§10.1](#101-high-availability)), not for speed.
- **Compare these sizes with your real usage after a few weeks.** They're a starting point. If you outgrow them, add server copies first, then a bigger database ([§9](#9-scalability--performance)).

**What you need**

| Part | Size | Good to know |
|---|---|---|
| **Server** (`jobplane-server`) | 2 copies, each with 1 vCPU and 1 GiB of memory | Both work at the same time. If one stops, the other has to manage alone, and the load test checks that it can |
| **PostgreSQL** | 2 vCPU, 4 GiB of memory, 30 GB disk | The standby is just as big, and backups need space of their own. On AWS, `db.t4g.medium` has this size, but it's made for short peaks. For a steady full load, `db.m7g.large` with 8 GiB is the safer choice. Two server copies need 36 connections, and PostgreSQL allows 100 by default |
| **Kubernetes agent** | 0.25 vCPU and 768 MiB of memory in each cluster | Enough for about 3,000 CronJobs in one cluster. For more, give it 1 GiB. A standby needs the same again |
| **In-app connector** | Under 10 MB of memory, and under 1% of a CPU at 10 events a second | It runs inside your app, so there's nothing to plan |
| **Load balancer** | Nothing to size | Set its idle timeout to 60 s, because connectors hold a request open for up to 30 s |

**The Helm charts already set the sizes of the server and the agent.** If you change the memory, don't leave out the limit: each copy reads it at the start, and divides its memory accordingly.

**What decides the sizes**

```mermaid
flowchart LR
    FREQ["<b>Frequent jobs</b><br/>500 jobs,<br/>every 5 seconds,<br/>on 2 instances"]
    REST["<b>All other jobs</b><br/>4,500 jobs,<br/>every hour"]
    FAIL["<b>Failed runs</b><br/>5,000 a day"]
    CPU["<b>CPU, memory</b><br/>2 server copies,<br/>1 database"]
    DISK[("<b>Disk</b><br/>20 GB used,<br/>30 GB planned")]
    FREQ -->|"400 events<br/>a second"| CPU
    FREQ -->|"totals, and a<br/>few single runs"| DISK
    REST -->|"totals, and<br/>every run"| DISK
    FAIL -->|"job logs"| DISK
```

Read it left to right. On the left is what the estimate assumes about your jobs, and on the right what that takes.

| The estimate assumes | If it's different for you |
|---|---|
| **Frequent jobs:** one job in ten runs every 5 seconds, on two instances | 100 more of them add 80 events a second and 1.4 GB. The sizes are meant for up to 1,000 events a second |
| **All other jobs:** they run about once an hour, on one instance at a time | Use the next table. 500 jobs that run every minute instead of every hour need 13 GB more |
| **Failed runs:** one per job and day, with a log of 16 KB | A job that fails again and again adds about 100 MB at most, because only the first 3 failed runs of every 10 minutes keep their log. If your apps also send the logs of runs that went well, plan about 40 GB more |
| **History:** kept for the default times ([§7.3](#73-data-lifecycle)) | Shorter times save space. If you keep the hour totals for 90 days instead of 400, you save almost 9 GB |

**What one job takes on the disk**

| A job that runs | Takes about |
|---|---|
| Once a day | 0.1 MB |
| Every hour | 2.7 MB |
| Every 5 minutes | 8 MB |
| Every minute | 29 MB |
| Every few seconds | 14 MB, no matter how often or on how many instances |

A job that runs every few seconds takes less than one that runs every minute, because most of its runs are only counted ([§9](#9-scalability--performance)).

**To estimate your own disk,** add this up for all your jobs, add 2 GB for job logs and everything else, and then 50% as a reserve.

<details>
<summary>Developer detail: how the disk is calculated</summary>

| What | Rows a day | Size of a row | Kept for | Space |
|---|---|---|---|---|
| Hour totals (`run_rollup_hour`) | At most 120,000: 5,000 jobs × 24 | 230 bytes | 400 days | About 11 GB |
| Minute totals (`run_rollup_minute`) | About 830,000: 500 × 1,440 + 4,500 × 24 | 230 bytes | 30 days | Almost 6 GB |
| Runs (`run`) | About 200,000: 500 × 144 + 4,500 × 24, plus failed runs | 400 bytes | 30 days | About 2.4 GB |
| Job logs (`run_log`) | 5,000 | 16 KB | 14 days | About 1.1 GB |
| Everything else, such as the audit trail and alerts | | | | Under 1 GB |

- **Row sizes** include the indexes. They're calculated from the column types, not measured.
- **The reserve** of 10 GB is for dead rows, the write-ahead log and growth.
- **Events:** 500 jobs × 2 instances × 2 events per run ÷ 5 seconds = 400 a second.
- **Several instances at once:** jobs that run once a minute or less often keep a row for every run, on every instance. An every-minute job on two instances takes about 47 MB.
- **When everything fails:** if every run of all 5,000 jobs failed for a whole day, that would add about 5 GB of logs. The reserve has room for it ([LLD §10.2](03-low-level-design.md#102-sampling-decision)).
- **The server's memory:** of the 1 GiB, about 570 MB are for its data (the heap). The rest is for its code and its threads ([LLD §2](03-low-level-design.md#2-maven-modules-and-dependencies)).
- **The agent's memory:** it remembers only what it needs. A CronJob with its last runs takes about 35 KB, measured with typical objects, so 3,000 of them take about 100 MB ([LLD §11.3](03-low-level-design.md#113-kubernetes-agent)).
- **Database connections:** 10 are enough even for one server copy alone, because each save takes only about 15 ms ([LLD §10.15](03-low-level-design.md#1015-database-time-limits)).

The whole estimate is in [HLD §11](02-high-level-design.md#11-non-functional-requirements-and-capacity).

</details>

---

## 15. Risks & Assumptions

> **In short:** Nothing is built yet, so parts of this design are still assumptions. The biggest one is that a single connector works in every app from Spring Boot 2.7 to 4, and never harms one. So that gets tried out before anything else is built. The other risks are known, and each has a plan. This section also lists what Jobplane needs from your environment, and what's still open.

**Key points**

- **The connector comes first.** It runs inside other teams' apps, so it must never stop one from starting, or break one of its jobs.
- **Alerts have to be right.** After a few false ones, nobody reads them any more. The hardest part is knowing when a job should have run, above all on the days when the clocks change.
- **Git has the last word on CronJobs.** A tool that deploys from Git can undo a pause or a new schedule. To protect a pause, leave `suspend` out of the CronJob's file. Jobplane can't prevent it on its own, but it shows when it happens.
- **Platform teams have to trust the Kubernetes agent.** That's why it starts with few rights, and you decide where it gets more.
- **Jobplane stays small.** It never runs jobs itself, and it doesn't bring a library for every language.

**When each risk is checked**

```mermaid
flowchart LR
    subgraph S1["1 · Before building"]
        direction TB
        A1["Does one<br/>connector fit<br/>every app?"] ~~~ A2["Are the run<br/>times right?"] ~~~ A3["Do teams<br/>want this?"]
    end
    subgraph S2["2 · With every change"]
        direction TB
        B1["Does it still fit<br/>every Spring<br/>Boot version?"] ~~~ B2["Are the run<br/>times still right?"]
    end
    subgraph S3["3 · Before a release"]
        direction TB
        C1["Are the sizes<br/>big enough?"] ~~~ C2["Do upgrades<br/>work?"] ~~~ C3["Does the agent<br/>work in a real<br/>cluster?"]
    end
    subgraph S4["4 · In your installation"]
        direction TB
        D1["Does it work<br/>in staging?"] ~~~ D2["Do the sizes<br/>match what<br/>you measure?"]
    end
    S1 --> S2 --> S3 --> S4
```

Read it from left to right. The questions that could still change the whole design come first, because nothing has been built on the answers yet.

**What the design assumes**

| The design assumes | If that isn't true for you |
|---|---|
| **PostgreSQL 16 or newer** | Jobplane won't work. It supports no other database ([ADR-002](../decisions/ADR-002-postgresql-only-infrastructure.md)) |
| **An identity provider that speaks OIDC,** such as Okta, Entra ID or Keycloak | The server won't start without one. Only the trial setup brings its own |
| **Your apps can reach the server over HTTPS** | Their jobs run as usual, but the reports wait in the app's memory, and once that's full, the oldest ones are lost. One outgoing connection is enough, also through a proxy. With an `http://` address, the app doesn't start, unless you've allowed it |
| **The server can reach your alert channels,** such as Slack or your mail server | You still see every problem in the UI, but no message goes out |
| **Every clock is right (NTP)** | Run times are off. If a clock is more than 5 minutes fast, the reports from that host are turned down |
| **For the Kubernetes agent:** Kubernetes 1.30 or newer, and someone with admin rights for the whole cluster who installs it | You can't use the agent. CronJobs can still report with check-ins, but you can't pause them from Jobplane |
| **For the connector inside your apps:** Java 11 and Spring Boot 2.7, or newer | Older apps can report with check-ins too |

**What could go wrong while it's being built**

| What could go wrong | What it would mean | The plan |
|---|---|---|
| **One connector doesn't fit** every version of Spring Boot, or harms an app | Several connectors to build and test, or teams that don't dare to use it | A small prototype has passed: with about 30 kinds of jobs on three generations of Spring, the apps behaved the same with it and without it. Next comes a trial with the real libraries, before anything else is built. If one connector isn't enough, there will be one for each generation of Spring Boot ([ADR-013](../decisions/ADR-013-connector-compatibility-java11.md)) |
| **The calculated sizes are too small** | Reports arrive late, or the disk fills up | Load tests on exactly the recommended sizes ([§14](#14-capacity--sizing-assumptions)) |
| **Teams only want alerts,** and don't need to pause or start jobs | Simpler tools already do that, so few teams would switch | Ask five engineering leads and two platform engineers first ([one-pager](../job-control-plane.md)) |
| **It turns into a scheduler** step by step, or into libraries for many languages | Too much to build and look after | A firm decision against it ([ADR-001](../decisions/ADR-001-control-plane-not-scheduler.md)), and a list of what Jobplane won't do ([one-pager](../job-control-plane.md)) |

**What could go wrong once it's in use**

| What could go wrong | What you'd notice | What the design does about it |
|---|---|---|
| **A false alert when the clocks change** | A "missed run" for a job that's fine | Spring and Quartz say themselves when a job runs next. For CronJobs and scripts, Jobplane calculates it, and tests compare the result with the real schedulers. In the hour that comes twice, one run of a script is enough |
| **The connector can't see into a job,** for example because its class is `final` | The job's page says that its runs can't be seen, and why | The job runs as it does without Jobplane, and never counts as missed. The page also says what to change |
| **Argo CD, Flux or Helm puts a CronJob back** to what its file says | A paused job runs again, or the old schedule is back | The job's page says that another tool has undone the change. If `suspend` isn't in the CronJob's file, a pause holds. How to set up each tool is in [HLD §13](02-high-level-design.md#13-gitops-interplay) |
| **The platform team refuses the agent** | You can't pause CronJobs, and see only those that send check-ins | The agent gets its rights namespace by namespace. It can't change what a CronJob runs, and can't start one until you allow it. There's also a read-only mode |
| **Someone takes over the agent** | CronJobs that are paused or rescheduled, although nobody did that in Jobplane. Where run now is allowed, also containers you don't know | Run now is off by default. Keep the list of namespaces with it short, and enforce the Pod Security Standard `restricted` there ([§6.3](#63-kubernetes-network-policies-and-permissions)) |
| **Someone reads a connector's token** on its way to the server | Reports that can't be right, in one environment | Connectors don't send it over plain HTTP. For scripts, the load balancer refuses plain HTTP ([§6.2](#62-network-flows-and-ports)). A token you've revoked stops working at once |
| **A secret ends up in an error message** | A password on a run's page | Secrets are removed twice, but only those with a known shape. Alert messages never quote an error ([§13](#13-security--compliance-summary)) |

What can fail while Jobplane is running is in [§10.3](#103-failure-mode-matrix), and what could be attacked is in [§6.7](#67-most-exposed-surfaces).

**Still open, to be answered in the specs**

| Topic | What's open |
|---|---|
| **Name and license** | "Jobplane" is a working name. The repository has the Apache 2.0 license, which makes it easy for others to use. A stricter one would protect a later business, but it's hard to change once others have contributed code |
| **Renamed jobs** | So far, a renamed job counts as a new one, and the old one is still checked until someone removes it. Giving the job a fixed key in the code avoids that |
| **Settings in the code and in the UI** | If both set the same thing, which one counts after the next deployment? |
| **Skipped runs** | So far, they're only counted. Should each one show up in the history? |
| **Jobs with several schedules** | So far, Jobplane shows their runs, but doesn't notice when one is missing. How should it check them? The same goes for Quartz jobs that leave out holidays |
| **Runs without an end** | If a Kubernetes Job is deleted while nobody is watching, how does its run end in the history? |
| **Quartz jobs kept in a database** | After a restart, how does the connector tell its own pauses from your team's? |

The full list is in [LLD §17](03-low-level-design.md#17-open-items-for-the-specs). It also has the work that's left: the exact message formats (JSON Schemas) for protocol v1, drafts of the screens, the settings of the Helm charts, and designs for `jobctl` and the Python adapter.

<details>
<summary>Developer detail: how each risk is handled, and where it's specified</summary>

| Risk | Mechanism | Spec |
|---|---|---|
| One connector for every version | Only the scheduler gets a wrapped version of a job (`ScheduledJobProcessor`). A prototype did this with about 30 kinds of jobs on Spring Framework 5.3, 6.2 and 7.0. Next comes a spike with the real ShedLock, Spring Cloud Sleuth and OpenTelemetry Java agent, and one starter artifact on Spring Boot 2.7, 3.x and 4.x: it sees every scheduled run, also on virtual threads, sits inside ShedLock's lock in both modes, and finds the trace ID when a run starts. After that, the CI matrix checks 13 combinations of Spring Boot and Java on each pull request | [ADR-013](../decisions/ADR-013-connector-compatibility-java11.md), [LLD §11.2](03-low-level-design.md#112-spring-boot-starter), [§17](03-low-level-design.md#17-open-items-for-the-specs) |
| Due times and clock changes (daylight saving) | The framework's own next fire time wins: `CronExpression` in Spring, `getNextFireTime()` in Quartz. For the rest, the server uses the same classes itself, and `UnixCronTimes` for five-field expressions. For check-ins and for kinds of jobs the server doesn't know, `RepeatedHourCalculator` expects one run in the hour that comes twice. A prototype raised no false alert for 524 simulated jobs over two years, still without Quartz's class. The tests cover two years in four time zones, also against times generated with robfig/cron, the library Kubernetes uses | [ADR-015](../decisions/ADR-015-each-schedulers-own-code-for-due-times.md), [LLD §10.5](03-low-level-design.md#105-missed-runs), [§15](03-low-level-design.md#15-testing-strategy) |
| Jobs the connector can't see into | Registered with an `untrackedReason` and no capabilities, and left out of the checks for missed runs | [LLD §10.5](03-low-level-design.md#105-missed-runs), [§11.2](03-low-level-design.md#112-spring-boot-starter) |
| Changes undone by GitOps tools | Once an instance has applied a change and then reports other values twice in a row, the UI shows "not converged: reverted by another controller". `spec.suspend` stays out of the CronJob's file, or the tool is told to ignore it | [LLD §9.4](03-low-level-design.md#94-desired-state-convergence), [HLD §13](02-high-level-design.md#13-gitops-interplay) |
| Kubernetes agent | Role bindings per namespace; a `ValidatingAdmissionPolicy` that keeps it from changing what a CronJob runs; the right to create Jobs only in namespaces with run now; read-only mode | [LLD §11.3](03-low-level-design.md#113-kubernetes-agent), [ADR-011](../decisions/ADR-011-control-limited-to-defined-jobs.md) |
| Agent tokens in plaintext | The starter and the Kubernetes agent refuse an `http://` address, unless `jobplane.http.allow-unencrypted=true`; optional TLS on the server's own port; the load balancer refuses plain HTTP under `/connect/v1`; each token limited to one environment | [§6.2](#62-network-flows-and-ports), [LLD §12.2](03-low-level-design.md#122-agent-tokens) |
| Secrets in error messages | `SecretRedactor` in the connector, `RedactionService` on the server | [LLD §12.9](03-low-level-design.md#129-secrets-in-what-jobs-write) |
| Sizes | Load tests on the sizes from §14, with one server copy stopped and with every run failing | [LLD §15](03-low-level-design.md#15-testing-strategy) |

</details>

---

## 16. Developer Quick Reference

> **In short:** This section is for people who work on Jobplane's code. It shows where something new belongs, which patterns to follow, and where to read more about each topic. Most new things fit into a place that's already there, so look here before you add a module or a pattern of your own. Nothing is built yet, so the names of classes may still change.

**Key points**

- **First ask whose data it is.** Every table belongs to one module of the server. Whatever changes that data goes into the same module, such as an endpoint or a background task. Only three busy tables are shared, column by column ([§7.4](#74-ownership-and-shared-hot-tables)).
- **Most new things are one small class.** Rules, alert channels and the ways to find jobs each have a common interface. You add a class and leave the others alone (*Strategy* pattern).
- **Connectors stay simple.** They report what happened and do what they're told. The server decides everything else, so a new rule normally works for every app, without an update there.
- **A new kind of value takes two releases,** for example a new type of alert. The first release only learns to read it, and the next one starts to use it. Otherwise, server copies that still run the old version would fail during an upgrade.
- **The build checks the most important rules.** It fails if modules depend on each other in a circle, if an endpoint doesn't say who may call it, if a change leaves no entry in the audit trail, or if the server no longer understands an older connector ([§12](#12-cicd--provisioning)).

| Part | The question it answers |
|---|---|
| [16.1 Where does X belong?](#161-where-does-x-belong) | I want to add something. Where does it go? |
| [16.2 Patterns you must not reinvent](#162-patterns-you-must-not-reinvent) | This problem isn't new. What's the agreed solution? |
| [16.3 Traceability index](#163-traceability-index) | Where are the details of a topic, and the reasons behind it? |

### 16.1 Where does X belong?

> **In short:** Start with what your change is about. That tells you which of the four parts it goes into. On the server, it's the module that owns the data. Some changes touch several parts: a new control needs the protocol, a connector, the server and a button in the UI.

```mermaid
flowchart LR
    Q["<b>What is<br/>your change<br/>about?</b>"]
    Q --> A["How jobs are<br/>found, watched<br/>or controlled"] --> A2["<b>A connector</b><br/>in the app, or<br/>the Kubernetes<br/>agent"]
    Q --> B["What the server<br/>and connectors<br/>tell each other"] --> B2["<b>The protocol</b><br/>the library that<br/>both sides use"]
    Q --> C["What's stored,<br/>checked or sent<br/>to people"] --> C2["<b>The server</b><br/>the module that<br/>owns the data"]
    Q --> D["What people<br/>see and click"] --> D2["<b>The UI</b><br/>the page in<br/>the browser"]
```

Read it from left to right. What each module of the server owns is in [§4.1](#41-jobplane-server).

| You want to add | Where it goes | What to keep in mind |
|---|---|---|
| **A connector** for another language or platform | A program or library of its own that speaks protocol v1 | The server needs no change, because a connector chooses the names for itself and for its kinds of jobs. But look at check-ins first. If you only want to see the runs, two HTTPS requests for each run are enough, and you need no connector. Otherwise, do what `jobplane-connector-core` does: never hold up a job, keep reports in limited memory, and send them again after an outage |
| **A control,** such as skipping the next run | The protocol, the connectors that can do it, `control`, and a button in the UI | It may only act on jobs that already exist ([ADR-011](../decisions/ADR-011-control-limited-to-defined-jobs.md)). Each connector says whether it can do it (a *capability*), and only those get it |
| **A field** in the connectors' messages | `jobplane-protocol`, and `ingest`, which stores it | Make it optional, because older connectors don't send it. Change its JSON Schema first, because that's the contract, and then the class. A test fails if the two don't match |
| **A rule** that finds a new kind of problem | `detection` | A rule only says what it sees. One service decides whether that's news, so no rule sends an alert itself. A new type of alert takes two releases |
| **A channel for alerts,** such as Microsoft Teams | `notification` | You only write how one message is sent. Retries, the circuit breaker and the encrypted settings are already there. A new type of channel takes two releases |
| **An endpoint** | The module that owns the data. `history` has those that only show jobs and their runs | Say which permission it needs, or the server doesn't start. A list comes in pages, and leaves out what the caller may not see. Every change leaves an entry in the audit trail |
| **A table** | The module that owns it. Its migration goes into the server's one numbered list | Only this module writes to it. If it grows every day, split it by day, so that `maintenance` can drop old days as a whole. More rules are in [§7.8](#78-rules-every-migration-is-reviewed-against) |
| **A background task** | The module whose data it changes. `maintenance` only cleans up across modules | It runs on every server copy, so the copies have to share the work (pattern 2 below). Running it twice must do no harm, and it has to report when it last succeeded |
| **A setting** | The settings class of its module | Its default goes into the class, never into `application.yml`. If every installation needs its own value, there's no default, and the server doesn't start without one |
| **A screen** | `jobplane-ui`, plus an endpoint if one is missing | Show only the buttons that the job's connector supports. The server checks every click again, so the page can't allow anything by itself |

<details>
<summary>Developer detail: where to start in the code, and what else belongs to the change</summary>

| To add | Start from | What else belongs to it | Spec |
|---|---|---|---|
| A connector | In Java, a `JobSource` on top of `jobplane-connector-core`. In another language, the JSON Schemas, and the table of what a connector does with each answer | A name for itself (`connector.type`) and for each kind of job (`sourceType`), such as `PYTHON_APSCHEDULER`. `runsElsewhere`, if its runs go on without it. A bounded buffer, numbered batches, the long-poll loop, fail-open. It refuses `http://` addresses, and removes secrets from logs and error messages before it sends them | [LLD §6](03-low-level-design.md#6-connector-protocol-contract), [§11.1](03-low-level-design.md#111-connector-core), [§12.2](03-low-level-design.md#122-agent-tokens), [§12.9](03-low-level-design.md#129-secrets-in-what-jobs-write) |
| A control | A new `Capability`, then `DesiredStateService` or `CommandService` (pattern 4) | A new command type also has to be allowed in `command.type`, which takes two releases | [LLD §10.8](03-low-level-design.md#108-long-poll-and-listennotify), [§10.9](03-low-level-design.md#109-command-claim-and-expiry), [§16.1](03-low-level-design.md#161-versions) |
| A field | The message's JSON Schema and its class in `jobplane-protocol`, then `EventBatchService` or `DiscoveryReconciler` | Additive only. The next release adds its messages to the test data | [LLD §6](03-low-level-design.md#6-connector-protocol-contract), [§15](03-low-level-design.md#15-testing-strategy) |
| A rule | `TimeDrivenRule` (checked by timers) or `RunSignalRule` (checked with every run report) in `detection.rule`. It publishes only through `FindingTransitionService` | A migration that allows the new `alert.type`, and a row in the list of rules in HLD §7 | [HLD §7](02-high-level-design.md#7-detection-rules), [LLD §4](03-low-level-design.md#4-key-types), [§10.4](03-low-level-design.md#104-evaluator-loop) |
| A channel | `NotificationSender` in `notification.client` | A migration that allows the new `notification_channel.type`. The time limit `notifications.timeout`. For web addresses, `OutboundUrlValidator` and the HTTP client with the address filter (SSRF guard) | [LLD §10.16](03-low-level-design.md#1016-sending-notifications), [§12.6](03-low-level-design.md#126-outbound-calls) |
| An endpoint | `@PreAuthorize` in one of five forms, for example `@access.can('JOB', #id, 'OPERATE')`. A list also needs `CallerAccess.scopeOf(…)` in its query | A row in LLD §7, and one in `EndpointPermissionTest`. `ConfigurationChanged` or an event of its own, in the same transaction as the change. DTOs, never entities. For a `PATCH`, a request class with `Optional` fields instead of a record. The OpenAPI file is generated | [LLD §7](03-low-level-design.md#7-management-api-contract), [§8](03-low-level-design.md#8-error-handling), [§10.13](03-low-level-design.md#1013-audit-trail), [§12.3](03-low-level-design.md#123-authorization) |
| A table | The next Flyway file, such as `V4__….sql` | JPA for what people manage, `JdbcClient` for what changes with every run. For a table split by day, `PartitionMaintenance` and a `retention` setting | [LLD §5](03-low-level-design.md#5-database-schema), [§10.11](03-low-level-design.md#1011-partitions-retention-and-downsampling), [§16.3](03-low-level-design.md#163-updating-the-database), [ADR-010](../decisions/ADR-010-hybrid-persistence-jpa-and-jdbc.md) |
| A background task | `FOR UPDATE SKIP LOCKED` to share rows, `pg_try_advisory_xact_lock` for a task that only one copy may run | A `last_success` metric, with the task's name as a tag. A task that decides whether something is missing waits for 90 s after a start or a database outage | [LLD §10.4](03-low-level-design.md#104-evaluator-loop), [§10.11](03-low-level-design.md#1011-partitions-retention-and-downsampling), [§14](03-low-level-design.md#14-observability) |
| A setting | A `@ConfigurationProperties` record with `@DefaultValue`, checked when the server starts | A row in the list of settings. The Spring Boot starter uses a JavaBean instead of a record, because it also supports Spring Boot 2.7 | [LLD §1](03-low-level-design.md#1-scope-and-conventions), [§13](03-low-level-design.md#13-configuration-properties) |
| A screen | `jobplane-ui` | The whole UI is built into one file, and the browser blocks scripts from anywhere else | [HLD §12](02-high-level-design.md#12-user-interface), [LLD §16.5](03-low-level-design.md#165-the-ui-during-an-upgrade) |

</details>

### 16.2 Patterns you must not reinvent

> **In short:** Ten problems come up again and again in Jobplane, for example two server copies that want to do the same work. Each has one agreed solution. Use it, even if you know another one that would work, so that everyone recognises it.

| | When | Do this | Why |
|---|---|---|---|
| **1** | **Something must be stored only once,** such as a command that arrives twice | Insert it, and let a unique constraint refuse the second one. Never check first and insert afterwards | Between the check and the insert, another server copy could insert the same thing |
| **2** | **Every server copy has the same work to do** | Let each copy take different rows, and skip those that another one has locked (`SKIP LOCKED`). If only one copy may do it, take an advisory lock | No copy is the leader, so nothing has to be handed over when one fails |
| **3** | **One server copy has to wake the others** | Send `pg_notify` in the same transaction as the change. Whoever waits also looks into the database: once more after it has started to wait, and again after a lost connection | The change is stored, but the wake-up isn't, so it can get lost |
| **4** | **Someone wants something from a job** | If it must hold on every instance, such as a pause, store it as a setting (*desired state*). If it must happen once, such as run now, send a *command* | An instance that starts later also gets the setting, but it must not repeat the command ([§8.8](#88-desired-state-versus-one-shot-commands)) |
| **5** | **You change a connector** | Never make a job wait for Jobplane. If something goes wrong in the connector, the job runs as if it weren't there (*fail open*) | Watching a job must never stop it |
| **6** | **You store something that keeps changing or growing** | What changes with every run goes into a small table of its own. What grows every day is split by day, and dropped a day at a time | Small rows are cheap to change. Dropping a whole day is quick, while deleting its rows one by one would keep the database busy |
| **7** | **Something belongs to an environment** | Check the role in that environment. Whoever asks for something from an environment that isn't theirs gets `404`, as if it didn't exist. That goes for people and for connectors | Nobody can find out what other environments contain |
| **8** | **You save something that belongs to a job** | First lock the services, then the instances, then the jobs, each kind in a fixed order ([LLD §10.14](03-low-level-design.md#1014-lock-order-and-deadlocks)) | Otherwise two saves can wait for each other, until PostgreSQL cancels one |
| **9** | **You send something to the outside,** such as a Slack message | Store it first, and send it after the transaction ([LLD §10.16](03-low-level-design.md#1016-sending-notifications)) | A crash can't lose it, and a slow receiver doesn't hold up the database |
| **10** | **You change what two versions share:** tables, status values or stored events | Add first, and remove one release later ([LLD §16.2](03-low-level-design.md#162-what-two-versions-share)). The APIs, the protocol and the settings lose nothing before the next major version ([LLD §16.1](03-low-level-design.md#161-versions)) | During an upgrade, old and new server copies run side by side, and you may want to go back |

### 16.3 Traceability index

> **In short:** This document explains how the system is built and run. What it does is in the high-level design (HLD), the exact details are in the low-level design (LLD), and the reasons are in the decision records (ADR). The table shows where each topic continues.

| Topic | This document | HLD | LLD | ADR |
|---|---|---|---|---|
| **The big picture:** what Jobplane is, and what it consists of | [§1](#1-introduction), [§2](#2-system-context-c4-level-1), [§3](#3-container-architecture-c4-level-2) | [§1](02-high-level-design.md#1-scope), [§2](02-high-level-design.md#2-domain-model) | [§1](03-low-level-design.md#1-scope-and-conventions), [§2](03-low-level-design.md#2-maven-modules-and-dependencies) | [001](../decisions/ADR-001-control-plane-not-scheduler.md), [002](../decisions/ADR-002-postgresql-only-infrastructure.md), [003](../decisions/ADR-003-modular-monolith-server.md), [009](../decisions/ADR-009-single-tenant-per-install.md) |
| **Inside the server and the connectors** | [§4](#4-component-architecture-c4-level-3) | [§3](02-high-level-design.md#3-server-modules), [§12](02-high-level-design.md#12-user-interface) | [§3](03-low-level-design.md#3-server-package-structure), [§4](03-low-level-design.md#4-key-types), [§11](03-low-level-design.md#11-connector-internals) | [003](../decisions/ADR-003-modular-monolith-server.md), [004](../decisions/ADR-004-thin-connectors-server-side-sampling.md), [010](../decisions/ADR-010-hybrid-persistence-jpa-and-jdbc.md), [013](../decisions/ADR-013-connector-compatibility-java11.md) |
| **How problems are found** | [§4.1](#41-jobplane-server), [§8.9](#89-detection-timing-when-is-a-run-missed) | [§7](02-high-level-design.md#7-detection-rules) | [§10.3](03-low-level-design.md#103-double-runs) to [§10.7](03-low-level-design.md#107-agent-liveness-and-silent-services) | [012](../decisions/ADR-012-detect-double-runs-app-owns-locking.md), [015](../decisions/ADR-015-each-schedulers-own-code-for-due-times.md) |
| **How the parts talk:** reports, pause, run now | [§8](#8-runtime-integration-architecture) | [§4](02-high-level-design.md#4-connector-protocol), [§5](02-high-level-design.md#5-management-api), [§6](02-high-level-design.md#6-key-flows), [§9](02-high-level-design.md#9-control-semantics-and-delivery-guarantees) | [§6](03-low-level-design.md#6-connector-protocol-contract) to [§10](03-low-level-design.md#10-algorithms) | [005](../decisions/ADR-005-desired-state-and-one-shot-commands.md), [006](../decisions/ADR-006-long-poll-with-postgres-notify.md) |
| **Installing and running it** | [§5](#5-deployment-architecture) | [§11](02-high-level-design.md#11-non-functional-requirements-and-capacity), [§13](02-high-level-design.md#13-gitops-interplay) | [§13](03-low-level-design.md#13-configuration-properties) | [002](../decisions/ADR-002-postgresql-only-infrastructure.md) |
| **Security:** network, sign-in, roles, secrets | [§6](#6-network--security-architecture), [§13](#13-security--compliance-summary) | [§10](02-high-level-design.md#10-access-model) | [§10.13](03-low-level-design.md#1013-audit-trail), [§12](03-low-level-design.md#12-security-implementation) | [008](../decisions/ADR-008-authentication-bff-and-agent-tokens.md), [009](../decisions/ADR-009-single-tenant-per-install.md), [011](../decisions/ADR-011-control-limited-to-defined-jobs.md) |
| **Data:** what's stored, and for how long | [§7](#7-data-architecture) | [§2.3](02-high-level-design.md#23-entities), [§8](02-high-level-design.md#8-run-storage-and-sampling) | [§5](03-low-level-design.md#5-database-schema), [§10.11](03-low-level-design.md#1011-partitions-retention-and-downsampling), [§16.3](03-low-level-design.md#163-updating-the-database) | [002](../decisions/ADR-002-postgresql-only-infrastructure.md), [004](../decisions/ADR-004-thin-connectors-server-side-sampling.md), [009](../decisions/ADR-009-single-tenant-per-install.md), [010](../decisions/ADR-010-hybrid-persistence-jpa-and-jdbc.md) |
| **Speed and size** | [§9](#9-scalability--performance), [§14](#14-capacity--sizing-assumptions) | [§8](02-high-level-design.md#8-run-storage-and-sampling), [§11](02-high-level-design.md#11-non-functional-requirements-and-capacity) | [§10.1](03-low-level-design.md#101-event-batch-ingest), [§10.2](03-low-level-design.md#102-sampling-decision), [§10.14](03-low-level-design.md#1014-lock-order-and-deadlocks), [§10.15](03-low-level-design.md#1015-database-time-limits), [§15](03-low-level-design.md#15-testing-strategy) | [002](../decisions/ADR-002-postgresql-only-infrastructure.md), [003](../decisions/ADR-003-modular-monolith-server.md), [004](../decisions/ADR-004-thin-connectors-server-side-sampling.md), [006](../decisions/ADR-006-long-poll-with-postgres-notify.md) |
| **When something fails** | [§10](#10-availability--resilience) | [§6.7](02-high-level-design.md#67-an-instance-crashes-mid-run), [§9](02-high-level-design.md#9-control-semantics-and-delivery-guarantees) | [§10.12](03-low-level-design.md#1012-registering-again-outages-and-restores), [§10.15](03-low-level-design.md#1015-database-time-limits) to [§10.17](03-low-level-design.md#1017-internal-events-that-arent-handled), [§12.7](03-low-level-design.md#127-when-the-identity-provider-is-down) | [005](../decisions/ADR-005-desired-state-and-one-shot-commands.md) |
| **Watching Jobplane itself** | [§11](#11-observability) | — | [§14](03-low-level-design.md#14-observability) | — |
| **Building, releasing and upgrading it** | [§12](#12-cicd--provisioning), [§17](#17-appendix-technology-inventory) | — | [§2](03-low-level-design.md#2-maven-modules-and-dependencies), [§15](03-low-level-design.md#15-testing-strategy), [§16](03-low-level-design.md#16-releases-and-upgrades) | [013](../decisions/ADR-013-connector-compatibility-java11.md), [014](../decisions/ADR-014-one-version-number-and-compatibility.md) |
| **Risks, and what's still open** | [§15](#15-risks--assumptions) | [§14](02-high-level-design.md#14-deferred-to-later-releases) | [§17](03-low-level-design.md#17-open-items-for-the-specs) | [001](../decisions/ADR-001-control-plane-not-scheduler.md), [013](../decisions/ADR-013-connector-compatibility-java11.md) |

ADR-007 isn't in the table, because ADR-013 has replaced it. Words you don't know are in the [glossary](#18-appendix-glossary).

---

## 17. Appendix: Technology Inventory

> **In short:** This section lists what Jobplane is built with, and which versions you need. The server and the Kubernetes agent are Java 25 programs on Spring Boot 4.2, and all data is in PostgreSQL. The connector inside your apps needs only Java 11, and brings no libraries that could clash with yours. If you only want to run Jobplane, two tables are enough: *The versions that matter* and *What you bring yourself*.

**Key points**

- **There's little to bring.** You mainly need PostgreSQL, an identity provider and a load balancer. Java and all the libraries are inside the images.
- **New Java for Jobplane, old Java for your apps.** The server uses Java 25. The starter also works in apps that still run on Java 11 ([ADR-013](../decisions/ADR-013-connector-compatibility-java11.md)).
- **One database instead of several systems.** There's no message broker, cache or lock service, because PostgreSQL does their work too ([ADR-002](../decisions/ADR-002-postgresql-only-infrastructure.md)).
- **Plan one upgrade a year.** Spring Boot sets the pace, because each version gets free updates for only about 13 months.
- **Everything in the images is open source,** so you need no paid license for Jobplane.

**The versions that matter**

| What | Version | Where it counts | Free updates |
|---|---|---|---|
| **Java** | 25 | Inside both images, so there's nothing to install | Until at least 2031 |
| **Spring Boot** | 4.2 | Inside both images | Until the end of 2027 |
| **PostgreSQL** | 16 or newer | Your database | Version 16 until November 2028 |
| **Kubernetes** | 1.30 or newer | Only clusters with the Kubernetes agent | 1.30 gets none any more, so a newer one is better |
| **Browser** | Chrome 111, Edge 111, Firefox 114, Safari 16.4, or newer | Whoever opens the UI | Most browsers update themselves |
| **Java in your apps** | 11 or newer | Only apps with the starter | Depends on the vendor of your Java |
| **Spring Boot in your apps** | 2.7 to 4 | Only apps with the starter | From 2027 on, only 4.1 and 4.2 get them. The starter works with older ones all the same |

The dates are as of December 2026. The other tables name a version only where it matters. The exact ones will be in the build files, and Spring Boot chooses most of them, so that they fit together.

**What the server is built with**

| For | Technology | What it does in Jobplane |
|---|---|---|
| **The program itself** | Java 25, Spring Boot 4.2 | One application with the UI, both APIs and all the logic |
| **Separate modules** | Spring Modulith 2.2 | Makes the build fail if a module uses the insides of another one. It also stores internal events, so a crash can't lose them |
| **Storing data** | PostgreSQL 16 or newer, with Spring Data JPA and `JdbcClient` | Keeps everything, and lets the server copies share work and wake each other |
| **Changing the tables** | Flyway | Updates the database when a new version starts |
| **Signing in** | Spring Security 7.2, Spring Session JDBC | Checks people (OIDC), scripts (JWT) and connectors (agent tokens). The sessions are in the database, so every server copy knows them |
| **Due times** | The cron classes of Spring and Quartz, and a small one of our own for CronJobs and scripts | Work out when a job should run, unless its connector has said so. They also check a new schedule that someone enters ([ADR-015](../decisions/ADR-015-each-schedulers-own-code-for-due-times.md)) |
| **Failed calls, and too many calls** | Resilience4j | Tries again (retry), leaves a dead alert channel alone for a while (circuit breaker), and limits how much a connector can send (rate limit) |
| **Sending alerts** | Apache HttpClient, Spring Mail | Calls webhooks, such as Slack's, and refuses internal addresses unless you've allowed them. Sends email |
| **Watching Jobplane itself** | Micrometer, OpenTelemetry, Spring Boot Actuator, structured logs | Metrics, traces, health checks and logs ([§11](#11-observability)) |
| **Describing the APIs** | springdoc-openapi | Writes the OpenAPI files for both APIs |
| **Less code to write** | Lombok, MapStruct, Java records | Objects that nobody can change by accident, and the code that copies data between them |

**What the UI is built with**

| For | Technology | What it does in Jobplane |
|---|---|---|
| **The screens** | React, TypeScript, and Recharts for the charts | Everything people see |
| **Loading data** | TanStack Query | Gets the data from the management API, and keeps it up to date |
| **Building it** | Vite, with `vite-plugin-singlefile` | Puts the whole UI into one file, which becomes part of the server's image ([§12](#12-cicd--provisioning)). Also collects the license texts of all packages in it, for the *About* page |

**What the connectors are built with**

| Connector | Technology | Why |
|---|---|---|
| **Spring Boot starter** | Java 11, Java's own HTTP client, and a renamed copy of Gson's JSON reader and writer | Nothing in it can clash with your app's libraries. If the app has Quartz, ShedLock, Logback, Micrometer or OpenTelemetry, the starter works with them |
| **Kubernetes agent** | Java 25, Spring Boot 4.2, and fabric8's Kubernetes client | fabric8 tells the agent at once when a CronJob changes, makes sure that only one copy is active, and carries out a pause or a run now |
| **Check-ins** | Nothing of ours | Any script that can send an HTTPS request will do, for example with `curl` |

**What you bring yourself**

| You need | For example |
|---|---|
| **A way in,** with HTTPS and a web firewall | On AWS, an ALB with AWS WAF. In your own cluster, Traefik or F5's NGINX Ingress Controller. Don't use the community's `ingress-nginx`, because it has had no security fixes since March 2026 |
| **A safe place for passwords and keys** | AWS Secrets Manager with KMS, or Vault |
| **An identity provider** | Okta, Entra ID, Keycloak, or any other one that speaks OIDC |
| **Monitoring,** if you want alerts about Jobplane itself | Prometheus for the metrics, and a viewer for traces, such as Tempo |

The matching products for Google Cloud and Azure are in [§5.4](#54-provider-mapping).

<details>
<summary>Developer detail: the tools for building, testing and publishing</summary>

| For | Technology |
|---|---|
| Building | Maven, with `frontend-maven-plugin` for the UI. GitHub Actions runs every build |
| Clean code | Spotless for the formatting, and JSpecify's annotations for what may be `null`. The connector libraries use Lombok's `@Value` classes, because Java 11 has no records |
| Unit and integration tests | JUnit 6, Mockito, AssertJ, Awaitility and a real PostgreSQL. The connector libraries stay on JUnit 5, because their tests also run on Java 11. JaCoCo measures the coverage |
| Tests of the Kubernetes agent | fabric8's mock server, and every night `kind`, a small real cluster |
| Tests of the whole system | Docker Compose, with Keycloak for the sign-in. Playwright clicks through the UI in three browsers, and Gatling makes the load |
| Messages of the connectors | JSON Schemas, written by hand. networknt's `json-schema-validator` checks every message against them |
| Known vulnerabilities | Grype for all libraries and both images, OWASP Dependency-Check as a second opinion on the Java libraries, and GitHub's own alerts |
| The lists of libraries in a release (SBOM) | CycloneDX's Maven plugin for the server and the agent, and `npm sbom` for the UI |
| Images and charts | Spring Boot's buildpacks and Helm. Both are published in GitHub's container registry |
| Java libraries | Maven Central, signed with the project's GPG key |
| Proof of where a release comes from | GitHub's artifact attestations and immutable releases |

What each check prevents is in [§12](#12-cicd--provisioning). Which module uses which library, and why, is in [LLD §2](03-low-level-design.md#2-maven-modules-and-dependencies).

</details>

---

## 18. Appendix: Glossary

> **In short:** This section explains the words that this document uses. A picture first shows how the main ones fit together, with one job as the example. Then come words that are easy to mix up, such as *instance* and *server copy*, and the rest of Jobplane's own words. General technical terms, such as JWT or circuit breaker, are at the end.

**Key points**

- **A job is the plan, a run is one time that it happens.** Nearly everything that Jobplane checks, shows and stores is about one of these two.
- **Instances are yours, server copies are Jobplane's.** An instance is a running copy of your app with the starter, or of the Kubernetes agent in your cluster. A server copy is a running copy of Jobplane's own server.
- **Here, "agent" means the Kubernetes agent.** The high-level design (HLD) and the low-level design (LLD) call every instance an agent.
- **Kubernetes uses some of the same words for other things,** above all *job* and *service*.
- **This document uses plain words, the API and the database use exact names.** A missed run, for example, is `MISSED_RUN` there. The expandable block below lists these names.

**How the main words fit together**

```mermaid
flowchart TB
    subgraph WHAT["What there is, and what happens"]
        direction LR
        ENV["<b>Environment</b><br/>prod"] --> SVC["<b>Service</b><br/>billing-api"]
        SVC --> INS["<b>Instance</b><br/>one of its<br/>three pods"]
        SVC --> JOB["<b>Job</b><br/>closeDay,<br/>daily at 02:00"]
        INS -->|"does it"| RUN["<b>Run</b><br/>the one from<br/>today, 02:00"]
        JOB -->|"is due"| RUN
    end
    subgraph TOLD["What people hear about it"]
        direction LR
        FND["<b>Finding</b><br/>this run<br/>has failed"] --> ALT["<b>Alert</b><br/>open until<br/>a run works"]
        ALT -->|"a route<br/>decides"| CHN["<b>Channel</b><br/>the team's<br/>Slack"]
    end
    WHAT -->|"a rule notices"| TOLD
```

Read the upper row left to right, then the lower one.

| Word | What it means | In the example |
|---|---|---|
| **Environment** | A deployment stage, such as `dev` or `prod`. An agent token works in one environment only, and a role can be given for just one | `prod` |
| **Service** | One of your apps, in one environment | `billing-api` |
| **Connector** | What links Jobplane to your jobs: the Spring Boot starter in an app, the Kubernetes agent in a cluster, or check-ins from scripts. The command-line tool `jobctl` follows in the next release | The starter in `billing-api` |
| **Instance** | One running copy of a connector, such as one pod of an app with the starter. It has its own ID, and it says where it runs, for example on which machine and in which pod (*OpenTelemetry attributes*) | One of the three pods |
| **Job** | Work that's done again and again, usually on a schedule. Your own scheduler starts it, and Jobplane watches | `closeDay`, daily at 02:00 |
| **Job key** | The name of a job inside its service. Every instance uses the same one, so three pods still show up as one job. A CronJob's key looks like `billing/ledger-export` | `com.example.billing.InvoiceJob#closeDay` |
| **Run** | One time that a job is done, with the instance that did it, a status and, if it didn't succeed, an end reason | The one from today, 02:00 |
| **Finding** | A problem that one of Jobplane's rules has noticed | This run has failed |
| **Alert** | What people see of a finding. It's open until the problem is over, and someone can acknowledge it in between. An alert can also be about a whole service that has gone silent | Open until a run works |
| **Channel** | Where messages about alerts go: Slack, Discord, email or a webhook | The team's Slack |
| **Route** | Which alerts go to which channel, by environment, service and severity | Critical alerts of `billing-api` |

**Words that are easy to mix up**

| Words | The difference | More |
|---|---|---|
| **Job** here and in Kubernetes | In Kubernetes, the plan is a *CronJob*, and each time it starts, it creates a *Job*. For Jobplane, the CronJob is the job, and each of those Jobs is a run | [§4.3](#43-kubernetes-agent) |
| **Service** here and in Kubernetes | Here it's one of your apps. In Kubernetes, a *Service* is the address of a group of pods | [§5.2](#52-what-the-helm-charts-install) |
| **Instance** and **server copy** | An instance is a running copy of a connector. A server copy is a running copy of Jobplane's server. The HLD and the LLD call that a *replica* | [§3](#3-container-architecture-c4-level-2) |
| **Agent** here and in the HLD and LLD | Here it's the Kubernetes agent. There it's any instance, also one with the starter | [§4.3](#43-kubernetes-agent), [HLD §2.1](02-high-level-design.md#21-concepts) |
| **Agent token** and **JWT** | An agent token comes from Jobplane and works in one environment only. Connectors use it, and so do scripts that report their own runs. A JWT comes from your identity provider. Scripts that manage Jobplane use it, for example in a CI pipeline | [§6.5](#65-credential-planes) |
| **Setting** and **command** | A setting, such as a pause or another schedule, holds on every instance until someone changes it (*desired state*). A command, such as run now, is done once, by exactly one instance | [§8.8](#88-desired-state-versus-one-shot-commands) |
| **Failed**, **interrupted** and **lost** | *Failed:* the job went wrong, or Kubernetes stopped it, for example because it used too much memory. *Interrupted:* the job was fine, but its app shut down or someone cancelled the run. *Lost:* nobody reported how the run ended, for example because the app crashed | [§8.7](#87-state-machines) |
| **Missed** and **skipped** | *Missed:* a run was due, but nothing started. *Skipped:* the connector says that it left a run out, for example because the job is paused | [§8.9](#89-detection-timing-when-is-a-run-missed) |
| **Silent** and **gone** | *Silent:* an instance hasn't been in contact for 90 seconds, but may come back. *Gone:* it has signed off, or was silent for 24 hours | [§8.7](#87-state-machines) |
| **Zone** in §5 and in §6 | In §5 it's an *availability zone*: one of several separate data centres in the same region. In §6 it's a *trust zone*: a part of the network with its own rules | [§5.1](#51-topology-aws-reference), [§6.1](#61-trust-zones) |
| **Container** and **container image** | In §3, a container is any part of Jobplane that runs on its own, such as the server or the database. A container image is the package from which Kubernetes or Docker starts a program | [§3](#3-container-architecture-c4-level-2), [§12](#12-cicd--provisioning) |

**Words about problems**

| Word | What it means | More |
|---|---|---|
| **Grace** | The extra time that a run gets after its expected start. If nothing has started by then, the run counts as missed | [§8.9](#89-detection-timing-when-is-a-run-missed) |
| **Overrun** | A run that's still going after the job's maximum duration | [§4.1](#41-jobplane-server) |
| **Double run** | Two instances have started a job for the same scheduled time, although it should run only once | [HLD §7.1](02-high-level-design.md#71-double-runs) |
| **Double-run risk** | Several instances have a job that should run only once, and nothing keeps them from all starting it | [HLD §7.1](02-high-level-design.md#71-double-runs) |
| **Concurrency** | Whether a job should run once each time, or may run on every instance. Once is the default | [HLD §2.1](02-high-level-design.md#21-concepts) |
| **Single-run guard** | What keeps a job from running on two instances at once: ShedLock, clustered Quartz, the CronJob controller of Kubernetes, or a guard that the team declares | [HLD §7.1](02-high-level-design.md#71-double-runs) |
| **Work group** | Jobs in different services that do the same work. They share a *work key*, and are checked for double runs as if they were one job | [HLD §2.2](02-high-level-design.md#22-job-identity) |
| **Stale job** | A job that no instance has had for 24 hours. It's still checked for missed runs until someone removes it | [§8.7](#87-state-machines) |
| **End reason** | Why a run didn't succeed, for example an error in the job, or an instance that went silent | [LLD §9.1](03-low-level-design.md#91-run) |

**The rest of Jobplane's own words**

| Word | What it means | More |
|---|---|---|
| **Audit trail** | The record of who changed what in Jobplane, and when | [LLD §10.13](03-low-level-design.md#1013-audit-trail) |
| **Capability** | What a connector can do to a job: pause it, run it now, run it now on a chosen instance, change its schedule, or cancel a run. The UI offers only what's possible | [HLD §2.1](02-high-level-design.md#21-concepts) |
| **Check-in** | A simple web request with which a script reports its own run. It needs no connector library | [§4.4](#44-shared-and-edge-components) |
| **Frequency class** | Whether a job runs more than once a minute. If it does, Jobplane stores totals and only a few of its runs. If not, it stores every run | [§7.3](#73-data-lifecycle) |
| **Internal event** | A message from one module of the server to others, such as "an alert was opened". It's saved in the database, so a crash can't lose it | [§8.3](#83-internal-domain-events) |
| **Log excerpt** | The first and the last lines that a run has logged, up to 64 KB. By default, only failed runs have one | [§4.2](#42-in-app-connector) |
| **Long-poll** | A request that a connector keeps open for up to 30 seconds, until the server has something for it. So a pause arrives quickly, although the server never calls a connector | [§8.1](#81-connector-lifecycle) |
| **Module** | A part of the server with one task, such as `detection`. The build fails if a module uses the insides of another one | [§4.1](#41-jobplane-server) |
| **Role** | What someone may do: look, control jobs, read the audit trail, or everything. It's given for one environment or for all of them | [§6.6](#66-authorization) |
| **Totals** | How many runs a job had in a minute or an hour, how many went wrong, and how long they took. The charts come from them | [§7.3](#73-data-lifecycle) |

<details>
<summary>Developer detail: the exact names in the API and the database</summary>

| In plain words | Exact names |
|---|---|
| The problem that an alert is about | `MISSED_RUN`, `FAILED_RUN`, `OVERRUN`, `DUPLICATE_RUN` (double run), `DUPLICATE_RISK` (double-run risk), `GUARD_MISCONFIGURED` (lock settings that can't prevent double runs), `SERVICE_SILENT` |
| How serious it is (severity) | `CRITICAL`, `WARNING`, `INFO` |
| End reason of a failed run | `EXCEPTION`, `EXIT_CODE`, `OOM_KILLED`, `EVICTED`, `DEADLINE_EXCEEDED`, `BACKOFF_LIMIT` |
| End reason of an interrupted run | `SHUTDOWN`, `CANCELLED` |
| End reason of a lost run | `INSTANCE_SILENT`, `NO_REPORT` |
| Capability | `PAUSE`, `TRIGGER` (run now), `TARGETED_TRIGGER` (run now on a chosen instance), `RESCHEDULE`, `CANCEL` |
| Command | `TRIGGER` (run now), `CANCEL_RUN` |
| Concurrency | `SINGLE_EXPECTED` (once each time, across all instances), `ALLOWED` (every instance may run it) |
| Frequency class | `HIGH` (more than once a minute), `NORMAL` |
| What an agent token allows | `INGEST` (report), `CONTROL` (take instructions) |
| Role | `VIEWER`, `OPERATOR`, `AUDITOR`, `ADMIN` ([§6.6](#66-authorization)) |

The statuses of runs, commands, alerts, instances and jobs are in [§8.7](#87-state-machines).

</details>

**General technical terms**

| Term | What it means | Where you meet it in Jobplane |
|---|---|---|
| **Admission policy** | A rule in Kubernetes that checks a change before it's saved | It limits what Jobplane's own agent may change. It doesn't apply to anyone else ([§6.3](#63-kubernetes-network-policies-and-permissions)) |
| **ADR** (architecture decision record) | A short document about one decision: what was chosen, and why | They're in the [`decisions`](../decisions/) folder |
| **Artifact attestation** | A signed record from GitHub that says which workflow built a file, and from which commit | The images and Helm charts of every release have one ([§12](#12-cicd--provisioning)) |
| **Audience** (`aud`) | The name inside a JWT that says which app it was made for | Jobplane takes only tokens made for Jobplane ([§6.5](#65-credential-planes)) |
| **C4** | A way to describe a system in levels, from the outside in: context, containers, components, code | [§2](#2-system-context-c4-level-1), [§3](#3-container-architecture-c4-level-2) and [§4](#4-component-architecture-c4-level-3) are the first three levels |
| **Circuit breaker** | After too many failures, a call isn't even tried for a while | Each alert channel has one, so a dead channel doesn't hold up the others ([§8.4](#84-external-integrations)) |
| **CSRF header** | A value that only the app's own page can add to a request. It proves that the request doesn't come from another website | The web UI sends it with every change ([§8.6](#86-sign-in-and-every-ui-request)) |
| **Fail open** | If a helper breaks, the main thing goes on without it | If Jobplane is down, your jobs still run ([§4.2](#42-in-app-connector)) |
| **Fire** | What a scheduler does when it starts a job at its time | The *next fire time* is when a job is due next ([§4.2](#42-in-app-connector)) |
| **GitOps tool** | A program that keeps a cluster the way its files in Git say, such as Argo CD or Flux | It can undo a pause, unless the file leaves that setting out ([§5.6](#56-operational-notes)) |
| **Helm chart** | A package that installs a program on Kubernetes | There's one for the server and one for the Kubernetes agent ([§5.2](#52-what-the-helm-charts-install)) |
| **Identity provider** | The service where the people of your company sign in, such as Okta, Entra ID or Keycloak | People sign in to Jobplane there too ([§6.5](#65-credential-planes)) |
| **JWT** (JSON Web Token) | A signed token that says who's calling, and until when it's valid | Scripts use one to manage Jobplane ([§6.5](#65-credential-planes)) |
| **`LISTEN/NOTIFY`, `SKIP LOCKED`, advisory lock** | Three features of PostgreSQL. With the first, one program wakes up others. With the other two, they share work without getting in each other's way | They let the server copies work together without another system ([§4.1](#41-jobplane-server)) |
| **Migration** | A numbered file that changes the tables of a database | A new version of the server runs the new ones when it starts ([§12](#12-cicd--provisioning)) |
| **Namespace** | A part of a Kubernetes cluster with its own permissions | The Kubernetes agent can only touch the ones you list ([§5.2](#52-what-the-helm-charts-install)) |
| **OIDC** (OpenID Connect) | The standard way to let people sign in through an identity provider | How people get into the web UI ([§8.6](#86-sign-in-and-every-ui-request)) |
| **Partition** | One piece of a big table, such as one day. Deleting a whole piece is fast | Runs, logs, totals and the audit trail are stored that way ([§7.3](#73-data-lifecycle)) |
| **SBOM** (software bill of materials) | The list of all libraries in a program | Every release comes with one each for the server, the UI and the Kubernetes agent ([§12](#12-cicd--provisioning)) |
| **SSRF guard** | SSRF is an attack that makes a server call addresses inside your network. The guard stops that | Webhooks can't call internal addresses unless you allow it ([§6.4](#64-controls-by-layer)) |
| **Standby** | A second copy that takes over when the first one fails | In production, the database has one. The Kubernetes agent can have one too ([§5.1](#51-topology-aws-reference)) |
| **Trace ID** | An ID that a request keeps on its way through all the parts | You find it in error messages, log lines and traces ([§11](#11-observability)) |
| **Web firewall** (WAF) | A filter in front of a server that turns away known kinds of attacks | It belongs to the load balancer ([§6.4](#64-controls-by-layer)) |

---

**Related documents:**

- [Idea one-pager](../job-control-plane.md): problem, gap, scope, "not doing" list
- [High-level design](02-high-level-design.md): domain model, modules, flows, rules, guarantees, capacity
- [Low-level design](03-low-level-design.md): schema, API contracts, state machines, algorithms, configuration, tests, releases and upgrades
- [Decisions](../decisions/): ADR-001 to ADR-015
