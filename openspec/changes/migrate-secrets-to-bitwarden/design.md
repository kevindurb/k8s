# Design

## Context

See `proposal.md` for motivation and `specs/bitwarden-secret-sync/spec.md` for the behavioral contract.

The current 24 SealedSecrets render into 24 native Secrets across 21 namespaces. Their final names, keys, and consumers are already stable; applications consume ordinary Kubernetes Secrets, so the migration can happen entirely at the controller/resource layer. Argo CD auto-syncs with `prune: false`, meaning Git removal does not remove a live SealedSecret or Argo CD Application.

BSM was emptied after the previous migration, so every entry, project, machine account, token, and UUID mapping will be created new. The historical `platform/bws-operator` and name-reference component are useful references only; the current chart and CRD differ from chart `2.0.3`.

The current Bitwarden controller reads the token from the `BitwardenSecret` namespace, synchronizes on a configurable interval (300 seconds by default), patches an existing target Secret, and sets its own controller reference only when it creates the target. A failed BSM pull does not clear existing Secret data.

The unimplemented `add-volsync-backups` change currently plans a new SealedSecret plus External Secrets Operator fan-out and explicitly rejects a cluster-wired Bitwarden provider. That decision is superseded by this change and must be reconciled before either plan is applied.

## Goals / Non-Goals

**Goals:**

- Keep application plaintext out of Git, Argo CD rendering, Redis, and CI.
- Preserve every native Secret name, namespace, key, and value during the initial migration.
- Use least-privilege, revocable BSM authentication with an out-of-band bootstrap and recovery path.
- Make each ownership handoff reversible and independently verifiable before proceeding.
- Separate ordinary credential rotation from application-specific cryptographic-key handling.
- Avoid introducing any new SealedSecrets after retirement.

**Non-Goals:**

- Claiming end-to-end post-quantum cryptography for BSM, its API transport, or Kubernetes Secret storage.
- Rewriting Git history or assuming migration retroactively protects previously committed values.
- Rotating every value unconditionally, especially persistent data-encryption keys and bootstrap credentials.
- Changing application workload references or moving applications to a different Secret interface.
- Implementing VolSync itself or migrating unrelated infrastructure.
- Deleting the retained sealing-key backup PV, zvol, artifacts, or replicas without separate explicit confirmation.

## Decisions

### 1. Synchronize in the destination cluster with `sm-operator`

Use Bitwarden's current `sm-operator` Helm chart as a pinned Argo CD platform application. Each app commits a `k8s.bitwarden.com/v1` `BitwardenSecret`; the operator creates or patches the native Secret from BSM.

This preserves the current trust boundary: Argo CD and CI see only CR metadata and UUIDs. Alternatives considered:

- SOPS + KSOPS with Argo rendering: rejected because plaintext Secrets would enter the repo-server and Redis cache and CI would need a decryption identity.
- An in-cluster SOPS operator: rejected because the suitable implementation is alpha and other reviewed operators have PQ-compatibility or MAC-validation limitations.
- Continuing SealedSecrets with a PQ envelope: rejected because it retains two encryption/key-recovery systems without delivering the desired centralized rotation workflow.

### 2. Preserve final names explicitly; do not restore the old name-reference component

Set each `BitwardenSecret.spec.secretName` to the already-rendered final native Secret name listed in the inventory below. Set `metadata.name` so Kustomize produces the intended CR name, but do not let a component prefix `spec.secretName` a second time.

Use `organizationId`, the namespace-specific `projectId`, `onlyMappedSecrets: true`, explicit `map` entries, and `authToken.secretName: bw-auth-token`. Explicit UUID mappings avoid duplicate-name ambiguity and ensure that unrelated values accessible to a machine account are never dumped into an application namespace.

The historical component remains unnecessary because workload references do not change. It also lacks coverage for CronJobs, KubeVirt cloud-init, Helm `existingSecret`, Tailscale's implicit Secret, and NUT's projected Secret source, making a partial restore more dangerous than explicit final names.

### 3. Use one BSM project and one machine account

Use one BSM project (`k8s`) for all entries and one read-only machine account (`k8s-cluster`) authorized only for that project, as explicitly selected for the Free Secrets Manager plan. Every consuming namespace receives a copy of the same `bw-auth-token` Secret with key `token`.

The Free plan allows 3 projects and 3 machine accounts, so this layout fits without additional purchases. The single project and account deliberately centralize access: any token copy can read every migrated value, and there is no secret-read isolation or independent token revocation between namespaces or domains. Token rotation must update every namespace copy before the old token is revoked.

Bootstrap token Secrets interactively from the password manager or an ephemeral process without putting tokens in Git, shell history, process arguments, logs, or manifests. Recovery can reissue the token without changing any `BitwardenSecret` UUID mappings.

### 4. Use a two-sync ownership handoff for each Secret

Populate and verify BSM entries before changing the live owner. Then migrate each Secret through two small Git syncs:

1. **Detach the Git resource:** remove only the old SealedSecret manifest and sync the app. Because pruning is disabled, the live SealedSecret remains and the Application stays `OutOfSync` until the untracked resource is deleted manually.
2. **Detach live ownership and delete manually:** annotate the native Secret with `sealedsecrets.bitnami.com/skip-set-owner-references: "true"`, remove its existing SealedSecret ownerReference, and delete the now-untracked SealedSecret. Verify that the native Secret and all keys remain and the Application returns to `Synced`.
3. **Introduce BSM ownership:** add the `BitwardenSecret` in a second commit and sync. The operator patches the existing Secret with identical BSM values rather than creating a replacement with a new UID.
4. **Verify before continuing:** compare key sets and value digests without printing values, check `SuccessfulSync`, verify the application, and test a harmless synchronization or forced refresh where practical.

The annotation prevents the old controller from reattaching ownership during the handoff; it can be removed only after the SealedSecret is gone. At no point should both controllers be allowed to reconcile different values into the same target.

Rollback before step 3 is to restore the SealedSecret manifest and let its controller adopt the still-present native Secret. After step 3, suspend reconciliation and remove BSM ownership first, then restore the SealedSecret. The sealing keys and age-encrypted backup remain available throughout migration, rotation, and the final rollback window.

The forward pilot and deleted-target recreation were exercised successfully. The operator explicitly waived a live control-plane rollback exercise on 2026-12-03; the rollback steps are documented in `docs/secrets.md` but remain unexercised, so any real use must first disable Argo auto-sync and preserve the current Secret.

### 5. Treat value transfer as a secure data operation

Create BSM entries directly from the current native Secrets through an interactive local process. Do not write plaintext into the repository, command history, CI output, or persistent temporary files. Check BSM value-size limits for `userData`, `upsd.users`, and `SEMAPHORE_OIDC_PROVIDERS` before the pilot.

Record only non-sensitive metadata in Git: final Secret name, key names, BSM project, and new UUIDs. Verification may compare per-key SHA-256 digests or byte lengths locally, but logs must contain only key names, counts, and match/mismatch status.

### 6. Make synchronization health observable

Enable the chart's metrics Service and add a dedicated authenticated HTTPS scrape job to the existing native Prometheus configuration; the cluster does not run Prometheus Operator or support ServiceMonitor resources. Export `BitwardenSecret` conditions and `lastSuccessfulSyncTime` through kube-state-metrics custom-resource state, and add native Prometheus rules for repeated failed reconciliation, failed status, and a target that exceeds the successful-refresh threshold. Route them through the existing Alertmanager path.

A BSM outage is not a data-loss event: existing native Secrets stay in place. It is an availability event for updates and recovery, so alerting must cover authentication failure, API unavailability, and stale `LastSuccessfulSyncTime`. Gatus is not the primary health signal for this controller.

Document cluster reconstruction as: restore or reissue each machine token, create the token Secrets, install the operator, then sync the declarative references. Existing native Secrets require no migration when BSM is temporarily unavailable.

### 7. Rotate only after every Secret synchronizes cleanly

Complete and soak the unchanged-value migration first. Then rotate in dependency order, with an application-specific runbook for each value or related group:

1. Low-risk session/signing values and replaceable API credentials.
2. OIDC clients, coordinating Pocket ID, BSM, and the relying application.
3. Database and administrative accounts through their application/database management interfaces.
4. External-provider credentials, monitoring endpoints, SMTP, and NUT consumers.
5. Tailscale and CI-runner credentials last because of their infrastructure blast radius.
6. Persistent encryption and unclear keys only with a separately verified application-supported procedure.

Every rotation verifies the new credential before revoking the old one. Updating a Kubernetes Secret does not restart environment consumers, reload `subPath` mounts, rerun cloud-init, or update out-of-repo consumers automatically.

### 8. Retire SealedSecrets only after rotation and the rollback window

Keep the dormant SealedSecrets manifests in Git history, controller keys, and backup artifacts available while migration and rotation settle. At the end:

- Confirm no live `SealedSecret` resources remain.
- Remove the SealedSecrets and backup Applications manually and delete their parent-kustomization entries.
- Remove the backup CronJob, RBAC, healthcheck, and their manifests before removing the controller.
- Preserve the `Retain` backup PV and its artifacts by default. Any PV/zvol/replica destruction requires a separate explicit confirmation and the precautions in `docs/secrets.md`.
- Replace the old restore drill with a BSM token-reissue and scratch-namespace synchronization drill.

### 9. Supersede the VolSync credential-distribution decision

Before `add-volsync-backups` is implemented, revise its planned source SealedSecret and ESO fan-out to use BSM projects and per-namespace `BitwardenSecret` resources for restic credentials. ESO is no longer justified solely for that fan-out.

If VolSync is implemented first despite this dependency, migrate its new SealedSecret before the SealedSecrets controller is retired. This change does not alter VolSync's backup schedule, storage, or restore design.

## Risks / Trade-offs

- **BSM becomes an external availability dependency** → Existing Secrets persist during outages; alert on stale sync and document token reissue plus cluster-rebuild order.
- **Each namespace token copy can read every migrated value** → Keep the single machine account read-only and restricted to the one BSM project, bootstrap out of band, and rotate every namespace copy before revoking the old token.
- **SealedSecrets garbage collection deletes a live Secret** → Use the two-sync detach procedure and verify the native Secret before introducing BSM reconciliation.
- **Argo CD recreates an old resource or leaves it orphaned** → Remove the old manifest and sync before manual deletion; remove Argo CD Applications explicitly during final retirement because pruning is disabled.
- **Structured or multiline values are corrupted** → Transfer bytes directly, verify per-key digests, and check size limits before migration.
- **Stale or incomplete BSM mappings blank required keys** → Require `onlyMappedSecrets: true`, compare complete key sets, and keep the old rollback path until every consumer is verified.
- **Operator or API failure goes unnoticed** → Monitor reconciliation status and last-success time through Prometheus/Alertmanager and exercise the alert path.
- **Secret synchronization leaves pods using old values** → Include workload restart/reload behavior in each rotation runbook; handle cloud-init and out-of-repo consumers separately.
- **Rotating an encryption key destroys access to persisted data** → Preserve Pocket ID and Semaphore encryption keys unless a tested re-encryption procedure exists; classify unclear values such as `F1TV_SECRET_KEY` before acting.
- **Database/admin bootstrap values do not change existing accounts** → Rotate through PostgreSQL, MariaDB, Grafana, Forgejo, or Semaphore account management, then synchronize BSM with the actual account state.
- **Historical RSA ciphertext remains exposed** → Rotate eligible values after migration and record an explicit residual-risk exception for every value that cannot be rotated safely.
- **Conflicting backup plans reintroduce SealedSecrets** → Update `add-volsync-backups` before its implementation and block final controller retirement if it has already added a new one.

## Migration Plan

### Phase 1: Inventory and bootstrap

1. Validate the inventory below against rendered Kustomize output and live native Secrets; record special value sizes and shared credentials without exposing values.
2. Confirm BSM quotas and create the selected projects and machine accounts.
3. Deploy the pinned operator with metrics, verify CRD readiness, and bootstrap token Secrets in the pilot namespace.
4. Create and verify the pilot's BSM entries and UUID mappings.

### Phase 2: Pilot and prove operations

1. Migrate one non-critical single-key Secret using the two-sync handoff.
2. Verify byte-for-byte data, application health, metrics, and failed-authentication behavior.
3. Delete the pilot target Secret and confirm the operator recreates it on a later synchronization.
4. Rehearse rollback and token reissue in a scratch namespace; document the final runbook before continuing.

### Phase 3: Migrate all current Secrets unchanged

1. Migrate the remaining Secrets in small batches: ordinary single-key application Secrets first, multi-key and structured values next, and Tailscale/CI credentials last.
2. Compare keys and value digests and test consumers after every batch.
3. Keep the sealed-secrets backup healthcheck synchronized until its workload is retired; do not rotate that soon-to-be-retired check unnecessarily.
4. Confirm all 24 targets report successful BSM synchronization and no live SealedSecrets remain, then soak.

### Phase 4: Rotate eligible credentials

1. Build a rotation checklist from the inventory and guardrails below, deduplicating shared credentials.
2. Rotate session/API credentials, OIDC clients, databases/admin accounts, external services, and finally Tailscale/CI credentials in that order.
3. Record intentional non-rotations and their residual historical-ciphertext risk.
4. Verify application health, monitoring continuity, and out-of-repo consumers after every group.

### Phase 5: Retire the old control plane

1. After the rollback window, remove the SealedSecrets backup and controller Applications and manifests in that order.
2. Remove backup RBAC and its healthcheck; retain the backup PV/artifacts by default.
3. Rewrite `docs/secrets.md`, the repository conventions, and the VolSync credential-distribution artifacts for BSM.
4. Run the BSM recovery drill, full Kustomize validation, and a final check that no live or planned SealedSecrets remain.

## Secret Inventory

| Target Secret (namespace) | Keys to preserve |
|---|---|
| `donetick-secrets` (`donetick`) | `DT_JWT_SECRET`, `DT_OAUTH2_CLIENT_SECRET` |
| `f1timing-secrets` (`f1timing`) | `F1TV_SECRET_KEY` |
| `immich-secret` (`immich`) | `POSTGRES_PASSWORD` |
| `linkding-oidc` (`linkding`) | `OIDC_RP_CLIENT_ID`, `OIDC_RP_CLIENT_SECRET` |
| `mealie-oidc` (`mealie`) | `OIDC_CLIENT_SECRET` |
| `miniflux-oidc` (`miniflux`) | `OAUTH2_CLIENT_ID`, `OAUTH2_CLIENT_SECRET` |
| `miniflux-postgres-secret` (`miniflux`) | `POSTGRES_PASSWORD` |
| `qbittorrent-ts-auth-key` (`qbittorrent`) | `TS_AUTHKEY` |
| `romm-mariadb-secret` (`romm`) | `PASSWD`, `ROOT_PASSWORD` |
| `romm-secret` (`romm`) | `OIDC_CLIENT_SECRET`, `ROMM_AUTH_SECRET_KEY`, `SCREENSCRAPER_PASSWORD`, `SCREENSCRAPER_USER` |
| `searxng-secret` (`searxng`) | `SEARXNG_SECRET` |
| `alertmanager-secret` (`alertmanager`) | `watchdog-url` |
| `ci-runner-cloudinit` (`ci-runner`) | `tailscale-authkey`, `userData` |
| `grafana-secrets` (`grafana`) | `GF_AUTH_GENERIC_OAUTH_CLIENT_SECRET`, `GF_SECURITY_ADMIN_PASSWORD` |
| `healthchecks-secret` (`healthchecks`) | `PING_KEY` |
| `nut-upsd-users` (`nut`) | `upsd.users` |
| `operator-oauth` (`tailscale`) | `client_id`, `client_secret` |
| `forgejo-admin` (`forgejo`) | `password`, `username` |
| `forgejo-oidc` (`forgejo`) | `key`, `secret` |
| `pocket-id-secret` (`pocket-id`) | `ENCRYPTION_KEY`, `STATIC_API_KEY` |
| `sealed-secrets-backup-healthcheck` (`backups`) | `PING_URL` |
| `semaphore-secret` (`semaphore`) | `SEMAPHORE_ACCESS_KEY_ENCRYPTION`, `SEMAPHORE_ADMIN_PASSWORD`, `SEMAPHORE_OIDC_PROVIDERS` |
| `smtp-relay-secret` (`smtp-relay`) | `SMTP_RELAY_PASSWORD`, `SMTP_RELAY_SERVER`, `SMTP_RELAY_USERNAME` |

## Rotation Guardrails

- **Preserve without a separate application-supported procedure:** Pocket ID `ENCRYPTION_KEY`, Semaphore `SEMAPHORE_ACCESS_KEY_ENCRYPTION`, and the not-yet-understood `F1TV_SECRET_KEY`.
- **Session-impacting signing material:** DoneTick `DT_JWT_SECRET`, RomM `ROMM_AUTH_SECRET_KEY`, and SearXNG `SEARXNG_SECRET`; rotate deliberately and expect session invalidation where documented.
- **Pocket ID OIDC clients:** Linkding, Miniflux, Mealie, DoneTick, RomM, Grafana, Forgejo, and Semaphore. Preserve client IDs and structured JSON while replacing the corresponding secret.
- **Databases:** Immich and Miniflux PostgreSQL plus RomM MariaDB application and root credentials. Change actual roles rather than relying on initialization environment variables.
- **Administrative accounts:** Grafana, Forgejo break-glass, and Semaphore admin passwords must be changed through the application; Semaphore's environment password is bootstrap-only.
- **Tailscale:** the qBittorrent key affects future registration, not existing node state (the tsgit key is gone with `remove-tsgit-tekton`). The operator OAuth credential affects cluster-wide ingress/egress and is rotated last. CI requires updating both `tailscale-authkey` and the copy embedded in `userData`, plus deliberate VM recreation and runner-token handling.
- **External and out-of-repo consumers:** ScreenScraper, SMTP, NUT/Home Assistant, Alertmanager watchdog, all seven healthchecks node pingers, and Pocket ID API scripts must be updated in coordination with BSM.
