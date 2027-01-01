# Spec Delta

## ADDED Requirements

### Requirement: Show what's wrong
The page SHALL list the alerts, the open ones first, and each in a sentence that says what has happened. From everywhere on the page, people SHALL see how many are open.

#### Scenario: A job has failed
- **GIVEN** there's an open alert because a job has failed twice
- **WHEN** someone opens the list of alerts
- **THEN** they see the job, its app and its environment, what's wrong, since when, and how often it has happened
- **AND** from there they get to the run that failed

#### Scenario: Everything is fine
- **WHEN** there's no open alert
- **THEN** the page says so, and leads to those that were resolved earlier

#### Scenario: Sharing what they see
- **WHEN** someone narrows the list down to one app and sends the address of the page to somebody else
- **THEN** that person sees the same choice, as far as their roles allow it

### Requirement: Take care of an alert in the browser
The page SHALL let operators acknowledge and resolve an alert. Everyone else SHALL see who takes care of it, without the buttons.

#### Scenario: On it
- **WHEN** an operator clicks on "Acknowledge"
- **THEN** the alert shows their name at once, and for everybody else within 15 seconds

#### Scenario: Someone else was faster
- **GIVEN** someone else has resolved the alert in the meantime
- **WHEN** an operator clicks on "Acknowledge"
- **THEN** the page says who was faster, and shows the alert as it is now

#### Scenario: Resolving a problem that's still there
- **WHEN** an operator clicks on "Resolve" while the problem is still there
- **THEN** the page says that a new alert will open when it's noticed again, and asks first

#### Scenario: A viewer
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they open an alert
- **THEN** there are no buttons to acknowledge or resolve it

### Requirement: Show how jobs are doing
The list of jobs SHALL say in words how each job is doing. The page of a job SHALL show its open alerts.

#### Scenario: A failing job in the list
- **GIVEN** the latest run of a job has failed
- **WHEN** someone opens the list of jobs
- **THEN** the job is marked as "Failing"

#### Scenario: A job that's failing and running again
- **GIVEN** the last run of a job has failed, and the next one is going
- **WHEN** someone opens the list of jobs
- **THEN** they see both: the job is failing, and its latest run is running

### Requirement: Change the settings of a job in the browser
The page of a job SHALL show its owner and how long a run may take, and SHALL let operators change both.

#### Scenario: A longest time
- **WHEN** an operator enters 30 minutes as the longest time
- **THEN** the page shows it, and explains that there will be an alert when a run takes longer

#### Scenario: Something that isn't a time
- **WHEN** an operator enters something that can't be used
- **THEN** the page says at the field what's wrong, and keeps what was typed

#### Scenario: A viewer
- **GIVEN** someone is `VIEWER` and nothing else
- **WHEN** they open a job
- **THEN** they see both settings, but can't change them
