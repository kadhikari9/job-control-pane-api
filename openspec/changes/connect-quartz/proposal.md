# Proposal

## Why

Many Spring apps run their most important jobs with Quartz, such as the billing at night. Jobplane doesn't see these jobs at all, so nobody hears about it when one of them fails or doesn't run. And if a job gets in the way of something else, all that people can do in Jobplane is to pause it. To make it run an hour later for a week, they have to change the app and deploy it, and do the same again a week later.

This change builds on `complete-run-history`, which has to be built and archived first.

## What Changes

- **Quartz jobs show up by themselves,** each with the schedule that Quartz really uses. That includes jobs that an app adds while it's running. The app's code stays as it is.
- **Everything works for them as for other jobs:** runs, job logs, alerts, pausing and running by hand. A pause leaves nothing behind in the app's database, and nothing is made up for when someone resumes the job.
- **Another schedule:** operators can give a Quartz job another cron expression, and take that back later. It counts on all copies of the app, also after a restart. Whoever opens the job sees both schedules, who changed it, and when.
- **A mistake in a schedule is noticed at once:** the server turns down an expression that Quartz can't read, or that never comes.
- **Runs that start late:** if Quartz makes up for a run, it counts as the one that was due. If Quartz drops a run, there's an alert as for any other missing run.
- **What the app does itself counts:** a job that it deletes disappears from the list without an alert, and Jobplane leaves a pause alone that the app has made itself.
- **Double runs:** a Quartz cluster counts as protection. `@DisallowConcurrentExecution` alone doesn't, because it works only within one copy.

**Left out for now:**

- **Other schedules for jobs with `@Scheduled`.** Spring can't change them while the app is running. These jobs can be paused and run by hand.
- **Jobs that run only once,** or only when the app starts them. An app can create thousands of them.
- **Changing an interval,** and seeing the next runs of a new schedule before saving it.
- **Missing runs of jobs with several schedules or with a calendar of holidays.** Jobplane shows their runs, but doesn't know when they're due.
- **Choosing the copy** for a run by hand, if the copies share their jobs in a database. Quartz decides that then.
- **Quartz in apps without Spring Boot.**

**Good to know:** if an app keeps its jobs in a database, a changed schedule is stored there too. Before someone removes Jobplane from such an app, they should take back all changed schedules.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `spring-boot-starter`: finds, reports, pauses and runs Quartz jobs, and changes their schedules.
- `connector-core`: tells the server when an app adds, changes or deletes a job.
- `catalog`: takes out jobs that their app has deleted.
- `control`: gives a job another schedule.
- `detection`: expects a job by the schedule that's in force.
- `history`: says which runs the app started by itself.
- `ui`: another schedule on the page of a job, and help with double runs of Quartz jobs.

## Impact

- **Code:** finding, watching and controlling Quartz jobs in the starter, keeping the list of jobs up to date in the connector, checking and storing another schedule in the server, and the form for it on the page of a job.
- **APIs:** the operation that pauses a job also takes a schedule now. It changes only what a request names, so a script that pauses a job can't undo a schedule that someone has changed.
- **Database:** the schedule that people have set is stored with the job, and for each copy of an app, the schedule that it really uses.
- **Whoever runs it:** as soon as an app has the new starter, all of its Quartz jobs show up. If it has several copies and keeps its jobs in memory, there's a warning about each of these jobs, because all copies run them.
