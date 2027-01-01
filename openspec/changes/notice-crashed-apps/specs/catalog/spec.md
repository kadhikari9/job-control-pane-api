# Spec Delta

## ADDED Requirements

### Requirement: Know which copies of an app are there
The server SHALL know of each copy of an app whether it's `ACTIVE`, `SILENT` or `GONE`. It's `SILENT` if nothing has been heard from it for 90 seconds. It's `GONE` once it has signed off, or has been silent for 24 hours.

#### Scenario: A crash
- **WHEN** a copy of an app is killed
- **THEN** it's `SILENT` within 2 minutes

#### Scenario: A clean shutdown
- **WHEN** a copy of an app signs off
- **THEN** it's `GONE` at once, and the server knows that it was shut down

#### Scenario: A short break
- **WHEN** a copy can't reach the server for half a minute
- **THEN** it's `ACTIVE` the whole time

#### Scenario: It's back
- **GIVEN** a copy is `SILENT`, because its network was gone
- **WHEN** it registers again
- **THEN** it's `ACTIVE`, and it's still the same copy and not a new one

#### Scenario: It never comes back
- **WHEN** a copy has been silent for 24 hours
- **THEN** it's `GONE`, and the server knows that it was lost and not shut down

#### Scenario: The server was away
- **GIVEN** the server was away for an hour
- **WHEN** it's back
- **THEN** it waits for 90 seconds before it calls any copy silent

### Requirement: List the copies of an app
The server SHALL list the copies of all apps in the environments where the caller has a role: where each one runs, which version of the app and of the connector it has, whether it's there, and when it was last heard from. Copies that are gone SHALL stay in the list for 7 days.

#### Scenario: Three copies
- **GIVEN** two copies of an app are running, and another one crashed an hour ago
- **WHEN** someone asks for the copies of this app
- **THEN** they get all three, each with its host and its state

#### Scenario: Gone for more than a week
- **GIVEN** a copy was shut down 8 days ago
- **WHEN** someone asks for the copies of this app
- **THEN** it's no longer in the list, but the runs it did still name its host

#### Scenario: An environment without a role
- **GIVEN** someone has a role only in `staging`
- **WHEN** they ask for all copies
- **THEN** the list has only those of `staging`

### Requirement: Point out jobs that their app no longer has
If no copy of an app has had a job for 24 hours, the server SHALL mark it as `STALE`. It MUST NOT stop checking it, because nobody knows whether it was dropped on purpose.

#### Scenario: The next release drops a job
- **GIVEN** all copies of an app run a release that no longer has a certain job
- **WHEN** the last copy with the old release has been gone for 24 hours
- **THEN** the job is `STALE`

#### Scenario: It's in a release again
- **GIVEN** a job is `STALE`
- **WHEN** a copy of the app registers it
- **THEN** it's `ACTIVE`

#### Scenario: The server was away for a day
- **WHEN** the server is back after 30 hours
- **THEN** no job is `STALE` because of that

### Requirement: Remove a job that's gone for good
An operator SHALL be able to remove a job that no copy of its app has any more. The server SHALL then stop checking it, and resolve its alerts. Its runs and its settings SHALL stay.

#### Scenario: Dropped on purpose
- **GIVEN** no copy of an app has a certain job any more, and there's an open alert because it didn't run
- **WHEN** an operator removes this job
- **THEN** the answer is `204`, the alert is resolved, and the job is no longer in the list of jobs
- **AND** whoever asks for removed jobs still finds it, together with its runs

#### Scenario: The app still has it
- **GIVEN** a copy of the app that's there has the job
- **WHEN** an operator removes the job
- **THEN** the answer is `409` with the code `JOB_IN_USE`, and the job stays

#### Scenario: It comes back
- **GIVEN** a job with an owner was removed
- **WHEN** a copy of the app registers it again
- **THEN** it's in the list again, with its owner and its earlier runs
- **AND** nothing that was due while it was removed counts as missing

#### Scenario: Twice
- **WHEN** two operators remove the same job one after the other
- **THEN** both get `204`

#### Scenario: A viewer
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they remove a job
- **THEN** the answer is `403`, and the job stays
