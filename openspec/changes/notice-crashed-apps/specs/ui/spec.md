# Spec Delta

## ADDED Requirements

### Requirement: Show all apps
The first page that people see SHALL show the apps, those with problems first. From each app, they SHALL get to its jobs, its copies and its alerts.

#### Scenario: Something is wrong
- **GIVEN** one of ten apps is silent, and a job of another one has failed
- **WHEN** someone opens Jobplane
- **THEN** these two are at the top, each with a few words about what's wrong

#### Scenario: Everything is fine
- **WHEN** someone opens Jobplane while no app has a problem
- **THEN** the page says so, and lists the apps by name

### Requirement: Show every copy
The page of a job SHALL list the copies of the app that have it, in words: whether each one is there, what it's running and for how long, and how its last run ended. A copy that's gone SHALL say whether it was shut down or lost.

#### Scenario: Three copies
- **WHEN** someone opens a job that three copies of an app have
- **THEN** they see for each copy where it runs, whether it's there, and what it's doing
- **AND** from a copy, they get to its runs

#### Scenario: While they're watching
- **GIVEN** someone has the page of a job open
- **WHEN** a copy starts a run
- **THEN** the page shows it within 15 seconds, without a reload

### Requirement: Help with a silent app
The alert about a silent app SHALL say when it was last heard from, and name the usual reasons.

#### Scenario: What to look at first
- **WHEN** someone opens this alert
- **THEN** it says whether the last copy was shut down or just stopped answering
- **AND** it names what can be behind that: a crash, a network that's blocked, or a token that has expired or been revoked

#### Scenario: It's over
- **GIVEN** the app is back
- **WHEN** someone opens this alert
- **THEN** it says from when to when nobody was there, and which jobs have missed a run because of that

### Requirement: Remove a job in the browser
If no copy of an app has a job any more, its page SHALL say so, and SHALL let operators remove it after asking once.

#### Scenario: A job that's gone
- **WHEN** an operator opens a job that no copy has any more
- **THEN** the page says since when, and that it's still checked until someone removes it
- **AND** it offers to remove it, and says that its runs will stay

#### Scenario: A job that's still there
- **WHEN** an operator opens a job that a copy still has
- **THEN** the page doesn't offer to remove it

#### Scenario: A viewer
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they open a job that no copy has any more
- **THEN** they see that, but there's no button
