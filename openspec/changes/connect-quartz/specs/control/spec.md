# Spec Delta

## ADDED Requirements

### Requirement: Change the schedule of a job
An operator SHALL be able to give a job another cron expression, and to take that back later. Until then, the new one SHALL count on every copy of its app, whatever the app itself says. Changing it MUST NOT start the job.

#### Scenario: An hour earlier
- **GIVEN** a job is due at 02:00 every night
- **WHEN** an operator changes that to 01:00 in the afternoon
- **THEN** the answer is `200`, and the job runs at 01:00 the next night
- **AND** there's no alert because it doesn't run at 02:00

#### Scenario: On every copy
- **GIVEN** three copies of an app have a job that runs every 10 seconds
- **WHEN** an operator changes that to once an hour
- **THEN** after 5 seconds, no copy runs it by the old schedule any more
- **AND** a copy that's started later uses the new one too

#### Scenario: Taken back
- **GIVEN** an operator has changed the schedule of a job
- **WHEN** someone sends `null` as its schedule
- **THEN** the app's own schedule counts again

#### Scenario: The next release
- **GIVEN** an operator has changed a schedule to 01:00
- **WHEN** the next release of the app says 03:00
- **THEN** the job still runs at 01:00, and at 03:00 as soon as someone takes the change back

#### Scenario: A paused job
- **GIVEN** a job is paused
- **WHEN** an operator changes its schedule
- **THEN** it's still paused, and the new schedule counts once someone resumes it

### Requirement: Turn down a schedule that can't work
The server SHALL turn down a schedule that the job's scheduler can't read, or that never comes, and say what's wrong with it. It SHALL read each expression in the same way as this scheduler does.

#### Scenario: An hour that doesn't exist
- **WHEN** an operator gives a Quartz job the schedule `0 0 25 * * ?`
- **THEN** the answer is `422` with the code `INVALID_SCHEDULE`, and it says that hours go from 0 to 23
- **AND** the job keeps the schedule that it has

#### Scenario: Written for Linux
- **WHEN** an operator gives a Quartz job the schedule `0 2 * * *`
- **THEN** the answer is `422` with the code `INVALID_SCHEDULE`, because Quartz also needs the seconds

#### Scenario: A day that never comes
- **WHEN** an operator gives a job a schedule for the 30th of February
- **THEN** the answer is `422` with the code `INVALID_SCHEDULE`, and it says that this day never comes

#### Scenario: Another way to count
- **GIVEN** the 2 stands for Monday in Quartz, and for Tuesday in Spring
- **WHEN** an operator gives a Quartz job the schedule `0 0 2 ? * 2`
- **THEN** it runs on Mondays, and the server expects it on Mondays

### Requirement: Say which schedule counts
The server SHALL say which schedule an app has given a job, and which one people have set in its place, who did that, and when. It SHALL also say on how many copies of the app that one counts, and name the other copies with the reason.

#### Scenario: A changed schedule
- **GIVEN** `ada@example.com` has changed the schedule of a job, and both copies of its app have carried that out
- **WHEN** someone asks for the state of the job
- **THEN** they learn both schedules, who changed it and when, and that the change counts on 2 of 2 copies

#### Scenario: The app has set another one
- **GIVEN** an operator has changed the schedule of a job, and after that the app's own code has set yet another one
- **WHEN** someone asks for the state of the job
- **THEN** they learn that the one from Jobplane isn't in force, and which one is

## MODIFIED Requirements

### Requirement: Nobody undoes a decision unseen
Whoever pauses or resumes a job or changes its schedule SHALL say which state they've seen. If it has changed since then, the server MUST NOT change anything. Otherwise, it SHALL change only what the request names.

#### Scenario: Someone was faster
- **GIVEN** two operators see that a job isn't paused
- **WHEN** one of them pauses it, and the other one then sends a change that's based on what they saw
- **THEN** the second answer is `412`, and the job stays as the first one has left it

#### Scenario: Without saying what they've seen
- **WHEN** a request to pause a job has no `If-Match`
- **THEN** the answer is `428`, and nothing has changed

#### Scenario: Only the pause
- **GIVEN** an operator has changed the schedule of a job
- **WHEN** a script pauses this job and says nothing about its schedule
- **THEN** the job is paused, and the changed schedule stays

### Requirement: Never start it twice by mistake
One request SHALL lead to one run at most, whatever goes wrong in between. If nobody knows whether a copy has started the job, the server MUST NOT hand the request to another one.

#### Scenario: The answer got lost
- **GIVEN** an operator has run a job, but the answer never arrived
- **WHEN** the same request is sent again with the same `Idempotency-Key`
- **THEN** the answer is `200` with the first request, and the job has run once

#### Scenario: Another request with the same key
- **WHEN** a request comes with a key that was already used for something else with this job
- **THEN** the answer is `422` with the code `IDEMPOTENCY_KEY_REUSED`, and nothing starts

#### Scenario: Without a key
- **WHEN** a request to run a job has no `Idempotency-Key`
- **THEN** the answer is `400`, and nothing starts

#### Scenario: The copy crashes
- **GIVEN** a copy has taken over a request
- **WHEN** it crashes before it has said whether the run started
- **THEN** the request is `UNKNOWN` within 90 seconds, and the server hands it to no other copy

#### Scenario: It ran after all
- **GIVEN** a request is `UNKNOWN`
- **WHEN** a report arrives about the run that came from it
- **THEN** the request is `SUCCEEDED`, and names this run

### Requirement: Choose the copy
Whoever runs a job by hand SHALL be able to say on which copy. No other one SHALL run it then. If the app's scheduler decides by itself which copy runs the job, the server SHALL refuse such a request.

#### Scenario: A certain copy
- **GIVEN** three copies of an app are there
- **WHEN** an operator runs a job on the second one
- **THEN** it runs there, and the run names this copy

#### Scenario: It isn't there any more
- **WHEN** an operator chooses a copy that's silent or gone
- **THEN** the answer is `409` with the code `INSTANCE_NOT_AVAILABLE`

#### Scenario: It crashes before it gets the request
- **GIVEN** an operator has chosen a copy
- **WHEN** it crashes before it has taken over the request
- **THEN** the request is `EXPIRED` within 2 minutes, and no other copy runs the job

#### Scenario: Quartz decides
- **GIVEN** the copies of an app share their Quartz jobs in a database
- **WHEN** an operator runs one of these jobs on a certain copy
- **THEN** the answer is `409` with the code `CAPABILITY_NOT_SUPPORTED`, and nothing starts

### Requirement: Offer only what can be done
The server SHALL refuse to pause a job, to run it by hand or to give it another schedule if no copy that it knows can do that. It SHALL say of each job what's possible.

#### Scenario: A job that can't be seen into
- **GIVEN** the connector can't see into a job, because its class is final
- **WHEN** an operator pauses it
- **THEN** the answer is `409` with the code `CAPABILITY_NOT_SUPPORTED`

#### Scenario: All copies may only report
- **GIVEN** an app has a token that may only report
- **WHEN** an operator runs one of its jobs
- **THEN** the answer is `409` with the code `CAPABILITY_NOT_SUPPORTED`

#### Scenario: A connector that Jobplane didn't write
- **GIVEN** someone has written a connector for another platform, and it says that its jobs can be paused, but not run by hand
- **WHEN** someone asks for one of these jobs
- **THEN** they learn that it can be paused and nothing else

#### Scenario: Another schedule for a job of Spring
- **WHEN** an operator gives a job with `@Scheduled` another schedule
- **THEN** the answer is `409` with the code `CAPABILITY_NOT_SUPPORTED`, because Spring can't do that while the app is running

#### Scenario: A schedule that isn't a single expression
- **GIVEN** a Quartz job has two schedules, or an interval
- **WHEN** an operator gives it another schedule
- **THEN** the answer is `409` with the code `CAPABILITY_NOT_SUPPORTED`

### Requirement: Only operators control jobs
Pausing, resuming and running a job and changing its schedule SHALL need the role `OPERATOR` or `ADMIN` in its environment. Each of them SHALL leave an entry in the audit trail.

#### Scenario: A viewer
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they pause a job or run it
- **THEN** each answer is `403`, and nothing happens in the app

#### Scenario: Another environment
- **GIVEN** someone is `OPERATOR` in `staging` and has no other role
- **WHEN** they run a job of `production`
- **THEN** the answer is `404`, as if the job didn't exist

#### Scenario: Who ran it
- **WHEN** `bo@example.com` runs a job on a certain copy
- **THEN** the audit trail has one entry with this address, the job and the copy

#### Scenario: Who changed the schedule
- **WHEN** `bo@example.com` changes the schedule of a job
- **THEN** the audit trail has one entry with this address and with the schedule before and after
