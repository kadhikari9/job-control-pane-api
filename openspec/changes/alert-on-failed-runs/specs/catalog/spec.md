# Spec Delta

## ADDED Requirements

### Requirement: Change the settings of a job
An operator SHALL be able to say who a job belongs to, and how long a run of it may take. A change SHALL touch only what the request names. What people have set belongs to Jobplane, so an app MUST NOT overwrite it when it registers again.

#### Scenario: A longest time
- **WHEN** an operator says that a run of a job may take 30 minutes
- **THEN** the job shows this for everyone who can see it, and it counts at once, also for a run that's already going

#### Scenario: One after the other
- **GIVEN** a job has an owner
- **WHEN** someone sets only how long a run may take
- **THEN** the job still has its owner

#### Scenario: Taking a setting away
- **GIVEN** a job has a longest time
- **WHEN** someone sends `null` for it
- **THEN** the job has none any more

#### Scenario: A new release
- **GIVEN** a job has an owner and a longest time
- **WHEN** the next release of the app registers this job with another schedule
- **THEN** both settings are still there

#### Scenario: A time that makes no sense
- **WHEN** someone says that a run may take 0 seconds
- **THEN** the answer is `400`, `errors` names the field, and nothing changes

#### Scenario: A viewer
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they change a setting of a job
- **THEN** the answer is `403`, and the job stays as it is
