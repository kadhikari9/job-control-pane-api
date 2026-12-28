# ADR-014: One version number for everything, and connectors of any age keep working

## Status
Proposed

## Date
2026-12-23

## Context
Jobplane is installed in two places that are upgraded at very different speeds. The server belongs to whoever runs Jobplane, and can be upgraded within days. The connectors run inside other teams' applications, and a legacy application may not be deployed for years. During an upgrade, old and new server replicas also share one database for a few minutes.

Until now, the design promised only that a server works with the connectors of the release before. It didn't say what a version number means, how far a server can go back, or which releases get fixes.

## Decision
- **One version number,** `MAJOR.MINOR.PATCH`, for the server, the UI, the Kubernetes agent, the charts and the libraries. One Git tag releases all of them.
- **A patch** contains only fixes and changes nothing in the database, the protocol or the settings. **A minor version** adds something and may change the database. **A major version** takes away something people rely on.
- **Every connector that speaks protocol v1 works with every server that offers v1.** A protocol v2 would run next to v1 for at least two years, and dropping v1 would be a new major version. The same holds for the management API.
- **Connectors choose the names** for their own type and for the kinds of jobs they find. The server stores these names and has no list of them. Whatever it has to know about a job is in fields of its own. So a connector for another language or platform works without a new version of the server.
- **The server is upgraded one minor version at a time, and can go back one.** Whatever two versions share is changed in two steps: add first, remove one release later. That covers tables, status values, stored events, protocol messages and API answers.
- **Only the newest release gets fixes.**
- The promises start with version 1.0.

The rules in detail are in [LLD §16](../architecture/03-low-level-design.md#16-releases-and-upgrades).

## Alternatives Considered

### Separate version numbers for the server and the connectors
- Pros: a change in the server doesn't produce a new connector that contains nothing new.
- Cons: people have to look up which connector fits which server.
- Rejected: every v1 connector fits every v1 server, so there's nothing to look up, and one number is easier to talk about.

### Support only the connectors of the release before
- Pros: less to test, and old code can go sooner.
- Cons: every application would need a new release each time the server gets one, just to stay visible.
- Rejected: legacy applications are a main audience ([ADR-013](ADR-013-connector-compatibility-java11.md)), and they can't do that.

### Fixes for older releases too
- Pros: whoever can't upgrade still gets security fixes.
- Cons: every fix has to be made, tested and published several times.
- Deferred: a small project can't keep that promise. Revisit if companies ask for it.

### Stop every replica for an upgrade
- Pros: two versions never meet, so none of the two-step rules are needed.
- Cons: no alerts meanwhile, and going back would still need the same rules.
- Rejected: an upgrade shouldn't be a reason to miss a failed job.

## Consequences
- Removing something takes two releases, and so does a new status value.
- The server can do nothing special for a kind of job it doesn't know. If a platform needs a new rule, that needs a new field in the protocol, or a new version of the server.
- Whoever is several minor versions behind has to install them one after another. A server that notices a skipped version stops before it changes the database.
- The messages of every released connector are kept as test data, and every build checks them.
- A mistake in protocol v1 stays for years, so the protocol needs a careful review before 1.0.
- Sometimes a new connector version contains nothing new. The release notes say so.
