# Spec Delta

## Purpose

Answers what people want to know about their jobs: which ones there are, when they last ran, and how it went.

## ADDED Requirements

### Requirement: List all jobs with their latest run
The server SHALL list the jobs of all environments, each with the run that started last. It SHALL return a single job by its ID with the same data.

#### Scenario: Jobs of several apps
- **GIVEN** apps in `staging` and `production` have registered jobs
- **WHEN** someone asks for the list of jobs
- **THEN** it has all of them, sorted by environment, then by service, then by name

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
- **WHEN** someone asks for a job with an ID that doesn't exist
- **THEN** the answer is `404`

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
- **WHEN** someone asks for the runs of a job that doesn't exist
- **THEN** the answer is `404`, and not an empty list
