# Spec Delta

## ADDED Requirements

### Requirement: A token says what connectors may do
Whoever creates a token SHALL say whether connectors with it may only report, or also take instructions. The server MUST NOT give any instruction to a connector that may only report.

#### Scenario: Only reporting
- **GIVEN** a token has only the scope `INGEST`
- **WHEN** an app uses it
- **THEN** its jobs, runs and copies show up as always
- **AND** none of its jobs can be paused or run by hand

#### Scenario: Taking instructions as well
- **GIVEN** a token has the scopes `INGEST` and `CONTROL`
- **WHEN** an app uses it, and an operator pauses one of its jobs
- **THEN** the job is paused

#### Scenario: Instructions alone
- **WHEN** an admin creates a token that has only the scope `CONTROL`, or none at all
- **THEN** the answer is `400`, because a connector that doesn't report can't register either

#### Scenario: Someone tries it anyway
- **GIVEN** a token has only the scope `INGEST`
- **WHEN** someone uses it to say what became of a request to run a job
- **THEN** the answer is `403`, and the request hasn't changed
