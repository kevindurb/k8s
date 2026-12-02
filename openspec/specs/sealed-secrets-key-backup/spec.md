# sealed-secrets-key-backup Specification

## Purpose

Defines how the sealed-secrets controller's private keys are automatically, safely, and recoverably backed up off the cluster, so that loss of the cluster, the key secret, or both never renders existing SealedSecrets permanently undecryptable — without storing any root-of-trust material inside the cluster itself.

## Requirements

### Requirement: Automated periodic export of all sealing keys
The system SHALL export every `Secret` in `kube-system` labeled `sealedsecrets.bitnami.com/sealed-secrets-key` — current and rotated keys alike — on a fixed weekly schedule, without human intervention.

#### Scenario: Weekly backup runs unattended
- **WHEN** the weekly backup schedule fires
- **THEN** a new encrypted backup artifact containing all labeled key secrets is written to the backup volume

#### Scenario: Newly rotated key is captured automatically
- **WHEN** the controller mints a new sealing key (30-day rotation) before the next scheduled run
- **THEN** the following run includes that new key in the same artifact with no manual step

### Requirement: Backups are encrypted before persisting
The system SHALL encrypt backup material with an `age` recipient whose corresponding private key never exists inside the cluster; plaintext key material SHALL exist only in memory or a memory-backed temporary filesystem during the job's execution and SHALL never be written to the backup volume or any other disk.

#### Scenario: Artifact is opaque without the offline key
- **WHEN** an attacker reads the backup volume (PVC, any zvol replica, or a copy shipped to another store)
- **THEN** they obtain only age-encrypted ciphertext and no usable key material

#### Scenario: Plaintext never touches disk during the job
- **WHEN** the backup job runs and is interrupted at any stage
- **THEN** no plaintext key material is recoverable from any filesystem, only ciphertext or nothing

### Requirement: Backups are restorable without cluster access
An operator holding only the offline `age` private key and a backup artifact SHALL be able to decrypt it and recover all sealed-secrets key secrets without any cluster access, network access, or sealed-secrets tooling state.

#### Scenario: Offline restore drill succeeds
- **WHEN** an operator decrypts the latest artifact with the offline key and applies the recovered secrets in a freshly rebuilt cluster
- **THEN** the sealed-secrets controller accepts the restored keys and previously committed SealedSecrets decrypt again

### Requirement: Backup failures raise an alarm
The backup job SHALL report success to an external dead-man's switch (healthchecks.io) on every successful run, so that a failing or silently stopped backup is visible without anyone logging in.

#### Scenario: Job fails
- **WHEN** the export fails at any step (API error, encryption failure, write failure)
- **THEN** the job exits non-zero and no success signal is sent, triggering the dead-man's switch alert

#### Scenario: Job succeeds
- **WHEN** an artifact is written and verified non-trivially (non-empty, valid age armor/file)
- **THEN** the dead-man's switch is pinged exactly once for that run

### Requirement: Atomic writes and bounded retention
Each backup SHALL be written atomically (temp file + rename within the same filesystem) so an interrupted run never corrupts or truncates an earlier artifact, and the store SHALL retain only the N most recent artifacts (N = 12) plus a stable `latest` pointer.

#### Scenario: Interrupted run preserves prior backups
- **WHEN** the job is killed midway through producing a new artifact
- **THEN** previously written artifacts remain byte-identical and loadable

#### Scenario: Old artifacts are pruned
- **WHEN** a successful run completes and more than 12 dated artifacts exist
- **THEN** the oldest artifacts are removed, keeping the 12 most recent

### Requirement: Least-privilege execution
The backup workload SHALL run as a dedicated identity whose only cluster permissions are `get` and `list` on `secrets` in `kube-system`, confined to a dedicated namespace, with no other cluster or API permissions.

#### Scenario: Identity cannot act elsewhere
- **WHEN** the backup identity attempts to read secrets in any other namespace, or any non-secret resource beyond its read of `kube-system` secrets
- **THEN** the API server denies the request

### Requirement: Restore procedure is documented and periodically exercised
A step-by-step restore runbook SHALL exist in `docs/secrets.md`, and a manual decrypt-and-compare drill SHALL be performed at least quarterly, comparing the restored key fingerprint against `kubeseal --fetch-cert`.

#### Scenario: Quarterly drill confirms recoverability
- **WHEN** the operator performs the documented drill on the latest artifact
- **THEN** the decrypted key's certificate fingerprint matches the live cluster's `kubeseal --fetch-cert` fingerprint
