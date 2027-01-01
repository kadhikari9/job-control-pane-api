# Spec Delta

## Purpose

Knows which environments, apps, running copies and jobs there are. Apps keep it up to date themselves, by registering.

## ADDED Requirements

### Requirement: Create an environment
The server SHALL create an environment on request, under a name that no other environment has.

#### Scenario: A new environment
- **WHEN** someone creates the environment `production`
- **THEN** the answer is `201`, and tokens can be created for it

#### Scenario: The name is taken
- **GIVEN** the environment `production` exists
- **WHEN** someone creates another one with this name
- **THEN** the answer is `409` with the code `ALREADY_EXISTS`

#### Scenario: Two people at the same moment
- **WHEN** two requests create the environment `production` at the same time
- **THEN** one of them gets `201` and the other one `409`

#### Scenario: A name that isn't allowed
- **WHEN** someone creates an environment called `Production EU`
- **THEN** the answer is `400`, and `errors` names the field `name`

### Requirement: Register an app and its jobs
When an instance registers, the server SHALL store its service, the instance and its jobs, and SHALL answer with an ID for the instance. Instances that name the same service share its jobs.

#### Scenario: The first instance of an app
- **GIVEN** Jobplane doesn't know the service `billing-api`
- **WHEN** an instance registers it with three jobs
- **THEN** the answer is `200` with an `agentId` and without warnings
- **AND** the list of jobs shows all three with their names and schedules

#### Scenario: A second copy of the app
- **GIVEN** one instance of `billing-api` is registered
- **WHEN** another instance registers the same service and the same jobs
- **THEN** it gets an `agentId` of its own
- **AND** the list still shows each job once

#### Scenario: Two copies start at the same moment
- **WHEN** two instances register a new service with the same jobs at the same time
- **THEN** both get `200`, and each job exists once

#### Scenario: An app without jobs
- **WHEN** an instance registers with an empty list of jobs
- **THEN** the answer is `200`

### Requirement: Register again
When an instance registers again, the server SHALL answer with the same `agentId` and bring the jobs up to date. A job that's no longer in the list SHALL stay, together with its runs.

#### Scenario: Nothing has changed
- **WHEN** an instance sends the same registration twice
- **THEN** it gets the same `agentId` both times, and no job exists twice

#### Scenario: A new release changes a job
- **GIVEN** a job runs every 5 minutes and already has some runs
- **WHEN** an instance of the next release registers it with another name and another schedule
- **THEN** the list shows the new name and the new schedule
- **AND** the job still has its earlier runs

#### Scenario: A new release drops a job
- **GIVEN** a job already has some runs
- **WHEN** an instance registers the service without this job
- **THEN** the job and its runs can still be seen

### Requirement: One bad job doesn't cost the others
The server SHALL leave out only what it can't use, store everything else, and name each problem in `warnings`.

#### Scenario: A job without a name
- **WHEN** the second of three jobs in a registration has no `displayName`
- **THEN** the answer is `200`, and the first and the third job are stored
- **AND** there's a warning with the `index` 1 and the code `INVALID_JOB`

#### Scenario: The same key twice
- **WHEN** two jobs in a registration have the same key
- **THEN** the first one is stored, and a warning names the second one as `INVALID_JOB`

#### Scenario: A kind of schedule that the server doesn't know
- **WHEN** a job has a schedule of the kind `SOLAR`
- **THEN** the job is stored without a schedule, and there's a warning with the code `UNKNOWN_SCHEDULE`

#### Scenario: A kind of job that the server doesn't know
- **WHEN** a job has the `sourceType` `PYTHON_APSCHEDULER`
- **THEN** it's stored under this name, and there's no warning
