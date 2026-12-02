# Spec Delta

## Purpose

Synchronize explicitly selected Bitwarden Secrets Manager values into native Kubernetes Secrets without exposing application secret values to Git, Argo CD, or CI.

## ADDED Requirements

### Requirement: Declarative references contain no secret values
The system SHALL represent each managed secret as a `BitwardenSecret` containing only its BSM organization, target name, explicit UUID-to-key mappings, and an authentication-token Secret reference. Git MUST NOT contain plaintext values or tokens.

#### Scenario: GitOps rendering does not expose application secrets
- **WHEN** Argo CD or CI renders an application containing a managed secret
- **THEN** the rendered resource contains the `BitwardenSecret` reference and UUID mappings but no plaintext application values or machine tokens

### Requirement: Existing native Secret contracts are preserved
Migration SHALL preserve each target Secret's final post-prefix name, namespace, complete key set, and byte-for-byte values, including multiline and structured values, so existing consumers require no reference changes.

#### Scenario: Multi-key Secret migrates unchanged
- **WHEN** an existing SealedSecret-backed Secret is migrated to BSM
- **THEN** the BSM-managed Secret has the same name, namespace, keys, and values as before migration and every existing workload reference remains valid

### Requirement: Authentication is scoped and bootstrapped out of band
Each participating namespace SHALL have an authentication-token Secret backed by a revocable BSM machine account authorized only for its required projects. Tokens MUST NOT be committed or depend on BSM synchronization for their own creation.

#### Scenario: Missing or invalid authentication cannot damage an existing Secret
- **WHEN** the operator cannot authenticate or read the configured token
- **THEN** synchronization reports a failure and the existing target Secret's data remains unchanged

### Requirement: Migration has a single owner and preserves availability
Each target Secret SHALL have exactly one active reconciling owner during migration, and removing its SealedSecret MUST NOT garbage-collect the Secret before BSM ownership and synchronization are verified.

#### Scenario: SealedSecret ownership is retired safely
- **WHEN** a migrated SealedSecret is removed after ownership detachment and BSM verification
- **THEN** the native Secret remains continuously available with its complete data and no second controller overwrites it

### Requirement: Mapped values synchronize without Git changes
The system SHALL refresh explicitly mapped BSM values on a configurable interval and recreate a missing target Secret. Unmapped values accessible to the machine account MUST NOT be added to the target Secret.

#### Scenario: BSM value update reaches Kubernetes
- **WHEN** an operator changes a mapped value in BSM without changing Git
- **THEN** the target Secret reflects that value after the next synchronization interval and contains only its explicitly mapped keys

#### Scenario: Deleted target Secret is recovered
- **WHEN** a target Secret is deleted while its `BitwardenSecret` and authentication remain valid
- **THEN** a subsequent synchronization recreates it with the complete mapped data

### Requirement: Synchronization failures are observable
The system SHALL expose synchronization status and operator metrics and SHALL alert through the existing monitoring path when synchronization fails or becomes stale.

#### Scenario: BSM outage raises an actionable failure
- **WHEN** BSM cannot be reached or authentication fails beyond the allowed refresh interval
- **THEN** the failure is visible in resource status or metrics and the existing alert path notifies the operator

### Requirement: Existing Secrets tolerate BSM outages
Loss of BSM connectivity SHALL NOT remove or blank existing native Secrets. Recovery after a cluster rebuild SHALL require only the declarative references, valid replacement or restored machine tokens, and BSM access.

#### Scenario: Secret refresh resumes after an outage
- **WHEN** BSM connectivity or authentication is restored after an outage
- **THEN** existing Secrets have remained intact and subsequent synchronization resumes without re-encrypting or editing every manifest

### Requirement: Credential rotation preserves dependencies
Rotation of an eligible credential SHALL coordinate its upstream issuer, BSM value, and affected workloads, and SHALL verify the replacement before revoking the old credential.

#### Scenario: OIDC client secret rotates without losing the client configuration
- **WHEN** an OIDC client secret is rotated after migration
- **THEN** Pocket ID and BSM contain the new secret, the relying application restarts or reloads successfully, and the old secret is revoked only after verification

### Requirement: Persistent cryptographic keys require specific runbooks
Persistent data-encryption keys, signing keys, bootstrap credentials, and structured configuration values MUST NOT be rotated as ordinary tokens without an application-supported procedure and a documented impact assessment.

#### Scenario: Pocket ID encryption key is considered for rotation
- **WHEN** the Pocket ID `ENCRYPTION_KEY` is considered for rotation
- **THEN** it is preserved unless a tested application-supported re-encryption or recovery procedure demonstrates that existing encrypted data remains readable
