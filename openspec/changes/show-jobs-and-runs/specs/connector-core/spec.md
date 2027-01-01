# Spec Delta

## Purpose

What every connector does, whatever kind of app it's in. It delivers its reports even if the server is away for a while, keeps tokens and secrets safe, and never gets in the app's way.

## ADDED Requirements

### Requirement: Never get in the app's way
A job MUST NOT wait for Jobplane. A problem with Jobplane MUST NOT reach the app, and MUST NOT change how its jobs run.

#### Scenario: The server can't be reached when the app starts
- **GIVEN** the server is down
- **WHEN** the app starts
- **THEN** it starts as fast as with the server, and its jobs run as planned
- **AND** the connector keeps trying to register in the background

#### Scenario: The server is slow
- **GIVEN** the server takes 10 seconds for every answer
- **WHEN** a job is due
- **THEN** it starts on time and takes no longer than usual

#### Scenario: A very long outage
- **GIVEN** the server has been away for so long that 10,000 events are waiting
- **WHEN** another event comes in
- **THEN** the oldest one is dropped, so the app needs no more memory
- **AND** the app's log says that events were dropped, and how many

### Requirement: Deliver every report
The connector SHALL report the start and the end of every run within 5 seconds. If the server can't take the reports, it SHALL keep up to 10,000 of them and send them later, in the order in which things happened.

#### Scenario: The server is there
- **WHEN** a run starts
- **THEN** the server knows about it within 5 seconds

#### Scenario: The server is away for five minutes
- **GIVEN** the server is down, and a job runs five times
- **WHEN** the server is back
- **THEN** it gets all five runs, each once and with its real times

#### Scenario: An answer gets lost
- **GIVEN** the server has stored a batch, but its answer never arrived
- **WHEN** the connector tries again
- **THEN** it sends exactly the same batch, so nothing is stored twice

#### Scenario: Waiting between two tries
- **WHEN** the server stays away
- **THEN** the time between two tries grows from about 1 second to at most 60 seconds
- **AND** it's never shorter than the server has asked for with `Retry-After`

#### Scenario: The token isn't accepted
- **WHEN** a batch gets the answer `401`
- **THEN** the connector keeps its events, and tries again every 5 minutes
- **AND** the app's log says once that the token wasn't accepted

### Requirement: Let no batch hold up the others
The connector SHALL act on every answer in such a way that a batch the server won't take never blocks the ones behind it.

#### Scenario: The server says that a batch is wrong
- **WHEN** a batch gets the answer `400`, `409`, `413` or `422`
- **THEN** the connector drops it, writes the reason to the app's log, and sends the next one

#### Scenario: The server fails on a batch again and again
- **WHEN** a batch gets the answer `500` ten times
- **THEN** the connector drops it, writes the reason to the app's log, and sends the next one

#### Scenario: The server doesn't know this instance
- **WHEN** a batch gets the answer `404`
- **THEN** the connector registers again, and then sends the same events as a new batch

#### Scenario: The server asks for a registration
- **WHEN** an answer has `reRegister: true`
- **THEN** the connector registers again, but at most once a minute

### Requirement: Accept what the server turns down
The connector MUST NOT report the runs of a job that the server has left out of the registration, and MUST NOT send a rejected event again. It SHALL write the server's reason to the app's log.

#### Scenario: The server leaves out a job
- **GIVEN** the answer to the registration has the warning `INVALID_JOB` for a job
- **WHEN** this job runs
- **THEN** it runs as usual, and the connector doesn't report it
- **AND** the app's log says once why the job can't be seen in Jobplane

#### Scenario: The server rejects one event
- **WHEN** an answer names one event of a batch in `rejected`
- **THEN** the connector doesn't send this event again
- **AND** the app's log gives the reason, at most once a minute

### Requirement: Keep the token safe
The connector MUST NOT send its token over an unencrypted connection to another computer, unless someone has allowed this in the settings. It MUST NOT write the token to the log.

#### Scenario: An unencrypted address
- **WHEN** the server's address is `http://jobplane.example.com`
- **THEN** the app doesn't start, and the message says which setting to change

#### Scenario: An unencrypted address on the same computer
- **WHEN** the server's address is `http://localhost:8080`
- **THEN** the app starts, and the connector registers

#### Scenario: Someone has allowed it
- **GIVEN** `jobplane.http.allow-unencrypted` is `true`
- **WHEN** the server's address is `http://jobplane.example.com`
- **THEN** the app starts

#### Scenario: The server sends the connector somewhere else
- **WHEN** an answer is a redirect to another address
- **THEN** the connector doesn't follow it, so the token never goes there

### Requirement: Clean errors before they leave the app
The connector SHALL replace secrets in the error of a run with `[REDACTED]` before it sends anything.

#### Scenario: A password in an address
- **WHEN** a job fails with the message `can't connect to jdbc:postgresql://app:s3cret@db/billing`
- **THEN** what the connector sends has `[REDACTED]` where the password was

### Requirement: Finish cleanly
When the app shuts down, the connector SHALL report the runs that are still going as `INTERRUPTED` and send what's waiting. This MUST NOT take more than 2 seconds.

#### Scenario: A run is going during the shutdown
- **GIVEN** a run is going
- **WHEN** the app shuts down
- **THEN** the server lists the run as `INTERRUPTED`

#### Scenario: The server is away during the shutdown
- **GIVEN** the server is down, and events are waiting
- **WHEN** the app shuts down
- **THEN** this takes at most 2 seconds longer than without the connector
