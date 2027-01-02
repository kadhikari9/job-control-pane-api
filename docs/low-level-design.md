# Jobplane: low-level design

_Status: draft for review · 2026-12-17_

Companion documents: [system architecture](system-architecture.md) · [high-level design](architecture.md) · [decisions](adr/)

## 1. Scope and conventions

This document specifies packages, key types, the database schema, API contracts, state machines, algorithms, connector internals, security, configuration, observability, tests, and how releases and upgrades work. It is the input for the implementation specs.

Conventions that apply everywhere:

- **Packages by responsibility** inside each module: `controller`, `service`, `repository`, `entity`, `dto` (`request`, `response`), `mapper`, `config`, `exception`, `event`, `client`.
- **Immutability:** in the server, DTOs, events and value types are Java records. Only the request classes of a `PATCH` aren't ([§7](#7-management-api-contract)). The connector modules compile for Java 11, which has no records, so their value types are immutable Lombok `@Value` classes with `@Builder` ([ADR-013](adr/ADR-013-connector-compatibility-java11.md)). Entities use Lombok `@Getter` and explicit setters only where state changes. No `@Data` on entities.
- **Nullness:** JSpecify annotations (`@Nullable`, `@NullMarked` per package). Public methods return `Optional` instead of `null`, and never return `null` collections.
- **Schema changes** only through Flyway migrations, by the rules in [§16.3](#163-updating-the-database).
- **Configuration** binds to validated `@ConfigurationProperties` records in the server. Environment-specific values are required and have no fallback. Tuning knobs have documented defaults in the records (`@DefaultValue`), never `${VAR:default}` in `application.yml` ([§13](#13-configuration-properties)). The starter is the exception: Bean Validation moved from `javax` to `jakarta` between Spring Boot 2 and 3, so it binds a JavaBean and validates it in code at startup, still failing fast.
- **Logging** through SLF4J with parameterized messages. Never log tokens, channel settings, or what a job has written (log lines, error messages).
- **Design patterns are named** in Javadoc where used: Strategy (rules, schedule calculators, cron dialects, notification senders, job sources), Factory (schedule calculators, sender registry), Observer (domain events and their listeners), Decorator (`RepeatedHourCalculator`).

## 2. Maven modules and dependencies

The Maven modules are in `backend/`, and the UI is in `frontend/`.

| Module | Java | Depends on | Notes |
|---|---|---|---|
| `jobplane-protocol` | 11 | Nothing at runtime (Lombok at compile time) | Protocol value classes, enums, `Uuid7`, the patterns that find secrets in texts (`SecretPatterns`). The classes match the contract in `contracts/openapi/connector-api.yaml` ([§6](#6-connector-protocol-contract)) |
| `jobplane-connector-core` | 11 | `jobplane-protocol` | JDK `HttpClient`, buffering, control loop, redaction, vendored Gson streaming JSON (relocated, Apache 2.0 notice). No third-party runtime dependency. Micrometer only at compile time, for the metrics of apps that have it |
| `jobplane-spring-boot-starter` | 11 | `connector-core`; provided by the app: Spring Boot 2.7, 3.x or 4.x; optional: Quartz, Logback, ShedLock, Micrometer, OpenTelemetry API (detected by class name) | Uses only Spring APIs that are the same in Spring Framework 5.3 to 7, and no `javax.*` or `jakarta.*` API. Needs no AspectJ, only `spring-aop`, which every Spring app has. Picks integrations with `@ConditionalOnClass` |
| `jobplane-server` | 25 | `jobplane-protocol`, Spring Boot 4.2, Spring Modulith, Spring Security, Spring Session JDBC, Spring Data JPA, Flyway, PostgreSQL driver, Quartz, Resilience4j, Apache HttpClient, Micrometer, OpenTelemetry, Spring Mail, Lombok, MapStruct | From Quartz, the server uses only the class `CronExpression` ([§10.5](#105-missed-runs)), and never starts a scheduler. Apache HttpClient is only for sending to webhooks ([§12.6](#126-outbound-calls)) |
| The UI (`frontend/`) | — | React, TanStack Query, Recharts; built with Vite | Not a Maven module. `frontend-maven-plugin` builds it into one HTML file, plus a file with the license texts of its packages. Both become part of `jobplane-server` ([§16.5](#165-the-ui-during-an-upgrade)). `build.target` names the oldest browsers it has to work in ([HLD §12](architecture.md#12-user-interface)), so an update of Vite can't change them unnoticed |
| `jobplane-agent-kubernetes` | 25 | `connector-core`, Spring Boot 4.2, fabric8 kubernetes-client | |

Test-only: JUnit, Mockito, AssertJ, Awaitility, fabric8 mock server, json-schema-validator (networknt), springdoc-openapi (it reads the endpoints from the code, to compare them with the contract), Gatling (Java DSL), Playwright.

**Versions:** the server and the Kubernetes agent run on Spring Boot 4.2.x, with Spring Framework 7.1, Spring Security 7.2, Spring Modulith 2.2 and, in tests, springdoc-openapi 3.3. Spring Boot 4.2 gets free updates until the end of 2027. Every version gets them for about 13 months, so plan one upgrade a year. Four things to know:

- **Two versions of JUnit.** The server and the agent use JUnit 6, which comes with Spring Boot 4. The connector modules stay on JUnit 5, because their tests also run on Java 11, and JUnit 6 needs Java 17. The annotations are the same.
- **No library for property-based tests.** The usual one, jqwik, has no version for JUnit 6, and its author asks people not to use it with AI coding tools. JUnit's own `@ParameterizedTest` is enough ([§15](#15-testing-strategy)).
- **Resilience4j without its Spring Boot module,** which stops at Spring Boot 3. The server creates the retry, the rate limiters and the circuit breakers itself, as beans.
- **Container images** are built with Spring Boot's buildpacks. The build sets two things:
  - `BP_SPRING_CLOUD_BINDINGS_DISABLED=true`, because some builders add a library that keeps Spring Boot 4.2 from starting.
  - `BPE_DEFAULT_BPL_JVM_THREAD_COUNT=50`, to leave more memory for the heap. When a container starts, the image divides its memory among code, threads and the heap, and by default it sets aside 1 MB for each of 250 threads. 50 are enough, because requests run on virtual threads (`spring.threads.virtual.enabled: true`). Of the server's 1 GiB, about 570 MB are then left for the heap instead of 370.

## 3. Server package structure

```text
io.jobplane.server
├── JobplaneServerApplication
├── shared         config (DatabaseLimits, SkippedVersionCheck), exception (ProblemDetail advice),
│                  web (pagination, ETag, UiController, UiPage, VersionHeaderInterceptor),
│                  time (Clock), schedule (ScheduleCalculator, CronScheduleCalculator, IntervalScheduleCalculator,
│                  RepeatedHourCalculator, ScheduleCalculatorFactory, CronTimes, SpringCronTimes, QuartzCronTimes, UnixCronTimes),
│                  id (Uuid7), observability, event (ConfigurationChanged), repository (JobLocks)
├── access         api (CallerAccess, Permission), config (SecurityConfig), controller, service (RoleBindingService, SignOutService),
│                  client (IdentityProviderClient), repository, entity, dto, mapper, event,
│                  security (AgentTokenAuthenticationFilter, AgentPrincipal, AgentTokenCodec, SessionMaxAgeFilter, CallerSubjects,
│                  SignInFailureHandler, JobplanePermissionEvaluator, EndpointPermissionCheck)
├── catalog        controller, service (CatalogService, DiscoveryReconciler), repository, entity, dto, mapper, event
├── ingest         controller (Registration, EventBatch, CheckIn, RunLog), service (EventBatchService, CheckInService,
│                  RunEndService, SamplingPolicy, RedactionService), repository (JdbcClient: RunWriteRepository, InFlightRepository,
│                  RollupRepository, IngestBatchRepository, ActivityRepository)
├── control        controller (DesiredState, Command, Poll, CommandResult), service (DesiredStateService, CommandService,
│                  InstructionService, LongPollRegistry, ControlNotifier, ControlNotificationListener), repository, entity, dto, mapper, event
├── detection      api (RunSignalHandler, AgentSignalHandler, ActiveFindings, RunCloser, FindingRepeatListener),
│                  evaluator (EvaluationScheduler, JobEvaluator, OverrunScanner, AgentLivenessScanner),
│                  rule (TimeDrivenRule, RunSignalRule and implementations, GracePolicy),
│                  service (FindingTransitionService), repository, event (FindingRaised, FindingCleared)
├── alerting       controller, service (AlertService), repository, entity, dto, mapper, event
├── notification   controller, service (NotificationDispatcher, DeliverySender, RouteResolver, ChannelService, ChannelKeyRotation),
│                  client (NotificationSender + SlackSender, DiscordSender, EmailSender, WebhookSender),
│                  security (OutboundUrlValidator, ChannelConfigCipher), repository, entity, dto, mapper
├── history        controller, service, repository, dto, mapper
├── audit          controller, service (AuditEventListener), repository, entity, dto
└── maintenance    service (PartitionMaintenance, RetentionService, RollupDownsampler, DurationLearner, EventRepublisher), repository
```

Each top-level package is a Spring Modulith module. Sub-packages are internal by default. `detection.api` is exposed with `@NamedInterface("api")` so `ingest` can call it, `access.api` so every module can ask what the caller may see, and every module's `event` package for the modules that listen to it. `shared` is an open module (`Type.OPEN`), because every module uses it. A `ModularityTests` class runs `ApplicationModules.of(JobplaneServerApplication.class).verify()` in the build, and a circular dependency fails it.

**Which way calls go.** `ingest` calls `detection`, and `alerting` listens to its events, so `detection` must not depend on either of them. Where it needs something from another module, it declares an interface that the other module implements (Dependency Inversion), or leaves the work to the module that owns the data:

| `detection` needs | How it's done without a circular dependency |
|---|---|
| To end a lost run, in tables that `ingest` owns | `detection.api` declares `RunCloser`; `RunEndService` in `ingest` implements it ([§10.6](#106-overruns-and-lost-runs)) |
| To count a finding that's still there, on an alert that `alerting` owns | `detection.api` declares `FindingRepeatListener`; `AlertService` implements it ([§10.4](#104-evaluator-loop)) |
| To mark an instance silent, in a table that `catalog` owns | `detection` calls `catalog`, which never calls back ([§10.7](#107-agent-liveness-and-silent-services)) |
| To expire commands pinned to a silent instance, which `control` owns | `control` does this in its own sweep ([§10.9](#109-command-claim-and-expiry)) |

Every module with a controller uses `access`, so `access` must not depend on any of them. To find out which environment something belongs to, such as a job, an alert or a token, it has small queries of its own ([§12.3](#123-authorization)).

The classes that work out due times are in `shared`, because three modules need them: `catalog` when a job is registered, `control` when someone enters a new schedule, and `detection` for missed runs. If they were in `detection`, `catalog` would have to call it, and `detection` already calls `catalog`.

## 4. Key types

```mermaid
---
config:
  class:
    hideEmptyMembersBox: true
---
classDiagram
    direction LR
    class ScheduleCalculator {
        <<interface>>
        +lastExpectedBetween(Instant, Instant) Optional~Instant~
        +nextExpectedAfter(Instant) Optional~Instant~
        +countsFrom(Instant) Instant
    }
    ScheduleCalculator <|.. CronScheduleCalculator
    ScheduleCalculator <|.. IntervalScheduleCalculator
    ScheduleCalculator <|.. RepeatedHourCalculator
    ScheduleCalculator <.. ScheduleCalculatorFactory : creates

    class CronTimes {
        <<interface>>
        +nextAfter(Instant) Optional~Instant~
    }
    CronTimes <|.. SpringCronTimes
    CronTimes <|.. QuartzCronTimes
    CronTimes <|.. UnixCronTimes

    class TimeDrivenRule {
        <<interface>>
        +type() FindingType
        +evaluate(EvaluationContext) RuleOutcome
    }
    TimeDrivenRule <|.. MissedRunRule
    TimeDrivenRule <|.. DuplicateRiskRule
    TimeDrivenRule <|.. GuardSettingsRule

    class RunSignalRule {
        <<interface>>
        +onRunStarted(RunSignal) RuleOutcome
        +onRunFinished(RunSignal) RuleOutcome
    }
    RunSignalRule <|.. FailureRule
    RunSignalRule <|.. DuplicateRunRule
    RunSignalRule <|.. RecoveryRule

    class NotificationSender {
        <<interface>>
        +channelType() ChannelType
        +send(NotificationMessage, ChannelConfig) DeliveryResult
    }
    NotificationSender <|.. SlackSender
    NotificationSender <|.. DiscordSender
    NotificationSender <|.. EmailSender
    NotificationSender <|.. WebhookSender
```

`OverrunScanner` and `AgentLivenessScanner` are not rules: they scan in-flight runs and agents in bulk and emit outcomes through the same `FindingTransitionService`. A registration brings the next check of its jobs forward, through `AgentSignalHandler.onAgentRegistered(serviceId)`. So `DuplicateRiskRule` and `GuardSettingsRule` look at new copies about 5 minutes after they start, even if the job isn't due before tomorrow ([§10.4](#104-evaluator-loop)).

```java
/** Computes expected start times for one job (Strategy; created by ScheduleCalculatorFactory). */
public interface ScheduleCalculator {

    /** Latest expected start after {@code after} and at or before {@code until}, or empty when none was due. */
    Optional<Instant> lastExpectedBetween(Instant after, Instant until);

    /** First expected start strictly after {@code instant}, or empty when none exists. */
    Optional<Instant> nextExpectedAfter(Instant instant);

    /** From when on a run counts for {@code expectedAt}: that time itself, except in the hour that comes twice (see 10.5). */
    default Instant countsFrom(Instant expectedAt) {
        return expectedAt;
    }
}

/** Finds the times of one cron expression (Strategy; one implementation per dialect, see 10.5). */
interface CronTimes {

    /** First time strictly after {@code instant}, or empty when there is none. */
    Optional<Instant> nextAfter(Instant instant);
}

/** Result of evaluating a rule. Only changes are published as domain events. */
public sealed interface RuleOutcome permits RuleOutcome.Raise, RuleOutcome.Clear, RuleOutcome.NoChange {
    record Raise(Finding finding) implements RuleOutcome { }
    record Clear(FindingType type) implements RuleOutcome { }
    record NoChange() implements RuleOutcome { }
}

/** A detected condition; becomes an alert in the alerting module. */
public record Finding(
        FindingType type,
        UUID serviceId,
        @Nullable UUID jobId,
        Severity severity,
        String summary,
        Map<String, Object> details,
        Instant observedAt) { }

/**
 * Ends a run that will never report its own end. The caller has already locked the run's job (see 10.14).
 * Implemented by ingest, which owns the run tables.
 */
public interface RunCloser {
    void endRun(UUID runId, RunStatus status, EndReason reason);
}

/** Told when a finding that is already active is seen again. Implemented by alerting, which owns the alert. */
public interface FindingRepeatListener {
    void onFindingRepeated(Finding finding);
}

/** Tells whether a problem is still there. Implemented by detection; alerting asks before it opens or resolves an alert (see 9.3). */
public interface ActiveFindings {
    boolean isActive(FindingType type, UUID serviceId, @Nullable UUID jobId);
}

/**
 * Sends one alert message to one channel type (Strategy, chosen by NotificationSenderRegistry).
 * The result says whether it was sent and, if not, whether trying again can help (see 10.16).
 */
public interface NotificationSender {
    ChannelType channelType();
    DeliveryResult send(NotificationMessage message, ChannelConfig config);
}

/** Who did something. The name of a person is their email address, that of a script the sub of its JWT (see 12.3). */
public record Actor(ActorType type, String name) { }    // USER, SCRIPT, AGENT, SYSTEM

/** Someone changed a setting. Published by the module that owns the setting; audit records it (see 10.13). */
public record ConfigurationChanged(
        UUID eventId,
        Instant occurredAt,
        Actor changedBy,
        @Nullable UUID environmentId,  // null: it concerns every environment
        ConfigurationType type,        // ENVIRONMENT, JOB, CHANNEL, ROUTE, ROLE_BINDING
        ChangeKind kind,               // CREATED, UPDATED, DELETED
        UUID targetId,
        List<FieldChange> fields,
        @Nullable String traceId) {

    /** One changed field. For a secret one, before and after are always null: only its name is known. */
    public record FieldChange(String name, @Nullable String before, @Nullable String after, boolean secret) { }
}
```

Connector-side types ([§11](#11-connector-internals)):

```java
/** Integrates one scheduling framework with Jobplane (Strategy). */
public interface JobSource {
    /** What kind of job this is, such as SPRING_SCHEDULED. The connector chooses the name itself (see 6). */
    String sourceType();
    List<DiscoveredJob> discover();
    Set<Capability> capabilities(String jobKey);
    void applyDesiredState(String jobKey, DesiredJobState state);
    /** Starts one run asynchronously. Returns the run ID once the run has started. */
    CompletableFuture<UUID> trigger(String jobKey, UUID commandId);
}
```

Connector-side code is Java 11: no records, sealed types, switch expressions or text blocks.

## 5. Database schema

Flyway `V1__baseline.sql`. PostgreSQL 16+. Time-based partitions are created at runtime by `PartitionMaintenance` before the server reports ready. `V2__modulith_event_publication.sql` and `V3__spring_session.sql` copy the schemas of the Spring Modulith and Spring Session versions in use, so no library creates tables on its own. One thing differs: `principal_name` in the session table has room for 256 characters instead of 100, because it holds an email address. What every later migration has to respect is in [§16.3](#163-updating-the-database).

```sql
CREATE TABLE environment (
    id             uuid         PRIMARY KEY,
    name           varchar(64)  NOT NULL UNIQUE CHECK (name ~ '^[a-z0-9][a-z0-9-]{0,62}$'),
    display_name   varchar(128) NOT NULL,
    is_production  boolean      NOT NULL,
    created_at     timestamptz  NOT NULL,
    version        bigint       NOT NULL
);

CREATE TABLE service (
    id                  uuid         PRIMARY KEY,
    environment_id      uuid         NOT NULL REFERENCES environment (id),
    name                varchar(128) NOT NULL,
    max_replicas_hint   integer,              -- from the Kubernetes agent (Deployment or HPA)
    replicas_hint_at    timestamptz,
    created_at          timestamptz  NOT NULL,
    last_seen_at        timestamptz,
    version             bigint       NOT NULL,
    UNIQUE (environment_id, name)
);

-- Detection's own per-service state (silence tracking).
CREATE TABLE service_activity (
    service_id             uuid          PRIMARY KEY REFERENCES service (id),
    app_silent_since       timestamptz,  -- no copy of its app is live, see §10.7
    watchers_silent_since  timestamptz,  -- no instance that watches its jobs from outside is live, such as a Kubernetes agent
    active_findings        varchar(24)[] NOT NULL
);

CREATE TABLE agent (
    id                 uuid         PRIMARY KEY,
    environment_id     uuid         NOT NULL REFERENCES environment (id),
    instance_id        uuid         NOT NULL,  -- made by the connector
    connector_type     varchar(32)  NOT NULL CHECK (connector_type ~ '^[A-Z][A-Z0-9_]*$'),  -- a name of the connector's choice, see §6
    connector_version  varchar(32)  NOT NULL,
    protocol_version   smallint     NOT NULL,
    runs_elsewhere     boolean      NOT NULL,  -- true: it watches jobs from outside, and their runs go on without it, see §6.1
    host               varchar(255),
    attributes         jsonb        NOT NULL,  -- OpenTelemetry resource attributes: service.instance.id, host.name, k8s.pod.name, k8s.node.name, process.pid, service.version
    status             varchar(16)  NOT NULL CHECK (status IN ('ACTIVE', 'SILENT', 'GONE')),  -- see §9.5
    clock_skew_ms      integer,
    registered_at      timestamptz  NOT NULL,  -- when it registered as a new or returning instance, see §9.5
    last_seen_at       timestamptz  NOT NULL,  -- latest poll or registration; the registration runs out 90 s later, see §10.12
    deregistered_at    timestamptz,            -- when it signed off; null if it just stopped reporting
    UNIQUE (environment_id, instance_id)       -- so a token of another environment can't take an instance over
);
CREATE INDEX agent_env_status_idx ON agent (environment_id, status);
CREATE INDEX agent_last_seen_idx  ON agent (last_seen_at) WHERE status = 'ACTIVE';

CREATE TABLE agent_service (
    agent_id    uuid NOT NULL REFERENCES agent (id) ON DELETE CASCADE,
    service_id  uuid NOT NULL REFERENCES service (id),
    PRIMARY KEY (agent_id, service_id)
);
CREATE INDEX agent_service_service_idx ON agent_service (service_id);

CREATE SEQUENCE desired_state_seq;

CREATE TABLE job (
    id                         uuid          PRIMARY KEY,
    service_id                 uuid          NOT NULL REFERENCES service (id),
    job_key                    varchar(512)  NOT NULL,
    display_name               varchar(256)  NOT NULL,
    source_type                varchar(32)   NOT NULL CHECK (source_type ~ '^[A-Z][A-Z0-9_]*$'),  -- the kind of job, a name of the connector's choice, see §6
    reported_by                varchar(8)    NOT NULL CHECK (reported_by IN ('APP', 'WATCHER', 'SCRIPT')),  -- an instance that runs it, one that only watches it, or check-ins
    schedule_kind              varchar(16)   NOT NULL CHECK (schedule_kind IN ('CRON', 'FIXED_DELAY', 'FIXED_RATE', 'NONE')),
    cron_expression            varchar(128),
    cron_dialect               varchar(16)   CHECK (cron_dialect IN ('UNIX', 'QUARTZ', 'SPRING')),
    interval_ms                bigint,
    time_zone                  varchar(64),             -- only for CRON
    concurrency                varchar(16)   NOT NULL CHECK (concurrency IN ('SINGLE_EXPECTED', 'ALLOWED')),
    single_run_guard           varchar(32),  -- SHEDLOCK, QUARTZ_CLUSTER, K8S_CONTROLLER, DECLARED; null = none detected
    guard_lock_name            varchar(256), -- ShedLock lock name
    guard_lock_at_most_ms      bigint,       -- ShedLock lockAtMostFor
    guard_lock_at_least_ms     bigint,       -- ShedLock lockAtLeastFor
    work_key                   varchar(128)  CHECK (work_key ~ '^[a-z0-9._-]{1,128}$'),  -- links jobs doing the same work, scoped to the environment
    owner                      varchar(256),
    labels                     jsonb         NOT NULL,
    grace_seconds              integer       CHECK (grace_seconds > 0),
    max_duration_seconds       integer       CHECK (max_duration_seconds > 0),
    alerts_muted_until         timestamptz,
    desired_paused             boolean       NOT NULL,
    desired_schedule_override  varchar(128),
    desired_state_seq          bigint        NOT NULL,  -- 0 until someone changes the job in Jobplane, see §10.8
    frequency_class            varchar(8)    NOT NULL CHECK (frequency_class IN ('HIGH', 'NORMAL')),
    status                     varchar(16)   NOT NULL CHECK (status IN ('ACTIVE', 'STALE', 'REMOVED')),  -- see §9.6
    first_seen_at              timestamptz   NOT NULL,
    last_reported_at           timestamptz   NOT NULL,  -- latest registration or check-in that named this job
    version                    bigint        NOT NULL,
    UNIQUE (service_id, job_key),
    CONSTRAINT job_schedule_shape CHECK (
           (schedule_kind = 'CRON' AND num_nonnulls(cron_expression, cron_dialect, time_zone) = 3 AND interval_ms IS NULL)
        OR (schedule_kind IN ('FIXED_DELAY', 'FIXED_RATE') AND interval_ms > 0
            AND num_nonnulls(interval_ms, cron_expression, cron_dialect, time_zone) = 1)
        OR (schedule_kind = 'NONE' AND num_nonnulls(cron_expression, cron_dialect, time_zone, interval_ms) = 0))
);
CREATE INDEX job_desired_seq_idx ON job (desired_state_seq);
CREATE INDEX job_work_key_idx    ON job (work_key) WHERE work_key IS NOT NULL;

-- Hot state, updated on every run. Kept apart from the definition so updates stay HOT and small.
CREATE TABLE job_activity (
    job_id                       uuid          PRIMARY KEY REFERENCES job (id),
    last_started_at              timestamptz,
    last_finished_at             timestamptz,
    last_outcome                 varchar(16),
    last_scheduled_activity_at   timestamptz,  -- latest scheduled start, or skip other than MISFIRED (never a manual run)
    consecutive_failures         integer       NOT NULL,
    consecutive_successes        integer       NOT NULL,
    alone_since                  timestamptz,  -- cron: the first clean run since the last double run, §10.3
    rhythm_since                 timestamptz,  -- intervals: since when the next column is added up, §10.3
    rhythm_ms                    bigint        NOT NULL,  -- for how long its instances have kept a rhythm since then, added together
    last_expected_checked_at     timestamptz   NOT NULL,  -- runs due up to this time are no longer checked
    next_check_at                timestamptz,
    reported_next_fire_at        timestamptz,  -- from the framework, when the connector knows it
    sample_window_start          timestamptz,  -- the 10 minutes in which the next three are counted, §10.2
    kept_failures                smallint      NOT NULL,
    kept_slow                    smallint      NOT NULL,
    kept_successes               smallint      NOT NULL,
    observed_runs                integer       NOT NULL,  -- capped at 1,000,000
    learned_p95_ms               bigint,
    active_findings              varchar(24)[] NOT NULL
) WITH (fillfactor = 70);
CREATE INDEX job_activity_next_check_idx ON job_activity (next_check_at);

CREATE TABLE agent_job_state (
    agent_id           uuid          NOT NULL REFERENCES agent (id) ON DELETE CASCADE,
    job_id             uuid          NOT NULL REFERENCES job (id),
    capabilities       varchar(16)[] NOT NULL,
    untracked_reason   varchar(16),  -- why this instance can't see the job's runs, §11.2; null = it can
    actual_paused      boolean,
    actual_schedule    varchar(128),  -- the override in force here; null = the job runs on its own schedule
    applied_state_seq  bigint,
    last_scheduled_due_at    timestamptz,  -- latest scheduled run of this job on this instance: when it was due (cron only), §10.3
    last_scheduled_start_at  timestamptz,  -- when it started
    last_scheduled_end_at    timestamptz,  -- when it ended
    last_run_id        uuid,         -- latest run of this job on this instance (any trigger)
    last_run_started_at timestamptz,
    last_finished_at   timestamptz,
    last_status        varchar(16),
    last_end_reason    varchar(24),
    runs_total         integer       NOT NULL,  -- counts for this instance's lifetime, updated once per batch
    failures_total     integer       NOT NULL,
    lost_total         integer       NOT NULL,
    interrupted_total  integer       NOT NULL,
    updated_at         timestamptz   NOT NULL,
    PRIMARY KEY (agent_id, job_id)
) WITH (fillfactor = 70);
CREATE INDEX agent_job_state_job_idx ON agent_job_state (job_id);

CREATE TABLE run_in_flight (
    run_id         uuid         PRIMARY KEY,
    job_id         uuid         NOT NULL REFERENCES job (id),
    agent_id       uuid,
    started_at     timestamptz  NOT NULL,
    scheduled_for  timestamptz,
    trigger_type   varchar(16)  NOT NULL,
    command_id     uuid
) WITH (fillfactor = 80);
CREATE INDEX run_in_flight_job_idx     ON run_in_flight (job_id);
CREATE INDEX run_in_flight_started_idx ON run_in_flight (started_at);

CREATE TABLE run (
    id             uuid          NOT NULL,
    started_at     timestamptz   NOT NULL,
    job_id         uuid          NOT NULL REFERENCES job (id),
    agent_id       uuid,
    scheduled_for  timestamptz,
    finished_at    timestamptz,
    duration_ms    bigint,                     -- measured by the connector; null as long as no end was reported
    status         varchar(16)   NOT NULL CHECK (status IN ('RUNNING', 'SUCCEEDED', 'FAILED', 'INTERRUPTED', 'SKIPPED', 'LOST')),
    end_reason     varchar(24)   CHECK (end_reason IN ('EXCEPTION', 'EXIT_CODE', 'OOM_KILLED', 'EVICTED', 'DEADLINE_EXCEEDED',
                                                       'BACKOFF_LIMIT', 'SHUTDOWN', 'CANCELLED', 'INSTANCE_SILENT', 'NO_REPORT')),
    trigger_type   varchar(16)   NOT NULL CHECK (trigger_type IN ('SCHEDULE', 'MANUAL', 'RETRY', 'UNKNOWN')),
    command_id     uuid,
    exit_code      integer,
    error_type     varchar(256),
    error_message  varchar(2048),              -- secrets removed, see §12.9
    host           varchar(255),
    executor       jsonb,                      -- where the run executed when that isn't the agent itself, e.g. the CronJob's pod and node
    trace_id       varchar(32),
    kept_because   varchar(16)   NOT NULL CHECK (kept_because IN ('ALWAYS', 'FAILURE', 'SLOW', 'MANUAL', 'SAMPLE')),
    log_wanted     boolean       NOT NULL,     -- whether the server keeps a log of this run, §10.2
    PRIMARY KEY (id, started_at)
) PARTITION BY RANGE (started_at);            -- daily partitions
CREATE INDEX run_job_started_idx ON run (job_id, started_at DESC);
CREATE INDEX run_command_idx     ON run (command_id) WHERE command_id IS NOT NULL;
CREATE INDEX run_job_agent_idx   ON run (job_id, agent_id, started_at DESC);  -- run history filtered by instance

CREATE TABLE run_log (
    run_id      uuid         NOT NULL,
    started_at  timestamptz  NOT NULL,
    content     text         NOT NULL,         -- redacted, at most 64 KB
    truncated   boolean      NOT NULL,
    PRIMARY KEY (run_id, started_at)
) PARTITION BY RANGE (started_at);            -- daily partitions

CREATE TABLE run_rollup_minute (
    job_id           uuid        NOT NULL,
    bucket           timestamptz NOT NULL,     -- run start, truncated to the minute
    runs             integer     NOT NULL,
    failures         integer     NOT NULL,
    lost             integer     NOT NULL,
    interrupted      integer     NOT NULL,
    skipped          integer     NOT NULL,
    manual_runs      integer     NOT NULL,
    duration_sum_ms  bigint      NOT NULL,
    duration_max_ms  bigint      NOT NULL,
    duration_hist    integer[]   NOT NULL,     -- 13 fixed buckets, see §10.10
    PRIMARY KEY (job_id, bucket)
) PARTITION BY RANGE (bucket);                 -- daily partitions

CREATE TABLE run_rollup_hour (
    job_id           uuid        NOT NULL,
    bucket           timestamptz NOT NULL,     -- truncated to the hour
    runs             integer     NOT NULL,
    failures         integer     NOT NULL,
    lost             integer     NOT NULL,
    interrupted      integer     NOT NULL,
    skipped          integer     NOT NULL,
    manual_runs      integer     NOT NULL,
    duration_sum_ms  bigint      NOT NULL,
    duration_max_ms  bigint      NOT NULL,
    duration_hist    integer[]   NOT NULL,
    PRIMARY KEY (job_id, bucket)
) PARTITION BY RANGE (bucket);                 -- monthly partitions

-- The last batch received from each instance: one row per instance, overwritten by the next batch.
CREATE TABLE ingest_batch (
    agent_id      uuid         PRIMARY KEY REFERENCES agent (id) ON DELETE CASCADE,
    batch_seq     bigint       NOT NULL CHECK (batch_seq > 0),
    request_hash  bytea        NOT NULL,       -- SHA-256 of the request body
    received_at   timestamptz  NOT NULL
) WITH (fillfactor = 70);

CREATE TABLE command (
    id                   uuid          PRIMARY KEY,
    job_id               uuid          NOT NULL REFERENCES job (id),
    type                 varchar(16)   NOT NULL CHECK (type IN ('TRIGGER', 'CANCEL_RUN')),
    target_run_id        uuid,
    target_agent_id      uuid,         -- run now on this instance only (capability TARGETED_TRIGGER)
    status               varchar(16)   NOT NULL CHECK (status IN ('PENDING', 'CLAIMED', 'SUCCEEDED', 'FAILED', 'REJECTED', 'EXPIRED', 'UNKNOWN')),
    requested_by         varchar(256)  NOT NULL,
    idempotency_key      varchar(128)  NOT NULL,
    request_hash         bytea         NOT NULL,
    claimed_by_agent_id  uuid,
    lease_expires_at     timestamptz,
    result_message       varchar(1024),
    resulting_run_id     uuid,
    created_at           timestamptz   NOT NULL,
    expires_at           timestamptz   NOT NULL,
    completed_at         timestamptz,
    version              bigint        NOT NULL,
    UNIQUE (job_id, idempotency_key),
    CHECK (type <> 'CANCEL_RUN' OR target_run_id IS NOT NULL),
    CHECK (target_agent_id IS NULL OR type = 'TRIGGER')
);
CREATE INDEX command_pending_idx ON command (job_id, created_at) WHERE status = 'PENDING';
CREATE INDEX command_lease_idx   ON command (lease_expires_at) WHERE status = 'CLAIMED';

CREATE TABLE alert (
    id               uuid          PRIMARY KEY,
    service_id       uuid          NOT NULL REFERENCES service (id),
    job_id           uuid          REFERENCES job (id),
    type             varchar(24)   NOT NULL CHECK (type IN ('MISSED_RUN', 'FAILED_RUN', 'OVERRUN', 'DUPLICATE_RUN', 'DUPLICATE_RISK', 'GUARD_MISCONFIGURED', 'SERVICE_SILENT')),
    severity         varchar(8)    NOT NULL CHECK (severity IN ('CRITICAL', 'WARNING', 'INFO')),
    status           varchar(16)   NOT NULL CHECK (status IN ('OPEN', 'ACKNOWLEDGED', 'RESOLVED')),
    summary          varchar(512)  NOT NULL,
    details          jsonb         NOT NULL,
    occurrences      integer       NOT NULL,
    opened_at        timestamptz   NOT NULL,
    last_seen_at     timestamptz   NOT NULL,
    acknowledged_by  varchar(256),
    acknowledged_at  timestamptz,
    resolved_at      timestamptz,
    resolved_by      varchar(256),             -- null when resolved automatically
    version          bigint        NOT NULL
);
CREATE UNIQUE INDEX alert_active_job_idx     ON alert (job_id, type)     WHERE status <> 'RESOLVED' AND job_id IS NOT NULL;
CREATE UNIQUE INDEX alert_active_service_idx ON alert (service_id, type) WHERE status <> 'RESOLVED' AND job_id IS NULL;
CREATE INDEX alert_status_opened_idx ON alert (status, opened_at DESC);

CREATE TABLE notification_channel (
    id                uuid          PRIMARY KEY,
    name              varchar(128)  NOT NULL UNIQUE,
    type              varchar(16)   NOT NULL CHECK (type IN ('SLACK', 'DISCORD', 'EMAIL', 'WEBHOOK')),
    config_encrypted  bytea         NOT NULL,  -- AES-256-GCM, see §12.5
    enabled           boolean       NOT NULL,
    created_by        varchar(256)  NOT NULL,
    created_at        timestamptz   NOT NULL,
    version           bigint        NOT NULL
);

CREATE TABLE notification_route (
    id              uuid         PRIMARY KEY,
    environment_id  uuid         REFERENCES environment (id),  -- null = every environment
    service_id      uuid         REFERENCES service (id),      -- null = every service
    min_severity    varchar(8)   NOT NULL CHECK (min_severity IN ('CRITICAL', 'WARNING', 'INFO')),
    channel_id      uuid         NOT NULL REFERENCES notification_channel (id),  -- keeps the channel from being deleted
    created_by      varchar(256) NOT NULL,
    created_at      timestamptz  NOT NULL,
    CHECK (service_id IS NULL OR environment_id IS NOT NULL),
    UNIQUE NULLS NOT DISTINCT (environment_id, service_id, min_severity, channel_id)
);

CREATE TABLE notification_delivery (
    id               uuid          PRIMARY KEY,
    alert_id         uuid          NOT NULL REFERENCES alert (id) ON DELETE CASCADE,  -- deleted together with its alert
    channel_id       uuid          NOT NULL REFERENCES notification_channel (id) ON DELETE CASCADE,  -- or with its channel, see §7
    event            varchar(16)   NOT NULL CHECK (event IN ('OPENED', 'RESOLVED')),
    status           varchar(16)   NOT NULL CHECK (status IN ('PENDING', 'SENT', 'FAILED')),
    attempts         integer       NOT NULL,
    next_attempt_at  timestamptz   NOT NULL,  -- when it's sent, or tried again, see §10.16
    last_error       varchar(1024),           -- the kind of problem, never the address, see §10.16
    created_at       timestamptz   NOT NULL,
    updated_at       timestamptz   NOT NULL,
    UNIQUE (alert_id, channel_id, event)
);
CREATE INDEX notification_delivery_due_idx ON notification_delivery (next_attempt_at) WHERE status = 'PENDING';

CREATE TABLE agent_token (
    id               uuid           PRIMARY KEY,
    environment_id   uuid           NOT NULL REFERENCES environment (id),
    name             varchar(128)   NOT NULL,
    token_prefix     varchar(16)    NOT NULL,          -- shown in the UI, e.g. jp_agt_3f9a
    token_hash       bytea          NOT NULL UNIQUE,   -- SHA-256 of the whole token
    scopes           varchar(16)[]  NOT NULL,          -- INGEST, CONTROL
    default_service  varchar(128),                     -- used by check-ins without a service
    created_by       varchar(256)   NOT NULL,
    created_at       timestamptz    NOT NULL,
    expires_at       timestamptz,
    last_used_at     timestamptz,
    revoked_at       timestamptz
);

CREATE TABLE role_binding (
    id              uuid          PRIMARY KEY,
    subject_type    varchar(8)    NOT NULL CHECK (subject_type IN ('USER', 'GROUP', 'SCRIPT')),
    subject         varchar(256)  NOT NULL,                     -- email address in lower case, group, or a script's sub, see §12.3
    description     varchar(256),                               -- e.g. what the script is for
    role            varchar(16)   NOT NULL CHECK (role IN ('VIEWER', 'OPERATOR', 'AUDITOR', 'ADMIN')),
    environment_id  uuid          REFERENCES environment (id),  -- null = every environment
    created_by      varchar(256)  NOT NULL,
    created_at      timestamptz   NOT NULL,
    UNIQUE NULLS NOT DISTINCT (subject_type, subject, role, environment_id)
);

CREATE TABLE audit_event (
    id              uuid          NOT NULL,
    occurred_at     timestamptz   NOT NULL,
    environment_id  uuid          REFERENCES environment (id),  -- null = it concerns every environment
    actor_type      varchar(8)    NOT NULL CHECK (actor_type IN ('USER', 'SCRIPT', 'AGENT', 'SYSTEM')),
    actor           varchar(256)  NOT NULL,
    action          varchar(64)   NOT NULL,
    target_type     varchar(32)   NOT NULL,
    target_id       varchar(128)  NOT NULL,
    details         jsonb         NOT NULL,
    trace_id        varchar(32),
    PRIMARY KEY (id, occurred_at)
) PARTITION BY RANGE (occurred_at);            -- monthly partitions
CREATE INDEX audit_target_idx      ON audit_event (target_type, target_id, occurred_at DESC);
CREATE INDEX audit_environment_idx ON audit_event (environment_id, occurred_at DESC);

-- Element-wise sum of two equal-length histograms.
CREATE FUNCTION add_int_arrays(a integer[], b integer[]) RETURNS integer[]
    LANGUAGE sql IMMUTABLE STRICT
    AS $$ SELECT array_agg(x + y ORDER BY i) FROM unnest(a, b) WITH ORDINALITY AS t(x, y, i) $$;
```

The database role used by the server owns these tables. A replica reports ready once every partition exists, from the oldest day still kept to 7 days ahead ([§10.11](#1011-partitions-retention-and-downsampling)), and only while it can reach the database ([§14](#14-observability)).

## 6. Connector protocol contract

Common to all `/connect/v1` requests:

| Item | Rule |
|---|---|
| Transport | HTTPS. A connector refuses an `http://` address unless its settings allow one ([§12.2](#122-agent-tokens)) |
| Authentication | `Authorization: Bearer jp_agt_…` ([§12.2](#122-agent-tokens)) |
| Version header | `Jobplane-Protocol-Version: 1` (required) |
| Content | `application/json`, UTF-8. Timestamps are ISO-8601 UTC. Enums are UPPER_SNAKE strings. Field names are camelCase |
| Unknown fields and values | Both sides ignore a field they don't know (forward compatibility). What the server does with a value it doesn't know is described below |
| Limits | Body up to 1 MB and run log up to 64 KB, otherwise `413`. Batch up to 500 events and registration up to 2,000 jobs, otherwise `400` |
| Timestamps accepted | A run event must have happened between 7 days ago and 5 minutes from now: `startedAt` counts for a start, `finishedAt` for an end, `occurredAt` for a skip. Any other is rejected on its own (`TIMESTAMP_OUT_OF_RANGE`), and the rest of the batch is stored |
| Client time header | `Jobplane-Client-Time` on every poll. The server stores a smoothed `client time − received time` as the agent's clock skew ([§10.3](#103-double-runs)) |
| Response header | `Jobplane-Server-Time` on every response, so connectors can log their own offset |

**Values the server doesn't know.** A connector that's newer than the server can send a value the server has never heard of ([§16.1](#161-versions)). The server turns down as little as possible and stores the rest:

| Where the unknown value is | What the server does |
|---|---|
| An event's `type`, `status` or `reason` | Turns down this one event (`INVALID_EVENT`), as it does when a required field is missing |
| A job's `concurrency` | Leaves this one job out, and says so in `warnings` |
| A job's `schedule` | Stores the job with `schedule.kind = NONE`, and says so in `warnings` |
| `singleRunGuard.type` | Stores `DECLARED`: there is a guard, but the server can't check it. Otherwise it would warn about double runs that can't happen |
| `trigger.type` | Stores `UNKNOWN` |
| `capabilities` | Ignores it, so the UI offers no button for it |
| `untrackedReason` | Stores `OTHER`: the instance can't see the job's runs, whatever the reason |
| Anything else, such as `endReason` | Treats it as missing |

For this, the JSON mapper of `/connect/v1` reads an unknown enum value as `null` (`READ_UNKNOWN_ENUM_VALUES_AS_NULL`), and the server checks each event and each job on its own. With Jackson's defaults, one unknown value would make the whole request invalid, and the connector would drop the batch.

**The contract is the file `contracts/openapi/connector-api.yaml`,** written by hand in OpenAPI 3.1 ([ADR-016](adr/ADR-016-api-contracts-written-by-hand.md)). It has every endpoint with its headers and answers, and every message with a description, the limits and the allowed values of each field. So anyone can write a connector from it, in any language. Tests make sure that the classes and the server match it ([§15](#15-testing-strategy)). Like both sides, it allows fields it doesn't know. It only has what's being built, so this section, which describes the finished protocol, is ahead of it.

**A connector for another language or platform needs no change to the server.** It chooses two names itself: `connector.type` for itself, and `sourceType` for each kind of job it finds, such as `PYTHON_APSCHEDULER`. The server has no list of them. It stores a name, shows it in the UI, and does nothing that depends on a name it doesn't know. A name has up to 32 capital letters, digits and underscores, and starts with a letter. If a `sourceType` breaks that rule, the server leaves this one job out, and says so in `warnings`. If `connector.type` does, the answer is `400`.

What the server has to know about a job is in fields of its own:

| What the server has to know | Where it's said |
|---|---|
| What people can do with the job | `capabilities` |
| When it's due | `schedule`, and `nextFireAt` if its scheduler can tell. An expression has to mean what its dialect says ([§10.5](#105-missed-runs)). If the scheduler reads it differently, the connector translates it. In Python's APScheduler, for example, weekday `0` is Monday |
| Whether two runs at once are a problem, and what prevents them | `concurrency` and `singleRunGuard` |
| Which runs of a cron job belong to the same due time, so a double run is noticed | `scheduledFor` in each `RUN_STARTED` ([§10.3](#103-double-runs)) |
| Whether its runs go on when the instance stops | `connector.runsElsewhere` ([§6.1](#61-registration)) |

The server does more for the names it knows in one place only: when it calculates due times. It knows how Kubernetes reads a cron expression, and what Spring, Quartz and Kubernetes do in the hour that comes twice when the clocks go back ([§10.5](#105-missed-runs)).

### 6.1 Registration

`POST /connect/v1/registrations` (scope `INGEST`)

```json
{
  "instanceId": "0193f2c4-8f0e-7c2a-9d1e-5b7a1c2e3f40",
  "connector": { "type": "SPRING_STARTER", "version": "0.1.0", "runsElsewhere": false },
  "service": { "name": "billing-api", "version": "2.4.1" },
  "instance": {
    "attributes": {
      "service.instance.id": "0193f2c4-8f0e-7c2a-9d1e-5b7a1c2e3f40",
      "service.version": "2.4.1",
      "host.name": "billing-api-7f9c-x2k4p",
      "k8s.namespace.name": "billing",
      "k8s.pod.name": "billing-api-7f9c-x2k4p",
      "k8s.node.name": "node-3",
      "process.pid": "1"
    }
  },
  "jobs": [
    {
      "key": "com.example.billing.OutboxRelay#sweep",
      "displayName": "OutboxRelay.sweep",
      "sourceType": "SPRING_SCHEDULED",
      "schedule": { "kind": "FIXED_DELAY", "intervalMs": 5000 },
      "capabilities": ["PAUSE", "TRIGGER", "TARGETED_TRIGGER"],
      "untrackedReason": null,
      "concurrency": "ALLOWED",
      "singleRunGuard": null,
      "workKey": null,
      "owner": "billing-team",
      "labels": { "module": "outbox" },
      "graceSeconds": null,
      "maxDurationSeconds": null,
      "nextFireAt": null
    },
    {
      "key": "com.example.billing.InvoiceJob#closeDay",
      "displayName": "InvoiceJob.closeDay",
      "sourceType": "SPRING_SCHEDULED",
      "schedule": { "kind": "CRON", "expression": "0 0 2 * * *", "dialect": "SPRING", "timeZone": "America/New_York" },
      "capabilities": ["PAUSE", "TRIGGER", "TARGETED_TRIGGER"],
      "untrackedReason": null,
      "concurrency": "SINGLE_EXPECTED",
      "singleRunGuard": { "type": "SHEDLOCK", "lockName": "invoice-close-day", "lockAtMostMs": 1800000, "lockAtLeastMs": 60000 },
      "workKey": "invoice-close-day",
      "owner": "billing-team",
      "labels": {},
      "graceSeconds": 600,
      "maxDurationSeconds": 1800,
      "nextFireAt": "2026-12-18T07:00:00Z"
    }
  ],
  "openRuns": []
}
```

`200 OK`

```json
{
  "agentId": "0193f2c4-9a11-7b40-8c2d-0f6e5d4c3b2a",
  "pollWaitSeconds": 30,
  "stateSeq": 1201,
  "desiredState": [
    { "jobKey": "com.example.billing.InvoiceJob#closeDay", "paused": false, "scheduleOverride": null, "seq": 1201 }
  ],
  "warnings": [],
  "supportedProtocolVersions": [1]
}
```

In the same environment, the same `instanceId` returns the same `agentId`. A schedule that the server can't read doesn't fail the registration: the job is stored with `schedule.kind = NONE`, and a warning is returned.

- **`warnings`:** what the server couldn't use. Each one has the `index` of the job in the list, a `code` and a `message`. `INVALID_JOB` means that the job was left out, and `UNKNOWN_SCHEDULE` that it's stored without a schedule. If two jobs have the same key, the second one is left out.
- **How long it lasts:** a registration runs out when the instance hasn't polled for 90 s. It then has to register again, which replaces what both sides know ([§10.12](#1012-registering-again-outages-and-restores)).
- **`openRuns`:** the IDs of runs this instance has started but not yet reported as finished, so the server knows which runs are still going. It's empty at startup. An instance with `runsElsewhere` leaves it out.
- **`runsElsewhere`:** `true` if the runs don't happen inside this instance, so they go on when it stops. The Kubernetes agent says so, because its runs are pods. If the field is missing, it counts as `false`. It decides whether a run is lost when the instance goes silent, and which group of instances this one belongs to ([§10.7](#107-agent-liveness-and-silent-services)). The jobs of such an instance get `reported_by = WATCHER`, and those of any other `APP`.
- **When the job list changes** while the instance is running, for example because a CronJob or a Quartz job was added, rescheduled or deleted, the connector notices within about a minute and registers again with the new list ([§11.1](#111-connector-core)). A job that was deleted while it was running stays in the list until that run has ended. If a source can't say which jobs it has, for example because the app's database is away, the old list stays. Schedule changes made through Jobplane don't count, because the list always holds the app's own schedule.
- **`desiredState`:** only the jobs that someone has changed in Jobplane. The connector never touches the others, so a CronJob that a team suspended itself stays suspended. `stateSeq` is the highest number in the list, or 0.
- **`untrackedReason`:** set when the connector knows a job but can't see its runs, with the reason ([§11.2](#112-spring-boot-starter)). Such a job has no capabilities and is never reported as missed ([§10.5](#105-missed-runs)).

Instance attributes use OpenTelemetry resource attribute names, so the UI can show "billing-api · billing-api-7f9c-x2k4p on node-3" and build links to the same pod's traces and logs. At most 32 attributes, values up to 256 characters, all as strings. `host.name` is required; the rest are optional.

`TARGETED_TRIGGER` means "run now" can be pinned to this instance and is guaranteed to run here. The Spring starter offers it, for Quartz jobs only if they're kept in memory. If instances share a database, any of them may pick up the triggered job. The Kubernetes agent doesn't offer it either (Kubernetes picks the pod).

### 6.2 Event batches

`POST /connect/v1/event-batches` (scope `INGEST`)

```json
{
  "batchSeq": 1842,
  "agentId": "0193f2c4-9a11-7b40-8c2d-0f6e5d4c3b2a",
  "events": [
    { "type": "RUN_STARTED", "runId": "0193f2c5-1111-7000-8000-000000000001",
      "jobKey": "com.example.billing.InvoiceJob#closeDay", "startedAt": "2026-12-18T07:00:00.012Z",
      "scheduledFor": "2026-12-18T07:00:00Z", "trigger": { "type": "SCHEDULE" } },
    { "type": "RUN_FINISHED", "runId": "0193f2c5-1111-7000-8000-000000000001",
      "jobKey": "com.example.billing.InvoiceJob#closeDay", "startedAt": "2026-12-18T07:00:00.012Z",
      "finishedAt": "2026-12-18T07:03:10.500Z", "durationMs": 190488, "status": "FAILED", "endReason": "EXCEPTION",
      "error": { "type": "org.springframework.dao.QueryTimeoutException", "message": "statement timeout" },
      "traceId": "4bf92f3577b34da6a3ce929d0e0e4736" },
    { "type": "RUN_SKIPPED", "jobKey": "com.example.billing.OutboxRelay#sweep",
      "occurredAt": "2026-12-18T07:00:05Z", "reason": "PAUSED" },
    { "type": "JOB_STATE", "jobKey": "com.example.billing.OutboxRelay#sweep",
      "paused": true, "schedule": null, "appliedSeq": 1288, "nextFireAt": null },
    { "type": "SERVICE_TOPOLOGY", "service": "billing-api", "maxReplicas": 3 }
  ]
}
```

`202 Accepted`: `{ "accepted": 4, "rejected": [ { "index": 4, "code": "UNKNOWN_SERVICE", "message": "…" } ], "reRegister": false, "logsWanted": ["0193f2c5-1111-7000-8000-000000000001"] }`. A repeated `batchSeq` with the same body returns `202 { "duplicate": true }`. The same `batchSeq` with a different body returns `422 IDEMPOTENCY_KEY_REUSED`, and a lower one returns `409 BATCH_OUT_OF_ORDER`.

**Numbering:** an instance counts its batches 1, 2, 3 and so on, and starts the next one only when it's done with the last. So the server remembers just the last number of each instance, not every batch it ever received. Numbers can be skipped but never go back. Every process registers with an `instanceId` of its own, so two processes never share a count.

**Answers:** what a connector does with each of them, and when it gives up on a batch, is in [§11.1](#111-connector-core).

`reRegister` is `true` when the connector has to register again: its registration ran out, it's ahead of the database, or it reported on a job it hasn't registered. An instance the server doesn't know gets `404 AGENT_NOT_FOUND` instead, and nothing is stored ([§10.12](#1012-registering-again-outages-and-restores)).

`logsWanted` names the runs in the batch whose log the server keeps ([§10.2](#102-sampling-decision)). The connector uploads only these ([§6.4](#64-command-result-run-log-deregistration)) and throws the other logs away. The answer to a repeated batch has no such list. After one, the connector uploads every log it has for that batch, and the server keeps the ones it wants.

| Event | Required fields | Notes |
|---|---|---|
| `RUN_STARTED` | `runId`, `jobKey`, `startedAt`, `trigger.type` | `trigger.commandId` for a manual run that someone asked for in Jobplane. Without it, the app started the run itself. `scheduledFor` says when a run of a cron job was due. Without it, a double run of that job isn't noticed ([§10.3](#103-double-runs)) |
| `RUN_FINISHED` | `runId`, `jobKey`, `startedAt`, `finishedAt`, `durationMs`, `status` (`SUCCEEDED`, `FAILED` or `INTERRUPTED`) | `durationMs` comes from a monotonic clock. `endReason` for anything but success: `EXCEPTION`, `EXIT_CODE`, `OOM_KILLED`, `EVICTED`, `DEADLINE_EXCEEDED`, `BACKOFF_LIMIT`, `SHUTDOWN`, `CANCELLED`. `executor` (OpenTelemetry attributes) when the run executed somewhere other than the agent, such as a CronJob's pod |
| `RUN_SKIPPED` | `jobKey`, `occurredAt`, `reason` (`PAUSED`, `OVERLAP`, `MISFIRED`) | `MISFIRED`: the scheduler has dropped the run, because it was too late for it. That isn't activity, so the run is missing |
| `JOB_STATE` | `jobKey`, `appliedSeq` | Sent on change and every 10 minutes. `paused` and `schedule` say what's really in force. `schedule` is `null` unless it's another one than the job's own |
| `SERVICE_TOPOLOGY` | `service`, `maxReplicas` | Kubernetes agent only |

### 6.3 Polls

`POST /connect/v1/agents/{agentId}/polls` (scope `CONTROL`). Body: `{ "sinceSeq": 1201, "waitSeconds": 30, "maxCommands": 5 }`.

`200 OK` when there is something to do, otherwise `204 No Content` after the wait:

```json
{
  "stateSeq": 1288,
  "desiredState": [
    { "jobKey": "com.example.billing.OutboxRelay#sweep", "paused": true, "scheduleOverride": null, "seq": 1288 }
  ],
  "commands": [
    { "commandId": "0193f2c6-2222-7000-8000-000000000009", "type": "TRIGGER",
      "jobKey": "com.example.billing.InvoiceJob#closeDay", "targetRunId": null,
      "leaseExpiresAt": "2026-12-18T15:04:05Z" }
  ]
}
```

`404 AGENT_NOT_FOUND` tells the connector to register again. The server sends it when it doesn't know the instance or hasn't heard from it for 90 s ([§10.12](#1012-registering-again-outages-and-restores)).

### 6.4 Command result, run log, deregistration

| Endpoint | Body | Responses |
|---|---|---|
| `PUT /connect/v1/commands/{commandId}/result` (`CONTROL`) | `{ "status": "SUCCEEDED" \| "FAILED" \| "REJECTED", "message": "…", "runId": "…" }` | `200`; same result again: `200`; different result after completion: `409 COMMAND_ALREADY_COMPLETED`; not claimed by this agent: `404` |
| `PUT /connect/v1/runs/{runId}/log` (`INGEST`) | `{ "startedAt": "…", "content": "…", "truncated": true }` | `204`; over 64 KB: `413`. The log is stored only if the server wants it (`log_wanted`) and the run belongs to the token's environment. If not, the answer is `204` all the same, so nobody can find out which runs exist |
| `DELETE /connect/v1/agents/{agentId}` (`INGEST` or `CONTROL`) | None | `204`, also when already gone. The instance has signed off and is `GONE` at once ([§9.5](#95-instance)) |

### 6.5 Check-ins

`POST /connect/v1/check-ins` (scope `INGEST`)

```json
{ "job": "nightly-report", "service": "reporting", "status": "STARTED",
  "schedule": { "kind": "CRON", "expression": "0 2 * * *", "dialect": "UNIX", "timeZone": "America/New_York" } }
```

`202 Accepted`: `{ "runId": "0193f2c7-…" }`. Finish with `{ "job": "nightly-report", "status": "SUCCEEDED", "runId": "0193f2c7-…", "exitCode": 0 }`.

```bash
RUN_ID=$(curl -fsS -X POST "$JOBPLANE_URL/connect/v1/check-ins" \
  -H "Authorization: Bearer $JOBPLANE_TOKEN" -H "Jobplane-Protocol-Version: 1" \
  -H "Content-Type: application/json" \
  -d '{"job":"nightly-report","status":"STARTED"}' | jq -r .runId)
./nightly-report.sh && STATUS=SUCCEEDED || STATUS=FAILED
curl -fsS -X POST "$JOBPLANE_URL/connect/v1/check-ins" \
  -H "Authorization: Bearer $JOBPLANE_TOKEN" -H "Jobplane-Protocol-Version: 1" \
  -H "Content-Type: application/json" \
  -d "{\"job\":\"nightly-report\",\"status\":\"$STATUS\",\"runId\":\"$RUN_ID\"}"
```

- An unknown job is created on the first check-in, with `source_type = CHECKIN` and `reported_by = SCRIPT`. Its service comes from the body or the token's `default_service`; with neither, the response is `422`.
- If a connector has registered a job with the same key, a check-in counts as a run of that job. It changes nothing else about it, so a schedule in the check-in is ignored. The other way round, a job that a connector registers later belongs to the connector from then on.
- `JOBPLANE_URL` has to start with `https://` ([§12.2](#122-agent-tokens)).
- A schedule can be sent on any check-in, or set in the UI. Without one, the job is watched but never "missed". `timeZone` is the one that the script's own scheduler uses, usually that of the machine.
- A finish can also carry a `log`, for example the last lines of the script's output, up to 64 KB. The server cleans it and keeps it under the same rule as any other log ([§10.2](#102-sampling-decision)).
- A finish without `runId`, or with an empty one, is recorded as an instant run, and retrying it double-counts. The docs say so. The script above sends an empty one when its first call failed, so its result still arrives.

## 7. Management API contract

Base path `/api/v1`. JSON, camelCase, UPPER_SNAKE enums. The contract is `contracts/openapi/management-api.yaml`, written by hand and published with each release ([ADR-016](adr/ADR-016-api-contracts-written-by-hand.md)). An endpoint gets in when it's built, so this list is ahead of it.

**Pagination:** `?page=0&size=50&sort=lastRun.startedAt,desc` (size at most 200; sortable fields are whitelisted per resource).

```json
{ "data": [ … ], "page": { "number": 0, "size": 50, "totalElements": 812, "totalPages": 17 } }
```

**When two people change the same thing:** a pause, a new schedule or the state of an alert is a decision about what someone has just seen. So `PATCH /jobs/{id}/desired-state` and `PATCH /alerts/{id}` require `If-Match`, with the `ETag` that came with it: missing gives `428`, stale gives `412`. They change only what the request names. Otherwise, a script that pauses a job would take back a schedule that someone has changed. The `ETag` of a desired state is its number (`desired_state_seq`), and that of an alert is its status. Neither changes just because the job has reported something. Otherwise, nobody could acknowledge the alert of a job that fails every few seconds.

So this `ETag` stands only for that decision, and the rest of the answer can change without it. That's why the server never answers `304` because of it. Spring would do that by itself if the `ETag` were set through `ResponseEntity`, so the controller sets the header on the response instead.

**Every other `PATCH`** changes only the fields that are sent, and `null` takes a value away. It needs no `If-Match`, because two people who change different fields don't undo each other's work. If they change the same one, the later change counts. For a value that has to be there, such as a name, `null` gives `400`.

Its request class is a class with setters and `Optional` fields, not a record. If a field wasn't sent, Jackson doesn't call its setter, so the field is `null`. If `null` was sent, it's an empty `Optional`. In a record, both would look the same, and whoever changes one setting would delete all the others.

**Idempotency:** `POST /jobs/{id}/commands` requires `Idempotency-Key` (1–128 printable ASCII). The key is claimed by the unique `(job_id, idempotency_key)` constraint. Same key and same body returns the existing command with `200`. Same key and a different body returns `422 IDEMPOTENCY_KEY_REUSED`. Keys live as long as commands (90 days).

**Versions:** within v1, the API only grows ([§16.1](#161-versions)), so clients have to ignore fields they don't know. Every answer carries `Jobplane-Version`, the version of the replica that gave it. That's how an open page notices an upgrade ([§16.5](#165-the-ui-during-an-upgrade)). Only signed-in callers see it.

**Environments go by name,** in filters, requests and answers. `*` stands for all of them. A new role or route has to say one or the other. So if the field is missing or misspelled, the answer is `400`, and nobody gets a role in every environment by mistake.

**Who sees what:** a list holds only what belongs to environments where the caller has a role, and `totalElements` counts only that. The three exceptions are in [§12.3](#123-authorization).

**Reading the tables:** the second column names the permission that the caller needs in the environment concerned. *All* means that it has to be given for all environments. Every endpoint can also answer `400` if something in the request isn't valid, `401`, `403` or `404` ([§12.3](#123-authorization)), and `503` while the database can't be reached. The last column has only what's special to an endpoint.

**Jobs and runs** (what's only shown is in `history`, settings and removal are in `catalog`, control is in `control`)

| Method and path | Permission | Request | Response | Special errors |
|---|---|---|---|---|
| `GET /jobs` | `VIEW` | Filters: `environment`, `service`, `health`, `status`, `q`. Removed jobs are listed only with `status=REMOVED` | `Page<JobSummaryResponse>` | |
| `GET /jobs/{id}` | `VIEW` | | `JobDetailResponse` | |
| `PATCH /jobs/{id}` | `OPERATE` | `JobSettingsRequest`: owner, grace, maximum duration, concurrency, work key, muted until, and the schedule of a job that's known only from check-ins | `JobDetailResponse` | |
| `DELETE /jobs/{id}` | `OPERATE` | None. Says that the job is gone for good; its history stays ([§9.6](#96-job)) | `204` (also when already removed) | `409 JOB_IN_USE` |
| `GET /jobs/{id}/instances` | `VIEW` | `includeGone` (default `true`: gone instances from the last 7 days) | `List<JobInstanceResponse>` | |
| `GET /jobs/{id}/runs` | `VIEW` | `from`, `to`, `status`, `agentId` (one instance) | `Page<RunSummaryResponse>` | |
| `GET /jobs/{id}/stats` | `VIEW` | `from`, `to`, `step` (`MINUTE`, `HOUR`) | `List<StatsPointResponse>` | `400` if the range is too wide for the step |
| `GET /runs/{id}` | `VIEW` | | `RunDetailResponse` | |
| `GET /runs/{id}/log` | `VIEW`, in production `OPERATE` | | `RunLogResponse` | |
| `GET /jobs/{id}/desired-state` | `VIEW` | | `DesiredStateResponse` (with convergence) | |
| `PATCH /jobs/{id}/desired-state` | `OPERATE` | `DesiredStateRequest`, `If-Match` | `DesiredStateResponse` | `409 CAPABILITY_NOT_SUPPORTED`, `412`, `422 INVALID_SCHEDULE`, `428` |
| `POST /jobs/{id}/commands` | `OPERATE` | `CommandRequest`, `Idempotency-Key` | `202 CommandResponse` (`200` on replay) | `409 CAPABILITY_NOT_SUPPORTED`, `409 NO_LIVE_AGENT`, `409 INSTANCE_NOT_AVAILABLE`, `409 RUN_IN_PROGRESS`, `422 IDEMPOTENCY_KEY_REUSED` |
| `GET /commands/{id}` | `VIEW` | | `CommandResponse` | |

**Alerts and where they go** (`alerting`; messages, channels and routes are in `notification`)

| Method and path | Permission | Request | Response | Special errors |
|---|---|---|---|---|
| `GET /alerts` | `VIEW` | Filters: `status`, `environment`, `service`, `type` | `Page<AlertResponse>` | |
| `GET /alerts/{id}` | `VIEW` | | `AlertResponse` | |
| `PATCH /alerts/{id}` | `OPERATE` | `AlertUpdateRequest` (`status`: `ACKNOWLEDGED` or `RESOLVED`), `If-Match` | `AlertResponse` | `409 INVALID_TRANSITION`, `412`, `428` |
| `GET /alerts/{id}/deliveries` | `VIEW` | | `Page<DeliveryResponse>`: each message about this alert, with its channel, status, tries and last error | |
| `GET /notification-channels` | `AUDIT` | | `Page<ChannelResponse>`: name, type, whether it's switched on, and the number of a missing key ([§12.5](#125-secrets-at-rest)). Never its settings | |
| `POST /notification-channels` | `MANAGE`, all | `ChannelRequest` | `201 ChannelResponse` | `409 ALREADY_EXISTS` |
| `PATCH /notification-channels/{id}` | `MANAGE`, all | `ChannelUpdateRequest`: name, switched on or off, settings. A setting that's left out stays as it is. The type can't change | `ChannelResponse` | `409 ALREADY_EXISTS` |
| `DELETE /notification-channels/{id}` | `MANAGE`, all | None. See below | `204` | `409 CHANNEL_IN_USE` |
| `POST /notification-channels/{id}/test-deliveries` | `MANAGE`, all | None. Sends a test message at once | `200 TestDeliveryResponse`: `SENT`, or `FAILED` with the kind of problem | |
| `GET /notification-routes` | `AUDIT` | Filters: `environment`, `channelId` | `Page<RouteResponse>` | |
| `POST /notification-routes` | `MANAGE` | `RouteRequest` | `201 RouteResponse` | `409 ALREADY_EXISTS` |
| `DELETE /notification-routes/{id}` | `MANAGE` | None. There's no `PATCH`: add the new route first, and then delete the old one | `204` | |

**Environments, services and instances** (`catalog`; services are in `history`, because their list adds up jobs and alerts)

| Method and path | Permission | Request | Response | Special errors |
|---|---|---|---|---|
| `GET /environments` | `VIEW` | | `Page<EnvironmentResponse>` | |
| `POST /environments` | `MANAGE`, all | `EnvironmentRequest` | `201 EnvironmentResponse` | `409 ALREADY_EXISTS` |
| `PATCH /environments/{id}` | `MANAGE`, all | `EnvironmentUpdateRequest`: display name, and whether it's production. The name can't change, because scripts and webhooks rely on it | `EnvironmentResponse` | |
| `DELETE /environments/{id}` | `MANAGE`, all | None. See below | `204` | `409 ENVIRONMENT_IN_USE` |
| `GET /services` | `VIEW` | Filters: `environment`, `q` | `Page<ServiceSummaryResponse>`: jobs by health, open alerts, live instances, last heard from | |
| `GET /agents` | `VIEW` | Filters: `environment`, `service`, `status` | `Page<AgentResponse>`: attributes, connector and its version, protocol version, status, clock skew, registered, last heard from and signed off | |

**Who may do what** (`access`; the audit trail is in `audit`)

| Method and path | Permission | Request | Response | Special errors |
|---|---|---|---|---|
| `GET /me` | None, only signed in | | `CallerResponse`: the caller's email address or `sub`, groups and roles | |
| `GET /agent-tokens` | `AUDIT` | Filter: `environment` | `Page<AgentTokenResponse>`: name, first characters, scopes, who created it, when it was last used, and when it runs out or was revoked. Never the token | |
| `POST /agent-tokens` | `MANAGE` | `AgentTokenRequest` | `201 AgentTokenCreatedResponse` (full token, shown once) | |
| `DELETE /agent-tokens/{id}` | `MANAGE` | None. Revokes the token | `204` (also when already revoked) | |
| `GET /role-bindings` | `AUDIT` | Filters: `environment`, `subject` | `Page<RoleBindingResponse>`. The admins from the settings are in it too, marked as such | |
| `POST /role-bindings` | `MANAGE` | `RoleBindingRequest` | `201 RoleBindingResponse` | `409 ALREADY_EXISTS` |
| `DELETE /role-bindings/{id}` | `MANAGE` | | `204` | |
| `POST /sign-outs` | `MANAGE`, all | `SignOutRequest`: an email address. Ends all sign-ins of that person ([§12.8](#128-how-long-a-sign-in-lasts)) | `204` (also when they aren't signed in) | |
| `GET /audit-events` | `AUDIT` | Filters: `environment`, `actor`, `action`, `targetType`, `targetId`, `from`, `to`. Without `from`, it's the last 30 days | `Page<AuditEventResponse>` | |

**Deleting a channel or an environment.** In both cases, the foreign keys in the database decide, so nothing can slip in between a check and the deletion:

- **A channel** can't be deleted while a route names it, so no alert loses its channel unnoticed. The records of its messages go with it, also those of messages that are still waiting. To keep them, switch the channel off instead.
- **An environment** can be deleted only if nothing has ever belonged to it, for example because its name has a typo. The audit entries about the environment itself don't stand in the way ([§10.13](#1013-audit-trail)). One that's no longer used stays, and its history with it.

**What a run's page can't show.** `RunDetailResponse.log` says `STORED`, `NOT_KEPT` (the server didn't want it, because it had enough runs of this job from those 10 minutes, [§10.2](#102-sampling-decision)) or `MISSING` (the app keeps no logs, the run was lost, the log never arrived, or its 14 days are over). For a job that runs more than once a minute, most runs don't even have a row. `GET /runs/{id}` answers `404` for them, and the UI says that only a few runs of this job are kept.

Representative records:

```java
public record JobSummaryResponse(UUID id, String environment, String service, String jobKey, String displayName,
        ScheduleResponse schedule, JobHealth health, @Nullable LastRun lastRun,
        @Nullable Instant nextExpectedAt, boolean paused, Set<Capability> capabilities, @Nullable String owner) { }

/** The latest run of a job, in all its instances or in one of them. */
public record LastRun(UUID runId, RunStatus status, @Nullable EndReason endReason, Instant startedAt,
        @Nullable Instant finishedAt) { }

/** Changes only what's sent. {@code null} as the schedule brings back the app's own. */
@Getter
@Setter
public class DesiredStateRequest {
    private Optional<@NotNull Boolean> paused;
    private Optional<@Size(max = 128) String> scheduleOverride;
}

public record DesiredStateResponse(UUID jobId, boolean paused, @Nullable String scheduleOverride, long seq,
        Convergence convergence) {
    public record Convergence(int instances, int applied, List<InstanceState> notApplied) { }
    public record InstanceState(UUID agentId, String host, @Nullable Long appliedSeq, @Nullable String reason) { }
}

/** {@code targetAgentId} pins a TRIGGER to one instance; it needs the TARGETED_TRIGGER capability on that instance. */
public record CommandRequest(@NotNull CommandType type, @Nullable UUID targetRunId, @Nullable UUID targetAgentId) { }

public record JobInstanceResponse(UUID agentId, String shortId, String host, Map<String, String> attributes,
        AgentStatus state, Instant lastSeenAt, @Nullable Instant deregisteredAt, Set<Capability> capabilities,
        @Nullable UntrackedReason untrackedReason, boolean desiredStateApplied, @Nullable RunningRun runningNow,
        @Nullable LastRun lastRun, InstanceCounts counts) {
    public record RunningRun(UUID runId, Instant startedAt, Duration runningFor, TriggerType trigger) { }
    public record InstanceCounts(int runs, int failures, int lost, int interrupted) { }
}

public record CommandResponse(UUID id, UUID jobId, CommandType type, CommandStatus status, String requestedBy,
        Instant createdAt, @Nullable Instant completedAt, @Nullable String resultMessage, @Nullable UUID resultingRunId) { }

public record EnvironmentRequest(@NotNull @Pattern(regexp = "[a-z0-9][a-z0-9-]{0,62}") String name,
        @NotBlank @Size(max = 128) String displayName, @NotNull Boolean production) { }

public record AgentTokenRequest(@NotNull @Pattern(regexp = "[a-z0-9][a-z0-9-]{0,62}") String environment,
        @NotBlank @Size(max = 128) String name, @NotEmpty Set<TokenScope> scopes,
        @Size(max = 128) @Nullable String defaultService, @Future @Nullable Instant expiresAt) { }

/** {@code environment} is a name, or "*" for all of them. */
public record RoleBindingRequest(@NotNull SubjectType subjectType, @NotBlank @Size(max = 256) String subject,
        @NotNull Role role, @NotBlank String environment, @Size(max = 256) @Nullable String description) { }

/** {@code environment} is a name, or "*" for all of them. A {@code service} needs the name of its environment. */
public record RouteRequest(@NotBlank String environment, @Size(max = 128) @Nullable String service,
        @NotNull Severity minSeverity, @NotNull UUID channelId) { }

/** Which settings a channel needs depends on its type, see below. */
public record ChannelRequest(@NotBlank @Size(max = 128) String name, @NotNull ChannelType type,
        @NotNull Boolean enabled, @NotEmpty Map<String, Object> settings) { }

public record PageResponse<T>(List<T> data, PageMeta page) {
    public record PageMeta(int number, int size, long totalElements, int totalPages) { }
}
```

**What a channel needs** depends on its type. The settings are never returned, not even to whoever entered them:

| Type | Settings |
|---|---|
| `SLACK`, `DISCORD` | `webhookUrl` |
| `EMAIL` | `host`, `port` (587 or 465), `username`, `password`, `from`, `to` (a list of addresses) |
| `WEBHOOK` | `url`, and `signingSecret` with at least 32 characters ([§12.6](#126-outbound-calls)) |

If the key for the stored settings is missing ([§12.5](#125-secrets-at-rest)), the server can't read them. They then count as empty, so a `PATCH` has to send all of them.

## 8. Error handling

One `@RestControllerAdvice` in `shared.exception` turns every error into RFC 9457 `application/problem+json`. Connector and management APIs share it. Errors in the security filters come up before any controller runs, so the filters pass them on to it through Spring's `HandlerExceptionResolver`. Another filter, in front of all others, does the same for a lost database. Sign-ins are in there too, so nobody can tell who's asking, and people would get a `500` instead of the `503`.

```json
{
  "type": "urn:jobplane:problem:capability-not-supported",
  "title": "Capability not supported",
  "status": 409,
  "detail": "Job billing/ledger-export does not support RESCHEDULE.",
  "code": "CAPABILITY_NOT_SUPPORTED",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "errors": [ { "field": "scheduleOverride", "message": "…" } ]
}
```

| Exception | Status | `code` |
|---|---|---|
| `MethodArgumentNotValidException`, `ConstraintViolationException`, malformed JSON | 400 | `VALIDATION_FAILED` |
| Unsupported `Jobplane-Protocol-Version` | 400 | `UNSUPPORTED_PROTOCOL_VERSION` (includes supported versions) |
| Missing or invalid credentials | 401 | `UNAUTHENTICATED` |
| `AccessDeniedException` (when it's `403` and when `404`: [§12.3](#123-authorization)) | 403 | `FORBIDDEN` |
| `ResourceNotFoundException` (also for whatever belongs to an environment that the caller or the token has nothing to do with) | 404 | `NOT_FOUND`, `AGENT_NOT_FOUND` |
| `CapabilityNotSupportedException` | 409 | `CAPABILITY_NOT_SUPPORTED` |
| `NoLiveAgentException` | 409 | `NO_LIVE_AGENT` |
| `RunInProgressException` | 409 | `RUN_IN_PROGRESS` |
| `InstanceNotAvailableException` (chosen instance not active, or it doesn't report the job) | 409 | `INSTANCE_NOT_AVAILABLE` |
| `ResourceInUseException` (removing a job that a live instance still has, or deleting a channel or an environment that's still needed) | 409 | `JOB_IN_USE`, `CHANNEL_IN_USE`, `ENVIRONMENT_IN_USE` |
| `ResourceAlreadyExistsException` (the name is taken, or there's already the same role or route; a unique constraint decides) | 409 | `ALREADY_EXISTS` |
| `InvalidStateTransitionException` | 409 | `INVALID_TRANSITION`, `COMMAND_ALREADY_COMPLETED` |
| `BatchOutOfOrderException` (a later batch of this instance is already stored) | 409 | `BATCH_OUT_OF_ORDER` |
| `VersionMismatchException` | 412 | `PRECONDITION_FAILED` |
| `PayloadTooLargeException` (a body over 1 MB, or a run log over 64 KB) | 413 | `PAYLOAD_TOO_LARGE` |
| `IdempotencyKeyReusedException` | 422 | `IDEMPOTENCY_KEY_REUSED` |
| `InvalidScheduleException` | 422 | `INVALID_SCHEDULE` |
| Missing `If-Match` | 428 | `PRECONDITION_REQUIRED` |
| `RequestNotPermitted` (rate limit) | 429 + `Retry-After` | `RATE_LIMITED` |
| `DataAccessResourceFailureException`, `QueryTimeoutException`, `CannotCreateTransactionException`, `TransactionTimedOutException` (the database can't be reached or is too slow, [§10.15](#1015-database-time-limits)) | 503 + `Retry-After` | `SERVICE_UNAVAILABLE` |
| Any other exception caused by an `SQLException` whose state starts with `08`, or is `25P03` or `25006` ([§10.15](#1015-database-time-limits)) | 503 + `Retry-After` | `SERVICE_UNAVAILABLE` |
| `PessimisticLockingFailureException` (a deadlock or a busy lock that three tries didn't get past, [§10.14](#1014-lock-order-and-deadlocks)) | 503 + `Retry-After` | `SERVICE_UNAVAILABLE` |
| `AuthenticationServiceException`, `JwtDecoderInitializationException` (the identity provider's keys can't be loaded, [§12.7](#127-when-the-identity-provider-is-down)) | 503 + `Retry-After` | `SERVICE_UNAVAILABLE` |
| Spring's own exceptions for a request that fits no endpoint: an unknown path, a wrong method or content type, an ID that isn't a UUID | 404, 405, 415, 400 | `NOT_FOUND`, `METHOD_NOT_ALLOWED`, `UNSUPPORTED_MEDIA_TYPE`, `VALIDATION_FAILED` |
| Anything else | 500 | `INTERNAL_ERROR` (no message, no stack trace; logged at error with the trace ID, and counted in `jobplane.api.errors`) |

**`503` and `500` mean different things to a connector.** It sends a batch again for as long as the answer is `503`, but drops it after ten answers of `500` ([§11.1](#111-connector-core)). So every problem that can go away by itself has to end as a `503`. `CannotCreateTransactionException` is easy to miss: it isn't a `DataAccessException`, but it's what a database outage looks like at the start of a transaction.

## 9. State machines

### 9.1 Run

```mermaid
stateDiagram-v2
    [*] --> RUNNING: RUN_STARTED
    [*] --> SKIPPED: RUN_SKIPPED
    RUNNING --> SUCCEEDED: finished ok
    RUNNING --> FAILED: exception, non-zero exit, killed
    RUNNING --> INTERRUPTED: shutdown or cancel
    RUNNING --> LOST: its instance silent for 90 s
    LOST --> SUCCEEDED: late report ok
    LOST --> FAILED: late report error
    LOST --> INTERRUPTED: late report of shutdown
    SUCCEEDED --> [*]
    FAILED --> [*]
    INTERRUPTED --> [*]
    SKIPPED --> [*]
```

| Status | Meaning | End reasons |
|---|---|---|
| `RUNNING` | In progress on a known instance | |
| `SUCCEEDED` | Finished without error | |
| `FAILED` | The job itself failed, or was killed by the platform | `EXCEPTION`, `EXIT_CODE`, `OOM_KILLED`, `EVICTED`, `DEADLINE_EXCEEDED`, `BACKOFF_LIMIT` |
| `INTERRUPTED` | Stopped from outside while healthy: the instance shut down, or someone cancelled the run | `SHUTDOWN`, `CANCELLED` |
| `LOST` | No outcome known: the instance stopped reporting mid-run (crash, out-of-memory kill, network loss), the report of the run's end was lost, or a check-in never finished | `INSTANCE_SILENT`, `NO_REPORT` |
| `SKIPPED` | Never started: the job was paused (`PAUSED`), its previous run was still going (`OVERLAP`), or the scheduler dropped it because it was too late (`MISFIRED`). A run of the last kind is also noticed as a missed one ([§10.5](#105-missed-runs)). So far, skips are only counted, and none gets a row of its own ([§17](#17-open-items-for-the-specs)) | |

A `RUN_FINISHED` that arrives before its `RUN_STARTED` creates the terminal row directly. A late `RUN_STARTED` never overwrites a terminal status. A late report on a `LOST` run replaces `LOST` with the real outcome. `FAILED_RUN` counts `FAILED` and `LOST` runs as failures; `INTERRUPTED` runs don't count, so deploys and cancels don't raise alerts.

### 9.2 Command

```mermaid
stateDiagram-v2
    [*] --> PENDING: requested
    PENDING --> CLAIMED: an agent's poll claims it
    PENDING --> EXPIRED: not claimed within 10 minutes
    CLAIMED --> SUCCEEDED: result ok, or its run arrives
    CLAIMED --> FAILED: result error
    CLAIMED --> REJECTED: agent cannot apply it
    CLAIMED --> UNKNOWN: lease ends without a result
    UNKNOWN --> SUCCEEDED: a run tagged with this commandId arrives
```

### 9.3 Alert

```mermaid
stateDiagram-v2
    [*] --> OPEN: FindingRaised
    OPEN --> ACKNOWLEDGED: operator acknowledges
    OPEN --> RESOLVED: FindingCleared or operator
    ACKNOWLEDGED --> RESOLVED: FindingCleared or operator
    RESOLVED --> [*]
```

A finding that returns after resolution opens a new alert. Manual resolution of a finding that is still active is allowed, and it re-opens on the next evaluation that still sees the condition.

**Late events.** An event that has to be tried again ([§10.17](#1017-internal-events-that-arent-handled)) can arrive after a newer one. So before `AlertService` opens or resolves an alert, it locks the job or the service, and asks `ActiveFindings` in `detection` whether the problem is still there:

- **`FindingRaised`, but the problem is over:** the alert is opened and resolved in one go. It's on record, people get both messages, and it doesn't stay open forever.
- **`FindingCleared`, but the problem is back:** nothing happens, because the open alert is right.

### 9.4 Desired-state convergence

For each job, convergence is computed from `agent_job_state` rows of `ACTIVE` agents: an instance has applied the state when `applied_state_seq = job.desired_state_seq` and its actual values match. A job that nobody has changed in Jobplane has number 0 and nothing to apply. A higher `applied_state_seq` means the database lost that change, so the instance isn't up to date and has to register again ([§10.12](#1012-registering-again-outages-and-restores)). If an instance applied a sequence but later reports different actual values twice in a row, its reason is "reverted by another controller" ([HLD §13](architecture.md#13-gitops-interplay)).

### 9.5 Instance

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: registers
    ACTIVE --> SILENT: no contact for 90 s
    ACTIVE --> GONE: signs off
    SILENT --> ACTIVE: registers again
    SILENT --> GONE: signs off, or silent for 24 h
    GONE --> ACTIVE: registers again
    GONE --> [*]: deleted after 7 days
```

| Status | Meaning |
|---|---|
| `ACTIVE` | Registered, and in contact during the last 90 s. Only these count as *live*: as copies of a job, for taking commands, and for showing whether a setting has been applied |
| `SILENT` | Not heard from for 90 s, because it crashed, hangs or lost its network. The runs it was executing end as `LOST` ([§10.7](#107-agent-liveness-and-silent-services)) |
| `GONE` | Treated as finished, for one of two reasons: its app shut down and it signed off (`deregistered_at` is set), or it stayed silent for 24 hours (`deregistered_at` is null). The Instances tab shows which |

**A clean shutdown goes straight to `GONE`,** never through `SILENT`. `DELETE /connect/v1/agents/{agentId}` does two things in one transaction, in this order ([§10.14](#1014-lock-order-and-deadlocks)):

1. It sets `status = 'GONE'` and `deregistered_at = now`.
2. It ends the runs that the connector didn't report as finished, as `INTERRUPTED` (`SHUTDOWN`). The runs of an instance with `runsElsewhere` stay in flight, because they go on without it. For a Kubernetes agent, these are the pods.

After that the instance is treated like one whose registration ran out ([§10.12](#1012-registering-again-outages-and-restores)), and a poll it left open can't claim a command any more ([§10.9](#109-command-claim-and-expiry)). Registering again makes it `ACTIVE`, clears `deregistered_at` and sets `registered_at` to now.

A live instance that only sends a changed job list keeps its `registered_at`. The checks for missed runs ([§10.5](#105-missed-runs)) and for missing locks ([§10.3](#103-double-runs)) count from it. Otherwise, an app that changes its jobs all the time would never be reported.

### 9.6 Job

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: registered, or first check-in
    ACTIVE --> STALE: no instance has it any more
    STALE --> ACTIVE: reported again
    ACTIVE --> REMOVED: an operator removes it, or its app deletes it
    STALE --> REMOVED: an operator removes it
    REMOVED --> ACTIVE: reported again
```

| Status | Meaning | Checked for missed runs |
|---|---|---|
| `ACTIVE` | An instance has it, or a script checks in for it | Yes |
| `STALE` | No instance heard from in the last 24 hours has it. A check-in job never becomes stale, because it doesn't belong to an instance | Yes |
| `REMOVED` | An operator said that it's gone for good (`DELETE /api/v1/jobs/{id}`), or its app has deleted it | No |

**Why a stale job is still checked.** Jobplane can't know whether a job disappeared on purpose. If a release drops a monthly job by accident, nothing runs at the end of the month, and that's exactly what `MISSED_RUN` is for. The alert says that no instance has the job any more, so whoever gets it can fix the release or remove the job. The price is one alert for a job that was dropped or renamed on purpose, unless someone removes it before it's due again.

**If the app itself deletes a job,** it becomes `REMOVED` without an operator. That's the case when a live instance registers again without a job that it had before, and no other live instance has this job. Some apps create and delete jobs while they're running, for example for a weekly report that someone has ordered, and nobody wants an alert about each of them. Two cases are different, and such a job is still checked:

- **A new release without the job:** its instances never had the job, so nobody can tell whether it was dropped on purpose.
- **An instance with `runsElsewhere`:** a wrong change in Git can delete a CronJob too.

**Removing a job:**

- **Only when no live instance has it.** Otherwise the answer is `409 JOB_IN_USE`: take the job out of the app first, or pause it. The server locks the job's row before it looks for instances, so a registration at the same moment can't be missed.
- **Its alerts close.** `catalog` publishes `JobRemoved`. If the job is still removed when that event is handled, `detection` clears its findings and sets its `next_check_at` to null, so the evaluator no longer picks it up. Without that condition, a late event could switch off the checks of a job that has come back. If it was the last job in the service that a group of instances reports, that group no longer counts as silent ([§10.7](#107-agent-liveness-and-silent-services)). So a retired service doesn't keep `SERVICE_SILENT` open.
- **Its history stays,** and so do its settings. The job list leaves it out.
- **It comes back by itself** when an instance registers it or a script checks in for it again. It keeps the settings it had, including a pause, and is checked from that moment on, like a new job ([§10.5](#105-missed-runs)).

Becoming stale is an hourly step in `maintenance`, which asks `catalog` to run it:

```sql
WITH unused AS (
    SELECT j.id
    FROM job j
    WHERE j.status = 'ACTIVE' AND j.reported_by <> 'SCRIPT'
      AND NOT EXISTS (
          SELECT 1
          FROM agent_job_state s
          JOIN agent a ON a.id = s.agent_id
          WHERE s.job_id = j.id AND a.last_seen_at > :now - make_interval(secs => :goneAfterSeconds))
    FOR NO KEY UPDATE OF j SKIP LOCKED -- leaves out a job that's being registered right now
)
UPDATE job j
SET status = 'STALE', version = j.version + 1
FROM unused
WHERE j.id = unused.id
RETURNING j.id;                        -- one JobStale event for each
```

## 10. Algorithms

### 10.1 Event batch ingest

```text
handle(principal, request):
    require agent belongs to principal.environment (else 404 AGENT_NOT_FOUND)
    enforce the size of the body (413), the number of events and the protocol version (400)
    in one transaction, tried again after a deadlock:               -- §10.14
        claimed = store batchSeq if it's higher than the last one   -- statement below
        if not claimed:
            if stored batchSeq > request batchSeq: return 409 BATCH_OUT_OF_ORDER
            return stored hash == request hash ? 202 {duplicate} : 422 IDEMPOTENCY_KEY_REUSED
        jobs = one query: agent_job_state JOIN job for this agent, keyed by jobKey
        for each SERVICE_TOPOLOGY event, by service name: update service.max_replicas_hint, replicas_hint_at
        JobLocks.lock(the jobs in the batch + the representatives of their work groups)              -- §10.14
        activity = the job_activity rows of the batch's jobs        -- read once they're locked
        acc = new RollupAccumulator()
        inst = new InstanceAccumulator()                            -- per (agent, job): last runs and counters
        reRegister = the agent's registration ran out               -- §10.12
        for each other event, in order:
            if a required field is missing or has an unknown value:
                reject it (INVALID_EVENT); next event               -- §6
            if a run event happened more than 7 days ago or more than 5 minutes from now:
                reject it (TIMESTAMP_OUT_OF_RANGE); next event      -- §6
            if it names a job that isn't in jobs: reject it (UNKNOWN_JOB); reRegister = true; next event
            if it reports a run that belongs to another job:
                reject it (INVALID_EVENT); next event               -- nobody can end a run of another environment
            isKnownJob = it didn't happen before job.first_seen_at  -- older runs fill the history, but raise no alerts
            RUN_STARTED:
                if the run has a row that isn't RUNNING: next event -- a repeat, or its end arrived first
                isNew = INSERT run_in_flight ON CONFLICT (run_id) DO UPDATE SET agent_id
                        WHERE the job is the same                   -- a standby takes over the runs it watches
                if not isNew: next event                            -- a repeat changes nothing else
                if job.frequencyClass == NORMAL: upsert run (status RUNNING, kept_because ALWAYS, log_wanted false)
                update job_activity.last_started_at, and last_scheduled_activity_at when trigger is SCHEDULE
                if isKnownJob: detection.onRunStarted(signal)       -- §10.3, recovery of MISSED_RUN; signal includes what inst has so far
                inst.started(agent, job, event)                     -- only now, so the rules still see the run before this one
            RUN_FINISHED:
                open = DELETE FROM run_in_flight WHERE run_id = ? AND job_id = ? RETURNING *
                isTooOld = it started before the oldest day kept    -- no row, no totals and no log, see below
                if isTooOld and open is empty: next event           -- could be a repeat
                previous = open is empty ? the status of the run's row, if it has one : none
                if previous is SUCCEEDED, FAILED or INTERRUPTED: next event         -- a repeat changes nothing
                if not isTooOld:
                    choice = samplingPolicy.decide(job, activity, event)            -- §10.2
                    if choice.keepsRow or previous exists: upsertRun(event, choice)
                    if choice.keepsLog: logsWanted.add(runId)
                    if previous == LOST: acc.moveFromLost(job, minute(startedAt), event)
                    else: acc.addRun(job, minute(startedAt), event)
                inst.finished(agent, job, open, event)              -- end, last status, end reason, counters. open says whether it was a scheduled run
                update job_activity: last_finished_at, last_outcome, consecutive counters, observed_runs
                if isKnownJob: detection.onRunFinished(signal)      -- failure, overrun recovery
            RUN_SKIPPED:
                acc.addSkip(job, minute(occurredAt))
                if reason != MISFIRED: update last_scheduled_activity_at        -- a dropped run stays missing (§10.5)
            JOB_STATE:
                upsert agent_job_state actual values and applied_state_seq; set reported_next_fire_at
                if paused or schedule has changed since this instance's last report: start the checks anew   -- §10.5
                if appliedSeq > job.desired_state_seq: reRegister = true    -- the database lost that change
        rollupRepository.upsertAll(acc)                             -- one statement per (job, minute)
        instanceRepository.applyAll(inst)                           -- one update per (agent, job), not per run
    return 202 {accepted, rejected, reRegister, logsWanted}
```

Claiming a batch:

```sql
INSERT INTO ingest_batch AS b (agent_id, batch_seq, request_hash, received_at)
VALUES (:agentId, :batchSeq, :requestHash, :now)
ON CONFLICT (agent_id) DO UPDATE SET
    batch_seq = EXCLUDED.batch_seq, request_hash = EXCLUDED.request_hash, received_at = EXCLUDED.received_at
WHERE b.batch_seq < EXCLUDED.batch_seq;        -- no row changed: this batch or a later one is already stored
```

If the same batch arrives twice at the same moment, the second one waits here until the first is saved, then counts as a repeat.

`acc.moveFromLost` subtracts one from `lost` and adds the run to its real outcome in the same minute bucket, so a run reported late is counted once. Lost runs have no known duration, so they stay out of the histogram until a late report supplies one.

Rollups count each run once: `NORMAL` runs through the run row's first terminal transition, `HIGH` runs through batch idempotency. A `HIGH` run that the server has already ended has a row as well, so a late report for it goes through that row and is moved, not counted again. In-app connectors never replay history. The Kubernetes agent reports its Jobs again after a restart, but CronJobs are always `NORMAL` (their minimum period is one minute), so these repeats hit the run-row check.

**Repeats, old runs and very long runs:**

- **A repeat changes nothing,** except which agent watches a run that's still going. The Kubernetes agent reports its Jobs again after a restart. Without this rule, an old failure could open its alert again, and an old start could close a `MISSED_RUN` that's real.
- **Runs from before Jobplane knew the job** fill the history, but raise no alerts. Otherwise a new install would begin with alerts about last week. What counts is when the event happened, so a run that was already going at the install and fails afterwards does raise one.
- **The `last_…` columns only move forward,** so a late report never hides a newer run.
- **A run that started before the oldest day still kept** has no partition to go to, for example after running for more than 30 days (`retention.runs`). Its end gets no row, no totals and no log. It still ends the run in flight, updates the latest state, and the rules see it. If no such run is in flight, the event is ignored, because without a row the server can't tell a repeat from a new report. Each table is checked against its own retention.

Run upsert:

```sql
INSERT INTO run AS r (id, started_at, job_id, agent_id, scheduled_for, finished_at, duration_ms, status, end_reason, trigger_type,
                      command_id, exit_code, error_type, error_message, host, executor, trace_id, kept_because, log_wanted)
VALUES (:id, :startedAt, :jobId, :agentId, :scheduledFor, :finishedAt, :durationMs, :status, :endReason, :triggerType,
        :commandId, :exitCode, :errorType, :errorMessage, :host, :executor, :traceId, :keptBecause, :logWanted)
ON CONFLICT (id, started_at) DO UPDATE SET
    status        = CASE WHEN r.status IN ('SUCCEEDED', 'FAILED', 'INTERRUPTED') THEN r.status ELSE EXCLUDED.status END,
    end_reason    = CASE WHEN r.status IN ('SUCCEEDED', 'FAILED', 'INTERRUPTED') THEN r.end_reason ELSE EXCLUDED.end_reason END,
    executor      = COALESCE(r.executor, EXCLUDED.executor),
    finished_at   = COALESCE(r.finished_at, EXCLUDED.finished_at),
    duration_ms   = COALESCE(r.duration_ms, EXCLUDED.duration_ms),
    exit_code     = COALESCE(r.exit_code, EXCLUDED.exit_code),
    error_type    = COALESCE(r.error_type, EXCLUDED.error_type),
    error_message = COALESCE(r.error_message, EXCLUDED.error_message),
    kept_because  = CASE WHEN r.kept_because = 'ALWAYS' THEN r.kept_because ELSE EXCLUDED.kept_because END,
    log_wanted    = r.log_wanted OR EXCLUDED.log_wanted       -- a late RUN_STARTED must not turn it off
WHERE r.job_id = EXCLUDED.job_id;                             -- a run never changes its job
```

The status of the row (`SELECT status FROM run WHERE id = :id AND started_at = :startedAt`) is only needed when there was no run in flight to delete. If it's `LOST`, the server has ended the run itself, so the late report moves its count instead of adding one. If it's any other final status, the report is a repeat. The row needs no lock of its own, because the job's lock covers it ([§10.14](#1014-lock-order-and-deadlocks)).

Rollup upsert:

```sql
INSERT INTO run_rollup_minute AS r (job_id, bucket, runs, failures, lost, interrupted, skipped, manual_runs,
                                    duration_sum_ms, duration_max_ms, duration_hist)
VALUES (:jobId, :bucket, :runs, :failures, :lost, :interrupted, :skipped, :manualRuns,
        :durationSumMs, :durationMaxMs, :durationHist)
ON CONFLICT (job_id, bucket) DO UPDATE SET
    runs            = r.runs + EXCLUDED.runs,               -- every terminal run, whatever its outcome
    failures        = r.failures + EXCLUDED.failures,
    lost            = r.lost + EXCLUDED.lost,               -- may be negative when a late report arrives
    interrupted     = r.interrupted + EXCLUDED.interrupted,
    skipped         = r.skipped + EXCLUDED.skipped,
    manual_runs     = r.manual_runs + EXCLUDED.manual_runs,
    duration_sum_ms = r.duration_sum_ms + EXCLUDED.duration_sum_ms,
    duration_max_ms = GREATEST(r.duration_max_ms, EXCLUDED.duration_max_ms),
    duration_hist   = add_int_arrays(r.duration_hist, EXCLUDED.duration_hist);
```

### 10.2 Sampling decision

Out of every 10 minutes, the server picks a few runs of each job: the first 3 that failed or were interrupted, the first 3 that were slow, and 1 that went normally. It always picks a manual run, because someone is waiting for the result.

| Jobs | Every run | Only picked runs |
|---|---|---|
| `NORMAL`: at most once a minute | Counted in the totals, and has a row | Keep their log |
| `HIGH`: more often than that | Counted in the totals | Have a row, and keep their log |

```text
decide(job, activity, finished) -> Choice(keepsRow, keepsLog, keptBecause):
    kind = finished.trigger == MANUAL               ? MANUAL
         : finished.status in (FAILED, INTERRUPTED) ? FAILURE
         : activity.learnedP95 != null
           and finished.durationMs > 2 * learnedP95 ? SLOW
         : SAMPLE
    if activity.sampleWindowStart == null
       or finished.startedAt - sampleWindowStart >= sampleWindow (10 min):
        activity.sampleWindowStart = finished.startedAt; activity.kept… = 0
    isPicked = kind == MANUAL or activity.kept(kind) < limit(kind)       -- FAILURE 3, SLOW 3, SAMPLE 1
    if isPicked and kind != MANUAL: activity.kept(kind) += 1
    isNormal = job.frequencyClass == NORMAL
    return Choice(keepsRow    = isNormal or isPicked,
                  keepsLog    = isPicked and finished.startedAt is within the days that logs are kept for,
                  keptBecause = isNormal ? ALWAYS : kind)
```

- **Why failures have a limit too.** A job that fails every 5 seconds on two instances would leave about 35,000 rows and 570 MB of logs a day. If a database that all frequent jobs need went down, all 500 of them would do that at the same time. That's 12 GB of logs an hour, more than the whole reserve on the disk ([HLD §11](architecture.md#11-non-functional-requirements-and-capacity)). With the limit, a job leaves at most 432 failed rows and 7 MB of their logs a day.
- **Nothing is missing from the numbers.** The totals, the failure rate and the alerts count every run, picked or not.
- **Which logs exist** is up to the app. By default, a connector only has those of failed runs. With `jobplane.logs.capture=ALL` it has all of them, and the server then also takes the picked slow and normal ones. A job whose runs are at least 10 minutes apart keeps every log that way.
- **The window only moves forward.** A run that's reported late counts in the current window. So what connectors send after an outage can't start a new window again and again.
- **Repeats don't use up the limit,** because they're sorted out before ([§10.1](#101-event-batch-ingest)). Runs that the server ends itself aren't part of it. They always have a row ([§10.6](#106-overruns-and-lost-runs)).

`frequencyClass` is `HIGH` when the schedule's period is under 60 s (interval jobs, and cron expressions with seconds), computed at registration from two consecutive expected starts.

### 10.3 Double runs

Jobplane detects double runs and never provides the lock that prevents them ([ADR-012](adr/ADR-012-detect-double-runs-app-owns-locking.md)). Jobs with `concurrency = ALLOWED` are left out of every check below.

**Detection (`DUPLICATE_RUN`).** `DuplicateRunRule` looks at every `RUN_STARTED` with `trigger = SCHEDULE`, inside the ingest transaction. Two starts on two instances, one shortly after the other, don't prove a double run. With a working lock, the instances take turns, so that's normal for a job that runs often. What does prove one depends on the schedule:

| Schedule | It's a double run when | The alert opens | It closes |
|---|---|---|---|
| Cron | Two instances ran the job for the same due time | At the second start | After three clean runs in a row that cover at least 5 minutes |
| Interval | Two or more instances each keep a rhythm of their own. They share no due time, because each one counts from its own last run | After 5 minutes, or after 3 to 5 runs if that takes longer | After 5 minutes without a double run, or after 6 to 12 runs if that takes longer |

**Cron jobs.** The connector says when each run was due (`scheduledFor`). Quartz and Kubernetes know it, and for `@Scheduled` the starter works it out ([§11.2](#112-spring-boot-starter)). The instance does this, not the server, because it knows the schedule that's in force there, even while a deploy is replacing an old one. A run without a due time isn't compared. The server keeps the latest due time of each instance, and compares a new one with those of the other instances and of the other cron jobs in the work group:

```sql
SELECT s.job_id, s.last_scheduled_due_at
FROM agent_job_state s
JOIN job j     ON j.id = s.job_id
JOIN service v ON v.id = j.service_id
WHERE (s.agent_id, s.job_id) <> (:agentId, :jobId)
  AND s.last_scheduled_due_at IS NOT NULL
  AND j.schedule_kind = 'CRON' AND j.concurrency = 'SINGLE_EXPECTED'
  AND (s.job_id = :jobId OR (j.work_key = :workKey AND v.environment_id = :environmentId));
```

Runs from the same batch that aren't saved yet count too.

```text
cronStart(job, dueAt):
    if another instance of this job has the same due time,
       or another job of the work group has one less than half a period away:       -- the shorter period of the two
        alone_since = null; return Raise(DUPLICATE_RUN)
    if the start is reported late: alone_since = null; return NoChange             -- see below
    if one of the others was due later: return NoChange
    if alone_since is null: alone_since = dueAt; return NoChange
    return dueAt - alone_since >= max(5 min, 2 × period) ? Clear(DUPLICATE_RUN) : NoChange      -- the longest period in the work group
```

**Interval jobs.** The rule adds up for how long each instance keeps its rhythm, which means that it doesn't leave out a turn. With a working lock, a copy that doesn't get the lock leaves out its turn, so all copies together keep one rhythm at most. Without a lock, each copy keeps its own:

```text
intervalStart(job, instance, startedAt):
    if the start is reported late: rhythm_since = null; return NoChange            -- see below
    if rhythm_since is null: rhythm_since = startedAt; rhythm_ms = 0; return NoChange
    last    = this instance's last scheduled run of the job
    turn    = FIXED_DELAY ? last.end + interval : the later of last.start + interval and last.end
    cycle   = last exists and startedAt <= turn + interval / 2 ? startedAt - last.start : 0     -- 0: it left out a turn
    rhythm_ms += the part of the cycle that lies after rhythm_since
    passed  = startedAt - rhythm_since
    longest = the longer of cycle and interval
    if passed < max(5 min, 3 × longest): return NoChange
    copies  = rhythm_ms / passed                                                   -- how many kept a rhythm at the same time
    if copies <= 1.5 and passed < 6 × longest: return NoChange                     -- closing takes longer, so a deploy doesn't do it
    rhythm_since = startedAt; rhythm_ms = 0
    return copies > 1.5 ? Raise(DUPLICATE_RUN) : copies < 1.2 ? Clear(DUPLICATE_RUN) : NoChange
```

- **One copy alone never raises it,** however irregular its runs are, because its cycles can't add up to more than the time that has passed. A deploy doesn't raise it either, as long as the old and the new copy overlap for less than 2 minutes.
- **Runs that someone starts by hand** don't count, and don't disturb the rhythm: `last` is the last *scheduled* run.
- **A late report says nothing about the other instances,** because theirs may still be on the way. So the count begins anew after an outage. *Late* means more than 30 s after the start, by the instance's own clock (`now + clock_skew_ms - startedAt`). For a cron job, the same due time still proves a double run.
- **A deploy can cause a real double run,** even if the app has only one copy: if a cron job is due while the old and the new copy run side by side, both start it. Jobplane reports that, because it did happen. A lock prevents it.
- **Work groups:** the representative job (earliest `first_seen_at`, then lowest ID) keeps the count for the whole group and gets the alert, with the jobs and agents involved in its details. So one problem gives one alert. A cron job and an interval job in one group aren't compared, because they have no rhythm in common. The warning below covers them.
- **Jobs without a schedule** ([§10.5](#105-missed-runs)) aren't compared either.

The batch has already locked the job and its group's representative ([§10.14](#1014-lock-order-and-deadlocks)). So starts of the same job, or of two jobs in one group, are handled one after the other, and neither misses the other. A copy that doesn't get the ShedLock lock reports no start at all ([§11.2](#112-spring-boot-starter)), so a working lock never causes a false alarm.

**How sure this is:** the rule was simulated in 116 situations, such as deploys, crashes, late starts, runs by hand, clocks that differ, and an outage of Jobplane. It raised no alert for a job with a working lock, and found every double run except those between a cron job and an interval job of one group. If the runs of a job without a lock take 1 minute one time and 10 the next, its alert can close and open again. None of this has been tried with real apps yet.

**Risk (`DUPLICATE_RISK`).** `DuplicateRiskRule` warns before the first double run, whenever there's time for that. It's one of the evaluator's rules ([§10.4](#104-evaluator-loop)):

```text
atRisk(job, agents):
    copies    = how many of these agents have the job                              -- an agent_job_state row
    replicas  = service.max_replicas_hint if updated within the last hour, else 0
    jobRisk   = job.singleRunGuard == null and (copies >= 2 or replicas >= 2)
    groupRisk = job.workKey != null and job is its group's representative
                and (jobs in the group that at least one of these agents has) >= 2
                and not (every such job reports SHEDLOCK with the same guard_lock_name)
    return jobRisk or groupRisk

steady = ACTIVE agents that registered at least 5 minutes ago
recent = agents that were heard from in the last 5 minutes, even if they have signed off since
return atRisk(job, steady) ? Raise(DUPLICATE_RISK, copies, replicas, group)
     : atRisk(job, recent) ? NoChange                                              -- a deploy may be going on
     : Clear(DUPLICATE_RISK)
```

- **Why 5 minutes:** in a rolling deploy, the old and the new copy run side by side for a moment, even if the app only ever has one. Without the wait, every deploy of such an app would raise a warning.
- **When it comes:** a registration brings the next check of its jobs forward ([§10.4](#104-evaluator-loop)). So a nightly job that three copies registered without a lock is flagged about 5 minutes after they start, long before 02:00. A job that runs more often can have its first double run before that. Then `DUPLICATE_RUN` comes first.
- **What doesn't count as a guard:** Quartz's `@DisallowConcurrentExecution` without a clustered job store. It works only inside one copy, and the warning says so ([§11.2](#112-spring-boot-starter)).

**Lock settings (`GUARD_MISCONFIGURED`).** `GuardSettingsRule` is one of the evaluator's rules too, for jobs whose guard is `SHEDLOCK`. It uses the same two groups of agents:

```text
tooShort(job, agents):
    skews   = clock_skew_ms of those of these agents that have the job
    gap     = size(skews) >= 2 ? max(skews) - min(skews) : 0
    runtime = job.maxDurationSeconds * 1000, else activity.learnedP95Ms, else unknown
    leastTooShort = size(skews) >= 2 and job.guardLockAtLeastMs < gap + 1000
    mostTooShort  = runtime known and job.guardLockAtMostMs < runtime
    return leastTooShort or mostTooShort

return tooShort(job, steady) ? Raise(GUARD_MISCONFIGURED, gap, runtime, lock settings)
     : tooShort(job, recent) ? NoChange
     : Clear(GUARD_MISCONFIGURED)
```

- `leastTooShort`: a fast job releases the lock before a copy with a slower clock reaches the same fire time, so both run.
- `mostTooShort`: the lock expires while the job is still running, so another copy can start.
- **Clock skew:** every poll carries `Jobplane-Client-Time`. The server takes `client time − received time` and keeps an exponentially smoothed value (α = 0.2) in `agent.clock_skew_ms`. Network delay biases each sample by milliseconds, small next to the 1 s margin.

**Run now.** Before inserting a `TRIGGER` command for a `SINGLE_EXPECTED` job:

```sql
SELECT EXISTS (
    SELECT 1
    FROM run_in_flight f
    JOIN job j     ON j.id = f.job_id
    JOIN service v ON v.id = j.service_id
    WHERE f.job_id = :jobId
       OR (:workKey IS NOT NULL AND j.work_key = :workKey AND v.environment_id = :environmentId));
```

If a run is in flight, the request fails with `409 RUN_IN_PROGRESS`. The agent repeats the check locally when the command arrives, and answers `REJECTED` ("already running") if a scheduled run started in between. With ShedLock in `PROXY_METHOD` mode, the manual run also goes through the lock. A gap of about a second remains: another copy may start a scheduled run without a lock while its start event is still in its buffer. The job's own guard or an idempotent effect covers that gap.

### 10.4 Evaluator loop

Every replica runs the loop every `detection.tick` (5 s):

```sql
SELECT a.job_id
FROM job_activity a
JOIN job j ON j.id = a.job_id
WHERE a.next_check_at <= :now AND j.status <> 'REMOVED'
ORDER BY a.next_check_at
LIMIT :batchSize
FOR UPDATE OF a SKIP LOCKED;
```

For each claimed job, in the same short transaction:

1. Skip the job in two cases. Both look only at the group of instances that reports it (`reported_by`): the copies of the app, or for a CronJob the Kubernetes agents ([§10.7](#107-agent-liveness-and-silent-services)). Check-in jobs are never skipped, because they don't need an instance.
   - **The service has such instances, but none is live.** Either `SERVICE_SILENT` covers the job, or that's decided within about 2 minutes.
   - **Others are live, but the last one that had this job signed off less than 2 minutes ago.** That's a deploy that stops the old copy before it starts the new one. The job is checked again when the 2 minutes are up.
2. Run the time-driven rules (`MissedRunRule`, `DuplicateRiskRule`, `GuardSettingsRule`).
3. Pass each outcome to `FindingTransitionService`.
4. Write the new `next_check_at`: the earliest time that one of the rules asks for, and a day from now at the latest. For `MissedRunRule`, that's in [§10.5](#105-missed-runs). The other two ask for the moment when the next copy will have been there for 5 minutes, and for 5 minutes from now while one of their findings is open.

**A registration brings the next check forward.** `AgentSignalHandler.onAgentRegistered` sets `next_check_at` to 5 minutes from now, unless it's earlier already. It does so for every job of the service that hasn't been removed, and for the representatives of their work groups.

The loop repeats while full batches come back, for at most 2 s per tick. Replicas never see the same job twice in one pass. Each tick that finishes sets `jobplane.evaluator.last_success` ([§14](#14-observability)).

`FindingTransitionService` compares the outcome with `active_findings`. It publishes `FindingRaised` or `FindingCleared` (persisted Modulith events) only when the set changes. A finding that's still there publishes nothing. Instead, `FindingRepeatListener` adds one to the alert's `occurrences`, or opens a new alert if someone resolved the last one by hand ([§9.3](#93-alert)).

**Waiting after a start or an outage.** A replica runs this loop, the two scanners ([§10.6](#106-overruns-and-lost-runs), [§10.7](#107-agent-liveness-and-silent-services)) and the step that marks jobs stale ([§9.6](#96-job)) only after it has reached the database for `agent-silent-after` (90 s) without a failure. A connection that can't be opened or that breaks counts as a failure, but a slow query or a busy lock doesn't. Connectors use that time to reconnect, register again and send what they buffered. Without the wait, every instance would look silent after an outage, every job that ran during it would look missed, and after a whole day every job would look stale.

### 10.5 Missed runs

First, for every job:

```text
if the job is paused (desired, or actual on every live instance and there is at least one; in a Quartz cluster, one is enough)
   or a live instance has it but can't see its runs (untracked_reason):
    lastExpectedCheckedAt = now                  -- nothing that was due until now counts as missed
    next_check_at = now + 1 min
    return Clear(MISSED_RUN)
```

Cron jobs:

```text
lookback = now - grace
reported = reportedNextFireAt if it's later than lastExpectedCheckedAt, else none      -- an older one is checked already
T = reported if present and <= lookback, else calc.lastExpectedBetween(lastExpectedCheckedAt, lookback)
if T empty:
    next_check_at = the earlier of reported and calc.nextExpectedAfter(lookback), + grace
    return NoChange
accounted = lastScheduledActivityAt >= calc.countsFrom(T) - min(grace, 60 s)
lastExpectedCheckedAt = T
next_check_at = calc.nextExpectedAfter(T) + grace
return accounted ? NoChange : Raise(MISSED_RUN, expectedAt = T)
```

`calc` works with the schedule that's in force: the override that a live instance last reported (`actual_schedule`), or otherwise the job's own. If the job is never due again, as with 30 February, `next_check_at` is a day from now.

After Jobplane itself has been down, the checks first wait for connectors to send what they buffered ([§10.4](#104-evaluator-loop)). Then only the most recent expected start is checked, so an outage of Jobplane doesn't cause a burst of alerts.

Interval jobs:

```text
if a run of this job is in flight: next_check_at = now + interval; return NoChange
anchor = the latest of these that exist: (FIXED_DELAY ? lastFinishedAt : lastScheduledActivityAt),
         earliest registered_at of the job's live agents, lastExpectedCheckedAt
deadline = the later of anchor + interval and reportedNextFireAt, + grace
if now < deadline: next_check_at = deadline; return NoChange
next_check_at = now + max(interval, 30 s)
return Raise(MISSED_RUN, lastActivity = anchor)
```

Counting from the registration as well gives an app that has just restarted time for its first run. If that run is planned for later (`initialDelay`), the connector says when ([§11.2](#112-spring-boot-starter)), and the check waits for it.

**Where the checks start.** Runs that were due before the checks start never count as missed. They start when a job is first reported. They start anew, with `last_expected_checked_at` = now and `next_check_at` = now + grace, when:

- a removed job comes back,
- a silent group of instances is back ([§10.7](#107-agent-liveness-and-silent-services)),
- a pause ends, or the job's runs can be seen again,
- the job gets another schedule, whether someone changed it in the app, in Git or in Jobplane.

The last two show in a registration, or in a `JOB_STATE` that differs from the instance's last one.

**How the times of a cron expression are worked out.** Every scheduler reads an expression a little differently. So the server lets the scheduler's own code do the work wherever it can ([ADR-015](adr/ADR-015-each-schedulers-own-code-for-due-times.md)). `ScheduleCalculatorFactory` picks the `CronTimes` for a job by its dialect:

| Dialect | Worked out by | How it reads an expression |
|---|---|---|
| `SPRING` | `SpringCronTimes`, with Spring's own `CronExpression` | As in the app, because the same class runs the job there |
| `QUARTZ` | `QuartzCronTimes`, with Quartz's own `CronExpression` | As in the app, for the same reason |
| `UNIX`, for CronJobs | `UnixCronTimes`, a small class of our own | As Kubernetes does. Its library is written in Go, so the server can't use it |
| `UNIX`, for any other job | The same class | As Linux cron does |

None of them can stand in for another. In the field for weekdays, `*/2` means Sunday, Tuesday, Thursday and Saturday to Kubernetes, but Sunday, Monday, Wednesday and Friday to Spring. And `2` means Monday to Quartz, but Tuesday to Spring.

`UnixCronTimes` goes by the clock in the job's time zone: a job is due whenever that clock shows a matching time. Kubernetes and Linux cron differ in two points:

| Expression | Kubernetes | Linux cron |
|---|---|---|
| Both day fields are set, and one of them is `*/n`, as in `0 0 */2 * 1` | It's enough if one of them matches | Both have to match |
| `7` for Sunday | Not allowed | Allowed |

Linux cron's reading is the stricter one, so it's the safer one for a scheduler that the server doesn't know. If that scheduler reads the day fields as Kubernetes does, the server expects too few runs, but never one that doesn't come.

- **One search finds the last due time.** No class can say reliably when a job was last due, only when it's due next. So `CronScheduleCalculator` does a binary search through the time since the last check. If nothing was due, one question is enough. After a week without checks, it's about 20, which takes less than a millisecond.
- **A wrong answer doesn't stop the checks.** Around a clock change, a library can answer with a time that isn't later than the question, or with none at all. Spring does so on Lord Howe Island ([report](https://github.com/spring-projects/spring-framework/issues/37689)), and Quartz 2.5.2 makes a similar mistake ([report](https://github.com/quartz-scheduler/quartz/issues/1138)). The calculator then asks again from an hour later, up to three times.
- **Some schedules can't be worked out,** such as `@every`, `@reboot` or a random time (`~`). Such a job is stored with `schedule.kind = NONE` and a warning. Its runs are recorded, but neither a missing nor a double one is noticed.
- **A new schedule that someone enters** is read by the same classes. If it can't be read, or is never due, the answer is `422 INVALID_SCHEDULE`.

**When the clocks go back, one hour comes twice.** Schedulers treat that hour differently:

| Jobs | What Jobplane expects |
|---|---|
| Spring and Quartz | What the framework does. Spring, for example, runs a daily job at 01:30 twice, so both runs are expected |
| CronJobs | What Kubernetes does. It runs such a job twice as well |
| Check-ins, and kinds of jobs the server doesn't know | One run is enough, because nobody tells Jobplane what their scheduler does. Linux cron runs a daily job once, and others do it twice, or only the second time |

For the last row, `RepeatedHourCalculator` wraps the cron calculator (Decorator). It leaves out the first of the two times, so the run is expected at the second one, and `countsFrom` makes any run since the first one count. The price: once a year, a missing run in that hour is noticed up to an hour later. In spring, when an hour is missing, a time in it is never expected from these jobs. Linux cron runs such a job right after the change, which does no harm.

`RecoveryRule` clears `MISSED_RUN` on the next scheduled `RUN_STARTED`.

Stale jobs are checked like any other. When no live instance has the job any more, the finding says so, so the alert can suggest removing the job ([§9.6](#96-job)).

### 10.6 Overruns and lost runs

`OverrunScanner` runs every 15 s. It reads the runs in progress without locking them and picks those that are over a limit. For each one, in a short transaction, it locks the job (`SKIP LOCKED`), reads the run again in case it has just ended, and acts:

```text
effectiveMax = job.maxDurationSeconds
            ?? (activity.observedRuns >= 20 ? max(3 * learnedP95, 60 s) : null)
age = now - startedAt
if effectiveMax != null and age > effectiveMax: Raise(OVERRUN, runId, age)
if the run has no agent (a check-in) and age > (effectiveMax != null ? max(10 * effectiveMax, 24 h) : 24 h):
    endRun(run, LOST, NO_REPORT)
```

It locks the job before it touches the run, because a run report does the same. The other way round, the two could block each other ([§10.14](#1014-lock-order-and-deadlocks)).

`RecoveryRule` clears `OVERRUN` when the run finishes or is ended. Runs that an agent executes itself end as soon as that agent goes silent or signs off ([§10.7](#107-agent-liveness-and-silent-services)), not after a time limit, so a crash shows up within about 90 s.

`endRun(run, status, reason)` is how the server ends a run that didn't report its own end. It's the `RunCloser` interface: the scanners in `detection` call it, and `RunEndService` in `ingest` does the work, because `ingest` owns the run tables ([§3](#3-server-package-structure)). It runs in the caller's transaction, after the caller has locked the run's job. If the in-flight row is already gone, the run has reported its own end, and nothing happens. Otherwise: delete the in-flight row; upsert the run row (always kept, `kept_because = FAILURE`, and `log_wanted = false`, because a log can only come with a late report, which decides again); add it to the minute summary (`lost` or `interrupted`); update the instance's last run and counters in `agent_job_state`; update `job_activity`; call `detection.onRunFinished` so `FAILED_RUN` counts a lost run and `OVERRUN` clears. Here too, a run that started before the oldest day still kept gets no row and no totals ([§10.1](#101-event-batch-ingest)).

### 10.7 Agent liveness and silent services

`AgentLivenessScanner` runs every 15 s:

```sql
WITH unheard AS (
    SELECT id
    FROM agent
    WHERE status = 'ACTIVE' AND last_seen_at < :now - make_interval(secs => :silentAfterSeconds)
    ORDER BY id
    LIMIT 50
    FOR NO KEY UPDATE SKIP LOCKED
)
UPDATE agent a SET status = 'SILENT'
FROM unheard
WHERE a.id = unheard.id
RETURNING a.id;
```

The update runs in `catalog`, which owns the `agent` table, and returns the newly silent agents to the scanner. It's repeated, each time in a new transaction, until none are left. So even when a whole cluster drops off the network, the locks are held only briefly.

- **Runs on a silent instance:** in the same transaction, the scanner locks the jobs that the newly silent agents were running ([§10.14](#1014-lock-order-and-deadlocks)) and ends each of those runs with `endRun(run, LOST, INSTANCE_SILENT)`. This applies only to agents that execute their jobs themselves, such as the Spring starter. The runs of an agent with `runsElsewhere` stay in flight while it's silent. Those of the Kubernetes agent are pods, for example, which are probably still running. When it returns, its informers report the real outcome.
- **Runs on an instance that signs off:** `DELETE /connect/v1/agents/{agentId}` ends any in-flight run the connector didn't report with `endRun(run, INTERRUPTED, SHUTDOWN)`. Here too, the runs of an agent with `runsElsewhere` stay in flight. When the standby of a Kubernetes agent takes over, it reports them again under the same run IDs and becomes their agent ([§10.1](#101-event-batch-ingest)).
- **Pinned commands** for an instance that's no longer active expire in `control`'s own sweep ([§10.9](#109-command-claim-and-expiry)).
- **Gone:** an agent becomes `GONE` at once when it signs off, or after 24 hours of silence ([§9.5](#95-instance)). Gone agents (and their `agent_job_state` and `ingest_batch` rows) are deleted after `retention.gone-agents` (7 days); run rows keep their `agent_id` and `host`, so history still names the instance.
- **Silent service:** a service can have two groups of instances, which fail independently: the copies of its app, which run their jobs themselves, and the instances that watch jobs from outside (`runsElsewhere`), such as the Kubernetes agents for its CronJobs. Each group answers for the jobs it reports (`reported_by`). It's silent when none of its instances is `ACTIVE`, the latest sign-off among them is more than 2 minutes old, and at least one of its jobs hasn't been removed ([§9.6](#96-job)). Check-in jobs belong to neither. The scanner then sets `app_silent_since` or `watchers_silent_since` in `service_activity`, and raises `SERVICE_SILENT`, in a transaction of its own. A service has one such alert at most, and its text says which group is silent.
- **Recovery:** a silent instance becomes `ACTIVE` only by registering again ([§10.12](#1012-registering-again-outages-and-restores)). If its group was silent, `AgentSignalHandler.onAgentRegistered` ends that silence, and sets `last_expected_checked_at = now` and `next_check_at = now + grace` for the group's jobs, or 5 minutes from now if that's earlier. So the gap doesn't raise stale missed-run alerts. The finding clears when neither group is silent any more.
- **Two clusters:** if a service has CronJobs in two clusters of one environment, both Kubernetes agents belong to one group. When only one of them is down, its CronJobs raise `MISSED_RUN` instead of one `SERVICE_SILENT`. An environment for each cluster avoids that.
- **Heartbeat writes:** polls update `last_seen_at` at most once every 15 s per agent.

### 10.8 Long-poll and LISTEN/NOTIFY

```text
poll(agentId, sinceSeq, wait):
    if agent unknown, signed off, or its registration ran out: return 404 AGENT_NOT_FOUND      -- §10.12
    touch agent (throttled)                      -- keeps the registration valid
    result = tryCollect(agentId, sinceSeq)       -- desired-state changes + claimed commands, one transaction
    if result not empty: return 200 result
    waiter = registry.register(agentId, sinceSeq, jobIdsOf(agentId), DeferredResult(timeout = wait))
    result = tryCollect(agentId, sinceSeq)       -- double-check closes the race with a concurrent change
    if result not empty: waiter.complete(200 result)
    return waiter.deferredResult                  -- completes with 204 on timeout

on change (desired state or new command), in the same transaction:
    SELECT pg_notify('jobplane_control', '{"j":"<jobId>"}')

ControlNotificationListener (one virtual thread per replica, dedicated JDBC connection outside the pool):
    LISTEN jobplane_control
    loop: notifications = pgConnection.getNotifications(10_000)
          if there are none: SELECT 1            -- to the driver, a dead connection looks like "nothing new"
          for each: for waiter in registry.waitersFor(jobId): executor.submit(() -> complete(waiter))
    on connection error: reconnect with backoff, then registry.wakeAll()
```

Desired-state changes since `sinceSeq` for this agent:

```sql
SELECT j.job_key, j.desired_paused, j.desired_schedule_override, j.desired_state_seq
FROM job j
JOIN agent_job_state s ON s.job_id = j.id
WHERE s.agent_id = :agentId AND j.desired_state_seq > :sinceSeq
ORDER BY j.desired_state_seq;
```

The response's `stateSeq` is the highest number in this result, or the `sinceSeq` it was sent when there are only commands. The connector sends it as its next `sinceSeq`.

**Numbers become visible in order.** A sequence hands out a number when it's asked, not when the transaction commits. If change 10 committed after change 11, an instance that had already seen 11 would never ask for 10. So every change takes a lock before it takes its number, and keeps the lock until it commits:

```sql
SELECT pg_advisory_xact_lock(7301002);
UPDATE job
SET desired_paused = :paused, desired_schedule_override = :scheduleOverride,
    desired_state_seq = nextval('desired_state_seq'), version = version + 1
WHERE id = :jobId AND desired_state_seq = :expectedSeq;   -- the number the client sent in If-Match
```

`If-Match` is compared with this number, not with the row's `version`. The version covers the whole row, including what apps report about the job (`last_reported_at`, for example), so a registration at the wrong moment could get a change turned down although nobody else had touched the settings.

These changes are rare and short, so the wait is normally a few milliseconds. New jobs start at 0 and don't need the lock.

**A dead wake-up connection is noticed within 20 s:** 10 s without a notification, then up to 7 s for the answer to `SELECT 1` ([§10.15](#1015-database-time-limits)). `wakeAll()` then makes every waiting poll look again, so a change that was announced in between isn't lost.

On graceful shutdown, every waiter completes with `204` so agents reconnect to another replica.

### 10.9 Command claim and expiry

```sql
WITH claimable AS (
    SELECT c.id
    FROM command c
    JOIN agent_job_state s ON s.job_id = c.job_id AND s.agent_id = :agentId
    JOIN agent a           ON a.id = s.agent_id AND a.deregistered_at IS NULL
    WHERE c.status = 'PENDING'
      AND c.expires_at > :now
      AND (c.target_agent_id IS NULL OR (c.target_agent_id = :agentId AND 'TARGETED_TRIGGER' = ANY (s.capabilities)))
      AND ((c.type = 'TRIGGER' AND 'TRIGGER' = ANY (s.capabilities))
        OR (c.type = 'CANCEL_RUN' AND 'CANCEL' = ANY (s.capabilities)
            AND EXISTS (SELECT 1 FROM run_in_flight f WHERE f.run_id = c.target_run_id AND f.agent_id = :agentId)))
    ORDER BY c.created_at
    LIMIT :maxCommands
    FOR UPDATE OF c SKIP LOCKED
)
UPDATE command c
SET status = 'CLAIMED', claimed_by_agent_id = :agentId,
    lease_expires_at = :now + make_interval(secs => :leaseSeconds), version = c.version + 1
FROM claimable
WHERE c.id = claimable.id
RETURNING c.*;
```

A pinned command (`target_agent_id` set) is checked when it is created: the instance must be `ACTIVE`, report the job, and declare `TARGETED_TRIGGER`, otherwise the request fails with `409 INSTANCE_NOT_AVAILABLE` or `409 CAPABILITY_NOT_SUPPORTED`. Only that instance can claim it.

An instance that has signed off can't claim anything, not even through a long-poll it left open. Otherwise a run-now could go to an app that has already shut down, and end as `UNKNOWN`. A command that isn't pinned waits for the instance that replaces it.

A sweep every 15 s, which leaves out commands that are being claimed or answered at that moment (`SKIP LOCKED`):

- **Unclaimed:** `PENDING` commands past `expires_at` become `EXPIRED`.
- **Target gone:** `PENDING` commands whose `target_agent_id` is no longer `ACTIVE` become `EXPIRED` with "target instance unavailable".
- **Lost lease:** `CLAIMED` commands past `lease_expires_at` become `UNKNOWN`. They are never re-queued.
- **Evidence from a run:** when a run with the matching `command_id` arrives, ingest moves the command to `SUCCEEDED`, from `UNKNOWN` as well as from `CLAIMED`. In a Quartz cluster, it can come from another instance than the one that claimed the command.

### 10.10 Duration histogram and learned p95

Bucket upper bounds in milliseconds: `10, 50, 100, 250, 500, 1000, 2500, 5000, 10000, 30000, 60000, 300000, +∞` (13 buckets).

`DurationLearner` runs nightly:

1. Sum the last 7 days of hourly histograms per job.
2. Find the bucket where the cumulative count reaches 95%.
3. Interpolate linearly inside that bucket. The last bucket uses `duration_max_ms` as its upper bound.
4. Store the result in `learned_p95_ms`, for 200 jobs per transaction and in the order of their IDs ([§10.14](#1014-lock-order-and-deadlocks)).

### 10.11 Partitions, retention and downsampling

`PartitionMaintenance` runs at startup (before readiness) and hourly. Its work is split into short transactions that each hold `pg_try_advisory_xact_lock(7301001)`, so only one replica works at a time, and saves never have to wait for a whole round:

- Create every partition that's missing, one per transaction, from the oldest day still kept (today minus the table's own retention) to 7 days ahead. `run`, `run_log` and `run_rollup_minute` have daily partitions. `run_rollup_hour` and `audit_event` have monthly ones, up to two months ahead.
- The past needs partitions too, because the server accepts reports that are up to 7 days old ([§6](#6-connector-protocol-contract)), and the runs in them can have started even earlier. On a new install, or after the server was off for two weeks, those days would have none. PostgreSQL would then refuse the row, and the whole batch would fail.
- Drop partitions older than their retention ([§13](#13-configuration-properties)), also one per transaction.
- Creating or dropping a partition needs the whole table for a moment, and every save queues up behind it. So these two steps wait at most 2 s for it, like every other ([§10.15](#1015-database-time-limits)). If a slow query is in the way, they leave the work to the next round, which is safe because partitions exist 7 days ahead. Only at startup do they keep trying, because the replica isn't ready without them.
- `RollupDownsampler` rewrites hourly rows from minute rows, one hour of data per transaction: the last 48 hours in every round, and the last 8 days once a night, for reports that arrived late. It replaces the old values (`ON CONFLICT … DO UPDATE SET … = EXCLUDED…`), so running it again changes nothing, and it leaves out rows that are still right.
- Mark jobs `STALE` that no instance has any more ([§9.6](#96-job)). After a start or an outage, this step waits until connectors are back ([§10.4](#104-evaluator-loop)).
- In chunks of 10,000, each in its own transaction, delete commands older than 90 days and alerts that were resolved more than 400 days ago. An alert's delivery records go with it (`ON DELETE CASCADE`).

Internal events that weren't handled don't wait for the hourly round. They have a round of their own, every minute ([§10.17](#1017-internal-events-that-arent-handled)). Otherwise, an alert could come an hour late after a crash.

### 10.12 Registering again: outages and restores

A registration runs out when the instance hasn't polled for `agent-silent-after` (90 s). The instance then has to register again. That one rule covers a network loss or an outage of Jobplane that lasts longer than that, and a database restored from a backup, where every registration ran out long ago.

| What the server sees | Answer to a poll | Answer to an event batch |
|---|---|---|
| An instance it doesn't know | `404 AGENT_NOT_FOUND` | `404 AGENT_NOT_FOUND`; nothing is stored |
| An instance it hasn't heard from for 90 s, or that has signed off | `404 AGENT_NOT_FOUND` | Events stored, `reRegister: true` |
| A `JOB_STATE` report with a higher number than the job has | — | Events stored, `reRegister: true` |
| An event for a job the instance hasn't registered | — | That event is rejected, the rest stored, `reRegister: true` |

The server decides from `agent.last_seen_at` and `agent.deregistered_at`, not from the status, so it doesn't matter whether the liveness scanner has run yet. The third row catches a failover to a standby that was a few seconds behind: too short for registrations to run out, but long enough to lose a change. Connectors repeat `JOB_STATE` every 10 minutes, so that's the longest it takes.

**Registering again replaces what both sides know:**

- **Settings:** the connector replaces every pause and schedule override it had received with the ones in the response, even when their numbers are lower. A pause that the restored database doesn't know ends, and new changes arrive normally. It does this in one step, so a job that stays paused never runs in between. Jobs that Jobplane never changed aren't touched.
- **Changes stored outside the connector:** a pause or a schedule of a CronJob is stored in the cluster, and the schedule of a Quartz job in the app's database, if the app keeps its jobs there. A connector that restarted during the outage has to recognise its own changes there. The Kubernetes agent does so by its annotations ([§11.3](#113-kubernetes-agent)), and the starter by what it has written into the trigger ([§11.2](#112-spring-boot-starter)).
- **Jobs:** the list in the registration replaces the old one. A job that's no longer in it loses its link to this instance (its `agent_job_state` row). A listed job that was `STALE` or `REMOVED` becomes `ACTIVE` again ([§9.6](#96-job)), and so does the instance itself.
- **Runs in progress:** an in-flight run of this instance that isn't in `openRuns` ends as `LOST` (`NO_REPORT`). The others stay in flight, so an outage of Jobplane doesn't turn running jobs into lost ones.
- **Kubernetes runs:** the Kubernetes agent sends no `openRuns`, so none of its runs end here. It reports the Jobs it can see again, as it does after a restart ([§11.3](#113-kubernetes-agent)).

**What a restore can't bring back** is anything that happened after the backup point:

- **Changes people made:** pauses, schedule overrides, job settings and roles are as they were. A token created since then stops working, and one revoked since then works again until someone revokes it again.
- **Runs reported since then:** they're missing from the history, so a job can show one false alert: `MISSED_RUN` when its latest run is missing, or `FAILED_RUN` when a run was in progress at the backup point and its outcome is gone. Either one clears after the job's next normal run.
- **A waiting run-now command:** it could run a second time, but only if the restore finishes within the command's 10-minute lifetime.

**An older backup may need an older key.** Its channel settings were encrypted with the key of that time. Give the server this key again, next to the new one ([§12.5](#125-secrets-at-rest)).

### 10.13 Audit trail

Everything people change leaves an entry in `audit_event`. The module that makes the change publishes an event in the same transaction, and `AuditEventListener` turns it into a row:

| Event | Published by | Who (`actor`) | What the entry holds |
|---|---|---|---|
| `DesiredStateChanged` | `control` | The person | Paused or not and the schedule override, before and after |
| `CommandRequested` | `control` | The person | Run now or cancel, and the chosen instance or run |
| `CommandCompleted` | `control` | The instance that answered, or the system for `EXPIRED` and `UNKNOWN` | The outcome, and the run it started |
| `AlertAcknowledged`, `AlertResolved` | `alerting` | The person. An alert that clears by itself isn't recorded | The alert's type and job |
| `ConfigurationChanged` | `catalog`, `notification`, `access` | The person | What was created, changed or deleted (an environment, job settings, a channel, a route or a role), with every changed field before and after |
| `JobRemoved` | `catalog` | The person, or the instance whose app deleted the job | The job's key |
| `AgentTokenCreated`, `AgentTokenRevoked` | `access` | The person | The token's name, environment and scopes, never the token |
| `SignInsEnded` | `access` | The person | Whose sign-ins were ended |
| `AgentRegistered`, `JobDiscovered` | `catalog` | The instance, or the token when a check-in created the job | The instance's attributes and connector version, or the job's key. A live instance that only sends a changed job list isn't recorded again |
| `JobStale` | `catalog` | The system | The job's key |

- **No entry is lost.** The event is stored together with the change, and tried again if writing the row failed. If that never works, the event stays in the table and an alert tells you ([§10.17](#1017-internal-events-that-arent-handled)).
- **No entry is doubled.** Every audited event carries its own ID, time and trace ID. The ID and time become the row's primary key, so a second delivery changes nothing (`ON CONFLICT DO NOTHING`).
- **No secret is recorded.** A channel's settings hold webhook addresses and passwords, so the event carries only the names of the fields that changed. The values stay out of the event log too, where they would be stored unencrypted.
- **No endpoint is forgotten.** An integration test calls every `/api/v1` endpoint that changes something, and fails if one leaves no entry. Only test deliveries are exempt, because they change nothing.
- **Every entry knows its environment.** `environment_id` is empty if the change concerns all of them, such as a new channel, or an environment itself. It decides who may read the entry ([§12.3](#123-authorization)).
- **Scripts are named too.** What a script changed carries `SCRIPT` and the `sub` of its JWT. If the JWT holds an email address, the script acts for that person, so the entry names the person.

### 10.14 Lock order and deadlocks

Copies of a service report on the same jobs, often in the same second. If one save changes job A and then job B, while another changes B and then A, each waits for the other. PostgreSQL notices after a second and cancels one of the two. That's a *deadlock*. Three rules make sure it never costs a report.

**1. Every save takes its locks in the same order:**

1. **Services,** by name: `service`, then `service_activity`. A new service is created in this step.
2. **Instances,** by ID: `agent`.
3. **Jobs,** by ID: `job`, then `job_activity`. `JobLocks` in `shared` is the one place with this statement. Each module reads its own columns afterwards, so its rules work with the latest values:

```sql
SELECT job_id
FROM job_activity
WHERE job_id = ANY (:jobIds)
ORDER BY job_id
FOR UPDATE;
```

Only then does a save write the rest: runs, totals, instance states, commands and alerts. Each of those rows belongs to one of its jobs, so the job's lock covers it. Two saves for the same job wait for each other, usually a few milliseconds.

| Transaction | Services | Instances | Jobs |
|---|---|---|---|
| Event batch ([§10.1](#101-event-batch-ingest)) | Those in its `SERVICE_TOPOLOGY` events | — | Every job it reports on, and the representative of each work group they belong to |
| Check-in ([§6.5](#65-check-ins)) | Its service, if it's new | — | Its job |
| Registration ([§6.1](#61-registration)) | Those it names, and those it had before | The instance | All jobs of those services, and the representatives of their work groups |
| Sign-off ([§9.5](#95-instance)) | — | The instance | The jobs of the runs it ends |
| Liveness scan ([§10.7](#107-agent-liveness-and-silent-services)) | — | Up to 50 that went silent | The jobs of the runs it ends |
| Overrun scan ([§10.6](#106-overruns-and-lost-runs)) | — | — | One |
| Opening or resolving an alert ([§9.3](#93-alert)) | Its service, when the alert is about a service | — | Its job, when it's about a job |
| Duration learning ([§10.10](#1010-duration-histogram-and-learned-p95)) | — | — | 200 |
| Clean-up after a job was removed ([§9.6](#96-job)) | Its service | — | The job |

- **Before all of this,** an event batch claims its own row in `ingest_batch`. Only batches of the same instance ever wait for that row.
- **Polls and changes people make in the UI** touch only one instance, one job or one alert, so they can't block each other. A pause or a schedule change takes its number lock ([§10.8](#108-long-poll-and-listennotify)) before the job's row, never after it. A change that goes through JPA locks its row as soon as it reads it (`PESSIMISTIC_WRITE`, which Hibernate 7 turns into `FOR NO KEY UPDATE`). So it waits for a registration or a finding that changes the same row, instead of failing because the row's `version` is no longer the same.
- **Foreign keys need the weaker lock.** When a run or an alert is added, PostgreSQL checks that its job and service exist. That check waits if someone holds the row with `FOR UPDATE`, which would be a wait out of order. So rows in `service`, `agent` and `job` are only locked by a plain `UPDATE` or with `FOR NO KEY UPDATE`. The check doesn't wait for those.

**2. Background tasks skip what's busy.** When the evaluator, the two scanners, the command sweep and the step for stale jobs pick their next rows, they leave out the ones someone else has locked (`SKIP LOCKED`). They come back to them in the next round.

**3. A save that's cancelled anyway runs again.** The order covers every row that two saves can meet on, but a careless change to the code could break it. So a Resilience4j `Retry` wraps every write under `/connect/v1`: up to 3 tries, with a random wait of 50 to 250 ms in between. It goes around the transaction, not inside it, because PostgreSQL has already undone the cancelled one. It reacts to `PessimisticLockingFailureException`, which Spring recommends handling here rather than one of its subclasses. A lock that's still busy after 2 s ends in the same exception ([§10.15](#1015-database-time-limits)). If the third try fails too, the answer is `503`, and the connector sends the same batch again ([§11.1](#111-connector-core)). A background task simply tries again in its next round.

`jobplane.db.deadlocks` counts the deadlocks (`40P01`), but not the busy locks. It should stay at 0. If it doesn't, some code breaks the order, and the retry only hides that.

### 10.15 Database time limits

When a database server fails, or the network drops packets without telling anyone, a connection can look open but never answer. The PostgreSQL driver has no limit of its own for such an answer. A few waiting saves are enough to use up the connection pool, and the replica would then stay stuck long after the database is back. So every step has a limit:

| What is limited | Limit | Set with |
|---|---|---|
| Connections open at the same time | 10 in each replica | HikariCP `maximumPoolSize` |
| Waiting for a free connection | 2 s | HikariCP `connectionTimeout` |
| Testing a connection before it's used | 1 s | HikariCP `validationTimeout` |
| Opening a connection | 2 s | JDBC `connectTimeout` |
| Waiting for one lock | 2 s | PostgreSQL `lock_timeout` |
| One statement | 5 s | PostgreSQL `statement_timeout` |
| A whole transaction | 5 s | Spring's default transaction timeout |
| Waiting for the database's answer | 7 s | JDBC `socketTimeout` |
| Doing nothing inside an open transaction | 10 s | PostgreSQL `idle_in_transaction_session_timeout` |
| Noticing that a replica has vanished | After 60 s of silence, 3 tries 10 s apart | PostgreSQL `tcp_keepalives_*` |

They're constants, not settings, because they only work together:

- **The database gives up first,** after 5 s. If there's still no answer after 7 s, the connection is dead, and the driver closes it.
- **The server answers before the connector stops waiting.** A busy database leads to a `503` after about 7 s (2 s for a free connection, 5 s for the transaction), and a dead connection after about 9 s. The connector waits 10 s. If it does give up first, nothing breaks: it sends the same batch again, and the server recognises it ([§10.1](#101-event-batch-ingest)).
- **A vanished replica doesn't block the others for long.** If it disappears during a save, PostgreSQL finishes the statement, sees that nothing follows, and ends the transaction. Its locks are free after 15 s at most.
- **The largest batch has to fit.** Storing 500 events must take well under 5 s. A batch that always takes longer would never get through, because the connector sends it again after every `503`. The load test checks this ([§15](#15-testing-strategy)).

`DatabaseLimits` in `shared.config` sets them on the connection pool and on the connection that listens for changes ([§10.8](#108-long-poll-and-listennotify)). PostgreSQL's own limits travel in the connection's `options`, so nobody has to change the database's configuration. Two more things belong to it:

- **Migrations:** Flyway uses connections of its own that keep only two of these limits, because a migration may take longer than 5 s. One is the 2 s for a lock. The other is noticing that a replica has vanished. Without it, PostgreSQL would keep Flyway's lock for about two hours after a node has failed, and nobody could upgrade ([§16.3](#163-updating-the-database)).
- **Primary only:** the driver refuses a server that only reads (`targetServerType=primary`). After a failover, the old address can lead to one.

**Every one of these limits has to end as a `503`** ([§8](#8-error-handling)). With Spring's defaults, two of them don't:

| What happens | By default | What the server does instead |
|---|---|---|
| In a plain JDBC statement, a lock is still busy after 2 s (`55P03`) | An unspecific error, so a `500` | A `SQLErrorCodeSQLExceptionTranslator` bean turns it into a `CannotAcquireLockException`. The save then runs again, as after a deadlock ([§10.14](#1014-lock-order-and-deadlocks)) |
| The connection breaks during the commit (`08…`), PostgreSQL has ended an idle transaction (`25P03`), or the server only reads (`25006`) | An unspecific error, so a `500` | The error handler also looks at the cause, and answers `503` |

**Why 10 connections are enough:**

- **One replica alone gets by with them.** At the normal load of 400 events/s, it stores 200 to 400 batches a second. Each takes about 15 ms, so 3 to 6 connections are busy, and background tasks need 2 or 3 more. At the target of 1,000 events/s, it's up to 8 in each of two replicas. These are estimates, and the load test checks them ([§15](#15-testing-strategy)).
- **More would only slow the database down.** With 2 vCPUs, it can work on about 5 statements at once. The others would wait there instead of in the pool.
- **A waiting connector holds none.** By default, Spring Boot keeps a request's database session open until the answer is sent, and the session keeps its connection. A long poll waits up to 30 s ([§10.8](#108-long-poll-and-listennotify)), so ten of them would block the whole replica. That's why `application.yml` sets `spring.jpa.open-in-view: false`. A connection then goes back to the pool as soon as its transaction ends.

**What PostgreSQL has to allow** (`max_connections`): 11 for each replica, which are these ten and the one that listens for changes. During an upgrade there's one replica more, and Flyway needs up to 3. That makes 36 for two replicas. The default of 100 is enough for seven. The server connects directly. It doesn't need a pooler such as PgBouncer, and in a pooler's transaction mode, `LISTEN` doesn't work.

### 10.16 Sending notifications

Slack or a mail server can be down just when an alert opens. So deciding who gets a message and sending it are two separate steps, with a stored row in between (*Transactional Outbox* pattern):

1. **`NotificationDispatcher`** handles `AlertOpened` and `AlertResolved`. It only writes rows into `notification_delivery`, one `PENDING` row for each channel: `OPENED` for every channel that a route names and that's switched on, and later `RESOLVED` for the same channels. If the same event comes twice, the second one changes nothing (`ON CONFLICT DO NOTHING`). It locks the alert first and looks at its status, so if the opening is handled late and the alert is over by then, both rows are written together.
2. **`DeliverySender`** sends the messages. It starts right after that commit. Every replica also looks for due rows every 15 s, which covers the retries, and messages whose replica stopped before it could send them:

```text
claim, in one short transaction:
    rows = up to 20 PENDING rows with next_attempt_at <= now, oldest first, FOR UPDATE SKIP LOCKED
                                                 -- a RESOLVED row waits while the OPENED one for the same alert and channel is PENDING
    attempts += 1; next_attempt_at = now + (1 min, 5 min, 15 min, then always 1 h)
send, in parallel and without an open transaction:
    if the channel's circuit breaker is open: attempts -= 1; next_attempt_at = now + 1 min; next row
    result = sender.send(message, config)        -- at most notifications.timeout (5 s)
    sent:                status = SENT
    a temporary problem: last_error = …; next_attempt_at = Retry-After, if that's later
                         if created_at is more than 24 h ago: status = FAILED
    a permanent problem: last_error = …; status = FAILED
```

| Answer | Kind of problem | What happens |
|---|---|---|
| None, `408`, `429`, `5xx`, or a mail server's temporary error (SMTP `4xx`) | Temporary | Tried again after 1, 5 and 15 minutes, then every hour, for 24 hours. After that it's `FAILED` |
| None, because this replica doesn't have the key for the channel's settings ([§12.5](#125-secrets-at-rest)) | Temporary | The same. So no message is lost while a new key reaches one replica after the other |
| Any other `4xx`, a redirect, an address that the server refuses to call ([§12.6](#126-outbound-calls)), a mail server's permanent error (SMTP `5xx`), or a channel that has been switched off | Permanent | `FAILED` at once, because trying again wouldn't help |

- **The alert is never lost.** It stays in the UI the whole time, and its page shows each message with its status and last error.
- **A crash needs no clean-up.** Claiming a row already sets its next try. If the replica stops while it's sending, another one tries again after the pause, so a message can arrive twice.
- **"Resolved" never overtakes "opened".** After an outage of the channel, people get both, in the right order.
- **One dead channel doesn't slow down the others.** Each has its own circuit breaker (Resilience4j). While that's open, its messages are put off by a minute, which doesn't count as a try.
- **What a message says:** which job or service it's about, in which environment, what's wrong and since when, and a link to Jobplane. For a failed run, also the type of the error, such as `QueryTimeoutException`. It never quotes the error message or the log, because everyone in the channel could read them.
- **`last_error` never holds the address.** The address of a webhook is a secret, and Spring writes it into the text of its exceptions. So this column and the server's log get only the kind of problem, such as `TIMEOUT` or `HTTP 404`.
- **Test messages** from the UI are sent at once, without a row and without retries, because the person is waiting for the result.

### 10.17 Internal events that aren't handled

Some work happens in a second step. An event is stored together with the change, and a listener in another module handles it right after the commit ([system architecture §8.3](system-architecture.md#83-internal-domain-events)). Spring Modulith keeps the event in `event_publication` until its listener has finished, and then deletes it (`spring.modulith.events.completion-mode: delete`). It deletes it in the listener's own transaction, so the listener's changes and the deletion are saved together or not at all. Two things can leave an event behind:

- **The replica stops** before the listener has finished. Every 15 s, each replica looks for events that have been in progress for more than a minute, and marks them `FAILED`.
- **The listener fails.** Spring Modulith then marks the event `FAILED` right away.

`EventRepublisher` gives these events to their listeners again. Every replica runs it once a minute:

```text
for each FAILED event, oldest first:
    wait = 1 min after the first try, 5 min after the second, 15 min after the third, then always 1 h
    due  = the last try was longer ago than that, and less than 24 h after the event was published
           or the last try was before this replica started        -- a new version may contain the fix
    if due: mark it RESUBMITTED and commit, then call its listener  -- skip it if another replica was faster
```

- **Trying twice is safe,** because every listener is one short transaction that changes nothing the second time.
- **No transaction covers the whole round.** Spring Modulith marks each event in a short transaction of its own, so two replicas never take the same one. In one long transaction, the listeners would have to wait for it before they can finish, and would run into the lock limit ([§10.15](#1015-database-time-limits)).
- **After 24 hours, an event is set aside.** It stays in the table as `FAILED`, so nothing is lost, but it isn't tried again and again. The last try is logged as an error, with the event's ID, type and listener. This is the idea of a dead-letter queue, without a queue. Spring Modulith has its own way to give up, the `AbandonPolicy`, but it isn't used: with `completion-mode: delete`, it would delete the event.
- **You hear about it long before that.** `jobplane.events.oldest_unfinished` is the age of the oldest event in the table, and the suggested alert opens after 10 minutes ([system architecture §11](system-architecture.md#11-observability)). It stays open until the event has been handled or its row was deleted.
- **A fix needs no extra step.** Once the corrected version is deployed, its first round tries every set-aside event again. If an event can never be handled, delete its row by hand.
- **Old and new replicas side by side:** a replica leaves an event alone if it doesn't know its type or its listener. A replica of the other version handles it ([§16.2](#162-what-two-versions-share)).
- **A renamed method still finds its events,** because every listener has a fixed ID (`@ApplicationModuleListener(id = …)`). Without one, Spring Modulith looks for the old method name.

Two settings matter here:

- **`spring.modulith.events.staleness`:** `published`, `processing` and `resubmitted` are 1 minute, and `check-interval` is 15 s. All three are off by default, and without them an event would be stuck for good if its replica stopped. The minute counts from the latest try, not from the first. Every check writes three log lines, even if it finds nothing, so the class behind it (`DefaultEventPublicationRegistry`) logs only warnings.
- **Batch size 10,000** in `FailedEventPublications.resubmit(…)`. It reads the oldest events first and checks only then which ones are due. With the default of 100, a hundred events that were set aside would hide every newer one.

## 11. Connector internals

### 11.1 Connector core

| Class | Responsibility |
|---|---|
| `JobplaneConnector` | Facade with `start()` and `stop()`. Registers in the background so app startup never waits. On stop, it reports any run still in progress as `INTERRUPTED` (`SHUTDOWN`), flushes for at most 2 s, then deregisters |
| `InstanceAttributes` | Builds the instance's OpenTelemetry attributes once at startup: `service.instance.id` (the instance ID), `host.name`, `process.pid`, `service.version`, and `k8s.pod.name`, `k8s.node.name`, `k8s.namespace.name` from the `POD_NAME`, `NODE_NAME` and `POD_NAMESPACE` environment variables (Kubernetes Downward API; the docs ship the snippet). Merges `OTEL_RESOURCE_ATTRIBUTES` when set, and `jobplane.instance.attributes` last |
| `JobplaneHttpClient` | JDK `HttpClient`: 2 s connect timeout, 10 s request timeout, poll timeout = wait + 5 s. Adds auth and version headers. Honours JVM proxy settings, and never follows a redirect. Refuses an `http://` address ([§12.2](#122-agent-tokens)). With `jobplane.http.ca-file`, it trusts the certificates in that file instead of the JVM's list |
| `EventBuffer` | `ArrayBlockingQueue` (10,000). `offer` never blocks a job thread. When full, the oldest event is dropped and counted (`buffer_full`) |
| `EventShipper` | Daemon thread `jobplane-shipper`. Drains up to 200 events or 1 s, gives each batch the next `batchSeq`, and sends one batch at a time. The next one starts only when the last was stored or dropped (see the table below). In between, it uploads the logs the server asked for (`logsWanted`) |
| `ControlLoop` | Daemon thread `jobplane-control`. Long-polls, applies desired state through `JobSource`s, executes commands and reports results. Once a minute, between two polls, it asks every `JobSource` for its jobs and registers again if the list or a schedule has changed. Also registers again on `404 AGENT_NOT_FOUND`, when an event batch is answered with `reRegister: true`, and after a batch was dropped or the end of a run was turned down (for the last three, at most once a minute). Each time, it replaces everything in `DesiredStateStore` with the response ([§10.12](#1012-registering-again-outages-and-restores)). A command result that doesn't get through is sent again until the command's lease ends, because after that the command is `UNKNOWN` anyway |
| `DesiredStateStore` | `ConcurrentHashMap` of job key to desired state plus the applied sequence. Lock-free `isPaused(key)` read on job threads |
| `RunReporter`, `RunHandle` | Creates run IDs (`Uuid7`), records wall-clock start and `System.nanoTime()` for duration, emits events. For `openRuns`, it remembers each run until its finish report was accepted, turned down or dropped |
| `ConnectorStats` | Plain counters in memory: events waiting, events dropped and failed sends, each with its reason. They need no library, so every connector has them |
| `ConnectorMetrics` | Shows `ConnectorStats` as the `jobplane.connector.*` metrics ([§14](#14-observability)). It's a Micrometer `MeterBinder`, and is only loaded if the app has Micrometer |
| `RunLogBuffers` | One bounded buffer per running run: first 100 lines plus last 400 lines, 64 KB cap. When the run has failed (with `ALL`: when it has ended), its log waits until the server has stored the batch with the run's end. If the server wants the log, it's uploaded, and otherwise thrown away. There are at most 50 buffers, running and waiting ones together. If all are taken, the oldest waiting log makes room |
| `SecretRedactor` | Replaces secrets with `[REDACTED]` in everything a job has written, before it leaves the app: log lines, error messages and the results of commands ([§12.9](#129-secrets-in-what-jobs-write)). It finds bearer tokens, `password=`/`secret=`/`token=`/`api_key=` pairs, passwords in URLs (`//user:password@`), the addresses of Slack and Discord webhooks, AWS access keys, JWTs, GitHub tokens (`ghp_`, `github_pat_`), `jp_agt_` tokens and PEM private keys |
| `ProtocolJson` | Reads and writes protocol messages with the vendored Gson streaming `JsonReader` and `JsonWriter` (relocated to `io.jobplane.connector.internal.json`): ISO-8601 dates, camelCase fields, unknown fields ignored. No JSON library on the app's classpath is touched, so apps pinned to old Jackson versions can't conflict |

**What the connector does with each answer:**

| Answer | To an event batch | To a registration or a poll |
|---|---|---|
| `2xx` | Goes on with the next batch. Single events that the server turned down aren't sent again (see below) | Goes on |
| `429`, `502`, `503`, `504`, or no usable answer (a timeout, a broken connection, a redirect) | Sends the same batch again, for as long as it takes | Tries again, for as long as it takes |
| `500` or any other `5xx` | Sends the same batch again, but drops it after 10 such answers (about 2 minutes). Otherwise one batch that the server can't process would hold up every report behind it | Tries again, for as long as it takes |
| `400`, `409`, `413`, `422`, or any `4xx` not listed below | Drops the batch, because sending it again can't help | Logs it once and tries again every 5 minutes, because only a change to the app or the server can help |
| `401`, `403` | Keeps the batch and tries again every 5 minutes, because the token was refused | The same |
| `404` | Keeps the events, waits until the instance has registered again, and sends them as a new batch with the new agent ID | Registers again |

- **Waiting:** the wait between two tries grows from 1 s to 60 s with full jitter, and is never shorter than the server's `Retry-After`.
- **Dropping a batch:** the connector logs one error with the server's answer and its trace ID, and counts the events in `jobplane.connector.events.dropped` (`batch_dropped`). Then it registers again. Runs whose end was in that batch are no longer in `openRuns`, so the server ends them as `LOST` (`NO_REPORT`). Otherwise they would look like they're still running until the app restarts, which blocks "run now" and hides missed runs. The Kubernetes agent leaves this step out, because it would only report the same runs again and fail on them again.
- **Events the server turns down:** a `202` can list single events in `rejected`, for example because the host's clock is wrong ([§6](#6-connector-protocol-contract)). Sending them again can't help either. They count as dropped too (`turned_down`), and the connector logs a warning with the server's reason, at most once a minute. If one of them was the end of a run, it registers again, just as after a dropped batch.

- **Jobs the server leaves out:** if the answer to a registration says `INVALID_JOB` for a job, the connector logs the reason once and doesn't report the runs of this job. Otherwise each of them would be turned down as `UNKNOWN_JOB`, and lead to one useless registration after the other.
- **Jobs that aren't registered yet:** if an app adds a job that starts at once, its first run can be over before the next registration. So before the connector sends an event of a job that isn't in its latest list, it registers again. Otherwise the server would turn down the event as `UNKNOWN_JOB`.
- **Logs never hold up a report.** If the upload of a log fails, whatever the answer, it's tried once more after the next batch. Then the log is dropped.

Host-app safety rules: no blocking on job threads, bounded memory, two daemon threads (plus the run-now thread, created only when the first run-now command arrives), no exceptions thrown into job code, and fail-open when the server is unreachable.

### 11.2 Spring Boot starter

**Activation:** `jobplane.enabled=true` turns the starter on. When enabled, `server-url` and `token` are required and validated at startup (fail fast). An unencrypted address counts as invalid ([§12.2](#122-agent-tokens)). Off by default, so adding the dependency alone changes nothing.

**Compatibility:** one artifact for Spring Boot 2.7, 3.x and 4.x on Java 11 to 25 ([ADR-013](adr/ADR-013-connector-compatibility-java11.md)). Rules that keep it that way:

- Use only Spring APIs that are the same in Spring Framework 5.3 to 7 and Spring Boot 2.7 to 4 (scheduling annotations and the class that processes them, `CronExpression`, `ProxyFactory`, `ApplicationContext`, `@ConditionalOn…`). Never use `javax.*` or `jakarta.*`.
- Register auto-configuration in both `META-INF/spring.factories` (read by Boot 2.7) and `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (read by Boot 2.7 to 4).
- Where Spring Boot moved a class, ship one small configuration per location and select it by class name, so the absent one never loads.
- Bind `JobplaneProperties` as a JavaBean and validate it in `afterPropertiesSet()`, because Bean Validation and `@ConstructorBinding` changed packages between Boot 2 and 3.

| Component | Behaviour |
|---|---|
| `JobplaneAutoConfiguration` | `@ConditionalOnProperty(prefix = "jobplane", name = "enabled", havingValue = "true")`. Builds the connector and turns on the `@Scheduled`, Quartz and Logback integrations with `@ConditionalOnClass`. If the app has Micrometer, it also registers `ConnectorMetrics`, which Spring Boot adds to the app's own metrics |
| `ScheduledJobProcessor` | Subclass of Spring's own `ScheduledAnnotationBeanPostProcessor`, which finds the `@Scheduled` methods and hands them to the scheduler. It overrides `processScheduled`, which is the same in Spring Framework 5.3 to 7.1. For each method, it records the job and lets Spring run it through a proxy (see below). Placeholders (`${…}`) and durations are resolved the way Spring does it, and a job that's switched off (cron `-`) isn't recorded. When a bean is destroyed or the app starts to shut down, it also stops the jobs that run through a proxy of that bean |
| `ScheduledJobProcessorRegistrar` | `BeanDefinitionRegistryPostProcessor` that puts this subclass in the place of Spring's class, under the same bean name and with the same settings. It does nothing where scheduling is off, so an instance that runs no jobs doesn't report any. If the app has put in a version of its own, that one stays, and the connector logs a warning that it can't see the `@Scheduled` jobs |
| `ScheduledJobProxyFactory` | Builds the proxy that the scheduler calls, or says why it can't (see below) |
| `SpringScheduledJobSource` | `JobSource` for `@Scheduled`. Computes `nextFireAt` with Spring's own `CronExpression`, so daylight-saving behaviour matches the real scheduler. It also works out when each scheduled run of a cron job was due (`scheduledFor`): the last due time up to half a second after the start, because a scheduler can wake up a little early. For a job with an interval, `nextFireAt` is its first run, as long as that's still ahead (`initialDelay`). A method with several schedules, or one that's meant to run only once, is registered without a schedule ([§17](#17-open-items-for-the-specs)). Two beans of the same class have jobs with the same key, so they count as one job, with the runs of both. Capabilities: `PAUSE`, `TRIGGER`, `TARGETED_TRIGGER` (a manual run always executes in the JVM that claimed it) |
| `ScheduledJobInterceptor` | The last step before the job's method, inside everything else that's wrapped around it. When the job is paused (and this is not a manual run), it emits `RUN_SKIPPED` and returns without calling the method. Otherwise it starts a run, sets MDC (`jobplane.runId`, `jobplane.jobKey`), proceeds, reports the outcome and rethrows the original exception unchanged. Once the application context has started closing, a run that ends with an exception is reported as `INTERRUPTED` (`SHUTDOWN`) instead of `FAILED`, because the shutdown most likely caused it |
| `RunTraceId` | Reads the trace ID once, when a run starts: `traceId` from the MDC, where Micrometer Tracing and Spring Cloud Sleuth put it, or otherwise OpenTelemetry's `Span.current()`, if the app has that API. The second way covers apps that run with the OpenTelemetry Java agent, because the agent adds its ID only to log lines. If there's neither, the run is reported without one, and the UI shows no link. Used by the interceptor and by the Quartz listener |
| `ManualTriggerExecutor` | Single thread (`jobplane-manual-trigger`), created on the first run-now command, with a queue of 10. Calls the job through a proxy that's built for this one command, so its interceptor knows the command ID and records the run as `MANUAL`. That also works for an `@Async` job, which runs on another thread. If the call comes back without a run (for an `@Async` job: if none has started within 10 s), the job's own lock was taken, and the command is rejected with that reason. It's also rejected when the queue is full, or when a run of the same `SINGLE_EXPECTED` job is already in progress in this JVM. The server has already refused the command if any other copy was running it ([§10.3](#103-double-runs)) |
| `QuartzJobSource` | Discovers jobs and triggers (`CronTrigger` maps to `QUARTZ` dialect, `SimpleTrigger` to `FIXED_RATE`). Uses Quartz's own `getNextFireTime()`. Pause and resume use `pauseJob` and `resumeJob`. Trigger uses `triggerJob` with `jobplane.commandId` in the `JobDataMap`. Reschedule is offered only for jobs with exactly one `CronTrigger`. `TARGETED_TRIGGER` is offered only when the scheduler isn't clustered, because a clustered scheduler may run a triggered job on any node |
| `JobplaneQuartzListener` | `JobListener` and `TriggerListener`: `jobToBeExecuted` maps to `RUN_STARTED`, `jobWasExecuted` to `RUN_FINISHED`, `triggerMisfired` to `RUN_SKIPPED` with reason `MISFIRED`. `scheduledFor` is Quartz's `getScheduledFireTime()`. When a clustered Quartz repeats a run that a crash cut off (`isRecovering()`), it's left out: the repeat has the due time of the first try, and would look like a double run |
| `JobplaneLogbackAppender` | Attached to the root logger at startup. Captures lines whose MDC holds `jobplane.runId`. Child threads don't inherit MDC, so their lines aren't captured (documented) |
| `GuardDetector` | Detects ShedLock's `@SchedulerLock` by class name (no compile dependency) and reads its `name`, `lockAtMostFor` and `lockAtLeastFor`, resolving placeholders and falling back to the defaults set in `@EnableSchedulerLock`. Also detects Quartz with a clustered job store (`Scheduler.getMetaData().isJobStoreClustered()`) and `@JobplaneJob(singleRunGuard = …)`. `@DisallowConcurrentExecution` doesn't count. It keeps a job from overlapping with itself, but without a clustered store, each copy knows only its own runs. That's how Quartz works by default in Spring Boot (`spring.quartz.job-store-type: memory`) |
| `@JobplaneJob` | Optional metadata: `key`, `displayName`, `owner`, `concurrency`, `workKey`, `graceSeconds`, `maxDurationSeconds`, `singleRunGuard` |
| `JobplaneHealthIndicator` | Always reports `UP` with details from `ConnectorStats` (connected, buffer size, dropped events). Monitoring must never fail the app's health check. Two small variants: one for the Spring Boot 2.7 and 3.x health API (`org.springframework.boot.actuate.health`), one for Spring Boot 4 (`org.springframework.boot.health.contributor`), each selected by class name |

**Only the scheduler gets a proxy.** The rest of the app keeps its own beans, so nothing changes for it:

- **What only the scheduler sees can't break the app.** On a proxy, a `final` method or a field belongs to an empty object, and other libraries can't call `private` methods through it. An `@Aspect` would bring that to every bean with a job, and it needs AspectJ, which a plain web app doesn't have. Here, the only caller is the scheduler, and it calls nothing but the job's method.
- **Calls from the app's own code aren't runs.** They're neither recorded nor stopped by a pause.
- **Jobplane's step always comes last.** If a bean has a Spring proxy already, the new one repeats its steps in the same order and puts Jobplane's behind them. So a copy that doesn't get the ShedLock lock reports nothing, an `@Async` job is measured on the thread it really runs on, and whoever starts the trace has already done so.
- **Each job is decided on its own.** If no proxy can be built for one, Spring runs it directly, as it does without Jobplane.

**Jobs that the connector can't see into** run normally, but nobody can see their runs, pause them or start them by hand. The connector registers them with an `untrackedReason` and no capabilities, and logs one warning with the reason. The job's page shows it too, and says what to change:

| `untrackedReason` | When | What helps |
|---|---|---|
| `METHOD_CLOSED` | The method is `private`, `final` or `static` | Make it an ordinary method. Package-private is enough |
| `CLASS_CLOSED` | The class can't be extended: it's `final` or sealed, or it has only private constructors. Kotlin classes are `final`, unless the app uses the `kotlin-spring` plugin | Open the class |
| `REACTIVE` | The method returns a reactive type such as `Mono`, or is a Kotlin `suspend` function. Spring runs these in a way of its own | Call it from an ordinary `@Scheduled` method and wait for the result there |
| `OTHER` | Anything else, such as a proxy that hides its settings | The warning in the app's log says more |

Tasks that an app schedules in code, without `@Scheduled`, aren't found at all.

**How sure this is:** a prototype ran about 30 kinds of jobs on Spring Framework 5.3, 6.2 and 7.0, with and without the connector's part, and the app behaved the same each time. For 7.1, only the source code was compared. A spike still has to confirm it with the real ShedLock, Spring Cloud Sleuth and OpenTelemetry Java agent ([§17](#17-open-items-for-the-specs)).

**Quartz jobs need no proxy,** because Quartz tells a listener about every run. So the connector can see into closed classes here. What else is different:

- **Which schedulers:** every Quartz scheduler that's a Spring bean, from the moment it's started. An instance that never starts its scheduler runs no jobs, so it registers none. A scheduler that someone puts on standby later keeps its jobs in the list. Otherwise it would look as if the app had deleted them all.
- **Which jobs:** those with a trigger that repeats. Jobs that run only once are left out together with their runs, because an app can create thousands of them, for example one for each email. If there are more than 2,000 jobs, the first 2,000 by key are registered, and the log says how many are missing.
- **Which schedule:** the job has one if it has a single `CronTrigger` or a single endless `SimpleTrigger`. With several triggers, a calendar, an end date or another kind of trigger, it's registered without a schedule ([§17](#17-open-items-for-the-specs)).
- **Which key:** if the app gives a job no name, Quartz makes one up at every start, from a fixed part for the group and a random UUID. The connector recognises such a name, and uses the job's class in its place. `@JobplaneJob` goes on the class too, and then holds for all of its jobs. Jobs that end up with the same key count as one without a schedule.
- **Changes while the app is running:** Quartz reports those on this instance at once (`SchedulerListener`), and the connector registers again within seconds. What another instance has changed in a shared database, it finds in its check every minute. New and deleted jobs show in a single query. For changed schedules, one check reads 300 triggers at most, with three small queries each, to spare the app's database. So with 2,000 jobs, a change by an instance that doesn't run Quartz itself can take 7 minutes to show.
- **Pausing:** the listener stops only the runs of the repeating triggers. What the app starts itself goes on. If the app has paused a job with Quartz, `JOB_STATE` says so, and the connector leaves it like that. A trigger in the state `ERROR` isn't paused: Quartz has given up on it, for example because it couldn't create the job. So its next run is noticed as missing.
- **Run now:** the one-time trigger is in the group `jobplane` and has the command's ID as its name, so it can't be stored twice. The job gets its own data and nothing from us. It runs on one of Quartz's threads, so it isn't the one manual run that an instance does at a time. If Quartz hasn't started it after 45 s, because no thread is free or the job is still running, the connector deletes the trigger and rejects the command. If an instance starts it even later, the listener stops it. Why 45 s: in a cluster, a free instance can take up to 30 s to look for new triggers.
- **Another schedule:** the `CronTrigger` is replaced by one with the new expression, the same time zone and the same rule for late runs, which begins now. If it kept its old beginning, Quartz would find a time in the past and start the job at once. Two texts in the trigger's own data hold the app's schedule and the one from Jobplane. That's how the connector recognises its change after a restart, still registers the app's schedule, and can bring it back. It makes each change once, and again after the app was restarted. If the app has set yet another schedule in the meantime, that one stays, and `JOB_STATE` reports it.
- **Late runs:** when Quartz couldn't start a run in time, the job's own settings decide whether it makes up for it. The connector asks a copy of the trigger. If the next run is now, Quartz makes up for it, and nothing was skipped. A nightly run that starts at 02:03 then has 02:00 as its due time. So it isn't missing, and a double run is still noticed.
- **Attempts and repeats:** if a job tells Quartz to run it again at once (`refireImmediately`), that's still the same run. A run that a cluster repeats after a crash is a run of its own, with the trigger type `RETRY`.
- **Errors:** Quartz wraps the exception of a job into one of its own. The run gets the first one that comes neither from Quartz nor from Spring's classes for Quartz. The listener catches all of its own errors, because Quartz doesn't run a job whose listener fails.
- **Traces:** with the OpenTelemetry Java agent, the trace begins only after our listener was called. So the trace ID is read again when the run ends.

What this says about Quartz comes from the source of 2.3.2 and 2.5.2. Nobody has tried it out yet, so the tests with Quartz come first when this is built.

### 11.3 Kubernetes agent

| Concern | Design |
|---|---|
| Scope | `jobplane.agent.namespaces` (required list). One informer set per namespace for CronJobs, Jobs, the pods of Jobs (label `batch.kubernetes.io/job-name`), Deployments and HPAs |
| Size | 0.25 vCPU and 768 MiB, which is enough for about 3,000 CronJobs in one cluster. The informers keep only the fields that the agent uses (fabric8's `ReducedStateItemStore`). A CronJob with its last 4 Jobs and their pods then takes about 35 KB, measured with typical objects. Kept whole, it would be about 400 KB. Lists are loaded in pages of 500 (`withLimit`), so that a start doesn't need much more. For run now, the agent reads the CronJob's template at that moment |
| Leadership | fabric8 `LeaderElector` with a `LeaseLock` named `jobplane-agent` (15 s lease, 10 s renew). Only the leader runs informers and the connector. A replica that loses leadership deregisters and exits, and Kubernetes restarts it |
| Registering | Says `runsElsewhere` and sends no `openRuns`, because its runs are pods ([§6.1](#61-registration)). When it has to register again, it then reports the Jobs it can see, oldest first, as it does after a restart. It leaves out starts and ends that are more than 7 days old, because the server would turn them down ([§6](#6-connector-protocol-contract)). Reports the server already has change nothing ([§10.1](#101-event-batch-ingest)). It also registers again when a CronJob was added, changed or deleted. It reads the list only once its informers have synced, so a restart never reports half a list |
| Job mapping | `jobKey = <namespace>/<name>`. `sourceType = KUBERNETES_CRONJOB`, so the server reads the schedule as Kubernetes does ([§10.5](#105-missed-runs)). Schedule uses the `UNIX` dialect with `spec.timeZone`, or the configured cluster default (usually UTC). `concurrencyPolicy: Allow` maps to `ALLOWED`; `Forbid` and `Replace` map to `SINGLE_EXPECTED`. Guard is `K8S_CONTROLLER`. Owner comes from `jobplane.io/owner`, work key from `jobplane.io/work-key` |
| Run mapping | `runId` = Job UID. `startedAt` = `status.startTime`. Finished on the `Complete` or `Failed` condition. `scheduledFor` comes from the `batch.kubernetes.io/cronjob-scheduled-timestamp` annotation, or from the Job name suffix (scheduled time in minutes since epoch). `MANUAL` when annotated `cronjob.kubernetes.io/instantiate: manual`. `executor` is the pod and node that ran it (`k8s.pod.name`, `k8s.node.name`), so the run page names the real machine, not the agent's. Exit code and end reason from the last pod's termination (`OOMKilled` maps to `OOM_KILLED`, `Evicted` to `EVICTED`, a non-zero exit to `EXIT_CODE`) or the Job's condition (`DeadlineExceeded` to `DEADLINE_EXCEEDED`, `BackoffLimitExceeded` to `BACKOFF_LIMIT`). A Job that's deleted while it runs, by a cancel command, by hand or together with its CronJob, ends as `INTERRUPTED` (`CANCELLED`) |
| Logs | On failure, the last 400 lines (64 KB cap) of the failed pod's main container, with secrets removed. The agent reads them at once, because the pod may soon be gone, and uploads them only if the server wants them. With `jobplane.logs.capture=NONE`, the agent reads no logs, and the chart leaves out the right to |
| Pause, resume | JSON merge patch `{"spec":{"suspend":true}}` and `false` |
| Reschedule | JSON merge patch of `spec.schedule`. The agent doesn't check the schedule itself: the server has already done that (`422 INVALID_SCHEDULE`), and the Kubernetes API refuses one it can't read |
| Marking its changes | The same patch sets annotations: `jobplane.io/paused: "true"` for a pause, and for another schedule `jobplane.io/original-schedule` with the one it replaced and `jobplane.io/set-schedule` with the new one. Undoing the change removes them and puts the original schedule back. So after a restart the agent still knows which changes are its own, registers the CronJob with its original schedule, and leaves alone one that a team suspended itself |
| Changes by others | If `spec.schedule` is no longer the one in `jobplane.io/set-schedule`, someone else has changed it, for example in Git. Then it's the CronJob's own schedule from now on, and undoing the change only removes the annotations. Otherwise an old schedule would come back. The agent applies each change from Jobplane once, and again only after it has registered again, so it never fights with a GitOps tool ([HLD §13](architecture.md#13-gitops-interplay)) |
| Run now | Offered (`TRIGGER`) only for CronJobs in `jobplane.agent.run-now-namespaces`, which is empty by default (see below). Creates a Job from `spec.jobTemplate`, named `<cronjob, truncated>-jp-<first 8 hex of commandId>`, annotated with `jobplane.io/command-id` and `cronjob.kubernetes.io/instantiate: manual`, owned by the CronJob. `AlreadyExists` counts as success. `TARGETED_TRIGGER` is never offered, because Kubernetes picks the pod |
| Cancel | Deletes the Job with background propagation |
| Replica hints | Finds the Deployment for each service by the same label rules as job mapping and reports `max(spec.replicas, hpa.maxReplicas)` as `SERVICE_TOPOLOGY` |
| Health and metrics | Spring Boot Actuator on port 8081, and nothing else listens: `/actuator/health/liveness` and `/readiness` for Kubernetes, and `/actuator/prometheus` with the `jobplane.connector.*` metrics. The chart opens this port only to the monitoring namespace, and can add a `PodMonitor` for Prometheus Operator |
| Read-only mode | `jobplane.agent.read-only=true` declares no capabilities. The chart then binds a role without `patch` and `delete`, and never the one for run now |

**Permissions.** The chart binds `jobplane-agent` with a RoleBinding in each watched namespace, and `jobplane-agent-run-now` only in those where run now is allowed. Neither gets a ClusterRoleBinding:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: jobplane-agent
rules:
  - apiGroups: ["batch"]
    resources: ["cronjobs"]
    verbs: ["get", "list", "watch", "patch"]
  - apiGroups: ["batch"]
    resources: ["jobs"]
    verbs: ["get", "list", "watch", "delete"]
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["autoscaling"]
    resources: ["horizontalpodautoscalers"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: jobplane-agent-run-now
rules:
  - apiGroups: ["batch"]
    resources: ["jobs"]
    verbs: ["create"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: jobplane-agent-leader-election
  namespace: jobplane
rules:
  - apiGroups: ["coordination.k8s.io"]
    resources: ["leases"]
    verbs: ["get", "create", "update"]
```

**Why run now has a role of its own.** Whoever may create Jobs in a namespace can run any container there, and so read its secrets. Kubernetes can't limit that right to what's already in a CronJob. A policy sees only the request, and whoever creates a Job also fills in which CronJob owns it. So the agent gets the right only where someone has switched run now on. For all other CronJobs it doesn't declare `TRIGGER`, so the UI offers no button, and a request gets `409 CAPABILITY_NOT_SUPPORTED`. If `run-now-namespaces` names a namespace that the agent doesn't watch, the agent doesn't start.

**The policy.** RBAC can't say which part of a CronJob may change, so `patch` alone would let the agent swap its container. It could even get a CronJob deleted, by giving it a made-up owner: Kubernetes removes objects whose owner doesn't exist. The chart therefore installs a `ValidatingAdmissionPolicy`. It applies to the agent's identity and to nobody else:

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: jobplane-agent
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: ["batch"]
        apiVersions: ["v1"]
        resources: ["cronjobs"]
        operations: ["UPDATE"]
      - apiGroups: ["batch"]
        apiVersions: ["v1"]
        resources: ["jobs"]
        operations: ["DELETE"]
  matchConditions:
    - name: only-the-agent
      expression: request.userInfo.username == 'system:serviceaccount:jobplane:jobplane-agent'
  validations:
    - expression: request.operation != 'UPDATE' || object.spec.jobTemplate == oldObject.spec.jobTemplate
      message: The Jobplane agent may change when a CronJob runs, never what it runs.
    - expression: >-
        request.operation != 'UPDATE' || object.metadata.?ownerReferences.orValue([])
        == oldObject.metadata.?ownerReferences.orValue([])
      message: The Jobplane agent may not change which object a CronJob belongs to.
    - expression: >-
        request.operation != 'DELETE' || (has(oldObject.metadata.ownerReferences)
        && oldObject.metadata.ownerReferences.exists(o, o.kind == 'CronJob'))
      message: The Jobplane agent may delete only Jobs that belong to a CronJob.
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: jobplane-agent
spec:
  policyName: jobplane-agent
  validationActions: ["Deny"]
```

This kind of policy is stable since Kubernetes 1.30, so the agent needs that version. The chart says so (`kubeVersion: ">=1.30.0-0"`), and `helm install` refuses an older cluster.

**What someone could do who took over the agent:**

| Where | The worst they could do |
|---|---|
| In read-only mode | Send false reports, and read the logs of every pod in the watched namespaces. Kubernetes can't limit that right to the pods of CronJobs, but `jobplane.logs.capture=NONE` takes it away |
| By default | Also pause, reschedule and cancel CronJobs |
| In a namespace with run now | Also run any container, and so read the secrets there. Keep this list short, and enforce the Pod Security Standard `restricted` in these namespaces, which makes it much harder to get from a container onto the node |

## 12. Security implementation

### 12.1 Filter chains

| Order | Matcher | Configuration |
|---|---|---|
| 1 | `/connect/**` | Stateless. CSRF off (no cookies). `AgentTokenAuthenticationFilter`. Registrations, event batches, check-ins and run logs need `SCOPE_INGEST`; polls and command results need `SCOPE_CONTROL`; signing off needs one of the two |
| 2 | `/api/**`, `/oauth2/**`, `/login/**`, `/logout`, the UI (its page and `/licenses.txt`) | Everything under `/api/v1` needs a signed-in caller, and each endpoint then checks the role itself ([§12.3](#123-authorization)). The two files of the UI hold no data, so anyone may load them. OIDC login (backend-for-frontend) with Spring Session JDBC, so any replica serves any session. Session cookie `__Host-JOBPLANE_SESSION` (Secure, HttpOnly, SameSite=Lax) and CSRF cookie `__Host-XSRF-TOKEN` (Secure, readable for the page). `SessionMaxAgeFilter` ends a sign-in that's too old ([§12.8](#128-how-long-a-sign-in-lasts)). CSRF on, using Spring Security's SPA cookie-to-header pattern. Requests with a bearer JWT use the resource-server path and skip CSRF. RP-initiated logout at the IdP. What still works while the IdP is down is in [§12.7](#127-when-the-identity-provider-is-down) |
| 3 | Every other path, including Actuator on the management port (not exposed by the Ingress) | Only the health probes and the Prometheus scrape are permitted |

**What isn't listed is refused.** If no chain matches a path, Spring Security doesn't check it at all. So the last chain matches every path that's left, and each chain ends with `anyRequest().denyAll()`. A new endpoint for connectors answers nobody until someone adds it to the first chain, with the scope it needs.

**Cookies follow `public-url`,** and not the request, because behind a load balancer every request looks unencrypted to the server. `__Host-` tells the browser that only this exact host may set the cookie. Otherwise, another app on the same domain could set the CSRF cookie, and would then know its value. On `http://localhost`, the cookies are called `JOBPLANE_SESSION` and `XSRF-TOKEN` and have no `Secure`, because Safari doesn't accept it there.

**Strangers leave nothing behind.** By default, Spring Security remembers the address of a request that it turns down. It starts a session for that, which would be a row in the database for every `401`. So the request cache is off, and the page remembers the address itself ([§12.8](#128-how-long-a-sign-in-lasts)).

**Strangers always get `401`,** also when they want to change something. Spring Security checks the CSRF header first, and would answer `403`. So the handler for that looks whether anyone is signed in at all.

**Tokens of scripts.** A script calls `/api/v1` with a JWT from the same identity provider. The server accepts it only if it comes from the configured issuer, hasn't run out, and was made for Jobplane: its `aud` has to name one of the configured audiences. By default, Spring Security checks only the first two. Another app in the company could then take a token that someone gave it, and act as that person here. So the `JwtDecoder` also gets a `JwtClaimValidator` for `aud`.

- **Without a configured audience, the server refuses every JWT.** This door stays shut until someone needs it.
- **The audience is a name of its own,** such as `jobplane-api`. If it's the client ID that the UI signs people in with, the server doesn't start. Otherwise, the ID token of a person would also work as an API token.

**Content security policy.** The UI is one file with its script and styles inside ([§16.5](#165-the-ui-during-an-upgrade)), and a browser runs inline code only if the policy names its hash. So the page is sent with:

```text
default-src 'self'; script-src 'sha256-…'; style-src 'sha256-…'; img-src 'self' data:; font-src data:; frame-ancestors 'none'
```

Any other script is blocked, also one that someone managed to put into a job's name or log. The same goes for styles: a library that adds a style sheet while the page is open doesn't work here. React's `style` property does, and the charts (Recharts) need nothing else.

### 12.2 Agent tokens

- **Format:** `jp_agt_<43 base64url chars from 32 SecureRandom bytes>_<6-char CRC32 checksum>`. The checksum lets the server reject garbage without a database query, and lets secret scanners validate matches.
- **Storage:** only `SHA-256(token)` is stored, unique-indexed. Lookup is by hash.
- **Checks:** not revoked, not expired, scopes match the endpoint. `last_used_at` is updated at most once a minute per token.
- **Sharing:** many instances can use the same token. One token per service is still better, because revoking it then stops only that service.
- **Isolation:** every connector query filters by the token's environment. Resources of another environment return `404`, so they can't be probed.
- **Never sent unencrypted:** whoever sees a token on its way can use it. So the starter and the Kubernetes agent don't start with an `http://` address, and their message says which setting to change. There are two exceptions: an address on the same machine (`localhost`, `127.0.0.1` or `[::1]`), and `jobplane.http.allow-unencrypted=true`, for a network that encrypts by itself, such as a service mesh.
- **Scripts have no such check.** So the load balancer refuses plain HTTP under `/connect/v1` instead of redirecting it ([system architecture §6.2](system-architecture.md#62-network-flows-and-ports)). `curl` neither follows a redirect nor reports an error, so nobody would notice. A token that was sent this way has to be replaced.

### 12.3 Authorization

A role binding gives one role to one person, group or script, in one environment or in all of them. With no binding, nothing is allowed. Each role stands for a few permissions:

| Permission | What it covers | Roles that have it |
|---|---|---|
| `VIEW` | Seeing jobs, runs, statistics, instances and alerts, and job logs outside production | `VIEWER`, `OPERATOR`, `AUDITOR`, `ADMIN` |
| `OPERATE` | Controlling jobs, changing their settings, removing them, acknowledging and resolving alerts. Seeing job logs in production | `OPERATOR`, `ADMIN` |
| `AUDIT` | Reading the audit trail, the roles, and the lists of tokens, channels and routes. No list shows a token or a channel's settings | `AUDITOR`, `ADMIN` |
| `MANAGE` | Changing tokens, roles, routes, channels and environments, and ending sign-ins | `ADMIN` |

- **Roles add up.** Someone with several bindings, for example through two groups, has the permissions of all of them.
- **A role counts only where it was given.** A binding for staging covers what belongs to staging: its jobs, tokens, routes, role bindings and audit entries. Everything else needs a binding for all environments: channels, environments themselves, routes and role bindings for all environments, the audit entries about these, and ending sign-ins. A new role binding is checked against the environment that it names. So an admin of staging can't make anyone an admin of production, themselves included.
- **Lists are filtered in the query.** It gets the caller's environments from `CallerAccess.scopeOf(permission)`, so pages and counts are right.
- **Three lists show a little more** to every `ADMIN` and `AUDITOR`: the roles and the routes for all environments, because they count in each of them, and the channels, because a route has to name one. A channel's settings are never shown.
- **A removed role stops working within a minute.** Bindings are cached for 60 s per caller.

**Every endpoint says who may call it.** Each controller method under `/api/v1` has a `@PreAuthorize` of its own, in one of these forms. `@access` is the `JobplanePermissionEvaluator`, which runs before the controller does:

| Form | For | Example |
|---|---|---|
| `@access.can('JOB', #id, 'OPERATE')` | One thing that exists: a job, run, alert, command, token, route or role binding. It finds the environment of that thing first, and then the caller's roles there | `DELETE /jobs/{id}` |
| `@access.canIn(#request.environment(), 'MANAGE')` | Something new. For `*`, the caller needs the permission in all environments | `POST /role-bindings` |
| `@access.canSomewhere('VIEW')` | Lists. The query then leaves out what the caller may not see | `GET /jobs` |
| `@access.canEverywhere('MANAGE')` | What belongs to no single environment: channels, environments and sign-ins | `POST /sign-outs` |
| `@access.canReadLog(#id)` | The log of a run: `VIEW`, but `OPERATE` in production | `GET /runs/{id}/log` |

Only `GET /me` needs no role. It says `isAuthenticated()`.

**Forgetting it doesn't go unnoticed:**

- **The server doesn't start.** `EndpointPermissionCheck` goes through all endpoints under `/api/v1` during the start, and stops it if one has no `@PreAuthorize`. The message names the method. The same goes for a method that's `private`, `final` or `static`: Spring can't step in there, so it would ignore the annotation without a word. Every integration test starts the server, so the build fails as well.
- **A test calls every endpoint.** The check at the start sees only that there's a rule, not whether it's the right one. So `EndpointPermissionTest` has its own copy of the permissions in [§7](#7-management-api-contract). It calls every endpoint as five callers: someone who isn't signed in, someone without a role, someone with a role in another environment only, someone whose role isn't enough, and someone whose role is. It also fails if an endpoint is missing in its copy.

**`403` or `404`?** Nobody can find out what exists in an environment where they have no role:

| The caller | Gets |
|---|---|
| isn't signed in | `401` |
| has no role anywhere | `403` for everything except `GET /me` |
| asks for something that doesn't exist, or that belongs to an environment where they have no role | `404`. The answer is the same in both cases |
| names such an environment in the body of a request | `404` too |
| has a role there, but not one that allows this | `403` |
| wants to change something that belongs to all environments, without being an `ADMIN` for all of them | `403` |
| asks for a list | What they may see. A filter that names any other environment finds nothing |

A request that isn't valid gets its `400` before any of this, because Spring checks the body first. That tells nobody more than the public OpenAPI file does.

For the `404`, the evaluator throws `ResourceNotFoundException`, and Spring Security passes that on as it is. Otherwise it returns a `boolean`, never a `Boolean`, because Spring Security lets a call through if the expression yields `null`.

**Who the caller is.** `CallerSubjects` says which bindings match a caller:

| Binding for a | Names | Good to know |
|---|---|---|
| `USER` | An email address, in lower case | Nobody gets in with an address that hasn't been checked ([§12.8](#128-how-long-a-sign-in-lasts)) |
| `GROUP` | A group from the claim `security.groups-claim` | The members are managed in the identity provider |
| `SCRIPT` | The `sub` of a JWT | The provider gives every client a `sub` of its own. The client ID wouldn't do, because it's also in the tokens of people who sign in through the same client |

- **Giving a script its role:** a `sub` is often a long ID that nobody knows by heart. So the script calls `GET /me` once, which needs no role and shows it. An admin then adds the role, and says in `description` what the script is for.
- **The first admins** are the email addresses in `security.admins`. They're `ADMIN` in every environment for as long as they're listed there. The server never stores this, so whoever is taken off the list has lost the role after the restart. The role list shows them as "from the settings", and nobody can remove them in the UI. So nobody can lock everyone out either.
- **An email address can go to someone else later.** So remove the roles of people who leave, or give roles to groups in the first place.

### 12.4 Input limits

- Connector bodies up to 1 MB and management bodies up to 256 KB, enforced by a filter before parsing.
- Jackson `StreamReadConstraints`: nesting depth 20, string length 128 KB.
- Rate limits (Resilience4j `RateLimiter`; each server replica counts for itself): per agent, 5 event batches/s and 2 polls/s; per token, 500 event batches/s and 20 check-ins/s. An agent normally sends at most one batch a second, so one token can carry all 1,000 agents of a full-size install, and one faulty agent can't use up the token's share. Limiters nobody has used for an hour are removed.

### 12.5 Secrets at rest

`ChannelConfigCipher` uses AES-256-GCM with a 12-byte random nonce, a 128-bit tag, and the channel ID as associated data. Stored layout: `version (1 byte) | key number (1 byte) | nonce | ciphertext and tag`.

**Every key has a number.** The settings `security.encryption-keys.1`, `.2` and so on each hold 32 random bytes in base64, and the server needs at least one of them. It encrypts with the highest number. When it decrypts, the stored number says which key to take. Numbers go up to 255.

**To change the key:**

1. Add a new one with the next number, next to the old one, and restart the replicas one after the other.
2. Wait a day. Once a night, `ChannelKeyRotation` encrypts the settings of every channel again that still uses an older key. Then it logs which keys the server no longer needs. It locks one channel at a time (`SKIP LOCKED`), so it doesn't disturb anyone who's editing one, and two replicas don't do the same work.
3. Take the old key out of the server's settings. Keep a copy for as long as you keep backups from that time.

- **During the restart,** a replica that doesn't have the new key yet can't send to a channel that was saved with it. The message waits and is tried again ([§10.16](#1016-sending-notifications)).
- **A key that's still needed is missing,** because someone removed it too early, or after restoring an old backup. The server logs an error, the channel's page says which number is missing, and the messages wait for up to 24 hours. Add the key again, or enter the settings of the channel again.
- **If a key has leaked,** changing it isn't enough. Whoever has it and an old backup can read the settings, so change the secrets in the channels too, such as the address of a webhook.

### 12.6 Outbound calls

`OutboundUrlValidator` checks every webhook URL when it is saved and again at send time:

- HTTPS only.
- The host is resolved, and every resolved address is rejected if it is loopback, private, link-local, unique-local, or a cloud metadata address, unless `notifications.allow-private-networks` is true.
- Redirects are not followed.

**The HTTP client checks the address once more while it connects.** A name can lead to a public address during our check, and to an internal one a moment later (DNS rebinding). So the senders use Apache HttpClient with Spring Boot's `InetAddressFilter.externalAddresses()`, which connects only to an address the filter has let through. Java's own `HttpClient` would look the name up a second time. With `allow-private-networks`, the filter is off. If the server reaches the internet through a proxy, the proxy looks up the name, so it has to refuse internal addresses itself.

`WebhookSender` signs payloads: `Jobplane-Signature: t=<unix seconds>,v1=<hex HMAC-SHA256 of "t.body">` with a per-channel secret.

### 12.7 When the identity provider is down

Only new sign-ins need the provider. Everything else goes on without it:

| Who or what | Why it goes on |
|---|---|
| People who are signed in | Their sessions are in PostgreSQL. A sign-in still ends when its time is up ([§12.8](#128-how-long-a-sign-in-lasts)), and the next one needs the provider |
| Automation with a JWT | The server verifies JWTs with the provider's public keys, which it keeps in memory and loads again after 5 minutes. While it can't reach the provider, it uses the last ones it got, for up to 24 hours. A JWT still ends at its own expiry time |
| Connectors | Jobplane issues and checks their tokens itself ([§12.2](#122-agent-tokens)) |
| A replica that starts | It asks for the provider's settings when it first needs them, not at startup |

How that's built:

- **Settings:** with `issuer-uri`, Spring Boot asks the provider for its settings while the server starts, so a replica couldn't start during an outage. `SecurityConfig` therefore defines a `ClientRegistrationRepository` of our own, which loads them at the first sign-in, and again at the next one if that failed. Spring Security has a class for this (`SupplierClientRegistrationRepository`), but it lets only one request at a time load them. If five people sign in at once while the provider hangs, they wait 5, 10, 15, 20 and 25 seconds. Ours has no lock, so everyone waits only for their own try. `SecurityConfig` also sets the login page to `/oauth2/authorization/jobplane`. Otherwise Spring Security would read the settings at startup after all, to build a login page of its own.
- **Keys:** the `JwtDecoder` gets its keys from Nimbus' `JWKSourceBuilder`, with `outageTolerant` set to 24 hours. Spring Security's own decoder has no such fallback, so it would turn automation away once its 5-minute cache runs out.
- **No keys yet:** a replica that started during the outage answers a JWT with `503` until the provider is back ([§8](#8-error-handling)). So does every replica if the JWT was signed with a key it has never seen.
- **A wrong address still shows up:** right after the start, each replica loads the settings and the keys once in the background, and logs an error if it can't. That also means it has the keys before the first outage.
- **Time limits:** every call to the provider has 2 s to connect and 5 s for the answer. A sign-in needs four, and Spring Security has no limit at all for two of them:

  | Call | Spring's own limit | Where ours is set |
  |---|---|---|
  | The provider's settings | 30 s, fixed (`ClientRegistrations.fromIssuerLocation`) | `IdentityProviderClient` loads them. It checks that they name the configured issuer, then hands them to `ClientRegistrations.fromOidcConfiguration`, which doesn't check that itself |
  | Exchanging the code for tokens | None | `RestClientAuthorizationCodeTokenResponseClient` |
  | The user info | None | `DefaultOAuth2UserService` |
  | The keys that prove the ID token | 30 s | A `JwtDecoderFactory` of our own, because Spring's can't be given one |

- **What people see:** `SignInFailureHandler` sends the browser to `/sign-in-failed`, with a reason that the page turns into words: `PROVIDER_UNAVAILABLE`, `EMAIL_MISSING`, `EMAIL_NOT_CONFIRMED` or `FAILED`. The log has the same reason, and no names. The handler has to be set for the start of a sign-in too (`OAuth2AuthorizationRequestRedirectFilter`). Otherwise, an outage ends in a plain `500`.

### 12.8 How long a sign-in lasts

When someone signs in, the identity provider says who they are, which groups they're in, and that their account still works. Jobplane doesn't ask again, so the older a sign-in is, the less it's worth. It ends in one of four ways:

| When | How |
|---|---|
| The person signs out | The page sends `POST /logout` with the CSRF header. The session is deleted, and the answer names the address where the browser goes to sign out at the provider too. If the provider can't be asked for it, that's a page of Jobplane, which says that the person may still be signed in there |
| 30 minutes pass without a request | Spring Session's default. It isn't enough on its own, because a page that refreshes itself keeps the session alive |
| 8 hours after signing in, whatever happens | `SessionMaxAgeFilter` looks at the time at which the provider issued the ID token (`iat`), and ends the session if that's longer ago than `security.session-max-age`. OWASP recommends 4 to 8 hours for an app that people use all day |
| An admin ends it | `POST /sign-outs` deletes all sessions of a person at once (`findByPrincipalName` in Spring Session), and leaves an audit entry |

- **Signing in again is usually only a redirect.** The next request gets `401`, and the page sends the person to the provider. If the provider still knows them, they're back without typing anything, and with their current groups. The page keeps its address in `sessionStorage` and goes back there, so the server never has to trust an address in a request. It starts a sign-in by itself only once. If the next answer is a `401` again, it says that signing in didn't work, and doesn't send people back and forth forever.
- **When someone leaves the company,** it's enough to close their account at the provider: they can't sign in again, and their last sign-in ends within 8 hours. To end it at once, an admin signs them out as well. Taking away only a role in Jobplane isn't enough if they have another one through a group.
- **People are known by their email address everywhere,** in lower case: in role bindings, in the audit trail and in the session table. So `SecurityConfig` makes it the name of the signed-in person (`Authentication.getName()`), which is also what Spring Session stores. If the provider doesn't send an email address, the sign-in fails, and the log says which claim is missing. It also fails if the provider says that nobody has checked the address (`email_verified: false`). With some providers, people can enter any address they like, and could then act under someone else's name.
- **A JWT can't be ended early.** It stops working at its own expiry time. Taking away the role of its `sub` works within a minute.
- **The provider can't end a sign-in here by itself.** That's called back-channel logout, and not every provider offers it. It's planned for later ([HLD §14](architecture.md#14-deferred-to-later-releases)).

### 12.9 Secrets in what jobs write

Log lines, error messages and the results of commands come from the job, so they can hold anything. An error message may quote a connection string, for example, with the password in it. All three are cleaned twice, with the same patterns (`SecretPatterns`):

1. In the connector, before they leave the app (`SecretRedactor`, [§11.1](#111-connector-core)).
2. On the server, before they're stored (`RedactionService`). That covers older connectors, which know fewer patterns, and scripts that send a log themselves.

- **An error message is cleaned first and shortened afterwards.** Half a secret might not be recognised.
- **Patterns find only what has a known shape.** A password that stands alone in a sentence stays. That's why job logs in production need the role `OPERATOR` or `ADMIN`, and why alert messages quote neither logs nor errors.
- **Everyone who can see a run can see its error message,** in production too. Without it, a failed run would say very little.

## 13. Configuration properties

Environment-specific values are required and have no fallback anywhere. Tuning defaults live in the properties records (`@DefaultValue`), not in `application.yml`.

**Server (`jobplane.server.*` and Spring)**

| Property | Required | Default | Purpose |
|---|---|---|---|
| `spring.datasource.url`, `.username`, `.password` | Yes | | Database |
| `spring.security.oauth2.client.registration.jobplane.*`, `…provider.jobplane.issuer-uri` | Yes | | OIDC login. The issuer follows the same rule as `public-url`, because the client secret goes there |
| `spring.security.oauth2.resourceserver.jwt.issuer-uri`, `.audiences` | For scripts | (none: every JWT is refused) | Who issues their JWTs, and the name these have to be made for ([§12.1](#121-filter-chains)) |
| `jobplane.server.public-url` | Yes | | The address under which people open Jobplane: `https://`, a host and maybe a port. `http://` works only with `localhost`, `127.0.0.1` or `[::1]`, for trying it out. The server then listens only on `127.0.0.1`, unless `server.address` names another one. Redirects, cookies and the links in notifications follow from this setting. Headers such as `X-Forwarded-Host` are ignored, because anyone can send them. Spring Boot trusts them in Kubernetes by default, so `server.forward-headers-strategy` is `none` |
| `server.ssl.bundle`, `spring.ssl.bundle.pem.jobplane.*` | No | (none: HTTP behind the load balancer) | HTTPS on the server's own port, for connectors that call it directly. The chart sets these when it gets a certificate (`server.tls.secretName`, [system architecture §5.2](system-architecture.md#52-what-the-helm-charts-install)). With `reload-on-update`, the server takes over a renewed one without a restart. The management port stays on HTTP (`management.server.ssl.enabled=false`) |
| `jobplane.server.security.encryption-keys.<number>` | At least one | | AES-256 keys, base64. The highest number encrypts ([§12.5](#125-secrets-at-rest)) |
| `jobplane.server.security.admins` | Yes | | Email addresses of people who are `ADMIN` in every environment, for as long as they're listed ([§12.3](#123-authorization)) |
| `jobplane.server.security.session-max-age` | No | `8h` | How long a sign-in lasts at most ([§12.8](#128-how-long-a-sign-in-lasts)) |
| `jobplane.server.security.groups-claim` | No | `groups` | IdP claim holding group names |
| `jobplane.server.ingest.max-batch-events` | No | `500` | |
| `jobplane.server.ingest.max-batch-size` | No | `1MB` | |
| `jobplane.server.ingest.max-log-size` | No | `64KB` | |
| `jobplane.server.control.long-poll-timeout` | No | `30s` | |
| `jobplane.server.control.command-lease` | No | `60s` | |
| `jobplane.server.control.command-ttl` | No | `10m` | |
| `jobplane.server.detection.tick` | No | `5s` | |
| `jobplane.server.detection.batch-size` | No | `200` | |
| `jobplane.server.detection.agent-silent-after` | No | `90s` | How long a registration lasts without a poll. Also how long checks wait after a start or an outage |
| `jobplane.server.detection.agent-gone-after` | No | `24h` | When a silent instance becomes `GONE`, and a job that no instance has any more becomes `STALE` |
| `jobplane.server.detection.sample-window` | No | `10m` | The time out of which a few runs of each job are picked. How many is fixed ([§10.2](#102-sampling-decision)) |
| `jobplane.server.retention.runs`, `.run-logs`, `.rollups-minute`, `.rollups-hour`, `.audit`, `.commands`, `.alerts` | No | `30d`, `14d`, `30d`, `400d`, `365d`, `90d`, `400d` | |
| `jobplane.server.retention.gone-agents` | No | `7d` | How long gone instances stay on the Instances tab |
| `jobplane.server.ui.trace-url-template` | No | (none: links hidden) | Link from a run to its trace, e.g. `https://grafana.example.com/explore?traceId={traceId}` |
| `jobplane.server.ui.logs-url-template` | No | (none: links hidden) | Link from an instance or run to its logs; placeholders are instance attributes such as `{k8s.pod.name}` |
| `jobplane.server.notifications.timeout` | No | `5s` | Per outbound call |
| `jobplane.server.notifications.allow-private-networks` | No | `false` | SSRF guard override |
| `management.opentelemetry.tracing.export.otlp.endpoint` | No | (none: no traces are sent) | Address of your trace viewer or collector, e.g. `http://tempo.monitoring:4318/v1/traces` |
| `management.opentelemetry.tracing.export.otlp.headers.*` | No | (none) | For one that wants a key, e.g. `Authorization`. The value comes from the secret store |
| `management.tracing.sampling.probability` | No | `0.1` | Share of requests that leave a trace. Set it to `1.0` while you're looking for a bug |

**Spring Boot starter (`jobplane.*`)**

| Property | Required | Default | Purpose |
|---|---|---|---|
| `jobplane.enabled` | No | `false` | Turns the starter on |
| `jobplane.server-url` | When enabled | | Has to start with `https://` ([§12.2](#122-agent-tokens)) |
| `jobplane.token` | When enabled | | Agent token |
| `jobplane.service-name` | When `spring.application.name` is unset | `spring.application.name` | |
| `jobplane.flush-interval` | No | `1s` | |
| `jobplane.max-batch-events` | No | `200` | |
| `jobplane.buffer-capacity` | No | `10000` | |
| `jobplane.http.connect-timeout`, `.request-timeout` | No | `2s`, `10s` | |
| `jobplane.http.ca-file` | No | (none: the JVM's list) | PEM file with the CA certificates to trust, for a server whose certificate comes from a company's own CA |
| `jobplane.http.allow-unencrypted` | No | `false` | Allows an `http://` address, for a network that encrypts by itself and for trials |
| `jobplane.poll-wait` | No | `30s` | |
| `jobplane.logs.capture` | No | `ON_FAILURE` | Which logs the server may ask for: `NONE`, `ON_FAILURE`, `ALL` |
| `jobplane.logs.max-size` | No | `64KB` | |
| `jobplane.instance.attributes` | No | (empty) | Extra instance attributes, merged last |

**Kubernetes agent (`jobplane.*`)**

| Property | Required | Default | Purpose |
|---|---|---|---|
| `jobplane.server-url`, `jobplane.token` | Yes | | As in the starter |
| `jobplane.http.ca-file`, `.allow-unencrypted` | No | (none), `false` | As in the starter |
| `jobplane.agent.namespaces` | Yes | | The namespaces whose CronJobs it watches |
| `jobplane.agent.run-now-namespaces` | No | (none) | Those of them in which run now is allowed ([§11.3](#113-kubernetes-agent)) |
| `jobplane.agent.read-only` | No | `false` | The agent only watches, and changes nothing |
| `jobplane.agent.default-time-zone` | No | `UTC` | The time zone of the cluster, for CronJobs without a `timeZone` |
| `jobplane.logs.capture` | No | `ON_FAILURE` | `ON_FAILURE` or `NONE` |

The chart sets these from its values, and gives the agent only the rights that they need.

## 14. Observability

**Health checks** (Spring Boot Actuator, on the management port)

| Check | What it looks at | When it fails |
|---|---|---|
| `/actuator/health/liveness` | The replica itself, and nothing else | Kubernetes restarts the replica |
| `/actuator/health/readiness` | The replica has started with every partition in place, and it can reach the database (`readinessState`, `db`) | The replica gets no new requests until the check passes again |

- **The database counts for readiness.** Spring Boot leaves it out by default, so `application.yml` adds it: `management.endpoint.health.group.readiness.include: readinessState,db`. Without its database, a replica can't answer anything. If only one replica has lost it, the others take over its requests. If all of them have, the load balancer answers with `503`, or there's no answer at all. Connectors try again in both cases, for as long as it takes ([§11.1](#111-connector-core)).
- **It never counts for liveness.** A restart can't bring the database back, so an outage would only restart every replica over and over.
- **A new replica gets 10 minutes to start.** While it updates the database, it answers no health check at all. The chart has a startup probe for that ([§16.3](#163-updating-the-database)).
- **A short peak does no harm.** The chart's probe asks every 10 s, waits up to 5 s for the answer, and takes a replica out only after three failures in a row. So it doesn't matter if the connection pool is used up for a moment.

**Metrics**

| Metric | Type | Tags |
|---|---|---|
| `jobplane.ingest.events` | Counter | `type` (`UNKNOWN` for one the server doesn't know), `outcome` (`accepted`, `rejected`, `duplicate_batch`), `code` (why an event was rejected: `INVALID_EVENT`, `TIMESTAMP_OUT_OF_RANGE`, `UNKNOWN_JOB` or `UNKNOWN_SERVICE`; otherwise `none`) |
| `jobplane.ingest.batch.duration` | Timer | |
| `jobplane.ingest.lag` | Timer with a bucket at 30 s | (received time minus event time, see below) |
| `jobplane.api.errors` | Counter | `api` (`connect`, `management`). Every answer with `500` ([§8](#8-error-handling)) |
| `jobplane.evaluator.tick.duration` | Timer | |
| `jobplane.evaluator.jobs.checked` | Counter | |
| `jobplane.evaluator.last_success` | Gauge (timestamp) | (when this replica last finished a round of checks) |
| `jobplane.findings` | Counter | `type`, `transition` (`raised`, `cleared`) |
| `jobplane.alerts.active` | Gauge | `type`, `severity` |
| `jobplane.notifications.deliveries` | Counter | `channelType`, `outcome` (`sent`, `retried`, `failed`) |
| `jobplane.notifications.oldest_waiting` | Gauge (seconds) | (age of the oldest message that's still `PENDING`; 0 if there's none) |
| `jobplane.events.oldest_unfinished` | Gauge (seconds) | (age of the oldest internal event that hasn't been handled; 0 if there's none, [§10.17](#1017-internal-events-that-arent-handled)) |
| `jobplane.control.longpoll.waiters` | Gauge | |
| `jobplane.control.commands` | Counter | `type`, `outcome` |
| `jobplane.control.notify.reconnects` | Counter | |
| `jobplane.db.deadlocks` | Counter | `operation`. Should stay at 0 ([§10.14](#1014-lock-order-and-deadlocks)) |
| `jobplane.agents.connected` | Gauge | `connectorType` (`SPRING_STARTER`, `KUBERNETES_AGENT`, or `OTHER` for any other name) |
| `jobplane.maintenance.last_success` | Gauge (timestamp) | `task` (partitions, retention, downsampling, learning, keys, republish) |
| `jobplane.connector.buffer.size` | Gauge | (connector side) |
| `jobplane.connector.events.dropped` | Counter | `reason` (`buffer_full`, `batch_dropped`, `turned_down`; connector side) |
| `jobplane.connector.ship.failures` | Counter | `reason` (`no_answer`, `busy`, `server_error`, `refused`, `token`; connector side) |

- **Counters start at 0.** Every counter is registered with all its tag values as soon as the process starts, which works because the values come from enums. That's also why `connectorType` doesn't pass on a name that somebody else has chosen: each new one would add a time series. Prometheus looks for increases. A counter that first shows up with a 1, such as `jobplane.db.deadlocks`, would hide exactly that first case.
- **A new replica isn't overdue.** Its `last_success` gauges begin with the time it started.
- **Four gauges describe the whole installation, not one replica:** `jobplane.alerts.active`, `jobplane.agents.connected`, `jobplane.notifications.oldest_waiting` and `jobplane.events.oldest_unfinished`. Every replica reads them from the database once a minute, so all of them show the same number. An alert takes the highest one, not the sum.
- **Late reports need the bucket.** Prometheus can't work out a percentile from a plain timer. So `jobplane.ingest.lag` also counts how many reports arrived within 30 s (`serviceLevelObjectives`), and the rest are the late ones. It covers starts and ends that are new and belong to a job Jobplane already knew (`isKnownJob` in [§10.1](#101-event-batch-ingest)). Otherwise, runs from before the install would look late, and so would everything a restarted Kubernetes agent reports again. If a host's clock is fast, the difference can be negative. It then counts as 0, because a timer refuses negative values.
- **The connector's numbers belong to the app.** They appear next to the app's own metrics, wherever those go, so the app's team sees them and Jobplane doesn't. The Kubernetes agent has a port of its own for them ([§11.3](#113-kubernetes-agent)).
- **Logs:** Spring Boot structured logging (JSON). MDC carries `traceId`, `spanId`, `environment`, `agentId`, `jobId`, `runId`. Major events log at info. Failures log at error, with the trace ID and without secrets.
- **Traces:** OpenTelemetry spans for each API call, batch ingest, evaluator batch and notification delivery. The server sends them over HTTP (OTLP) to the address in [§13](#13-configuration-properties), in the background and with at most 10 s for each try. If the trace viewer is down, they're thrown away, and nothing waits for it. One request in ten leaves a trace, unless you change that, but every request has a trace ID in its log lines and in an error answer. Spans don't hold headers or bodies, so no token ends up in the trace viewer.
- **Every request starts a trace of its own.** By default, Spring Boot takes over the trace ID that a caller sends, and with it the caller's choice whether to keep the trace. An app that traces everything would then make the server do the same, for every batch and every poll. So `management.tracing.propagation.consume` is set to an empty list.
- **Work after the commit belongs to the same trace.** A listener runs on another thread, and by default it would lose the trace ID there. With `spring.task.execution.propagate-context` switched on, its log lines and spans carry the ID of the request that caused them. Only an event that's tried again later ([§10.17](#1017-internal-events-that-arent-handled)) has lost it.
- **A run's trace** belongs to the app that ran the job. The connector sends its ID with the run ([§11.2](#112-spring-boot-starter)), and the UI links to it.
- **When Jobplane itself is down,** it can't tell anyone. That alert has to come from your own monitoring: no replica has answered for 2 minutes, or none has finished a round of checks for 5 minutes ([system architecture §11](system-architecture.md#11-observability)).

## 15. Testing strategy

| Level | What | How |
|---|---|---|
| Unit | Rules (including double-run risk and lock settings at their boundaries, and missed runs after a pause, a new schedule and a late first run), calculators, sampling, redactor, token codec, cipher (also with several keys, and with one missing), URL validator, protocol validation, and the rules for migration files ([§16.3](#163-updating-the-database)) | JUnit, Mockito, AssertJ. No Spring context |
| Property-based | Calculator invariants (nothing is due between `lastExpectedBetween(a, b)` and `b`, and `nextExpectedAfter(t) > t`), histogram merge associativity, sampling always picks the first failures of a window and never more than its limits. Copies that take turns with a lock never raise `DUPLICATE_RUN`, and copies without one always do, whatever their offsets, delays, deploys, clocks, runs by hand and late reports ([§10.3](#103-double-runs)) | JUnit's `@ParameterizedTest` with a few thousand random inputs. The seed is fixed, so every run gets the same inputs, and a failure can be repeated |
| Characterization | Two years of due times in four time zones: `America/New_York`, `Europe/London`, `Australia/Lord_Howe` (its clocks change by 30 minutes) and `Asia/Kathmandu` (+05:45). The search for the last due time has to agree with going from one time to the next. `UnixCronTimes` has to agree with a check of every single minute, and with Kubernetes' own library, except on Lord Howe Island ([ADR-015](adr/ADR-015-each-schedulers-own-code-for-due-times.md)). A simulated job that runs on time never raises a `MISSED_RUN`, and one that leaves out a run raises exactly one. The same goes for a script that runs twice, only the first time or only the second time in the hour that comes twice | The real classes of Spring and Quartz. The times of Kubernetes are generated once with robfig/cron, the library in its CronJob controller, and committed |
| Integration | Repositories (upserts, `SKIP LOCKED` claims and desired-state changes with two concurrent transactions, two event batches that name the same jobs in opposite order, an event batch and a registration for the same jobs at the same moment, a provoked deadlock that the retry gets past, a webhook whose name leads to an internal address only on the second lookup, partition routing, retention deletes including an alert with delivery records), controllers with security, an audit entry from every endpoint that changes something ([§10.13](#1013-audit-trail)), every endpoint of `/api/v1` called by five callers with different roles, a server that doesn't start because one has no permission check ([§12.3](#123-authorization)), a `PATCH` that leaves a field out and one that sends `null` ([§7](#7-management-api-contract)), long-poll wake-up across two server contexts sharing one database, 50 polls that wait at the same time without holding a database connection, `SHOW` for the three PostgreSQL timeouts in [§10.15](#1015-database-time-limits), and a new server whose `/actuator/prometheus` lists every counter at 0 ([§14](#14-observability)) | Spring Boot tests against a real local PostgreSQL database `jobplane_test`. Flyway migrates once per run; a JUnit extension truncates tables between tests. No Testcontainers, no H2 |
| Connector | Starter inside a Spring Boot test app against a fake server (JDK `HttpServer`): discovery, events, pause gate, manual trigger, server outage (jobs unaffected, buffer bounded), a batch that is kept on `503` but dropped after ten answers of `500` so the next one gets through, a run's end that the server turns down (counted, and the connector registers again), an app without Micrometer, the trace ID from the MDC and from OpenTelemetry, ShedLock guard and lock settings reported, clustered Quartz reported as a guard, but not `@DisallowConcurrentExecution` with Quartz's in-memory store, a run that Quartz repeats after a crash is sent without its due time, each point about Quartz in [§11.2](#112-spring-boot-starter) with Quartz 2.3 and 2.5, in memory and in a cluster, a copy that loses the ShedLock lock reports nothing (both ShedLock modes), run now on an `@Async` job, an `http://` address that's refused, and a server whose certificate is trusted only with `ca-file`. Each kind of job in [§11.2](#112-spring-boot-starter) also runs in an app without the starter, and both apps have to behave the same: they start, the job does its work, and nothing runs after the shutdown | Awaitility for asynchronous assertions, never sleeps. CI matrix: Spring Boot 2.7 on Java 11 and 17; Spring Boot 3.5, 4.0 and 4.2 on Java 17, 21 and 25; `jobplane-connector-core` alone on Java 11 and 25 |
| Kubernetes agent | Informers, mapping, suspend, trigger, `AlreadyExists`, read-only mode, no `TRIGGER` outside the run-now namespaces, a CronJob deleted while the agent runs, a schedule that someone else changes while an override is active | fabric8 `KubernetesMockServer` (CRUD mode). Nightly CI end-to-end on kind, which also tests the admission policy, because the mock server ignores it |
| End-to-end flows | Each flow below, happy path and primary failure path | Server + local PostgreSQL + demo Spring app + fake webhook receiver |
| UI | Login, job list, pause, run now. Nothing on any screen is blocked by the content security policy ([§12.1](#121-filter-chains)), so a new version of a library can't break a chart unnoticed | Playwright against the Compose stack in CI, in Chromium, Firefox and WebKit (Safari's engine). It always brings their newest versions, so the oldest ones that the UI supports aren't tested |
| API contracts | The endpoints, parameters and fields in the code are the ones in `contracts/openapi/`. Every protocol class has the same fields as its schema. Every request and answer in the integration tests matches the contract, and so does every example in it. What it refuses, the server turns down too, or leaves out that part ([§6](#6-connector-protocol-contract)) | springdoc-openapi reads the endpoints from the code, and `json-schema-validator` checks the messages. Both are only in the tests of `jobplane-server`, because they need Java 17, and the tests of `jobplane-protocol` also run on Java 11 |
| Older connectors | Every release adds the messages that its connectors send to the test data: registrations, event batches, polls, results and check-ins. The server, with its clock set to the day of the recording, has to accept all of them, and they have to match today's contract | JSON files in `jobplane-server/src/test/resources/messages/<version>/`. Checked in every build, however many versions there are |
| Upgrade | The newest release is upgraded to the new version while reports keep coming in, and then taken back. No migration takes longer than a minute on a database of full size | The Compose stack with the published images of that release and two replicas behind a load balancer. On the main branch with a small database, before every release with one of about 20 GB |
| Performance | 1,000 events/s sustained with ingest p95 under 200 ms; a full batch of 500 events stored in well under 5 s; 5,000 jobs evaluated within one tick; 1,000 instances sharing one token never get a `429`, and `jobplane.db.deadlocks` stays at 0. The Kubernetes agent starts with 3,000 CronJobs, their Jobs and pods in 768 MiB | Gatling (Java DSL), on the recommended sizes (see below) |

End-to-end business flows:

| Flow | Happy path | Primary failure path |
|---|---|---|
| Setting up an environment | An admin creates it, a channel, a route and a token, and gives someone a role. A connector registers there, and its first alert reaches the channel | A name that's taken: `409 ALREADY_EXISTS`. A role without an environment: `400`. A channel that a route names, or an environment that something belongs to, can't be deleted: `409` |
| Registration and discovery | Jobs appear with schedules and capabilities | Invalid token gives 401 and stores nothing |
| Run reporting | Runs and statistics appear | Server down: events buffered, delivered once later. A batch sent twice is stored once. A batch the server can't process is dropped: the run it would have ended becomes `LOST`, and later reports get through |
| Missed run | Alert, notification, auto-resolve | Channel answers `500` for an hour: "opened" and "resolved" then arrive in that order. `404`: `FAILED` at once. No success for 24 hours: `FAILED`, and visible on the alert |
| An event is handled late | The server stops between storing `FindingRaised` and opening the alert: the alert opens within about 2 minutes | The problem was over by then: the alert is opened and resolved in one go |
| A step keeps failing | A listener fails twice and then works: the alert opens at the third try, about 7 minutes later | It always fails: it's tried less and less often, set aside after 24 hours, and tried once more after a restart. `jobplane.events.oldest_unfinished` keeps rising all the while, and events for other listeners are handled as usual |
| Failed run | Alert and notification | Muted job: finding recorded, no notification |
| A job that keeps failing | It runs every 5 s on two instances (`concurrency = ALLOWED`) and always fails. After 10 minutes there's one alert, 3 rows with a log, and all 240 runs are in the totals. A manual run in between has its row and its log | The answer to a batch gets lost, so the connector uploads all the logs it has for it: `204` for each, and only the wanted ones are stored |
| Pause across two instances | Both skip, resume works | Job without `PAUSE`: 409 |
| The checks start anew | A CronJob is resumed after five days, a weekly job becomes a monthly one, and an app plans its first run for 10 minutes after the start: no alert for runs that weren't due any more, or not yet | The next run that's really missing raises `MISSED_RUN` |
| A job the connector can't see into | The app starts, and the job in a `final` class runs as it does without Jobplane. Its page says why its runs can't be seen | It doesn't run: no `MISSED_RUN`, because nobody can tell. Once the class is open, the next missing run raises one |
| Quartz job | It's found with its schedule, also if the app adds it while running. Its runs, their due times and the log of a failed one are there. Resumed after a missed due time, it runs at its next regular time | All threads are busy at the due time: Quartz makes up for the run, and it counts as the one that was due. If the job drops late runs: `RUN_SKIPPED`, and `MISSED_RUN` after the grace |
| Another schedule | On two clustered Quartz instances, one change counts for both, survives a restart of both, and can be taken back. The job doesn't start because of it | 30 February or `0 0 25 * * ?`: `422 INVALID_SCHEDULE`. A `@Scheduled` job: `409 CAPABILITY_NOT_SUPPORTED`. The app's code sets another schedule as well: shown as not in force |
| A job that its app deletes | It's out of the list within 2 minutes, its runs stay, and there's no alert when it would have been due | Another instance still has it: it stays. The app's database is away: no job disappears. A new release doesn't have it: it's still checked |
| Run now | Exactly one run on one of two instances | Agent dies after claim: command becomes `UNKNOWN` |
| Run now on a chosen instance | The run executes on the chosen pod and its run row names that instance | Chosen pod silent: `409 INSTANCE_NOT_AVAILABLE`; clustered Quartz: `TARGETED_TRIGGER` not offered |
| Instance crashes mid-run | Pod killed mid-run: the run becomes `LOST` (`INSTANCE_SILENT`) within about 90 s, counts toward `FAILED_RUN`, and shows on that instance | Network blip shorter than 90 s: the run stays `RUNNING` and finishes normally |
| Graceful shutdown mid-run | The run becomes `INTERRUPTED` (`SHUTDOWN`), the instance goes straight to `GONE`, and there's no alert | Late report on a `LOST` run: status replaced, summary counts moved, not doubled |
| A service's only instance restarts | Back after 60 s: no alert, not even for a job that runs every 5 s, and a waiting "run now" goes to the new instance | Not back after 2 minutes: one `SERVICE_SILENT` and no `MISSED_RUN`. A cron run that was due in the gap: `MISSED_RUN`, because nothing ran it |
| Instances view | Three instances listed with what each is running, its last outcome and its counts | Gone instance older than 7 days no longer listed; its runs still name it |
| Duplicate run | Two instances without a guard raise one `DUPLICATE_RUN`: for a cron job at once, for a job that runs every 10 s after about 5 minutes | `concurrency = ALLOWED`: no alert. Neither for two instances that take turns with a lock, even if the job runs every minute |
| Double-run risk | Two instances of a nightly job without a lock raise `DUPLICATE_RISK` about 5 minutes after they start. So do two with Quartz's `@DisallowConcurrentExecution` and its in-memory store | ShedLock or clustered Quartz detected: no warning. A rolling deploy of an app with one copy: none either |
| Lock settings | `lockAtLeastFor` shorter than the measured clock gap raises `GUARD_MISCONFIGURED` | Settings that cover the gap and the job's runtime: no finding |
| Work group | Two services sharing a work key: `DUPLICATE_RISK` while both are active, one `DUPLICATE_RUN` on the representative job when both run | Both use the same ShedLock lock name: no risk warning |
| Run now while running | `409 RUN_IN_PROGRESS` while another instance runs a run-once job | `concurrency = ALLOWED`: command accepted |
| Check-in API | `curl` start and finish; a daily job that doesn't check in the next day raises `MISSED_RUN`. When the clocks go back, a script that runs only once raises nothing | Finish retried without `runId`: counted twice (documented) |
| A connector for another platform | A small client that was written only from `connector-api.yaml` registers as `PYTHON_APSCHEDULER`: its jobs show up under that name, its runs are recorded, and it gets a pause and a run now | It stops answering: its run becomes `LOST`. If it registered with `runsElsewhere`, the run stays in flight |
| A job disappears | A job that a release no longer has still raises `MISSED_RUN` when it's due. Removing it closes the alert and keeps its history | Removing a job that a live instance still has: `409 JOB_IN_USE`. An app that keeps adding and deleting jobs: a missed run of another job is still found |
| Silent service | One `SERVICE_SILENT`, no missed-run storm | Rolling deploy within 2 minutes: no alert |
| Only one group silent | The Kubernetes agent is down while the app runs: one `SERVICE_SILENT`, no `MISSED_RUN` for CronJobs, and the app's own jobs are still checked | All copies of the app are gone while the Kubernetes agent runs: one `SERVICE_SILENT`, and the CronJobs are still checked |
| Server outage | Down for 5 minutes with a job in progress: no alerts, and the run finishes normally. Down for a day: no job becomes `STALE` | An instance that crashed during the outage: its run becomes `LOST` once the 90 s wait is over |
| Database stops answering | A small TCP proxy between server and database stops forwarding during a save: `503` after about 9 s, and once it forwards again, the same batch is stored once. In between, readiness answers `503` and liveness `200` | The wake-up connection dies the same way: noticed within 20 s, and a pause made in between still arrives. A lock that stays busy: `503` after three tries, and nothing is dropped |
| Database restore | A pause made after the backup ends, and a new pause reaches running instances without a restart | An instance the restored database doesn't know gets `404`, registers again, and its buffered events are stored once |
| Kubernetes control | Suspend, reschedule and cancel, and run now in a namespace that allows it; undoing a pause or a reschedule still works after the agent restarted. A schedule that Git changed in the meantime stays | Run now in any other namespace: `409 CAPABILITY_NOT_SUPPORTED`. With the agent's own identity, Kubernetes refuses to change a CronJob's container or owner, and to delete a Job that no CronJob owns. `AlreadyExists` treated as success; read-only mode offers no controls |
| First install with CronJobs | The runs of the last week fill the history and raise no alert. The next run that fails does | A run that ended three weeks ago, sent anyway: `TIMESTAMP_OUT_OF_RANGE`, and the rest of its batch is stored |
| Server off for ten days | The missing daily partitions exist before the server is ready, and what connectors kept from the last week is stored | The Kubernetes agent restarts and reports the same Jobs again: nothing is counted twice, and no alert opens or closes |
| Kubernetes failures | An out-of-memory pod ends the run as `FAILED` (`OOM_KILLED`) with the pod and node recorded | The Kubernetes agent is silent, or hands over to its standby: its runs stay in flight, report their real outcome later, and can still be cancelled |
| Identity provider down | A replica starts. Connectors, people who are signed in and a valid JWT keep working, the JWT also after a key refresh has failed | A replica that started during the outage answers a JWT with `503`. A new sign-in shows an error within 10 seconds, also if several people try at once. It works once the provider is back, without a restart |
| Access control | Operator triggers a run. An admin of staging gives someone a role there. An auditor of production reads the audit trail, and also sees the roles given for all environments | Viewer gets 403; production logs need `OPERATOR` or `ADMIN`. A job in an environment where the caller has no role: `404`, as if it didn't exist. The admin of staging can't give anyone a role in production or in all environments, and can't add a channel. The auditor can't change anything |
| A script with a JWT | `GET /me` shows its `sub`. Once that has a role, the script pauses a job, and the audit trail names it | A JWT that was made for another app, or an ID token: `401`. No role yet: `403`. No audience configured: `401` for every JWT |
| Ending a sign-in | An admin signs someone out: their next click asks them to sign in | A sign-in that's more than 8 hours old ends, even if a page has sent requests all the time. Someone taken off `security.admins` is no longer an admin after the restart |
| Token revocation | Revoked token stops working | Next call returns 401 |
| A new encryption key | With a second key added, messages still get through. The nightly task encrypts every channel again, and then the server works without the first key | The first key is removed too early: messages wait, and are sent once it's back |
| A secret in an error message | A job fails, and its error quotes a password: the run's page shows `[REDACTED]`, and the alert message names only the type of the error | A connector that doesn't clean it: the server does, before it stores anything. Slack can't be reached: the alert's page says `TIMEOUT`, never the address |
| Audit trail | A pause, a run now, a job setting, a channel, a role and an alert resolved by hand each leave one entry with the person's name | A changed Slack address leaves the field's name, never the address. An event delivered twice leaves one entry |
| Server upgrade | Old and new replicas share the work: every report is stored once, there's no false alert, and connectors and open pages keep working. After going back, the old version reads everything the new one has stored | A migration fails: nothing of it stays, the new replica never gets ready, and the old ones keep working. A minor version was skipped: the new replica changes nothing and names the version to install first |
| A long database update | On `kind`, one that takes 3 minutes finishes without a restart, and a second new replica waits for it | The replica is killed in the middle: the next one starts the update from the beginning |
| Connectors of other ages | The starters of 1.0 and of the release before go through every flow with the new server | A newer connector sends an event type, a guard and an end reason that the server doesn't know: only the event is turned down, and the rest is stored ([§6](#6-connector-protocol-contract)) |
| A page that's open during an upgrade | It keeps working, and offers to reload 2 minutes after the last old replica has gone | While both versions answer, every page that's loaded is complete |

**The load test runs on the sizes that we recommend** ([HLD §11](architecture.md#11-non-functional-requirements-and-capacity)). The Compose file limits the two replicas to 1 vCPU and 1 GiB each, and PostgreSQL to 2 vCPUs and 4 GiB. Gatling plays 1,000 connected instances, and the database starts with about 20 GB of history, as in the upgrade test.

| Step | Load | What has to hold |
|---|---|---|
| A normal day | 400 events/s for 30 minutes | Each replica uses less than half of its CPU. Otherwise one couldn't manage alone |
| The target | 1,000 events/s for 30 minutes, then 3,000/s for one minute | What the Performance row above says, and the times for alerts, commands and lists in HLD §11 |
| One replica stops | 400 events/s for 10 minutes | The other one manages alone. No report is lost, and after the first minute nobody gets a `503` |
| Every run fails | 400 events/s for 10 minutes | Alerts still arrive in time, and no job has more rows or logs than [§10.2](#102-sampling-decision) allows |

- **It also measures what's only calculated so far:** CPU, heap, how long requests wait for a database connection (`hikaricp.connections.acquire`), the real size of a row, and how much write-ahead log a day leaves. If a recommended size turns out wrong, it's corrected before the release.
- **It needs a bigger machine.** GitHub's free ones have 4 CPUs and 14 GB of disk. The load test and the upgrade test run on a rented one with 8 CPUs, for example one of GitHub's larger runners. These cost extra, and need at least GitHub's Team plan.

Coverage target: 90% line and branch per module (JaCoCo, enforced in CI).

## 16. Releases and upgrades

During an upgrade, old and new replicas share one database, and connectors of any age talk to both. This section says what a version number promises, what two versions may share, how the database changes, and how a release gets out ([ADR-014](adr/ADR-014-one-version-number-and-compatibility.md)).

### 16.1 Versions

The server, the UI, the Kubernetes agent, the charts and the libraries share one version number, `MAJOR.MINOR.PATCH`. One Git tag, such as `v1.5.0`, releases all of them.

| Step | What it may change | How to install it |
|---|---|---|
| Patch (1.4.2 to 1.4.3) | Fixes only. Nothing changes in the database, the protocol or the settings | At any time. Skipping some is fine |
| Minor (1.4 to 1.5) | New features. It may change the database ([§16.3](#163-updating-the-database)). APIs, protocol and settings only grow | One at a time. Going back one is fine |
| Major (1.9 to 2.0) | Takes away something people rely on, or ends the support for an old version of Java, Spring Boot, Kubernetes or PostgreSQL | From the last minor version before it, after the steps in its release notes |

- **What people rely on** is more than the two APIs: also webhook messages, settings, chart values, metric names, and the starter's annotations and public classes. None of these is renamed or removed within a major version. The release notes say at least one minor version ahead what the next major version will take away.
- **The promises start with 1.0.** Before that, every minor version may change anything.
- **Only the newest release gets fixes.** Each older one that's kept alive would multiply the work for every fix, and minor versions are made to be installed without risk.

From here on, "one release" means one minor version.

**Connectors of any age.** Every connector that speaks protocol v1 works with every server that offers v1, and it can skip as many releases as its team likes. A legacy app may not be deployed for years, so promising only the release before wouldn't be enough.

| Pair | What happens |
|---|---|
| Old connector, new server (the normal case) | Everything works as before. The connector only lacks what came later |
| New connector, old server | It works, but the server doesn't store what it doesn't know ([§6](#6-connector-protocol-contract)). That's why the server is upgraded first |

- **A breaking change** needs `/connect/v2`. The server then offers both for at least two years, and taking v1 away is a new major version. `agent.protocol_version` shows who would be left behind, and so does the Agents screen.
- **A new control always comes with a new capability.** The server sends it only to instances that have declared it, so a connector never gets an instruction it doesn't know. If one does anyway, it answers `REJECTED`.
- **A connector for another language or platform** doesn't wait for a release of the server, because it chooses the names for itself and its kinds of jobs ([§6](#6-connector-protocol-contract)).
- **A new endpoint is announced** by a new field in the answer to a registration. An older server doesn't send that field, so a newer connector knows that it can't use the endpoint yet.
- **The same holds for `/api/v1`.** It only grows, and a breaking change would mean `/api/v2` next to it.

### 16.2 What two versions share

During an upgrade, and after going back a release, each version meets what the other one has stored. So a change takes two steps. The pattern is called *expand, then contract*: add first, remove one release later.

| What they share | The first release | One release later |
|---|---|---|
| New tables and columns | Adds them. A new column may be empty or has a constant default, because the old version doesn't fill it | May rely on them, once its own migration has filled the gaps |
| Tables and columns that aren't needed any more | Stops using them. A column that can't be empty gets a default, so that new rows can leave it out | Drops them |
| Status values, formats of stored JSON and encrypted values, and the Kubernetes agent's annotations on CronJobs | Can read the new one, but doesn't write it yet. The `CHECK` already allows it | Writes it |
| New internal events, listeners and fields (`event_publication`) | Adds them. A new field can be `null`, because the events of the old version don't have it | May rely on them |
| Internal events that aren't needed any more | Stops publishing them, but keeps the type and its listener for the ones still waiting | Removes both |
| The wake-up message (`pg_notify`) | Adds optional fields | — |

- **Why a new status value takes two releases:** a replica that reads a value it doesn't know fails with an error, because it can't turn it into its enum. That would hit the old replicas during the upgrade, and every replica after going back.
- **Nothing is renamed.** A rename would take several releases, and a poor name isn't worth that.
- **A new listener doesn't hear everything.** An event is stored only for the listeners that the publishing replica knows. What old replicas publish during the upgrade never reaches a new one. If it can't miss anything, it has to catch up from the tables.
- **An event that an old replica doesn't know** stays in the table until a new replica handles it ([§10.17](#1017-internal-events-that-arent-handled)).
- **Sign-in sessions** contain only classes of Spring Security, which can read those of another version. Nothing of our own goes into a session. If one can't be read all the same, it counts as signed out, and the log has a warning: the converter that reads it returns `null`. Otherwise, every request of this person would end in a `500`, and their open page would even keep the session alive by asking again and again.
- **The tables of Spring Modulith and Spring Session** follow the same rule when a new version of theirs changes them.

### 16.3 Updating the database

Flyway runs when a replica starts, before anything else, while the old replicas keep working. So an update has to be safe at every moment, and quick.

**Safe at every moment:**

- **Every migration runs in one transaction,** which is Flyway's default for PostgreSQL. If it fails or is cut off, nothing of it stays, and the next try runs it again. Migrations that were finished before it stay, which does no harm, because the old replicas can ignore them. A statement that can't run in a transaction, such as `CREATE INDEX CONCURRENTLY`, isn't allowed. If one failed, Flyway would refuse every later start until someone had repaired it by hand. A unit test checks every file for this.
- **One replica at a time.** The others wait for Flyway's lock. By default they'd give up after 50 s, so `application.yml` sets `spring.flyway.lock-retry-count: -1`, which means "keep waiting".
- **No version is skipped.** Every release knows the oldest database it can update. If the database is older than that, the replica stops before it changes anything, and its log says which version to install first (`SkippedVersionCheck`, a Flyway callback). Otherwise, the new version could rely on work that the skipped one would have done, such as a background task.
- **Enough time.** While Flyway works, no health check answers. The chart's startup probe asks `/actuator/health/liveness` every 5 s and allows 120 failures, so a replica has 10 minutes before Kubernetes restarts it. The other two probes start only after that. `progressDeadlineSeconds` is 900 instead of 600, so that Kubernetes doesn't report the upgrade as stuck too early.

**Quick:** a migration may take one minute at most on a database of full size ([HLD §11](architecture.md#11-non-functional-requirements-and-capacity)). The upgrade test measures it ([§15](#15-testing-strategy)), and the release notes say how long to expect. These rules keep it that way:

| Change | How it's done |
|---|---|
| A new column | Without a default, or with a constant one, so PostgreSQL leaves the existing rows alone. In the history tables, old rows stay empty until they're dropped. In a small table, the migration fills them |
| A new status value | The `CHECK` is replaced by a wider one with `NOT VALID`, so PostgreSQL doesn't read the whole table. New rows are checked all the same |
| A new index on a history table | It's created `ON ONLY` the parent table, which takes no time, and every new partition gets it by itself. The older partitions get it from `PartitionMaintenance`, one at a time and with `CONCURRENTLY`, so no save has to wait. That step doesn't exist yet: the first release that needs such an index adds it |
| New values in many old rows | Not in a migration. A background task does it in small steps. Before the next release relies on it, its migration checks that nothing is left. If something is, the new replica stops, the old ones finish the work, and a later try succeeds |
| Changes to several busy tables | One migration for each, because a migration keeps its locks until it ends |

**When something goes wrong:**

| What goes wrong | What happens |
|---|---|
| A table is busy for more than 2 s ([§10.15](#1015-database-time-limits)) | The migration is undone, the replica stops, and Kubernetes starts it again |
| The replica is killed in the middle | PostgreSQL undoes the migration, and the next replica starts it from the beginning |
| Its node fails | The same, as soon as PostgreSQL has noticed it, which takes about 90 s |
| The migration contains a mistake | It fails at every try. The new replica never gets ready, so the upgrade stops, and the old replicas keep working. `helm rollback` ends the attempt |
| It takes longer than 10 minutes | Kubernetes would cut it off again and again. A release that needs more time says so in its notes, and the chart value `startupProbe.failureThreshold` gives it |

- **Going back:** the old version starts on the newer database, because Flyway ignores migrations it doesn't know (`*:future`, its default). `helm rollback` doesn't undo a migration, and doesn't need to.
- **`helm upgrade` with `--wait` or `--rollback-on-failure` needs `--timeout 15m`.** Otherwise Helm gives up after 5 minutes, and with the second one it also goes back to the old version.
- **No separate Kubernetes Job for the update.** It would need its own access to the database and its secrets, and Docker Compose would need yet another way. The startup probe is a few lines in the chart.

### 16.4 Publishing a release

Only the release workflow in GitHub Actions publishes. Nobody does it from their own computer, so nobody has to have the keys there.

1. A maintainer creates the version tag. Nobody else can.
2. The workflow runs every check again, plus the load and upgrade tests ([§15](#15-testing-strategy)). These two run on a bigger machine that's rented only for them.
3. The job that publishes belongs to the protected environment `release`, so it waits until a maintainer has approved it. The keys exist only there, and no other job can read them. As soon as there are two maintainers, nobody can approve their own release.
4. It publishes the images and charts first and the libraries after that, because nothing can be taken back from Maven Central. The release page on GitHub comes last.

| What | Where | How to check where it comes from |
|---|---|---|
| The images of the server and the Kubernetes agent, and both charts | GitHub's container registry (charts as OCI artifacts) | A GitHub artifact attestation, which names the workflow and the commit. It's signed without a key of our own. `gh attestation verify` checks it |
| `jobplane-protocol`, `jobplane-connector-core` and `jobplane-spring-boot-starter`, with sources and Javadoc | Maven Central | The project's GPG signature. Maven Central requires one |
| The OpenAPI files of both APIs, and three lists of libraries (SBOMs, in the CycloneDX format): for the server, the UI and the Kubernetes agent | The release page on GitHub | The release is immutable: GitHub signs the list of its files, and nobody can change them or move the tag afterwards |

- **A number is never used twice.** If publishing stops halfway, the next patch version replaces it.
- **The GPG key** has one more copy, offline.
- **The workflow has few rights itself.** Each job gets only the `permissions` it needs. Actions from others are named by commit, not by tag, so nobody can swap them.
- **The approval step and the attestations need a public repository,** unless you have GitHub Enterprise.
- **The UI has a list of its own,** because its packages are easy to overlook. The CycloneDX plugin for Maven writes the other two lists, and sees only Java libraries. A scan of the image can't find the packages either, because the UI is one finished file there. So the build also runs `npm sbom --sbom-format cyclonedx --omit dev`. It leaves out the tools that only build the UI. GitHub's own alerts watch those.

**Scans for known vulnerabilities.** A library can be fine on the day of the release and known to be vulnerable a month later. So the newest release is scanned as well:

| When | What is scanned | With |
|---|---|---|
| Every pull request | The three lists of libraries, and both images | Grype |
| Every night | The same for the newest release | Grype |
| Every night | The Java libraries of the main branch and of the newest release, as a second opinion | OWASP Dependency-Check |

- **Grype needs no key and no account.** So it also works for a pull request from a fork, which gets no secrets from GitHub. It loads its own database, and stops if that is more than 5 days old.
- **Dependency-Check gets its data from the NVD,** which is very slow without a key. So it runs only at night, on code that's already ours, and a pull request never sees the key.
- **A pull request fails** if a finding is `high` or `critical` and there's a fix for it. An exception goes into `.grype.yaml`, with its reason.
- **Code from a fork never runs with our keys.** Its checks start with the event `pull_request`. No workflow uses `pull_request_target`, which would hand them over.

What happens with a finding at night:

- **It opens an issue.** If it affects Jobplane, a patch release follows, also when only the Java or the operating system inside an image has to be newer.
- **Users hear about it** from a security advisory on GitHub and from the release notes.
- **Anyone can report a problem privately.** `SECURITY.md` says how.
- **GitHub switches scheduled workflows off** when nothing has happened in a public repository for 60 days. So its own alerts for vulnerable libraries are on as well.

### 16.5 The UI during an upgrade

There are no sticky sessions. During an upgrade, one request of a page can reach an old replica, and the next one a new replica. In a normal build, a page and its scripts are separate files, and every version gives them new names. A new page could then ask an old replica for a script that it doesn't have, and would stay blank. So the UI is built and served differently:

- **The UI is one file.** The build puts all scripts and styles into `index.html` (Vite with `vite-plugin-singlefile`, no code splitting). The first answer is the complete page, whichever replica gives it. Every address of the UI, such as `/jobs/…`, returns this page.
- **The license texts are in a file next to it** (`licenses.txt`). Most open-source licenses want their text to come with every copy, but the finished page doesn't have them. So Vite collects them for all packages in the page (`build.license`), and the *About* page links the file. If a package comes without a text, the build fails, so that nobody overlooks it.
- **The browser asks every time whether the page has changed** (`Cache-Control: no-cache`). `UiPage` answers by content, with the file's SHA-256 as the `ETag`, and never by date (`spring.web.resources.cache.use-last-modified: false`). The build of the image can give every file the same date. The browser would then be told that nothing has changed, and keep the old page after an upgrade.
- **The content security policy** allows only this script and these styles, by their hashes. `UiPage` computes them from the file at startup, so they always match ([§12.1](#121-filter-chains)).
- **An open page keeps working.** The API only grows, so an old page understands the answers of new replicas. For a few minutes, a new page can also meet an old replica. So for one release, it treats every new field as optional, and says "not available right now" when an endpoint is missing.
- **It offers to reload.** Every answer of `/api/v1` names the version of the replica that gave it (`Jobplane-Version`). Once a page has heard only from other versions for 2 minutes, the upgrade is over, and it shows a note with a button. It never reloads by itself, because someone may be filling in a form.

## 17. Open items for the specs

1. Complete the API contracts. `contracts/openapi/` has what the first change needs, and every later change adds its own part ([ADR-016](adr/ADR-016-api-contracts-written-by-hand.md)).
2. Spike: confirm with the real libraries what the prototype has shown ([§11.2](#112-spring-boot-starter)): that Jobplane's step runs inside ShedLock's lock in both of its modes, and that a run's trace ID is already there with Spring Cloud Sleuth and the OpenTelemetry Java agent. Also virtual-thread schedulers on Java 21+, and that one starter artifact loads cleanly on every version in the CI matrix.
3. Compare the due times with Quartz's own class and with the real robfig/cron ([§10.5](#105-missed-runs)). The prototype covered Spring's class, our own, and a copy of robfig/cron's algorithm ([ADR-015](adr/ADR-015-each-schedulers-own-code-for-due-times.md)).
4. Job identity across renames, and whether a work key should also carry identity across a rename.
5. UI wireframes.
6. Helm values, including the RBAC variants (read-only, the default, run now). The sizes are in [HLD §11](architecture.md#11-non-functional-requirements-and-capacity).
7. Product name and license.
8. Designs for `jobctl` and the Python adapter. A `jobctl` instance lives only as long as one run, so its sign-off must not make the service look silent.
9. Runs the Kubernetes agent watches need an end when their Job was deleted while nobody was watching, or when the report of their end was dropped.
10. Quartz with a database job store keeps pauses and schedule changes in its own tables. After a restart, the connector needs a way to recognise the ones it made, as the Kubernetes agent does.
11. Which value wins when a job setting is given in the code (`@JobplaneJob`) and also changed in the UI. If the code wins, the next deploy silently undoes the change.
12. Whether a skipped run gets a row of its own. `run.status` allows `SKIPPED`, but a `RUN_SKIPPED` event has no run ID, so skips are only counted in the summaries.
13. Jobs whose schedule doesn't fit into one expression: a method with several `@Scheduled` annotations, or a Quartz job with several triggers, a calendar that leaves out holidays, or a start or end date. Until that's decided, they're registered without a schedule: their runs are recorded, but neither a missing nor a double one is noticed.
