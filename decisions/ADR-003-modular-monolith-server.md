# ADR-003: One server deployable, split into enforced modules with Spring Modulith

## Status
Proposed

## Date
2026-12-17

## Context
The server has distinct responsibilities: catalog, ingest, control, detection, alerting, notification, history, access, audit and maintenance. Self-hosters want one thing to deploy. The codebase still needs clear boundaries so it stays maintainable and can be split later if load demands.

## Decision
Build `jobplane-server` as one Spring Boot application. Each top-level package is a Spring Modulith module with internal sub-packages. Modules call each other only through exposed APIs or domain events. `ApplicationModules.verify()` runs in the build and fails on cycles or access to internals. Low-volume domain events use Modulith's persisted event publication. High-volume run signals use direct calls.

## Alternatives Considered

### Microservices (ingest, detection, API)
- Pros: independent scaling and deployment.
- Cons: more to deploy, network calls between parts, distributed transactions.
- Rejected: no part needs independent scaling at the targets, and it hurts self-hosting.

### Plain packages without enforcement
- Pros: no extra library.
- Cons: boundaries erode silently.
- Rejected: enforcement is cheap with Modulith.

## Consequences
- One image, one set of probes, one configuration.
- Module boundaries are tested on every build and documented by Modulith's generated diagrams.
- If ingest ever needs its own scaling, the `ingest` module is the seam to split along.
- The persisted event log must stay low-volume. Run events must never go through it.
