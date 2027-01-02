# Spec Delta

## ADDED Requirements

### Requirement: Get instructions at once
The connector SHALL get every instruction within 5 seconds, as long as it can reach the server. It MUST NOT open a port for that, because the server can't call an app.

#### Scenario: A pause
- **GIVEN** an app is in touch with the server
- **WHEN** someone pauses one of its jobs
- **THEN** the connector knows it within 5 seconds, and tells the server that it counts now

#### Scenario: The server was started again
- **GIVEN** someone has paused a job while the server was being replaced
- **WHEN** the connector reaches the new one
- **THEN** it gets the pause, although it wasn't in touch when that happened

#### Scenario: An instruction that it doesn't know
- **GIVEN** the server is newer than the connector
- **WHEN** it sends an instruction that the connector doesn't know
- **THEN** the connector says so, and goes on with everything else

### Requirement: Keep to what the server said last
A pause SHALL stay in force while the server can't be reached. Whenever the connector registers, what the server says then SHALL replace everything it knew before.

#### Scenario: The server is away
- **GIVEN** a job is paused
- **WHEN** the server can't be reached for an hour
- **THEN** the job stays paused

#### Scenario: Started while the server is away
- **GIVEN** a job is paused, and the server can't be reached
- **WHEN** the app is started again
- **THEN** the job runs by its schedule, because nobody can tell the connector about the pause
- **AND** it's paused again as soon as the server is back

#### Scenario: Resumed in the meantime
- **GIVEN** a job is paused, and a copy can't reach the server for 10 minutes
- **WHEN** someone resumes the job during that time
- **THEN** it runs on this copy again as soon as the copy has registered

#### Scenario: The database was restored
- **GIVEN** a job was paused, and the server's database was then restored from an older backup
- **WHEN** the connector has registered again
- **THEN** the job runs again, and everyone sees that it isn't paused
