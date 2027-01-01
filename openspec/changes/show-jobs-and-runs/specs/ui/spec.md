# Spec Delta

## Purpose

The page on which a team sees all its scheduled jobs, and how their runs went.

## ADDED Requirements

### Requirement: Show all jobs
The page SHALL list all jobs with their environment, app, name and schedule, and with the status and the start of their latest run.

#### Scenario: Some jobs
- **GIVEN** there's a job that failed and one that's running
- **WHEN** someone opens the page
- **THEN** it lists both, with the words "Failed" and "Running", and says when these runs started

#### Scenario: More jobs than fit on one page
- **GIVEN** there are 120 jobs
- **WHEN** someone goes to the next page of the list
- **THEN** they see the next 50 jobs

#### Scenario: No jobs yet
- **WHEN** no app has registered yet
- **THEN** the page explains how to connect the first one

#### Scenario: A job whose runs can't be seen
- **GIVEN** a job was registered with the reason `CLASS_CLOSED`
- **WHEN** someone opens the page
- **THEN** it says that the runs of this job can't be seen, and what to change in the app

### Requirement: Show the runs of a job
When someone opens a job, the page SHALL show its runs, the latest one first, each with its status, start and duration, the computer that ran it, and its error. The job SHALL have an address of its own.

#### Scenario: A run that failed
- **GIVEN** the latest run of a job failed
- **WHEN** someone opens the job
- **THEN** they see the type and the message of the error

#### Scenario: Sharing a job
- **WHEN** someone opens a job and then opens its address in another browser window
- **THEN** that window shows the same job with its runs

#### Scenario: An address with an unknown job
- **WHEN** someone opens the address of a job that doesn't exist
- **THEN** the page says so and offers the list of all jobs

#### Scenario: A job that hasn't run yet
- **WHEN** someone opens a job without runs
- **THEN** the page says that it hasn't run since the app was connected

#### Scenario: An error message that looks like HTML
- **GIVEN** a run failed with the message `<img src=x onerror=alert(1)>`
- **WHEN** someone opens the job
- **THEN** they see exactly this text, and nothing is run

### Requirement: Keep itself up to date
While it's open, the page SHALL show new jobs and runs within 15 seconds, without being reloaded.

#### Scenario: A run ends while the page is open
- **GIVEN** the page shows a job as "Running"
- **WHEN** the run ends
- **THEN** the page shows its new status within 15 seconds

#### Scenario: The server goes away while the page is open
- **WHEN** the server can't be reached any more
- **THEN** the page keeps showing what it has, and says since when this is out of date
- **AND** it goes on by itself once the server is back

#### Scenario: The server can't be reached from the start
- **WHEN** someone opens a job while the database is down
- **THEN** the page says that it can't load the data and that it will try again

### Requirement: Work without a mouse and without colours
Everything on the page SHALL work with the keyboard alone. No information may depend on a colour alone.

#### Scenario: Only a keyboard
- **WHEN** someone uses only the keyboard
- **THEN** they can reach and open every job, and always see where they are

#### Scenario: Someone who can't tell red from green
- **WHEN** someone sees the page without colours
- **THEN** they can still tell failed runs from successful ones
