# Spec Delta

## MODIFIED Requirements

### Requirement: Say which runs were started by hand
Every run SHALL say whether it was started by the schedule or by hand. If someone asked for it in Jobplane, it SHALL say who.

#### Scenario: Both kinds
- **GIVEN** a job ran at 02:00 by its schedule, and `ada@example.com` ran it again at 09:00
- **WHEN** someone asks for its runs
- **THEN** both are in the list, and the second one says that it was started by hand
- **AND** from there, they learn that it was `ada@example.com`

#### Scenario: Started by the app itself
- **GIVEN** the code of an app has started a Quartz job out of turn
- **WHEN** someone asks for the runs of this job
- **THEN** this run says that the schedule didn't start it, and that nobody asked for it in Jobplane

#### Scenario: Nobody knows
- **WHEN** a connector doesn't say what started a run
- **THEN** the run says that it isn't known, and not that it was the schedule
