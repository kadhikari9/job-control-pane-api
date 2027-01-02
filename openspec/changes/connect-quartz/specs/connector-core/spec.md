# Spec Delta

## ADDED Requirements

### Requirement: Keep the list of jobs up to date
If an app adds, changes or deletes a job while it's running, the connector SHALL tell the server within 2 minutes. If it can't find out which jobs there are, it MUST NOT take that for an empty list.

#### Scenario: A new job that starts at once
- **GIVEN** an app is running
- **WHEN** it adds a job that starts at once
- **THEN** the server gets to know the job before it gets the first run, so this run is in the list too

#### Scenario: The app's database is away
- **GIVEN** an app keeps its jobs in a database
- **WHEN** nobody can reach this database for ten minutes
- **THEN** the connector keeps to the list that it has, and no job disappears from Jobplane

#### Scenario: Too many jobs
- **WHEN** an app has 2,500 jobs
- **THEN** 2,000 of them are registered, the same ones each time, and the app's log says how many were left out
