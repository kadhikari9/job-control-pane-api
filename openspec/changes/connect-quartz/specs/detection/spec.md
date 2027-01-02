# Spec Delta

## ADDED Requirements

### Requirement: Expect the schedule that's in force
If someone changes the schedule of a job, the server SHALL expect the job by the new one as soon as a copy of its app has carried that out. Until then, the old one SHALL count.

#### Scenario: Carried out
- **GIVEN** a job is due at 15:00 every day
- **WHEN** an operator changes that to 11:00, the app carries it out, and it's 12:00
- **THEN** there's no alert about 11:00 or 15:00 today, and the next run is expected at 11:00 tomorrow

#### Scenario: Not carried out yet
- **GIVEN** an operator has changed a schedule from 02:00 to 01:00, and no copy of the app has carried that out yet
- **WHEN** the job runs at 02:00
- **THEN** there's no alert about 01:00

#### Scenario: How late it may be
- **GIVEN** a job is due once a day, and nobody has said how late it may be
- **WHEN** an operator changes its schedule to every 10 minutes
- **THEN** from then on, it may be 1 minute late, and no longer 15

## MODIFIED Requirements

### Requirement: Expect what the scheduler really does
The server SHALL work out the times of a job in the same way as the scheduler that runs it, and in the time zone of the job. This SHALL also be true on the days when the clocks change.

#### Scenario: Another time zone
- **GIVEN** a job is due at 02:00 in `America/New_York`, and the server runs in UTC
- **WHEN** it's winter there, and later summer
- **THEN** the server expects the job at 07:00 UTC in winter, and at 06:00 UTC in summer

#### Scenario: A time that doesn't exist
- **GIVEN** a job of a Spring app is due at 02:30 every night
- **WHEN** the clocks go forward from 02:00 to 03:00, and Spring leaves the job out this night
- **THEN** there's no alert

#### Scenario: A time that comes twice
- **GIVEN** a job of a Spring app is due at 01:30 every night
- **WHEN** the clocks go back from 02:00 to 01:00, and Spring therefore runs the job twice
- **THEN** the server expects both runs, and there's an alert if the second one doesn't come

#### Scenario: A day that only Quartz can name
- **GIVEN** a Quartz job has the schedule `0 0 2 ? * 6L`, which stands for the last Friday of each month
- **WHEN** this day comes
- **THEN** the server expects the job at 02:00, and it expects nothing on the other days

### Requirement: Expect nothing from a paused job
As long as a job is paused, none of its runs SHALL count as missing. Nothing that was due during a pause SHALL count as missing later either.

#### Scenario: Paused over the weekend
- **GIVEN** a nightly job is paused on Friday and resumed on Monday
- **WHEN** the weekend has passed
- **THEN** there was no alert, and there's none after that about these nights

#### Scenario: Paused because of the alert
- **GIVEN** there's an open alert, because a job didn't run
- **WHEN** an operator pauses the job
- **THEN** the alert about the missing run is resolved, because nobody expects it any more

#### Scenario: Paused by the app
- **GIVEN** an app has paused one of its Quartz jobs itself
- **WHEN** the job would have been due
- **THEN** there's no alert

#### Scenario: Something else is wrong
- **GIVEN** there's an open alert, because the last run of a job has failed
- **WHEN** an operator pauses the job
- **THEN** this alert is still open, because the problem isn't solved

#### Scenario: Resumed and still not running
- **GIVEN** a nightly job was resumed
- **WHEN** it doesn't run the next night
- **THEN** there's an alert, as for any other job
