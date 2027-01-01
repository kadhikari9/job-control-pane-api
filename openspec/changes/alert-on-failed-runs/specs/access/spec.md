# Spec Delta

## MODIFIED Requirements

### Requirement: Roles decide who may do what
Without a role, nobody SHALL see or change anything. A `VIEWER` SHALL only see jobs and what happens with them. An `OPERATOR` can also take care of alerts and jobs. An `AUDITOR` can also see the audit trail and how Jobplane is set up, such as roles and tokens. An `ADMIN` can see and change everything. A role counts only in the environments it was given for, and several roles of a person add up.

#### Scenario: No role yet
- **GIVEN** someone is signed in and has no role
- **WHEN** they call any operation other than `getMe` and `signOut`
- **THEN** the answer is `403` with the code `FORBIDDEN`

#### Scenario: A viewer wants to change something
- **GIVEN** someone is `VIEWER` in `production`
- **WHEN** they create a token for `production`
- **THEN** the answer is `403`, and no token is created

#### Scenario: An operator
- **GIVEN** someone is `OPERATOR` in `production` and has no other role
- **WHEN** they acknowledge an alert of `production`, and then create a token for it
- **THEN** the alert is acknowledged, but the answer for the token is `403`

#### Scenario: An auditor wants to change something
- **GIVEN** someone is `AUDITOR` in all environments
- **WHEN** they create a token, give a role or create an environment
- **THEN** each answer is `403`, and nothing has changed

#### Scenario: An admin of one environment
- **GIVEN** someone is `ADMIN` in `staging` and has no other role
- **WHEN** they create a token for `staging` and then a new environment
- **THEN** they get the token, but `403` for the environment, because that needs the role in all environments

#### Scenario: An environment without a role
- **GIVEN** someone is `ADMIN` in `staging` and has no other role
- **WHEN** they ask for a job of `production`, or create a token for it
- **THEN** the answer is `404`, the same as if the job or the environment didn't exist

#### Scenario: Two roles add up
- **GIVEN** someone is `ADMIN` in `staging`, and a group of theirs is `VIEWER` in all environments
- **WHEN** they're signed in
- **THEN** they can create tokens in `staging`, and see the jobs of all environments

#### Scenario: A role is taken away
- **GIVEN** someone is signed in and has one role
- **WHEN** an admin takes it away
- **THEN** they get `403` after a minute at the latest, although they're still signed in

#### Scenario: Someone joins a group
- **GIVEN** the group `billing-team` has a role
- **WHEN** someone joins this group at the provider
- **THEN** they have the role from their next sign-in on
