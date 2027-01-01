# Spec Delta

## ADDED Requirements

### Requirement: List environments
The server SHALL list the environments in which the caller has a role, sorted by name. The list MUST NOT hint at any others.

#### Scenario: A role in all environments
- **GIVEN** there are the environments `staging` and `production`
- **WHEN** someone with a role in all environments asks for the list
- **THEN** it has `production` first, and then `staging`

#### Scenario: A role in one environment
- **GIVEN** there are the environments `staging` and `production`
- **WHEN** someone who has a role only in `staging` asks for the list
- **THEN** it has only `staging`, and says that there's one in total

#### Scenario: No environment yet
- **WHEN** an admin of a new server asks for the list
- **THEN** it's empty

## MODIFIED Requirements

### Requirement: Create an environment
An admin of all environments SHALL be able to create another one, under a name that no other environment has.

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
