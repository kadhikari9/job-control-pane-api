# Spec Delta

## Purpose

Records who changed what, and when, so that people can find out later. Entries can be read, but never changed.

## ADDED Requirements

### Requirement: Record every change
Every change that someone makes through the management API SHALL leave exactly one entry. It says who made the change, when, what they did, and in which environment.

#### Scenario: A new token
- **WHEN** `ada@example.com` creates the token `billing-api` for `production`
- **THEN** there's one entry with this address, the time, what was done, the name of the token and the environment

#### Scenario: Every operation
- **GIVEN** all operations of the management API that change something
- **WHEN** each of them is called once
- **THEN** each has left one entry, except `signOut`, because people only end their own sign-in with it

#### Scenario: Something that was already so
- **WHEN** an admin revokes a token that's already revoked
- **THEN** there's no new entry, because nothing has changed

#### Scenario: A change that was refused
- **WHEN** a viewer tries to create a token and gets `403`
- **THEN** there's no entry

### Requirement: Say how it was before
An entry SHALL have every field that changed, with its value before and after. It MUST NOT contain a secret.

#### Scenario: A role is taken away
- **GIVEN** `bo@example.com` is `VIEWER` in `production`
- **WHEN** an admin takes this role away
- **THEN** the entry says whose role it was, which one, and where it counted

#### Scenario: A token stays secret
- **WHEN** an admin creates a token
- **THEN** the entry has its name and its end date, but no part of the token from which it could be used

### Requirement: Lose no entry
Once a change is stored, its entry SHALL be there within 5 seconds. If the server stops in between, or can't write the entry, it SHALL write it later, without anyone's help.

#### Scenario: The server stops right after a change
- **GIVEN** the server has stored a change, and stops before it has written the entry
- **WHEN** it's started again
- **THEN** the entry is there within 5 minutes, once, and with the time of the change instead of the restart

#### Scenario: A change that didn't work
- **WHEN** the database goes away while a change is being stored, and the answer is `503`
- **THEN** there's no entry that says it has happened

#### Scenario: Written, but not noted
- **GIVEN** the server has written an entry, and stops before it has noted that
- **WHEN** it's started again and wants to write the entry once more
- **THEN** there's still only one

### Requirement: Record new apps and jobs
When an instance connects or brings along a job for the first time, the server SHALL record this, with the instance as the one who did it.

#### Scenario: A new app
- **WHEN** an instance registers the new service `billing-api` with three jobs
- **THEN** there's one entry for the instance, with its host name and the version of its connector, and one for each job

#### Scenario: Registering again
- **GIVEN** an instance is registered
- **WHEN** it registers again with the same jobs
- **THEN** there's no new entry

#### Scenario: The next release has one more job
- **GIVEN** `billing-api` is registered with three jobs
- **WHEN** a new instance registers it with these three and a fourth one
- **THEN** there's one entry for the instance and one for the fourth job

### Requirement: Only some may read it
Only an `AUDITOR` and an `ADMIN` SHALL be able to read the trail, and only the entries of their environments. Whatever concerns all environments SHALL be visible only to those who have such a role in all of them.

#### Scenario: An auditor of one environment
- **GIVEN** someone is `AUDITOR` only in `staging`
- **WHEN** they ask for the entries
- **THEN** they see what was changed in `staging`, and how many entries that is in total
- **AND** they see neither changes in `production` nor that an environment was created

#### Scenario: An auditor of all environments
- **GIVEN** someone is `AUDITOR` in all environments
- **WHEN** they ask for the entries
- **THEN** they see all of them

#### Scenario: A viewer
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they ask for the entries
- **THEN** the answer is `403`

### Requirement: Find an entry
The server SHALL list the entries with the latest one first. People SHALL be able to narrow them down by person, by what was done, by environment, by the thing that was changed, and by time. If no start is named, the list begins 30 days ago.

#### Scenario: What happened to a token
- **GIVEN** a token was created by one admin and revoked by another one
- **WHEN** someone asks for the entries about this token
- **THEN** they get both, the revocation first

#### Scenario: What someone did last week
- **WHEN** someone asks for the entries of `ada@example.com` between two points in time
- **THEN** they get only what this person changed in between

#### Scenario: Older than 30 days
- **GIVEN** a role was given 40 days ago
- **WHEN** someone asks for the entries without naming a start
- **THEN** this one isn't among them
- **AND** it is as soon as they name a start that's 50 days ago

#### Scenario: An environment without a role
- **GIVEN** someone is `AUDITOR` only in `staging`
- **WHEN** they ask for the entries of `production`
- **THEN** the list is empty, the same as for an environment that doesn't exist

#### Scenario: The end is before the start
- **WHEN** someone asks for entries from Friday to Monday of the same week
- **THEN** the answer is `400`, and `errors` names the field

### Requirement: Nobody changes the past
Nobody, not even an admin, SHALL be able to change or delete an entry through Jobplane.

#### Scenario: An admin tries it
- **WHEN** an admin sends a `PUT`, `PATCH` or `DELETE` to the address of the trail
- **THEN** the request is refused, and all entries are as before

#### Scenario: The thing is gone
- **GIVEN** a role was given and later taken away
- **WHEN** someone reads the trail
- **THEN** both entries still name the person, the role and the environment
