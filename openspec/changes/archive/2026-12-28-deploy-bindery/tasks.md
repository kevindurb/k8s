# Tasks

## 1. Prerequisites (out-of-band, before merge)

- [x] 1.1 Create `/media/Books` and `/media/Audiobooks` on the NFS export (on drone-04, as root) owned `1000:1000`, mode `0755`; verify with `ls -ldn /media/Books /media/Audiobooks` on drone-04.
- [x] 1.2 Create the PocketID OIDC client: name `bindery`, callback URL `https://bindery.beaver-cloud.ts.net/api/v1/auth/oidc/pocketid/callback`, scopes `openid profile email groups`; record client ID and secret. Verify the client appears in the PocketID admin UI.
- [x] 1.3 Create BSM entries in project `k8s` (`9f9eadfd-c4e7-4fef-aa04-b515003bf64d`): `bindery/bindery-oidc/BINDERY_OIDC_POCKETID_CLIENT_SECRET` (the client secret). Follow the `docs/secrets.md` conventions (BSM entry names follow `<namespace>/<target-secret>/<secret-key>`); record the entry UUID for the `BitwardenSecret` mapping.
- [x] 1.4 Create the `bindery` namespace up front (`kubectl create namespace bindery`) and copy `bw-auth-token` into it per `docs/secrets.md` (pipe the `default` copy through `jq`, never print it). Verify with `kubectl -n bindery get secret bw-auth-token`. The sm-operator cannot sync the OIDC secret until this exists in the namespace.

## 2. Manifests (`apps/bindery/`)

- [x] 2.1 Create `apps/bindery/deployment.yml`: Deployment (`app` container, image `ghcr.io/vavallee/bindery:1.56.0@sha256:fd8c42389fc2f3d00da8773adacc3589e8987962983f266cb9a50a363c92f1ad`, port `http: 8787`, `Recreate`, 1 replica), config PVC (2 Gi, `zfs-local`) mounted at `/config`, plus `nas-media` mounted at `/media`; `Service` (`http` → `http`); `Ingress` (class `tailscale`, annotations `tailscale.com/proxy-group: ingress-proxy-group`, `tailscale.com/tags: tag:media`, `tls: [bindery]`). Env: `TZ=America/Denver`, `BINDERY_LIBRARY_DIR=/media/Books`, `BINDERY_AUDIOBOOK_DIR=/media/Audiobooks`, `BINDERY_DOWNLOAD_DIR=/media/Downloads/bindery`, `BINDERY_IMAGE_CACHE_MAX_MB=512`, `BINDERY_OIDC_REDIRECT_BASE_URL=https://bindery.beaver-cloud.ts.net`, `BINDERY_OIDC_POCKETID_ISSUER=https://idp.beaver-cloud.ts.net`, `BINDERY_OIDC_ADMIN_GROUP=admins`, plus `envFrom` secretRef `bindery-oidc` (carries `BINDERY_OIDC_POCKETID_CLIENT_SECRET`). Probes: liveness `/api/v1/health`, readiness `/api/v1/health/ready` (`timeoutSeconds: 3`). Resources: requests `100m`/`128Mi`, limits `500m`/`1Gi`. Verify with `kustomize build apps/bindery`.
- [x] 2.2 Create `apps/bindery/kustomization.yml` mirroring `apps/radarr/kustomization.yml`: `namespace`/`namePrefix: bindery`, resources `deployment.yml` + `oidc-bitwarden-secret.yml`, components `../../components/storage-home-drone-03` (pins the pod to drone-03, where `zfs-local` PVCs live), `../../components/nas-media`, `../../components/app-pod-hardening`, `../../components/app-tmp-dirs`; gatus ConfigMap generator with `gatus.io/enabled: 'true'`; standard labels. Verify with `kustomize build apps/bindery`.
- [x] 2.3 Create `apps/bindery/oidc-bitwarden-secret.yml` following the `apps/linkding/oidc-bitwarden-secret.yml` pattern: `BitwardenSecret` with `metadata.name: oidc` (becomes `bindery-oidc` under the namePrefix), org `575f69b2-49f4-456d-bd6f-b14101103188`, project `9f9eadfd-c4e7-4fef-aa04-b515003bf64d`, `spec.secretName: bindery-oidc` (final post-prefix Secret name — Kustomize does not rewrite it), `onlyMappedSecrets: true`, mapping of the `.../BINDERY_OIDC_POCKETID_CLIENT_SECRET` BSM entry to key `BINDERY_OIDC_POCKETID_CLIENT_SECRET`, `authToken` ref `bw-auth-token`/`token`. Verify the rendered `spec.secretName` equals the `envFrom` secretRef name in the Deployment.
- [x] 2.4 Create `apps/bindery/app.yml` (Argo CD Application, path `apps/bindery`, namespace `bindery`, project `apps`, namespace `bindery` destination, standard syncPolicy with `CreateNamespace: true` and PSA labels copied from `apps/seerr/app.yml`) and register it in `apps/kustomization.yml` (alphabetical position). Verify with `kustomize build apps`.
- [x] 2.5 Create `apps/bindery/gatus.yml` (endpoint `bindery`, url `http://bindery-app-service.bindery/api/v1/health`) matching the pattern in `apps/radarr/gatus.yml`; verify it renders under the `gatus.io/enabled` label.
- [x] 2.6 Add a Bindery entry to `apps/homer/config/config.yml` (Media section) pointing at `https://bindery.beaver-cloud.ts.net`.
- [x] 2.7 Run `just check-kustomize` (or at minimum `kustomize build` on changed roots) and the pre-commit hooks; fix all findings. Verify CI-equivalent validation passes.

## 3. Deploy and verify

- [x] 3.1 Merge/push; confirm Argo CD creates `bindery` namespace + app and syncs; verify `kubectl -n bindery get pods` is Ready and the OIDC-related Secret `bindery-oidc` is populated by the sm-operator (`kubectl -n bindery get bitwardensecret` shows `SuccessfulSync=True`).
- [x] 3.2 From a tailnet device, open `https://bindery.beaver-cloud.ts.net`; verify TLS is served by the tailscale ingress and Bindery's first-run page loads. Verify gatus reports the endpoint up.
- [x] 3.3 Complete first-run setup: create the local admin account (break-glass). Verify login works.
- [x] 3.4 Write a test file as uid 1000 into `/media/Books` and `/media/Audiobooks` from inside the pod (`kubectl exec ... touch ...`) to prove the NFS export accepts the pod's uid (root-squash check); then delete the test files.

## 4. Runtime configuration

- [x] 4.1 qBittorrent: create category `bindery` with save path `/media/Downloads/bindery`; verify via the qBittorrent WebUI/API that it exists before pointing Bindery at it.
- [x] 4.2 Bindery → Settings → Download clients: add qBittorrent at `http://qbittorrent-app-service:8080` (API path as required by the UI), test the connection, set category `bindery`; verify with a manual "grab" of a test release (or at minimum a successful connection test).
- [x] 4.3 Prowlarr: add/enable book-capable indexers in Prowlarr and confirm Bindery syncs them (Bindery Settings → Indexers shows the Prowlarr-sourced list); if no suitable indexer exists, record that acquisition will be manual-only until one is added.
- [ ] 4.4 (BLOCKED on browser step: PocketID login round-trip needs a human; provider is registered and discovery reports ok) Bindery → Settings → SSO/OIDC: add provider `pocketid` (issuer `https://idp.beaver-cloud.ts.net`, client `bindery`, secret left as the env-provided placeholder); sign out and back in via "Sign in with PocketID"; verify the `admins` group maps to the admin role; verify a non-admin member lands as a regular user.
- [x] 4.5 PocketID/BSM hygiene: confirm no client secret material appears in git (`git log -p -- apps/bindery` clean) and that the BSM entry name matches `docs/secrets.md` conventions; add the bindery OIDC row to the OIDC clients table in `docs/secrets.md` if the convention requires it.
- [ ] 4.6 (BLOCKED on Calibre desktop UI) Calibre: install the Bindery Bridge plugin (≥ 0.8.0) inside the `calibre` desktop instance, set pull mode with a fresh ≥16-char API key and Bindery URL `https://bindery.beaver-cloud.ts.net`; in Bindery → Settings → Calibre set the key and enable the Bridge/pull transport; check the plugin pulls the empty queue on connect (status line shows last check-in).
- [x] 4.7 Bindery → library settings: confirm `BINDERY_LIBRARY_DIR`/`BINDERY_AUDIOBOOK_DIR` are honoured (`/media/Books`, `/media/Audiobooks`) and import mode is `hardlink` (or `copy` if hardlink is unavailable across the mount — verify with a real import).
- [ ] 4.8 (ebook leg PASSED 2026-12-14: downloaded from Knaben via Prowlarr, hardlinked into /media/Books; audiobook leg blocked: no audiobook releases on the configured indexers) End-to-end smoke test: follow a book (or add by search), let it download → verify file lands under `/media/Books/...`, appears in Bindery as imported, appears in Calibre (Bridge delivered it), and that nothing was written to `/media/eBooks` directly by Bindery. Confirm an audiobook follows the same path into `/media/Audiobooks` and does **not** appear in Calibre.

## 5. Optional follow-ups

- [ ] 5.1 (Optional) Disable local password auth (`BINDERY_LOCAL_AUTH_ENABLED=false`) once OIDC login is verified — commit the env change separately and confirm OIDC still works.
- [ ] 5.2 (Optional) Mount `nas-media` `subPath: Audiobooks` into the audiobookshelf pod and add an "Audiobooks" library in its UI so Bindery's audiobook imports are playable; do not touch existing PVCs.
- [ ] 5.3 (Optional) Document Bindery in the repo docs (e.g. `docs/` app list) if a running inventory is maintained.

## Workflow follow-up

- Archive the change with `openspec archive deploy-bindery` after verification passes.
