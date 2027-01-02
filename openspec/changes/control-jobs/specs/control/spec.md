# Spec Delta

## Purpose

Lets people pause a job and run it by hand. It says on which copies of an app a pause counts, and what became of a run that someone asked for.

## ADDED Requirements

### Requirement: Pause a job and resume it
An operator SHALL be able to pause a job, and to resume it later. As long as it's paused, no copy of its app SHALL start it by its schedule. That includes copies that are started later.

#### Scenario: On all copies
- **GIVEN** three copies of an app have a job that runs every 10 seconds
- **WHEN** an operator pauses it
- **THEN** after 5 seconds, none of them starts it any more
- **AND** the app's other jobs run as before

#### Scenario: It's running right now
- **GIVEN** a run is going
- **WHEN** an operator pauses the job
- **THEN** this run goes on until its end, and no other one follows

#### Scenario: A new copy
- **GIVEN** a job is paused
- **WHEN** the app is started again, or gets another copy
- **THEN** the job is paused there too, as soon as the new copy has registered

#### Scenario: Resumed
- **GIVEN** a nightly job was paused over the weekend
- **WHEN** an operator resumes it on Monday
- **THEN** it runs at its next regular time, and nothing is made up for

#### Scenario: No copy is there
- **GIVEN** no copy of an app is there
- **WHEN** an operator pauses one of its jobs
- **THEN** the answer is `200`, and the pause counts as soon as a copy is there again

#### Scenario: Paused already
- **GIVEN** `ada@example.com` has paused a job
- **WHEN** another operator pauses it once more
- **THEN** the answer is `200`, nothing has changed, and it still says that `ada@example.com` paused it

### Requirement: Nobody undoes a decision unseen
Whoever pauses or resumes a job SHALL say which state they've seen. If it has changed since then, the server MUST NOT change anything.

#### Scenario: Someone was faster
- **GIVEN** two operators see that a job isn't paused
- **WHEN** one of them pauses it, and the other one then sends a change that's based on what they saw
- **THEN** the second answer is `412`, and the job stays as the first one has left it

#### Scenario: Without saying what they've seen
- **WHEN** a request to pause a job has no `If-Match`
- **THEN** the answer is `428`, and nothing has changed

### Requirement: Say who paused a job, and where it counts
The server SHALL say who paused or resumed a job last, and when. It SHALL also say on how many copies of the app that counts already, and name the other ones with the reason.

#### Scenario: On every copy
- **GIVEN** an app has two copies
- **WHEN** both of them have carried out a pause
- **THEN** whoever asks learns that it counts on 2 of 2 copies, who paused the job, and when

#### Scenario: One copy is behind
- **GIVEN** one of two copies can't reach the server at the moment
- **WHEN** an operator pauses a job
- **THEN** whoever asks learns that this counts on 1 of 2 copies, and which one hasn't heard of it

#### Scenario: One copy takes no instructions
- **GIVEN** one of two copies has a token that may only report
- **WHEN** an operator pauses a job
- **THEN** it's paused on one copy, and whoever asks learns why it isn't on the other one

### Requirement: Run a job by hand
An operator SHALL be able to start a job at any time, also while it's paused. Exactly one copy of its app SHALL run it once, within 5 seconds if it's free. This doesn't change when the job runs next by its schedule.

#### Scenario: Three copies
- **GIVEN** three copies of an app are there
- **WHEN** an operator runs one of its jobs
- **THEN** the answer is `202`, and exactly one copy starts it within 5 seconds

#### Scenario: Trying out a fix
- **GIVEN** a job is paused because it failed, and a new release should have fixed it
- **WHEN** an operator runs it
- **THEN** it runs once, and is still paused afterwards

#### Scenario: No copy is there
- **GIVEN** no copy of an app is there
- **WHEN** an operator runs one of its jobs
- **THEN** the answer is `409` with the code `NO_LIVE_AGENT`, and it doesn't start later either

#### Scenario: The only copy is busy
- **GIVEN** the only copy of an app is doing a run by hand that takes 3 minutes
- **WHEN** an operator runs another one of its jobs
- **THEN** that one starts within 30 seconds after the first has ended

#### Scenario: Nobody has time for it
- **GIVEN** the only copy of an app is doing a run by hand that takes an hour
- **WHEN** an operator runs another one of its jobs, and 10 minutes have passed
- **THEN** the request is `EXPIRED`, and the job doesn't start any more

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
- **THEN** the request is `UNKNOWN` within 90 seconds, and no other copy runs the job

#### Scenario: It ran after all
- **GIVEN** a request is `UNKNOWN`
- **WHEN** a report arrives about the run that came from it
- **THEN** the request is `SUCCEEDED`, and names this run

### Requirement: Not while it's running
The server MUST NOT let someone start a job while it's running on any copy, or while another request to run it is still waiting.

#### Scenario: It's running on another copy
- **GIVEN** a job is running on one of two copies
- **WHEN** an operator runs it
- **THEN** the answer is `409` with the code `RUN_IN_PROGRESS`

#### Scenario: Two people at the same moment
- **GIVEN** a job has failed, and two operators have read the message about it
- **WHEN** both of them run it within the same second
- **THEN** one gets `202` and the other one `409` with the code `RUN_IN_PROGRESS`, and the job runs once

#### Scenario: The schedule was faster
- **GIVEN** a request to run a job is waiting, because the only copy is busy
- **WHEN** the job starts by its schedule before that
- **THEN** the request is `REJECTED`, and says that the job was already running

#### Scenario: The job's own lock is taken
- **GIVEN** a job takes a lock of its own before it does anything, and something else holds this lock
- **WHEN** an operator runs it
- **THEN** the request is `REJECTED`, and says that the lock was taken

### Requirement: Choose the copy
Whoever runs a job by hand SHALL be able to say on which copy. No other one SHALL run it then.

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

### Requirement: Say what became of a request
The server SHALL say of each request to run a job who made it and when, and whether it's waiting, was taken over, led to a run, was refused, or ran out. If it led to a run, it SHALL name it.

#### Scenario: The run has started
- **WHEN** a copy has started a job by hand
- **THEN** the request is `SUCCEEDED`, and names the run, whose own status says how it goes on

#### Scenario: A viewer asks
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they ask what became of a request
- **THEN** they get the same answer as an operator

### Requirement: Offer only what can be done
The server SHALL refuse to pause a job or to run it by hand if no copy that it knows can do that. It SHALL say of each job what's possible.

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

### Requirement: Only operators control jobs
Pausing, resuming and running a job SHALL need the role `OPERATOR` or `ADMIN` in its environment. Each of them SHALL leave an entry in the audit trail.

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
