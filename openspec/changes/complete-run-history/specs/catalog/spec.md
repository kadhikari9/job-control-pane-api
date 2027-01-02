# Spec Delta

## ADDED Requirements

### Requirement: Change an environment
An admin of all environments SHALL be able to change the name of an environment that's shown, and whether it's production. Its `name` SHALL stay the same, because scripts and webhooks rely on it.

#### Scenario: It's production after all
- **GIVEN** the environment `live` was created as one that isn't production
- **WHEN** an admin changes that
- **THEN** viewers can't read its job logs any more, from the next request on

#### Scenario: Only one of the two
- **GIVEN** an environment is production
- **WHEN** an admin changes only the name that's shown
- **THEN** it's still production

#### Scenario: An admin of one environment only
- **GIVEN** someone is `ADMIN` only in `staging`
- **WHEN** they want to change `staging`
- **THEN** the answer is `403`, and nothing changes

### Requirement: Delete an environment that nobody has used
An admin of all environments SHALL be able to delete an environment, as long as nothing has ever belonged to it.

#### Scenario: A typo
- **GIVEN** an admin has just created the environment `prodution`
- **WHEN** they delete it
- **THEN** the answer is `204`, and the environment is gone

#### Scenario: It has been used
- **GIVEN** a token was created for `staging`, and revoked again
- **WHEN** an admin wants to delete `staging`
- **THEN** the answer is `409` with the code `ENVIRONMENT_IN_USE`, and nothing is deleted

#### Scenario: Someone uses it at the same moment
- **WHEN** one admin deletes an environment while another one creates a token for it
- **THEN** only one of the two works, and there's never a token without an environment

## MODIFIED Requirements

### Requirement: Create an environment
An admin of all environments SHALL be able to create another one, under a name that no other environment has. They SHALL also say how it's shown to people, and whether it's production.

#### Scenario: A new environment
- **WHEN** an admin of all environments creates the environment `production`
- **THEN** the answer is `201`, and tokens can be created for it

#### Scenario: The name is taken
- **GIVEN** the environment `production` exists
- **WHEN** an admin creates another one with this name
- **THEN** the answer is `409` with the code `ALREADY_EXISTS`

#### Scenario: Two people at the same moment
- **WHEN** two requests create the environment `production` at the same time
- **THEN** one of them gets `201` and the other one `409`

#### Scenario: A name that isn't allowed
- **WHEN** an admin creates an environment called `Production EU`
- **THEN** the answer is `400`, and `errors` names the field `name`

#### Scenario: An admin of one environment only
- **GIVEN** someone is `ADMIN` only in `staging`
- **WHEN** they create an environment
- **THEN** the answer is `403`, and there's no new environment

#### Scenario: Nothing is said about production
- **WHEN** an admin creates an environment and doesn't say whether it's production
- **THEN** the answer is `400`, and `errors` names the field, because it decides who can read job logs
