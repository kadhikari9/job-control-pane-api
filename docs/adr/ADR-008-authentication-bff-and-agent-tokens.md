# ADR-008: Browser sessions through a backend-for-frontend; connectors use opaque tokens

## Status
Proposed

## Date
2026-12-17

## Context
Three kinds of callers exist. People use the UI and sign in through the organization's identity provider. Scripts manage settings and jobs through the API, with nobody present. Connectors are machines spread across many hosts and clusters, and must be revocable individually and limited to one environment. Tokens kept in browser JavaScript can be stolen through XSS.

## Decision
- **People:** the server is an OIDC client (backend-for-frontend). It completes the login, keeps tokens server-side, and gives the browser an HttpOnly, Secure, SameSite=Lax session cookie. Sessions live in PostgreSQL (Spring Session JDBC), so any replica can serve any request. CSRF protection uses the SPA cookie-to-header pattern. A sign-in ends after 8 hours at the latest, and an admin can end all sign-ins of a person at once. Groups are read at every sign-in, so they're never older than that.
- **Scripts:** a JWT from the same identity provider (resource server). It has to be made for Jobplane, which its `aud` shows, so a token for another app doesn't work here. Roles are given to its `sub`.
- **Connectors:** opaque tokens, `jp_agt_<random>_<checksum>`. Only a SHA-256 hash is stored. Tokens are scoped to one environment, with `INGEST` and, for connectors that should also take instructions, `CONTROL`. They can expire, and can be revoked. The prefix and checksum let secret scanners spot leaked tokens. The starter and the Kubernetes agent refuse to send them over plain HTTP, unless someone allows it for a network that encrypts by itself.

## Alternatives Considered

### Single-page app holding OIDC tokens (PKCE)
- Pros: stateless server.
- Cons: tokens exposed to any XSS.
- Rejected: current OAuth guidance for browser apps prefers a backend-for-frontend.

### Asking the provider again every few minutes (refresh tokens)
- Pros: a closed account would be noticed within minutes.
- Cons: the server would have to keep a refresh token for every person, which is a stronger secret than a session. An outage of the provider would soon sign everyone out.
- Rejected: a limit of 8 hours, plus ending a sign-in by hand, covers it.

### The provider ends sign-ins by itself (back-channel logout)
- Pros: a closed account ends every sign-in at once.
- Cons: not every provider offers it, and the provider has to be able to reach Jobplane.
- Deferred: it can be added on top of the limit.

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
- During an outage of the identity provider, a sign-in still ends when its time is up, and nobody can sign in again until the provider is back.
- Whoever wants to use the API from a script has to set up an audience for Jobplane in the identity provider first.
- Token creation shows the full token once. The UI shows only the prefix afterwards.
- Every connector query filters by the token's environment, so a leaked token exposes one environment at most.
- Connectors in the server's own cluster need an encrypted connection too: through the load balancer, with a certificate on the server, or in a service mesh ([system architecture §6.2](../system-architecture.md#62-network-flows-and-ports)).
