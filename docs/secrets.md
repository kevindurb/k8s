# Secrets

## Sealed Secrets

Secrets are managed via [sealed secrets](https://github.com/bitnami-labs/sealed-secrets) (`platform/sealed-secrets`): commit `SealedSecret` CRs encrypted with the cluster's private key, and the `sealed-secrets-controller` (chart in `kube-system`, name `sealed-secrets-controller`) unseals them into native k8s `Secret`s that work unchanged with `env[].valueFrom.secretKeyRef` / `envFrom.secretRef`.

Workflow:

1. Create a plain Secret locally (never commit this):

```sh
kubectl create secret generic { NAME } \
  --from-literal={ KEY }='{ VALUE }' -o yaml > { NAME }.secret.yml
```

2. Seal it with the cluster key and write the `SealedSecret`:

```sh
kubeseal --controller-namespace kube-system --controller-name sealed-secrets-controller < { NAME }.secret.yml > { NAME }-sealed-secret.yml
rm { NAME }.secret.yml
```

To migrate an existing in-cluster `Secret` without ever writing plaintext to disk:

```sh
kubectl -n { NS } get secret { NAME } -o yaml \
  | yq 'del(.metadata.ownerReferences, .metadata.uid, .metadata.resourceVersion,
            .metadata.creationTimestamp, .metadata.managedFields,
            .metadata.labels, .metadata.annotations)' \
  | kubeseal --controller-namespace kube-system --controller-name sealed-secrets-controller -o yaml \
  > { NAME }-sealed-secret.yml
```

3. Commit the `SealedSecret` (see `apps/linkding/oidc-sealed-secret.yml` for an example) and reference the generated `Secret` by name as usual.

### Naming vs. kustomize `namePrefix`

The unsealed `Secret` is always named after the `SealedSecret`'s own `metadata.name` (`spec.template.metadata.name` is ignored), and sealed-secrets' default *strict* scope binds the ciphertext to that exact name + namespace. Every app sets `namePrefix: <app>-`, which kustomize applies to the `SealedSecret` name too, and kustomize does **not** rewrite `SealedSecret` references.

So the `SealedSecret`'s `metadata.name`, after the `namePrefix` is applied, must equal the name the app references:

- If the target name already starts with the prefix, use only the un-prefixed part: `metadata.name: secret` → `healthchecks-secret`.
- Otherwise the unsealed name becomes `<app>-<metadata.name>`, and the references must be updated to match: miniflux `postgres-secret` → `miniflux-postgres-secret`.

Seal with the **final (post-prefix) name**. When an existing in-cluster Secret's name differs from the final name, rename it while sealing (add `| yq '.metadata.name = "<final>"'` before `kubeseal`). `kubeseal --validate` reads the raw file, so validate against the post-prefix name: `yq '.metadata.name = "<final>"' { NAME }-sealed-secret.yml | kubeseal --validate`.

The controller's private key is the root of trust — back it up after installing or rekeying:

```sh
just -f platform/sealed-secrets/justfile export-secrets
```

**Never commit raw secret values — only `SealedSecret` encrypted data.**

## Backing up and restoring sealed-secrets keys

### What exists

A weekly `CronJob` (`sealed-secrets-backup`, Sundays 04:00 UTC, namespace `backups`) exports every `Secret` in `kube-system` labeled `sealedsecrets.bitnami.com/sealed-secrets-key` — the current key and every rotated key — and stores the result as an age-encrypted artifact on the `sealed-secrets-backup` PVC (`zfs-local`, so zrepl replicates the zvol to the other app nodes like any other `k8s/volumes` dataset).

- Artifacts: `sealed-secrets-key-<UTC timestamp>.yaml.age` in the PVC root, plus a `latest.yaml.age` symlink. The 12 newest artifacts are kept.
- Each artifact holds a `v1/List` with `type`, `metadata.name` and `data` for each key secret — nothing else. Plaintext exists only in memory during the job; the private `age` key never enters the cluster.
- The encryption recipient is an age public key committed in `platform/sealed-secrets-backup/cronjob.yml`. The **private key lives only in the operator's password manager** (plus one printed card). If that key is lost, the backups are unrecoverable — nothing else can decrypt them, by design.
- Success/failure is signaled to healthchecks.io (check name `sealed-secrets-key-backup`); silence means the backup is broken.

### Where the artifact lives

Primary: the PVC in the cluster (mounted at `/backup` inside the backup pods only). Copies: every zrepl replica of the underlying zvol on the other app nodes (and, eventually, the restic→B2 leg once it exists). To pull the file out of a *live* cluster, run a throwaway pod that mounts the PVC read-only:

```sh
kubectl -n backups run restore-copy --rm -i --restart=Never \
  --image=alpine:3.24 --overrides='{
    "spec": {
      "containers": [{
        "name": "restore-copy",
        "image": "alpine:3.24",
        "command": ["cat", "/backup/latest.yaml.age"],
        "volumeMounts": [{"name": "backup", "mountPath": "/backup", "readOnly": true}]
      }],
      "volumes": [{"name": "backup", "persistentVolumeClaim": {"claimName": "sealed-secrets-backup", "readOnly": true}}]
    }
  }' > sealed-secrets-key.yaml.age
```

(From a dead cluster, read the zvol from any node holding a zrepl replica instead — see the zrepl note below.)

### Restoring the keys (offline procedure)

You need only the artifact and the age private key. No cluster access, network, or sealed-secrets tooling is required to decrypt.

1. Copy the artifact to your workstation (command above, or from a replica).
2. Decrypt:

   ```sh
   age -d -i sealed-secrets-backup.agekey sealed-secrets-key.yaml.age > sealed-secrets-keys.yaml
   ```

3. Sanity-check the result: a `v1/List` whose items each carry `type: Opaque`, `metadata.name` (a `sealed-secrets-key*` name) and `data` (`tls.crt`/`tls.key`). Nothing else should be present.
4. If the cluster is alive, spot-check that the artifact contains the currently served key — compare fingerprints:

   ```sh
   kubeseal --fetch-cert --controller-name sealed-secrets-controller --controller-namespace kube-system \
     | openssl x509 -noout -fingerprint -sha256
   yq -r '.items[].data."tls.crt"' sealed-secrets-keys.yaml | while read -r c; do
     printf %s "$c" | base64 -d | openssl x509 -noout -fingerprint -sha256
   done
   ```

   The live fingerprint must appear in the list. (On a freshly rebuilt cluster there is nothing to compare against until step 5 is done — verify instead that the controller serves one of the restored keys afterwards.)
5. Re-apply the keys:

   ```sh
   kubectl -n kube-system apply -f sealed-secrets-keys.yaml
   ```

   The stripped YAML carries no `resourceVersion`, so `apply` creates or updates the key secrets in place. **No controller restart is needed** — the controller watches its key secrets and picks them up immediately; previously sealed SealedSecrets decrypt again.
6. Verify: create a throwaway SealedSecret and confirm the controller unseals it (or confirm an existing application using an old SealedSecret recovers). Delete the throwaway.

### The PV is Retain — do not "clean up" by deleting the PVC/PV

The `zfs-local` StorageClass deletes zvols when a PV is released, which would destroy the only copy of the backup (and zrepl would then prune its replicas too). The PV was manually patched to `reclaimPolicy: Retain` after binding. If you are wiping a namespace or the whole cluster, restore or copy the artifact off first, and never delete the PVC/PV until a replacement is confirmed working. Note that with `Retain`, recreating the PVC later conflicts with the lingering PV — import/clear it by hand when decommissioning for good; that is deliberate friction.

### zrepl replica restore

If the primary pool dies, the pod and PVC go with it, but the zvol holding the artifacts survives on every zrepl peer (`k8s/volumes` replicates to the other app nodes). Recovery: pick a surviving replica, `zfs send`/`zfs receive` it (or `zfs rollback` if a replica on the same node is current), then either temporarily mount the snapshot/clone on a node and copy the artifact out, or re-create a PV referencing the restored zvol so the `backups` namespace PVC binds again. The artifact is only kilobytes — if in doubt, copy it out before touching zvols.

### Quarterly drill

Cadence: once a quarter, reusing the restore procedure above end-to-end. Compare the decrypted artifact's fingerprints against `kubeseal --fetch-cert` on the live cluster (step 4). Success = fingerprint match; failure = treat as an incident and fix the backup before anything else. Record each drill below.

| Date       | Artifact                          | Result |
|------------|-----------------------------------|--------|
| 2026-12-02 | `sealed-secrets-key-20261202T135714Z.yaml.age` | PASS — restored `sealed-secrets-keyqmjnw` fingerprint matches `kubeseal --fetch-cert` (F8:23:5B:C2:D7:FE:C2:F5:AB:15:10:25:99:83:C0:12:F9:F6:F4:7D:6A:C0:FF:70:D6:CA:CD:D1:A5:80:4D:91) |

