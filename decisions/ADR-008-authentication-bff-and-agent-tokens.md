# ADR-008: Browser sessions through a backend-for-frontend; connectors use opaque tokens

## Status
Proposed

## Date
2026-12-17

## Context
Two kinds of callers exist. People use the UI and sign in through the organization's identity provider. Connectors are machines spread across many hosts and clusters, and must be revocable individually and limited to one environment. Tokens kept in browser JavaScript can be stolen through XSS.

## Decision
- **People:** the server is an OIDC client (backend-for-frontend). It completes the login, keeps tokens server-side, and gives the browser an HttpOnly, Secure, SameSite=Lax session cookie. Sessions live in PostgreSQL (Spring Session JDBC), so any replica can serve any request. CSRF protection uses the SPA cookie-to-header pattern. Automation can call the management API with a JWT from the same identity provider (resource server).
- **Connectors:** opaque tokens, `jp_agt_<random>_<checksum>`. Only a SHA-256 hash is stored. Tokens are scoped to one environment with `INGEST` and/or `CONTROL`, can expire, and can be revoked. The prefix and checksum let secret scanners spot leaked tokens.

## Alternatives Considered

### Single-page app holding OIDC tokens (PKCE)
- Pros: stateless server.
- Cons: tokens exposed to any XSS.
- Rejected: current OAuth guidance for browser apps prefers a backend-for-frontend.

### JWTs for connectors
- Pros: no database lookup.
- Cons: hard to revoke; each connector needs an identity-provider client.
- Rejected.

### Mutual TLS for connectors
- Pros: strong identity.
- Cons: certificate distribution and rotation burden for every host.
- Deferred: possible later option for high-security installs.

## Consequences
- Session storage adds tables (managed by Flyway) and a little database load.
- Token creation shows the full token once. The UI shows only the prefix afterwards.
- Every connector query filters by the token's environment, so a leaked token exposes one environment at most.
