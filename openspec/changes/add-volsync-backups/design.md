# Design

## Context

See proposal.md for motivation. Current state that shapes this design:

- All app volumes live on `zfs-local` (OpenEBS LocalPV-ZFS zvols, ext4) across
  drone-01..03, replicated by zrepl. CSI snapshots on `zfs-local` were
  smoke-tested during the 2026-11 migration (create/restore/expand passed).
- `docs/backups.md` describes a never-built host-level design (systemd timers
  reading zvol clones). It is superseded by this change and will be rewritten.
- A Backblaze B2 bucket `borg-k8s-backups` exists, created by hand. The former
  `~/projects/infra` Terraform (S3 + IAM design) is being retired, not reused.
- Credentials: shared restic repo password + B2 application key. Bitwarden is
  the human break-glass store; sealed-secrets are the git-committed store.
- ~48 PVCs, ~46.5 GiB actual usage (measured via
  `kubelet_volume_stats_used_bytes`).

## Goals / Non-Goals

**Goals:**
- Every `zfs-local` PVC backed up off-site every 6h with no per-app opt-in.
- Per-PVC repositories; a single restore path that works without the rest of
  the cluster being healthy (as long as one node + B2 credentials survive).
- Backup/restore driven from git; secrets in git only as SealedSecrets.
- Observable: a missed backup must page, not sit silently green in YAML.

**Non-Goals:**
- Immich / NFS (`rust` pool) data — deferred, needs its own design (NFS has no
  CSI snapshots; different mover story).
- etcd / cluster state.
- Application-consistent (quiesced) backups — all backups are crash-consistent;
  Postgres-class apps recover via WAL replay, same guarantee as any snapshot.
- B2 bucket automation (lifecycle rules, key rotation automation) — the
  `infra` repo is being retired; bucket hygiene is manual for now (see Risks).
- VolumeSnapshots as a restore path per se; snapshots here are a consistency
  device for the backup, ephemeral to the backup job.

## Decisions

### 1. VolSync (restic mover) instead of host-level restic

The superseded design ran restic on hosts against zvol clones. Rejected now
because: nothing was built; it duplicates zrepl's snapshot machinery with no
CSI integration; restore was fully manual (find scratch node, clone, mount,
rsync); and it would need its own packaging on the bootc image.

VolSync runs the same snapshot→mover flow inside the cluster, is the
per-PVC-native tool for this exact problem, restores via a `ReplicationDestination`
(declarative, data-path identical to backup), and needs no host changes. Cost:
one more operator + CRDs, and backups only run while the cluster is up —
accepted.

### 2. B2 native backend (`b2:`), one bucket, per-PVC repos

Restic supports B2 natively; the native backend is preferred over the
S3-compatible endpoint (better error semantics, no S3 request pricing nuances,
first-class `prune`). Prefix layout `volsync/<namespace>/<pvc>` — one
repository per PVC, matching the VolSync model and this change's isolation
requirement. A shared bucket keeps lifecycle/billing simple; per-PVC repos keep
`restic prune` blast radius at one PVC. Alternative considered: one shared repo
for everything — rejected (lock contention between concurrent movers, and one
bad prune affects all data).

Trade-off accepted: no cross-PVC dedup. Fine — the data sets are uncorrelated
(databases, media-adjacent configs), and ~46 GiB total makes dedup worthless.

### 3. One shared restic password, fanned out by ESO

A single restic password for all repos keeps the human credential count at 1
(plus the B2 key). Confidentiality loss in any single namespace compromises
all repos — accepted for a single-operator homelab; the alternative (48
passwords) buys isolation at high rotation/operational cost.

Distribution: `SealedSecret` `volsync-restic-creds` in the new `backups`
namespace holds `RESTIC_PASSWORD`, `B2_ACCOUNT_ID`, `B2_ACCOUNT_KEY`. ESO
(`ClusterSecretStore`, `kubernetes` provider) reads **only** that secret via a
dedicated ServiceAccount + Role in `backups`. Each app namespace gets an
`ExternalSecret` producing `restic-config` (`RESTIC_REPOSITORY` is static,
non-secret config inline in the ExternalSecret; the three secrets are pulled
from the source). Bitwarden holds the offline copy of the password (+ printed
copy) for the cluster-and-git-gone scenario.

Alternative considered: pure sealed-secrets with per-namespace copies — no new
operator, but ~48 near-identical sealed secrets to maintain and rotate; every
rotation touches 48 files. ESO collapses rotation to one reseal. ESO's own
Bitwarden provider was rejected deliberately: it wires vault access into the
cluster for zero recovery benefit here.

### 4. Every PVC is enrolled; no exclusion list

Rule is "all `zfs-local` PVCs, always" — no per-app opt-out. Deciding what is
"not worth backing up" per app is a standing judgment call that silently
rots; volume sizes are small enough (46.5 GiB total) that backing up
everything is strictly simpler and cheaper than curating.

### 5. Schedule and retention

`every 6h` per PVC, `retain: daily 7, weekly 4, monthly 6`, prune every 7
days. At this data volume the incremental cost of 6-hourly snapshots is
negligible (restic dedups; the snapshot tree changes little between runs).
RPO ≈ 6h per PVC.

### 6. Alerting via Prometheus

VolSync exposes per-ReplicationSource status; surfaced to Prometheus via
kube-state-metrics `customResourceState` (or the VolSync controller metrics,
whichever proves cleaner at implementation time). PrometheusRule: alert when
`time() - lastSuccessTime > 12h` (two missed intervals) or when the source is
in a failed condition. Routes through the existing Alertmanager path. This
satisfies "backup exists" being observable rather than assumed.

### 7. Restore model

`ReplicationDestination` per restore, or `restic` directly from any host with
the password — both documented in `docs/backups.md`. Whole-namespace loss:
recreate PVCs (empty), restore into each via the destination, then let apps
start. An empty cluster restores by: reinstall cluster → apply manifests from
git → restore PVC data from B2 → start apps. App-consistent caveats (Postgres)
are documented, not solved, here.

Acceptance includes one real restore drill before the change is called done.

## Risks / Trade-offs

- **Crash-consistent only** → Accepted; WAL replay covers Postgres-class apps.
  Documented in the restore runbook.
- **ESO becomes a dependency of PIT recovery** — if ESO is broken, backup
  secrets don't fan out to *new* namespaces (existing `restic-config` Secrets
  persist). Mitigation: ESO is small, stable; and the DR path (Bitwarden +
  restic CLI by hand) does not depend on ESO.
- **B2 app key scope** — key must allow read/write/delete on the bucket (prune
  needs delete). A leaked key can destroy backups. Mitigation: key scoped to
  the single bucket; sealed-secret is the only in-cluster holder; B2-side
  lifecycle/object-lock left off deliberately (object lock would break
  `prune`). Bucket was created by hand — verify scoping and lifecycle (abort
  incomplete multipart uploads) as part of the change, since the Terraform
  that would have enforced this is being retired.
- **Snapshot churn from 6h cadence** — each run clones a snapshot; zvol clones
  are cheap and are destroyed by the mover on completion. Watch
  `zfs list` growth during rollout; cleanup janitor for orphaned clones if
  this shows up in practice.
- **All eggs in one bucket** — per-PVC repos limit blast radius of prune bugs
  but not of bucket deletion; mitigate with Bitwarden copy of credentials and
  (out of scope) B2 lifecycle/offsite copies.
- **kube-state-metrics schema for VolSync CRs varies by version** — alert may
  need implementing against the VolSync controller's own metrics instead;
  decide at apply time against the actual CRD/version.

## Rollout

1. Platform components: ESO, VolSync (Helm via app-of-apps, `platform/`),
   `backups` namespace, source SealedSecret (restic password + B2 key).
2. Canary: pick 2–3 low-risk PVCs (e.g. `gatus`, `linkding`), back up,
   **restore-drill** one of them end to end.
3. Roll out `ReplicationSource` for all `zfs-local` PVCs (generated manifests
   in each app dir or a shared overlay — decide at implementation, prefer
   generating per-app from a template + yq).
4. Alerts on; docs/backups.md rewrite; mark old design superseded.
