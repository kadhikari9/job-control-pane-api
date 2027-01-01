# Spec Delta

## MODIFIED Requirements

### Requirement: Not while it's running
The server MUST NOT let someone start a job while it's running on any copy, or while another request to run it is still waiting. Linked jobs count as one job. None of this applies to a job that may run on several copies at once.

#### Scenario: It's running on another copy
- **GIVEN** a job is running on one of two copies
- **WHEN** an operator runs it
- **THEN** the answer is `409` with the code `RUN_IN_PROGRESS`

#### Scenario: Two people at the same moment
- **GIVEN** a job has failed, and two operators have read the message about it
- **WHEN** both of them run it within the same second
- **THEN** one gets `202` and the other one `409` with the code `RUN_IN_PROGRESS`, and the job runs once

#### Scenario: The schedule was faster
- **GIVEN** a request to run a job is waiting, because the only copy is busy
- **WHEN** the job starts by its schedule before that
- **THEN** the request is `REJECTED`, and says that the job was already running

#### Scenario: The job's own lock is taken
- **GIVEN** a job takes a lock of its own before it does anything, and something else holds this lock
- **WHEN** an operator runs it
- **THEN** the request is `REJECTED`, and says that the lock was taken

#### Scenario: A job that may overlap
- **GIVEN** a job may run on several copies at once, and it's running on one of them
- **WHEN** an operator runs it
- **THEN** the answer is `202`, and the job starts although the other run is still going

#### Scenario: A linked job is running
- **GIVEN** two linked jobs do the same work, and one of them is running
- **WHEN** an operator runs the other one
- **THEN** the answer is `409` with the code `RUN_IN_PROGRESS`
