# Proposal

## Why

A job that fails at least says so. A job that doesn't run at all says nothing, and often nobody notices for weeks: the backup that was switched off, or the report that stopped after a deploy. After this change, Jobplane knows when each job is due, and raises an alert when no run comes.

This change builds on `send-alert-messages`, which has to be built and archived first.

## What Changes

- **Missed runs:** if a job was due and hasn't started a while later, an alert opens. It closes by itself when the job runs again.
- **How late a job may be:** there's a sensible time for each job, and people can set another one.
- **Long runs:** if a run takes longer than the time until the next one, the runs in between don't count as missing. That ends after a day, so a job that hangs is noticed.
- **The real times:** the server works out when a job is due in the same way as Spring does. So nobody gets a false alert on the days when the clocks change.
- **No blame for outages of Jobplane:** after the server was away, it first waits for the reports that the apps have kept for it.
- **When a job is due next:** people see it in the list and on the page of a job.

**Left out for now:**

- **Telling a missing run from an app that's down.** Until `notice-crashed-apps`, each job of an app that's down gets an alert of its own. A job that runs every few seconds can get one even when its app is only restarted.
- **Jobs that their app no longer has.** They still get an alert whenever they would have been due, because nobody can tell Jobplane yet that they're gone for good. This also comes with `notice-crashed-apps`. Until then, people can mute them.
- **Jobs of Quartz and Kubernetes, and scripts.** Each of them brings its own way to say when a job is due, together with its connector.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `detection`: notices when a run doesn't come
- `history`: says when a job is due next, and when it's late
- `spring-boot-starter`: says when a job runs for the first time
- `ui`: shows when jobs are due, which ones are late, and lets operators say how late a job may be

## Impact

- **Code:** `detection` gets a check that runs every few seconds, and the classes that work out when a job is due. They use Spring's own class for cron expressions, so no new library is needed.
- **APIs:** no new operations. A job says when it's due next, and has one more setting for `updateJob`. A registration can say when a job runs for the first time.
- **Database:** a few more columns for the latest state of each job, and one for the new setting.
- **Whoever runs it** has nothing new to set. The clock of the server has to be right, because it now decides what counts as late.
