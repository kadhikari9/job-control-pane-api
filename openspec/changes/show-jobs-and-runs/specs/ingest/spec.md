# Spec Delta

## Purpose

Takes in what connectors report about runs. Every run is recorded once and correctly, even if reports arrive twice, late or in the wrong order.

## ADDED Requirements

### Requirement: Turn down what can't be used at all
If a request under `/connect/` as a whole can't be used, the server SHALL turn it down and MUST NOT store anything from it. Fields that the server doesn't know are no reason for that.

#### Scenario: Another version of the API
- **WHEN** a request has the header `Jobplane-Protocol-Version: 2`, or doesn't have this header
- **THEN** the answer is `400` with the code `UNSUPPORTED_PROTOCOL_VERSION`, and it names version 1

#### Scenario: Too large
- **WHEN** a request has more than 1 MB
- **THEN** the answer is `413`

#### Scenario: Too many at once
- **WHEN** a batch has 501 events, or a registration has 2,001 jobs
- **THEN** the answer is `400` with the code `VALIDATION_FAILED`

#### Scenario: A field that the server doesn't know
- **WHEN** a newer connector sends a field that isn't in the contract
- **THEN** the server ignores this field and stores the rest

### Requirement: Record every run
The server SHALL record every reported run: the job, the computer that ran it, when it started, and how it ended.

#### Scenario: A run starts
- **WHEN** an instance reports `RUN_STARTED`
- **THEN** the run is listed as `RUNNING`, with its start and the host name of the instance

#### Scenario: A run succeeds
- **GIVEN** a run is going
- **WHEN** the instance reports its end as `SUCCEEDED`
- **THEN** the run is listed as `SUCCEEDED`, with its end and with the duration that was reported

#### Scenario: A run fails
- **GIVEN** a run is going
- **WHEN** the instance reports its end as `FAILED` with an error
- **THEN** the run is listed as `FAILED`, with the type and the message of the error

#### Scenario: The app shuts down during a run
- **GIVEN** a run is going
- **WHEN** the instance reports its end as `INTERRUPTED`
- **THEN** the run is listed as `INTERRUPTED`, and not as failed

### Requirement: Store every batch once
The server SHALL store a batch once, no matter how often it arrives. It SHALL turn down a batch whose number was already used for another one, or is lower than the last number of this instance.

#### Scenario: The same batch again
- **GIVEN** batch 7 of an instance is stored
- **WHEN** exactly the same batch arrives again
- **THEN** the answer is `202` with `duplicate: true`, and nothing has changed

#### Scenario: The same batch twice at the same moment
- **WHEN** the same batch arrives twice at the same time
- **THEN** both get `202`, and every event is stored once

#### Scenario: The number belongs to another batch
- **GIVEN** batch 7 of an instance is stored
- **WHEN** a batch with the number 7 and other events arrives
- **THEN** the answer is `422`, and nothing is stored

#### Scenario: The numbers go back
- **GIVEN** batch 7 of an instance is stored
- **WHEN** its batch 6 arrives
- **THEN** the answer is `409`, and nothing is stored

#### Scenario: A number is left out
- **GIVEN** batch 7 of an instance is stored
- **WHEN** its batch 9 arrives
- **THEN** the answer is `202`, and the batch is stored

### Requirement: Store all of a batch or nothing
If the server can't store a batch, it SHALL say so with an error, and MUST NOT leave a part of the batch behind.

#### Scenario: The database goes away in the middle
- **GIVEN** the database stops answering while a batch is being stored
- **WHEN** the connector gets its answer
- **THEN** it's `503` with `Retry-After`
- **AND** once the database is back, the same batch can be sent again and is stored once

### Requirement: The order of events doesn't matter
A run SHALL look the same in the end, whatever order its events arrive in. A run that has ended MUST NOT start again or end a second time.

#### Scenario: Only the end arrives
- **WHEN** an instance reports the end of a run whose start never arrived
- **THEN** the run is listed with its start, its end and its status

#### Scenario: The start arrives after the end
- **GIVEN** a run is listed as `SUCCEEDED`
- **WHEN** its `RUN_STARTED` arrives
- **THEN** the run is still listed as `SUCCEEDED`

#### Scenario: A second end
- **GIVEN** a run is listed as `FAILED`
- **WHEN** another event says that it ended as `SUCCEEDED`
- **THEN** the run is still listed as `FAILED`

### Requirement: Check each event on its own
The server SHALL turn down only the events that it can't use, store all others of the batch, and name each problem in `rejected`.

#### Scenario: An unknown job
- **WHEN** one of two events names a job that the service doesn't have
- **THEN** this event is rejected as `UNKNOWN_JOB`, and the other one is stored
- **AND** `reRegister` is `true`

#### Scenario: An unknown kind of event
- **WHEN** one of two events has a `type` or a `status` that the server doesn't know
- **THEN** this event is rejected as `INVALID_EVENT`, and the other one is stored

#### Scenario: A missing field
- **WHEN** one of two events has no `startedAt`
- **THEN** this event is rejected as `INVALID_EVENT`, and the other one is stored

#### Scenario: A clock that's wrong
- **WHEN** an event happened 8 days ago or happens 10 minutes from now
- **THEN** it's rejected as `TIMESTAMP_OUT_OF_RANGE`

#### Scenario: The run belongs to another job
- **GIVEN** a run of one job is going
- **WHEN** an event reports the end of this run for another job
- **THEN** it's rejected as `INVALID_EVENT`, and the run is still going

### Requirement: Remove secrets from error messages
The server SHALL replace secrets in the error of a run with `[REDACTED]` before it stores anything. Only then does it shorten the text.

#### Scenario: A password in an address
- **WHEN** a run fails with the message `can't connect to jdbc:postgresql://app:s3cret@db/billing`
- **THEN** the run shows `[REDACTED]` where the password was
- **AND** the password is neither in the database nor in the server's log

#### Scenario: A very long message
- **WHEN** a run fails with a message of 10,000 characters
- **THEN** the run is listed as `FAILED` with the first 2,048 characters

#### Scenario: A secret at the place where the text is cut
- **WHEN** a secret starts shortly before the 2,048th character of a message and ends after it
- **THEN** no part of the secret is stored
