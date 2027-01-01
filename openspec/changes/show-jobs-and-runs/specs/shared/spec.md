# Spec Delta

## Purpose

What all endpoints have in common. Whoever has used one of them knows what an error or a long list looks like in the others.

## ADDED Requirements

### Requirement: One form for every error
Every error SHALL have the form that the contract calls `Problem`, with a code for programs and a trace ID that's also in the server's log. It MUST NOT reveal anything from inside the server.

#### Scenario: A mistake in the server
- **WHEN** something unexpected goes wrong while a request is handled
- **THEN** the answer is `500` with the code `INTERNAL_ERROR` and a trace ID
- **AND** it contains no stack trace, no SQL and no name of a class
- **AND** the server's log has the details under the same trace ID

#### Scenario: Fields that aren't valid
- **WHEN** two fields of a request aren't valid
- **THEN** the answer is `400` with the code `VALIDATION_FAILED`, and `errors` names both

#### Scenario: An address that doesn't exist
- **WHEN** someone calls an address under `/api/` that doesn't exist
- **THEN** the answer is `404` in the same form

#### Scenario: The database can't be reached
- **WHEN** the database is down and someone asks for the list of jobs
- **THEN** the answer is `503` with the code `SERVICE_UNAVAILABLE` and a `Retry-After`

### Requirement: Long lists come in pages
Every list SHALL come in pages, and SHALL say how many entries and pages there are in total.

#### Scenario: Without any wishes
- **GIVEN** there are 120 jobs
- **WHEN** someone asks for the list of jobs without naming a page
- **THEN** the answer has the first 50 jobs, and says that there are 120 on 3 pages

#### Scenario: Behind the last page
- **GIVEN** there are 120 jobs
- **WHEN** someone asks for page 7
- **THEN** the answer is `200` with no jobs in it

#### Scenario: A page that's too large
- **WHEN** someone asks for 201 entries at once
- **THEN** the answer is `400`
