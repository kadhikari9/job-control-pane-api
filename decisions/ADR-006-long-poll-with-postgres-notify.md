# ADR-006: Connectors long-poll over HTTP; replicas wake each other with LISTEN/NOTIFY

## Status
Proposed

## Date
2026-12-17

## Context
Agents must receive pauses and run-now commands within about two seconds. Agents run behind NAT and firewalls with no inbound ports. Any server replica may receive a change while the agent's open request sits on another replica. Community connectors should need nothing beyond an HTTP client.

## Decision
Each agent keeps one `POST /connect/v1/agents/{agentId}/polls` request open for up to 30 seconds. The server answers as soon as there is something to do, or with `204` on timeout, and the agent immediately polls again. The poll doubles as the heartbeat. When a change is committed, the transaction also calls `pg_notify`. Every replica listens on one dedicated connection and completes the waiting requests it holds for affected agents.

## Alternatives Considered

### WebSockets or server-sent events
- Pros: true push.
- Cons: stateful connections, proxy and ingress tuning, harder for minimal clients; still needs cross-replica fan-out.
- Rejected: long-poll gives similar latency with plain HTTP.

### gRPC streaming
- Pros: efficient, typed.
- Cons: code generation for every connector language; ingress configuration.
- Rejected: raises the bar for community connectors.

### Server pushes to agents
- Pros: simple server logic.
- Cons: agents need inbound ports, which most can't open.
- Rejected.

### Short polling every few seconds
- Pros: trivial.
- Cons: either slow or wasteful at 1,000 agents.
- Rejected.

## Consequences
- About one open request per agent: 1,000 asynchronous requests at the targets, handled by the servlet container's async support and virtual threads.
- A double-check after registering each waiter closes the race with a concurrent change.
- After a listener reconnects, all waiters are woken to re-check, covering missed notifications.
- On shutdown, waiters complete with `204` so agents move to another replica.
