# Spec Delta

## MODIFIED Requirements

### Requirement: Synchronization failures are observable
The system SHALL expose synchronization status and operator metrics so failures and staleness can be inspected, and SHALL NOT maintain alert rules for Bitwarden Secrets Manager synchronization.

#### Scenario: BSM outage is visible in status and metrics
- **WHEN** BSM cannot be reached or authentication fails
- **THEN** the failure is visible in the `BitwardenSecret` status conditions and the operator reconciliation metrics

#### Scenario: No Bitwarden synchronization alerts are emitted
- **WHEN** a `BitwardenSecret` is unchanged, fails to synchronize, or recovers
- **THEN** Prometheus emits no Bitwarden Secrets Manager alert and Alertmanager delivers no notification for it
