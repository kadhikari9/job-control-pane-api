# Spec Delta

## ADDED Requirements

### Requirement: Find Quartz jobs
If an app uses Quartz, the starter SHALL find every job that runs again and again, with the schedule that Quartz really uses. That includes jobs that the app adds while it's running. It needs no change to the app's code.

#### Scenario: A nightly job
- **WHEN** an app has the Quartz job `nightly-ledger` in the group `reports`, with one cron expression
- **THEN** it's registered with the key `reports.nightly-ledger`, this expression and its time zone

#### Scenario: Created by a user
- **GIVEN** people can order reports in an app, and each order becomes a Quartz job that runs once a week
- **WHEN** someone orders a report
- **THEN** its job is in Jobplane within 2 minutes

#### Scenario: More than one expression can say
- **WHEN** a Quartz job has two schedules, or leaves out holidays
- **THEN** it's registered without a schedule, and all its runs are reported

#### Scenario: Jobs that run only once
- **GIVEN** an app creates a Quartz job of its own for each email, and it runs once
- **WHEN** the app sends 10,000 emails
- **THEN** none of these jobs is registered, and none of their runs is reported

#### Scenario: A copy that runs no jobs
- **GIVEN** one copy of an app never starts Quartz, because the other copies run the jobs
- **WHEN** this copy registers
- **THEN** it registers no Quartz jobs

#### Scenario: An app without Quartz
- **GIVEN** an app doesn't have Quartz among its libraries
- **WHEN** it starts
- **THEN** nothing is different for the app

### Requirement: Know a Quartz job again
A Quartz job SHALL stay the same job in Jobplane when its app is started again, even if the app gives it no name.

#### Scenario: A job without a name
- **GIVEN** the code gives a job no name, so Quartz makes up another one at every start
- **WHEN** the app is started again
- **THEN** it's still the same job, with its earlier runs, because the name of its class counts

#### Scenario: Two of them
- **WHEN** two jobs of the same class have no names
- **THEN** they're registered as one job without a schedule, and the runs of both are reported

#### Scenario: A fixed key
- **GIVEN** `@JobplaneJob` gives the class of a job a key
- **WHEN** the next release gives the job another name in Quartz
- **THEN** it's still the same job

#### Scenario: One class for several jobs
- **GIVEN** three jobs with names of their own have the same class, and `@JobplaneJob` says there who they belong to
- **WHEN** the app starts
- **THEN** all three are registered with this owner, each with its own schedule

### Requirement: Report what Quartz runs
The starter SHALL report every run that Quartz starts for a job it has registered. What Quartz does with the job and with its errors MUST stay the same.

#### Scenario: A run fails
- **WHEN** a Quartz job throws an exception
- **THEN** the run is `FAILED` with the name and the message of this exception, and not of the one that Quartz wraps around it
- **AND** Quartz goes on as it does without Jobplane

#### Scenario: Once more at once
- **GIVEN** a job fails and tells Quartz to run it again at once
- **WHEN** the second attempt succeeds
- **THEN** that's one run, which began with the first attempt and is `SUCCEEDED`

#### Scenario: Repeated after a crash
- **GIVEN** the copies of an app share their jobs in a database, and Quartz repeats a run that a crash has cut off
- **WHEN** one copy crashes during a run, and another one repeats it
- **THEN** both runs are in the list, and there's no alert about a double run

#### Scenario: Started by the app itself
- **WHEN** the app's code starts a Quartz job out of turn
- **THEN** the run is reported, and says that the schedule didn't start it

### Requirement: Tell late runs from dropped ones
If Quartz makes up for a run that it couldn't start in time, the starter SHALL report it as the one that was due. If Quartz drops such a run, the starter SHALL report it as skipped.

#### Scenario: Made up for
- **GIVEN** a job is due at 02:00 every night, and all of Quartz's threads are busy from 01:55 to 02:03
- **WHEN** Quartz makes up for the run at 02:03
- **THEN** it's reported as the one that was due at 02:00, and there's no alert about a missing run

#### Scenario: Made up for on two copies
- **GIVEN** two copies of an app keep their jobs in memory, and one of them makes up for the run of 02:00 at 02:03
- **WHEN** the other one has run the job at 02:00
- **THEN** there's an alert about a double run, because both did the work of 02:00

#### Scenario: Dropped
- **GIVEN** a job is due every hour, and its settings tell Quartz to drop runs that it can't start in time
- **WHEN** all of Quartz's threads are busy from 09:55 to 10:20
- **THEN** there's an alert about the missing run soon after 10:06, because nobody did the work of 10:00
- **AND** as soon as Quartz notices it, the starter reports a skipped run with the reason `MISFIRED`

### Requirement: Leave alone what the app has paused
If the app itself has paused a job in Quartz, the starter SHALL report that. It MUST NOT resume the job, whatever people do in Jobplane.

#### Scenario: A page in the app
- **GIVEN** an app has a page of its own on which people can pause Quartz jobs
- **WHEN** someone pauses a job there
- **THEN** the starter reports within 2 minutes that the job is paused, and leaves it like that

#### Scenario: Paused twice
- **GIVEN** a job is paused in the app and in Jobplane
- **WHEN** an operator resumes it in Jobplane
- **THEN** it still doesn't run, and Jobplane says that the app has paused it

#### Scenario: Quartz has given up
- **GIVEN** Quartz no longer starts a job, because it once couldn't create it
- **WHEN** the job would have been due
- **THEN** it doesn't count as paused, and there's an alert about the missing run

### Requirement: Change the schedule of a Quartz job
When someone gives a Quartz job another cron expression in Jobplane, the starter SHALL hand it to Quartz, with the time zone that the job had before. That MUST NOT start the job. The starter SHALL keep the app's own schedule, so that it can come back later, also after a restart.

#### Scenario: Not at once
- **GIVEN** a job is due at 02:00 every night
- **WHEN** someone changes that to 01:00, and it's 09:00
- **THEN** the job doesn't start now, but at 01:00 the next night

#### Scenario: Jobs in memory
- **GIVEN** someone has changed the schedule of a job, and its app keeps the jobs in memory
- **WHEN** the app is started again
- **THEN** the changed schedule counts as soon as the app has registered

#### Scenario: Jobs in a database
- **GIVEN** the copies of an app share their jobs in a database, and all of them were started again after someone had changed a schedule
- **WHEN** someone takes the change back
- **THEN** the app's own schedule counts again on all copies

#### Scenario: The app changes it too
- **GIVEN** someone has changed the schedule of a job in Jobplane
- **WHEN** the app's own code gives the job yet another one
- **THEN** the one from the app counts, and the starter reports that the one from Jobplane isn't in force

### Requirement: Run a Quartz job by hand
The starter SHALL let Quartz run a job by hand, with the job's own data. If Quartz hasn't started it within 45 seconds, the request SHALL be refused, and the job MUST NOT start because of it later.

#### Scenario: With its own data
- **WHEN** an operator runs a Quartz job
- **THEN** the job gets the same data as in a scheduled run

#### Scenario: No free thread
- **GIVEN** all of Quartz's threads are busy for an hour
- **WHEN** an operator runs a job
- **THEN** the request is `REJECTED` within a minute, and says that Quartz had no time for it
- **AND** the job doesn't start either when a thread is free again

#### Scenario: Copies that share their jobs
- **GIVEN** the copies of an app share their jobs in a database
- **WHEN** an operator runs one of them
- **THEN** it runs once, on the copy that Quartz chooses
- **AND** the request is `SUCCEEDED`, and the run names this copy

### Requirement: Know what protects a Quartz job from double runs
The starter SHALL register a Quartz job as protected if the copies of its app share their jobs in a database and form a cluster. `@DisallowConcurrentExecution` alone MUST NOT count, because it works only within one copy.

#### Scenario: A cluster
- **GIVEN** three copies of an app form a Quartz cluster
- **WHEN** they have been there for an hour
- **THEN** there's no warning about double runs

#### Scenario: Jobs in memory
- **GIVEN** three copies of an app keep their jobs in memory, and one of these jobs has `@DisallowConcurrentExecution`
- **WHEN** they have been there for 6 minutes
- **THEN** there's a warning about this job, because every copy will run it

#### Scenario: A database without a cluster
- **GIVEN** two copies of an app share their jobs in a database, but nobody has switched on the cluster
- **WHEN** they have been there for 6 minutes
- **THEN** there's a warning about these jobs

## MODIFIED Requirements

### Requirement: Say when a job runs next
When an app starts, the starter SHALL say for each job when it runs next, as the app's scheduler works it out. For a job with an interval, that's its first run after the start.

#### Scenario: A first run that's planned for later
- **WHEN** a job has an interval of 10 minutes, and its first run comes 6 hours after the start
- **THEN** the starter says so, and the server expects nothing before that

#### Scenario: A job without a time zone
- **GIVEN** a cron expression names no time zone, and the app runs in `Europe/Berlin`
- **WHEN** the app starts
- **THEN** the job is registered with `Europe/Berlin`, because that's what Spring uses

#### Scenario: A schedule that never comes
- **WHEN** a job has a cron expression that never comes, such as the 30th of February
- **THEN** it's registered as usual, and the starter says nothing about its next run

#### Scenario: A Quartz job that begins later
- **GIVEN** a Quartz job runs every night, but only from the first of next month on
- **WHEN** the app starts
- **THEN** the starter says so, and the server expects nothing before that

### Requirement: Skip a paused job
While a job is paused, the starter SHALL let the app's scheduler go on, but MUST NOT let it run the job. To the app, that MUST NOT look like an error.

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

#### Scenario: A Quartz job over the weekend
- **GIVEN** a nightly Quartz job was paused on Friday
- **WHEN** someone resumes it on Monday at 09:00
- **THEN** it doesn't start at 09:00, but at its next regular time

#### Scenario: The app starts a Quartz job itself
- **GIVEN** a Quartz job is paused
- **WHEN** the app's code starts it out of turn
- **THEN** it runs, because Jobplane controls only what the schedule does

#### Scenario: Started without Jobplane
- **GIVEN** a Quartz job is paused, and its app keeps the jobs in a database
- **WHEN** the app is started with Jobplane switched off
- **THEN** the job runs by its schedule, because the pause has left nothing behind there

### Requirement: Run a job by hand in the app
The starter SHALL run a job with `@Scheduled` by hand with everything that Spring and the app put around it, such as transactions and locks. It MUST NOT use a thread of the app's scheduler for that.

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
