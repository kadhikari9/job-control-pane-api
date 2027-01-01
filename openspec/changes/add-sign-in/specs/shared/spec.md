# Spec Delta

## MODIFIED Requirements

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

#### Scenario: Not signed in, or not allowed
- **WHEN** a request is turned down because the caller isn't signed in, or because their role isn't enough
- **THEN** the answer is `401` or `403` in the same form
- **AND** a `403` doesn't say which role would be enough

#### Scenario: An address that doesn't exist
- **WHEN** someone who's signed in calls an address under `/api/` that doesn't exist
- **THEN** the answer is `404` in the same form

#### Scenario: The database can't be reached
- **WHEN** the database is down and someone asks for the list of jobs
- **THEN** the answer is `503` with the code `SERVICE_UNAVAILABLE` and a `Retry-After`, also if nobody can tell whether this person is signed in
