# Spec Delta

## ADDED Requirements

### Requirement: Expect nothing from a paused job
As long as a job is paused, none of its runs SHALL count as missing. Nothing that was due during a pause SHALL count as missing later either.

#### Scenario: Paused over the weekend
- **GIVEN** a nightly job is paused on Friday and resumed on Monday
- **WHEN** the weekend has passed
- **THEN** there was no alert, and there's none after that about these nights

#### Scenario: Paused because of the alert
- **GIVEN** there's an open alert, because a job didn't run
- **WHEN** an operator pauses the job
- **THEN** the alert about the missing run is resolved, because nobody expects it any more

#### Scenario: Something else is wrong
- **GIVEN** there's an open alert, because the last run of a job has failed
- **WHEN** an operator pauses the job
- **THEN** this alert is still open, because the problem isn't solved

#### Scenario: Resumed and still not running
- **GIVEN** a nightly job was resumed
- **WHEN** it doesn't run the next night
- **THEN** there's an alert, as for any other job

### Requirement: Tell a run by hand from a scheduled one
A run by hand SHALL say whether the job works, but not whether its schedule does. So it MUST NOT count as the run that was due.

#### Scenario: Fixed and tried out
- **GIVEN** there's an open alert, because a nightly job has failed
- **WHEN** an operator runs it, and it succeeds
- **THEN** the alert is resolved

#### Scenario: Run by hand after a missing one
- **GIVEN** there's an open alert, because a nightly job didn't run
- **WHEN** an operator runs it, and it succeeds
- **THEN** the alert is still open until the next scheduled run starts or someone resolves it, because the reason may still be there

#### Scenario: Run by hand shortly before
- **GIVEN** a job is due at 02:00 every night
- **WHEN** someone runs it at 01:50, and no scheduled run follows
- **THEN** there's an alert about 02:00
