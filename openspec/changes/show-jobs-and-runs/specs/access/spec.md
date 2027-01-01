# Spec Delta

## Purpose

Decides who gets in, and what they can reach. A connector needs a token, and each token belongs to one environment.

## ADDED Requirements

### Requirement: Create a token for connectors
The server SHALL create a token for one environment on request, and SHALL show it only in the answer to that request. It MUST NOT keep anything from which the token could be read.

#### Scenario: A new token
- **GIVEN** the environment `production` exists
- **WHEN** someone creates a token for it with the name `billing-api`
- **THEN** the answer is `201` and contains a token that starts with `jp_agt_`
- **AND** a connector can register with it at once

#### Scenario: The token isn't kept
- **WHEN** a token has been created
- **THEN** neither the database nor the server's log contains it

#### Scenario: Two tokens with the same name
- **WHEN** someone creates two tokens with the same name for the same environment
- **THEN** they're different, and both work

#### Scenario: Unknown environment
- **WHEN** someone creates a token for an environment that doesn't exist
- **THEN** the answer is `404`, and no token is created

### Requirement: Connectors need a valid token
The server SHALL answer `401` to every request under `/connect/` that has no valid token, and MUST NOT store anything from it.

#### Scenario: No token
- **WHEN** an instance registers without a token
- **THEN** the answer is `401` with the code `UNAUTHENTICATED`
- **AND** no service, instance or job is stored

#### Scenario: An invented token
- **WHEN** an instance registers with a token that the server never created
- **THEN** the answer is the same as for a missing token, so nobody learns more about it

### Requirement: A token works in one environment only
Everything a connector sends SHALL go to the environment of its token. With a token, nobody can change anything in another environment or find out what's in it.

#### Scenario: The same app in two environments
- **GIVEN** there's a token for `staging` and one for `production`
- **WHEN** the same app registers with each of them
- **THEN** each environment has its own service and its own jobs

#### Scenario: An instance of another environment
- **GIVEN** an instance is registered in `production`
- **WHEN** a batch of events with its `agentId` arrives with a token for `staging`
- **THEN** the answer is `404` with the code `AGENT_NOT_FOUND`, as if the instance didn't exist
- **AND** nothing in `production` has changed

#### Scenario: A run of another environment
- **GIVEN** a run is going in `production`
- **WHEN** an instance in `staging` reports the end of a run with the same `runId`
- **THEN** this event is rejected as `INVALID_EVENT`
- **AND** the run in `production` is still going

### Requirement: Only reachable from the same computer
As long as people can't sign in, the server SHALL accept connections only from the computer it runs on. No setting can change that.

#### Scenario: From the same computer
- **WHEN** someone opens the page in a browser on the computer that the server runs on
- **THEN** it loads

#### Scenario: From another computer
- **WHEN** another computer in the network connects to the server's port
- **THEN** the connection is refused

#### Scenario: A setting that would open the server
- **WHEN** the settings tell the server to listen on another address
- **THEN** it doesn't start, and the message says why

### Requirement: Other websites can't use the server
As long as people can't sign in, a page of another website MUST NOT be able to read or change anything, even if it's open in a browser on the same computer.

#### Scenario: Another website wants a token
- **GIVEN** a page of another website is open on the computer that the server runs on
- **WHEN** this page asks the server to create a token
- **THEN** no token is created

#### Scenario: Another website pretends to be this server
- **WHEN** a request names any host other than `localhost` or `127.0.0.1`
- **THEN** the answer is `400`, and nothing is read or changed
