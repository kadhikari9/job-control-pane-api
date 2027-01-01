# Proposal

## Why

A team can't see in one place which scheduled jobs its apps have, or how their last runs went. This is the first working part of Jobplane. It goes all the way from a real app to a page in the browser, so it shows whether the design holds before more is built on top.

## What Changes

- **Connecting an app:** a Spring Boot app gets one dependency and a few settings. Its `@Scheduled` jobs then show up in Jobplane, without any change to its code.
- **Reporting runs:** the app reports when each run started and how it ended, with the error if it failed. If the server is away for a while, the reports arrive later.
- **One page:** it lists all jobs with their latest run. Opening a job shows its runs.
- **Setting up:** before the first app can connect, someone creates an environment and a token, with one request each.
- **Contracts:** both APIs are written down in `contracts/openapi/`, and the code is tested against these files.

**Left out for now:**

- **Signing in.** Until then, the server can be reached only from the computer it runs on. There's no release before this is done.
- **Noticing that an app has crashed.** Until then, a run that was cut off stays "running".
- **Keeping only some runs of very frequent jobs, and deleting old ones.** Until then, every run is stored. That's fine for trying it out, but not for months.
- **Alerts, pausing a job, "run now" and warnings about double runs.** Until then, Jobplane only shows things.
- **Quartz jobs, Kubernetes CronJobs and scripts.** Until then, only `@Scheduled` methods are found.
- **Job logs, statistics and filters,** and screens for environments and tokens.

## Capabilities

### New Capabilities

- `access`: tokens for connectors, and who can reach the server at all
- `catalog`: environments, apps, their running copies and their jobs
- `ingest`: what connectors report about runs, stored once and correctly
- `history`: the lists of jobs and runs
- `shared`: what all endpoints have in common, such as the form of an error
- `connector-core`: what every connector does, for example during an outage
- `spring-boot-starter`: finds the jobs of a Spring Boot app and reports their runs
- `ui`: the page in the browser

### Modified Capabilities

None. These are the first ones.

## Impact

- **Code:** `backend/` gets four Maven modules (`jobplane-protocol`, `jobplane-connector-core`, `jobplane-spring-boot-starter`, `jobplane-server`), and `frontend/` gets the page. Nothing exists yet, so nothing breaks.
- **APIs:** two endpoints for connectors and five for people.
- **Database:** the first seven tables, in PostgreSQL 16 or newer.
- **Apps that use the starter:** three small libraries of Jobplane's own, a few background threads, and no change in how their jobs run.
- **Design documents:** writing the contracts has shown a few gaps. They're corrected in this change, and `design.md` lists them.
