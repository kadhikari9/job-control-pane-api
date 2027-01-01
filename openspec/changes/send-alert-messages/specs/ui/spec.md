# Spec Delta

## ADDED Requirements

### Requirement: Set up channels and routes in the browser
Admins SHALL find pages for channels and routes. They ask only for what the chosen kind of channel needs, and say where to find it. Auditors SHALL see both lists without the buttons.

#### Scenario: The first channel
- **WHEN** an admin chooses Slack
- **THEN** the page asks for a name and the address, and says where to get that in Slack
- **AND** once it's saved, it offers to send a test message and to add a route

#### Scenario: A test that fails
- **WHEN** a test message doesn't get through
- **THEN** the page says what kind of problem it was, and what usually helps

#### Scenario: Changing a channel
- **WHEN** an admin opens a channel that exists
- **THEN** the page says that its settings are stored but can't be shown, and that an empty field stays as it is

#### Scenario: Deleting a channel that's in use
- **WHEN** an admin wants to delete a channel that routes still use
- **THEN** the page names these routes, and says that they have to go first

#### Scenario: Nobody would be told
- **GIVEN** there's an environment with jobs and without a route
- **WHEN** an admin opens the page for routes
- **THEN** it says that nobody is told about alerts in this environment

#### Scenario: An admin of one environment
- **GIVEN** someone is `ADMIN` only in `staging`
- **WHEN** they open these pages
- **THEN** they can add a route for `staging` with one of the channels, but the page offers them no new channel

### Requirement: Show who was told about an alert
The page of an alert SHALL show its course in order: when it opened, who was told and when, who took care of it, and when it was over.

#### Scenario: Everything worked
- **WHEN** someone opens an alert that's over
- **THEN** they see the messages about it between its other steps, each with its channel and time

#### Scenario: A message that failed
- **WHEN** a message about an alert has failed for good
- **THEN** the page says so clearly, with the kind of problem

#### Scenario: Nobody was told
- **WHEN** no route fitted an alert
- **THEN** the page says that nobody was told, and leads admins to the routes

### Requirement: Mute a job in the browser
The page of a job SHALL let operators mute it for a while. As long as it's muted, everyone SHALL see that, and until when.

#### Scenario: For two hours
- **WHEN** an operator mutes a job for two hours
- **THEN** the page and the list of jobs say until when, in the time zone of whoever looks at it

#### Scenario: No end
- **WHEN** an operator wants to mute a job without saying until when
- **THEN** the page asks for a time, because a job that's muted forever is forgotten

#### Scenario: A viewer
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they open a muted job
- **THEN** they see until when, but can't change it
