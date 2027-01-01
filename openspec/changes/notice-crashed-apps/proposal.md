# Proposal

## Why

Jobplane knows what ran, but not whether an app is still there. If one crashes, its run looks as if it's going forever, and each of its jobs raises an alert of its own. After this change, people see every running copy of an app and what it's doing right now, and a crash is one clear alert.

This change builds on `alert-on-missed-runs`, which has to be built and archived first.

## What Changes

- **Staying in touch:** every copy of an app tells the server at least twice a minute that it's there, and signs off when it's shut down.
- **Every copy of an app:** where it runs, whether it's alive, silent or gone, what it's running right now, and how its last run ended.
- **Runs that were cut off:** if a copy crashes, its run is marked as lost within two minutes. If the copy was only cut off from the network, the real result replaces that later.
- **One alert for an app that's gone silent,** instead of one for each of its jobs. A restart or a deploy of less than two minutes raises none.
- **What an outage has cost:** when the app is back, people still learn that last night's backup didn't run. For jobs that run again within the hour, there's nothing to tell.
- **Jobs that are gone:** Jobplane points out a job that its app no longer has, and people can remove it. Until then, it's still checked, because nobody knows whether it was dropped on purpose.
- **All apps at a glance:** each with its copies, its alerts and its jobs with problems.

**Left out for now:**

- **Muting a whole app.** If one is switched off on purpose, for example every night, there's one alert each time. It closes by itself when the app is back.
- **Starting an app again.** Jobplane only watches apps. Whatever runs them has to do that.
- **The Kubernetes agent,** which watches jobs from outside. What its silence means comes with `connect-kubernetes`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `connector-core`: stays in touch with the server, and signs off
- `catalog`: knows which copies of an app are alive and which jobs are gone, and lets people remove a job
- `ingest`: ends the runs of a copy that's gone
- `detection`: notices an app that's gone silent, and a lost run counts as failed
- `history`: shows what each copy of an app does, and how each app is doing
- `ui`: pages for apps and their copies, and removing a job

## Impact

- **Code:** the connector gets a second thread of its own, next to the one that sends reports. The server checks every 15 seconds whom it has heard from.
- **APIs:** two new operations for connectors, `poll` and `signOff`. Four for people: `listServices`, `listAgents`, `listJobInstances` and `removeJob`. A registration can name the runs that are still going.
- **Database:** a few more columns for copies and for jobs, and one table for the state of each app. Each copy causes one small write every 15 seconds at most.
- **Whoever runs it** has nothing new to set. What stands in front of the server has to let a request wait for 30 seconds.
