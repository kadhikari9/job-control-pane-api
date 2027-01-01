# Spec Delta

## ADDED Requirements

### Requirement: End runs that nobody can end any more
The server SHALL end the runs of a copy that goes silent as `LOST`. If a copy signs off, its runs that are still open SHALL end as `INTERRUPTED`. If it registers again, those that it doesn't name SHALL end as `LOST`.

#### Scenario: A crash during a run
- **GIVEN** a run is going
- **WHEN** its copy of the app is killed
- **THEN** the run is `LOST` within 2 minutes, and has no duration, because nobody knows when it ended

#### Scenario: Only a short break
- **GIVEN** a run is going, and its copy can't reach the server for half a minute
- **WHEN** the run ends after that
- **THEN** it was `RUNNING` the whole time, and now has its real end

#### Scenario: Signed off without the last report
- **GIVEN** a run is going, and the report about its end never arrives
- **WHEN** its copy signs off
- **THEN** the run is `INTERRUPTED`

#### Scenario: A report that was thrown away
- **GIVEN** a run has ended, but the connector had to throw the report away
- **WHEN** the copy registers again and doesn't name this run
- **THEN** the run is `LOST`, and doesn't look as if it's going forever

#### Scenario: Many runs at once
- **WHEN** a copy is killed while it's doing 20 runs
- **THEN** all 20 are `LOST` within 2 minutes

## MODIFIED Requirements

### Requirement: The order of events doesn't matter
A run SHALL look the same in the end, whatever order its events arrive in. A run whose end was reported MUST NOT start again or end a second time. But if the server only assumed that a run was lost, a later report SHALL replace that.

#### Scenario: Only the end arrives
- **WHEN** an instance reports the end of a run whose start never arrived
- **THEN** the run is listed with its start, its end and its status

#### Scenario: The start arrives after the end
- **GIVEN** a run is listed as `SUCCEEDED`
- **WHEN** its `RUN_STARTED` arrives
- **THEN** the run is still listed as `SUCCEEDED`

#### Scenario: Not lost after all
- **GIVEN** a run is listed as `LOST`, because its copy of the app couldn't reach the server
- **WHEN** the copy is back, and reports that the run has succeeded
- **THEN** the run is listed as `SUCCEEDED`, with its real end and duration

#### Scenario: A second end
- **GIVEN** a run is listed as `FAILED`
- **WHEN** another event says that it ended as `SUCCEEDED`
- **THEN** the run is still listed as `FAILED`
