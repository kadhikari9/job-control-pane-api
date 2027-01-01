# Spec Delta

## ADDED Requirements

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

### Requirement: Run a job in the browser
The page of a job SHALL let operators run it, on any copy or on a certain one. It SHALL show what becomes of that without a reload.

#### Scenario: Running it
- **WHEN** an operator clicks on "Run now" and confirms it
- **THEN** the page shows that the request is waiting, and then leads to the run as soon as it has started

#### Scenario: A double click
- **WHEN** an operator clicks twice on the button that confirms it
- **THEN** the job runs once

#### Scenario: It can't start
- **WHEN** a request is refused or runs out
- **THEN** the page says why in words, for example that the job is already running on another copy

#### Scenario: Nobody knows whether it ran
- **WHEN** a request is `UNKNOWN`
- **THEN** the page says so, and advises people to look into the app before they run the job again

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

#### Scenario: Creating a token
- **WHEN** an admin creates a token in the browser
- **THEN** the page asks whether apps with it may only report or also take instructions, and says in a few words what that means
