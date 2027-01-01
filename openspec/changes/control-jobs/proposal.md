# Proposal

## Why

Jobplane shows what goes wrong, but people can't do anything about it there. To stop a job that does harm, or to run one again after a fix, they have to change the app and deploy it. After this change, they can pause a job and run it by hand, on the same page where they've seen the problem.

This change builds on `notice-crashed-apps`, which has to be built and archived first.

## What Changes

- **Pausing:** an operator pauses a job, and no copy of the app starts it any more. That includes copies that are started later. Everyone sees who paused it, and on how many copies that already counts.
- **Running by hand:** an operator starts a job once, also while it's paused. Exactly one copy runs it, and people can choose which one.
- **Never twice by mistake:** a second click, a repeated request or a crash in between doesn't start the job again. If nobody knows whether it ran, Jobplane says so and leaves the decision to people.
- **No false alerts:** nothing is expected from a paused job, and a run by hand doesn't count as the one that was due.
- **Tokens that may only report:** an admin decides whether the apps with a token also carry out what people ask for.

**Left out for now:**

- **Changing a schedule.** Spring offers no way to do that for a `@Scheduled` job while the app is running. It comes with `connect-quartz`, where it's possible.
- **Stopping a run that's going.** Java can't do that safely from outside. It comes with `connect-kubernetes`, for CronJobs only.
- **How many runs a pause has skipped.** That comes with the charts in `complete-run-history`.
- **Pausing a whole app, pausing until a certain time, and a note that says why.** None of these is planned yet.

**Good to know:** a pause is not a lock. If an app is started while Jobplane can't be reached, its jobs run, also the paused ones. Otherwise an outage of Jobplane would stop the work of every app.

## Capabilities

### New Capabilities

- `control`: pausing jobs, running them by hand, and what became of it

### Modified Capabilities

- `access`: a token says whether apps with it only report, or also take instructions
- `connector-core`: gets instructions within seconds, and keeps to them
- `spring-boot-starter`: skips a job that's paused, and runs one by hand
- `detection`: expects nothing from a paused job, and tells runs by hand from scheduled ones
- `history`: jobs can be `PAUSED`, and each run says whether someone started it by hand
- `ui`: pausing, resuming and running a job in the browser

## Impact

- **Code:** a new module in the server, `control`. The connector carries out instructions on a thread of its own, which it starts only when the first one arrives.
- **APIs:** four new operations for people: `getDesiredState`, `setDesiredState`, `createCommand` and `getCommand`. One for connectors, `completeCommand`. The answers to `register` and `poll` can contain instructions. Creating a token needs to say what it's for.
- **Database:** one new table for requests to run a job, and a few columns for the state that a job should have.
- **Whoever runs it:** tokens that exist already may only report. Apps that should take instructions need a new one.
