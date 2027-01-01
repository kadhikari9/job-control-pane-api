# Spec Delta

## ADDED Requirements

### Requirement: Say when a job runs next
When an app starts, the starter SHALL say for each job when it runs next, as Spring works it out. For a job with an interval, that's its first run after the start.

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
