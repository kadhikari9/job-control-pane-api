# Spec Delta

## ADDED Requirements

### Requirement: Notice a double run
If two copies of an app run a job with a cron expression for the same due time, the server SHALL open an alert of the type `DUPLICATE_RUN` with the severity `CRITICAL` as soon as the second start is reported. Runs for different due times MUST NOT count, however close together they are.

#### Scenario: Three copies without a lock
- **GIVEN** an app has three copies, and one of its jobs has no lock
- **WHEN** all three run the job at 02:00
- **THEN** there's one open alert, which names the due time and the copies

#### Scenario: One after the other
- **GIVEN** a job is due at 02:00 on two copies, and the clock of one of them is a minute behind
- **WHEN** this copy starts the job after the other one has finished
- **THEN** there's an alert all the same, because the work was done twice

#### Scenario: Copies that take turns
- **GIVEN** a job runs every minute, and a lock lets only one of three copies through each time
- **WHEN** it's another copy each time
- **THEN** there's no alert

#### Scenario: In the middle of a deploy
- **GIVEN** an app has one copy, and a job without a lock that's due at 02:00
- **WHEN** a new release is started right before that, and the old and the new copy both run the job
- **THEN** there's an alert, because it really ran twice

#### Scenario: Run by hand
- **GIVEN** a job ran on one copy at 02:00
- **WHEN** an operator runs it on another copy at 02:05
- **THEN** there's no alert

### Requirement: Notice double runs of a job with an interval
The copies of a job with an interval share no due time, because each one counts from its own last run. So the server SHALL open this alert when two or more copies have each kept a rhythm of their own for 5 minutes, or for up to 5 runs if that takes longer. Copies that take turns MUST NOT count.

#### Scenario: Every ten seconds
- **GIVEN** a job without a lock runs every 10 seconds on two copies
- **WHEN** they have done that for 6 minutes
- **THEN** there's one open alert, which says how many copies run the job

#### Scenario: Every hour
- **GIVEN** a job without a lock runs every hour on two copies
- **WHEN** they have done that for 5 hours
- **THEN** there's an open alert

#### Scenario: Copies that take turns
- **GIVEN** a job runs every 10 seconds on three copies, and its lock is held for at least 9 seconds
- **WHEN** an hour has passed, and each copy has had the lock for some of that time
- **THEN** there's no alert

#### Scenario: A short overlap
- **GIVEN** an app has one copy, and a job that runs every 10 seconds
- **WHEN** a new release is started, and both copies run the job for a minute
- **THEN** there's no alert, because it's over before anyone could do something about it

### Requirement: Notice that double runs have stopped
The server SHALL resolve the alert when the job has run only once each time for at least 5 minutes, and for three runs in a row with a cron expression or six with an interval.

#### Scenario: The next release has a lock
- **GIVEN** there's an open alert about a job that runs every minute
- **WHEN** a new release with a lock has been there for 10 minutes
- **THEN** the alert is resolved

#### Scenario: A nightly job
- **GIVEN** there's an open alert about a nightly job
- **WHEN** it has run only once in each of the next three nights
- **THEN** the alert is resolved

#### Scenario: One good night isn't enough
- **GIVEN** there's an open alert about a nightly job
- **WHEN** it runs once the next night, and twice the night after
- **THEN** it's still the same open alert

### Requirement: Warn before a job runs twice
If two or more copies of an app have had a job for 5 minutes, and nothing keeps them from running it at the same time, the server SHALL open an alert of the type `DUPLICATE_RISK` with the severity `WARNING`. It SHALL resolve the alert once the job has a lock, or only one copy has had it for 5 minutes.

#### Scenario: Hours before the first run
- **GIVEN** three copies of an app were started at 14:00, with a job that's due at 02:00 and has no lock
- **WHEN** it's 14:06
- **THEN** there's an open alert, which says how many copies will run the job, and when

#### Scenario: A job with a lock
- **GIVEN** ShedLock protects a job on three copies
- **WHEN** they have been there for an hour
- **THEN** there's no alert

#### Scenario: One copy replaces the other
- **GIVEN** an app has one copy, and its jobs have no locks
- **WHEN** a new release is started, and the old copy is shut down two minutes later
- **THEN** there's no alert

#### Scenario: The next release has a lock
- **GIVEN** there's an open alert, because a job has no lock
- **WHEN** a new release with a lock has replaced all copies
- **THEN** the alert is resolved within 6 minutes

#### Scenario: Only one copy is left
- **GIVEN** there's an open alert, because two copies have a job without a lock
- **WHEN** one of them is shut down and doesn't come back
- **THEN** the alert is resolved within 6 minutes

### Requirement: Warn when a lock ends too early
If a job has a lock, but the lock ends so early that two copies could still do the same work, the server SHALL open an alert of the type `GUARD_MISCONFIGURED` with the severity `WARNING`. It SHALL say which time of the lock is too short, and how long it has to be at least.

#### Scenario: Clocks that differ
- **GIVEN** a nightly job takes half a second, its lock is held for at least 1 second, and the clocks of its two copies are 2 seconds apart
- **WHEN** the job has run for the first time
- **THEN** an alert is opened, because the lock can be free again when it's 02:00 for the second copy

#### Scenario: A job with an interval
- **GIVEN** a job runs every 10 minutes on two copies and takes 20 seconds, and its lock is held for at least 1 minute
- **WHEN** the job has run for the first time
- **THEN** an alert is opened, because each copy can get the lock every 10 minutes

#### Scenario: A long run
- **GIVEN** a nightly job takes 10 minutes, its lock ends with the run, and the clocks of its two copies are 2 seconds apart
- **WHEN** the job has run a few times
- **THEN** there's no alert, because the run itself holds the lock long enough

#### Scenario: It ends in the middle of a run
- **GIVEN** a run of a job may take 30 minutes, and its lock is held for 10 at most
- **WHEN** its copies have been there for 5 minutes
- **THEN** there's an open alert, because another copy can start the job while it's still running

#### Scenario: A lock that holds
- **GIVEN** a job runs every 10 minutes on two copies and may take 5, and its lock is held for at least 9 minutes and at most 10
- **WHEN** both copies have been there for an hour
- **THEN** there's no alert

#### Scenario: Put right
- **GIVEN** there's an open alert, because a lock ends too early
- **WHEN** a new release with better times has replaced all copies
- **THEN** the alert is resolved within 6 minutes

### Requirement: Leave alone what may overlap
The server MUST NOT open any of these alerts about a job that may run on several copies at once. If someone says so while one of them is open, the server SHALL resolve it within 30 seconds.

#### Scenario: Copies that share the work
- **GIVEN** each copy of an app takes other orders from a list, and the job is marked as one that may overlap
- **WHEN** three copies run it at the same moment
- **THEN** there's no alert

#### Scenario: A job that locks by itself
- **GIVEN** every copy starts a job, and only then does the job find out which copy may do the work
- **WHEN** it's marked as one that may overlap
- **THEN** there's no alert, although every copy reports a run

#### Scenario: Said later
- **GIVEN** there's an open alert, because a job ran on two copies
- **WHEN** an operator says that it may overlap
- **THEN** the alert is resolved within 30 seconds

#### Scenario: Taken back
- **GIVEN** a job was marked as one that may overlap
- **WHEN** an operator takes that back, and two copies run it for the same due time after that
- **THEN** there's an alert

### Requirement: Count linked jobs as one
If jobs in an environment have the same work key, the server SHALL look for double runs as if they were one job, and SHALL open a single alert that names them. Between jobs with cron expressions, due times count as the same if they're less than half a period apart.

#### Scenario: The old app is still there
- **GIVEN** a new app takes over the nightly invoices from an old one, and their jobs are linked
- **WHEN** one of them runs at 02:00, and the other one at 02:05
- **THEN** there's one open alert, which names both jobs and their apps

#### Scenario: Before the first night
- **GIVEN** two linked jobs don't share a lock
- **WHEN** both apps have been there for 5 minutes
- **THEN** there's an open alert of the type `DUPLICATE_RISK`

#### Scenario: One lock for both
- **GIVEN** ShedLock protects two linked jobs, and their locks have the same name
- **WHEN** both apps have been there for an hour
- **THEN** there's no alert

#### Scenario: Two environments
- **GIVEN** a job in `staging` and one in `production` have the same work key
- **WHEN** both run at 02:00
- **THEN** there's no alert
