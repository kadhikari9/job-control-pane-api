# Spec Delta

## ADDED Requirements

### Requirement: Notice an app that's gone silent
If no copy of an app is there any more, the server SHALL open one alert of the type `SERVICE_SILENT` with the severity `CRITICAL` for the whole app. As long as it's open, it MUST NOT report missing runs of this app's jobs. It SHALL close the alert as soon as a copy is back.

#### Scenario: The only copy crashes
- **GIVEN** an app with one copy has 20 jobs
- **WHEN** this copy is killed
- **THEN** there's one open alert within 2 minutes, which says since when nothing has been heard from the app, and that 20 jobs depend on it
- **AND** there's no alert about a missing run, however long it takes

#### Scenario: One of three copies crashes
- **WHEN** one of three copies of an app is killed, and it wasn't running anything
- **THEN** there's no alert, because the other two do its work

#### Scenario: Shut down and not started again
- **WHEN** the last copy of an app is shut down, and none is there 2 minutes later
- **THEN** there's an open alert, which says that the app was shut down, and when

#### Scenario: It's back
- **GIVEN** there's an open alert, because an app is silent
- **WHEN** a copy of it registers
- **THEN** the alert is resolved

#### Scenario: An app that's been retired
- **GIVEN** there's an open alert, because an app was switched off for good
- **WHEN** an operator removes the last one of its jobs
- **THEN** the alert is resolved, and there won't be another one

#### Scenario: The server was away
- **GIVEN** the server was away for a day, and the apps were running
- **WHEN** it's back
- **THEN** there's no alert about a silent app

### Requirement: Put up with a restart
If an app is shut down, and a copy of it is there again within 2 minutes, the server MUST NOT open an alert about that, neither for the app nor for a job that runs again soon.

#### Scenario: A single copy is started again
- **GIVEN** an app has one copy and a job that runs every 5 seconds
- **WHEN** the copy is shut down, and another one is there 60 seconds later
- **THEN** there's no alert

#### Scenario: One copy after the other
- **WHEN** a new release replaces three copies of an app one after the other
- **THEN** there's no alert

### Requirement: Say what an outage has cost
If a job was due while no copy of its app was there, its run SHALL count as missing once the app is back, but only if the next one comes more than an hour later.

#### Scenario: Last night's backup
- **GIVEN** an app was silent from 01:50 to 02:10, and one of its jobs is due at 02:00 every night
- **WHEN** the app is back
- **THEN** the alert about the app is resolved, and within 20 minutes there's an open one that says the job didn't run at 02:00

#### Scenario: A job that runs every five minutes
- **GIVEN** an app was silent for 20 minutes, and one of its jobs is due every 5 minutes
- **WHEN** the app is back
- **THEN** there's no alert about this job, because it runs again within minutes

#### Scenario: A deploy at the wrong moment
- **GIVEN** the only copy of an app is shut down at 01:59 for a deploy, and the next one is there at 02:01
- **WHEN** one job was due at 02:00 as it is every night, and another one as it is every 10 minutes
- **THEN** there's an alert about the first one, and none about the second one

### Requirement: Keep checking a job that has disappeared
Until someone removes it, the server SHALL check a job for missing runs, even if no copy of the app has it any more. The alert SHALL say that no copy has it.

#### Scenario: Dropped by mistake
- **GIVEN** the latest release of an app has lost a monthly job by mistake
- **WHEN** the job would have been due at the end of the month
- **THEN** there's an open alert, which says that no copy of the app has this job any more

#### Scenario: Removed in time
- **GIVEN** a release has dropped a job on purpose
- **WHEN** an operator removes the job before it would have been due
- **THEN** there's no alert

## MODIFIED Requirements

### Requirement: Notice a failed run
When a run has failed, the server SHALL open an alert of the type `FAILED_RUN` with the severity `CRITICAL` within 5 seconds of the report. For a job that runs more than once a minute, it SHALL do so only after three failures in a row. A run that got lost SHALL count as failed.

#### Scenario: A nightly job fails
- **GIVEN** a job runs once a day
- **WHEN** its run fails
- **THEN** there's an open alert that names the job, the run and the type of the error

#### Scenario: One hiccup of a busy job
- **GIVEN** a job runs every 10 seconds
- **WHEN** two runs in a row fail, and the next one succeeds
- **THEN** there's no alert

#### Scenario: A busy job that keeps failing
- **GIVEN** a job runs every 10 seconds
- **WHEN** three runs in a row fail
- **THEN** there's an open alert

#### Scenario: The app crashes during a run
- **GIVEN** a nightly job is running
- **WHEN** its copy of the app crashes, and the run is marked as `LOST`
- **THEN** there's an open alert, which says that this copy went silent during the run

#### Scenario: The app shuts down during a run
- **WHEN** a run ends as `INTERRUPTED`
- **THEN** there's no alert, because the job itself has done nothing wrong

#### Scenario: Shut down between two failures
- **GIVEN** a job runs every 10 seconds, and two runs in a row have failed
- **WHEN** the next run is interrupted, and the one after that fails
- **THEN** there's an open alert, because an interrupted run is neither a failure nor a success
