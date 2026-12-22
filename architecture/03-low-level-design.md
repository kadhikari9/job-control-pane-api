# Jobplane: low-level design

_Status: draft for review · 2026-12-17_

Companion documents: [system architecture](01-system-architecture.md) · [high-level design](02-high-level-design.md) · [decisions](../decisions/)

## 1. Scope and conventions

This document specifies packages, key types, the database schema, API contracts, state machines, algorithms, connector internals, security, configuration, observability and tests. It is the input for the implementation specs.

Conventions that apply everywhere:

- **Packages by responsibility** inside each module: `controller`, `service`, `repository`, `entity`, `dto` (`request`, `response`), `mapper`, `config`, `exception`, `event`, `client`.
- **Immutability:** in the server, DTOs, events and value types are Java records. The connector modules compile for Java 11, which has no records, so their value types are immutable Lombok `@Value` classes with `@Builder` ([ADR-013](../decisions/ADR-013-connector-compatibility-java11.md)). Entities use Lombok `@Getter` and explicit setters only where state changes. No `@Data` on entities.
- **Nullness:** JSpecify annotations (`@Nullable`, `@NullMarked` per package). Public methods return `Optional` instead of `null`, and never return `null` collections.
- **Schema changes** only through Flyway migrations.
- **Configuration** binds to validated `@ConfigurationProperties` records in the server. Environment-specific values are required and have no fallback. Tuning knobs have documented defaults in the records (`@DefaultValue`), never `${VAR:default}` in `application.yml` ([§13](#13-configuration-properties)). The starter is the exception: Bean Validation moved from `javax` to `jakarta` between Spring Boot 2 and 3, so it binds a JavaBean and validates it in code at startup, still failing fast.
- **Logging** through SLF4J with parameterized messages. Never log tokens, channel settings, or job log excerpts.
- **Design patterns are named** in Javadoc where used: Strategy (rules, schedule calculators, notification senders, job sources), Factory (schedule calculators, sender registry), Observer (domain events and their listeners).

## 2. Maven modules and dependencies

| Module | Java | Depends on | Notes |
|---|---|---|---|
| `jobplane-protocol` | 11 | Nothing at runtime (Lombok at compile time) | Protocol value classes, enums, `Uuid7`, JSON Schemas under `src/main/resources/schemas/v1` |
| `jobplane-connector-core` | 11 | `jobplane-protocol` | JDK `HttpClient`, buffering, control loop, redaction, vendored Gson streaming JSON (relocated, Apache 2.0 notice). No third-party runtime dependency |
| `jobplane-spring-boot-starter` | 11 | `connector-core`; provided by the app: Spring Boot 2.7, 3.x or 4.x, Spring AOP; optional: Quartz, Logback, ShedLock (detected by class name) | Uses only Spring APIs that are the same in Spring Framework 5.3 to 7, and no `javax.*` or `jakarta.*` API. Picks integrations with `@ConditionalOnClass` |
| `jobplane-server` | 25 | `jobplane-protocol`, Spring Boot 4, Spring Modulith, Spring Security, Spring Session JDBC, Spring Data JPA, Flyway, PostgreSQL driver, cron-utils, Resilience4j, Micrometer, OpenTelemetry, springdoc-openapi, Spring Mail, Lombok, MapStruct | |
| `jobplane-ui` | — | Node toolchain | Built by `frontend-maven-plugin` into `jobplane-server` static resources |
| `jobplane-agent-kubernetes` | 25 | `connector-core`, Spring Boot 4, fabric8 kubernetes-client | |

Test-only: JUnit 5, Mockito, AssertJ, Awaitility, jqwik, fabric8 mock server, Gatling (Java DSL), Playwright.

## 3. Server package structure

```text
io.jobplane.server
├── JobplaneServerApplication
├── shared         config, exception (ProblemDetail advice), web (pagination, ETag), time (Clock), id (Uuid7), observability
├── access         config (SecurityConfig), controller, service, repository, entity, dto, mapper,
│                  security (AgentTokenAuthenticationFilter, AgentPrincipal, AgentTokenCodec, JobplanePermissionEvaluator)
├── catalog        controller, service (CatalogService, DiscoveryReconciler), repository, entity, dto, mapper, event
├── ingest         controller (Registration, EventBatch, CheckIn, RunLog), service (EventBatchService, CheckInService,
│                  SamplingPolicy, RedactionService), repository (JdbcClient: RunWriteRepository, InFlightRepository,
│                  RollupRepository, IngestBatchRepository, ActivityRepository)
├── control        controller (DesiredState, Command, Poll, CommandResult), service (DesiredStateService, CommandService,
│                  InstructionService, LongPollRegistry, ControlNotifier, ControlNotificationListener), repository, entity, dto, mapper, event
├── detection      api (RunSignalHandler, AgentSignalHandler), evaluator (EvaluationScheduler, JobEvaluator, OverrunScanner,
│                  AgentLivenessScanner), rule (TimeDrivenRule, RunSignalRule and implementations),
│                  schedule (ScheduleCalculator, CronScheduleCalculator, IntervalScheduleCalculator, ScheduleCalculatorFactory, GracePolicy),
│                  service (FindingTransitionService), repository, event (FindingRaised, FindingCleared)
├── alerting       controller, service (AlertService), repository, entity, dto, mapper, event
├── notification   controller, service (NotificationDispatcher, RouteResolver, ChannelService),
│                  client (NotificationSender + SlackSender, DiscordSender, EmailSender, WebhookSender),
│                  security (OutboundUrlValidator, ChannelConfigCipher), repository, entity, dto, mapper
├── history        controller, service, repository, dto, mapper
├── audit          controller, service (AuditEventListener), repository, entity, dto
└── maintenance    service (PartitionMaintenance, RetentionService, RollupDownsampler, DurationLearner), repository
```

Each top-level package is a Spring Modulith module. Sub-packages are internal by default. `detection.api` is exposed with `@NamedInterface("api")` so `ingest` can call it. A `ModularityTests` class runs `ApplicationModules.of(JobplaneServerApplication.class).verify()` in the build.

## 4. Key types

```mermaid
classDiagram
    class ScheduleCalculator {
        <<interface>>
        +lastExpectedAtOrBefore(Instant) Optional~Instant~
        +nextExpectedAfter(Instant) Optional~Instant~
    }
    ScheduleCalculator <|.. CronScheduleCalculator
    ScheduleCalculator <|.. IntervalScheduleCalculator
    ScheduleCalculatorFactory ..> ScheduleCalculator : creates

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

`OverrunScanner` and `AgentLivenessScanner` are not rules: they scan in-flight runs and agents in bulk and emit outcomes through the same `FindingTransitionService`. `DuplicateRiskRule` and `GuardSettingsRule` also run at registration, through `AgentSignalHandler.onAgentRegistered(serviceId)`, so risks show up before the first run ([§10.3](#103-double-runs)).

```java
/** Computes expected start times for one job (Strategy; created by ScheduleCalculatorFactory). */
public interface ScheduleCalculator {

    /** Latest expected start at or before {@code instant}, or empty when none exists. */
    Optional<Instant> lastExpectedAtOrBefore(Instant instant);

    /** First expected start strictly after {@code instant}, or empty when none exists. */
    Optional<Instant> nextExpectedAfter(Instant instant);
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

/** Sends one alert message to one channel type (Strategy, chosen by NotificationSenderRegistry). */
public interface NotificationSender {
    ChannelType channelType();
    DeliveryResult send(NotificationMessage message, ChannelConfig config);
}
```

Connector-side types ([§11](#11-connector-internals)):

```java
/** Integrates one scheduling framework with Jobplane (Strategy). */
public interface JobSource {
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

Flyway `V1__baseline.sql`. PostgreSQL 16+. Time-based partitions are created at runtime by `PartitionMaintenance` before the server reports ready. `V2__modulith_event_publication.sql` and `V3__spring_session.sql` copy the schemas of the Spring Modulith and Spring Session versions in use, so no library creates tables on its own.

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
    owner               varchar(256),
    max_replicas_hint   integer,              -- from the Kubernetes watcher (Deployment or HPA)
    replicas_hint_at    timestamptz,
    created_at          timestamptz  NOT NULL,
    last_seen_at        timestamptz,
    version             bigint       NOT NULL,
    UNIQUE (environment_id, name)
);

-- Detection's own per-service state (silence tracking).
CREATE TABLE service_activity (
    service_id       uuid          PRIMARY KEY REFERENCES service (id),
    silent_since     timestamptz,
    active_findings  varchar(24)[] NOT NULL
);

CREATE TABLE agent (
    id                 uuid         PRIMARY KEY,
    environment_id     uuid         NOT NULL REFERENCES environment (id),
    instance_id        uuid         NOT NULL UNIQUE,
    connector_type     varchar(32)  NOT NULL,
    connector_version  varchar(32)  NOT NULL,
    protocol_version   smallint     NOT NULL,
    host               varchar(255),
    attributes         jsonb        NOT NULL,  -- OpenTelemetry resource attributes: service.instance.id, host.name, k8s.pod.name, k8s.node.name, process.pid, service.version
    status             varchar(16)  NOT NULL CHECK (status IN ('ACTIVE', 'SILENT', 'GONE')),
    clock_skew_ms      integer,
    registered_at      timestamptz  NOT NULL,
    last_seen_at       timestamptz  NOT NULL,
    deregistered_at    timestamptz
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
    source_type                varchar(32)   NOT NULL CHECK (source_type IN ('SPRING_SCHEDULED', 'QUARTZ', 'K8S_CRONJOB', 'CHECKIN', 'CLI')),
    schedule_kind              varchar(16)   NOT NULL CHECK (schedule_kind IN ('CRON', 'FIXED_DELAY', 'FIXED_RATE', 'NONE')),
    cron_expression            varchar(128),
    cron_dialect               varchar(16)   CHECK (cron_dialect IN ('UNIX', 'QUARTZ', 'SPRING')),
    interval_ms                bigint,
    time_zone                  varchar(64)   NOT NULL,
    concurrency                varchar(16)   NOT NULL CHECK (concurrency IN ('SINGLE_EXPECTED', 'ALLOWED')),
    single_run_guard           varchar(32),  -- SHEDLOCK, QUARTZ_CLUSTER, QUARTZ_NO_CONCURRENCY, K8S_CONTROLLER, DECLARED; null = none detected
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
    desired_state_seq          bigint        NOT NULL,
    frequency_class            varchar(8)    NOT NULL CHECK (frequency_class IN ('HIGH', 'NORMAL')),
    status                     varchar(16)   NOT NULL CHECK (status IN ('ACTIVE', 'STALE', 'REMOVED')),
    first_seen_at              timestamptz   NOT NULL,
    last_reported_at           timestamptz   NOT NULL,
    version                    bigint        NOT NULL,
    UNIQUE (service_id, job_key),
    CONSTRAINT job_schedule_shape CHECK (
           (schedule_kind = 'CRON' AND cron_expression IS NOT NULL AND cron_dialect IS NOT NULL AND interval_ms IS NULL)
        OR (schedule_kind IN ('FIXED_DELAY', 'FIXED_RATE') AND interval_ms > 0 AND cron_expression IS NULL)
        OR (schedule_kind = 'NONE' AND cron_expression IS NULL AND interval_ms IS NULL))
);
CREATE INDEX job_desired_seq_idx ON job (desired_state_seq);
CREATE INDEX job_work_key_idx    ON job (work_key) WHERE work_key IS NOT NULL;

-- Hot state, updated on every run. Kept apart from the definition so updates stay HOT and small.
CREATE TABLE job_activity (
    job_id                       uuid          PRIMARY KEY REFERENCES job (id),
    last_started_at              timestamptz,
    last_finished_at             timestamptz,
    last_outcome                 varchar(16),
    last_scheduled_activity_at   timestamptz,  -- latest scheduled start or pause skip (never a manual run)
    consecutive_failures         integer       NOT NULL,
    consecutive_successes        integer       NOT NULL,
    duplicate_windows            integer       NOT NULL,
    single_windows               integer       NOT NULL,
    last_expected_checked_at     timestamptz,
    next_check_at                timestamptz,
    reported_next_fire_at        timestamptz,  -- from the framework, when the connector knows it
    last_sampled_at              timestamptz,
    observed_runs                integer       NOT NULL,  -- capped at 1,000,000
    learned_p95_ms               bigint,
    active_findings              varchar(24)[] NOT NULL
) WITH (fillfactor = 70);
CREATE INDEX job_activity_next_check_idx ON job_activity (next_check_at);

CREATE TABLE agent_job_state (
    agent_id           uuid          NOT NULL REFERENCES agent (id) ON DELETE CASCADE,
    job_id             uuid          NOT NULL REFERENCES job (id),
    capabilities       varchar(16)[] NOT NULL,
    actual_paused      boolean,
    actual_schedule    varchar(128),
    applied_state_seq  bigint,
    last_started_at    timestamptz,  -- scheduled starts on this agent; used for duplicate detection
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
);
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
    status         varchar(16)   NOT NULL CHECK (status IN ('RUNNING', 'SUCCEEDED', 'FAILED', 'INTERRUPTED', 'SKIPPED', 'LOST')),
    end_reason     varchar(24)   CHECK (end_reason IN ('EXCEPTION', 'EXIT_CODE', 'OOM_KILLED', 'EVICTED', 'DEADLINE_EXCEEDED',
                                                       'BACKOFF_LIMIT', 'SHUTDOWN', 'CANCELLED', 'INSTANCE_SILENT', 'NO_REPORT')),
    trigger_type   varchar(16)   NOT NULL CHECK (trigger_type IN ('SCHEDULE', 'MANUAL', 'RETRY', 'UNKNOWN')),
    command_id     uuid,
    exit_code      integer,
    error_type     varchar(256),
    error_message  varchar(2048),
    host           varchar(255),
    executor       jsonb,                      -- where the run executed when that isn't the agent itself, e.g. the CronJob's pod and node
    trace_id       varchar(32),
    kept_because   varchar(16)   NOT NULL CHECK (kept_because IN ('ALWAYS', 'FAILURE', 'SLOW', 'MANUAL', 'SAMPLE')),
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

CREATE TABLE ingest_batch (
    batch_id      uuid         PRIMARY KEY,
    agent_id      uuid         NOT NULL,
    request_hash  bytea        NOT NULL,       -- SHA-256 of the request body
    received_at   timestamptz  NOT NULL
);
CREATE INDEX ingest_batch_received_idx ON ingest_batch (received_at);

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
    channel_id      uuid         NOT NULL REFERENCES notification_channel (id),
    created_by      varchar(256) NOT NULL,
    created_at      timestamptz  NOT NULL
);

CREATE TABLE notification_delivery (
    id          uuid          PRIMARY KEY,
    alert_id    uuid          NOT NULL REFERENCES alert (id),
    channel_id  uuid          NOT NULL REFERENCES notification_channel (id),
    event       varchar(16)   NOT NULL CHECK (event IN ('OPENED', 'RESOLVED')),
    status      varchar(16)   NOT NULL CHECK (status IN ('PENDING', 'SENT', 'FAILED')),
    attempts    integer       NOT NULL,
    last_error  varchar(1024),
    updated_at  timestamptz   NOT NULL,
    UNIQUE (alert_id, channel_id, event)
);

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
    subject_type    varchar(8)    NOT NULL CHECK (subject_type IN ('USER', 'GROUP')),
    subject         varchar(256)  NOT NULL,
    role            varchar(16)   NOT NULL CHECK (role IN ('VIEWER', 'OPERATOR', 'ADMIN')),
    environment_id  uuid          REFERENCES environment (id),  -- null = every environment
    created_by      varchar(256)  NOT NULL,
    created_at      timestamptz   NOT NULL,
    UNIQUE NULLS NOT DISTINCT (subject_type, subject, role, environment_id)
);

CREATE TABLE audit_event (
    id           uuid          NOT NULL,
    occurred_at  timestamptz   NOT NULL,
    actor_type   varchar(8)    NOT NULL CHECK (actor_type IN ('USER', 'AGENT', 'SYSTEM')),
    actor        varchar(256)  NOT NULL,
    action       varchar(64)   NOT NULL,
    target_type  varchar(32)   NOT NULL,
    target_id    varchar(128)  NOT NULL,
    details      jsonb         NOT NULL,
    trace_id     varchar(32),
    PRIMARY KEY (id, occurred_at)
) PARTITION BY RANGE (occurred_at);            -- monthly partitions
CREATE INDEX audit_target_idx ON audit_event (target_type, target_id, occurred_at DESC);

-- Element-wise sum of two equal-length histograms.
CREATE FUNCTION add_int_arrays(a integer[], b integer[]) RETURNS integer[]
    LANGUAGE sql IMMUTABLE STRICT
    AS $$ SELECT array_agg(x + y ORDER BY i) FROM unnest(a, b) WITH ORDINALITY AS t(x, y, i) $$;
```

The database role used by the server owns these tables. Readiness requires partitions for today and the next 7 days.

## 6. Connector protocol contract

Common to all `/connect/v1` requests:

| Item | Rule |
|---|---|
| Authentication | `Authorization: Bearer jp_agt_…` ([§12.2](#122-agent-tokens)) |
| Version header | `Jobplane-Protocol-Version: 1` (required) |
| Content | `application/json`, UTF-8. Timestamps are ISO-8601 UTC. Enums are UPPER_SNAKE strings. Field names are camelCase |
| Unknown fields | Ignored by both sides (forward compatibility) |
| Limits | Body up to 1 MB. Batches up to 500 events. Run log 64 KB. Registration up to 2,000 jobs |
| Timestamps accepted | Between now − 7 days and now + 5 minutes; other events are rejected individually |
| Client time header | `Jobplane-Client-Time` on every poll. The server stores a smoothed `client time − received time` as the agent's clock skew ([§10.3](#103-double-runs)) |
| Response header | `Jobplane-Server-Time` on every response, so connectors can log their own offset |

### 6.1 Registration

`POST /connect/v1/registrations` (scope `INGEST`)

```json
{
  "protocolVersion": 1,
  "instanceId": "0193f2c4-8f0e-7c2a-9d1e-5b7a1c2e3f40",
  "connector": { "type": "SPRING_STARTER", "version": "0.1.0" },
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
      "schedule": { "kind": "FIXED_DELAY", "intervalMs": 5000, "timeZone": "UTC" },
      "capabilities": ["PAUSE", "TRIGGER", "TARGETED_TRIGGER"],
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
      "concurrency": "SINGLE_EXPECTED",
      "singleRunGuard": { "type": "SHEDLOCK", "lockName": "invoice-close-day", "lockAtMostMs": 1800000, "lockAtLeastMs": 60000 },
      "workKey": "invoice-close-day",
      "owner": "billing-team",
      "labels": {},
      "graceSeconds": 600,
      "maxDurationSeconds": 1800,
      "nextFireAt": "2026-12-18T07:00:00Z"
    }
  ]
}
```

`200 OK`

```json
{
  "agentId": "0193f2c4-9a11-7b40-8c2d-0f6e5d4c3b2a",
  "pollWaitSeconds": 30,
  "stateSeq": 1287,
  "desiredState": [
    { "jobKey": "com.example.billing.InvoiceJob#closeDay", "paused": false, "scheduleOverride": null, "seq": 1201 }
  ],
  "warnings": [],
  "supportedProtocolVersions": [1]
}
```

Same `instanceId` returns the same `agentId`. An invalid schedule doesn't fail registration: the job is stored with `schedule.kind = NONE` and a warning is returned.

Instance attributes use OpenTelemetry resource attribute names, so the UI can show "billing-api · billing-api-7f9c-x2k4p on node-3" and build links to the same pod's traces and logs. At most 32 attributes, values up to 256 characters, all as strings. `host.name` is required; the rest are optional.

`TARGETED_TRIGGER` means "run now" can be pinned to this instance and is guaranteed to run here. The Spring starter offers it. Clustered Quartz doesn't (any node may pick up the triggered job), and neither does the Kubernetes watcher (Kubernetes picks the pod).

### 6.2 Event batches

`POST /connect/v1/event-batches` (scope `INGEST`)

```json
{
  "batchId": "0193f2c5-0001-7000-8000-00000000a001",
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

`202 Accepted`: `{ "accepted": 4, "rejected": [ { "index": 4, "code": "UNKNOWN_SERVICE", "message": "…" } ], "reRegister": false }`. A repeated `batchId` with the same body returns `202 { "duplicate": true }`. The same `batchId` with a different body returns `422 IDEMPOTENCY_KEY_REUSED`.

| Event | Required fields | Notes |
|---|---|---|
| `RUN_STARTED` | `runId`, `jobKey`, `startedAt`, `trigger.type` | `trigger.commandId` for manual runs |
| `RUN_FINISHED` | `runId`, `jobKey`, `startedAt`, `finishedAt`, `durationMs`, `status` (`SUCCEEDED`, `FAILED` or `INTERRUPTED`) | `durationMs` comes from a monotonic clock. `endReason` for anything but success: `EXCEPTION`, `EXIT_CODE`, `OOM_KILLED`, `EVICTED`, `DEADLINE_EXCEEDED`, `BACKOFF_LIMIT`, `SHUTDOWN`, `CANCELLED`. `executor` (OpenTelemetry attributes) when the run executed somewhere other than the agent, such as a CronJob's pod |
| `RUN_SKIPPED` | `jobKey`, `occurredAt`, `reason` (`PAUSED`, `OVERLAP`, `MISFIRED`) | `MISFIRED` counts as a missed run, not activity |
| `JOB_STATE` | `jobKey`, `appliedSeq` | Sent on change and every 10 minutes |
| `SERVICE_TOPOLOGY` | `service`, `maxReplicas` | Kubernetes watcher only |

### 6.3 Polls

`POST /connect/v1/agents/{agentId}/polls` (scope `CONTROL`). Body: `{ "sinceSeq": 1287, "waitSeconds": 30, "maxCommands": 5 }`.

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

`404 AGENT_NOT_FOUND` tells the connector to register again.

### 6.4 Command result, run log, deregistration

| Endpoint | Body | Responses |
|---|---|---|
| `PUT /connect/v1/commands/{commandId}/result` (`CONTROL`) | `{ "status": "SUCCEEDED" \| "FAILED" \| "REJECTED", "message": "…", "runId": "…" }` | `200`; same result again: `200`; different result after completion: `409 COMMAND_ALREADY_COMPLETED`; not claimed by this agent: `404` |
| `PUT /connect/v1/runs/{runId}/log` (`INGEST`) | `{ "startedAt": "…", "content": "…", "truncated": true }` | `204`; over 64 KB: `413` |
| `DELETE /connect/v1/agents/{agentId}` (`INGEST` or `CONTROL`) | None | `204`, also when already gone |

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

- An unknown job is created on the first check-in. Its service comes from the body or the token's `default_service`; with neither, the response is `422`.
- A schedule can be sent on any check-in, or set in the UI. Without one, the job is watched but never "missed".
- A finish without `runId` is recorded as an instant run, and retrying it double-counts. The docs say so.

## 7. Management API contract

Base path `/api/v1`. JSON, camelCase, UPPER_SNAKE enums. OpenAPI is generated by springdoc and published with each release.

**Pagination:** `?page=0&size=50&sort=lastStartedAt,desc` (size at most 200; sortable fields are whitelisted per resource).

```json
{ "data": [ … ], "page": { "number": 0, "size": 50, "totalElements": 812, "totalPages": 17 } }
```

**Optimistic concurrency:** resources that change return `ETag`. `PUT /jobs/{id}/desired-state` and `PATCH /alerts/{id}` require `If-Match`: missing gives `428`, stale gives `412`.

**Idempotency:** `POST /jobs/{id}/commands` requires `Idempotency-Key` (1–128 printable ASCII). The key is claimed by the unique `(job_id, idempotency_key)` constraint. Same key and same body returns the existing command with `200`. Same key and a different body returns `422 IDEMPOTENCY_KEY_REUSED`. Keys live as long as commands (90 days).

| Method and path | Request | Response | Errors |
|---|---|---|---|
| `GET /jobs` | filters: `environment`, `service`, `health`, `status`, `q` | `Page<JobSummaryResponse>` | |
| `GET /jobs/{id}` | | `JobDetailResponse` | `404` |
| `PATCH /jobs/{id}` | `JobSettingsRequest` | `JobDetailResponse` | `400`, `404` |
| `GET /jobs/{id}/desired-state` | | `DesiredStateResponse` (with convergence) | `404` |
| `PUT /jobs/{id}/desired-state` | `DesiredStateRequest`, `If-Match` | `DesiredStateResponse` | `409 CAPABILITY_NOT_SUPPORTED`, `412`, `422 INVALID_SCHEDULE`, `428` |
| `POST /jobs/{id}/commands` | `CommandRequest`, `Idempotency-Key` | `202 CommandResponse` (`200` on replay) | `409 CAPABILITY_NOT_SUPPORTED`, `409 NO_LIVE_AGENT`, `409 INSTANCE_NOT_AVAILABLE`, `409 RUN_IN_PROGRESS`, `422 IDEMPOTENCY_KEY_REUSED` |
| `GET /commands/{id}` | | `CommandResponse` | `404` |
| `GET /jobs/{id}/instances` | `includeGone` (default `true`: gone instances from the last 7 days) | `List<JobInstanceResponse>` | `404` |
| `GET /jobs/{id}/runs` | `from`, `to`, `status`, `agentId` (one instance) | `Page<RunSummaryResponse>` | |
| `GET /runs/{id}` | | `RunDetailResponse` | `404` |
| `GET /runs/{id}/log` | | `RunLogResponse` | `403` (production, below `OPERATOR`), `404` |
| `GET /jobs/{id}/stats` | `from`, `to`, `step` (`MINUTE`, `HOUR`) | `List<StatsPointResponse>` | `400` if the range is too wide for the step |
| `GET /alerts` | `status`, `environment`, `service`, `type` | `Page<AlertResponse>` | |
| `PATCH /alerts/{id}` | `AlertUpdateRequest` (`status`: `ACKNOWLEDGED` or `RESOLVED`), `If-Match` | `AlertResponse` | `409` invalid transition, `412`, `428` |
| `POST /agent-tokens` | `AgentTokenRequest` | `201 AgentTokenCreatedResponse` (full token, shown once) | `400` |
| `DELETE /agent-tokens/{id}` | | `204` (also when already revoked) | `404` |

Representative records:

```java
public record JobSummaryResponse(UUID id, String environment, String service, String jobKey, String displayName,
        ScheduleResponse schedule, JobHealth health, @Nullable Instant lastStartedAt, @Nullable RunStatus lastOutcome,
        @Nullable Instant nextExpectedAt, boolean paused, Set<Capability> capabilities, @Nullable String owner) { }

public record DesiredStateRequest(@NotNull Boolean paused, @Size(max = 128) @Nullable String scheduleOverride) { }

public record DesiredStateResponse(UUID jobId, boolean paused, @Nullable String scheduleOverride, long seq,
        Convergence convergence) {
    public record Convergence(int instances, int applied, List<InstanceState> notApplied) { }
    public record InstanceState(UUID agentId, String host, @Nullable Long appliedSeq, @Nullable String reason) { }
}

/** {@code targetAgentId} pins a TRIGGER to one instance; it needs the TARGETED_TRIGGER capability on that instance. */
public record CommandRequest(@NotNull CommandType type, @Nullable UUID targetRunId, @Nullable UUID targetAgentId) { }

public record JobInstanceResponse(UUID agentId, String shortId, String host, Map<String, String> attributes,
        AgentStatus state, Instant lastSeenAt, Set<Capability> capabilities, boolean desiredStateApplied,
        @Nullable RunningRun runningNow, @Nullable LastRun lastRun, InstanceCounts counts) {
    public record RunningRun(UUID runId, Instant startedAt, Duration runningFor, TriggerType trigger) { }
    public record LastRun(UUID runId, RunStatus status, @Nullable EndReason endReason, Instant startedAt,
            @Nullable Instant finishedAt) { }
    public record InstanceCounts(int runs, int failures, int lost, int interrupted) { }
}

public record CommandResponse(UUID id, UUID jobId, CommandType type, CommandStatus status, String requestedBy,
        Instant createdAt, @Nullable Instant completedAt, @Nullable String resultMessage, @Nullable UUID resultingRunId) { }

public record PageResponse<T>(List<T> data, PageMeta page) {
    public record PageMeta(int number, int size, long totalElements, int totalPages) { }
}
```

## 8. Error handling

One `@RestControllerAdvice` in `shared.exception` turns every error into RFC 9457 `application/problem+json`. Connector and management APIs share it.

```json
{
  "type": "urn:jobplane:problem:capability-not-supported",
  "title": "Capability not supported",
  "status": 409,
  "detail": "Job billing/ledger-export does not support RESCHEDULE.",
  "instance": "/api/v1/jobs/0193…/desired-state",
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
| `AccessDeniedException` | 403 | `FORBIDDEN` |
| `ResourceNotFoundException` (also used for other environments' resources) | 404 | `NOT_FOUND`, `AGENT_NOT_FOUND` |
| `CapabilityNotSupportedException` | 409 | `CAPABILITY_NOT_SUPPORTED` |
| `NoLiveAgentException` | 409 | `NO_LIVE_AGENT` |
| `RunInProgressException` | 409 | `RUN_IN_PROGRESS` |
| `InstanceNotAvailableException` (chosen instance not active, or it doesn't report the job) | 409 | `INSTANCE_NOT_AVAILABLE` |
| `InvalidStateTransitionException` | 409 | `INVALID_TRANSITION`, `COMMAND_ALREADY_COMPLETED` |
| `VersionMismatchException` | 412 | `PRECONDITION_FAILED` |
| `PayloadTooLargeException` | 413 | `PAYLOAD_TOO_LARGE` |
| `IdempotencyKeyReusedException` | 422 | `IDEMPOTENCY_KEY_REUSED` |
| `InvalidScheduleException` | 422 | `INVALID_SCHEDULE` |
| Missing `If-Match` | 428 | `PRECONDITION_REQUIRED` |
| `RequestNotPermitted` (rate limit) | 429 + `Retry-After` | `RATE_LIMITED` |
| `DataAccessResourceFailureException` | 503 + `Retry-After` | `SERVICE_UNAVAILABLE` |
| Anything else | 500 | `INTERNAL_ERROR` (no message, no stack trace; logged at error with the trace ID) |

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
| `LOST` | No outcome known: the instance stopped reporting mid-run (crash, out-of-memory kill, network loss), or a check-in never finished | `INSTANCE_SILENT`, `NO_REPORT` |
| `SKIPPED` | Not run because the job was paused | |

A `RUN_FINISHED` that arrives before its `RUN_STARTED` creates the terminal row directly. A late `RUN_STARTED` never overwrites a terminal status. A late report on a `LOST` run replaces `LOST` with the real outcome. `FAILED_RUN` counts `FAILED` and `LOST` runs as failures; `INTERRUPTED` runs don't count, so deploys and cancels don't raise alerts.

### 9.2 Command

```mermaid
stateDiagram-v2
    [*] --> PENDING: requested
    PENDING --> CLAIMED: an agent's poll claims it
    PENDING --> EXPIRED: not claimed within 10 minutes
    CLAIMED --> SUCCEEDED: result ok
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

### 9.4 Desired-state convergence

For each job, convergence is computed from `agent_job_state` rows of `ACTIVE` agents: an instance has applied the state when `applied_state_seq >= job.desired_state_seq` and its actual values match. If an instance applied a sequence but later reports different actual values twice in a row, its reason is "reverted by another controller" ([HLD §13](02-high-level-design.md#13-gitops-interplay)).

## 10. Algorithms

### 10.1 Event batch ingest

```text
handle(principal, request):
    require agent belongs to principal.environment (else 404)
    enforce size limits (413), protocol version (400)
    in one transaction:
        claimed = INSERT INTO ingest_batch ... ON CONFLICT (batch_id) DO NOTHING
        if not claimed:
            return stored hash == request hash ? 202 {duplicate} : 422 IDEMPOTENCY_KEY_REUSED
        jobs = one query: agent_job_state JOIN job for this agent, keyed by jobKey
        acc = new RollupAccumulator()
        inst = new InstanceAccumulator()                            -- per (agent, job): last run and counters
        for each event, in order:
            RUN_STARTED:
                INSERT run_in_flight ON CONFLICT DO NOTHING
                if job.frequencyClass == NORMAL: upsert run (status RUNNING, kept_because ALWAYS)
                update job_activity.last_started_at, and last_scheduled_activity_at when trigger is SCHEDULE
                inst.started(agent, job, runId, startedAt)
                detection.onRunStarted(signal)                      -- §10.3, recovery of MISSED_RUN
            RUN_FINISHED:
                DELETE FROM run_in_flight WHERE run_id = ? RETURNING *
                keep = samplingPolicy.decide(job, activity, event)  -- §10.2
                (firstTerminal, previous) = keep.isPresent()
                        ? upsertRun(event, keep)                    -- first move to SUCCEEDED, FAILED or INTERRUPTED
                        : (true, none)                              -- HIGH jobs: batch idempotency already applied
                if firstTerminal and previous == LOST: acc.moveFromLost(job, minute(startedAt), event)
                else if firstTerminal:                 acc.addRun(job, minute(startedAt), event)
                if firstTerminal: inst.finished(agent, job, event)  -- last status, end reason, counters
                update job_activity: last_finished_at, last_outcome, consecutive counters, observed_runs
                detection.onRunFinished(signal)                     -- failure, overrun recovery
            RUN_SKIPPED:
                acc.addSkip(job, minute(occurredAt))
                if reason != MISFIRED: update last_scheduled_activity_at
                else: detection.onMisfire(signal)                   -- raises MISSED_RUN immediately
            JOB_STATE:
                upsert agent_job_state actual values and applied_state_seq; set reported_next_fire_at
            SERVICE_TOPOLOGY:
                update service.max_replicas_hint, replicas_hint_at
        rollupRepository.upsertAll(acc)                             -- one statement per (job, minute)
        instanceRepository.applyAll(inst)                           -- one update per (agent, job), not per run
    return 202 {accepted, rejected}
```

`acc.moveFromLost` subtracts one from `lost` and adds the run to its real outcome in the same minute bucket, so a run reported late is counted once. Lost runs have no known duration, so they stay out of the histogram until a late report supplies one.

Rollups count each run once: `NORMAL` runs through the run row's first terminal transition, `HIGH` runs through batch idempotency. In-app connectors never replay history. The Kubernetes watcher replays Jobs after a restart, but CronJobs are always `NORMAL` (their minimum period is one minute), so replays hit the run-row check.

Run upsert:

```sql
INSERT INTO run AS r (id, started_at, job_id, agent_id, scheduled_for, finished_at, status, end_reason, trigger_type,
                      command_id, exit_code, error_type, error_message, host, executor, trace_id, kept_because)
VALUES (:id, :startedAt, :jobId, :agentId, :scheduledFor, :finishedAt, :status, :endReason, :triggerType,
        :commandId, :exitCode, :errorType, :errorMessage, :host, :executor, :traceId, :keptBecause)
ON CONFLICT (id, started_at) DO UPDATE SET
    status        = CASE WHEN r.status IN ('SUCCEEDED', 'FAILED', 'INTERRUPTED') THEN r.status ELSE EXCLUDED.status END,
    end_reason    = CASE WHEN r.status IN ('SUCCEEDED', 'FAILED', 'INTERRUPTED') THEN r.end_reason ELSE EXCLUDED.end_reason END,
    executor      = COALESCE(r.executor, EXCLUDED.executor),
    finished_at   = COALESCE(r.finished_at, EXCLUDED.finished_at),
    exit_code     = COALESCE(r.exit_code, EXCLUDED.exit_code),
    error_type    = COALESCE(r.error_type, EXCLUDED.error_type),
    error_message = COALESCE(r.error_message, EXCLUDED.error_message),
    kept_because  = CASE WHEN r.kept_because = 'ALWAYS' THEN r.kept_because ELSE EXCLUDED.kept_because END;
```

`upsertRun` first locks and reads the previous status with `SELECT status FROM run WHERE id = :id AND started_at = :startedAt FOR UPDATE`, then runs the upsert. It reports `firstTerminal` when the previous status was absent, `RUNNING` or `LOST`, and the new status is `SUCCEEDED`, `FAILED` or `INTERRUPTED`. It also returns the previous status, so a late report on a `LOST` run moves its count instead of adding one.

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

```text
decide(job, activity, finished) -> Optional<KeptBecause>:
    if job.frequencyClass == NORMAL:             return ALWAYS
    if finished.status in (FAILED, INTERRUPTED): return FAILURE   -- kept: anything that didn't succeed
    if finished.trigger == MANUAL:               return MANUAL
    if activity.learnedP95 != null
       and finished.durationMs > 2 * learnedP95: return SLOW
    if activity.lastSampledAt == null
       or finished.startedAt - lastSampledAt >= sampleWindow (10 min):
        activity.lastSampledAt = finished.startedAt
        return SAMPLE
    return empty                                 -- summary only
```

`frequencyClass` is `HIGH` when the schedule's period is under 60 s (interval jobs, and cron expressions with seconds), computed at registration from two consecutive expected starts.

### 10.3 Double runs

Jobplane detects double runs and never provides the lock that prevents them ([ADR-012](../decisions/ADR-012-detect-double-runs-app-owns-locking.md)). Jobs with `concurrency = ALLOWED` are left out of every check below.

**Detection (`DUPLICATE_RUN`).** Runs inside the ingest transaction for `RUN_STARTED` events with `trigger = SCHEDULE`. The scope is the job, or its work group when it has a work key:

```sql
-- scopeKey is 'job:<jobId>', or 'work:<environmentId>:<workKey>' for a work group
SELECT pg_advisory_xact_lock(hashtextextended(:scopeKey, 0));
UPDATE agent_job_state SET last_started_at = :startedAt WHERE agent_id = :agentId AND job_id = :jobId;
SELECT count(*)
FROM agent_job_state s
JOIN job j     ON j.id = s.job_id
JOIN service v ON v.id = j.service_id
WHERE s.last_started_at >= :startedAt - make_interval(secs => :windowSeconds)
  AND j.concurrency = 'SINGLE_EXPECTED'
  AND ((:workKey IS NULL AND s.job_id = :jobId)
    OR (j.work_key = :workKey AND v.environment_id = :environmentId));
```

- **Window:** cron jobs use the grace period. Interval jobs use 0.8 × interval. A work group uses the largest window among its jobs.
- **Count above 1:** cron jobs raise `DUPLICATE_RUN` at once. Interval jobs increment `duplicate_windows` and raise at 3.
- **Count of 1:** reset `duplicate_windows` and increment `single_windows`. Clear at 3.
- **Where the alert goes:** for a work group, on the group's representative job (earliest `first_seen_at`, then lowest ID), with the jobs and agents involved in its details, so one problem gives one alert.

The advisory lock serializes concurrent batches from two agents for the same scope, so neither misses the other's start. A pod that lost a ShedLock lock reports no start at all ([§11.2](#112-spring-boot-starter)), so a working lock never causes a false alarm.

**Risk (`DUPLICATE_RISK`).** `DuplicateRiskRule` runs at registration (for every job of the registering service) and in the evaluator:

```text
risk(job):
    copies   = ACTIVE agents with an agent_job_state row for the job
    replicas = service.max_replicas_hint if updated within the last hour, else 0
    jobRisk  = job.singleRunGuard == null and (copies >= 2 or replicas >= 2)
    groupRisk = job.workKey != null and job is its group's representative
                and (jobs in the group with at least one ACTIVE agent) >= 2
                and not (every such job reports SHEDLOCK with the same guard_lock_name)
    return (jobRisk or groupRisk) ? Raise(DUPLICATE_RISK, copies, replicas, group) : Clear
```

Because registration runs the rule, a nightly job registered by three copies with no lock is flagged within seconds of startup, long before 02:00.

**Lock settings (`GUARD_MISCONFIGURED`).** `GuardSettingsRule` runs at registration and nightly after `DurationLearner`, for jobs whose guard is `SHEDLOCK`:

```text
skews   = clock_skew_ms of ACTIVE agents reporting the job
gap     = size(skews) >= 2 ? max(skews) - min(skews) : 0
runtime = job.maxDurationSeconds * 1000, else activity.learnedP95Ms, else unknown
leastTooShort = size(skews) >= 2 and job.guardLockAtLeastMs < gap + 1000
mostTooShort  = runtime known and job.guardLockAtMostMs < runtime
return (leastTooShort or mostTooShort) ? Raise(GUARD_MISCONFIGURED, gap, runtime, lock settings) : Clear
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
WHERE a.next_check_at <= :now AND j.status = 'ACTIVE'
ORDER BY a.next_check_at
LIMIT :batchSize
FOR UPDATE OF a SKIP LOCKED;
```

For each claimed job, in the same short transaction:

1. Skip the job if its service is silent.
2. Run the time-driven rules (`MissedRunRule`, `DuplicateRiskRule`).
3. Pass each outcome to `FindingTransitionService`.
4. Write the new `next_check_at`.

The loop repeats while full batches come back, for at most 2 s per tick. Replicas never see the same job twice in one pass.

`FindingTransitionService` compares the outcome with `active_findings`. It publishes `FindingRaised` or `FindingCleared` (persisted Modulith events) only when the set changes. Repeats only bump `alert.occurrences` through a lightweight call.

### 10.5 Missed runs

Cron jobs:

```text
if job paused (desired, or actual on every instance): clear MISSED_RUN; next_check_at = now + 1 min; return
lookback = now - grace
T = reportedNextFireAt if present and <= lookback, else calc.lastExpectedAtOrBefore(lookback)
if T empty or T <= lastExpectedCheckedAt:
    next_check_at = (reportedNextFireAt or calc.nextExpectedAfter(lookback)) + grace
    return NoChange
accounted = lastScheduledActivityAt >= T - min(grace, 60 s)
lastExpectedCheckedAt = T
next_check_at = calc.nextExpectedAfter(T) + grace
return accounted ? NoChange : Raise(MISSED_RUN, expectedAt = T)
```

After Jobplane itself has been down, only the most recent expected start is checked, so an outage of Jobplane doesn't cause a burst of alerts.

Interval jobs:

```text
if a run of this job is in flight: next_check_at = now + interval; return NoChange
anchor = (FIXED_DELAY ? lastFinishedAt : lastScheduledActivityAt) ?? earliest registered_at of the job's live agents
deadline = anchor + interval + grace
if now < deadline: next_check_at = deadline; return NoChange
next_check_at = now + max(interval, 30 s)
return Raise(MISSED_RUN, lastActivity = anchor)
```

`RecoveryRule` clears `MISSED_RUN` on the next scheduled `RUN_STARTED`.

### 10.6 Overruns and lost runs

`OverrunScanner` runs every 15 s, claiming `run_in_flight` rows in batches with `FOR UPDATE SKIP LOCKED`:

```text
effectiveMax = job.maxDurationSeconds
            ?? (activity.observedRuns >= 20 ? max(3 * learnedP95, 60 s) : null)
age = now - startedAt
if effectiveMax != null and age > effectiveMax: Raise(OVERRUN, runId, age)
if the run has no agent (a check-in) and age > (effectiveMax != null ? max(10 * effectiveMax, 24 h) : 24 h):
    endRun(run, LOST, NO_REPORT)
```

`RecoveryRule` clears `OVERRUN` when the run finishes or is ended. Runs that belong to an agent end as soon as that agent goes silent or deregisters ([§10.7](#107-agent-liveness-and-silent-services)), not after a time limit, so a crash shows up within about 90 s.

`endRun(run, status, reason)` is shared by both paths, in one transaction: delete the in-flight row; upsert the run row (always kept, `kept_because = FAILURE`); add it to the minute summary (`lost` or `interrupted`); update the instance's last run and counters in `agent_job_state`; update `job_activity`; call `detection.onRunFinished` so `FAILED_RUN` counts a lost run and `OVERRUN` clears.

### 10.7 Agent liveness and silent services

`AgentLivenessScanner` runs every 15 s:

```sql
UPDATE agent SET status = 'SILENT'
WHERE status = 'ACTIVE' AND last_seen_at < :now - make_interval(secs => :silentAfterSeconds)
RETURNING id;
```

- **Runs on a silent instance:** in the same transaction, every in-flight run of each newly silent agent ends with `endRun(run, LOST, INSTANCE_SILENT)`. This applies only to agents that execute their jobs themselves (the Spring starter, `jobplane-connector-core` users, `jobctl`). Runs observed by the Kubernetes watcher stay in flight while it is silent, because their pods are probably still running; when the watcher returns, its informers report the real outcome.
- **Runs on a deregistered instance:** `DELETE /connect/v1/agents/{agentId}` ends any in-flight run the connector didn't report with `endRun(run, INTERRUPTED, SHUTDOWN)`.
- **Pinned commands:** `PENDING` commands whose `target_agent_id` went silent or deregistered become `EXPIRED` with "target instance unavailable".
- **Gone:** agents silent for more than 24 hours become `GONE`. Gone agents (and their `agent_job_state` rows) are deleted after `retention.gone-agents` (7 days); run rows keep their `agent_id` and `host`, so history still names the instance.
- **Silent service:** a service becomes silent when it has had an agent in the last 24 hours, none of its agents is `ACTIVE`, and the latest graceful deregistration is more than 2 minutes old. The scanner then sets `service_activity.silent_since` and raises `SERVICE_SILENT`.
- **Recovery:** when an agent of the service registers or polls again, `AgentSignalHandler.onAgentActive` clears the finding. It also sets `next_check_at = now + grace` for the service's jobs, so the gap doesn't raise stale missed-run alerts.
- **Heartbeat writes:** polls update `last_seen_at` at most once every 15 s per agent.

### 10.8 Long-poll and LISTEN/NOTIFY

```text
poll(agentId, sinceSeq, wait):
    touch agent (throttled)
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

On graceful shutdown, every waiter completes with `204` so agents reconnect to another replica.

### 10.9 Command claim and expiry

```sql
WITH claimable AS (
    SELECT c.id
    FROM command c
    JOIN agent_job_state s ON s.job_id = c.job_id AND s.agent_id = :agentId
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

A sweep every 15 s:

- **Unclaimed:** `PENDING` commands past `expires_at` become `EXPIRED`.
- **Lost lease:** `CLAIMED` commands past `lease_expires_at` become `UNKNOWN`. They are never re-queued.
- **Late evidence:** ingest moves `UNKNOWN` to `SUCCEEDED` when a run with the matching `command_id` arrives.

### 10.10 Duration histogram and learned p95

Bucket upper bounds in milliseconds: `10, 50, 100, 250, 500, 1000, 2500, 5000, 10000, 30000, 60000, 300000, +∞` (13 buckets).

`DurationLearner` runs nightly:

1. Sum the last 7 days of hourly histograms per job.
2. Find the bucket where the cumulative count reaches 95%.
3. Interpolate linearly inside that bucket. The last bucket uses `duration_max_ms` as its upper bound.
4. Store the result in `learned_p95_ms`.

### 10.11 Partitions, retention and downsampling

`PartitionMaintenance` runs at startup (before readiness) and hourly, inside a transaction holding `pg_try_advisory_xact_lock(7301001)`, so only one replica works at a time:

- Create daily partitions for `run`, `run_log` and `run_rollup_minute` from today to today + 7 days. Create monthly partitions for `run_rollup_hour` and `audit_event` for the current and next two months.
- Detach and drop partitions older than their retention ([§13](#13-configuration-properties)).
- `RollupDownsampler` rewrites the last 48 hours of hourly rows from minute rows with replace semantics (`ON CONFLICT … DO UPDATE SET … = EXCLUDED…`), so re-running it is idempotent and late events are included.
- Delete `ingest_batch` rows older than 7 days in chunks of 10,000. Delete commands older than 90 days and resolved alerts older than 400 days.
- Re-submit incomplete Spring Modulith event publications older than 5 minutes.

## 11. Connector internals

### 11.1 Connector core

| Class | Responsibility |
|---|---|
| `JobplaneConnector` | Facade with `start()` and `stop()`. Registers in the background so app startup never waits. On stop, it reports any run still in progress as `INTERRUPTED` (`SHUTDOWN`), flushes for at most 2 s, then deregisters |
| `InstanceAttributes` | Builds the instance's OpenTelemetry attributes once at startup: `service.instance.id` (the instance ID), `host.name`, `process.pid`, `service.version`, and `k8s.pod.name`, `k8s.node.name`, `k8s.namespace.name` from the `POD_NAME`, `NODE_NAME` and `POD_NAMESPACE` environment variables (Kubernetes Downward API; the docs ship the snippet). Merges `OTEL_RESOURCE_ATTRIBUTES` when set, and `jobplane.instance.attributes` last |
| `JobplaneHttpClient` | JDK `HttpClient`: 2 s connect timeout, 10 s request timeout, poll timeout = wait + 5 s. Adds auth and version headers. Honours JVM proxy settings |
| `EventBuffer` | `ArrayBlockingQueue` (10,000). `offer` never blocks a job thread. When full, the oldest event is dropped and counted |
| `EventShipper` | Daemon thread `jobplane-shipper`. Drains up to 200 events or 1 s, assigns a `batchId` once, retries the same batch with exponential backoff and full jitter (1 s to 60 s) on 429, 503 or I/O errors. Drops malformed batches (400) with one error log. On 401 it pauses shipping and retries every 5 minutes |
| `ControlLoop` | Daemon thread `jobplane-control`. Long-polls, applies desired state through `JobSource`s, executes commands and reports results. Re-registers on `AGENT_NOT_FOUND` |
| `DesiredStateStore` | `ConcurrentHashMap` of job key to desired state plus the applied sequence. Lock-free `isPaused(key)` read on job threads |
| `RunReporter`, `RunHandle` | Creates run IDs (`Uuid7`), records wall-clock start and `System.nanoTime()` for duration, emits events |
| `RunLogBuffers` | One bounded buffer per running run: first 100 lines plus last 400 lines, 64 KB cap, at most 50 concurrent buffers |
| `LogRedactor` | Replaces secrets with `[REDACTED]` before upload: bearer tokens, `password=`/`secret=`/`token=`/`api_key=` pairs, AWS access keys, JWTs, GitHub tokens (`ghp_`, `github_pat_`), `jp_agt_` tokens, PEM private keys |
| `ProtocolJson` | Reads and writes protocol messages with the vendored Gson streaming `JsonReader` and `JsonWriter` (relocated to `io.jobplane.connector.internal.json`): ISO-8601 dates, camelCase fields, unknown fields ignored. No JSON library on the app's classpath is touched, so apps pinned to old Jackson versions can't conflict |

Host-app safety rules: no blocking on job threads, bounded memory, two daemon threads (plus the run-now thread, created only when the first run-now command arrives), no exceptions thrown into job code, and fail-open when the server is unreachable.

### 11.2 Spring Boot starter

**Activation:** `jobplane.enabled=true` turns the starter on. When enabled, `server-url` and `token` are required and validated at startup (fail fast). Off by default, so adding the dependency alone changes nothing.

**Compatibility:** one artifact for Spring Boot 2.7, 3.x and 4.x on Java 11 to 25 ([ADR-013](../decisions/ADR-013-connector-compatibility-java11.md)). Rules that keep it that way:

- Use only Spring APIs that are the same in Spring Framework 5.3 to 7 and Spring Boot 2.7 to 4 (scheduling annotations, `CronExpression`, AOP, `ApplicationContext`, `@ConditionalOn…`). Never use `javax.*` or `jakarta.*`.
- Register auto-configuration in both `META-INF/spring.factories` (read by Boot 2.7) and `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (read by Boot 2.7 to 4).
- Where Spring Boot moved a class, ship one small configuration per location and select it by class name, so the absent one never loads.
- Bind `JobplaneProperties` as a JavaBean and validate it in `afterPropertiesSet()`, because Bean Validation and `@ConstructorBinding` changed packages between Boot 2 and 3.

| Component | Behaviour |
|---|---|
| `JobplaneAutoConfiguration` | `@ConditionalOnProperty(prefix = "jobplane", name = "enabled", havingValue = "true")`. Builds the connector and turns on the `@Scheduled`, Quartz and Logback integrations with `@ConditionalOnClass` |
| `ScheduledMethodScanner` | `BeanPostProcessor` that records every `@Scheduled` and `@Schedules` method on the target class (`AopUtils.getTargetClass`, `MethodIntrospector`, `AnnotatedElementUtils.getMergedRepeatableAnnotations`). Resolves `${…}` placeholders and duration strings the same way Spring does. Uses only public API |
| `SpringScheduledJobSource` | `JobSource` for `@Scheduled`. Computes `nextFireAt` with Spring's own `CronExpression`, so daylight-saving behaviour matches the real scheduler. Capabilities: `PAUSE`, `TRIGGER`, `TARGETED_TRIGGER` (a manual run always executes in the JVM that claimed it) |
| `ScheduledJobAspect` | `@Around` advice on `@Scheduled` methods. When the job is paused (and this is not a manual run), it emits `RUN_SKIPPED` and returns without calling the method. Otherwise it starts a run, sets MDC (`jobplane.runId`, `jobplane.jobKey`), proceeds, reports the outcome and rethrows the original exception unchanged. Once the application context has started closing, a run that ends with an exception is reported as `INTERRUPTED` (`SHUTDOWN`) instead of `FAILED`, because the shutdown most likely caused it |
| `ManualTriggerExecutor` | Single thread (`jobplane-manual-trigger`), created on the first run-now command, with a queue of 10. Invokes the method on the bean proxy, so the aspect records the run as `MANUAL` with the command ID (passed in a `ThreadLocal` that is set and cleared around the call on this thread only). Rejects when the queue is full, or when a run of the same `SINGLE_EXPECTED` job is already in progress in this JVM. The server has already refused the command if any other copy was running it ([§10.3](#103-double-runs)) |
| `QuartzJobSource` | Discovers jobs and triggers (`CronTrigger` maps to `QUARTZ` dialect, `SimpleTrigger` to `FIXED_RATE`). Uses Quartz's own `getNextFireTime()`. Pause and resume use `pauseJob` and `resumeJob`. Trigger uses `triggerJob` with `jobplane.commandId` in the `JobDataMap`. Reschedule is offered only for jobs with exactly one `CronTrigger`. `TARGETED_TRIGGER` is offered only when the scheduler isn't clustered, because a clustered scheduler may run a triggered job on any node |
| `JobplaneQuartzListener` | `JobListener` and `TriggerListener`: `jobToBeExecuted` maps to `RUN_STARTED`, `jobWasExecuted` to `RUN_FINISHED`, `triggerMisfired` to `RUN_SKIPPED` with reason `MISFIRED` |
| `JobplaneLogbackAppender` | Attached to the root logger at startup. Captures lines whose MDC holds `jobplane.runId`. Child threads don't inherit MDC, so their lines aren't captured (documented) |
| `GuardDetector` | Detects ShedLock's `@SchedulerLock` by class name (no compile dependency) and reads its `name`, `lockAtMostFor` and `lockAtLeastFor`, resolving placeholders and falling back to the defaults set in `@EnableSchedulerLock`. Also detects clustered Quartz, `@DisallowConcurrentExecution`, and `@JobplaneJob(singleRunGuard = …)` |
| Aspect order | `ScheduledJobAspect` must run *inside* any lock advice, so a copy that loses the lock reports nothing. In ShedLock's `PROXY_SCHEDULER` mode the lock wraps the scheduled task, so this holds by construction. In `PROXY_METHOD` mode the starter gives its advisor lower precedence than ShedLock's |
| `@JobplaneJob` | Optional metadata: `key`, `displayName`, `owner`, `concurrency`, `workKey`, `graceSeconds`, `maxDurationSeconds`, `singleRunGuard` |
| `JobplaneHealthIndicator` | Always reports `UP` with details (connected, buffer size, dropped events). Monitoring must never fail the app's health check. Two small variants: one for the Spring Boot 2.7 and 3.x health API (`org.springframework.boot.actuate.health`), one for Spring Boot 4 (`org.springframework.boot.health.contributor`), each selected by class name |

Known limits, to confirm in an early spike: the aspect needs the bean to be proxyable (not `final`, including Kotlin classes without the `all-open` plugin). Such jobs are discovered and watched but have no capabilities. The spike also confirms the aspect order against both ShedLock modes.

### 11.3 Kubernetes agent

| Concern | Design |
|---|---|
| Scope | `jobplane.agent.namespaces` (required list). One informer set per namespace for CronJobs, Jobs, Pods, Deployments and HPAs |
| Leadership | fabric8 `LeaderElector` with a `LeaseLock` named `jobplane-agent` (15 s lease, 10 s renew). Only the leader runs informers and the connector. A replica that loses leadership deregisters and exits, and Kubernetes restarts it |
| Job mapping | `jobKey = <namespace>/<name>`. Schedule uses the `UNIX` dialect with `spec.timeZone`, or the configured cluster default (usually UTC). `concurrencyPolicy: Allow` maps to `ALLOWED`; `Forbid` and `Replace` map to `SINGLE_EXPECTED`. Guard is `K8S_CONTROLLER`. Owner comes from `jobplane.io/owner`, work key from `jobplane.io/work-key` |
| Run mapping | `runId` = Job UID. `startedAt` = `status.startTime`. Finished on the `Complete` or `Failed` condition. `scheduledFor` comes from the `batch.kubernetes.io/cronjob-scheduled-timestamp` annotation, or from the Job name suffix (scheduled time in minutes since epoch). `MANUAL` when annotated `cronjob.kubernetes.io/instantiate: manual`. `executor` is the pod and node that ran it (`k8s.pod.name`, `k8s.node.name`), so the run page names the real machine, not the watcher. Exit code and end reason from the last pod's termination (`OOMKilled` maps to `OOM_KILLED`, `Evicted` to `EVICTED`, a non-zero exit to `EXIT_CODE`) or the Job's condition (`DeadlineExceeded` to `DEADLINE_EXCEEDED`, `BackoffLimitExceeded` to `BACKOFF_LIMIT`). A Job deleted by a cancel command ends as `INTERRUPTED` (`CANCELLED`) |
| Logs | On failure, the last 400 lines (64 KB cap) of the failed pod's main container, redacted |
| Pause, resume | JSON merge patch `{"spec":{"suspend":true}}` and `false` |
| Reschedule | Validated with cron-utils (`UNIX`), then patched into `spec.schedule` |
| Run now | Creates a Job from `spec.jobTemplate`, named `<cronjob, truncated>-jp-<first 8 hex of commandId>`, annotated with `jobplane.io/command-id` and `cronjob.kubernetes.io/instantiate: manual`, owned by the CronJob. `AlreadyExists` counts as success. `TARGETED_TRIGGER` is never offered, because Kubernetes picks the pod |
| Cancel | Deletes the Job with background propagation |
| Replica hints | Finds the Deployment for each service by the same label rules as job mapping and reports `max(spec.replicas, hpa.maxReplicas)` as `SERVICE_TOPOLOGY` |
| Read-only mode | `jobplane.agent.read-only=true` declares no capabilities. The chart then binds a role without `patch`, `create` or `delete` |

RBAC. Bind the ClusterRole with a RoleBinding in each watched namespace, not a ClusterRoleBinding:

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
    verbs: ["get", "list", "watch", "create", "delete"]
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
kind: Role
metadata:
  name: jobplane-agent-leader-election
  namespace: jobplane
rules:
  - apiGroups: ["coordination.k8s.io"]
    resources: ["leases"]
    verbs: ["get", "create", "update"]
```

`create` on Jobs would let a compromised agent start arbitrary pods in the watched namespaces. For hardening, the chart can install a `ValidatingAdmissionPolicy` that only allows Jobs created by the agent's service account when they are owned by a CronJob.

## 12. Security implementation

### 12.1 Filter chains

| Order | Matcher | Configuration |
|---|---|---|
| 1 | `/connect/**` | Stateless. CSRF off (no cookies). `AgentTokenAuthenticationFilter`. Registrations, event batches, check-ins and run logs need `SCOPE_INGEST`; polls and command results need `SCOPE_CONTROL` |
| 2 | `/api/**`, `/oauth2/**`, `/login/**`, `/logout`, UI assets | OIDC login (backend-for-frontend) with Spring Session JDBC, so any replica serves any session. Session cookie `__Host-JOBPLANE_SESSION` (Secure, HttpOnly, SameSite=Lax). CSRF on, using Spring Security's SPA cookie-to-header pattern. Requests with a bearer JWT use the resource-server path and skip CSRF. RP-initiated logout at the IdP |
| 3 | Actuator, on the management port (not exposed by the Ingress) | Health probes and Prometheus scrape permitted. Everything else denied |

### 12.2 Agent tokens

- **Format:** `jp_agt_<43 base64url chars from 32 SecureRandom bytes>_<6-char CRC32 checksum>`. The checksum lets the server reject garbage without a database query, and lets secret scanners validate matches.
- **Storage:** only `SHA-256(token)` is stored, unique-indexed. Lookup is by hash.
- **Checks:** not revoked, not expired, scopes match the endpoint. `last_used_at` is updated at most once a minute per token.
- **Isolation:** every connector query filters by the token's environment. Resources of another environment return `404`, so they can't be probed.

### 12.3 Authorization

`JobplanePermissionEvaluator` resolves a target (job, alert, run, environment) to its environment, then to the caller's effective role. It takes the highest of the bindings for the user's email and IdP groups (claim set by `security.groups-claim`), for that environment or for all environments. Controllers use `@PreAuthorize("@access.can(#jobId, 'OPERATE')")`. Role lookups are cached per session for 60 s. With no binding, access is denied. Bootstrap admins come from required configuration.

### 12.4 Input limits

- Connector bodies up to 1 MB and management bodies up to 256 KB, enforced by a filter before parsing.
- Jackson `StreamReadConstraints`: nesting depth 20, string length 128 KB.
- Rate limits per token (Resilience4j `RateLimiter` registry keyed by token ID): event batches 50/s, check-ins 20/s. Polls are limited to 2/s per agent.

### 12.5 Secrets at rest

`ChannelConfigCipher` uses AES-256-GCM with a 12-byte random nonce, a 128-bit tag, and the channel ID as associated data. Stored layout: `version (1 byte) | key id (1 byte) | nonce | ciphertext and tag`. The key comes from `jobplane.server.security.encryption-key` (required, base64 of 32 bytes). The key-id byte leaves room for rotation later.

### 12.6 Outbound calls

`OutboundUrlValidator` checks every webhook URL when it is saved and again at send time:

- HTTPS only.
- The host is resolved, and every resolved address is rejected if it is loopback, private, link-local, unique-local, or a cloud metadata address, unless `notifications.allow-private-networks` is true.
- Redirects are not followed.

`WebhookSender` signs payloads: `Jobplane-Signature: t=<unix seconds>,v1=<hex HMAC-SHA256 of "t.body">` with a per-channel secret.

## 13. Configuration properties

Environment-specific values are required and have no fallback anywhere. Tuning defaults live in the properties records (`@DefaultValue`), not in `application.yml`.

**Server (`jobplane.server.*` and Spring)**

| Property | Required | Default | Purpose |
|---|---|---|---|
| `spring.datasource.url`, `.username`, `.password` | Yes | | Database |
| `spring.security.oauth2.client.registration.jobplane.*`, `…provider.jobplane.issuer-uri` | Yes | | OIDC login |
| `spring.security.oauth2.resourceserver.jwt.issuer-uri` | Yes | | API automation |
| `jobplane.server.public-url` | Yes | | Links in notifications, redirects |
| `jobplane.server.security.encryption-key` | Yes | | AES-256 key, base64 |
| `jobplane.server.security.bootstrap-admins` | Yes | | Subjects that start as `ADMIN` |
| `jobplane.server.security.groups-claim` | No | `groups` | IdP claim holding group names |
| `jobplane.server.ingest.max-batch-events` | No | `500` | |
| `jobplane.server.ingest.max-batch-size` | No | `1MB` | |
| `jobplane.server.ingest.max-log-size` | No | `64KB` | |
| `jobplane.server.ingest.batch-id-retention` | No | `7d` | Longer than any connector retry |
| `jobplane.server.control.long-poll-timeout` | No | `30s` | |
| `jobplane.server.control.command-lease` | No | `60s` | |
| `jobplane.server.control.command-ttl` | No | `10m` | |
| `jobplane.server.detection.tick` | No | `5s` | |
| `jobplane.server.detection.batch-size` | No | `200` | |
| `jobplane.server.detection.agent-silent-after` | No | `90s` | |
| `jobplane.server.detection.agent-gone-after` | No | `24h` | |
| `jobplane.server.detection.sample-window` | No | `10m` | |
| `jobplane.server.retention.runs`, `.run-logs`, `.rollups-minute`, `.rollups-hour`, `.audit`, `.commands` | No | `30d`, `14d`, `30d`, `400d`, `365d`, `90d` | |
| `jobplane.server.retention.gone-agents` | No | `7d` | How long gone instances stay on the Instances tab |
| `jobplane.server.ui.trace-url-template` | No | (none: links hidden) | Link from a run to its trace, e.g. `https://grafana.example.com/explore?traceId={traceId}` |
| `jobplane.server.ui.logs-url-template` | No | (none: links hidden) | Link from an instance or run to its logs; placeholders are instance attributes such as `{k8s.pod.name}` |
| `jobplane.server.notifications.timeout` | No | `5s` | Per outbound call |
| `jobplane.server.notifications.allow-private-networks` | No | `false` | SSRF guard override |

**Spring Boot starter (`jobplane.*`)**

| Property | Required | Default | Purpose |
|---|---|---|---|
| `jobplane.enabled` | No | `false` | Turns the starter on |
| `jobplane.server-url` | When enabled | | |
| `jobplane.token` | When enabled | | Agent token |
| `jobplane.service-name` | When `spring.application.name` is unset | `spring.application.name` | |
| `jobplane.flush-interval` | No | `1s` | |
| `jobplane.max-batch-events` | No | `200` | |
| `jobplane.buffer-capacity` | No | `10000` | |
| `jobplane.http.connect-timeout`, `.request-timeout` | No | `2s`, `10s` | |
| `jobplane.poll-wait` | No | `30s` | |
| `jobplane.logs.capture` | No | `ON_FAILURE` | `NONE`, `ON_FAILURE`, `ALL` |
| `jobplane.logs.max-size` | No | `64KB` | |
| `jobplane.instance.attributes` | No | (empty) | Extra instance attributes, merged last |

## 14. Observability

| Metric | Type | Tags |
|---|---|---|
| `jobplane.ingest.events` | Counter | `type`, `outcome` (`accepted`, `rejected`, `duplicate_batch`) |
| `jobplane.ingest.batch.duration` | Timer | |
| `jobplane.ingest.lag` | Distribution | (received time minus event time) |
| `jobplane.evaluator.tick.duration` | Timer | |
| `jobplane.evaluator.jobs.checked` | Counter | |
| `jobplane.findings` | Counter | `type`, `transition` (`raised`, `cleared`) |
| `jobplane.alerts.active` | Gauge | `type`, `severity` |
| `jobplane.notifications.deliveries` | Counter | `channelType`, `outcome` |
| `jobplane.control.longpoll.waiters` | Gauge | |
| `jobplane.control.commands` | Counter | `type`, `outcome` |
| `jobplane.control.notify.reconnects` | Counter | |
| `jobplane.agents.connected` | Gauge | `connectorType` |
| `jobplane.maintenance.last_success` | Gauge (timestamp) | `task` (partitions, retention, downsampling, learning, republish) |
| `jobplane.connector.buffer.size` | Gauge | (connector side) |
| `jobplane.connector.events.dropped` | Counter | (connector side) |
| `jobplane.connector.ship.failures` | Counter | `reason` (connector side) |

- **Logs:** Spring Boot structured logging (JSON). MDC carries `traceId`, `spanId`, `environment`, `agentId`, `jobId`, `runId`. Major events log at info. Failures log at error, with the trace ID and without secrets.
- **Traces:** OpenTelemetry spans for each API call, batch ingest, evaluator batch and notification delivery. Connectors forward the job's `traceId` in run events so the UI can link to the trace.

## 15. Testing strategy

| Level | What | How |
|---|---|---|
| Unit | Rules (including double-run risk and lock settings at their boundaries), calculators, sampling, redactor, token codec, cipher, URL validator, protocol validation | JUnit 5, Mockito, AssertJ. No Spring context |
| Property-based | Calculator invariants (`nextExpectedAfter(lastExpectedAtOrBefore(t)) > t`, monotonic results), histogram merge associativity, sampling never drops failures | jqwik |
| Characterization | Calculator against the real scheduler for two years of times, including daylight-saving days in `America/New_York`, `Europe/London`, `Australia/Lord_Howe` (30-minute shift) and `Asia/Kathmandu` (+05:45) | Spring `CronExpression` and Quartz `CronExpression` directly. Kubernetes fixtures generated once from robfig/cron, the library the CronJob controller uses, and committed |
| Integration | Repositories (upserts, `SKIP LOCKED` claims with two concurrent transactions, partition routing), controllers with security, long-poll wake-up across two server contexts sharing one database | Spring Boot tests against a real local PostgreSQL database `jobplane_test`. Flyway migrates once per run; a JUnit extension truncates tables between tests. No Testcontainers, no H2 |
| Connector | Starter inside a Spring Boot test app against a fake server (JDK `HttpServer`): discovery, events, pause gate, manual trigger, server outage (jobs unaffected, buffer bounded), ShedLock guard and lock settings reported, and a copy that loses the ShedLock lock reports nothing (both ShedLock modes) | Awaitility for asynchronous assertions, never sleeps. CI matrix: Spring Boot 2.7 on Java 11 and 17; Spring Boot 3.5 on Java 17, 21 and 25; Spring Boot 4.0 on Java 17, 21 and 25; `jobplane-connector-core` alone on Java 11 and 25 |
| Kubernetes agent | Informers, mapping, suspend, trigger, `AlreadyExists`, read-only mode | fabric8 `KubernetesMockServer` (CRUD mode). Nightly CI end-to-end on kind |
| End-to-end flows | Each flow below, happy path and primary failure path | Server + local PostgreSQL + demo Spring app + fake webhook receiver |
| UI | Login, job list, pause, run now | Playwright against the Compose stack in CI |
| Performance | 1,000 events/s sustained with ingest p95 under 200 ms; 5,000 jobs evaluated within one tick | Gatling (Java DSL) |

End-to-end business flows:

| Flow | Happy path | Primary failure path |
|---|---|---|
| Registration and discovery | Jobs appear with schedules and capabilities | Invalid token gives 401 and stores nothing |
| Run reporting | Runs and statistics appear | Server down: events buffered, delivered once later |
| Missed run | Alert, notification, auto-resolve | Channel returns 500: retries, then a visible `FAILED` delivery |
| Failed run | Alert and notification | Muted job: finding recorded, no notification |
| Pause across two instances | Both skip, resume works | Job without `PAUSE`: 409 |
| Run now | Exactly one run on one of two instances | Agent dies after claim: command becomes `UNKNOWN` |
| Run now on a chosen instance | The run executes on the chosen pod and its run row names that instance | Chosen pod silent: `409 INSTANCE_NOT_AVAILABLE`; clustered Quartz: `TARGETED_TRIGGER` not offered |
| Instance crashes mid-run | Pod killed mid-run: the run becomes `LOST` (`INSTANCE_SILENT`) within about 90 s, counts toward `FAILED_RUN`, and shows on that instance | Network blip shorter than 90 s: the run stays `RUNNING` and finishes normally |
| Graceful shutdown mid-run | The run becomes `INTERRUPTED` (`SHUTDOWN`) and raises no alert | Late report on a `LOST` run: status replaced, summary counts moved, not doubled |
| Instances view | Three instances listed with what each is running, its last outcome and its counts | Gone instance older than 7 days no longer listed; its runs still name it |
| Duplicate run | Two instances without a guard raise `DUPLICATE_RUN` | `concurrency = ALLOWED`: no alert |
| Double-run risk | Two instances of a run-once job without a lock raise `DUPLICATE_RISK` at registration, before the first fire | ShedLock detected: no warning |
| Lock settings | `lockAtLeastFor` shorter than the measured clock gap raises `GUARD_MISCONFIGURED` | Settings that cover the gap and the job's runtime: no finding |
| Work group | Two services sharing a work key: `DUPLICATE_RISK` while both are active, one `DUPLICATE_RUN` on the representative job when both run | Both use the same ShedLock lock name: no risk warning |
| Run now while running | `409 RUN_IN_PROGRESS` while another instance runs a run-once job | `concurrency = ALLOWED`: command accepted |
| Check-in API | `curl` start and finish, missed run detected | Finish retried without `runId`: counted twice (documented) |
| Silent service | One `SERVICE_SILENT`, no missed-run storm | Rolling deploy within 2 minutes: no alert |
| Kubernetes control | Suspend, run now, reschedule | `AlreadyExists` treated as success; read-only mode offers no controls |
| Kubernetes failures | An out-of-memory pod ends the run as `FAILED` (`OOM_KILLED`) with the pod and node recorded | Watcher silent: its runs stay in flight, then report their real outcome when it returns |
| Access control | Operator triggers a run | Viewer gets 403; production logs need `OPERATOR` |
| Token revocation | Revoked token stops working | Next call returns 401 |

Coverage target: 90% line and branch per module (JaCoCo, enforced in CI).

## 16. Open items for the specs

1. JSON Schemas for protocol v1 in `jobplane-protocol`, generated from the protocol classes and checked in CI.
2. Spike: confirm the `@Scheduled` aspect sees every scheduled invocation on Spring Boot 2.7 to 4.x, including virtual-thread schedulers on Java 21+, that one starter artifact loads cleanly on every version in the CI matrix, and runs inside ShedLock's interception in both of ShedLock's modes.
3. Characterization results for daylight-saving behaviour per framework.
4. Job identity across renames, and whether a work key should also carry identity across a rename.
5. UI wireframes.
6. Helm values and RBAC variants (full and read-only).
7. Product name and license.
8. Designs for `jobctl` and the Python adapter.
9. Timeout values for identity-provider calls and the database pool (connect, read, statement).
