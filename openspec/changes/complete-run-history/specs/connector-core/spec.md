# Spec Delta

## ADDED Requirements

### Requirement: Keep a log until the server has decided
When a run has ended, the connector SHALL keep its log until the server has said whether it wants it. Then it SHALL send the log, or throw it away. A log MUST NOT hold up any report.

#### Scenario: The server wants it
- **WHEN** a run has failed, and the server asks for its log
- **THEN** the connector sends it right after that

#### Scenario: The server doesn't want it
- **WHEN** a run has failed, and the server doesn't ask for its log
- **THEN** the connector throws it away, and it never leaves the app

#### Scenario: The server is away
- **GIVEN** a run fails while the server can't be reached
- **WHEN** the server is back after an hour, and asks for the log
- **THEN** it still gets it, unless there have been too many others since then

#### Scenario: Sending it doesn't work
- **WHEN** a log can't be sent, and not at the second try either
- **THEN** the connector throws it away, and all reports go on as before

### Requirement: Keep logs small
Of each run, the connector SHALL keep at most the first 100 and the last 400 lines, and no more than 64 KB. It SHALL keep at most 50 logs at the same time.

#### Scenario: A job that writes a lot
- **GIVEN** a job writes 100,000 lines and then fails
- **WHEN** someone reads its log
- **THEN** it has the first 100 and the last 400 lines, and says that something is missing in between

#### Scenario: A very long line
- **WHEN** a job writes a single line of 1 MB and then fails
- **THEN** its log has no more than 64 KB, and says that something is missing

#### Scenario: Too many logs
- **GIVEN** 50 logs are waiting, because the server can't be reached
- **WHEN** another run begins
- **THEN** the oldest of the waiting logs is thrown away
- **AND** the job doesn't notice any of that

### Requirement: Clean a log before it leaves the app
The connector SHALL replace secrets in a log and in a stack trace with `[REDACTED]` before it sends them.

#### Scenario: A password in a line
- **WHEN** a job writes `calling the bank with password=s3cret` and then fails
- **THEN** what the connector sends has `[REDACTED]` in the place of the password

#### Scenario: A secret with several lines
- **GIVEN** a job writes a private key, and a part of it is in the middle of the log, where lines are left out
- **WHEN** the run fails
- **THEN** the connector sends no line of this key

### Requirement: Send only what the team allows
In its app, a team SHALL be able to choose which logs may be sent: none, those of failed runs, or those of all runs. If it hasn't chosen, only those of failed runs may be sent.

#### Scenario: None
- **GIVEN** an app is set to send no logs
- **WHEN** a job fails
- **THEN** the run is reported with its error, and nothing that the job has written leaves the app

#### Scenario: Nothing is set
- **WHEN** a run succeeds
- **THEN** its log is thrown away at once

#### Scenario: All of them
- **GIVEN** an app is set to send the logs of all runs
- **WHEN** the server asks for the log of a run that has succeeded
- **THEN** it gets it
