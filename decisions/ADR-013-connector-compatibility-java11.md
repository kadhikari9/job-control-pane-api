# ADR-013: Connector libraries target Java 11 and Spring Boot 2.7+; the server and Kubernetes agent target Java 25

## Status
Proposed. Supersedes [ADR-007](ADR-007-connector-compatibility-java17.md).

## Date
2026-12-17

## Context
The connector libraries run inside other teams' applications, and a library compiled for a newer Java can't load in an older JVM. Many legacy applications still run Java 11 with Spring Boot 2.7. ADR-007's Java 17 floor excluded them, and a brief proposal to move everything to Java 25 was dropped for the same reason. Between Spring Boot 2.7 and 4, several APIs moved: `javax.*` became `jakarta.*` in Boot 3, health classes changed packages in Boot 4, and Boot 4 switched to Jackson 3. The server, the Kubernetes agent and `jobctl` run in their own processes, so they can use the newest platform.

## Decision
- `jobplane-protocol`, `jobplane-connector-core` and `jobplane-spring-boot-starter` compile with `--release 11`. `jobplane-server`, `jobplane-agent-kubernetes` and `jobctl` target Java 25.
- **The server and the Kubernetes agent use Spring Boot 4.2.** It gets free updates until the end of 2027, while those for 4.0 end on 2026-12-31.
- **One starter for Spring Boot 2.7, 3.x and 4.x.** It uses only Spring APIs that are the same across Spring Framework 5.3 to 7, and no `javax.*` or `jakarta.*` API at all. Where Spring Boot moved a class (the health indicator), two small configurations exist and are selected by class name. Auto-configuration is registered in both `META-INF/spring.factories` (Boot 2.7) and `AutoConfiguration.imports` (Boot 2.7 to 4).
- **Only Spring's scheduler gets a wrapped version of a job.** The starter takes the place of the class with which Spring finds `@Scheduled` methods, and gives the scheduler a proxy for each job. The app's own beans stay as they are. A job that can't be wrapped runs directly, as it does without Jobplane ([LLD §11.2](../architecture/03-low-level-design.md#112-spring-boot-starter)).
- **No third-party runtime dependencies in the connector.** JSON uses a vendored copy of Gson's streaming `JsonReader` and `JsonWriter` (Apache 2.0, relocated to `io.jobplane.connector.internal.json`, license notice included), the same approach the Sentry Java SDK takes. Apps pinned to old Jackson versions can't conflict with it. The `JsonCodec` abstraction from ADR-007 is removed.
- **Value types in Java 11 modules are immutable classes** with Lombok `@Value` and `@Builder`, because records need Java 16.
- **Starter properties are a JavaBean validated in code at startup** (fail fast with a clear message), because Bean Validation moved from `javax` to `jakarta` between Boot 2 and 3.
- **CI matrix:** Spring Boot 2.7 on Java 11 and 17; Spring Boot 3.5, 4.0 and 4.2 on Java 17, 21 and 25; `jobplane-connector-core` alone on Java 11 and 25. Of Spring Boot 4, it tests the first and the newest version, because 4.2 removed what 4.0 had only deprecated.

## Alternatives Considered

### Java 17 (ADR-007)
- Pros: records, Spring Boot 3 APIs, fewer versions to test.
- Cons: excludes Java 11 and Spring Boot 2.7 applications.
- Rejected: legacy apps are a main audience.

### Java 25 for every component
- Pros: one baseline; virtual threads and scoped values in the connector; smallest CI matrix.
- Cons: the starter would only load in apps already on Java 25.
- Rejected: far too few production apps qualify.

### Java 8
- Pros: reaches the oldest apps, including Spring Boot 2.7 on Java 8.
- Cons: no built-in HTTP client (`java.net.http` arrived in Java 11), so more transport code to write and test.
- Deferred: apps on Java 8 can still be watched through the check-in API, `jobctl` or the Kubernetes watcher. Revisit if users ask.

### One starter artifact per Spring Boot generation
- Pros: each artifact compiles against exactly one Spring Boot API.
- Cons: two or three artifacts to release, document and keep in step.
- Rejected while one artifact can stay on stable APIs. Revisit if Spring Boot APIs diverge further.

### An `@Aspect` around `@Scheduled` methods
- Pros: little code, and a well-known way.
- Cons: every bean with a job becomes a proxy for the whole app. An app with a job in a `final` class, or in a `private` method, then no longer starts. It also needs AspectJ, which a plain web app doesn't have.
- Rejected: switching the connector on must never break an app.

## Consequences
- The starter works in apps on Java 11 to 25 with Spring Boot 2.7 to 4.
- Connector modules can't use records, sealed types, switch expressions, virtual threads or scoped values. They use two daemon platform threads.
- The starter extends one of Spring's own classes, `ScheduledAnnotationBeanPostProcessor`. The method it overrides, `processScheduled`, is the same in Spring Framework 5.3 to 7.1, but Spring could change it one day. The CI matrix would show that before a release.
- The CI matrix is larger. It's the price of reaching legacy apps.
- A small, stable vendored JSON package needs its license notice kept.
- The Java 25 server reads the protocol classes from the Java 11 module without issue.
