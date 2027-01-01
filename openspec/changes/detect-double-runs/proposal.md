# Proposal

## Why

Most apps run in several copies. Unless a lock prevents it, every copy runs every scheduled job: customers get the same email three times, or an invoice is booked twice. Often nobody notices until someone complains. Jobplane already shows these runs next to each other, but doesn't say that something is wrong.

This change builds on `control-jobs`, which has to be built and archived first.

## What Changes

- **Double runs:** the server opens an alert when a job has run twice, because two copies did the same work. It can tell that from copies that only take turns.
- **A warning before that:** if several copies have a job without a lock, there's a warning about five minutes after they were started. For a nightly job, that's usually hours before it runs twice for the first time.
- **Locks that end too early:** the connector finds ShedLock and its settings. If the lock can't do its job with them, a warning says which time is too short.
- **Jobs that may overlap:** a job can be marked as one that may run on several copies at once. Then there are no such alerts about it, and people can run it by hand while it's running.
- **Jobs that do the same work:** jobs of different apps can be linked, for example while a new app takes over from an old one. They then count as one job.
- **Settings in the app's code:** with `@JobplaneJob`, a team can describe its jobs right where they're written. What someone sets in Jobplane counts before that.
- **In the browser:** the page explains each of these alerts and what helps against it, and marks double runs in the list of runs.

**Left out for now:**

- **Jobplane only reports double runs. It doesn't prevent them.** For that, every run would have to ask Jobplane first, and an outage of Jobplane would stop the jobs of every app.
- The locks of Quartz come with `connect-quartz`, and those of Kubernetes with `connect-kubernetes`.
- Whether a lock ends in the middle of a run can be said only for jobs with a longest time. How long a job usually takes is known with `complete-run-history`.
- If one of two linked jobs has a cron expression and the other one an interval, there's the warning before, but no alert when both have run.

**Good to know:** a job that takes a lock inside its own method looks like a double run, because every copy starts it. It has to be marked as one that may run on several copies.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `catalog`: a job can be marked as one that may overlap, and linked to others. Settings can come from the app's code.
- `connector-core`: sends the time of its own clock.
- `spring-boot-starter`: finds ShedLock, reads `@JobplaneJob`, and says when a run was due.
- `detection`: opens and closes the three new kinds of alerts.
- `control`: a job that may overlap can be run by hand at any time, and linked jobs count as one.
- `history`: says when a run was due, and has two more words for how a job is doing.
- `ui`: explains double runs, and lets operators change the new settings.

## Impact

- **Code:** the rules for double runs in the server, the annotation and the search for locks in the starter, and the pages of jobs and alerts.
- **APIs:** registering a job says more about it, a start says when the run was due, and two settings are new. Nothing that exists changes.
- **Database:** new columns for what the app says about a job, for its lock, and for what was found out about double runs so far.
- **Whoever runs it:** after this release, there can be many warnings at once, one for every job without a lock in an app with several copies. Jobs that may run on every copy have to be marked, best in the app's code.
