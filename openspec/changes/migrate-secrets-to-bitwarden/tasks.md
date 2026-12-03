# Tasks

## 1. Inventory and external prerequisites

- [x] 1.1 Reconcile the design inventory against rendered Kustomize output and live native Secrets; verify all 24 target names and 41 keys match without printing values, and record any shared credentials or discrepancies in `docs/secrets.md`.
- [x] 1.2 Confirm BSM project/machine-account quotas and value-size limits, including `userData`, `upsd.users`, and `SEMAPHORE_OIDC_PROVIDERS`; record the selected single-project, single-machine-account layout before creating any entries.
- [x] 1.3 Create the selected BSM project and read-only machine account; verify it can read only that project and that its revocable token can be issued and copied to every participating namespace.
- [x] 1.4 Revise `add-volsync-backups` to replace its planned source SealedSecret and ESO fan-out with BSM-backed distribution; verify its proposal, delta spec, design, and tasks agree and `openspec validate add-volsync-backups --strict` passes.

## 2. Operator bootstrap and observability

- [x] 2.1 Add `platform/bws-operator` using the current pinned Bitwarden `sm-operator` chart and register its Application in `platform/kustomization.yml`; verify Argo CD reports the chart healthy and the `BitwardenSecret` CRD is established before adding any CRs.
- [ ] 2.2 Enable the chart's metrics Service and add a dedicated authenticated HTTPS scrape job to the existing native Prometheus configuration; verify Prometheus scrapes the operator and document the deployed chart, operator image, CRD version, and refresh interval in `docs/secrets.md`.
- [ ] 2.3 Add Prometheus rules for failed reconciliation and stale or missing successful synchronization; verify a deliberately invalid pilot token produces a resource failure and a real Alertmanager notification without changing existing Secret data.
- [ ] 2.4 Document and rehearse secure token bootstrap and reissue in `docs/secrets.md`; verify no token appears in Git, shell history, process arguments, CI output, or the newly written documentation.

## 3. Single-Secret pilot

- [ ] 3.1 Select one non-critical single-key target, transfer its current value to the pilot BSM project without persistent plaintext files, and verify its UUID mapping and value digest against the live Secret using match/mismatch output only.
- [ ] 3.2 Migrate the pilot with the two-sync handoff: remove and sync the SealedSecret manifest first, detach live ownership and delete the untracked SealedSecret, then add and sync the explicitly mapped `BitwardenSecret`; verify the native Secret never loses its name or keys.
- [ ] 3.3 Verify `SuccessfulSync`, complete value digests, application health, and operator metrics for the pilot; confirm rendered Argo CD and CI output contains only the `BitwardenSecret` reference and no plaintext value.
- [ ] 3.4 Exercise recovery and rollback: confirm a deleted pilot target is recreated with complete data, then restore the SealedSecret once with BSM reconciliation suspended and repeat the successful BSM handoff; write the verified handoff and rollback commands into `docs/secrets.md`.

## 4. Migrate all current Secrets unchanged

- [ ] 4.1 Migrate `linkding-oidc`, `mealie-oidc`, `miniflux-oidc`, `searxng-secret`, `donetick-secrets`, and `f1timing-secrets` using the proven two-sync handoff; verify all names, keys, value digests, `SuccessfulSync` conditions, and application health after each target.
- [ ] 4.2 Migrate `immich-secret`, `miniflux-postgres-secret`, `romm-mariadb-secret`, and `romm-secret`; verify database and application consumers remain healthy and multi-key values, including RomM's structured credentials, match byte-for-byte.
- [ ] 4.3 Migrate `qbittorrent-ts-auth-key` (the `tsgit-auth` half is moot: `remove-tsgit-tekton` deleted the tsgit namespace and its SealedSecret on 2026-12-02); verify existing Tailscale node state remains registered and no new node registration is triggered by the ownership change.
- [ ] 4.4 Migrate `forgejo-admin`, `forgejo-oidc`, `pocket-id-secret`, `semaphore-secret`, and `smtp-relay-secret`; verify complete key sets and application health, preserving Pocket ID and Semaphore encryption keys byte-for-byte.
- [ ] 4.5 Migrate `alertmanager-secret`, `grafana-secrets`, `healthchecks-secret`, and `nut-upsd-users`; verify Grafana login, Alertmanager watchdog delivery, all seven healthchecks pingers, and NUT configuration syntax and consumers.
- [ ] 4.6 Migrate `operator-oauth`; verify the Tailscale operator retains its OAuth configuration and existing ingress/proxy reconciliation without revoking or changing the credential during migration.
- [ ] 4.7 Migrate `ci-runner-cloudinit`; verify both keys and the complete cloud-init payload match, without recreating the VM or treating synchronization as a guest configuration update.
- [ ] 4.8 Migrate `sealed-secrets-backup-healthcheck`; verify the backup CronJob still reads `PING_URL` and pings successfully, leaving rotation of this soon-to-be-retired check for decommissioning.
- [ ] 4.9 Inventory the completed migration: verify all 24 targets have successful BSM synchronization, all expected keys match, no live SealedSecret resources remain, and the application list is healthy; record completion and any exceptions in `docs/secrets.md` and soak before rotation.

## 5. Rotation preparation

- [ ] 5.1 Build a per-value rotation runbook in `docs/secrets.md` that deduplicates shared credentials and records the upstream issuer, BSM entry, Kubernetes consumers, restart/reload behavior, out-of-repo consumers, verification, and old-credential revocation step.
- [ ] 5.2 Record explicit non-rotation exceptions for Pocket ID `ENCRYPTION_KEY` and Semaphore `SEMAPHORE_ACCESS_KEY_ENCRYPTION`; verify both remain unchanged and document their residual historical-ciphertext risk and any future application-supported migration path.
- [ ] 5.3 Determine the semantics of `F1TV_SECRET_KEY` from upstream guidance or a safe test; either add a verified rotation runbook or record why it is preserved, and do the same impact assessment for RomM `ROMM_AUTH_SECRET_KEY` and SearXNG `SEARXNG_SECRET` before rotating them.
- [ ] 5.4 Exercise one non-critical BSM value update end to end; verify it reaches Kubernetes without a Git change, only the mapped key changes, and the workload restart or reload procedure consumes the new value before proceeding to production rotations.

## 6. Rotate application and external-service credentials

- [ ] 6.1 Rotate DoneTick `DT_JWT_SECRET` and, after their impact reviews, RomM `ROMM_AUTH_SECRET_KEY` and SearXNG `SEARXNG_SECRET`; verify expected session effects and successful new logins before retiring old signing material.
- [ ] 6.2 Rotate Pocket ID OIDC client secrets for Linkding, Miniflux, Mealie, DoneTick, RomM, Grafana, Forgejo, and Semaphore; verify client IDs and structured configuration remain intact, each relying application authenticates with the new secret, and old secrets are revoked only afterward.
- [ ] 6.3 Rotate Pocket ID `STATIC_API_KEY`; verify Pocket ID accepts the new key and every out-of-band client-management script works before revoking the old key.
- [ ] 6.4 Rotate RomM ScreenScraper and SMTP relay credentials with their providers; preserve usernames/endpoints unless intentionally changed, verify ScreenScraper lookups and mail through Pocket ID, Mealie, and Alertmanager, then revoke old credentials.
- [ ] 6.5 Rotate the Alertmanager watchdog URL, healthchecks `PING_KEY`, and NUT `upsd.users` credentials; verify new alerts and all seven node pings arrive, Home Assistant reconnects with its manually updated NUT credentials, and monitoring is not disabled during the transition.

## 7. Rotate stateful and infrastructure credentials

- [ ] 7.1 Rotate Immich and Miniflux PostgreSQL application passwords through the live database roles; update BSM, restart database/application consumers as required, verify reads and writes, and do not rely on initialization-only environment variables.
- [ ] 7.2 Rotate RomM MariaDB `PASSWD` and `ROOT_PASSWORD` as separate actual database accounts; verify RomM database access and administrative access with the new credentials before retiring the old ones.
- [ ] 7.3 Rotate Grafana, Forgejo break-glass, and Semaphore administrative passwords through their application account-management paths; synchronize BSM with the actual account state and verify logins without assuming bootstrap environment variables change existing users.
- [ ] 7.4 Replace the qBittorrent Tailscale auth key with the required tag and registration properties (the tsgit key is moot — tsgit was removed 2026-12-02); verify existing nodes remain healthy and a deliberate future registration test succeeds before revoking the old key.
- [ ] 7.5 Rotate the CI-runner Tailscale key and Forgejo runner registration material together in `tailscale-authkey` and `userData`; recreate the VM deliberately, verify its new tailnet node and runner registration, remove stale registrations, and revoke old credentials.
- [ ] 7.6 Rotate the Tailscale operator OAuth client last with identical scopes/tag permissions; verify the operator and existing ingress/proxy services reconcile with the replacement credential before revoking the old client.

## 8. Decommission SealedSecrets

- [ ] 8.1 Verify no live or newly planned SealedSecrets remain, including anything introduced by `add-volsync-backups`; if that change landed first, migrate its source credentials and verify all backup consumers use BSM before continuing.
- [ ] 8.2 Remove the sealed-secrets backup CronJob, RBAC, healthcheck, Application, manifests, and parent-kustomization entry; verify the workload is gone without touching the `Retain` PV or deleting artifacts, and remove or retire the now-unused external healthcheck deliberately.
- [ ] 8.3 Remove the SealedSecrets controller Application, manifests, and parent-kustomization entry; verify no live SealedSecrets or sealing-key workloads remain and no application reports a missing Secret.
- [ ] 8.4 Preserve the sealing-key backup PV, artifacts, offline age identity, and zrepl replicas by default; document their residual sensitivity and disposition in `docs/secrets.md`, with any destructive cleanup deferred for separate explicit confirmation.

## 9. Documentation and integrated acceptance

- [ ] 9.1 Rewrite `docs/secrets.md` around BSM entry creation, UUID mapping, final-name rules, token bootstrap/reissue, synchronization troubleshooting, outage behavior, credential rotation, and the verified cluster-rebuild procedure; exercise the token-reissue and scratch-namespace recovery drill successfully.
- [ ] 9.2 Update `AGENTS.md`, `openspec/config.yaml`, and related repository guidance to make BSM `BitwardenSecret` resources the only new-secret pattern; verify no convention still instructs contributors to use SealedSecrets or restore the obsolete name-reference component.
- [ ] 9.3 Run `just check-kustomize`, all affected pre-commit checks, and `openspec validate migrate-secrets-to-bitwarden --strict`; verify rendered output contains `BitwardenSecret` references but no plaintext values or tokens.
- [ ] 9.4 Perform a final live and Git inventory: confirm all 24 targets remain healthy, no live or current-manifest SealedSecrets remain, every rotation or non-rotation exception is recorded, and no plaintext values, machine tokens, or unintended backup-storage deletion appear in the change.
