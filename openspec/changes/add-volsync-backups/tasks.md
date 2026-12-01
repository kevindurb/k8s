# Tasks

## 1. Preconditions and credentials

- [ ] 1.1 Verify the B2 application key for `borg-k8s-backups` is scoped to that bucket only and carries the capabilities restic needs (listBuckets, readFiles, writeFiles, deleteFiles); confirm bucket is private and not world-readable
- [ ] 1.2 Add a lifecycle rule on `borg-k8s-backups` to abort incomplete multipart uploads after 7 days (manual, via B2 console/CLI — infra repo is retired); verify with `b2` CLI or console that the rule exists
- [ ] 1.3 Verify the `zfs-local` StorageClass has a working CSI VolumeSnapshotClass (create + restore a throwaway snapshot in a test namespace) and decide whether VolSync references it explicitly
- [ ] 1.4 Write down the restic password provenance: generated locally, stored in Bitwarden, printed copy filed; confirm it is NOT in any file that will be committed
- [ ] 1.5 Seal the source secret (`RESTIC_PASSWORD`, `B2_ACCOUNT_ID`, `B2_ACCOUNT_KEY`) into a new `backups` namespace as `volsync-restic-creds`; commit; verify `kubectl get secret -n backups volsync-restic-creds` exists after sync

## 2. External Secrets Operator and secret fan-out

- [ ] 2.1 Add ESO to `platform/` as its own Argo CD app (Helm, pinned version, Renovate tracked); verify ESO pods are healthy and `externalsecrets.external-secrets.io` CRDs exist
- [ ] 2.2 Add a `ClusterSecretStore` (or namespaced store in `backups`) using the `kubernetes` provider with a dedicated ServiceAccount + Role limited to `get` on `volsync-restic-creds` in `backups`
- [ ] 2.3 Add a template `ExternalSecret` (`restic-config`) pulling the three keys from the source, with static `RESTIC_REPOSITORY=b2:borg-k8s-backups:volsync/<namespace>/<pvc>`; verify one instance in a test namespace syncs (`kubectl get secret restic-config -n <ns>`)
- [ ] 2.4 Verify rotation path end-to-end once in the test namespace: edit source secret, see `restic-config` refresh (refreshInterval) without commits

## 3. VolSync installation

- [ ] 3.1 Add VolSync to `platform/` (Helm, pinned chart/app version); verify controller pods healthy and CRDs (`ReplicationSource`, `ReplicationDestination`) registered
- [ ] 3.2 Confirm the restic mover image runs on this cluster (pull, run `restic version` via a debug pod) and note the restic version in docs

## 4. Canary

- [ ] 4.1 Canary the two low-risk PVCs (`gatus-app-volume`, `linkding-data`): add `ReplicationSource` manifests with `trigger.schedule: "0 */6 * * *"`, `retain: {daily: 7, weekly: 4, monthly: 6}`, `pruneIntervalDays: 7`, `copyMethod: Snapshot`, `volumeSnapshotClassName` per 1.3
- [ ] 4.2 Verify each canary repo initializes in B2 (`restic snapshots` / B2 console shows `volsync/<ns>/<pvc>`), first backup completes, snapshot count grows on the second run
- [ ] 4.3 **Restore drill**: restore one canary PVC to a scratch zvol/PVC via `ReplicationDestination` (and once via raw `restic restore`), verify data, document exact commands in the runbook; delete scratch resources

## 5. Rollout to all PVCs

- [ ] 5.1 Generate `ReplicationSource` + `ExternalSecret` manifests for every namespace with a `zfs-local` PVC (script with yq from `kubectl get pvc -A`; commit the generated manifests, one pair per PVC)
- [ ] 5.2 Land namespaces in waves (canary namespaces first, then the rest) and confirm after each wave that scheduled backups fire and repositories initialize
- [ ] 5.3 Verify post-rollout inventory: count of healthy `ReplicationSource`s equals the number of `zfs-local` PVCs (script + manual spot check)

## 6. Monitoring and alerting

- [ ] 6.1 Expose backup health to Prometheus (kube-state-metrics `customResourceState` for `ReplicationSource` and/or VolSync controller metrics — decide against the running cluster, implement one)
- [ ] 6.2 Add PrometheusRule: `VolsyncBackupStale` when last successful sync > 12h (or never completed after creation + grace), and `VolsyncBackupFailed` on failure status; route to existing Alertmanager
- [ ] 6.3 Verify alert fires by suspending one canary's schedule / forcing a failure, then confirm it resolves after recovery and pages through the real Alertmanager path
- [ ] 6.4 gatus is not applicable to out-of-band backups; note in docs that Prometheus/Alertmanager is the single alert path for this

## 7. Documentation and cleanup

- [ ] 7.1 Rewrite `docs/backups.md`: architecture, credential custody (Bitwarden + sealed secret + re-mintable B2 key), restore runbook (ReplicationDestination and raw restic), rotation procedure, decommissioning a PVC (repo retention decision)
- [ ] 7.2 Update `docs/storage-placement.md` (pointer to new design; mark old design superseded) and `docs/secrets.md` if it inventories sealed secrets
- [ ] 7.3 `just check-kustomize` passes; `openspec validate add-volsync-backups --strict` passes
- [ ] 7.4 Final review: `git diff` of the whole change; confirm no plaintext secrets anywhere; confirm no NFS/`rust`/`immich` paths were touched

## Workflow follow-up

- After apply and a soak period (e.g. two weeks of clean 6h backups), consider unsealing the DR question: full-cluster restore drill into a scratch namespace using only Bitwarden + B2 + git.
- Revisit the deferred immich/`rust`-pool backup as a separate change.
- Retire `~/projects/infra` (user-owned, outside this repo).
