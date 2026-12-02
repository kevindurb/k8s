# Tasks

## 1. Operator prerequisites (manual, off-cluster)

- [ ] 1.1 Generate the age keypair offline (`age-keygen`); store the private key in the password manager (plus one offline copy, e.g. printed card); record the public recipient string. Verify: `age-keygen -y` reproduces the committed public key from the private key file, then the plaintext file is securely deleted. **DONE except plaintext deletion: keypair generated 2026-12-01, `age-keygen -y` matches the committed recipient `age142w22rltrlpsan0war7kzrqrjlc8r4j8q09dlu2crhk0dqng64mqp8vzr5`; private key awaits password-manager confirmation before shredding.**
- [x] 1.2 Create a healthchecks.io check named `sealed-secrets-key-backup` (period 7 days, grace 1 day); record the ping URL. Verify: check appears in the healthchecks dashboard in "new/waiting" state. **Check created by operator; ping URL recorded 2026-12-02; first job run pinged it successfully (job log).**
- [x] 1.3 Seal the ping URL into `platform/sealed-secrets-backup/healthcheck-sealed-secret.yml` (new `SealedSecret` in the `backups` namespace; mirror the existing per-node pinger pattern). Verify: no plaintext ping URL in the rendered kustomize output (`kustomize build platform/sealed-secrets-backup | grep -i healthchecks.io` shows only the sealed blob).

## 2. Manifests (`platform/sealed-secrets-backup/`)

- [x] 2.1 Namespace `backups`, `kustomization.yml` (namespace + resources), `app.yml` (Argo CD Application, project `apps`, auto-sync consistent with siblings), CRD-free; add `- sealed-secrets-backup/app.yml` to `platform/kustomization.yml`. Verify: `kustomize build platform/sealed-secrets-backup` and `kustomize build platform/` both render; `just check-kustomize` passes. **Note: no global `namespace:`/`namePrefix` in the kustomization — the Role must land in `kube-system`; resources carry explicit namespaces (see notes.md).**
- [x] 2.2 RBAC: `ServiceAccount` in `backups`; `Role` in `kube-system` granting only `get,list` on `secrets`; `RoleBinding` in `kube-system` binding it. Verify: after sync (or `kubectl auth can-i --as=system:serviceaccount:backups:sealed-secrets-backup ...`), list secrets in `kube-system` allowed, and any verb in any other namespace denied. **Verified with an ephemeral pod running as the SA (impersonation is stripped by the apiserver proxy, so `auth can-i --as` is meaningless here): `list secrets -n kube-system` → 200; `list secrets` in `default`/`backups`, `list pods`, `create secret` → 403.**
- [x] 2.3 PVC `sealed-secrets-backup` (`zfs-local`, RWO, 1Gi) + `CronJob` (weekly, `0 4 * * 0`): memory-backed `emptyDir` scratch; runs `alpine` pinned by digest with `kubectl age yq`; script exports `kubectl get secret -n kube-system -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml`, strips `metadata` noise via `yq`, encrypts to `sealed-secrets-key-<UTCts>.yaml.age` via `age -r <recipient>`, atomic `mv` into the PVC mount, refreshes a `latest.yaml.age` symlink, prunes to the newest 12 dated artifacts, pings healthchecks on success and exits non-zero otherwise. Verify: rendered manifest contains no plaintext key material and `age` recipient matches the public key from 1.1; yamllint/pre-commit clean. **Deployed and ran green on first manual run (exported 3 key secrets).**
- [x] 2.4 Document the one-time PV patch (`reclaimPolicy: Retain`) as a step run right after the PVC binds, in the change's notes / PR description (kustomize cannot set it). Verify: `kubectl get pv <pv> -o jsonpath='{.spec.persistentVolumeReclaimPolicy}'` returns `Retain` after the step. **Documented in `notes.md`; PV `pvc-964cae6e-6033-447a-8453-96271a5f7004` patched to `Retain` and verified 2026-12-02.**
- [x] 2.5 No gatus endpoint for this app (job, not a service) — do not add a `gatus.yml`; healthchecks.io is the monitor. Verify: manifests contain no gatus ConfigMap reference.

## 3. Deploy and verify end-to-end

- [x] 3.1 Merge; after Argo CD syncs, confirm namespace/SA/Role/RoleBinding/PVC/CronJob exist. Verify: `kubectl -n backups get all,pvc` shows the CronJob and PVC Bound. **Merged as 13e52d86; Argo CD synced (app `sealed-secrets-backup`); PVC bound after first run.**
- [x] 3.2 Trigger a manual run (`kubectl -n backups create job --from=cronjob/sealed-secrets-backup manual-$(date +%s)`); confirm exit 0, `latest.yaml.age` present, artifact header is age ciphertext (`head -c 20` shows the age magic), and healthchecks flips to "up". Verify: job log output + healthchecks dashboard. **Job `manual-1796219830` succeeded (log: "OK: wrote /backup/sealed-secrets-key-20261202T135714Z.yaml.age and pinged healthchecks"); artifact + `latest.yaml.age` symlink confirmed via read-only pod; header shows `age-encryption.org/v1`; ping returned HTTP 200. Dashboard flip to "up" to be confirmed by operator.**
- [x] 3.3 Apply the PV `Retain` patch (task 2.4) and confirm via the `kubectl get pv` command. Verify: reclaim policy is `Retain`. **`pvc-964cae6e-6033-447a-8453-96271a5f7004` → `Retain`.**
- [x] 3.4 First decrypt drill on the real artifact: bring `age` and the private key to a workstation (never the cluster), decrypt, and compare the restored key cert fingerprint against `kubeseal --fetch-cert` on the live cluster. Verify: fingerprints match exactly. **Matched: restored key `sealed-secrets-keyqmjnw` = live controller cert (sha256 F8:23:5B:C2:…:4D:91). Decrypted material shredded after comparison.**

## 4. Documentation

- [x] 4.1 Add a "Restoring sealed-secrets keys from backup" section to `docs/secrets.md`: where the artifact lives, the offline decrypt procedure, fingerprint comparison against `kubeseal --fetch-cert`, re-applying the key Secret(s) with `kubectl apply`, and that the controller picks them up (no restart). Verify: steps are followed exactly once as written (reuse 3.4 as the dry run).
- [x] 4.2 Add the quarterly drill note (cadence, what to compare, where recorded) to the same doc, plus the "PV is Retain — do not delete PVC/PV during incident cleanup" caveat and the zrepl-replica restore note. Verify: `docs/secrets.md` renders and links resolve. **Drill log seeded with the 2026-12-02 drill result.**

## 5. Final integration check

- [x] 5.1 `just check-kustomize` green; `git status` shows only intended files; healthchecks shows the check green from the manual run; CronJob remains scheduled (`kubectl -n backups get cronjob` shows next schedule). **`just check-kustomize` green; manual run pinged healthchecks successfully (HTTP 200; dashboard to be eyeballed by operator); `CronJob` shows `0 4 * * 0 Etc/UTC`.**

## Workflow follow-up

- Archive the change once merged and deployed (`/opsx-archive`).
- After the restic → B2 leg from `docs/backups.md` lands: confirm the backup zvol is included in the restore drill at least once.
- Mirroring the encrypted artifact into git was considered and rejected (adds GitHub token handling; zrepl + restic already provide off-site copies); revisit only if the restic leg slips.
