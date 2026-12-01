# Proposal

## Why

The sealed-secrets controller's private key is the root of trust for every `SealedSecret` in this repository (which is public) and in the cluster. Its only backup is a manual `just export-secrets` that dumps raw key material to stdout — unencrypted, unscheduled, unverified, and undocumented beyond one line in `docs/secrets.md`. A cluster loss (or fat-fingered deletion of the key secret) would make every committed SealedSecret unrecoverable. Keys rotate every 30 days, so any manual export goes stale on the same cadence.

## What Changes

- Add a new `platform/sealed-secrets-backup/` component (Kustomize root, Argo CD app-of-apps pattern like the rest of `platform/`) that runs a weekly CronJob:
  - Reads all `sealedsecrets.bitnami.com/sealed-secrets-key`-labeled secrets in `kube-system` (current + all rotated keys) via a dedicated ServiceAccount with `get,list` on secrets in `kube-system` only.
  - Pipes the key material through `age` encryption (recipient public key committed; the private key never enters the cluster) into a timestamped file on a PVC. Plaintext exists only in a memory-backed tmpfs, never on disk.
  - Keeps a bounded set of dated backups plus a stable `latest` pointer on the PVC; atomic rename for writes.
  - Pings the healthchecks.io dead-man's switch on success, matching the per-node pinger pattern.
- The backup PVC (`zfs-local` StorageClass) rides the existing zrepl replication mesh to the other app nodes, and later the planned `docs/backups.md` restic→B2 leg (client-side encrypted) — no pipeline changes needed for either.
- The age private key is stored offline in the operator's password manager; it is never committed, never in-cluster. Backup is ciphertext at every hop.
- PV for the backup PVC gets `reclaimPolicy: Retain` so accidental PVC/namespace deletion cannot cascade into destruction of the replicated zvol.
- `docs/secrets.md` gains a restore runbook (decrypt offline, apply key secret(s), verify) plus a note that backup verification is a manual periodic decrypt drill — it cannot be automated in-cluster without bringing the private key in, which defeats the design.
- No changes to the sealed-secrets controller itself, its chart values, or any existing SealedSecret.

## Capabilities

### New Capabilities
- `sealed-secrets-key-backup`: Automated, encrypted, replicated, and periodically refreshed backup of the sealed-secrets controller private keys, restorable offline without cluster access.

### Modified Capabilities
<!-- none -->

## Impact

- New app dir `platform/sealed-secrets-backup/` (deployment manifests, RBAC, PVC, gatus/healthchecks wiring as applicable) wired into `platform/kustomization.yml`; possibly a new `backups` namespace (decided in design).
- New key material handling policy documented in `docs/secrets.md` (age key lives in the operator's password manager; never in git or the cluster).
- New external dependency: none at runtime beyond an `age`-capable container image; the only credential introduced is the age recipient public key (non-secret).
- One manually provisioned persistent secret: the age private key, held by the operator — losing it orphans all backups.
- Cluster: new namespace/RBAC limited to `get,list` on `secrets` in `kube-system` (the smallest practical grant; RBAC cannot be scoped to the label or to known key names since rotated keys have unpredictable names).
- Out of scope: the restic→B2 off-site leg itself (tracked by `docs/backups.md`), backing up anything besides the sealed-secrets keys, automated in-cluster decryption/verification.
