# Spec Delta

## ADDED Requirements

### Requirement: Show what each copy of an app does
For each job, the server SHALL list the copies of the app that have it: what each one is running right now and since when, how its last run ended, and how many of its runs failed, got lost or were interrupted. People SHALL be able to see the runs of one copy only.

#### Scenario: Who's running it right now
- **GIVEN** three copies of an app have a job, and one of them started it 3 minutes ago
- **WHEN** someone asks for the copies of this job
- **THEN** they see on which of them it's running, and for how long

#### Scenario: What became of each one
- **GIVEN** the last run of one copy succeeded, that of another one failed, and a third copy crashed during its run
- **WHEN** someone asks for the copies of this job
- **THEN** they see all three results, each with its host

#### Scenario: The runs of one copy
- **WHEN** someone asks for the runs of a job on a certain copy
- **THEN** they get only those

#### Scenario: After a restart
- **WHEN** an app is started again
- **THEN** the new copy starts with no runs, and the old one is in the list for another 7 days

### Requirement: List all apps
The server SHALL list the apps of all environments in which the caller has a role: how many of their jobs have a problem, how many alerts are open, how many copies are there, and when they were last heard from.

#### Scenario: An app with a problem
- **GIVEN** an app has two copies and ten jobs, and the last run of one job has failed
- **WHEN** someone asks for all apps
- **THEN** this one has two copies, one job with a problem and one open alert

#### Scenario: A silent app
- **WHEN** an app is silent
- **THEN** it's in the list with no copies, and the time when it was last heard from

#### Scenario: An environment without a role
- **GIVEN** someone has a role only in `staging`
- **WHEN** they ask for all apps
- **THEN** the list has only those of `staging`

## MODIFIED Requirements

### Requirement: Say how each job is doing
The server SHALL say of each job whether it's `HEALTHY`, `SILENT`, `LATE`, `FAILING` or `RUNNING_LONG`. It's `SILENT` if its app is. If there are several problems, the one that comes first in this list counts. If the server can't know, it SHALL say `UNKNOWN`. What counts is the problem itself, and not what people did with the alert.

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

#### Scenario: Nobody knows yet
- **WHEN** no run of a job has ended yet and none is missing, or its runs can't be seen
- **THEN** it's `UNKNOWN`
