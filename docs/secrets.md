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

The first pilot is `searxng/searxng-secret`: BSM entry `searxng/searxng-secret/SEARXNG_SECRET` (`b91c355d-a66e-44e5-8382-b5150046b93b`), mapped explicitly by `apps/searxng/secret.yml`. The migration preserved the native Secret's UID and sole key, and the BSM/Kubernetes values match byte-for-byte. With `prune: false`, Argo CD reported the app `OutOfSync` until the detached live SealedSecret was deleted manually; it then returned to `Synced`.

The target-recovery test deleted the managed native Secret; `sm-operator` recreated it within four seconds with the expected key and its `BitwardenSecret` owner. A live rollback exercise was explicitly waived by the operator on 2026-12-03. If rollback is needed before SealedSecrets are retired:

1. Disable automated sync for the affected Application and the `bws-operator` Application so neither controller is recreated while paused.
2. Scale the operator down: `kubectl -n sm-operator-system scale deployment sm-operator-controller-manager --replicas=0`.
3. Remove the target Secret's `BitwardenSecret` ownerReference. Preserve the Secret; do not delete it.
4. Restore the archived SealedSecret without writing ciphertext to a file, for example `git show <detach-commit>^:apps/searxng/searxng-sealed-secret.yml | kubectl apply -f -`.
5. Verify the Secret's key set and values, and that its ownerReference is the restored SealedSecret.
6. To return to BSM, annotate the Secret with `sealedsecrets.bitnami.com/skip-set-owner-references=true`, remove the SealedSecret ownerReference, delete the SealedSecret, scale the operator back to one, and trigger the Application sync. Verify `SuccessfulSync=True` before re-enabling automated sync.

This rollback sequence is documented but unexercised; preserve the current native Secret and take the same digest check before attempting it.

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

4. Wait at least one 300-second refresh interval. Verify the operator logs no authentication errors, every `BitwardenSecret` still reports `SuccessfulSync=True`, the Prometheus `bitwarden-sm-operator` target is `up`, and affected applications still run. `lastSuccessfulSyncTime` advances only when a value actually changes, so an unchanged timestamp is expected after a token-only rotation.
5. Revoke the old token only after all copies and the operator have succeeded with the replacement.

For cluster reconstruction, restore or reissue the machine token first, bootstrap `default/bw-auth-token`, install the `bws-operator` Application, copy the token to each namespace, then sync the declarative `BitwardenSecret` resources. Existing native Secrets need no migration during a temporary BSM outage.

A live token-reissue rehearsal was explicitly waived by the operator on 2026-12-03. The procedure is documented but remains unexercised; the first real reissue must retain the old token until every namespace copy and synchronization has been verified.

### Migration completion and soak

The unchanged-value migration completed on 2026-12-03: **23 native Secrets and 40 keys** are managed by explicit `BitwardenSecret` mappings. All 23 reported `SuccessfulSync=True`, every live key set matched the inventory, no live or manifest SealedSecret remained under `apps/`, `platform/`, or `infrastructure/`, and all 69 Argo CD Applications were Healthy. At the completion check, every last-success timestamp was less than one 300-second refresh interval old (oldest 245 seconds).

The original 24-target/41-key inventory included `tsgit/tsgit-auth`; its namespace and Secret were already removed by the `remove-tsgit-tekton` change, so it is a documented exception rather than a missing migration. The unchanged-value soak starts at completion and must remain clean through the rotation preparation work before production credentials are changed.

## Credential rotation

Rotation changes the BSM value, not Git. For every credential:

1. Create the replacement at the upstream issuer and leave the old credential valid.
2. Update only the existing BSM UUID; never create a new entry or edit a UUID mapping for a normal rotation.
3. Wait up to 300 seconds for synchronization, or annotate the `BitwardenSecret` resource with a non-secret timestamp to force an immediate reconcile.
4. Restart or reload every consuming workload. Environment variables read at process start do not change automatically, and files mounted with `subPath` do not live-reload.
5. Verify the application or external consumer works with the replacement.
6. Revoke the old credential at the issuer only after all consumers have been verified. Updating the Kubernetes Secret alone does not revoke anything.

The BSM entry naming convention is `<namespace>/<target-secret>/<secret-key>`. The tables below identify the issuer and verification for each value. "Restart" means restart the consuming Deployment unless a narrower reload is explicitly documented.

On 2026-12-03, an isolated scratch update verified the full path: a BSM value change reached its native Secret after 278 seconds without a Git change, the Secret retained only the explicitly mapped key, and a restarted workload consumed the new value. The scratch BSM entry and Kubernetes resources were removed afterward.

### OIDC clients

Client IDs are configuration even when stored in a Secret. Preserve them unless deliberately replacing the client. Replace only the client secret in Pocket ID and BSM, then restart the relying application.

| Credential | Issuer | Consumers | Verification / old credential |
|---|---|---|---|
| `linkding/linkding-oidc/OIDC_RP_CLIENT_SECRET` | Pocket ID client | Linkding Deployment, `envFrom` | Complete an OIDC login after restart; Pocket ID now holds the new secret. Preserve `OIDC_RP_CLIENT_ID`. |
| `mealie/mealie-oidc/OIDC_CLIENT_SECRET` | Pocket ID client | Mealie Deployment, secret key ref | Complete an OIDC login; preserve Mealie's client ID and configuration URL. |
| `miniflux/miniflux-oidc/OAUTH2_CLIENT_SECRET` | Pocket ID client | Miniflux Deployment, `envFrom` | Complete an OAuth login; preserve `OAUTH2_CLIENT_ID` and redirect URL. |
| `donetick/donetick-secrets/DT_OAUTH2_CLIENT_SECRET` | Pocket ID client | DoneTick Deployment, secret key ref | Complete an OIDC login; preserve the client ID and PKCE configuration. |
| `romm/romm-secret/OIDC_CLIENT_SECRET` | Pocket ID client | RomM Deployment, secret key ref | Complete an OIDC login; preserve `OIDC_CLIENT_ID`, metadata URL, and redirect URI. |
| `grafana/grafana-secrets/GF_AUTH_GENERIC_OAUTH_CLIENT_SECRET` | Pocket ID client | Grafana Deployment, `envFrom` | Complete a Grafana OAuth login after restart; preserve the client ID. |
| `forgejo/forgejo-oidc/secret` | Pocket ID client | Forgejo Helm values / `forgejo-oidc` Secret | Complete a Forgejo OIDC login; preserve `forgejo-oidc/key`. |
| `semaphore/semaphore-secret/SEMAPHORE_OIDC_PROVIDERS` | Pocket ID clients, structured JSON | Semaphore Deployment | Update only the affected provider's secret, preserve valid JSON/client IDs, restart, and complete an OIDC login. Do not regenerate the entire JSON blindly. |
| `bindery/bindery-oidc/BINDERY_OIDC_POCKETID_CLIENT_SECRET` | Pocket ID client `bindery` | Bindery Deployment, env var via `BitwardenSecret` (`bindery-oidc`) | Complete an OIDC login via Pocket ID; preserve the client ID. Env var is issuer-bound via `BINDERY_OIDC_POCKETID_ISSUER`. |
| `focus-timer/focus-timer-secrets/OIDC_CLIENT_SECRET` | Pocket ID client `Focus Timer` (`b8dc944d-5221-49f4-ada5-6399019f07a9`) | Focus Timer Deployment, `envFrom` (`focus-timer-secrets`) | Issue a replacement client secret in Pocket ID, update BSM, restart the pod, and complete a login; preserve `OIDC_CLIENT_ID`. The client is group-restricted to `members`. |

### Application signing, API, and administrative credentials

| Credential | Issuer / generation | Consumers | Verification / old credential |
|---|---|---|---|
| `donetick/donetick-secrets/DT_JWT_SECRET` | Locally generated random signing key | DoneTick Deployment | Expect existing sessions to become invalid. Generate a replacement, update BSM, restart, verify login, then discard the old value. |
| `searxng/searxng-secret/SEARXNG_SECRET` | Locally generated random secret used for cryptography | SearXNG Deployment, `envFrom` | Generate a replacement, update BSM, restart, verify search and settings pages. Saved preference cookies are invalidated. |
| `romm/romm-secret/ROMM_AUTH_SECRET_KEY` | Locally generated HS256 signing key | RomM Deployment | Rotating invalidates every session and outstanding invite link, and channel configurations sealed with a key derived from it require their URLs/secrets to be re-entered. Update BSM, restart, verify login, and restore channel configuration before discarding the old key. |
| `f1timing/f1timing-secrets/F1TV_SECRET_KEY` | Locally generated persistent encryption key | F1 Timing Deployment | **Do not rotate.** It encrypts the saved F1 TV sign-in; upstream says to set it once and not change it. A replacement makes the saved password unreadable until the F1 account is signed in again. |
| `pocket-id/pocket-id-secret/STATIC_API_KEY` | Pocket ID API key | Out-of-band Pocket ID management scripts | Issue a replacement in Pocket ID, update BSM and every script/consumer, verify a read-only API call, then revoke the old key. |
| `grafana/grafana-secrets/GF_SECURITY_ADMIN_PASSWORD` | Grafana account | Grafana admin login | Change the existing account through Grafana, then update BSM; the environment variable is bootstrap-only. Verify an authenticated API/login before discarding the old password. |
| `forgejo/forgejo-admin/password` | Forgejo break-glass account | Forgejo admin login | Change the actual account with Forgejo's admin CLI/UI, then update BSM. Verify login. Preserve `username` unless intentionally renaming the account. |
| `semaphore/semaphore-secret/SEMAPHORE_ADMIN_PASSWORD` | Semaphore account | Semaphore admin login | Change the existing user through Semaphore, then update BSM. The environment password is bootstrap-only; verify a real login. |
| `pocket-id/pocket-id-secret/ENCRYPTION_KEY` | Pocket ID persistent encryption key | Pocket ID data | **Preserve.** No supported re-encryption procedure is documented; losing or changing it can make encrypted data unreadable. |
| `semaphore/semaphore-secret/SEMAPHORE_ACCESS_KEY_ENCRYPTION` | Semaphore persistent encryption key | Semaphore stored access keys | **Preserve.** No supported re-encryption procedure is documented. |
| `focus-timer/focus-timer-secrets/SESSION_SECRET` | Locally generated HMAC key (48 bytes) | Focus Timer Deployment, `envFrom` | Rotating logs every signed-in device out. Generate a replacement, update BSM, restart, and verify a fresh login. |
| `focus-timer/focus-timer-secrets/TOKEN_ENCRYPTION_KEY` | Locally generated AES-256-GCM key (`openssl rand -base64 32`) | Focus Timer Deployment, `envFrom` | **Preserve.** It decrypts stored Todoist tokens; a replacement makes every connected account unreadable until users reconnect Todoist. |
| `focus-timer/focus-timer-secrets/VAPID_PRIVATE_KEY` | Locally generated VAPID P-256 pair (`go run ./cmd/vapidgen`) | Focus Timer Deployment, `envFrom` | Rotate `VAPID_PUBLIC_KEY` and `VAPID_PRIVATE_KEY` together, restart, then re-subscribe every device; old subscriptions are rejected. |

### Databases

| Credential | Issuer / account | Consumers | Verification / old credential |
|---|---|---|---|
| `immich/immich-secret/POSTGRES_PASSWORD` | PostgreSQL role `immich`, database `immich` | Immich server (`DB_PASSWORD`); PostgreSQL bootstrap env | Use `ALTER ROLE immich PASSWORD ...` on the live database, update BSM, restart `immich-server`. Do not assume restarting PostgreSQL changes the existing role. Verify reads/writes, then retire the old password. |
| `miniflux/miniflux-postgres-secret/POSTGRES_PASSWORD` | PostgreSQL role `miniflux`, database `miniflux` | Miniflux app; PostgreSQL bootstrap env | Change the live role, update BSM, restart the app, verify feed reads/writes/polling. The database container's `POSTGRES_PASSWORD` is initialization-only. |
| `romm/romm-mariadb-secret/PASSWD` | MariaDB account `romm-user`, database `romm` | RomM Deployment (`DB_PASSWD`) | Use MariaDB account management to change `romm-user`, update BSM, restart RomM, verify database-backed pages. |
| `romm/romm-mariadb-secret/ROOT_PASSWORD` | MariaDB `root` account | Administrative access, not the RomM app | Change the live root account separately, update BSM, verify administrative login, then retire the old password. |

### External providers and monitoring

| Credential | Issuer | Consumers | Verification / old credential |
|---|---|---|---|
| `romm/romm-secret/SCREENSCRAPER_PASSWORD` | ScreenScraper account | RomM Deployment | Change the upstream password, update BSM, restart RomM, run a metadata lookup. Preserve `SCREENSCRAPER_USER` and endpoint settings unless intentionally changed. |
| `focus-timer/focus-timer-secrets/TODOIST_CLIENT_SECRET` | Todoist OAuth app | Focus Timer Deployment, `envFrom` | Reset the app secret in the Todoist developer console, update BSM, restart the pod, and reconnect a Todoist account. Preserve `TODOIST_CLIENT_ID` and the `https://focus-timer.beaver-cloud.ts.net/todoist/callback` redirect. |
| `smtp-relay/smtp-relay-secret/SMTP_RELAY_PASSWORD` | Mail provider / SMTP relay upstream | SMTP relay and all mail senders | Change the upstream password, update BSM, restart SMTP relay, send verification mail through Pocket ID/Mealie/Alertmanager, then revoke the old password. `SMTP_RELAY_SERVER` and `SMTP_RELAY_USERNAME` are configuration, not automatic rotation targets. |
| `healthchecks/healthchecks-secret/PING_KEY` | Healthchecks ping key | Seven Healthchecks CronJobs | Rotate the key at Healthchecks, update BSM, wait for the Secret refresh, and run or await all seven node jobs. Revoke the old key only after every node URL succeeds. |
| `nut/nut-upsd-users/upsd.users` | NUT `upsd.users` configuration | NUT server; Home Assistant and any other `upsc` clients | Update the account/password, update BSM, restart NUT, update Home Assistant's manual NUT credentials, and verify `upsc`/UPS status. Preserve valid NUT file syntax. |
| `alertmanager/alertmanager-secret/watchdog-url` | Healthchecks.io check URL | Alertmanager Watchdog webhook | Create a replacement check URL, update BSM, restart Alertmanager because the file uses `subPath`, verify webhook success and Watchdog delivery, then delete the old check. |

### Tailscale and CI runner

| Credential | Issuer | Consumers | Verification / old credential |
|---|---|---|---|
| `qbittorrent/qbittorrent-ts-auth-key/TS_AUTHKEY` | Tailscale auth key | qBittorrent Tailscale container | Existing node state is unaffected until the container registers again. Replace with a key carrying the required tag, update BSM, and verify a deliberate future registration before revoking the old key. |
| `ci-runner/ci-runner-cloudinit/tailscale-authkey` | Tailscale auth key | cloud-init plus the copy embedded in `userData` | Never rotate only one copy. Create a replacement key and runner material, update both BSM entries, recreate the VM deliberately, verify its tailnet node and Forgejo runner registration, remove stale registrations, then revoke old credentials. |
| `tailscale/operator-oauth/client_secret` | Tailscale OAuth client | Tailscale operator and all proxies | Rotate last with identical scopes/tags. Preserve `client_id`, update BSM, restart the operator, verify ingress/egress and proxy reconciliation, then revoke the old client secret. |

### Persistent-key exceptions

These values are explicitly retained rather than rotated:

- **Pocket ID `pocket-id-secret/ENCRYPTION_KEY`** encrypts persisted Pocket ID material. No supported re-encryption procedure is documented. Changing or losing it can make existing data unreadable.
- **Semaphore `semaphore-secret/SEMAPHORE_ACCESS_KEY_ENCRYPTION`** encrypts Semaphore's stored access keys. No supported re-encryption procedure is documented.
- **F1 Timing `f1timing-secrets/F1TV_SECRET_KEY`** encrypts the saved F1 TV account sign-in. Upstream documents it as set once and not changed. A replacement requires signing in to F1 TV again and leaves the old saved credential unreadable, so it is not an ordinary API-token rotation.

Both values were copied byte-for-byte during migration and have not been changed since. Their old RSA-encrypted ciphertext remains recoverable from Git history, so migration did not erase historical exposure. That residual risk is accepted until the upstream applications provide a tested key-rotation or re-encryption migration; do not attempt an ad hoc replacement. Revisit on upstream releases and record any supported procedure here before use. Back up the affected application data before any future attempt.

### Rotation log

| Date | Batch | Result |
|---|---|---|
| 2026-12-03 | DoneTick JWT, RomM auth, SearXNG secret | New BSM values reached Kubernetes; workloads restarted; all three HTTP endpoints returned 200. Session invalidation is expected. |
| 2026-12-03 | Pocket ID OIDC clients for Linkding, Mealie, Miniflux, DoneTick, RomM, Grafana, Forgejo, Semaphore | Client IDs and Semaphore JSON structure preserved. Every new secret authenticated at Pocket ID's token endpoint; all eight applications restarted and are Healthy. Interactive passkey logins remain a user-level check. |
| 2026-12-03 | Pocket ID `STATIC_API_KEY` | New key returned HTTP 200 for client management; the old key returned HTTP 401 after restart. No active in-repo management script still used the old key. |
| 2026-12-03 | Immich PostgreSQL, Miniflux PostgreSQL, RomM MariaDB application/root | Live roles/accounts changed, new credentials authenticated at the database, app consumers restarted, and all application HTTP checks returned 200. |
| 2026-12-03 | Grafana, Forgejo break-glass, Semaphore admin | Changed through native account APIs and verified with real logins. Semaphore used the running bootstrap password only as the required current-password proof; temporary management tokens were deleted. |

### Deployed synchronization components

- Argo CD Application: `bws-operator`, pinned to chart `sm-operator` **2.0.3** from `https://charts.bitwarden.com/`.
- Operator image: `ghcr.io/bitwarden/sm-operator:2.1.0`.
- Namespace: `sm-operator-system`; refresh interval: **300 seconds** (the chart minimum is 180 seconds); cloud region: **US**.
- CRD: `bitwardensecrets.k8s.bitwarden.com`, served/storage version **`k8s.bitwarden.com/v1`**.
- Metrics: authenticated HTTPS on the chart's metrics Service at port 8443. The existing native Prometheus configuration scrapes it with the Prometheus service-account token; there is no Prometheus Operator or ServiceMonitor dependency, and Prometheus reports the target `up`.
- kube-state-metrics exports each `BitwardenSecret`'s creation time, status condition values and transition times, and `lastSuccessfulSyncTime`. The operator reports `SuccessfulSync=True` on success. On failure it sets a `FailedSync` condition with status **False** (reason `ReconciliationFailed`) and never clears it, and `lastSuccessfulSyncTime` advances only when the operator actually writes the target Secret. Both are available for manual inspection, but no Prometheus rules or Alertmanager routes are maintained for Bitwarden synchronization: the former alert group was removed because a delta-polling operator makes "stale" meaningless and the inverted, never-cleared `FailedSync` condition made failure alerts latch indefinitely. Inspect the operator's `up` target, `controller_runtime_reconcile_errors_total`, and `BitwardenSecret` status directly instead.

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
