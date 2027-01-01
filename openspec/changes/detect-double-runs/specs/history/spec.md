# Spec Delta

## ADDED Requirements

### Requirement: Say when each run was due
In the list of runs, the server SHALL say for each scheduled run of a job with a cron expression when it was due.

#### Scenario: Two copies in one night
- **GIVEN** two copies of an app ran the same job at 02:00
- **WHEN** someone asks for the runs of this job
- **THEN** both are in the list, with the same due time and the copy that ran them

#### Scenario: No due time
- **WHEN** a run was started by hand, or its job has an interval
- **THEN** it has no due time

## MODIFIED Requirements

### Requirement: Say how each job is doing
The server SHALL say of each job whether it's `SILENT`, `LATE`, `FAILING`, `DUPLICATED`, `RUNNING_LONG`, `AT_RISK`, `PAUSED` or `HEALTHY`. It's `SILENT` if its app is, `DUPLICATED` if it runs twice, and `AT_RISK` if that could happen. If several of these are true, the one that comes first in this list counts. If the server can't know, it SHALL say `UNKNOWN`. What counts is the problem itself, and not what people did with the alert.

#### Scenario: A job that works
- **GIVEN** the latest run of a job has succeeded, and no run takes too long
- **WHEN** someone asks for the job
- **THEN** it's `HEALTHY`

#### Scenario: Resolved by hand
- **GIVEN** a monthly job has failed, and an operator has resolved the alert
- **WHEN** someone asks for the job before its next run
- **THEN** it's still `FAILING`

#### Scenario: The app is silent
- **GIVEN** the last run of a job has failed
- **WHEN** its app goes silent
- **THEN** the job is `SILENT`, because nothing else can be known about it now

#### Scenario: No run came
- **GIVEN** the last run of a job has failed, and the next one didn't come
- **WHEN** someone asks for the job
- **THEN** it's `LATE`, because that's worse than a failure

#### Scenario: Two problems at once
- **GIVEN** the last run of a job has failed, and the current one takes too long
- **WHEN** someone asks for the job
- **THEN** it's `FAILING`, because that's worse

#### Scenario: It runs twice
- **GIVEN** two copies of an app have run a job for the same due time, and both runs have succeeded
- **WHEN** someone asks for the job
- **THEN** it's `DUPLICATED`

#### Scenario: It could run twice
- **GIVEN** a job works, but nothing keeps the three copies of its app from running it at the same time
- **WHEN** someone asks for the job
- **THEN** it's `AT_RISK`

#### Scenario: Paused, and nothing is wrong
- **GIVEN** the last run of a job has succeeded
- **WHEN** an operator pauses it
- **THEN** it's `PAUSED`

#### Scenario: Paused because it failed
- **GIVEN** the last run of a job has failed
- **WHEN** an operator pauses it
- **THEN** it's still `FAILING`, and it also says that it's paused

#### Scenario: Nobody knows yet
- **WHEN** no run of a job has ended yet and none is missing, or its runs can't be seen
- **THEN** it's `UNKNOWN`
