# Spec Delta

## Purpose

Keeps the database from growing forever. Old data is deleted, while the totals behind the charts stay much longer. Also works out every night how long each job usually takes.

## ADDED Requirements

### Requirement: Delete what's too old
The server SHALL delete job logs after 14 days, runs and their totals by the minute after 30, requests to run a job after 90, entries of the audit trail after 365, and alerts 400 days after they were resolved. That may take a day longer, and for the audit trail a month.

#### Scenario: An old run
- **GIVEN** a run started 32 days ago
- **WHEN** someone asks for the runs of its job
- **THEN** it's no longer in the list

#### Scenario: A job without runs
- **GIVEN** a job last ran a year ago
- **WHEN** all of its runs have been deleted
- **THEN** the job is still there, with all its settings

#### Scenario: An alert that's still open
- **GIVEN** an alert was opened two years ago, and nobody has resolved it
- **WHEN** the server deletes old alerts
- **THEN** this one stays

### Requirement: Keep the totals longer than the runs
The server SHALL keep the totals by the hour for 400 days, so people can compare a month with the same one a year ago.

#### Scenario: A day in spring
- **GIVEN** a job ran on a day 200 days ago, and the runs of that day have been deleted
- **WHEN** someone asks for the totals of that day by the hour
- **THEN** they get them

#### Scenario: A run that was reported late
- **GIVEN** a run was reported 6 days after it took place
- **WHEN** a day has passed since then
- **THEN** it's in the total of its hour

### Requirement: Let people choose how long things are kept
Whoever runs the server SHALL be able to set each of these times. With a time that makes no sense, the server MUST NOT start.

#### Scenario: Longer
- **GIVEN** runs are kept for 90 days
- **WHEN** someone asks for the runs of a job
- **THEN** the ones from two months ago are still there

#### Scenario: Shorter
- **GIVEN** there are runs from the last 30 days
- **WHEN** the server is started again with 7 days for runs
- **THEN** older ones are gone within a few hours

#### Scenario: No time at all
- **WHEN** someone starts the server with 0 days for runs
- **THEN** it doesn't start, and says which setting can't be used

#### Scenario: Logs without runs
- **WHEN** someone starts the server with 30 days for job logs and 14 for runs
- **THEN** it doesn't start, and says that logs can't be kept longer than their runs

### Requirement: Clean up without disturbing anyone
While old data is being deleted, connectors SHALL be able to report as always, and people to use the page.

#### Scenario: A lot to delete
- **GIVEN** 10 million runs are too old
- **WHEN** the server deletes them
- **THEN** no report waits more than about 2 seconds because of that

#### Scenario: Someone is reading old runs
- **GIVEN** a slow query is still reading runs that are too old
- **WHEN** the server wants to delete them
- **THEN** it gives up after 2 seconds and tries again later, so that no reports pile up behind it

#### Scenario: Two copies of the server
- **WHEN** two copies of the server want to clean up at the same time
- **THEN** one of them does it, and neither has an error

### Requirement: Be ready for late reports
The server SHALL be able to store runs from the last 7 days at any time, even on its first day or after it was off for weeks.

#### Scenario: Two weeks off
- **GIVEN** the server was off for two weeks
- **WHEN** it's back, and apps report the runs of the last 7 days
- **THEN** all of them are stored

#### Scenario: A run that began long ago
- **GIVEN** a run has been going for 40 days
- **WHEN** its copy reports the end
- **THEN** the run is no longer shown as running, and its job says how it ended
- **AND** it isn't in the list of runs, because that only goes back 30 days

### Requirement: Find out how long a job usually takes
Every night, the server SHALL work out how long each job usually takes. It goes by the hours in which the job has succeeded: all of the last 7 days, or the last 20 if there are fewer. A single bad run MUST NOT change the result. If a job hasn't succeeded in 20 different hours yet, it isn't known.

#### Scenario: A nightly job
- **GIVEN** a job has taken about 10 minutes in each of the last 20 nights
- **WHEN** someone asks for the job the next day
- **THEN** it says that it usually takes about 10 minutes

#### Scenario: One bad night
- **GIVEN** a nightly job usually takes about 10 minutes
- **WHEN** it hangs for 10 hours in one night
- **THEN** it still says about 10 minutes

#### Scenario: It fails at once
- **GIVEN** a nightly job usually takes about 10 minutes
- **WHEN** it fails after a second, 8 nights in a row
- **THEN** it still says about 10 minutes

#### Scenario: It gets slower for good
- **GIVEN** a nightly job usually takes about 10 minutes
- **WHEN** it takes 20 minutes in each of the next 3 nights
- **THEN** it says about 20 minutes

#### Scenario: A new job
- **WHEN** a nightly job has succeeded only 5 times so far
- **THEN** it says that how long it usually takes isn't known yet
