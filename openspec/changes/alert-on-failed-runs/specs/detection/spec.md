# Spec Delta

## Purpose

Notices by itself when something is wrong with a job, and when it's fine again. It only watches, and never changes anything in an app.

## ADDED Requirements

### Requirement: Notice a failed run
When a run has failed, the server SHALL open an alert of the type `FAILED_RUN` with the severity `CRITICAL` within 5 seconds of the report. For a job that runs more than once a minute, it SHALL do so only after three failures in a row.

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

#### Scenario: The app shuts down during a run
- **WHEN** a run ends as `INTERRUPTED`
- **THEN** there's no alert, because the job itself has done nothing wrong

#### Scenario: Shut down between two failures
- **GIVEN** a job runs every 10 seconds, and two runs in a row have failed
- **WHEN** the next run is interrupted, and the one after that fails
- **THEN** there's an open alert, because an interrupted run is neither a failure nor a success

### Requirement: Notice that a job works again
The server SHALL close the alert about failed runs after the next run that succeeds. For a job that runs more than once a minute, it SHALL wait for ten such runs in a row.

#### Scenario: The next night it works
- **GIVEN** there's an open alert because a nightly job has failed
- **WHEN** its next run succeeds
- **THEN** the alert is resolved, and says that nobody had to do it by hand

#### Scenario: A busy job that fails now and then
- **GIVEN** there's an open alert about a job that runs every 10 seconds
- **WHEN** nine runs in a row succeed, and the tenth fails
- **THEN** it's still the same open alert, and the server starts counting again

#### Scenario: Interrupted isn't fixed
- **GIVEN** there's an open alert because a nightly job has failed
- **WHEN** its next run is interrupted
- **THEN** the alert is still open

### Requirement: Go by the latest run
Only the run that ended last says how a job is doing. The server SHALL store a report about an earlier one, but it MUST NOT open or close an alert because of it.

#### Scenario: An old failure arrives late
- **GIVEN** one copy of an app couldn't reach the server, and a run of the same job has succeeded on another copy since
- **WHEN** the first copy reports that its run failed an hour ago
- **THEN** the run is in the list, and there's no alert

#### Scenario: An old success arrives late
- **GIVEN** there's an open alert, because the latest run has failed
- **WHEN** another copy reports a success from before that
- **THEN** the alert is still open

#### Scenario: The server was away
- **GIVEN** a nightly job failed while the server was away, and nothing has run since
- **WHEN** the server is back and the report arrives
- **THEN** there's an open alert, with the time of the failure

### Requirement: Notice a run that takes too long
If a job has a longest time and a run is still going after it, the server SHALL open an alert of the type `OVERRUN` with the severity `WARNING` within 30 seconds. It SHALL close the alert as soon as no run of this job is over the limit any more.

#### Scenario: Too long
- **GIVEN** a run of this job may take 10 minutes
- **WHEN** it has been going for 10 minutes and 30 seconds
- **THEN** there's an open alert that says which run it is, and since when it's been going

#### Scenario: It ends after all
- **GIVEN** there's an open alert because a run takes too long
- **WHEN** this run ends, no matter how
- **THEN** the alert is resolved

#### Scenario: Two runs at once
- **GIVEN** two copies of an app each have a run of the same job that's over the limit
- **WHEN** one of them ends
- **THEN** it's still the same open alert, until the other one has ended too

#### Scenario: The limit was too low
- **GIVEN** a run has been going for 40 minutes, and there's an open alert, because it may take 30 minutes
- **WHEN** someone raises the limit to an hour
- **THEN** the alert is resolved within 30 seconds, although the run is still going

#### Scenario: No limit
- **GIVEN** nobody has said how long a run of this job may take
- **WHEN** it has been going for two days
- **THEN** there's no alert about it

#### Scenario: The end was reported late
- **GIVEN** the server was away for an hour, and a run of 5 minutes ended during that time
- **WHEN** the server is back, and the connector can deliver its reports again
- **THEN** there's no alert about this run, because the server waits for these reports first
