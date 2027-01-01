# Spec Delta

## ADDED Requirements

### Requirement: Say how each job is doing
The server SHALL say of each job whether it's `HEALTHY`, `FAILING` or `RUNNING_LONG`. If it can't know, it SHALL say `UNKNOWN`. What counts is the problem itself, and not what people did with the alert.

#### Scenario: A job that works
- **GIVEN** the latest run of a job has succeeded, and no run takes too long
- **WHEN** someone asks for the job
- **THEN** it's `HEALTHY`

#### Scenario: Resolved by hand
- **GIVEN** a monthly job has failed, and an operator has resolved the alert
- **WHEN** someone asks for the job before its next run
- **THEN** it's still `FAILING`

#### Scenario: Two problems at once
- **GIVEN** the last run of a job has failed, and the current one takes too long
- **WHEN** someone asks for the job
- **THEN** it's `FAILING`, because that's worse

#### Scenario: Nobody knows yet
- **WHEN** no run of a job has ended yet, or its runs can't be seen
- **THEN** it's `UNKNOWN`
