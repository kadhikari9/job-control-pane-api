# Spec Delta

## ADDED Requirements

### Requirement: Show when jobs are due
The list of jobs and the page of a job SHALL show when a job is due next. Times SHALL be in the time zone of whoever looks at them. If the job has another one, its page SHALL name that too.

#### Scenario: A job on the other side of the world
- **GIVEN** a job is due at 02:00 in `America/New_York`
- **WHEN** someone in Berlin opens its page in winter
- **THEN** they see that it's due at 08:00, and that this is 02:00 in `America/New_York`

#### Scenario: Nobody can know
- **WHEN** a job has no schedule
- **THEN** its page says that Jobplane can't tell when it's due, and therefore won't notice a missing run either

### Requirement: Point out late jobs
The list of jobs SHALL mark jobs that are late in words. The alert SHALL help people to find the reason.

#### Scenario: A late job in the list
- **WHEN** a job didn't run when it was due
- **THEN** the list marks it as "Late", and says since when

#### Scenario: What to look at first
- **WHEN** someone opens the alert about a missing run
- **THEN** they see when the job was due, and its last runs
- **AND** the page names the usual reasons: the app isn't running, it can't reach Jobplane, or something holds up its scheduler

### Requirement: Say how late a job may be
The page of a job SHALL show how late it may be before there's an alert, and SHALL let operators change that.

#### Scenario: Nobody has set anything
- **WHEN** someone opens a job that's due once a day
- **THEN** the page shows 15 minutes, and that this is the usual time for such a job

#### Scenario: Another time
- **WHEN** an operator enters 90 minutes
- **THEN** the page shows it, together with a way back to the usual time

#### Scenario: A viewer
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they open a job
- **THEN** they see how late it may be, but can't change it
