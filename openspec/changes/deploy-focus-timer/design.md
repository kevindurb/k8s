# Design

## Context

See `proposal.md` — Why. The relevant existing state:

- Focus Timer is a single Go binary that serves a JSON API plus an embedded no-build PWA from one process, with SQLite as the only stateful dependency. It listens on `:8080`, keeps state under `DATA_DIR` (default `/data`), and exposes unauthenticated `/healthz`.
- Every required setting comes from the environment and is validated together at startup; a missing or malformed value is reported and the process exits non-zero. `PUBLIC_URL`, `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `SESSION_SECRET`, `TOKEN_ENCRYPTION_KEY`, `TODOIST_CLIENT_ID`, `TODOIST_CLIENT_SECRET`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` and `VAPID_SUBJECT` are all mandatory.
- The published image is `ghcr.io/kevindurb/focus-timer` (multi-arch index, distroless, `nonroot`). Today the registry carries only the rolling `main` tag — no semver release tags — with index digest `sha256:9ed486d105ecc557c6e8d92507103a48e1cfefc243fc5245f9ae5fe5a3e94fc9`.
- Repo conventions that constrain the shape of the app: Kustomize root per app with `app.yml`, container named `app`, HTTP port named `http`, `Recreate`-style single-writer SQLite apps on `zfs-local` PVCs pinned by `components/storage-home-drone-03`, shared `app-pod-hardening` (uid/gid 1000, read-only root, drop ALL) and `app-tmp-dirs`, plain `Ingress` with `ingressClassName: tailscale` and `tag:apps`, Gatus ConfigMap generator, BSM-backed `BitwardenSecret`s.
- Pocket ID (`https://idp.beaver-cloud.ts.net`) is the cluster's only identity provider; admission is controlled by assigning users to a client in Pocket ID. There is no local-password fallback pattern in the newer apps (macro-tracker, bindery OIDC), and Focus Timer has no local auth at all.
- All app data volumes live on node-local `zfs-local` pools replicated by zrepl; drone-03 hosts personal apps.

## Goals / Non-Goals

**Goals:**

- A conventional `apps/focus-timer/` Kustomize root that Argo CD reconciles with no bespoke machinery, validated by `kustomize build apps/focus-timer`.
- Every mandatory runtime setting satisfied by exactly one declarative source: plain env for non-secrets, one BSM-backed Secret for everything sensitive.
- A deployment that survives pod/node restarts without losing an in-flight timer, and that cannot run two writers on the SQLite volume.
- Rollback limited to removing git entries: no cluster-wide or source-repo side effects.

**Non-Goals:**

- Any change to the `focus-timer` source repository (image, config semantics, Todoist/VAPID handling, or optional-auth changes). This change consumes the image as published.
- Making Todoist, web push, or group-restricted admission optional at the code level. Those are upstream behaviors; we configure them, we do not patch them.
- High availability, multiple replicas, or external SQLite. Upstream explicitly assumes a single instance.
- Backfilling existing timer history from any other tool. The database starts empty.
- NetworkPolicy, backup-policy, or Renovate-rule changes beyond what the pinned image reference needs.

## Decisions

### 1. Hand-maintained Kustomize root, no Helm and no upstream manifests

The source repository ships a `Dockerfile` and docs, not a chart. Following the repo's app template keeps container naming, gatus wiring, hardening and ingress annotations identical to the other ~30 apps and keeps Renovate's digest updates working in-place. Alternative considered: a raw `Deployment` in a new namespace managed directly by Argo CD — rejected, it would be the only app outside the app-of-apps layout.

### 2. Pin the rolling `main` tag by digest

`image: ghcr.io/kevindurb/focus-timer:main@sha256:9ed486d105ecc557c6e8d92507103a48e1cfefc243fc5245f9ae5fe5a3e94fc9`. The tag alone would let a redeploy silently pick up new code; the digest makes each sync deterministic, and Renovate's digest updates are the explicit upgrade path (as with every other app here).

Alternative considered: blocking on the repo publishing semver tags (`v1.2.3` → `1.2.3`, `1.2`, `latest`). Those are documented as produced by `release.yml` but no release exists yet, so waiting would block this change for no behavioral gain. Switching the reference to a semver tag later is a one-line manifest change plus a Renovate rule.

### 3. One BSM mapping, consumed with `envFrom`

A single `BitwardenSecret` (`metadata.name: secrets` → rendered `focus-timer-secrets`) maps all nine sensitive keys, and the Deployment consumes it with `envFrom.secretRef`. Keys, following BSM's `<namespace>/<target-secret>/<secret-key>` naming:

| BSM entry | Secret key |
| --- | --- |
| `focus-timer/focus-timer-secrets/OIDC_CLIENT_ID` | `OIDC_CLIENT_ID` |
| `focus-timer/focus-timer-secrets/OIDC_CLIENT_SECRET` | `OIDC_CLIENT_SECRET` |
| `focus-timer/focus-timer-secrets/SESSION_SECRET` | `SESSION_SECRET` |
| `focus-timer/focus-timer-secrets/TOKEN_ENCRYPTION_KEY` | `TOKEN_ENCRYPTION_KEY` |
| `focus-timer/focus-timer-secrets/TODOIST_CLIENT_ID` | `TODOIST_CLIENT_ID` |
| `focus-timer/focus-timer-secrets/TODOIST_CLIENT_SECRET` | `TODOIST_CLIENT_SECRET` |
| `focus-timer/focus-timer-secrets/VAPID_PUBLIC_KEY` | `VAPID_PUBLIC_KEY` |
| `focus-timer/focus-timer-secrets/VAPID_PRIVATE_KEY` | `VAPID_PRIVATE_KEY` |
| `focus-timer/focus-timer-secrets/VAPID_SUBJECT` | `VAPID_SUBJECT` |

Rationale: nine keys in two files (`oidc-*`, `app-*`) would double the rotation bookkeeping for no isolation benefit — every entry lives in the same BSM project and every copy of `bw-auth-token` can read all of them anyway. `spec.secretName: focus-timer-secrets` is written post-prefix because Kustomize does not rewrite it.

`OIDC_CLIENT_ID`, `VAPID_PUBLIC_KEY` and `VAPID_SUBJECT` are not secrets in the cryptographic sense; they are mapped anyway because the app already reads them from the environment and keeping them in BSM makes the VAPID pair rotate together.

### 4. Non-secret configuration stays inline in the Deployment

`PUBLIC_URL=https://focus-timer.beaver-cloud.ts.net`, `OIDC_ISSUER=https://idp.beaver-cloud.ts.net`, `OIDC_REDIRECT_URL=https://focus-timer.beaver-cloud.ts.net/auth/callback`, `TODOIST_REDIRECT_URL=https://focus-timer.beaver-cloud.ts.net/todoist/callback`, `TZ=America/Denver`, `DATA_DIR=/data`.

Both redirect URLs are set explicitly even though they default to `${PUBLIC_URL}/...`: relying on the default couples redirects to `PUBLIC_URL` parsing, and explicit values make the Pocket ID and Todoist console registrations easy to check against git.

`OIDC_ALLOWED_GROUP` / `OIDC_ALLOWED_EMAILS` are deliberately unset. Admission is controlled in Pocket ID by assigning the client to specific users, which matches how the other SSO apps are governed and avoids a second, drifting allow-list. Setting `OIDC_ALLOWED_GROUP` would additionally require the ID token to carry a `groups` claim for every admitted user; that is a one-line env change if a shared household client ever needs filtering.

### 5. Storage: 1 Gi `zfs-local` PVC at `/data`, one replica, `Recreate`

SQLite in WAL mode with a 5 s busy timeout, a partial unique index for the single-active-session invariant, and encrypted tokens — all small. The database plus WAL/SHM sidecars stay far under 1 Gi for a household, and the volume must be on one node for WAL correctness.

`Recreate` (not `RollingUpdate`) plus `persistentVolumeClaim` `ReadWriteOnce` means the old pod is gone before the new one starts, so a rollout can never briefly run two SQLite writers. The `Recreate` strategy also means the tailnet listener gaps for a few seconds on upgrade — acceptable, and SSE clients reconnect automatically.

`components/storage-home-drone-03` pins the pod to drone-03 so the `WaitForFirstConsumer` `zfs-local` volume is provisioned on the node that hosts personal apps; the PV's node affinity enforces it afterwards.

### 6. Hardening with the shared components

`components/app-pod-hardening` forces `runAsUser/Group: 1000`, `fsGroup: 1000`, read-only root, no privilege escalation, all caps dropped; `components/app-tmp-dirs` supplies the writable `/tmp`, `/var/tmp`, `/run`, `/var/run`, `/var/cache`, `/var/log` emptyDirs the distroless base expects. The image runs as distroless `nonroot` (65532) by default; overriding to 1000 is intentional so the mounted volume and emptyDirs are writable under `fsGroup: 1000`, and nothing the process needs is owned by 65532 in the image.

`/data` is the only durable write path. No hostPath, no privileged mode, no extra capabilities.

### 7. Probes, Gatus, and ingress shape

- `startupProbe` on `/healthz` at `periodSeconds: 10`, `failureThreshold: 30` — OIDC discovery is fetched at startup, so a slow Pocket ID or an image pull must not trip liveness. `readinessProbe` and `livenessProbe` both use `/healthz`, which returns success only when SQLite answers.
- Ingress: `ingressClassName: tailscale`, annotations `tailscale.com/proxy-group: ingress-proxy-group` and `tailscale.com/tags: tag:apps`, `defaultBackend` to `app-service` port `http`, `tls.hosts: [focus-timer]` — the same shape as macro-tracker/f1timing. `tag:apps` already exists in the tailnet policy, so no `kevindurb/infra` change is needed.
- Gatus: `http://focus-timer-app-service.focus-timer/healthz` with `Host: focus-timer.beaver-cloud.ts.net`. The in-cluster URL would otherwise present a Service name as the Host, and the app's cookie/`Origin` model assumes the public origin; sending the real Host costs nothing and keeps the check representative.
- Resources: requests `64Mi`, limits `256Mi` — a Go HTTP server with SQLite, matching macro-tracker. No CPU requests, consistent with the other small apps.

### 8. Runtime-only prerequisites are tasks, not manifests

Four things cannot be expressed in git and are listed as explicit prerequisite/verification tasks instead of being assumed:

1. Pocket ID client `focus-timer` with redirect `https://focus-timer.beaver-cloud.ts.net/auth/callback`, scopes `openid profile email`, users assigned.
2. Todoist OAuth app with redirect `https://focus-timer.beaver-cloud.ts.net/todoist/callback` — mandatory config even if no user connects, because the process refuses to start without client id and secret.
3. VAPID keypair from the app's own `go run ./cmd/vapidgen` (session key and token encryption key from `openssl rand -base64 …`, per upstream docs).
4. `bw-auth-token` copy in the `focus-timer` namespace, per `docs/secrets.md`, before the `BitwardenSecret` can sync.

Alternatives considered: committing placeholder values (impossible — no raw values in git), or making the app start without Todoist (requires an upstream source change, out of scope).

## Risks / Trade-offs

- **[Risk] The app refuses to start without Todoist and VAPID configuration** → If the Todoist OAuth app is not created first, the pod crashloops with a clear config error. *Mitigation:* prerequisites are ordered before the manifest commit in tasks; the error names keys, never values.
- **[Risk] No local auth means a bad Pocket ID client locks the app out entirely** → *Mitigation:* register and verify the client (discovery + a real login) before declaring the change done; the failure mode is "app unusable", not "cluster impact", and Pocket ID itself is unaffected. Rollback does not touch Pocket ID.
- **[Risk] `main` tag moves under a pinned digest, so a redeploy with a stale digest silently serves old code** → *Mitigation:* Renovate updates digests; when the repo starts publishing semver tags, switch to a version+digest reference.
- **[Risk] Rotating VAPID keys invalidates every existing push subscription** → *Mitigation:* rotate the pair together and expect devices to re-subscribe in the UI; documented rather than automated.
- **[Risk] SSE (`/api/events`) may be buffered or idle-timed-out by the ingress path**, breaking live updates while the plain API keeps working → *Mitigation:* verify state transitions propagate to a second device/tab after deploy; clients re-fetch `/api/state` on reconnect, so the timer still converges, and this is an ingress-behavior question, not a manifest one.
- **[Risk] Pod cannot write `/data`** (local PV directory ownership under `fsGroup`) → *Mitigation:* verify by inspecting pod logs and the SQLite files after first start; every other `zfs-local` app runs under the same hardening, so this is a check, not a design change.
- **[Risk] Losing the PVC loses history** (timer sessions are not synced anywhere) → covered by the existing zrepl replication of the `drone-03` pool; no per-app backup job is added.
- **[Risk] `TODOIST_FILTER` default (`today | overdue`) surprises a user** → it is the documented default; changing it is a runtime preference, listed as optional.

## Migration Plan

1. **Out of band first:** create the Pocket ID client, the Todoist OAuth app, the VAPID keypair plus `SESSION_SECRET`/`TOKEN_ENCRYPTION_KEY`, the BSM entries (record UUIDs), and the `focus-timer` namespace with its `bw-auth-token` copy.
2. **Commit:** add `apps/focus-timer/` (deployment, kustomization, app.yml, gatus, BSM mapping), the `apps/kustomization.yml` line, and the homer entry; run `kustomize build apps/focus-timer` and `just check-kustomize`.
3. **Sync and verify:** Argo CD creates the namespace and resources; confirm the pod is Ready, `BitwardenSecret` reports `SuccessfulSync=True`, `/data` holds `focus.db`, the tailnet URL serves the shell, Pocket ID login succeeds, an active session survives a pod delete, and Gatus is green.
4. **Rollback:** delete the Argo CD `Application` and the `apps/focus-timer/` directory, remove the `apps/kustomization.yml` line (prune is off, so resources must be deleted explicitly), then delete the namespace. The PVC and its history can be kept or deleted deliberately. BSM entries, the Pocket ID client, and the Todoist app are inert if left in place; Todoist webhooks/subscriptions are not involved.
