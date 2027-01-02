# Spec Delta

## ADDED Requirements

### Requirement: Keep only some runs of frequent jobs
Of a job that can run more than once a minute, the server SHALL keep only some runs. Out of every 10 minutes, these are the first 3 that failed or were interrupted, the first 3 that took more than twice as long as usual, and one other. It SHALL always keep runs that were started by hand and runs that got lost.

#### Scenario: A job that works
- **GIVEN** a job runs every 5 seconds and always succeeds
- **WHEN** an hour has passed
- **THEN** about 6 of its 720 runs are in the list

#### Scenario: A job that always fails
- **GIVEN** a job runs every 5 seconds and always fails
- **WHEN** 10 minutes have passed
- **THEN** 3 of its 120 runs are in the list, and there's one alert

#### Scenario: Started by hand
- **GIVEN** a job runs every 5 seconds
- **WHEN** an operator runs it
- **THEN** this run is in the list from its start, and stays there

#### Scenario: Once a minute
- **GIVEN** a job runs every minute
- **WHEN** a day has passed
- **THEN** all of its 1,440 runs are in the list

### Requirement: Count every run
For each job, the server SHALL add up every minute and every hour how many runs there were, how they ended, how many were started by hand, and how long the successful ones took. Each run SHALL count exactly once, in the minute in which it started, whether it's kept or not.

#### Scenario: A run that isn't kept
- **GIVEN** a job runs every 5 seconds
- **WHEN** an hour has passed
- **THEN** its total for this hour is 720 runs, although the list has only a few of them

#### Scenario: The same report twice
- **WHEN** the same batch arrives twice
- **THEN** each of its runs counts once

#### Scenario: Not lost after all
- **GIVEN** a run has been counted as lost
- **WHEN** its copy of the app is back, and reports that the run has succeeded
- **THEN** it counts as a successful run, and no longer as a lost one

#### Scenario: A late report
- **GIVEN** an app couldn't reach the server for a day
- **WHEN** its reports arrive
- **THEN** the runs count in the hours in which they started, and not in the current one

### Requirement: Ask only for some logs
The server SHALL name the runs whose logs it wants to have, and store no others. For every job, these are only some of its runs out of every 10 minutes, chosen in the same way as the runs of a frequent job that it keeps. It SHALL always want the log of a run that was started by hand.

#### Scenario: A failed run
- **WHEN** a connector reports that a run has failed
- **THEN** the answer names this run in `logsWanted`, and its log is stored once it arrives

#### Scenario: A job that keeps failing
- **GIVEN** a job runs every minute and always fails
- **WHEN** 10 minutes have passed
- **THEN** all 10 runs are in the list, and the server has stored the logs of 3

#### Scenario: A log that nobody asked for
- **WHEN** a connector sends the log of a run that the server doesn't want, or that it doesn't know
- **THEN** the answer is `204` in both cases, and nothing is stored

#### Scenario: The answer got lost
- **GIVEN** a connector didn't get the answer to a batch, and sends the batch again
- **WHEN** it then sends every log that it has for this batch
- **THEN** the server stores the ones it wanted

#### Scenario: Too large
- **WHEN** a connector sends a log of more than 64 KB
- **THEN** the answer is `413`, and nothing is stored

### Requirement: Clean a log before it's stored
The server SHALL replace secrets in a log with `[REDACTED]` before it stores it, also if the connector has already done that.

#### Scenario: An old connector
- **GIVEN** a connector is so old that it doesn't know a certain kind of token
- **WHEN** it sends a log with such a token
- **THEN** what's stored has `[REDACTED]` in its place
- **AND** the token is neither in the database nor in the server's log

#### Scenario: Cleaned twice
- **GIVEN** the connector has already replaced a password in a log
- **WHEN** the server stores this log
- **THEN** it has one `[REDACTED]` there, and the rest of the line is as the job wrote it

### Requirement: Take every character
What a job writes can have any character. The server SHALL leave out those that can't be stored, and MUST NOT lose anything else because of them.

#### Scenario: A character that can't be stored
- **GIVEN** a run failed, and its error message has a NUL character in it
- **WHEN** the connector reports this run together with others
- **THEN** all of them are stored, and the message only lacks this character

#### Scenario: Other languages and symbols
- **WHEN** a job writes `支払い完了 ✅` and then fails
- **THEN** its log has exactly this text

### Requirement: Count skipped runs
When a connector reports that a run was skipped, the server SHALL count it for its job. A skipped run MUST NOT be in the list of runs, because nothing has run.

#### Scenario: A paused job
- **GIVEN** a job that runs every 10 minutes in one copy of its app is paused
- **WHEN** an hour has passed
- **THEN** there are 6 skipped runs in its totals, and nothing new in its list of runs

#### Scenario: A job that failed before
- **GIVEN** the last run of a job has failed, and then someone paused the job
- **WHEN** a run is skipped
- **THEN** the job is still `FAILING`, because a skipped run says nothing about that

## MODIFIED Requirements

### Requirement: Record every run
The server SHALL record every reported run: the job, the computer that ran it, when it started, and how it ended. The list of runs has all of them, unless a job can run more than once a minute.

#### Scenario: A run starts
- **WHEN** an instance reports `RUN_STARTED`
- **THEN** the run is listed as `RUNNING`, with its start and the host name of the instance

#### Scenario: A run succeeds
- **GIVEN** a run is going
- **WHEN** the instance reports its end as `SUCCEEDED`
- **THEN** the run is listed as `SUCCEEDED`, with its end and with the duration that was reported

#### Scenario: A run fails
- **GIVEN** a run is going
- **WHEN** the instance reports its end as `FAILED` with an error
- **THEN** the run is listed as `FAILED`, with the type and the message of the error

#### Scenario: The app shuts down during a run
- **GIVEN** a run is going
- **WHEN** the instance reports its end as `INTERRUPTED`
- **THEN** the run is listed as `INTERRUPTED`, and not as failed
