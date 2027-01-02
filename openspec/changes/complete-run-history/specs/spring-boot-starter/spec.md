# Spec Delta

## ADDED Requirements

### Requirement: Collect what a job writes
The starter SHALL collect what a job writes to the app's log while it's running. If the run fails, its log SHALL end with the stack trace. The app's own log MUST stay as it is.

#### Scenario: A failed run
- **WHEN** a job writes a warning and then fails with an exception
- **THEN** its log has the warning, and after that the stack trace with all causes

#### Scenario: Two jobs at the same time
- **GIVEN** two jobs of an app are running at the same time, and both write something
- **WHEN** both have failed
- **THEN** each log has only the lines of its own run

#### Scenario: Another thread
- **GIVEN** a job hands a part of its work to another thread
- **WHEN** that thread writes something
- **THEN** it's in the app's own log as always, but not in the log of the run

#### Scenario: An app with Log4j2
- **GIVEN** an app uses Log4j2 in the place of Logback
- **WHEN** a job fails
- **THEN** its log has only the stack trace, and the app works as before

#### Scenario: What the app doesn't log
- **GIVEN** an app doesn't log anything below the level `INFO`
- **WHEN** a job writes something with the level `DEBUG` and then fails
- **THEN** this line isn't in the log of the run either

### Requirement: Report skipped runs
When a paused job is due and doesn't run, the starter SHALL report a skipped run.

#### Scenario: A paused job
- **GIVEN** a job is paused
- **WHEN** it's due
- **THEN** the starter reports a skipped run with the reason `PAUSED`

#### Scenario: Several copies with a lock
- **GIVEN** a paused job has a lock that's held for at least 30 seconds, and its app has three copies
- **WHEN** the job is due
- **THEN** only the copy that gets the lock reports a skipped run

### Requirement: Say which trace belongs to a run
If an app uses tracing, the starter SHALL report the ID of the trace that a run belongs to.

#### Scenario: An app with tracing
- **GIVEN** an app uses Micrometer Tracing
- **WHEN** a job runs
- **THEN** its run has the same trace ID as the lines that the job writes to the app's log

#### Scenario: An app without tracing
- **WHEN** a job runs in an app that doesn't use tracing
- **THEN** its run has no trace ID, and everything else works
