# Spec Delta

## ADDED Requirements

### Requirement: Find the lock of a job
The starter SHALL find out whether ShedLock protects a job. If so, it SHALL report the name of the lock and how long it's held at least and at most, with the values that really count in this app. An app without ShedLock SHALL start as before.

#### Scenario: A lock with its own times
- **WHEN** a job has a lock with a name and both times
- **THEN** it's registered with all three

#### Scenario: Values from somewhere else
- **GIVEN** the name of a lock comes from the app's settings, and its times are the ones that count for the whole app
- **WHEN** the app starts
- **THEN** the job is registered with the values that are really used

#### Scenario: An app without ShedLock
- **GIVEN** an app doesn't have ShedLock among its libraries
- **WHEN** it starts
- **THEN** nothing is different for the app, and its jobs are registered without a lock

#### Scenario: A lock that only the team knows
- **GIVEN** a team has put a lock of its own around its jobs, which keeps all other copies from running them
- **WHEN** the code says that something else protects these jobs
- **THEN** they're registered as protected, and there's no warning about a missing lock

### Requirement: Describe a job in the app's code
With the annotation `@JobplaneJob`, a team SHALL be able to give a job a fixed key and a name, and to say who it belongs to, how late it may be, how long a run may take, whether it may overlap, and which work it does. The annotation MUST NOT change how the job runs.

#### Scenario: A name for people
- **WHEN** the code gives a job the name "Close the day"
- **THEN** the list of jobs shows this name

#### Scenario: The class gets another name
- **GIVEN** the code gives a job a key
- **WHEN** its class is renamed in the next release
- **THEN** it's still the same job, with its earlier runs

#### Scenario: A value that can't be used
- **GIVEN** the code gives a job the work key `Close Day!`
- **WHEN** the app starts
- **THEN** it starts as usual, and its log says once which value can't be used
- **AND** the job is registered without this value

#### Scenario: Jobplane is switched off
- **GIVEN** `jobplane.enabled` isn't set
- **WHEN** an app with this annotation starts
- **THEN** its jobs run as they would without it

### Requirement: Say when a run was due
For each scheduled run of a job with a cron expression, the starter SHALL report when it was due, no matter when it really started.

#### Scenario: It had to wait
- **GIVEN** a nightly job is due at 02:00, and all threads of the scheduler are busy
- **WHEN** it starts at 02:03
- **THEN** the run is reported as the one that was due at 02:00

#### Scenario: A moment too early
- **WHEN** the scheduler starts a job 20 milliseconds before 02:00
- **THEN** the run is reported as the one that was due at 02:00

#### Scenario: No due time
- **WHEN** a job has an interval, or someone runs it by hand
- **THEN** the run is reported without a due time
