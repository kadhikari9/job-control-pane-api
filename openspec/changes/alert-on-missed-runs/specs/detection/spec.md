# Spec Delta

## ADDED Requirements

### Requirement: Notice a run that doesn't come
If a job was due and hasn't started by the latest time allowed for it, the server SHALL open an alert of the type `MISSED_RUN` with the severity `CRITICAL` within 30 seconds. It SHALL close this alert as soon as the job has started again. As long as its last scheduled run is going, the next ones MUST NOT count as missing, but only for a day.

#### Scenario: A nightly job doesn't start
- **GIVEN** a job is due at 02:00 every night, and may be 15 minutes late
- **WHEN** no run has been reported by 02:15
- **THEN** there's an open alert, which says when the job was due, and that Jobplane hasn't heard of a run

#### Scenario: A little late
- **GIVEN** a job is due at 02:00 every night, and may be 15 minutes late
- **WHEN** it starts at 02:10
- **THEN** there's no alert

#### Scenario: Much too late
- **GIVEN** there's an open alert, because a job that was due at 02:00 hasn't started
- **WHEN** it starts at 04:00 after all
- **THEN** the alert is resolved, without waiting for the end of this run

#### Scenario: A deploy at the wrong moment
- **GIVEN** a job is due at 02:00 every night, and may be 15 minutes late
- **WHEN** its app is down for a deploy from 01:58 to 02:03, and Spring doesn't make up for the run
- **THEN** there's an open alert at 02:15

#### Scenario: The next night as well
- **GIVEN** there's an open alert, because a nightly job didn't run
- **WHEN** it doesn't run the next night either
- **THEN** it's still the same open alert, which says that it has happened twice

#### Scenario: A job with an interval
- **GIVEN** a job starts 5 minutes after its last run has ended, and may be 15 minutes late
- **WHEN** its last run ended 20 minutes ago, and no other one has started since
- **THEN** there's an open alert

#### Scenario: The last run isn't over yet
- **GIVEN** a job starts 5 minutes after its last run has ended
- **WHEN** its last run has been going for two hours
- **THEN** there's no alert about a missing run, because the next one is due only after this one

#### Scenario: Longer than the time until the next one
- **GIVEN** a job is due every 5 minutes, and Spring doesn't start it again while it's still running
- **WHEN** one of its runs takes 12 minutes
- **THEN** there's no alert about the two runs in between

#### Scenario: Still going the next night
- **GIVEN** a job is due at 02:00 every night, and nobody has said how long it may take
- **WHEN** it hangs, so that it's still going at 02:15 the next night
- **THEN** there's an open alert, which says that this night's run didn't start, and since when the last one has been going

### Requirement: Believe a report that comes late
If the run that was missing is reported later, the server SHALL close the alert, because the job did run. A report about an earlier run MUST NOT close it.

#### Scenario: The app couldn't reach the server
- **GIVEN** a job ran on time, but its app couldn't reach the server, so there's an open alert
- **WHEN** the app can reach it again, and the report arrives
- **THEN** the alert is resolved, and the run is in the list with the time when it really started

#### Scenario: Only the night before
- **GIVEN** there's an open alert, because a job didn't run last night
- **WHEN** a report arrives that says it did run the night before
- **THEN** the alert is still open

### Requirement: Allow for a delay
A job with a cron expression SHALL be allowed to start late by a tenth of the time between two of its runs, but by at least 1 minute and at most 15. For a job with an interval, it's three intervals, and at least 30 seconds. An operator SHALL be able to set another time for a job.

#### Scenario: Once a day
- **WHEN** a job has the cron expression `0 0 2 * * *`, and nobody has set anything
- **THEN** it may be 15 minutes late

#### Scenario: Every ten minutes
- **WHEN** a job has the cron expression `0 */10 * * * *`, and nobody has set anything
- **THEN** it may be 1 minute late

#### Scenario: Every five seconds
- **WHEN** a job runs every 5 seconds, and nobody has set anything
- **THEN** it may be 30 seconds late

#### Scenario: A job that often has to wait
- **GIVEN** a nightly job sometimes waits an hour for another one
- **WHEN** an operator says that it may be 90 minutes late, and it starts an hour late
- **THEN** there's no alert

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

### Requirement: Report only what it can know
If the server doesn't know when a job is due, or if nobody can see its runs, it MUST NOT say that one is missing.

#### Scenario: Several schedules on one method
- **GIVEN** a job was registered without a schedule, because its method has two
- **WHEN** it hasn't run for a week
- **THEN** there's no alert

#### Scenario: A job that can't be seen into
- **GIVEN** the connector can't see the runs of a job, because its class is final
- **WHEN** no run is reported for a week
- **THEN** there's no alert

#### Scenario: Never due
- **WHEN** a job has a schedule that never comes, such as the 30th of February
- **THEN** there's no alert

### Requirement: Start at the right moment
A run that was due before the server knew the job, or before the job got its present schedule, MUST NOT count as missing. When an app starts, its jobs with an interval SHALL get the time until their first run.

#### Scenario: A new job
- **WHEN** an app registers a job for the first time at noon, and it's due at 02:00 every night
- **THEN** there's no alert about last night

#### Scenario: Another schedule
- **GIVEN** a job is due at 15:00 every day
- **WHEN** the next release registers it at 12:00 with 11:00 instead
- **THEN** there's no alert about 11:00 today, and the next run is expected tomorrow

#### Scenario: The app was started again
- **GIVEN** a job starts an hour after its last run has ended, and that was 55 minutes ago
- **WHEN** the app is started again, and the job waits another hour
- **THEN** there's no alert

#### Scenario: A first run that's planned for later
- **GIVEN** an app says that the first run of a job comes only 6 hours after the start
- **WHEN** 5 hours have passed
- **THEN** there's no alert, although the job is meant to run every 10 minutes after that

### Requirement: Don't blame a job for an outage of the server
After the server was away, it SHALL wait for the reports that the connectors have kept for it, before it looks for missing runs. For each job, it SHALL then report at most one missing run, the latest.

#### Scenario: Everything ran
- **GIVEN** the server was away for an hour, and all jobs ran on time
- **WHEN** it's back
- **THEN** there's no alert

#### Scenario: A job didn't run
- **GIVEN** the server was away for three nights, and a job didn't run in any of them
- **WHEN** it's back
- **THEN** there's one open alert within 3 minutes, about the last of these nights

#### Scenario: The database was away
- **GIVEN** the server runs, but it couldn't reach its database for ten minutes
- **WHEN** it can reach it again
- **THEN** it waits for the reports in the same way
