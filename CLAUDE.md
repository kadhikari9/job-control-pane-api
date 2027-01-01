# Jobplane

Jobplane shows and controls the scheduled jobs of other apps: Spring `@Scheduled`, Quartz, Kubernetes CronJobs and scripts. It never runs a job itself.

There's no code yet. The first change, `show-jobs-and-runs`, is ready to be built. [`docs/roadmap.md`](docs/roadmap.md) lists all 14 changes up to the first release. They're built in that order, and the next one starts when the one before is archived.

## Where things are

| Where | What |
|---|---|
| `openspec/changes/` | What's being built: one folder for each change, with its specs, design and tasks |
| `openspec/specs/` | What the system already does, one spec for each module. Filled by `openspec archive`, never by hand |
| `contracts/openapi/` | Both APIs, written before the code |
| `docs/architecture.md`, `docs/low-level-design.md` | The high-level and low-level design (HLD, LLD) of the finished product |
| `docs/system-architecture.md` | Deployment, network, security, operations |
| `docs/adr/` | Decisions, and why |
| `docs/roadmap.md` | All changes up to the first release, and their order |
| `backend/`, `frontend/` | The code |

If they disagree, the contract decides about requests and answers, the change's specs about behaviour, and the change's `design.md` about everything else. The design documents come last, because they describe what's planned for later. Point out the contradiction, and correct the document in the same pull request.

## Commands

There's nothing to build yet. The first group of tasks adds the build commands here.

```text
openspec list                                            the changes, and how far they are
openspec instructions apply --change show-jobs-and-runs  what to build next
openspec validate --all --strict                         has to pass whenever openspec/ changes
```

Once per computer: `npm install -g @fission-ai/openspec@2.5.0`, then `openspec init --tools claude` in this folder.

## How a change is built

1. One group from `tasks.md` is one branch and one pull request, with fewer than 20 files.
2. Tests come first. One agent writes them from the specs, and another one writes the code.
3. Show the output of the commands that prove a task is done.
4. An agent that hasn't seen the work compares it with the specs.
5. A person reviews and merges.

## Hard rules

- Never push to `main`, never merge a pull request, and never switch on auto-merge.
- Never change or skip a test to make the build pass. If a test looks wrong, stop and say so.
- Nothing goes into a contract, a table or the settings before the current change needs it.
- A connector must never stop, slow down or change the app that it runs in.
- Connector modules stay on Java 11 and Spring Boot 2.7 to 4, without libraries of their own. The server uses Java 25.
- Integration tests use a real PostgreSQL. No H2, no Testcontainers.
- The database changes only through Flyway. A migration that's on `main` is never edited.
- This repository is public. No secrets, no real host names, and no names of companies, customers or private projects, not even in examples, commit messages or pull requests.
- Tokens, passwords and what a job has written never get into a log.

## Conventions

- Code: LLD §1. Packages: LLD §3.
- Tests: the method says what happens (`shouldRejectBatchWhenItsNumberWasUsed`), and the display name says which scenario it proves (`ingest / Store every batch once / The number belongs to another batch`).
- Commits: one topic each. The message says why.
- Texts: plain English, short sentences. "Kubernetes agent" is the connector for CronJobs, and "agent" in the LLD means any running connector.
