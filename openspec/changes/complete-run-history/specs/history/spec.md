# Spec Delta

## ADDED Requirements

### Requirement: Show a single run
The server SHALL return a run by its ID, with everything it knows about it: how it ended and why, what started it, which copy of the app ran it, its error, and its trace.

#### Scenario: A failed run
- **WHEN** someone asks for a run that failed
- **THEN** they learn when it started and ended, which copy ran it, and what the error was

#### Scenario: A run that isn't there any more
- **WHEN** someone asks for a run that was deleted, or that was never kept
- **THEN** the answer is `404`

#### Scenario: An environment without a role
- **WHEN** someone asks for a run in an environment where they have no role
- **THEN** the answer is `404`, the same as if there were no such run

### Requirement: Show the log of a run
If there's a log of a run, the server SHALL return it. For every run, it SHALL say whether there is one, and if not, why.

#### Scenario: There is one
- **GIVEN** the log of a failed run was stored
- **WHEN** someone who may read it asks for it
- **THEN** they get what the job wrote, with the stack trace at the end, and learn whether something is missing in between

#### Scenario: The server didn't want it
- **GIVEN** a job fails every minute
- **WHEN** someone asks for the tenth of these runs
- **THEN** its log is `NOT_KEPT`, because there were enough others from these 10 minutes

#### Scenario: It never arrived
- **GIVEN** a copy of an app crashed during a run
- **WHEN** someone asks for this run
- **THEN** its log is `MISSING`

#### Scenario: It's too old
- **GIVEN** a run is 20 days old, and its log has been deleted
- **WHEN** someone asks for this run
- **THEN** they get it, and its log is `MISSING`

### Requirement: Say how a job has done over time
For each job, the server SHALL return its totals for a time that the caller chooses: how many runs ended in which way, how many were skipped or started by hand, and how long the successful ones took on average and at most. It SHALL return them by the minute for up to 24 hours, and by the hour for up to 400 days.

#### Scenario: One day by the hour
- **GIVEN** a job ran every 5 minutes yesterday, and failed twice between 10:00 and 11:00
- **WHEN** someone asks for yesterday by the hour
- **THEN** they get 24 totals, and the one for 10:00 has 12 runs, 2 of which failed

#### Scenario: Hours without a run
- **GIVEN** a job runs once a night
- **WHEN** someone asks for the last 24 hours by the hour
- **THEN** they get one total, and nothing about the other hours

#### Scenario: Nothing has succeeded
- **WHEN** all runs of an hour have failed
- **THEN** the total of this hour has no duration, and not 0

#### Scenario: Too much at once
- **WHEN** someone asks for a whole week by the minute
- **THEN** the answer is `400`, and says how much is possible

### Requirement: Find certain runs
People SHALL be able to narrow down the runs of a job by time, by how they ended, and by the copy that ran them, also by several of these at once.

#### Scenario: What failed last week
- **GIVEN** a job has run 2,000 times in the last week, and 4 of these runs failed
- **WHEN** someone asks for the failed runs of last week
- **THEN** they get these 4, and learn that there are 4 in total

#### Scenario: Nothing fits
- **WHEN** no run fits what someone asks for
- **THEN** they get an empty list, and no error

#### Scenario: Something that doesn't exist
- **WHEN** someone asks for runs with the status `BROKEN`
- **THEN** the answer is `400`, and `errors` names what can't be used

### Requirement: Find certain jobs
People SHALL be able to narrow down the list of jobs by environment, by app, by how the jobs are doing, and by a part of their name. Jobs that were removed SHALL be in the list only if someone asks for them.

#### Scenario: What needs attention
- **GIVEN** there are 200 jobs in `production`, and 3 of them are `FAILING`
- **WHEN** someone asks for the jobs of `production` that are `FAILING`
- **THEN** they get these 3, and learn that there are 3 in total

#### Scenario: A part of the name
- **GIVEN** there are the jobs `closeDay` and `reopenClosedOrders`
- **WHEN** someone searches for `CLOSE`
- **THEN** they get both, because capital letters make no difference

#### Scenario: A character with a meaning of its own
- **WHEN** someone searches for `%`
- **THEN** they get only jobs that have this character in their name, and not all of them

### Requirement: Remember the latest run
The server SHALL say of each job when it last ran and how that went, even if this run isn't kept.

#### Scenario: It ran long ago
- **GIVEN** a job runs every three months, and its last run has been deleted since
- **WHEN** someone asks for the job
- **THEN** they learn when it last ran and that it succeeded
- **AND** there's no ID that would lead to the run

#### Scenario: A frequent job
- **GIVEN** a job runs every 5 seconds
- **WHEN** someone asks for the job
- **THEN** its latest run is the one from a few seconds ago, even if it isn't in the list of runs
