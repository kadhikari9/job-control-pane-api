# Spec Delta

## Purpose

Turns each problem into one alert that people can work with, from the moment it's noticed until it's over.

## ADDED Requirements

### Requirement: One alert for one problem
For each job and each type of problem, there SHALL be at most one alert that isn't resolved. It says when the problem was noticed first and last, and how often.

#### Scenario: A job that keeps failing
- **WHEN** a nightly job fails three nights in a row
- **THEN** there's one open alert, which says that it has happened 3 times, and when it was first and last

#### Scenario: Two problems at once
- **WHEN** a run of a job takes too long and then fails
- **THEN** there's one alert for each of the two problems

#### Scenario: Two copies at the same moment
- **WHEN** a run fails on two copies of an app at the same time
- **THEN** there's one open alert

#### Scenario: It comes back
- **GIVEN** the alert about a job is resolved
- **WHEN** the job fails again
- **THEN** there's a new alert, and the old one is still in the list as `RESOLVED`

### Requirement: Say that someone takes care of it
An operator SHALL be able to acknowledge an open alert, so that others know someone is on it. Everyone who can see the alert SHALL see who it was, and when.

#### Scenario: Someone is on it
- **WHEN** an operator acknowledges an open alert
- **THEN** it's `ACKNOWLEDGED`, with their name and the time
- **AND** the audit trail has it too

#### Scenario: It happens again in the meantime
- **GIVEN** an alert is acknowledged
- **WHEN** the job fails once more
- **THEN** the alert stays acknowledged, and counts one more

#### Scenario: It's over
- **GIVEN** an alert is acknowledged
- **WHEN** the job works again
- **THEN** the alert is `RESOLVED`, and still says who had acknowledged it

#### Scenario: Too late
- **WHEN** someone acknowledges an alert that's already resolved, and knows that it is
- **THEN** the answer is `409`, and the alert stays as it is

### Requirement: Resolve by hand
An operator SHALL be able to resolve an alert themselves. If the problem is still there, the server SHALL open a new alert as soon as it notices it again.

#### Scenario: A job that won't run again soon
- **GIVEN** there's an open alert, because a monthly job has failed
- **WHEN** an operator has repaired the data by hand and resolves the alert
- **THEN** it's `RESOLVED` with their name, and the audit trail has it too
- **AND** there's no new alert until the job fails again

#### Scenario: It isn't over
- **GIVEN** there's an open alert, because a run takes too long
- **WHEN** an operator resolves it while the run is still going
- **THEN** there's a new alert within 30 seconds

#### Scenario: A busy job fails again
- **GIVEN** an operator has resolved the alert about a job that runs every 10 seconds and keeps failing
- **WHEN** its next run fails
- **THEN** there's a new alert at once, and not only after three failures

### Requirement: Two people don't undo each other's work
Whoever changes an alert SHALL say in which state they've seen it. If it's in another one by now, the server SHALL refuse the change.

#### Scenario: Someone else was faster
- **GIVEN** two operators look at the same open alert
- **WHEN** one of them resolves it, and the other one then acknowledges it
- **THEN** the second answer is `412`, and the alert stays resolved

#### Scenario: Not said at all
- **WHEN** a request to change an alert doesn't say in which state it was seen
- **THEN** the answer is `428`, and nothing changes

#### Scenario: The job fails all the time
- **GIVEN** an operator looks at the alert about a job that fails every 10 seconds
- **WHEN** they acknowledge it after a minute
- **THEN** it works, because only the count has changed, and not the state

### Requirement: List alerts
The server SHALL list the alerts of all environments in which the caller has a role, with the latest one first. People SHALL be able to narrow them down by state, by type, by environment and by app.

#### Scenario: What's wrong right now
- **GIVEN** there are two open alerts, one acknowledged and ten resolved ones
- **WHEN** someone asks for the open ones
- **THEN** they get two, and learn that there are two in total

#### Scenario: An environment without a role
- **GIVEN** someone has a role only in `staging`
- **WHEN** they ask for all alerts, and then for a single one of `production` by its ID
- **THEN** the list has only those of `staging`, and the second answer is `404`

#### Scenario: A viewer
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they open an alert and try to acknowledge it
- **THEN** they can see it, but get `403` for the change

### Requirement: Lose no alert
Once the server has noticed a problem, the alert SHALL open, even if the server stops in between. One alert that can't be stored MUST NOT hold up the others.

#### Scenario: The server stops right after a report
- **GIVEN** the server has stored that a run failed, and stops before it has opened the alert
- **WHEN** it's started again
- **THEN** the alert is there within 5 minutes, without a new report

#### Scenario: Over before anyone saw it
- **GIVEN** the server has noticed a problem, but the alert couldn't be stored yet
- **WHEN** the job works again in the meantime
- **THEN** there's one alert that was opened and resolved right away, so people can see that something happened

#### Scenario: One that never works
- **GIVEN** storing one certain alert fails every time, because of a mistake in the server
- **WHEN** other jobs fail
- **THEN** their alerts open as usual
- **AND** the server tries the first one again, less and less often, and its log says what the problem is
