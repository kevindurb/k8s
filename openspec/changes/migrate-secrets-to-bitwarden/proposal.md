# Proposal

## Why

The cluster currently commits 24 SealedSecrets containing 41 values whose long-lived RSA ciphertext remains in Git history, while secret rotation requires resealing and committing manifests. Replace that model with Bitwarden Secrets Manager (BSM) so Git and Argo CD hold only secret references, then rotate eligible credentials from a verified, centralized synchronization path.

## What Changes

- Deploy Bitwarden's `sm-operator` as a platform component and bootstrap one deliberately scoped BSM project, one read-only machine account, and per-namespace copies of its authentication-token Secret out of band.
- Recreate the current 41 values in BSM unchanged, preserving byte-for-byte values and the existing 24 native Kubernetes Secret names and key sets so application workload references do not change.
- Replace every current `SealedSecret` with an explicitly mapped `BitwardenSecret`; Argo CD and CI will render references only, never plaintext application secret values.
- Migrate one application at a time through a verified single-owner handoff that prevents SealedSecrets garbage collection or competing controllers from deleting or overwriting the target Secret.
- After all values synchronize successfully, rotate eligible credentials in coordinated batches, updating upstream systems and BSM and restarting affected workloads as required. Data-encryption, signing, bootstrap, and structured credentials require application-specific handling rather than unconditional rotation.
- Retire the SealedSecrets controller, its key-backup workload, and their Argo CD applications after the migration and rollback window. Remove their manifests and retire or preserve the retained backup storage deliberately.
- Update repository secret-management conventions and runbooks, and reconcile the unimplemented `add-volsync-backups` credential plan so it does not reintroduce SealedSecrets or an unnecessary fan-out operator.
- **BREAKING:** BSM and its machine-token authentication become external dependencies for secret refresh and cluster reconstruction. Existing native Secrets continue serving pods during a BSM outage, but new or changed Secrets cannot synchronize until access is restored.

## Capabilities

### New Capabilities

- `bitwarden-secret-sync`: declarative BSM-backed synchronization of explicitly mapped values into same-named native Kubernetes Secrets, including authentication, ownership, refresh behavior, observability, and recovery.

### Modified Capabilities

- `sealed-secrets-key-backup`: remove the sealing-key export, monitoring, and restore requirements once no SealedSecrets remain and the backup workload is decommissioned without destroying retained data prematurely.

## Impact

- Affects all 24 SealedSecret manifests and their 21 consuming namespaces across `apps/`, `platform/`, and `infrastructure/`.
- Adds `platform/bws-operator` and `k8s.bitwarden.com/v1` `BitwardenSecret` resources; restores only the reusable parts of the retired Bitwarden integration, using the current chart and CRD rather than assuming the historical chart `2.0.3` configuration.
- Requires new BSM entries and UUID mappings, new machine tokens, and manually bootstrapped `bw-auth-token` Secrets. No plaintext values or tokens may be committed.
- Changes secret ownership and refresh operations but preserves native Secret names, keys, and application consumption patterns.
- Updates `docs/secrets.md`, repository conventions, the sealed-secrets backup runbook, and the planned credential-distribution portions of `add-volsync-backups`.
- Historical RSA ciphertext is not erased by migration. Rotating eligible values after migration is what retires exposure to those old values; credentials that cannot be rotated safely retain that historical risk and need an explicit exception.
