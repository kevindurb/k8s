# Design

## Context

See proposal.md — the homelab has Radarr/Sonarr/Prowlarr/qBittorrent (Mullvad-confined) for movies/TV, Calibre + Calibre-web for ebooks, Audiobookshelf for audiobooks, and PocketID as the OIDC provider at `https://idp.beaver-cloud.ts.net`. There is no book/audiobook acquisition path. This design deploys Bindery as the Readarr-replacement for that path.

Relevant existing state:

- `nas-media` NFS export (`192.168.42.24:/media`, RWX, ~12 TiB) is already mounted by Radarr/Sonarr/qBittorrent (`/media`) and by Calibre/Calibre-web (`subPath: eBooks` → `/eBooks`). It holds `/media/Downloads`, `/media/eBooks`, and (on the export root) the directory tree the export publishes.
- qBittorrent's WebUI is reachable in-cluster at `http://qbittorrent-app-service:8080` (Service port 80 → `http` 8080); Radarr/Sonarr already download into `/media/Downloads/{radarr,sonarr}` through it.
- Prowlarr is deployed with no book indexers configured yet; Radarr/Sonarr consume it via sync.
- Audiobookshelf serves from its own zfs-local PVCs; it does **not** see the NFS export.
- PocketID is the OIDC provider; apps using it (e.g. Miniflux, linkding) follow the env-var + `BitwardenSecret` pattern for client credentials.
- No existing NetworkPolicy on apps (only qBittorrent, for VPN confinement).

## Goals / Non-Goals

**Goals:**

- Bindery running as a normal app in `apps/`: Kustomize + app-of-apps, hardened pod, Tailscale ingress, Gatus check, BSM-backed secret(s).
- Single-filesystem library layout so imports can hardlink: `/media/Books` (ebooks), `/media/Audiobooks` (audiobooks), downloads under `/media/Downloads/bindery` — all on the `nas-media` export.
- Torrent acquisition exclusively via the existing Mullvad-confined qBittorrent (`bindery` category); indexers via Prowlarr sync.
- PocketID OIDC login; client secret only via BSM.
- Ebooks registered into the existing Calibre library after import.
- Argo CD self-heal, one command validation (`kustomize build apps/bindery`).

**Non-Goals:**

- Usenet (no SABnzbd/NZBGet in the cluster; consistent with the arr-suite's exclusion).
- Re-pointing or migrating Audiobookshelf's libraries to nas-media. `/media/Audiobooks` will exist and hold Bindery's audiobook imports, but Audiobookshelf won't see it until someone mounts it and adds a library there — deliberately deferred.
- Calibre-Web-Automated. Not deployed; the Calibre Bridge plugin (pull mode) is the chosen registration path.
- Backfilling/merging existing ebook collections into Bindery, seerr-style request flow for books, Hardcover account linkage — all runtime configuration the operator can do later.
- Removing local-password auth (kept initially as break-glass; see Decisions).

## Decisions

### 1. Kustomize app following repo conventions, not the upstream Helm chart

Bindery ships `charts/bindery`, but every app in this repo is a hand-maintained Kustomize root reconciled by app-of-apps (container name `app`, port named `http`, gatus generator, `app.yml`, shared `components/`). Using the chart would introduce a second packaging style and a second values file to keep in sync, and Renovate already bumps pinned image digests in-place. Alternative considered: Helm via `sources[].chart` in the `Application` — rejected for consistency and reviewability.

### 2. Single `nas-media` mount at `/media` (no new PVCs)

Bindery imports by hardlink when source and destination share a filesystem; across NFS mounts with different device IDs it silently falls back to copy. Mounting the export once at `/media` (as Radarr/Sonarr do) guarantees `/media/Downloads/bindery` → `/media/Books|Audiobooks` is one filesystem. Config is the only PVC: 2 Gi `zfs-local` (SQLite + image cache; `BINDERY_IMAGE_CACHE_MAX_MB=512` keeps the cache well under the limit; the upstream default of 2048 MB would not fit).

New directories `/media/Books` and `/media/Audiobooks` must be created on the export before first use, owned by uid:gid 1000:1000 (the hardened pod uid). The NFS export root may be root-squashed, so creation may need to happen on drone-04 directly — tracked as a task, not left to the pod.

Alternative considered: bind into `/media/eBooks` (the Calibre library root). Rejected — Bindery's managed tree would pollute a `metadata.db`-managed library it does not own.

### 3. Calibre registration via Bindery Bridge plugin, pull mode

Options, per upstream docs:

- **calibredb**: requires the `calibredb` binary inside the Bindery container; the image is distroless and ships none. Rejected.
- **Bridge plugin, push mode**: Bindery POSTs file *paths*; the Calibre process must see the Bindery library at the same path → requires mounting nas-media into the `apps/calibre` container and re-pointing/remapping paths. Workable but couples the two pods' mount layouts.
- **Bridge plugin, pull mode**: the plugin (running inside Calibre) polls Bindery over HTTP and pulls files. No shared filesystem, no calibre manifest changes. Only needs the Calibre machine to reach `https://bindery.beaver-cloud.ts.net` and a shared API key.

Decision: **pull mode**. Requires one-time manual steps in the Calibre UI (install the Bindery Bridge plugin ≥ 0.8.0, set Bindery URL + key, enable pull). The pull key is stored in Bindery's DB and in the plugin's config; it is a machine-to-machine credential, rotated by re-entering it in both places.

### 4. Audiobooks are imported but not registered anywhere

Calibre registration is ebooks-only by design (upstream behavior). Audiobookshelf remains on its zfs-local PVCs and is not repointed in this change; `/media/Audiobooks` simply accumulates Bindery's audiobook imports. Surfacing them in Audiobookshelf (mount `subPath: Audiobooks` into the audiobookshelf pod and add a library) is a natural follow-up, deliberately excluded to keep this change from touching a working media server.

### 5. PocketID OIDC, secret via BSM

- Provider id `pocketid` (lowercase, `[a-z0-9-]`), issuer `https://idp.beaver-cloud.ts.net`, callback `https://bindery.beaver-cloud.ts.net/api/v1/auth/oidc/pocketid/callback`.
- `BINDERY_OIDC_REDIRECT_BASE_URL=https://bindery.beaver-cloud.ts.net` set explicitly — deterministic regardless of forwarded-header handling by the Tailscale ingress; avoids relying on `BINDERY_TRUSTED_PROXY` CIDR guessing.
- Client id is not secret and lives in the pod env; the client **secret** is a BSM entry `bindery/bindery-oidc/BINDERY_OIDC_POCKETID_CLIENT_SECRET`, projected through a `BitwardenSecret` into the pod env (muster: envFrom secretRef, like Miniflux). `BINDERY_OIDC_POCKETID_ISSUER` also set via env to bind the secret to the issuer.
- `BINDERY_OIDC_ADMIN_GROUP=admins` — matches the PocketID `admins` group used for Forgejo; PocketID emits a `groups` claim. Non-admin users authenticate as regular users.
- `BINDERY_LOCAL_AUTH_ENABLED` stays `true` at first (break-glass admin). Flip to `false` as a follow-up once OIDC is verified — tracked in tasks as an explicit optional step, not committed implicitly.
- The `bw-auth-token` copy for the `bindery` namespace is created out-of-band (`kubectl` from the existing default-namespace copy, per `docs/secrets.md`), never committed.

Alternative considered: committing the client id/secret via sealed-secrets — rejected, BSM is the current standard.

### 6. qBittorrent category + Prowlarr sync (runtime configuration)

Manifest-only work cannot create the `bindery` category or Prowlarr indexers — both are runtime state in those apps' databases. These are explicit post-deploy tasks: create qBittorrent category `bindery` (save path `/media/Downloads/bindery`) and point Bindery's download client at `http://qbittorrent-app-service:8080` (service DNS); enable Prowlarr sync in Bindery and add book-capable indexers in Prowlarr (public/available-to-us trackers TBD at runtime — the homelab currently uses public trackers only). If no usable book indexer exists, the deployment still lands and the decision is deferred to the operator — Bindery is fully functional for manually added/sourced downloads either way.

### 7. Hardening and platform fit

- `app-pod-hardening` (uid/gid 1000, read-only root fs, drop ALL caps) + `app-tmp-dirs` for writable scratch; `/config` PVC for SQLite/image cache. Bindery's image is distroless non-root-compatible; the hardening component matches its requirements (no privileged ops, no chown at entrypoint).
- Single replica, `Recreate` strategy — SQLite + in-process scheduler, per upstream chart guidance.
- No NetworkPolicy (matches every other media app; qBittorrent's policy exists solely for VPN confinement).
- Image pinned `ghcr.io/vavallee/bindery:1.56.0@sha256:fd8c42389fc2f3d00da8773adacc3589e8987962983f266cb9a50a363c92f1ad` (multi-arch index; Renovate maintains).
- Ingress `ingressClassName: tailscale`, `tag:media` (same as calibre/audiobookshelf/jellyfin) — tag already exists in `tagOwners` in the tailnet policy; no `infra` repo change needed.
- Probes: liveness `/api/v1/health`, readiness `/api/v1/health/ready` (DB round-trip; `timeoutSeconds: 3` per upstream chart guidance). Gatus hits `http://bindery-app-service.bindery/api/v1/health`... (gatus follows the per-app pattern of the service URL).

## Risks / Trade-offs

- **[Risk] `/media/Books` / `/media/Audiobooks` missing or wrong ownership on the NFS export** → pod crashloops or imports fail silently to a fallback. *Mitigation:* pre-create with `0755`/`1000:1000` on drone-04 before sync; verify pod logs on first start.
- **[Risk] OIDC misconfiguration locks everyone out** → *Mitigation:* `BINDERY_LOCAL_AUTH_ENABLED` stays `true` until OIDC login is verified end-to-end; first-run local admin created at deploy time.
- **[Risk] Duplicate storage**: every ebook exists in Bindery's library and again in the Calibre library (topology 1 duplication, documented upstream). *Mitigation:* accepted trade-off of Calibre registration; calibre library is small relative to the export.
- **[Risk] qBittorrent category missing → downloads land in the default path** → *Mitigation:* explicit task to create the category before first search; Bindery shows the category in its download-client settings for verification.
- **[Risk] No usable book indexers** (books are scarce on public trackers) → acquisition may be limited to manual grabs/Usenet later. *Mitigation:* scope note; not a blocker for deployment; indexer setup is a runtime task with operator judgment.
- **[Risk] Bindery and Audiobookshelf both see an "audiobooks" concept but disjoint storage** — confusion about where audiobooks live. *Mitigation:* documented non-goal; follow-up change mounts `Audiobooks` into audiobookshelf if desired.
- **[Risk] NFS root squash denies writes despite correct local dir ownership** → verify with a test file write from the pod before declaring done; if the export forbids non-root writes the whole pattern breaks (it doesn't today — calibre/radarr write as uid 1000).

## Migration Plan

1. Pre-create `/media/Books` and `/media/Audiobooks` on drone-04 (`uid:gid 1000:1000`).
2. Create BSM entries (`bindery/bindery-oidc/BINDERY_OIDC_POCKETID_CLIENT_SECRET`); copy `bw-auth-token` into the `bindery` namespace; register the OIDC client in PocketID (callback `https://bindery.beaver-cloud.ts.net/api/v1/auth/oidc/pocketid/callback`).
3. Commit the app + kustomize wiring; Argo CD syncs; verify Deployment/Pod healthy, ingress reachable from tailnet, Gatus green.
4. First-run: create local admin; configure PocketID provider in Settings → SSO; set `BINDERY_OIDC_ADMIN_GROUP` (already in env), verify OIDC login; optionally disable local auth.
5. Configure runtime: download client (`http://qbittorrent-app-service:8080`, category `bindery`), create the qBittorrent category, Prowlarr sync + book indexers, Calibre Bridge plugin (pull mode) + Calibre settings in Bindery, library roots (`/media/Books`, `/media/Audiobooks`), import modes (copy preferred over move; hardlink valid on same export).
6. Rollback: delete the Argo CD Application + `apps/bindery/` + the `apps/kustomization.yml` line (prune is off), delete namespace; PVC/PVCs for config are retained harmlessly; NAS directories untouched (operator deletes if desired). Calibre and qBittorrent need no rollback (Bindery only added a category and bridge registrations).

## Open Questions

None blocking. Deferred by design: Audiobookshelf mount/library re-point; whether to disable local auth after OIDC is verified; which book indexers to add in Prowlarr (operator choice at runtime).
