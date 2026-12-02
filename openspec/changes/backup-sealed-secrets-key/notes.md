# Deployment notes — backup-sealed-secrets-key

## One-time manual step: PV `reclaimPolicy: Retain` (task 2.4/3.3)

`zfs-local` defaults new PVs to `Delete`, which would destroy the backup zvol — and make zrepl prune its replicas — if the PVC or namespace is ever deleted. kustomize cannot set this; it must be patched by hand **right after the PVC binds** (task 3.3):

```sh
PV=$(kubectl get pv -o jsonpath='{.items[?(@.spec.claimRef.namespace=="backups")].metadata.name}')
kubectl patch pv "$PV" -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
kubectl get pv "$PV" -o jsonpath='{.spec.persistentVolumeReclaimPolicy}'   # expect: Retain
```

This is deliberate friction: with `Retain`, recreating the PVC later conflicts with the lingering PV and must be resolved by hand — that is the point.

## Deploy order

1. Merge to `main`; Argo CD (`platform/sealed-secrets-backup/app.yml`, auto-sync) creates the `backups` namespace (PSA `restricted`), SA, Role/RoleBinding in `kube-system`, PVC, SealedSecret (→ `sealed-secrets-backup-healthcheck`), and the CronJob.
2. PVC binds → apply the PV `Retain` patch above (task 3.3).
3. Trigger a manual run (task 3.2):

   ```sh
   kubectl -n backups create job --from=cronjob/sealed-secrets-backup manual-$(date +%s)
   kubectl -n backups logs -l job-name=<job-name> -f
   ```
4. First decrypt drill (task 3.4) — reuse the runbook in `docs/secrets.md` ("Restoring sealed-secrets keys from backup"), with the artifact copied off the PVC via a throwaway read-only pod (see that doc).

## Verification checklist (post-sync)

- `kubectl -n backups get all,pvc` — CronJob present, PVC `Bound`.
- `kubectl auth can-i list secrets -n kube-system --as=system:serviceaccount:backups:sealed-secrets-backup` → `yes`
- `kubectl auth can-i get secrets -n default --as=system:serviceaccount:backups:sealed-secrets-backup` → `no`
- `kubectl auth can-i create secrets -n kube-system --as=system:serviceaccount:backups:sealed-secrets-backup` → `no`
- CronJob is `suspended: false`, next schedule listed.
- healthchecks.io check `sealed-secrets-key-backup` flips to "up" after the manual run (it stays silent on failure — alarm = silence).

## Deliberate deviations / decisions taken during implementation

- No kustomize `namespace:`/`namePrefix:` globals; each resource carries an explicit namespace instead. The Role/RoleBinding must live in `kube-system` (RBAC cannot cross namespaces), and the PVC/CronJob must keep the exact names from the spec. Convention trade-off accepted; `docs/secrets.md` and these notes are the reference.
- The job runs as uid/gid 1000 with a read-only rootfs, all capabilities dropped, seccomp `RuntimeDefault`; Alpine packages install into a `--usermode` root inside the memory-backed `emptyDir` (`/scratch/apkroot`) so the rootfs stays read-only and nothing package-related touches the PVC or the node image store.
- Plaintext exists only in `/scratch` (tmpfs) and is removed by an EXIT trap; the artifact on the PVC is age ciphertext only.
- The artifact is written to a temp name in the same directory and `mv`'d into place (atomic on the same fs); `latest.yaml.age` is a symlink swapped via temp symlink + `mv -T`; retention keeps the 12 newest dated artifacts.
- `PING_URL` holds the full healthchecks.io ping URL (check `sealed-secrets-key-backup`); SealedSecret is `sealed-secrets-backup-healthcheck` in `backups`. No plaintext URL anywhere in the repo.
- age recipient (public, committed): `age142w22rltrlpsan0war7kzrqrjlc8r4j8q09dlu2crhk0dqng64mqp8vzr5`. Private key lives only in the operator's password manager (+ printed card); **it is not in this repo, the cluster, or any backup.**

## Rollback

Delete the Argo CD app (`platform/sealed-secrets-backup`) and the `backups` namespace. Leave the PV (Retain) in place until the backup is confirmed redundant elsewhere; remove it manually when truly done. No other cluster state is touched; sealed-secrets itself is unaffected.
