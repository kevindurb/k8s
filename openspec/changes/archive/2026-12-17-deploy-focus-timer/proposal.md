# Proposal

## Why

Kevin's focus timer exists as a finished self-hosted Go application (`kevindurb/focus-timer`, image published to GHCR) but has no deployment: nothing in this GitOps repo runs it, so there is no way to use it from the tailnet. It is the only personal productivity service in the homelab that still has no home, and it fits the cluster's existing patterns (single-binary app, SQLite, Pocket ID OIDC, tailnet-only HTTPS ingress) — deploying it is pure manifest work plus out-of-band credential setup.

## What Changes

- **New app `apps/focus-timer/`** deployed from `ghcr.io/kevindurb/focus-timer:main` pinned to its current digest, following the repo's standard Kustomize app layout (`app.yml`, `deployment.yml`, `kustomization.yml`, `gatus.yml`, one BSM-backed `BitwardenSecret`), exposed at `https://focus-timer.beaver-cloud.ts.net` through the Tailscale ingress with `tag:apps`.
- **Storage**: a 1 Gi `zfs-local` PVC mounted at `/data` (SQLite database in WAL mode) on drone-03, single replica with `Recreate` so two pods never write the same ReadWriteOnce volume.
- **Configuration** entirely via environment: `PUBLIC_URL`, `TZ=America/Denver`, OIDC issuer/client settings for Pocket ID, Todoist OAuth client settings, and VAPID web-push keys. Every secret (OIDC client secret, session cookie key, Todoist token encryption key, Todoist client secret, VAPID private key) comes from Bitwarden Secrets Manager through a single mapped `BitwardenSecret`; nothing sensitive is committed.
- **Health/observability**: `/healthz` probes on the app container, a Gatus endpoint check, and a homer dashboard link — same as every other app.
- **Runtime configuration** (post-deploy, not manifest): Pocket ID OIDC client, Todoist OAuth app + reconnect flow, and browser PWA install / push subscription are operator steps performed in UIs and recorded as tasks.
- No changes to the focus-timer source repository; it is consumed as a published image only.

## Capabilities

### New Capabilities
- `focus-timer`: the homelab's server-authoritative focus-timer service — GitOps-managed lifecycle, tailnet-only HTTPS access, Pocket ID sign-in, durable per-user session/Todoist/push state, and unauthenticated health reporting.

### Modified Capabilities
None.

## Impact

- **New files**: `apps/focus-timer/{app.yml,deployment.yml,kustomization.yml,gatus.yml,timer-bitwarden-secret.yml}`, one line in `apps/kustomization.yml`, one entry in `apps/homer/config/config.yml`.
- **Secrets (BSM)**: new entries under the existing `k8s` project following `<namespace>/<target-secret>/<secret-key>` naming — `focus-timer/focus-timer-oidc/OIDC_CLIENT_ID`, `.../OIDC_CLIENT_SECRET`, `focus-timer/focus-timer-secrets/SESSION_SECRET`, `.../TOKEN_ENCRYPTION_KEY`, `.../TODOIST_CLIENT_ID`, `.../TODOIST_CLIENT_SECRET`, `.../VAPID_PUBLIC_KEY`, `.../VAPID_PRIVATE_KEY`, `.../VAPID_SUBJECT`; plus an out-of-band `bw-auth-token` copy in the `focus-timer` namespace.
- **External/manual**: a new Pocket ID OIDC client (callback `https://focus-timer.beaver-cloud.ts.net/auth/callback`) and a Todoist OAuth app (redirect `https://focus-timer.beaver-cloud.ts.net/todoist/callback`). VAPID keys are generated with the app's `cmd/vapidgen`.
- **Storage**: one new local PV on drone-03 (1 Gi); covered by existing zrepl replication and backup policy.
- **Not affected**: no bootc/Ansible/CI changes, no new Tailscale tags (existing `tag:apps`), no storage or network-policy changes elsewhere.
