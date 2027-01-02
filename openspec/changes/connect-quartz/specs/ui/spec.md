# Spec Delta

## ADDED Requirements

### Requirement: Change a schedule in the browser
The page of a job SHALL let operators give it another schedule, and take that back. It SHALL show the app's own schedule as well, who changed it and when, and on how many copies the new one counts already.

#### Scenario: Another time
- **WHEN** an operator enters another cron expression and confirms it
- **THEN** the page shows without a reload when the job is due next, and on how many copies the new schedule counts

#### Scenario: A mistake
- **WHEN** an operator enters an expression that can't be read
- **THEN** the page says in words what's wrong with it, and what they've typed is still there

#### Scenario: Someone was faster
- **GIVEN** an operator has the page of a job open
- **WHEN** someone else changes its state, and the operator then sends another schedule
- **THEN** the page says what has changed and who did it, and asks again

#### Scenario: Back to the app's schedule
- **GIVEN** the schedule of a job was changed in Jobplane
- **WHEN** an operator clicks on "Back to the app's schedule"
- **THEN** the page names the schedule that counts after that, and changes it only after they've confirmed it

#### Scenario: In the list
- **WHEN** someone opens the list of jobs
- **THEN** a job with a changed schedule shows the one that's in force, and that it was changed in Jobplane

## MODIFIED Requirements

### Requirement: Pause and resume in the browser
The page of a job SHALL let operators pause and resume it. It SHALL show who did that last and when, and on how many copies it counts already.

#### Scenario: Pausing
- **WHEN** an operator clicks on "Pause"
- **THEN** the page names the job, the app and the environment, and pauses the job only after they've confirmed it
- **AND** it shows without a reload on how many copies the pause counts

#### Scenario: Someone was faster
- **GIVEN** an operator has the page of a job open
- **WHEN** someone else changes the state of the job, and the operator then clicks on "Pause"
- **THEN** the page says what has changed and who did it, and asks again

#### Scenario: A paused job in the list
- **WHEN** someone opens the list of jobs
- **THEN** every paused job is marked as "Paused", so that none is forgotten

#### Scenario: A copy that hasn't heard of it
- **GIVEN** a pause counts on one of two copies
- **WHEN** someone opens the page of the job
- **THEN** it names the other copy and the reason

#### Scenario: Paused by the app
- **GIVEN** an app has paused one of its Quartz jobs itself
- **WHEN** someone opens the page of this job
- **THEN** it says that the app has paused the job, and that only the app can resume it

### Requirement: Show only the buttons that work
The page SHALL offer only what the job can do and the person may do. If a job can't be controlled, it SHALL say why.

#### Scenario: A viewer
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they open the page of a job
- **THEN** they see its state, but no buttons to change it

#### Scenario: An app that may only report
- **GIVEN** an app has a token that may only report
- **WHEN** an operator opens the page of one of its jobs
- **THEN** there are no buttons, and the page says that the app's token doesn't allow it

#### Scenario: A schedule in the code
- **GIVEN** a job has `@Scheduled`
- **WHEN** an operator opens its page
- **THEN** there are buttons to pause and to run it, and the page says that its schedule can be changed only in the app

#### Scenario: Creating a token
- **WHEN** an admin creates a token in the browser
- **THEN** the page asks whether apps with it may only report or also take instructions, and says in a few words what that means

### Requirement: Explain double runs
For each alert about double runs, the page SHALL say what has happened or what could happen, and what helps against it.

#### Scenario: A job without a lock
- **GIVEN** there's an open alert, because three copies have a job without a lock
- **WHEN** someone opens it
- **THEN** the page says that the job will run three times, and shows what a lock for this job looks like in the code

#### Scenario: A Quartz job
- **GIVEN** there's an open alert, because three copies of an app keep their Quartz jobs in memory
- **WHEN** someone opens it
- **THEN** the page says that every copy runs the job, and that they need a cluster with a shared database to take turns

#### Scenario: A lock that ends too early
- **GIVEN** there's an open alert, because the lock of a job ends too early
- **WHEN** someone opens it
- **THEN** the page says which of its times is too short, and how long it has to be at least

#### Scenario: It's meant to be like that
- **GIVEN** there's an open alert about a job that may overlap
- **WHEN** an operator says so right there
- **THEN** the alert is resolved, and the page says that there won't be another one like it about this job
