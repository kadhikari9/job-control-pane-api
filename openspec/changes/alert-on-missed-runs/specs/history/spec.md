# Spec Delta

## ADDED Requirements

### Requirement: Say when a job is due next
The server SHALL say for each job when it's due next. If it can't know that, it SHALL say nothing about it, and not guess.

#### Scenario: A nightly job
- **GIVEN** a job is due at 02:00 every night
- **WHEN** someone asks for it at noon
- **THEN** `nextExpectedAt` is 02:00 of the next day, in the time zone of the job

#### Scenario: After the last run
- **GIVEN** a job starts 5 minutes after its last run has ended
- **WHEN** that was at 10:00
- **THEN** `nextExpectedAt` is 10:05

#### Scenario: It's running
- **GIVEN** a job starts 5 minutes after its last run has ended
- **WHEN** someone asks for it during a run
- **THEN** there's no `nextExpectedAt`, because it depends on when this run ends

#### Scenario: Nobody can know
- **WHEN** a job has no schedule, or one that never comes
- **THEN** there's no `nextExpectedAt`

## MODIFIED Requirements

### Requirement: Say how each job is doing
The server SHALL say of each job whether it's `HEALTHY`, `LATE`, `FAILING` or `RUNNING_LONG`. If there are several problems, the one that comes first in this list counts. If the server can't know, it SHALL say `UNKNOWN`. What counts is the problem itself, and not what people did with the alert.

#### Scenario: A job that works
- **GIVEN** the latest run of a job has succeeded, and no run takes too long
- **WHEN** someone asks for the job
- **THEN** it's `HEALTHY`

#### Scenario: Resolved by hand
- **GIVEN** a monthly job has failed, and an operator has resolved the alert
- **WHEN** someone asks for the job before its next run
- **THEN** it's still `FAILING`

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
