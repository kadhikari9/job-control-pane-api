# Spec Delta

## Purpose

Tells people about alerts where they already are: in Slack, in Discord, by email, or through a webhook of their own.

## ADDED Requirements

### Requirement: Set up a channel
An admin of all environments SHALL be able to add a channel for Slack, Discord, email or a webhook, to change it, and to switch it off. The server SHALL check its settings before it stores them.

#### Scenario: A Slack channel
- **WHEN** an admin adds a Slack channel with the address that Slack has given them
- **THEN** the answer is `201`, and the channel can be used

#### Scenario: Something is missing
- **WHEN** an admin adds an email channel without a mail server
- **THEN** the answer is `400`, and `errors` names what's missing

#### Scenario: The name is taken
- **GIVEN** there's a channel called `on-call`
- **WHEN** an admin adds another one with this name
- **THEN** the answer is `409` with the code `ALREADY_EXISTS`

#### Scenario: Only the password is new
- **GIVEN** there's an email channel
- **WHEN** an admin changes its password and nothing else
- **THEN** messages go out with the new password, through the same mail server as before

#### Scenario: Switched off
- **GIVEN** a channel is switched off
- **WHEN** an alert opens that would go there
- **THEN** nothing is sent to this channel

#### Scenario: An admin of one environment
- **GIVEN** someone is `ADMIN` only in `staging`
- **WHEN** they add a channel
- **THEN** the answer is `403`, and there's no new channel

### Requirement: Keep the settings of a channel secret
The server SHALL store addresses of webhooks, passwords and signing secrets only in encrypted form. They MUST NOT be in any answer, in the log or in the audit trail, not even for the person who entered them.

#### Scenario: Reading it back
- **WHEN** an admin lists the channels
- **THEN** they see the name of each one, its type and whether it's switched on, but none of its settings

#### Scenario: A copy of the database
- **WHEN** someone gets hold of a backup of the database, but not of the key
- **THEN** they can't read the settings of any channel

#### Scenario: Changing an address
- **WHEN** an admin changes the address of a Slack channel
- **THEN** the audit trail says that the address was changed, and by whom, but not what it was or is

#### Scenario: An address that doesn't answer
- **WHEN** a message doesn't get through
- **THEN** the server's log and the alert name the kind of problem, such as `TIMEOUT` or `HTTP 404`, but not the address

### Requirement: Delete a channel
An admin of all environments SHALL be able to delete a channel, as long as no route uses it. So no alert loses its channel without anyone noticing.

#### Scenario: Still in use
- **GIVEN** a route uses a channel
- **WHEN** an admin deletes the channel
- **THEN** the answer is `409` with the code `CHANNEL_IN_USE`, and messages still get there

#### Scenario: No longer in use
- **GIVEN** no route uses a channel
- **WHEN** an admin deletes it
- **THEN** the answer is `204`, and the alerts no longer list the messages that went there

### Requirement: Say which alerts go where
A route SHALL say which alerts go to a channel: from which environment, from which app, and how serious they have to be. An admin SHALL be able to add and delete routes in their environments. Only an admin of all environments SHALL be able to do this for routes that count in all of them.

#### Scenario: Only what's critical
- **GIVEN** the only route sends the critical alerts of `production` to the channel `on-call`
- **WHEN** a run in `production` takes too long, and another one fails
- **THEN** `on-call` gets a message about the failed run, and none about the other one

#### Scenario: Only one app
- **GIVEN** the only route is for the app `billing-api` in `production`
- **WHEN** a job of another app fails there
- **THEN** there's no message

#### Scenario: Two routes to the same channel
- **GIVEN** one route sends all alerts of `production` to `on-call`, and another one those of `billing-api`
- **WHEN** a job of `billing-api` fails in `production`
- **THEN** `on-call` gets one message, and not two

#### Scenario: No route fits
- **WHEN** an alert opens and no route fits
- **THEN** it's on the page as usual, and says that nobody was told

#### Scenario: An admin of one environment
- **GIVEN** someone is `ADMIN` only in `staging`
- **WHEN** they add a route for `staging`, and then one for all environments
- **THEN** the first answer is `201`, and the second one `403`

#### Scenario: No environment named
- **WHEN** a request for a new route names no environment
- **THEN** the answer is `400`, so nobody sends alerts of all environments somewhere by mistake

#### Scenario: The same route twice
- **WHEN** an admin adds a route that exists already
- **THEN** the answer is `409` with the code `ALREADY_EXISTS`

### Requirement: Tell people when an alert opens and when it's over
For each channel that a route names, the server SHALL send one message when an alert opens and one when it's resolved, each within 30 seconds.

#### Scenario: A job fails
- **GIVEN** a route fits
- **WHEN** a job fails
- **THEN** there's a message in the channel within 30 seconds

#### Scenario: It works again
- **GIVEN** a channel has got the message that an alert is open
- **WHEN** the alert is resolved, by itself or by hand
- **THEN** the same channel gets a message about that, even if the route was deleted in the meantime

#### Scenario: A job that keeps failing
- **GIVEN** a channel has got the message that an alert is open
- **WHEN** the job fails another 20 times
- **THEN** there's no further message, until it works again

#### Scenario: Someone is on it
- **WHEN** someone acknowledges an alert
- **THEN** there's no message about that

### Requirement: Say what's wrong, and quote nothing
A message SHALL say which job it's about, in which app and environment, what's wrong and since when, and SHALL lead to the alert. It MUST NOT quote an error message or a log, because everyone in the channel can read it.

#### Scenario: A password in an error
- **WHEN** a run fails with a message that quotes a password
- **THEN** the message in the channel has only the type of the error, such as `QueryTimeoutException`

#### Scenario: From the message to the alert
- **WHEN** someone follows the link in a message
- **THEN** they get to the alert, after they've signed in, and only if they have a role for it

#### Scenario: A job with a tricky name
- **GIVEN** a job is called `@everyone <!channel> <b>sweep</b>`
- **WHEN** it fails
- **THEN** the message shows exactly this name as text, and doesn't call everyone in the channel

### Requirement: Keep trying for a day
If a message doesn't get through for a reason that can pass, the server SHALL try again for 24 hours, first after a minute and then less and less often, but at least once an hour. If trying again can't help, it SHALL give up at once.

#### Scenario: Slack is down for an hour
- **GIVEN** Slack answers every call with `500`
- **WHEN** it works again after an hour
- **THEN** the message arrives within another hour

#### Scenario: Over in the meantime
- **GIVEN** the message that an alert is open couldn't be sent yet
- **WHEN** the alert is resolved, and the channel works again
- **THEN** both messages arrive, the one about the opening first

#### Scenario: The address is gone
- **WHEN** a webhook answers `404`
- **THEN** the message counts as failed at once

#### Scenario: A whole day
- **WHEN** a channel can't be reached for 24 hours
- **THEN** the message counts as failed, and isn't tried again

#### Scenario: One dead channel
- **GIVEN** two routes fit, and one of the two channels takes forever to answer
- **WHEN** ten alerts open at once
- **THEN** the other channel gets its ten messages in time

#### Scenario: The server stops while it's sending
- **WHEN** the server stops in the middle of sending a message, and is started again
- **THEN** the message arrives, maybe twice, but it's never lost

### Requirement: Say what became of each message
Everyone who can see an alert SHALL see which channels were told about it, when, and what went wrong.

#### Scenario: It got through
- **WHEN** a message about an alert has arrived
- **THEN** the alert names the channel and the time

#### Scenario: It's still waiting
- **GIVEN** a channel can't be reached
- **WHEN** someone looks at the alert
- **THEN** they see the kind of problem, how often the server has tried, and when it will try again

#### Scenario: An alert of another environment
- **GIVEN** someone has a role only in `staging`
- **WHEN** they ask for the messages about an alert of `production`
- **THEN** the answer is `404`

### Requirement: Try out a channel
An admin of all environments SHALL be able to send a test message to a channel, and SHALL learn within 10 seconds whether it got through.

#### Scenario: It works
- **WHEN** an admin sends a test message
- **THEN** the answer is `SENT`, and the message in the channel says that it's only a test

#### Scenario: It doesn't work
- **WHEN** an admin sends a test message to a mail server that refuses the password
- **THEN** the answer is `FAILED` with the kind of problem, and the server doesn't try again

### Requirement: Call only addresses outside the own network
The server SHALL call a webhook only over HTTPS, and only if its address is outside the own network, unless the settings allow internal ones. So nobody can use Jobplane to reach something that they can't reach themselves.

#### Scenario: Without encryption
- **WHEN** an admin saves the address `http://hooks.example.com/alerts`
- **THEN** the answer is `400`

#### Scenario: An internal address
- **WHEN** an admin saves the address `https://10.0.0.5/` or `https://169.254.169.254/`
- **THEN** the answer is `400`

#### Scenario: A name that leads somewhere else later
- **GIVEN** the name in the address of a webhook led to a public address when it was saved
- **WHEN** it leads to an internal one by the time a message is sent
- **THEN** the server doesn't connect to it, and the message counts as failed

#### Scenario: A redirect
- **WHEN** a webhook answers with a redirect to another address
- **THEN** the server doesn't follow it, and the message counts as failed

#### Scenario: Allowed on purpose
- **GIVEN** the settings allow internal addresses
- **WHEN** an admin saves the address `https://10.0.0.5/`
- **THEN** the answer is `201`, and messages get there

#### Scenario: A mail server of one's own
- **GIVEN** the mail server is in the own network
- **WHEN** an admin adds it with the port 587 or 465
- **THEN** emails are sent through it, and nothing has to be allowed first
- **AND** any other port gets `400`, so nobody can use it to look around in the network

### Requirement: Prove where a webhook message comes from
Every message to a webhook SHALL carry its time and a signature, made with a secret that only Jobplane and the receiver know.

#### Scenario: A real message
- **WHEN** the receiver works out the signature with the same secret
- **THEN** it fits

#### Scenario: A changed message
- **WHEN** someone changes a single character of a message on its way
- **THEN** the signature no longer fits

#### Scenario: An old message again
- **WHEN** someone sends a recorded message to the receiver a second time
- **THEN** the receiver can tell by its time, and nobody can change that without the secret

#### Scenario: A secret that's easy to guess
- **WHEN** an admin enters a secret with fewer than 32 characters
- **THEN** the answer is `400`

### Requirement: Change the key
It SHALL be possible to change the key that encrypts the settings of channels, without losing a message. The server SHALL start only if it has at least one key.

#### Scenario: No key
- **WHEN** the server starts without a key
- **THEN** it stops again, and the message names the setting

#### Scenario: A new key
- **GIVEN** the settings name a second key next to the first one
- **WHEN** a day has passed
- **THEN** all channels use the new one, and messages got through the whole time
- **AND** the server's log says that the old one isn't needed any more

#### Scenario: Taken away too early
- **GIVEN** a channel still needs the old key
- **WHEN** the server is started again without it
- **THEN** the channel says which key is missing, and its messages wait
- **AND** they arrive once the key is back, if that's within 24 hours

### Requirement: Mute a job
An operator SHALL be able to mute a job until a certain time. Until then, its alerts open and close as usual, but nobody gets a message. If an alert is still open at that time, its message SHALL go out then.

#### Scenario: During maintenance
- **GIVEN** a job is muted for two hours
- **WHEN** it fails
- **THEN** there's an open alert, which says that the job is muted and until when, and there's no message

#### Scenario: Over before anyone had to know
- **GIVEN** a job is muted, and an alert about it is open
- **WHEN** the job works again before the time is over
- **THEN** nobody ever gets a message about it

#### Scenario: Still broken afterwards
- **GIVEN** a job is muted, and an alert about it is open
- **WHEN** the time is over
- **THEN** the message that the alert is open goes out within a minute

#### Scenario: People know about it already
- **GIVEN** a channel was told about an open alert, and the job was muted after that
- **WHEN** the job works again during that time
- **THEN** the channel is told as soon as the time is over

#### Scenario: Ended early
- **GIVEN** a job is muted for two more hours, and an alert about it is open
- **WHEN** an operator ends this now
- **THEN** the message goes out within a minute
