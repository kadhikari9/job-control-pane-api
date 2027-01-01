# Spec Delta

## ADDED Requirements

### Requirement: Sign in and come back
Whoever opens the page without being signed in SHALL be sent to the identity provider, and SHALL then come back to the address they wanted.

#### Scenario: A link to a job
- **GIVEN** someone isn't signed in
- **WHEN** they open the address of a job and sign in
- **THEN** they see this job

#### Scenario: Still signed in at the provider
- **GIVEN** someone is still signed in at the provider, for example because of another app
- **WHEN** they open Jobplane
- **THEN** they're in without typing anything

#### Scenario: The sign-in ends while the page is open
- **GIVEN** the page shows a job
- **WHEN** the sign-in has ended and the page asks for new data
- **THEN** the person is sent to sign in again, and comes back to this job

#### Scenario: Signing in leads nowhere
- **GIVEN** a browser refuses the session cookie
- **WHEN** someone comes back from the provider and still isn't signed in
- **THEN** the page says that signing in didn't work, and doesn't send them back and forth forever

### Requirement: Say why signing in didn't work
When a sign-in has failed, the page SHALL say in plain words what went wrong and what helps, and SHALL offer to try again.

#### Scenario: The provider can't be reached
- **WHEN** a sign-in has failed because the provider can't be reached
- **THEN** the page says so, and that it isn't the person's fault

#### Scenario: Something is wrong with the account
- **WHEN** a sign-in has failed because the account has no email address, or one that isn't verified
- **THEN** the page says which of the two it is, and that it has to be put right at the provider
- **AND** it says how to use another account: sign out at the provider first

#### Scenario: An address that someone made up
- **WHEN** someone opens the page for failed sign-ins with a reason that doesn't exist
- **THEN** the page says only that signing in didn't work, and shows nothing of the made-up reason

### Requirement: Show who's signed in
The page SHALL show who is signed in, and SHALL let them sign out.

#### Scenario: Signing out
- **WHEN** someone signs out
- **THEN** they're signed out in Jobplane and at the provider, and the page says so
- **AND** the "back" button of the browser doesn't show any jobs

#### Scenario: The provider can't be reached
- **GIVEN** the provider can't be reached, and Jobplane doesn't know yet how to sign out there
- **WHEN** someone signs out
- **THEN** they're signed out in Jobplane, and the page says that they may still be signed in at the provider

#### Scenario: Two tabs
- **GIVEN** someone has Jobplane open in two tabs
- **WHEN** they sign out in one of them
- **THEN** the other one asks them to sign in, as soon as it wants new data

### Requirement: Help someone without a role
Someone who's signed in and has no role SHALL see which account they're using and which groups it's in, so they can ask an admin for a role.

#### Scenario: No role yet
- **WHEN** someone without a role signs in
- **THEN** the page says that they need a role, and shows their email address and their groups

#### Scenario: An admin gives them a role
- **GIVEN** someone has this page open
- **WHEN** an admin gives them a role
- **THEN** the page shows the jobs without being reloaded

### Requirement: Set up environments in the browser
Admins SHALL find pages for environments, tokens and roles. The page MUST NOT offer them anything that the server would refuse.

#### Scenario: The first environment
- **GIVEN** a new server without environments
- **WHEN** an admin creates the environment `production` on the page
- **THEN** it's in the list, and the page offers to create a token for it

#### Scenario: A name that isn't allowed
- **WHEN** an admin enters `Production EU` as the name
- **THEN** the page says at the field which characters are allowed, and keeps what was typed

#### Scenario: An admin of one environment
- **GIVEN** someone is `ADMIN` only in `staging`
- **WHEN** they open the pages for setting up
- **THEN** they can create tokens and give roles for `staging`
- **AND** the page offers neither a new environment nor a role for all environments

#### Scenario: Someone who isn't an admin
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they open the address of one of these pages
- **THEN** the page says that only admins can use it, and there's no link to it anywhere

### Requirement: Create and revoke tokens in the browser
The page SHALL show a new token once, with everything that an app needs to use it. Before it revokes one, it SHALL ask.

#### Scenario: A new token
- **WHEN** an admin creates a token on the page
- **THEN** they see it together with the settings for the app, and can copy both
- **AND** the page says that it can't show the token again

#### Scenario: Coming back later
- **GIVEN** the page has shown a new token
- **WHEN** the admin goes to another page and comes back
- **THEN** only the first characters of the token can be seen

#### Scenario: Revoking a token
- **WHEN** an admin clicks on "Revoke"
- **THEN** the page names the token and says when it was last used, so nobody cuts off a working app by mistake
- **AND** the token is revoked only after they've confirmed it

#### Scenario: A token that no longer works
- **WHEN** a token has run out or was revoked
- **THEN** the list says so in words, and since when

### Requirement: Give and take away roles in the browser
The page SHALL list who has which role, and SHALL let admins add a role and take one away.

#### Scenario: A new role
- **WHEN** an admin chooses a person or a group, a role and an environment
- **THEN** the role is in the list
- **AND** it counts in all environments only if the admin has chosen exactly that

#### Scenario: The role exists already
- **WHEN** an admin gives a role that this person already has there
- **THEN** the page says so, and keeps what was typed

#### Scenario: Taking a role away
- **WHEN** an admin clicks on "Remove" at a role
- **THEN** the page names the person or group, the role and the environment, and asks first
- **AND** it warns them if it's a role of their own

#### Scenario: An admin from the settings
- **WHEN** the list shows an admin from the settings
- **THEN** it says that this can be changed only in the settings, and has no "Remove" there

## MODIFIED Requirements

### Requirement: Show all jobs
The page SHALL list all jobs that the person may see, with their environment, app, name and schedule, and with the status and the start of their latest run.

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
- **THEN** the page explains to an admin how to connect the first one, and leads to the pages for environments and tokens
- **AND** everyone else learns that there are no jobs yet, and that an admin can connect an app

#### Scenario: A job whose runs can't be seen
- **GIVEN** a job was registered with the reason `CLASS_CLOSED`
- **WHEN** someone opens the page
- **THEN** it says that the runs of this job can't be seen, and what to change in the app
