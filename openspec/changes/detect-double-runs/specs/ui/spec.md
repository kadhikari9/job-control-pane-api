# Spec Delta

## ADDED Requirements

### Requirement: Explain double runs
For each alert about double runs, the page SHALL say what has happened or what could happen, and what helps against it.

#### Scenario: A job without a lock
- **GIVEN** there's an open alert, because three copies have a job without a lock
- **WHEN** someone opens it
- **THEN** the page says that the job will run three times, and shows what a lock for this job looks like in the code

#### Scenario: A lock that ends too early
- **GIVEN** there's an open alert, because the lock of a job ends too early
- **WHEN** someone opens it
- **THEN** the page says which of its times is too short, and how long it has to be at least

#### Scenario: It's meant to be like that
- **GIVEN** there's an open alert about a job that may overlap
- **WHEN** an operator says so right there
- **THEN** the alert is resolved, and the page says that there won't be another one like it about this job

### Requirement: Say in the browser what may overlap
The page of a job SHALL show whether it may run on several copies at once, and which other jobs do the same work. It SHALL let operators change both. For every setting, it SHALL say whether it comes from the app's code.

#### Scenario: Linking two jobs
- **WHEN** an operator gives two jobs the same work key
- **THEN** the page of each of them leads to the other one

#### Scenario: Two owners
- **GIVEN** the app's code names an owner, and an operator has set another one
- **WHEN** someone opens the job
- **THEN** they see the one that counts, and operators find a way back to the one in the code

#### Scenario: A viewer
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they open a job
- **THEN** they see all of this, but can't change it

### Requirement: Mark double runs in the list
In the list of runs, the page SHALL mark the runs of a job that several copies did for the same due time.

#### Scenario: Three copies at 02:00
- **GIVEN** three copies ran a job at 02:00
- **WHEN** someone opens its runs
- **THEN** these three are marked as a double run, and each says which copy it was

#### Scenario: A job that may overlap
- **GIVEN** a job may run on several copies at once, and two of them ran it at 02:00
- **WHEN** someone opens its runs
- **THEN** both are in the list, and neither is marked
