# ADR-007: Connector libraries target Java 17 and Spring Boot 3.2+; the server targets Java 25

## Status
Superseded by [ADR-013](ADR-013-connector-compatibility-java11.md): the connector libraries now target Java 11 and Spring Boot 2.7+.

## Date
2026-12-17

## Context
The connector runs inside other people's applications. Many still run Java 17 and Spring Boot 3.x. Spring Boot 4 moved to Jackson 3, while Boot 3 apps use Jackson 2. A connector that drags in its own versions of common libraries causes dependency conflicts in host apps. The server is ours to run and can use the newest platform.

## Decision
- `jobplane-protocol` and `jobplane-connector-core` target Java 17 and have no third-party runtime dependencies. They use the JDK `HttpClient`.
- JSON goes through a small `JsonCodec` interface. The starter provides Jackson 2 and Jackson 3 implementations and picks one at runtime with `@ConditionalOnClass`. Each uses its own fresh mapper, so host-app settings don't affect the protocol.
- The starter supports Spring Boot 3.2+ and 4.x, verified by a CI matrix: Boot 3.2, 3.5 and 4.0, on Java 17, 21 and 25.
- The server and the Kubernetes agent target Java 25 and Spring Boot 4.

## Alternatives Considered

### Shade a JSON library into the connector
- Pros: no runtime choice.
- Cons: larger jar; hidden copies of a library that may need security fixes.
- Rejected.

### Require Spring Boot 4 and Java 21+
- Pros: one code path, virtual threads in the connector.
- Cons: excludes most existing apps.
- Rejected.

## Consequences
- Connector-core can't use virtual threads. It uses two daemon platform threads.
- Two small codec classes to maintain.
- The CI matrix costs build time, and is the price of safe adoption.
