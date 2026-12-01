# Proposal

## Why

The cluster has no off-site backup. All application state lives in `zfs-local`
(OpenEBS LocalPV-ZFS) on drone-01/02/03, replicated between them by zrepl over
15-minute snapshots — but a replication mesh is not a backup: a stray
`zfs destroy`, a bad upgrade that corrupts volumes, or ransomware replicates
faithfully to all three copies in minutes. Immich's 318 GiB on the `rust` pool
is equally unprotected, but it is explicitly deferred out of this change.
`docs/backups.md` has carried a "design only, nothing built" host-level restic
design since 2026-11; this change replaces it with a Kubernetes-native design
that matches how the data is actually consumed and restored.

## What Changes

- **Every `zfs-local` PVC is backed up, no exceptions by policy.** Every
  namespace holding a `zfs-local` PVC gets a VolSync `ReplicationSource` using
  the restic data mover: CSI snapshot → temporary PVC → mover pod → restic
  repository in a Backblaze B2 bucket (`borg-k8s-backups`), one restic repo per
  PVC at `volsync/<namespace>/<pvc>`. Backup runs every 6 hours.
- **Retention**: `daily: 7, weekly: 4, monthly: 6`, prune every 7 days. Repos
  are per-PVC, so a prune bug in one repo cannot reach another's history.
- **Secret fan-out via External Secrets Operator (ESO).** A single SealedSecret
  (`volsync-restic-creds` in a new `backups` namespace) holds the shared B2
  application key and the restic repository password; ESO's kubernetes provider
  fans it out as a `restic-config` Secret into every namespace that needs one.
  `RESTIC_REPOSITORY` is plain, non-secret config in each `ExternalSecret`.
- **Manual sealing, not vault automation.** The restic password is sealed by
  hand into `backups` and is also stored in Bitwarden as the offline
  break-glass copy (cluster and git both gone ⇒ restore path still works).
  Bitwarden is not wired into the cluster as a provider.
- **Prometheus alerting** on backup health: a failing or stale `ReplicationSource`
  pages via the existing Alertmanager path.
- **Documentation**: `docs/backups.md` is rewritten to describe this design and
  the restore runbook; the never-built node-level zvol design is dropped.
- Out of scope: Immich / NFS `/media` (`rust` pool), etcd/control-plane backup,
  B2 bucket lifecycle automation (the bucket was created by hand and the
  `infra` Terraform repo is being retired), and the one-time retirement of
  `~/projects/infra`.

## Capabilities

### New Capabilities
- `volume-backups`: every PVC is continuously backed up to off-site object
  storage on a schedule, restorable per PVC, and monitored — covering scope,
  scheduling, retention, secret distribution, and alerting behavior.

### Modified Capabilities
(none — existing specs (`forgejo`, `tsgit`, …) are unaffected.)

## Impact

- New platform components: VolSync (operator + CRDs) and External Secrets
  Operator, deployed under `platform/` and synced via Argo CD like other
  platform pieces.
- New namespace `backups` for the source secret; per-namespace `ExternalSecret`
  + `Secret` in every namespace that owns a `zfs-local` PVC (~40).
- New CSI snapshot traffic: each backup creates and destroys a temporary
  snapshot-derived volume per PVC (cheap CoW clones on the local pools).
- New external dependency: Backblaze B2 (bucket `borg-k8s-backups`), accessed
  with a bucket-scoped application key. Ongoing cost ≈ storage of one full
  copy of unique volume data (~50 GiB today) — single-digit dollars per month.
- Secrets to create/rotate: shared restic password + B2 app key (SealedSecret);
  sealed-secrets master key remains the root of trust, per existing practice.
- Restore procedure changes from "none exists" to a documented runbook
  (`docs/backups.md`), validated with a planned restore drill as part of
  acceptance.
- `docs/backups.md` rewritten; `docs/storage-placement.md` gets a pointer.
