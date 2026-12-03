# Spec Delta

## Purpose

Every PVC in the cluster is backed up off-site on a schedule, restorable
per PVC, and monitored — so that pool loss, bad writes, or operator error
never means unrecoverable application state.

## ADDED Requirements

### Requirement: Complete coverage of zfs-local volumes
Every PersistentVolumeClaim bound to a `zfs-local` StorageClass SHALL be
backed up, with no per-app opt-in required. New PVCs SHALL be enrolled by
the standing configuration, not by a change to this capability.

#### Scenario: New app creates a PVC
- **WHEN** a new PVC is created in any namespace and binds to `zfs-local`
- **THEN** a scheduled backup configuration for that PVC exists (or is generated) without manual per-app steps

#### Scenario: Existing fleet inventory
- **WHEN** the set of `zfs-local` PVCs is enumerated in the cluster
- **THEN** each one has a corresponding backup configuration in effect

### Requirement: Scheduled, snapshot-consistent backups
Backups SHALL run on a fixed cadence (every 6 hours) and SHALL be taken from
a point-in-time CSI snapshot of the volume, not by reading the live volume.

#### Scenario: Scheduled run
- **WHEN** six hours elapse since the previous backup of a PVC
- **THEN** a backup is taken from a fresh CSI snapshot of that volume

#### Scenario: App running during backup
- **WHEN** a backup runs against a PVC whose workload is actively writing
- **THEN** the backup reflects the snapshot's point-in-time contents, not a torn mix of writes

### Requirement: Off-site, per-PVC repositories
Backup data SHALL be stored in the Backblaze B2 bucket `borg-k8s-backups`,
one restic repository per PVC at prefix `volsync/<namespace>/<pvc-name>`,
encrypted at rest by restic and reachable only with the shared restic
repository password.

#### Scenario: Repository isolation
- **WHEN** one repository is corrupted or pruned incorrectly
- **THEN** the repositories of all other PVCs remain intact

#### Scenario: Bucket access without credentials
- **WHEN** an actor without the restic password or the B2 application key accesses the bucket
- **THEN** the backup data is not readable

### Requirement: Retention and pruning
Each repository SHALL retain at least 7 daily, 4 weekly, and 6 monthly
snapshots, and pruning SHALL run at least every 7 days. Retention SHALL be
enforced per repository.

#### Scenario: Over-retention snapshots pruned
- **WHEN** a repository holds more snapshots than the retention policy allows
- **THEN** snapshots older than the policy are pruned during the scheduled prune cycle

### Requirement: Restore per PVC
A single PVC SHALL be restorable from the off-site repository to a new or
empty volume within the cluster, using the Runbook in `docs/backups.md`,
without restoring any other volume.

#### Scenario: Single-volume restore
- **WHEN** an operator follows the documented restore runbook for one PVC
- **THEN** that PVC's data is restored from the off-site repository without modifying any other volume

### Requirement: Credential distribution without per-namespace sealing
The shared restic repository password and B2 application key SHALL be stored
once in the `k8s` Bitwarden Secrets Manager project and materialized into each
consuming namespace by the existing `sm-operator` from an explicitly mapped
`BitwardenSecret` containing no secret values or machine tokens.

#### Scenario: Namespace onboarding
- **WHEN** a new namespace requires backup credentials
- **THEN** its bootstrapped authentication-token Secret and a `BitwardenSecret` referencing the three shared BSM entries yield a working `restic-config` without hand-sealing or committing credentials into that namespace

#### Scenario: No plaintext in git
- **WHEN** the repository is inspected
- **THEN** no plaintext restic password, B2 key, or BSM machine token appears in any committed file

### Requirement: Backup failure alerting
A Prometheus alert SHALL fire when a PVC's backup has failed or its last
successful backup is older than twice the backup interval, and SHALL route
to the existing Alertmanager path.

#### Scenario: Backup silently stops
- **WHEN** a PVC goes more than 12 hours without a successful backup
- **THEN** an alert fires and reaches the operator

#### Scenario: Backup recovers
- **WHEN** a failing backup succeeds again
- **THEN** the alert clears without manual intervention
