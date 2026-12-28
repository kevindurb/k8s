> **Superseded (2026-12-28):** this change was archived with `--skip-specs` because the app was removed by the `remove-unused-apps` change before its remaining tasks were completed. Do not re-apply or re-archive.

# Proposal

## Why

The homelab's media stack covers movies and TV (Radarr/Sonarr via the in-flight `deploy-arr-suite` change) and music (Navidrome + beets), but there is no automated acquisition path for ebooks and audiobooks. Readarr was retired in June 2025, leaving nothing scheduling, fetching and filing books. Bindery (https://github.com/vavallee/bindery) is a maintained, self-hosted ebook/audiobook manager that follows authors, searches Usenet/torrent indexers, and imports into a library — effectively the missing Readarr replacement. Deploying it closes the book-acquisition gap using the same patterns as the rest of the *arr suite.

## What Changes

- **New app `apps/bindery/`** deployed from `ghcr.io/vavallee/bindery` (pinned digest), exposed at `https://bindery.beaver-cloud.ts.net` via the Tailscale ingress with `tag:media`, following the repo's app conventions (kustomize template, `app.yml`, `gatus.yml`, pod hardening, `nas-media` NFS mount).
- **Storage layout**: Bindery-managed library roots on the existing `nas-media` NFS export — `/media/Books` (ebooks) and `/media/Audiobooks` (audiobooks) — and downloads via the existing `/media/Downloads` tree. Single-filesystem layout so import hardlinks work. The Calibre library at `/media/eBooks` is left untouched; Bindery manages its own tree and registers imports with Calibre instead of writing into it.
- **Download path**: new `bindery` category in qBittorrent saving to `/media/Downloads/bindery`, reached over the same Mullvad-confined qBittorrent deployment used by Radarr/Sonarr. Indexers come from the existing Prowlarr instance via Torznab/Newznab sync (book-capable indexers added to Prowlarr as part of runtime configuration).
- **Calibre handoff**: Bindery registers each imported ebook with Calibre via the Bindery Bridge plugin (pull mode preferred, no shared filesystem needed) so books land in `metadata.db` and become visible in Calibre/Calibre-web. Audiobooks are not registered (ebook-only).
- **Authentication**: PocketID OIDC (`https://idp.beaver-cloud.ts.net`), matching the other SSO'd apps in the cluster. Client secret delivered via a BSM-backed `BitwardenSecret`; `BINDERY_LOCAL_AUTH_ENABLED` stays enabled initially to avoid lockout.
- **Observability/access**: Gatus check, homer link, Argo CD app registration, standard gatus/homer conventions.
- No changes to qBittorrent, Prowlarr, Calibre, or Calibre-web manifests beyond what qBittorrent category configuration requires at runtime (runtime config, no manifest change). Audiobookshelf is **not** re-pointed in this change (see Non-goals in design).

## Capabilities

### New Capabilities
- `book-acquisition`: the automated ebook/audiobook pipeline — followed authors, indexer search, torrent download via the shared qBittorrent/Mullvad path, supervised import into a Bindery-managed library on shared storage, registration with Calibre, and access control via PocketID SSO.

### Modified Capabilities
None. (`media-automation` is being introduced by the in-flight `deploy-arr-suite` change; this change deliberately does not touch it. Requirements here cover only the book/audiobook path.)

## Impact

- **New files**: `apps/bindery/` (`deployment.yml`, `kustomization.yml`, `app.yml`, `gatus.yml`, `oidc-bitwarden-secret.yml`), plus one line in `apps/kustomization.yml` and a homer link in `apps/homer/config/config.yml`.
- **Secrets (BSM)**: new entries `bindery/bindery-oidc/BINDERY_OIDC_POCKETID_CLIENT_SECRET` under the existing `k8s` BSM project; a `bw-auth-token` copy in the `bindery` namespace (out-of-band bootstrap per `docs/secrets.md`). New OIDC client registered in PocketID (manual admin step).
- **Storage**: two new directories on the `/media` NFS export (`Books`, `Audiobooks`), owned by uid/gid 1000.
- **Runtime (post-deploy, via UIs/APIs)**: qBittorrent `bindery` category; Prowlarr book indexers (if any are available/desired); Bindery first-run admin account; Bindery OIDC provider entry; Calibre Bridge plugin install + Bindery Calibre settings; optional admin-group mapping to PocketID `admins`.
- **Not affected**: sealed secrets, qBittorrent/Radarr/Sonarr manifests, Audiobookshelf library layout, network policies (Bindery needs no extra egress rules beyond what existing media apps have).
