# Spec Delta

## Purpose

Connects a Spring Boot app to Jobplane with one dependency and a few settings. The app's code stays as it is.

## ADDED Requirements

### Requirement: Stay off until someone turns it on
The starter SHALL do nothing at all until `jobplane.enabled` is `true`. From then on, a missing setting SHALL keep the app from starting, so a mistake is noticed at once.

#### Scenario: Only the dependency is there
- **WHEN** an app has the starter but none of its settings
- **THEN** the app behaves as before: no connection, no extra thread, no message

#### Scenario: A setting is missing
- **GIVEN** `jobplane.enabled` is `true`
- **WHEN** the app starts without `jobplane.server-url` or without `jobplane.token`
- **THEN** it doesn't start, and the message names the missing setting

#### Scenario: An app without a name
- **GIVEN** `jobplane.enabled` is `true`
- **WHEN** neither `spring.application.name` nor `jobplane.service-name` is set
- **THEN** the app doesn't start, and the message names `jobplane.service-name`

### Requirement: Find the app's jobs
The starter SHALL find all methods with `@Scheduled` and register them with the schedule that Spring really uses. It needs no change to the app's code.

#### Scenario: Three kinds of schedules
- **WHEN** an app has one job with a cron expression, one with a fixed delay and one with a fixed rate
- **THEN** all three are registered, each with its own schedule

#### Scenario: A schedule from the app's settings
- **GIVEN** a job has the cron expression `${billing.close-day}`, and the settings say `0 0 2 * * *`
- **WHEN** the app starts
- **THEN** the job is registered with `0 0 2 * * *`

#### Scenario: A job that's switched off
- **WHEN** the cron expression of a job is `-`, which turns it off in Spring
- **THEN** it isn't registered

#### Scenario: Several schedules on one method
- **WHEN** a method has two `@Scheduled` annotations
- **THEN** it's registered as one job without a schedule, and all its runs are reported

#### Scenario: Two beans of the same class
- **WHEN** an app has two beans of a class with one `@Scheduled` method
- **THEN** it's registered as one job, and the runs of both beans are reported

### Requirement: Report what the scheduler runs
The starter SHALL report every run that the app's scheduler starts, and only those. The job's own result MUST stay the same.

#### Scenario: A run succeeds
- **WHEN** the scheduler runs a job and it ends normally
- **THEN** the run is reported as `SUCCEEDED`, with the time that the method really took

#### Scenario: A run fails
- **WHEN** a job throws an exception
- **THEN** the run is reported as `FAILED`, with the name and the message of the exception
- **AND** the app's own error handling gets the same exception as without Jobplane

#### Scenario: The app calls the method itself
- **WHEN** other code of the app calls the method of a job
- **THEN** no run is reported

#### Scenario: Another copy holds the lock
- **GIVEN** a job uses ShedLock, and another copy of the app has the lock
- **WHEN** the job is due on this copy
- **THEN** this copy reports nothing, because it didn't do the work

### Requirement: Leave alone what it can't see into
If the starter can't see the runs of a job, the job SHALL run as it does without Jobplane. The starter SHALL register it with the reason.

#### Scenario: A final class
- **GIVEN** a job is in a `final` class
- **WHEN** the app starts
- **THEN** the job runs as it does without Jobplane
- **AND** it's registered with the reason `CLASS_CLOSED`
- **AND** the app's log says once what would have to change

#### Scenario: A private method
- **GIVEN** the method of a job is `private`
- **WHEN** the app starts
- **THEN** the job runs as it does without Jobplane, and it's registered with the reason `METHOD_CLOSED`

#### Scenario: Next to other jobs
- **GIVEN** an app has an ordinary job and one in a `final` class
- **WHEN** both have run
- **THEN** the runs of the ordinary one are reported

### Requirement: Work in old and new apps
One and the same starter SHALL work on Java 11 and newer with Spring Boot 2.7, 3.x and 4.x. It MUST NOT change the version of any library in the app.

#### Scenario: The oldest app
- **WHEN** an app runs on Java 11 with Spring Boot 2.7
- **THEN** everything in this spec holds

#### Scenario: An app in between
- **WHEN** an app runs on Java 17 with Spring Boot 3.5
- **THEN** everything in this spec holds

#### Scenario: The newest app
- **WHEN** an app runs on Java 25 with Spring Boot 4.2
- **THEN** everything in this spec holds

#### Scenario: The app's libraries
- **WHEN** someone compares the libraries of an app with and without the starter
- **THEN** only the parts of Jobplane itself are new
