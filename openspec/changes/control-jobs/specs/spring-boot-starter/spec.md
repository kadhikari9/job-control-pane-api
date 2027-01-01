# Spec Delta

## ADDED Requirements

### Requirement: Skip a paused job
While a job is paused, the starter SHALL let Spring's scheduler go on, but MUST NOT call the job's method. Nothing else in the app SHALL notice that.

#### Scenario: A cron job
- **GIVEN** a job with a cron expression is paused
- **WHEN** it's due
- **THEN** its method isn't called, and the app's log has no error

#### Scenario: A job with a fixed delay
- **GIVEN** a job with a fixed delay of 5 minutes is paused
- **WHEN** someone resumes it
- **THEN** it runs within 5 minutes

#### Scenario: The app calls the method itself
- **GIVEN** a job is paused
- **WHEN** other code of the app calls its method
- **THEN** the method runs, because Jobplane controls only what the scheduler does

### Requirement: Run a job by hand in the app
The starter SHALL run a job by hand with everything that Spring and the app put around it, such as transactions and locks. It MUST NOT use a thread of the app's scheduler for that.

#### Scenario: All threads are busy
- **GIVEN** every thread of the app's scheduler is busy
- **WHEN** an operator runs a job
- **THEN** it starts all the same, and holds up no other job

#### Scenario: It fails
- **WHEN** a run by hand throws an exception
- **THEN** the run is `FAILED` with this error, and the app goes on

#### Scenario: A job that runs on another thread
- **GIVEN** the method of a job has `@Async`
- **WHEN** an operator runs it
- **THEN** the run is reported from its real start to its real end

#### Scenario: One after the other
- **WHEN** operators run five different jobs on one copy at the same time
- **THEN** the copy runs them one after the other, so they can't overload the app

#### Scenario: The app shuts down
- **GIVEN** a run by hand is going
- **WHEN** the app shuts down
- **THEN** the run is reported as `INTERRUPTED`, like any other
