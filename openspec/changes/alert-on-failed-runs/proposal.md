# Proposal

## Why

Jobplane shows that a run has failed, but somebody has to look. After this change, it notices by itself when a job fails or takes too long, and when it works again. Each problem becomes one alert that a team can work with, no matter how often the job fails.

This change builds on `add-audit-trail`, which has to be built and archived first.

## What Changes

- **Failed runs:** a failed run opens an alert. For jobs that run more than once a minute, it takes three failures in a row, so that one hiccup doesn't wake anybody.
- **Runs that take too long:** people can say how long a run of a job may take. If one takes longer, there's an alert while it's still going.
- **Alerts close by themselves** when the job works again.
- **Taking care of an alert:** someone can say that they're on it, or close the alert by hand. Everyone sees who it was.
- **A role for the daily work:** an `OPERATOR` takes care of alerts and changes the settings of jobs. They can't set up environments, tokens or roles.
- **Settings of a job:** who it belongs to, and how long a run may take.
- **Pages:** one for alerts. The list of jobs says how each job is doing.

**Left out for now:**

- **Messages.** Until `send-alert-messages`, people see alerts only on the page.
- **Runs that never start, and apps that crash.** These come with `alert-on-missed-runs` and `notice-crashed-apps`. A run that was cut off by a crash still looks as if it's going. If its job has a longest time, there's at least an alert about that.
- **A longest time that Jobplane finds out by itself.** Until `complete-run-history`, a job without this setting never gets an alert for taking too long.
- **Muting a job.** There are no messages yet that could disturb anyone.

## Capabilities

### New Capabilities

- `detection`: notices when something is wrong with a job, and when it's fine again
- `alerting`: turns each problem into one alert that people can work with

### Modified Capabilities

- `catalog`: people can change the settings of a job
- `access`: the role `OPERATOR`
- `history`: each job says how it's doing
- `ui`: the page for alerts, and the settings of a job

## Impact

- **Code:** `jobplane-server` gets the modules `detection` and `alerting`. `ingest` passes every run on to `detection`. The connector and the starter stay as they are.
- **APIs:** four new operations for people, `listAlerts`, `getAlert`, `updateAlert` and `updateJob`. A job also says how it's doing, and has its settings. The API for connectors doesn't change.
- **Database:** a table for alerts, one for the latest state of each job, and two more columns for its settings.
- **Whoever runs it** has nothing new to set.
