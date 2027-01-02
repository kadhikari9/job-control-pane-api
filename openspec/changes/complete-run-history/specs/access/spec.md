# Spec Delta

## ADDED Requirements

### Requirement: Protect the job logs of production
In an environment that's production, only an `OPERATOR` or an `ADMIN` SHALL be able to read what a job has written. Everything else about a run can be seen by everyone who can see the job, also its error.

#### Scenario: A viewer
- **GIVEN** `production` is marked as production, and someone is `VIEWER` there and nothing else
- **WHEN** they ask for the log of a failed run
- **THEN** the answer is `403`
- **AND** they can still see the run and its error

#### Scenario: An operator
- **GIVEN** someone is `OPERATOR` in `production`
- **WHEN** they ask for the log of a failed run there
- **THEN** they get it

#### Scenario: An environment that isn't production
- **GIVEN** `staging` isn't marked as production, and someone is `VIEWER` there
- **WHEN** they ask for the log of a failed run
- **THEN** they get it

#### Scenario: Another environment
- **GIVEN** someone is `OPERATOR` in `staging` and has no other role
- **WHEN** they ask for the log of a run in `production`
- **THEN** the answer is `404`, the same as if there were no such run
