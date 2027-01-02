# Spec Delta

## MODIFIED Requirements

### Requirement: Notice a run that takes too long
If a run is still going after the longest time of its job, the server SHALL open an alert of the type `OVERRUN` with the severity `WARNING` within 30 seconds. If nobody has set a longest time, it's three times as long as the job usually takes, but at least a minute. The server SHALL close the alert as soon as no run of this job is over the limit any more.

#### Scenario: Too long
- **GIVEN** a run of this job may take 10 minutes
- **WHEN** it has been going for 10 minutes and 30 seconds
- **THEN** there's an open alert that says which run it is, and since when it's been going

#### Scenario: It ends after all
- **GIVEN** there's an open alert because a run takes too long
- **WHEN** this run ends, no matter how
- **THEN** the alert is resolved

#### Scenario: Two runs at once
- **GIVEN** two copies of an app each have a run of the same job that's over the limit
- **WHEN** one of them ends
- **THEN** it's still the same open alert, until the other one has ended too

#### Scenario: The limit was too low
- **GIVEN** a run has been going for 40 minutes, and there's an open alert, because it may take 30 minutes
- **WHEN** someone raises the limit to an hour
- **THEN** the alert is resolved within 30 seconds, although the run is still going

#### Scenario: No limit
- **GIVEN** nobody has said how long a run of this job may take, and how long it usually takes isn't known yet
- **WHEN** it has been going for two days
- **THEN** there's no alert about it

#### Scenario: Much longer than usual
- **GIVEN** nobody has said how long a run of this job may take, and it usually takes 10 minutes
- **WHEN** a run has been going for 31 minutes
- **THEN** there's an open alert, and it says how long the job usually takes

#### Scenario: A very short job
- **GIVEN** nobody has said how long a run of this job may take, and it usually takes 2 seconds
- **WHEN** a run takes 40 seconds
- **THEN** there's no alert, because that's still less than a minute

#### Scenario: What people say counts first
- **GIVEN** a job usually takes 10 minutes, and someone has said that it may take 2 hours
- **WHEN** a run has been going for an hour
- **THEN** there's no alert about it

#### Scenario: The end was reported late
- **GIVEN** the server was away for an hour, and a run of 5 minutes ended during that time
- **WHEN** the server is back, and the connector can deliver its reports again
- **THEN** there's no alert about this run, because the server waits for these reports first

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

#### Scenario: Nobody has set a longest time
- **GIVEN** a job usually takes 25 minutes, its lock is held for 10 at most, and nobody has said how long it may take
- **WHEN** the server has found out how long it usually takes
- **THEN** there's an open alert, for the same reason

#### Scenario: A lock that holds
- **GIVEN** a job runs every 10 minutes on two copies and may take 5, and its lock is held for at least 9 minutes and at most 10
- **WHEN** both copies have been there for an hour
- **THEN** there's no alert

#### Scenario: Put right
- **GIVEN** there's an open alert, because a lock ends too early
- **WHEN** a new release with better times has replaced all copies
- **THEN** the alert is resolved within 6 minutes
