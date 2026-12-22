# ADR-009: One organization per installation

## Status
Proposed

## Date
2026-12-17

## Context
The first users are teams self-hosting Jobplane. A hosted offering is a possible business later. Adding a tenant column to every table, query and index now would cost effort and add a class of cross-tenant data-leak bugs, for a need that doesn't exist yet.

## Decision
Each installation serves one organization. Environments are the top-level grouping. If a hosted offering comes, it will run one isolated installation (or database) per customer.

## Alternatives Considered

### Tenant ID on every table now
- Pros: ready for pooled SaaS.
- Cons: complexity in every query and index; risk of cross-tenant leaks; built for a market not yet proven.
- Rejected (YAGNI).

### Schema per tenant
- Pros: strong isolation within one database.
- Cons: migration tooling per schema.
- Deferred: a reasonable path if a hosted offering grows.

## Consequences
- Simpler schema and queries now.
- A hosted offering costs more per customer at first.
- Moving to pooled multi-tenancy later would be a large migration. This is accepted, and would be a new ADR superseding this one.
