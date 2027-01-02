# Spec Delta

## ADDED Requirements

### Requirement: Take out a job that its app has deleted
If an app deletes a job while it's running, and no other copy has this job, the server SHALL take it out of the list and stop checking it. Its runs SHALL stay. A job that's only missing in another release MUST NOT be taken out.

#### Scenario: Deleted by a user
- **GIVEN** someone has ordered a weekly report in an app, and the app has made a job of it
- **WHEN** they cancel the report, and the app deletes the job
- **THEN** within 2 minutes, the job is no longer in the list, and its alerts are resolved
- **AND** there's no alert when it would have been due
- **AND** the audit trail says that the app has deleted it

#### Scenario: Another copy still has it
- **GIVEN** two copies of an app keep their jobs in memory
- **WHEN** only one of them deletes a job
- **THEN** the job stays, because the other copy goes on running it

#### Scenario: Deleted while it's running
- **GIVEN** a run of a job is going
- **WHEN** the app deletes the job
- **THEN** the run is reported to its end, and only then the job is taken out

#### Scenario: Missing in the next release
- **GIVEN** the next release of an app no longer has a nightly job
- **WHEN** it has replaced all copies
- **THEN** the job is still checked, because it may have been lost by mistake
