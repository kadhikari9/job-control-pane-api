# Spec Delta

## MODIFIED Requirements

### Requirement: List all jobs with their latest run
The server SHALL list the jobs of all environments in which the caller has a role, each with the run that started last. It SHALL return a single job by its ID with the same data.

#### Scenario: Jobs of several apps
- **GIVEN** apps in `staging` and `production` have registered jobs
- **WHEN** someone with a role in both asks for the list of jobs
- **THEN** it has all of them, sorted by environment, then by service, then by name

#### Scenario: Jobs of an environment without a role
- **GIVEN** there are 3 jobs in `staging` and 5 in `production`
- **WHEN** someone who has a role only in `staging` asks for the list of jobs
- **THEN** it has the 3 jobs of `staging`, and says that there are 3 in total

#### Scenario: A job that hasn't run yet
- **WHEN** a job has no runs
- **THEN** it's in the list, and its `lastRun` is `null`

#### Scenario: Several copies of an app
- **GIVEN** one copy started a run at 10:00 that's still going
- **AND** another copy started one at 10:01 that succeeded at 10:02
- **WHEN** someone asks for the job
- **THEN** its `lastRun` is the one from 10:01

#### Scenario: A job whose runs can't be seen
- **GIVEN** a job was registered with the reason `CLASS_CLOSED`
- **WHEN** someone asks for the job
- **THEN** it has this reason in `untrackedReason`

#### Scenario: Unknown job
- **WHEN** someone asks for a job that doesn't exist, or that belongs to an environment in which they have no role
- **THEN** the answer is `404`, and doesn't say which of the two it is

### Requirement: List the runs of a job
The server SHALL list the runs of a job, with the one that started last at the top. Each has its status, start, end and duration, the computer that ran it, and the error if there was one.

#### Scenario: A few runs
- **GIVEN** a job ran on Monday and failed on Tuesday, and is running right now
- **WHEN** someone asks for its runs
- **THEN** the list starts with the one that's going, which has no end and no duration yet
- **AND** the failed one follows with its error, and then the one from Monday

#### Scenario: No runs yet
- **WHEN** someone asks for the runs of a job that hasn't run
- **THEN** the list is empty

#### Scenario: Unknown job
- **WHEN** someone asks for the runs of a job that doesn't exist, or that belongs to an environment in which they have no role
- **THEN** the answer is `404`, and not an empty list
