# Spec Delta

## ADDED Requirements

### Requirement: Stay in touch
The connector SHALL get in touch with the server at least every 30 seconds, even if there's nothing to report. If the server no longer counts it as registered, it SHALL register again, and name the runs that are still going.

#### Scenario: Nothing to report
- **GIVEN** an app has one job, which runs once a month
- **WHEN** nothing happens for a week
- **THEN** the server knows all the time that this copy is there

#### Scenario: All threads are busy
- **WHEN** every thread of the app's scheduler is busy for ten minutes
- **THEN** the connector still gets in touch, because it doesn't need any of them

#### Scenario: The server was away during a run
- **GIVEN** a run is going, and the server is away for ten minutes
- **WHEN** it's back
- **THEN** the connector registers again within a minute and names this run
- **AND** the run is still listed as `RUNNING`, and later with its real end

## MODIFIED Requirements

### Requirement: Finish cleanly
When the app shuts down, the connector SHALL report the runs that are still going as `INTERRUPTED`, send what's waiting, and sign off. This MUST NOT take more than 2 seconds.

#### Scenario: A run is going during the shutdown
- **GIVEN** a run is going
- **WHEN** the app shuts down
- **THEN** the server lists the run as `INTERRUPTED`

#### Scenario: Nothing is going during the shutdown
- **WHEN** an app shuts down
- **THEN** the server lists this copy as `GONE` at once, and says that it was shut down

#### Scenario: The server is away during the shutdown
- **GIVEN** the server is down, and events are waiting
- **WHEN** the app shuts down
- **THEN** this takes at most 2 seconds longer than without the connector
