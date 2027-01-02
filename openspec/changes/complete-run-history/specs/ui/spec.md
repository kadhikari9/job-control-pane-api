# Spec Delta

## ADDED Requirements

### Requirement: Give each run a page
Each run SHALL have a page of its own, with everything that's known about it, and with its log if there is one.

#### Scenario: A failed run
- **WHEN** someone opens a run that failed
- **THEN** they see which copy ran it, when it began and ended, its error, and what the job wrote, with the stack trace at the end

#### Scenario: No log
- **WHEN** there's no log of a run
- **THEN** the page says so, and what the reason can be, for example that the app sends no logs

#### Scenario: Someone who may not read it
- **GIVEN** someone is `VIEWER` in production and nothing else
- **WHEN** they open a run that failed
- **THEN** they see the run and its error, and the page says that only operators and admins can read the log

#### Scenario: A log that looks like HTML
- **GIVEN** a job wrote `<script>alert(1)</script>`
- **WHEN** someone opens its run
- **THEN** they see exactly this text, and nothing is run

#### Scenario: A run that isn't there any more
- **WHEN** someone opens an old link to a run that has been deleted
- **THEN** the page says that the run doesn't exist or was deleted, and offers the list of all jobs

### Requirement: Lead to traces and to all logs
If their addresses are set on the server, the page of a run SHALL have a link to its trace, and one to all logs of the copy that ran it.

#### Scenario: Both are set
- **GIVEN** both addresses are set, and a run has a trace ID
- **WHEN** someone opens this run
- **THEN** one link leads to its trace, and the other one to the logs of its copy

#### Scenario: Something is missing
- **WHEN** an address isn't set, or a run has no trace ID
- **THEN** this link isn't there

#### Scenario: A name with special characters
- **GIVEN** a copy of an app calls itself `a&b=c`
- **WHEN** someone opens one of its runs
- **THEN** the link has this name as one value, and nothing else in the address has changed

### Requirement: Show in charts how a job has done
The page of a job SHALL show in charts how many runs went well, failed, got lost, were interrupted or were skipped, and how long the successful ones took on average and at most. People SHALL be able to look at the last 24 hours, 7 days, 30 days or 400 days.

#### Scenario: A job that's getting slower
- **GIVEN** a job takes a little longer every week
- **WHEN** someone looks at its last 400 days
- **THEN** they can see that

#### Scenario: Days of the person
- **GIVEN** someone in Tokyo looks at the last 30 days of a job
- **WHEN** they compare two days
- **THEN** each day began at midnight in Tokyo, and the page says so

#### Scenario: Someone who can't use a mouse or tell colours apart
- **WHEN** someone looks at a chart without colours and only with the keyboard
- **THEN** they can tell failed runs from successful ones, and get to every number

#### Scenario: Someone who can't see the chart
- **WHEN** someone uses a screen reader
- **THEN** they can have the same numbers as a table

#### Scenario: A job that was paused
- **GIVEN** a job was paused for three days
- **WHEN** someone looks at the last 7 days
- **THEN** they see how many runs were skipped on these days

#### Scenario: Nothing happened
- **WHEN** a job hasn't run in the chosen time
- **THEN** the page says so, and doesn't show an empty chart

### Requirement: Filter jobs and runs in the browser
The page SHALL let people narrow down the list of jobs and the runs of a job. What they've chosen SHALL be part of the page's address.

#### Scenario: Sharing what one sees
- **GIVEN** someone has filtered the jobs of `production` for those that are failing
- **WHEN** they send the address to someone else who can see these jobs
- **THEN** that person sees the same list

#### Scenario: There and back
- **GIVEN** someone has filtered the runs of a job
- **WHEN** they open one of them and then go back
- **THEN** the filter is still there

#### Scenario: Nothing fits
- **WHEN** nothing fits what someone has chosen
- **THEN** the page says so, and offers to show everything again

### Requirement: Say which runs aren't in the list
If the list of runs isn't complete, the page SHALL say so, and why.

#### Scenario: A frequent job
- **WHEN** someone opens a job that runs every 5 seconds
- **THEN** the page says that the list has only some of its runs, and that the charts count all of them

#### Scenario: Only old runs
- **GIVEN** a job runs every three months, and all of its runs have been deleted
- **WHEN** someone opens it
- **THEN** the page says when it last ran and how that went, and that older runs are deleted
- **AND** it doesn't say that the job has never run

### Requirement: Show how long a job usually takes
The page of a job SHALL show how long it usually takes, and after how long there's an alert about a run.

#### Scenario: Nobody has set a longest time
- **GIVEN** a job usually takes 10 minutes
- **WHEN** someone opens it
- **THEN** the page says so, and that there's an alert once a run has taken 30 minutes

#### Scenario: Not known yet
- **GIVEN** nobody has set a longest time for a new job
- **WHEN** someone opens it
- **THEN** the page says that there's no alert yet about runs that take too long, because the job hasn't succeeded often enough

### Requirement: Change and delete environments in the browser
Admins of all environments SHALL be able to say on the page which environments are production, change the names that are shown, and delete an environment that nobody has used.

#### Scenario: What production means
- **WHEN** an admin creates an environment
- **THEN** the page asks whether it's production, and explains that only operators and admins can read its job logs then

#### Scenario: No longer production
- **WHEN** an admin wants to change an environment into one that isn't production
- **THEN** the page first says that viewers will be able to read its job logs, and asks whether that's right

#### Scenario: It has been used
- **WHEN** an admin wants to delete an environment that has been used
- **THEN** the page says why that isn't possible
