# Secrets

## Bitwarden migration inventory

Inventory reconciled on 2026-12-03 against rendered Kustomize output and live native Secrets, without recording values or value digests:

- The current inventory is **23 Secrets containing 40 values across 20 namespaces**. Every rendered target exists live with the expected name and complete key set, and every target is currently owned by a SealedSecret.
- The original 24-Secret/41-value design inventory also listed `tsgit/tsgit-auth` (`TS_AUTHKEY`). The tsgit namespace, manifest, live SealedSecret, and native Secret were removed by `remove-tsgit-tekton`, so this is a retired entry rather than a migration target.
- No byte-identical values are shared between different native Secrets.
- `ci-runner/ci-runner-cloudinit` contains the same Tailscale auth key twice: once as `tailscale-authkey` and once embedded in `userData`. Both copies must be migrated and rotated together; synchronizing the Secret does not rerun cloud-init or reconfigure an existing VM.
- `tailscale/operator-oauth` `client_id` and `client_secret` remain separate credentials and require separate BSM mappings.

### BSM layout and limits

The organization uses the **Free Secrets Manager** plan: unlimited secret storage, at most 3 projects, and at most 3 machine accounts ([plan reference](https://bitwarden.com/help/secrets-manager-plans/)). The selected layout is **one BSM project** containing all entries and **one read-only machine account** authorized only for that project. Every consuming namespace receives a copy of the same token as `bw-auth-token`. Any token copy can therefore read every migrated value; token rotation must update every namespace copy before the old token is revoked.

Non-sensitive identifiers: organization `575f69b2-49f4-456d-bd6f-b14101103188`, project `k8s` (`9f9eadfd-c4e7-4fef-aa04-b515003bf64d`), and machine account `k8s-cluster`. On 2026-12-03, `bws project list` authenticated with the machine token and returned exactly the `k8s` project. The token was bootstrapped in `default/bw-auth-token` and copied to all 20 consuming namespaces; every copy contains only the `token` key and matches the source byte-for-byte.

Bitwarden's current Secrets Manager create/update API limits the encrypted value field to 35,000 characters (`EncryptedStringLength(35000)` in `SecretCreateRequestModel` and `SecretUpdateRequestModel`). The three values called out for size review are valid UTF-8 and far below that encrypted-field budget even after encoding/encryption overhead: `ci-runner/ci-runner-cloudinit:userData` is 1,190 bytes, `nut/nut-upsd-users:upsd.users` is 51 bytes, and `semaphore/semaphore-secret:SEMAPHORE_OIDC_PROVIDERS` is 386 bytes. These measurements contain no secret material.

### Token bootstrap and rotation

The access token is a high-value bootstrap credential. Never put it in Git, shell history, command arguments, logs, or chat. Generate tokens in the BSM machine-account page and keep the previous token valid until every namespace copy and dependent workload has been verified.

Bootstrap the staging copy with a hidden prompt. Bash:

```bash
read -rsp 'Bitwarden access token: ' BWS_TOKEN; echo
printf '%s' "$BWS_TOKEN" | kubectl -n default create secret generic bw-auth-token --from-file=token=/dev/stdin
unset BWS_TOKEN
```

Fish:

```fish
read --silent --prompt-str 'Bitwarden access token: ' BWS_TOKEN; echo
printf '%s' "$BWS_TOKEN" | kubectl -n default create secret generic bw-auth-token --from-file=token=/dev/stdin
set --erase BWS_TOKEN
```

For a new namespace, copy the already-bootstrapped source without printing its value:

```bash
NS=example
kubectl -n default get secret bw-auth-token -o json \
  | jq --arg namespace "$NS" '{apiVersion: "v1", kind: "Secret", metadata: {name: "bw-auth-token", namespace: $namespace}, type: "Opaque", data: {token: .data.token}}' \
  | kubectl create -f -
```

To reissue the token:

1. Create the replacement access token in BSM while leaving the old token active.
2. `kubectl -n default delete secret bw-auth-token`, then bootstrap the replacement with the hidden-prompt command above.
3. Replace each namespace copy in place without putting the value in arguments. This coalesces the per-namespace target metadata with the staged token and passes both objects through a pipe:

   ```bash
   for NS in $(kubectl get bitwardensecrets.k8s.bitwarden.com -A -o json | jq -r '.items[].metadata.namespace' | sort -u); do
     kubectl -n "$NS" get secret bw-auth-token -o json \
       | jq -s '.[0].data.token = .[1].data.token | .[0]' - \
           <(kubectl -n default get secret bw-auth-token -o json) \
       | kubectl replace -f -
   done
   ```

4. Wait at least one 300-second refresh interval. Verify every `BitwardenSecret` reports a current `SuccessfulSync` condition/last-success timestamp, the Prometheus target and alerts are healthy, and affected applications still run.
5. Revoke the old token only after all copies and the operator have succeeded with the replacement.

For cluster reconstruction, restore or reissue the machine token first, bootstrap `default/bw-auth-token`, install the `bws-operator` Application, copy the token to each namespace, then sync the declarative `BitwardenSecret` resources. Existing native Secrets need no migration during a temporary BSM outage.

### Deployed synchronization components

- Argo CD Application: `bws-operator`, pinned to chart `sm-operator` **2.0.3** from `https://charts.bitwarden.com/`.
- Operator image: `ghcr.io/bitwarden/sm-operator:2.1.0`.
- Namespace: `sm-operator-system`; refresh interval: **300 seconds** (the chart minimum is 180 seconds); cloud region: **US**.
- CRD: `bitwardensecrets.k8s.bitwarden.com`, served/storage version **`k8s.bitwarden.com/v1`**.
- Metrics: authenticated HTTPS on the chart's metrics Service at port 8443. The existing native Prometheus configuration scrapes it with the Prometheus service-account token; there is no Prometheus Operator or ServiceMonitor dependency. On 2026-12-03, Prometheus reported this target `up` and loaded the synchronization alert group successfully.
- kube-state-metrics exports each `BitwardenSecret`'s creation time, status condition values and transition times, and `lastSuccessfulSyncTime`. The operator reports a false `FailedSync` condition on failure and a true `SuccessfulSync` condition on success; both can coexist, so failure alerts compare their transition times. Native Prometheus rules alert on reconciliation errors, a failure newer than the last success, and successful synchronization older than three refresh intervals (15 minutes), routed through Alertmanager.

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

