# API contracts

These files say what every request and every answer looks like. They're written by hand, before the code. If the code does something else, the code is wrong ([ADR-016](../../docs/adr/ADR-016-api-contracts-written-by-hand.md)).

| File | For whom | What's in it so far |
|---|---|---|
| [`connector-api.yaml`](connector-api.yaml) | Connectors | Registering an app with its jobs, reporting runs |
| [`management-api.yaml`](management-api.yaml) | The UI and scripts | Creating environments and tokens, the lists of jobs and runs |
| [`common.yaml`](common.yaml) | Both | What they share, such as a schedule and the form of an error |

**They're smaller than the APIs in the [low-level design](../../docs/low-level-design.md#6-connector-protocol-contract),** because that describes the finished product. These files only have what's being built now.

## Rules

- **Nothing goes in before a change needs it.**
- **Until the first release, everything can still change.** From then on, a change only adds things, and new fields are optional.
- **Every field has a description, and a limit if there is one.** Every request and every answer has an example.
- **Both sides ignore fields that they don't know.** So an older connector works with a newer server, and the other way round.
- **Only what goes over the wire is in here.** How the system behaves is in the specs (`openspec/`).

## How they're checked

As soon as there's code, tests compare it with these files, and check every example against its schema. Until then, whoever changes a file checks it with a tool for OpenAPI 3.1.
