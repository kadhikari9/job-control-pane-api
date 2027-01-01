# Spec Delta

## ADDED Requirements

### Requirement: Send the time of its own clock
Whenever the connector gets in touch with the server, it SHALL send the time of its own clock. The list of copies SHALL show how far each clock is off.

#### Scenario: A clock that's ahead
- **GIVEN** the clock of a copy is 3 seconds ahead
- **WHEN** this copy has been there for 5 minutes
- **THEN** the list of copies says that its clock is about 3 seconds ahead

#### Scenario: A clock that was put right
- **GIVEN** the clock of a copy was 3 seconds ahead
- **WHEN** someone puts it right, and 10 minutes have passed
- **THEN** the list of copies says that it's less than half a second off
