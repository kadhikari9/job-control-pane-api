# Spec Delta

## ADDED Requirements

### Requirement: Sign someone out everywhere
An admin of all environments SHALL be able to end all sign-ins of a person at once. For that, they only need the person's email address.

#### Scenario: Two computers
- **GIVEN** `bo@example.com` is signed in on two computers
- **WHEN** an admin of all environments calls `endSignIns` with this address
- **THEN** the answer is `204`, and the next request from both computers gets `401`

#### Scenario: Coming back
- **GIVEN** an admin has signed someone out
- **WHEN** this person signs in again, and their account at the provider still works
- **THEN** they're signed in, because only the provider can lock an account

#### Scenario: Someone who isn't signed in
- **WHEN** an admin signs out an address that nobody is signed in with
- **THEN** the answer is `204` too, because there's no sign-in left to end

#### Scenario: An admin of one environment
- **GIVEN** someone is `ADMIN` only in `staging`
- **WHEN** they call `endSignIns`
- **THEN** the answer is `403`, and everyone is still signed in

## MODIFIED Requirements

### Requirement: Roles decide who may do what
Without a role, nobody SHALL see or change anything. A `VIEWER` SHALL only see jobs and what happens with them. An `AUDITOR` can also see the audit trail and how Jobplane is set up, such as roles and tokens. An `ADMIN` can see and change everything. A role counts only in the environments it was given for, and several roles of a person add up.

#### Scenario: No role yet
- **GIVEN** someone is signed in and has no role
- **WHEN** they call any operation other than `getMe` and `signOut`
- **THEN** the answer is `403` with the code `FORBIDDEN`

#### Scenario: A viewer wants to change something
- **GIVEN** someone is `VIEWER` in `production`
- **WHEN** they create a token for `production`
- **THEN** the answer is `403`, and no token is created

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

### Requirement: List and take away roles
Admins and auditors SHALL see who has which role in their environments, and which roles count in all of them. An admin SHALL be able to take away every role that they could give.

#### Scenario: Who has a role
- **GIVEN** someone is `ADMIN` only in `staging`
- **WHEN** they list the roles
- **THEN** they see the roles for `staging` and for all environments, with who gave them and when
- **AND** the admins from the settings are among them, marked as such
- **AND** the roles for other environments aren't

#### Scenario: An auditor
- **GIVEN** someone is `AUDITOR` only in `staging`
- **WHEN** they list the roles and then want to take one away
- **THEN** they see the same roles as an admin of `staging`, but get `403` for taking one away

#### Scenario: Taking a role away
- **WHEN** an admin takes away a role
- **THEN** the answer is `204`, and it's no longer in the list

#### Scenario: A role that counts everywhere
- **GIVEN** someone is `ADMIN` only in `staging`
- **WHEN** they take away a role for all environments
- **THEN** the answer is `403`, and the role stays

### Requirement: List and revoke tokens
Admins and auditors SHALL see the tokens of their environments. An admin SHALL be able to revoke each of them. From the next request on, a revoked token MUST NOT work any more.

#### Scenario: Which tokens there are
- **WHEN** an admin lists the tokens
- **THEN** each one has its name and its first characters, and says who created it and when, when it was last used, and when it ends or was revoked
- **AND** no answer contains a whole token

#### Scenario: An auditor
- **GIVEN** someone is `AUDITOR` in `production`
- **WHEN** they list the tokens and then want to revoke one
- **THEN** they see the tokens of `production`, but get `403` for revoking one

#### Scenario: Revoking a token
- **GIVEN** two apps report with different tokens
- **WHEN** an admin revokes the first token
- **THEN** the next request with it gets `401`
- **AND** the other app can go on reporting

#### Scenario: Revoking it again
- **WHEN** an admin revokes a token that's already revoked
- **THEN** the answer is `204`, and the list still shows when it was revoked first

#### Scenario: A token of another environment
- **GIVEN** someone is `ADMIN` only in `staging`
- **WHEN** they revoke a token of `production`
- **THEN** the answer is `404`, and the token still works
