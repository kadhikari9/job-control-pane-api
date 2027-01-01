# Spec Delta

## ADDED Requirements

### Requirement: Sign in with an account of the organization
People SHALL sign in through the identity provider that the settings name. The server MUST NOT ask for a password. It knows everyone by the email address that the provider sends, in small letters.

#### Scenario: Signing in
- **GIVEN** the provider has the account `Ada@Example.com` in the group `billing-team`
- **WHEN** someone signs in with it
- **THEN** `getMe` answers with the address `ada@example.com`, the group `billing-team` and the roles of this person

#### Scenario: Not signed in
- **WHEN** someone who isn't signed in calls an operation under `/api/v1/`, no matter whether it reads or changes something
- **THEN** the answer is `401` with the code `UNAUTHENTICATED`, and nothing is read or changed
- **AND** the server stores nothing about the request, so strangers can't fill the database this way

#### Scenario: What the browser gets
- **WHEN** someone has signed in
- **THEN** their browser has a session cookie that no script can read, and none of the provider's tokens

#### Scenario: A cookie from before the sign-in
- **GIVEN** someone else knows the session cookie that a browser had before the sign-in
- **WHEN** the person at this browser has signed in
- **THEN** the old cookie gets nobody in

#### Scenario: An address that nobody has checked
- **GIVEN** the provider says that the account's email address isn't verified
- **WHEN** someone signs in with it
- **THEN** they don't get in, because the address could be someone else's, and they learn why

#### Scenario: An account without an email address
- **WHEN** the provider sends no email address
- **THEN** the person doesn't get in and learns why, and the server's log says what was missing

#### Scenario: Someone cancels
- **WHEN** someone cancels at the provider
- **THEN** they aren't signed in, and can try again

#### Scenario: Names stay out of the log
- **WHEN** people sign in, and others don't get in
- **THEN** the server's log contains no email address, no token and no code from the provider

### Requirement: A sign-in ends
A sign-in SHALL end when the person signs out, after 30 minutes without a request, and after 8 hours at the latest. After that, its cookie MUST NOT get anybody in.

#### Scenario: Signing out
- **GIVEN** someone is signed in
- **WHEN** they call `signOut`
- **THEN** the answer says where the browser has to go to sign out at the provider too
- **AND** the next request with the same cookie gets `401`

#### Scenario: Signing out too late
- **GIVEN** a sign-in has ended while the page was still open
- **WHEN** the person calls `signOut`
- **THEN** it isn't an error, and the answer leads to the page that says they're signed out

#### Scenario: Half an hour without a request
- **GIVEN** the last request of a person was 31 minutes ago
- **WHEN** they make another one
- **THEN** the answer is `401`

#### Scenario: A page that's open all day
- **GIVEN** someone signed in more than 8 hours ago, and their page has sent requests all the time
- **WHEN** it sends the next one
- **THEN** the answer is `401`

#### Scenario: The server starts again
- **GIVEN** someone is signed in
- **WHEN** the server is started again
- **THEN** they're still signed in

#### Scenario: A sign-in that can't be read any more
- **GIVEN** the server can't read what it has stored about a sign-in, for example after an upgrade
- **WHEN** this person makes a request
- **THEN** the answer is `401`, so that signing in again helps

### Requirement: Only new sign-ins need the identity provider
While the provider can't be reached, the server SHALL start as usual and go on working for connectors and for everyone who's signed in. Once the provider is back, new sign-ins SHALL work again without a restart.

#### Scenario: Someone is already signed in
- **GIVEN** someone is signed in
- **WHEN** the provider can't be reached
- **THEN** they can go on working, and they can sign out
- **AND** connectors can report jobs and runs

#### Scenario: The server starts during the outage
- **GIVEN** the provider accepts connections but doesn't answer
- **WHEN** the server starts and someone wants to sign in
- **THEN** the server is ready as usual, and its log says that the provider can't be reached
- **AND** the person learns the same within 10 seconds

#### Scenario: Several people at once
- **GIVEN** the provider accepts connections but doesn't answer
- **WHEN** five people want to sign in at the same moment
- **THEN** each of them learns within 10 seconds that the provider can't be reached

#### Scenario: The provider goes away in the middle of a sign-in
- **WHEN** someone has entered their password, and the provider then stops answering
- **THEN** they learn within 10 seconds that the provider can't be reached

#### Scenario: The provider is back
- **GIVEN** a sign-in has failed because the provider couldn't be reached
- **WHEN** the provider is back, and the person tries again
- **THEN** they're signed in

### Requirement: Roles decide who may do what
Without a role, nobody SHALL see or change anything. A `VIEWER` SHALL only see things, and an `ADMIN` can change them too. A role counts only in the environments it was given for, and several roles of a person add up.

#### Scenario: No role yet
- **GIVEN** someone is signed in and has no role
- **WHEN** they call any operation other than `getMe` and `signOut`
- **THEN** the answer is `403` with the code `FORBIDDEN`

#### Scenario: A viewer wants to change something
- **GIVEN** someone is `VIEWER` in `production`
- **WHEN** they create a token for `production`
- **THEN** the answer is `403`, and no token is created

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

### Requirement: The first admins come from the settings
The settings SHALL name at least one person. Everyone they name is `ADMIN` in all environments, for as long as they're named there.

#### Scenario: A new server
- **GIVEN** the settings of a new server name `Admin@Example.com`
- **WHEN** `admin@example.com` signs in
- **THEN** `getMe` says that they're `ADMIN` in all environments, and they can create the first one

#### Scenario: Nobody is named
- **WHEN** the settings name nobody
- **THEN** the server doesn't start, and the message names the setting

#### Scenario: Someone is taken off the list
- **GIVEN** someone was an admin only because of the settings
- **WHEN** the server is started again without their name there
- **THEN** they have no role any more, even if they're still signed in

### Requirement: Give a role
An admin SHALL be able to give a role to a person or a group, in every environment in which they're admin themselves. Only an admin of all environments SHALL be able to give a role that counts in all of them.

#### Scenario: A role for a person
- **GIVEN** `bo@example.com` is signed in and has no role
- **WHEN** an admin makes `Bo@Example.com` a `VIEWER` in `production`
- **THEN** the answer is `201`
- **AND** this person sees the jobs of `production` after a minute at the latest

#### Scenario: A role for a group
- **WHEN** an admin of all environments makes the group `billing-team` a `VIEWER` in all of them
- **THEN** everyone whom the provider puts in this group sees the jobs of all environments

#### Scenario: The same role twice
- **WHEN** an admin gives a role that this person or group already has in this environment
- **THEN** the answer is `409` with the code `ALREADY_EXISTS`

#### Scenario: No environment named
- **WHEN** a request for a new role names no environment
- **THEN** the answer is `400`, so nobody gets a role everywhere by mistake

#### Scenario: More than the admin has
- **GIVEN** someone is `ADMIN` only in `staging`
- **WHEN** they give a role for all environments
- **THEN** the answer is `403`, and nobody has a new role

### Requirement: List and take away roles
An admin SHALL see who has which role in their environments, and which roles count in all of them. They SHALL be able to take away every role that they could give.

#### Scenario: Who has a role
- **GIVEN** someone is `ADMIN` only in `staging`
- **WHEN** they list the roles
- **THEN** they see the roles for `staging` and for all environments, with who gave them and when
- **AND** the admins from the settings are among them, marked as such
- **AND** the roles for other environments aren't

#### Scenario: Taking a role away
- **WHEN** an admin takes away a role
- **THEN** the answer is `204`, and it's no longer in the list

#### Scenario: A role that counts everywhere
- **GIVEN** someone is `ADMIN` only in `staging`
- **WHEN** they take away a role for all environments
- **THEN** the answer is `403`, and the role stays

### Requirement: List and revoke tokens
An admin SHALL see the tokens of their environments and SHALL be able to revoke each of them. From the next request on, a revoked token MUST NOT work any more.

#### Scenario: Which tokens there are
- **WHEN** an admin lists the tokens
- **THEN** each one has its name and its first characters, and says who created it and when, when it was last used, and when it ends or was revoked
- **AND** no answer contains a whole token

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

### Requirement: Every operation says who may use it
The server SHALL start only if each operation of the management API says who may use it. It SHALL refuse every address that has no rule at all.

#### Scenario: A forgotten rule
- **GIVEN** a new operation doesn't say who may use it
- **WHEN** the server starts
- **THEN** it stops again, and the message names the operation

#### Scenario: An address without a rule
- **WHEN** an admin calls an address that the server has no rule for
- **THEN** the request is refused, because nobody has said who may use it

### Requirement: Encrypted, or only on the same computer
The settings SHALL name the address under which people open Jobplane. It MUST start with `https://`, and so does the address of the identity provider. Only for trying it out, both can be on `http://localhost`. The server then accepts connections only from the computer it runs on, unless the settings name another address to listen on.

#### Scenario: For a team
- **GIVEN** the address is `https://jobplane.example.com`, and something in front of the server does the encryption
- **WHEN** someone opens it on another computer and signs in
- **THEN** they come back to this address, and are signed in

#### Scenario: For trying it out
- **GIVEN** the address is `http://localhost:8080`
- **WHEN** another computer in the network connects to the server's port
- **THEN** the connection is refused

#### Scenario: An address without encryption
- **WHEN** the address is `http://jobplane.example.com`
- **THEN** the server doesn't start, and the message says what the address has to look like

#### Scenario: A provider without encryption
- **WHEN** the address of the identity provider is `http://login.example.com`
- **THEN** the server doesn't start, because it would send its secret there unencrypted

#### Scenario: Cookies
- **GIVEN** the address starts with `https://`
- **WHEN** someone signs in
- **THEN** the browser sends Jobplane's cookies only over HTTPS, and only to this address

## MODIFIED Requirements

### Requirement: Create a token for connectors
An admin of an environment SHALL be able to create a token for it, with or without an end date. The server SHALL show the token only in the answer to that request. It MUST NOT keep anything from which the token could be read.

#### Scenario: A new token
- **GIVEN** the environment `production` exists
- **WHEN** an admin creates a token for it with the name `billing-api`
- **THEN** the answer is `201` and contains a token that starts with `jp_agt_`
- **AND** a connector can register with it at once

#### Scenario: The token isn't kept
- **WHEN** a token has been created
- **THEN** neither the database nor the server's log contains it
- **AND** only its first characters are kept, so that people can tell tokens apart

#### Scenario: Two tokens with the same name
- **WHEN** an admin creates two tokens with the same name for the same environment
- **THEN** they're different, and both work

#### Scenario: Unknown environment
- **WHEN** someone creates a token for an environment that doesn't exist
- **THEN** the answer is `404`, and no token is created

#### Scenario: An end date in the past
- **WHEN** an admin creates a token whose `expiresAt` is over already
- **THEN** the answer is `400`, and `errors` names the field `expiresAt`

### Requirement: Connectors need a valid token
The server SHALL answer `401` to every request under `/connect/` that has no valid token, and MUST NOT store anything from it. A token that has run out or was revoked isn't valid.

#### Scenario: No token
- **WHEN** an instance registers without a token
- **THEN** the answer is `401` with the code `UNAUTHENTICATED`
- **AND** no service, instance or job is stored

#### Scenario: An invented token
- **WHEN** an instance registers with a token that the server never created
- **THEN** the answer is the same as for a missing token, so nobody learns more about it

#### Scenario: A token that has run out
- **GIVEN** an app reports with a token that has an end date
- **WHEN** this time is over
- **THEN** its next request gets `401`

#### Scenario: A cookie instead of a token
- **GIVEN** someone is signed in as an admin
- **WHEN** their browser calls an address under `/connect/`
- **THEN** the answer is `401`, because only tokens count there

### Requirement: Other websites can't use the server
A page of another website MUST NOT be able to read or change anything, even if someone is signed in to Jobplane in the same browser.

#### Scenario: Another website wants a token
- **GIVEN** an admin is signed in, and a page of another website is open in the same browser
- **WHEN** this page asks the server to create a token
- **THEN** the request is refused, and no token is created

#### Scenario: Another website pretends to be this server
- **GIVEN** another website makes one of its own names point at this server
- **WHEN** its page calls the server under that name
- **THEN** the answer is `401`, because the browser keeps Jobplane's cookie for Jobplane's own address

#### Scenario: Another website wants to sign someone out
- **GIVEN** someone is signed in
- **WHEN** a page of another website calls `signOut`
- **THEN** the request is refused, and the person is still signed in

## REMOVED Requirements

### Requirement: Only reachable from the same computer
**Reason**: People sign in now, and roles decide what they may do. So the server can be reached from other computers.

**Migration**: Name the address under which people open Jobplane in the settings. With `http://localhost`, the server can still be reached only from the same computer (see "Encrypted, or only on the same computer").
