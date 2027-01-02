# Proposal

## Why

A job failed last night, and all that Jobplane knows is `NullPointerException`. To find the cause, someone has to work out which of six copies ran the job, and then search the log of that copy for the right minute. Nobody can see either whether a job has been getting slower for weeks. And the database keeps growing, because no run is ever deleted.

This change builds on `detect-double-runs`, which has to be built and archived first.

## What Changes

- **Job logs:** every run gets a page of its own. If it failed, the page shows what the job wrote, and the stack trace. The connector removes secrets before anything leaves the app. In production, only operators and admins can read these logs.
- **Charts:** they show for each job how many runs went well, failed, got lost or were skipped, and how long they took. People can look at the last day, or as far back as 400 days.
- **Finding things:** people can filter the jobs and the runs of a job, for example for everything that failed last week. The address of the page has the filter in it, so it can be shared.
- **Old data gets deleted:** runs after 30 days, and job logs after 14. The totals behind the charts stay for 400 days. Whoever runs the server can change all of these times.
- **Only some runs of frequent jobs are kept:** a job that runs every 5 seconds would fill the database otherwise. Each of its runs still counts, in the charts and for the alerts.
- **Runs that take much longer than usual:** Jobplane finds out how long a job usually takes. So there's an alert about a run that hangs, even if nobody has set a longest time.
- **Links:** if the addresses are set, a run leads to its trace, and to all logs of the copy that ran it.
- **Environments:** admins say which ones are production. They can change the name that's shown, and delete an environment that was created by mistake.

**Left out for now:**

- **Searching in job logs.** Jobplane keeps the beginning and the end of a log, and only for some runs. It doesn't replace the place where a team keeps all its logs.
- **Apps that use Log4j2.** Their failed runs only have the stack trace. Spring Boot uses Logback unless someone changes that.
- **What other threads write.** If a job hands its work to other threads, their lines are only in the app's own log.
- **Runs that were skipped for another reason than a pause.** They come with `connect-quartz` and `connect-kubernetes`.
- **Metrics about cleaning up** come with `prepare-first-release`.

## Capabilities

### New Capabilities

- `maintenance`: deletes what's too old, and finds out how long each job usually takes.

### Modified Capabilities

- `access`: protects the job logs of production.
- `catalog`: an environment has a name that's shown, and can be production. It can be changed, and deleted if nobody has used it.
- `connector-core`: keeps the log of a run, cleans it, and sends it if the server wants it.
- `spring-boot-starter`: collects what a job writes, and reports skipped runs and traces.
- `ingest`: counts every run, chooses which ones to keep, and stores job logs.
- `history`: single runs and their logs, totals for charts, and filters.
- `detection`: a job without a longest time is measured by how long it usually takes.
- `ui`: a page for each run, charts, filters, and more about environments.

## Impact

- **Code:** choosing and counting runs, the nightly work and the clean-up in the server, collecting logs in the starter, and the pages for runs, charts and environments.
- **APIs:** sending a log, single runs, their logs and the totals are new. Creating an environment now needs the name that's shown and whether it's production. That breaks an operation that exists, which is fine only because there hasn't been a release yet.
- **Database:** the table of runs is split by day, so that a whole day can be dropped at once. There are new tables for logs and totals, and new columns for environments.
- **Whoever runs it:** the first time it starts, the server deletes everything that's older than the times above. Whoever wants to keep more has to set longer times before that. Existing environments count as production until an admin says otherwise.
