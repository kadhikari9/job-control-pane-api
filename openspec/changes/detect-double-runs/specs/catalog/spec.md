# Spec Delta

## ADDED Requirements

### Requirement: Say whether a job may overlap
The server SHALL assume that a job should run only once each time, no matter how many copies its app has. An operator SHALL be able to say that it may run on several copies at once.

#### Scenario: Nobody has said anything
- **WHEN** an app registers a job and says nothing about this
- **THEN** the job counts as one that should run only once each time

#### Scenario: It may
- **WHEN** an operator says that a job may run on several copies at once
- **THEN** the job shows this for everyone who can see it, and it counts from then on

#### Scenario: A viewer
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they try to change this
- **THEN** the answer is `403`, and the job stays as it is

### Requirement: Link jobs that do the same work
An operator SHALL be able to give a job a work key: up to 128 lowercase letters, digits, dots, hyphens and underscores. The server SHALL name for each job the others in its environment that have the same key.

#### Scenario: A new app takes over
- **GIVEN** an old and a new app each have a job that books the invoices of the day
- **WHEN** an operator gives both jobs the key `close-day`
- **THEN** each of them names the other one and its app

#### Scenario: A key that can't be used
- **WHEN** an operator sends the key `Close Day!`
- **THEN** the answer is `400`, `errors` names the field, and nothing changes

#### Scenario: No longer linked
- **GIVEN** two jobs have the same key, and neither has it from its app's code
- **WHEN** an operator sends `null` for the key of one of them
- **THEN** neither names the other one any more

### Requirement: Use the settings from the app's code
What an app says about a job when it registers SHALL count for every setting that nobody has changed in Jobplane. What someone sets in Jobplane SHALL count before that, until they take it away. The server SHALL say for each setting where it comes from.

#### Scenario: Only the code says something
- **WHEN** an app registers a job with an owner and a longest time
- **THEN** the job has both, and says that they come from the app

#### Scenario: Someone decides differently
- **GIVEN** the code says that a run may take 10 minutes
- **WHEN** an operator says 30, and the app is deployed again after that
- **THEN** it's still 30 minutes

#### Scenario: Back to the code
- **GIVEN** the code says 10 minutes, and an operator has set 30
- **WHEN** someone sends `null` for this setting
- **THEN** it's 10 minutes again

#### Scenario: The next release says something else
- **GIVEN** the code says 10 minutes, and nobody has changed that in Jobplane
- **WHEN** the next release says 20
- **THEN** it's 20 minutes
