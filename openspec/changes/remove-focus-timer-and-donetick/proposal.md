# Proposal

## Why

Kevin has stopped using the self-hosted todo/timer pair and wants them gone. Both run in the cluster as `apps/donetick` (Donetick, the self-hosted todo service) and `apps/focus-timer` (the server-authoritative focus timer). Leaving them deployed keeps two idle workloads, two SQLite databases, two Pocket ID OIDC clients, and two Tailscale-served HTTPS endpoints alive for no benefit — and the focus-timer deployment was never even finished verifying (`deploy-focus-timer` is still open with its live-verification tasks unchecked). Removing both now closes the loop completely: GitOps state, live cluster state, dashboard, documentation, and external credentials.

## What Changes

- **BREAKING**: Remove the `apps/donetick` and `apps/focus-timer` Kustomize roots and their `apps/kustomization.yml` entries, eliminating both Argo CD Applications (`donetick`, `focus-timer`), their Deployments, Services, Tailscale Ingresses, PVCs, Gatus checks, and Homer dashboard entries from GitOps.
- **BREAKING**: Delete the live workloads explicitly because automated pruning is disabled: delete both Argo CD Applications, both PVCs (`donetick-data` 5Gi on `zfs-local`, `focus-timer-data` 1Gi), and both namespaces. Deleting the `focus-timer` PVC destroys its data (its PV is reclaim policy `Delete`); the `donetick` PV is `Retain`, so deleting its PVC leaves a `Released` PV holding the 5 Gi zvol — destroying *that* data is explicitly out of scope and would need a separate decision.
- Remove the `Focus Timer` and `Donetick` entries from `apps/homer/config/config.yml`.
- Remove the donetick and focus-timer rows from `docs/secrets.md` and the donetick row from `docs/storage-placement.md`; historical rotation-log and migration-narrative entries stay untouched.
- Out-of-band cleanup (not in Git): delete the BSM entries under `donetick/*` and `focus-timer/*`, delete the `donetick` and `focus-timer` Pocket ID OIDC clients, delete the Todoist OAuth app used by focus-timer, and discard the namespaces' `bw-auth-token` copies with the namespaces themselves.
- Supersede and archive the unfinished `deploy-focus-timer` change; this change carries the `focus-timer` spec removal delta, applied after that change is archived.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `focus-timer`: Remove all requirements — the service is being retired, so the GitOps-managed lifecycle, tailnet access, Pocket ID sign-in, server-authoritative sessions, per-user state, hardening, secret delivery, Todoist integration, and health-probe requirements no longer hold. Note: `focus-timer` is introduced by the unarchived `deploy-focus-timer` change, so this delta applies after that change is archived with spec sync; archive ordering is enforced in `tasks.md`. Donetick has no capability spec (it was never spec'd in this repo), so no delta covers it.

## Impact

- **Git**: delete `apps/donetick/` (6 files) and `apps/focus-timer/` (5 files); edit `apps/kustomization.yml`, `apps/homer/config/config.yml`, `docs/secrets.md`, `docs/storage-placement.md`.
- **Live cluster**: delete two Argo CD Applications, workloads, PVCs, and both namespaces; homer/gatus stop serving both entries.
- **Bitwarden Secrets Manager**: delete 11 entries (`donetick/donetick-secrets/DT_JWT_SECRET`, `donetick/donetick-secrets/DT_OAUTH2_CLIENT_SECRET`, `focus-timer/focus-timer-secrets/*` ×9).
- **External identity providers**: delete Pocket ID clients `donetick` and `Focus Timer`, and the Todoist OAuth app (redirect `https://focus-timer.beaver-cloud.ts.net/todoist/callback`).
- **Data loss (explicit, user-approved)**: the `focus-timer-data` PVC and its zvol are destroyed with the PVC. The `donetick-data` PVC is deleted but its `Retain` PV and zvol survive as a Released volume pending a separate decision.
- **Not affected**: tailnet policy (both apps used shared `tag:apps`; nothing to remove), other OIDC clients, other BSM entries, historical docs (`docs/tsidp-to-pocket-id.md`, `docs/tailscale-acl-hardening.md`, `docs/network-segmentation.md`), and the `deploy-focus-timer` source repository (`kevindurb/focus-timer`), which is left intact.
