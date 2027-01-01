# Spec Delta

## ADDED Requirements

### Requirement: Show the audit trail
The page SHALL show the entries that the person may read, the latest first, as sentences that anyone understands.

#### Scenario: What has happened
- **WHEN** an auditor opens the audit trail
- **THEN** each line says who did what, when and where, for example that `ada@example.com` made the group `billing-team` a `VIEWER` in `production`

#### Scenario: Details of an entry
- **WHEN** someone opens an entry
- **THEN** they see every changed field before and after

#### Scenario: Narrowing it down
- **WHEN** someone narrows the list down to one person and one week
- **THEN** it has only these entries
- **AND** the page's address has the same choice in it, so they can send it to someone else

#### Scenario: Nothing found
- **WHEN** no entry fits
- **THEN** the page says so, names the time it has looked at, and offers a longer one

#### Scenario: Someone who may not read it
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they open the address of the audit trail
- **THEN** the page says that only auditors and admins can read it, and there's no link to it anywhere

### Requirement: Sign someone out in the browser
The page SHALL let an admin of all environments sign someone out everywhere. It SHALL say what this does and what it doesn't.

#### Scenario: A lost laptop
- **WHEN** an admin enters `bo@example.com` and confirms it
- **THEN** the page says that this person is signed out everywhere
- **AND** it says that they can sign in again until their account is locked at the identity provider

#### Scenario: Their own address
- **WHEN** an admin enters their own address
- **THEN** the page warns them first that this ends their own sign-in too

#### Scenario: An admin of one environment
- **GIVEN** someone is `ADMIN` only in `staging`
- **WHEN** they open the pages for setting up
- **THEN** none of them offers to sign someone out

## MODIFIED Requirements

### Requirement: Set up environments in the browser
Admins SHALL find pages for environments, tokens and roles. Auditors SHALL see tokens and roles there too, but without the buttons. The page MUST NOT offer anyone anything that the server would refuse.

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

#### Scenario: An auditor
- **GIVEN** someone is `AUDITOR` in `production`
- **WHEN** they open the pages for tokens and roles
- **THEN** they see the lists for `production`, without any button that changes something

#### Scenario: Someone who isn't an admin
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they open the address of one of these pages
- **THEN** the page says that only admins and auditors can use it, and there's no link to it anywhere
