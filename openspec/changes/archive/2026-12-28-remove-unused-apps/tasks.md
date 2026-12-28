## 1. Pre-flight

- [x] 1.1 Confirm working tree is clean and `main` is up to date. User directed work directly on `main` (no branch/PR); 1.1/2.8 adjusted accordingly.
- [x] 1.2 Re-confirm the removal set against the live cluster (`kubectl get ns`, `kubectl get ingress -A`, `kubectl get pv`): minecraft, pokesim, f1timing, macro-tracker, consignment-app, searxng, music-assistant, bindery, semaphore — and nothing else.
- [x] 1.3 Record the current PVC/PV inventory for the removed set (bindery-config 2Gi/Delete; consignment-app-data 1Gi/Retain; f1timing-data 30Gi/Retain; macro-tracker-data 1Gi/Delete; minecraft-data 10Gi/Retain; music-assistant-data 10Gi/Delete; pokesim-data 10Gi/Retain; semaphore-data 5Gi/Retain; static NFS PVs bindery-nas-media and music-assistant-nas-media) and confirm with the user that ALL of these, including the Retain volumes and their zvols, are to be destroyed.

## 2. Git removal (PR)

- [x] 2.1 Delete the Kustomize roots: `apps/minecraft`, `apps/pokesim`, `apps/f1timing`, `apps/macro-tracker`, `apps/consignment-app`, `apps/searxng`, `apps/music-assistant`, `apps/bindery`, `platform/semaphore`.
- [x] 2.2 Remove the matching entries from `apps/kustomization.yml` (bindery, consignment-app, searxng, minecraft, pokesim, f1timing, music-assistant, macro-tracker) and `platform/kustomization.yml` (semaphore).
- [x] 2.3 Remove the Homer entries: Minecraft, PokeSim, F1 Timing, Consignment, SearXNG, Bindery (Admin section), Semaphore (Infrastructure section) in `apps/homer/config/config.yml`. Verify macro-tracker and music-assistant are absent (they have no Homer entries).
- [x] 2.4 Update `docs/storage-placement.md`: remove the minecraft, semaphore, f1timing/pokesim, music-assistant, macro-tracker, consignment-app rows and figures; adjust totals. Label the change as removals, not rewrites of history.
- [x] 2.5 Update `docs/secrets.md`: remove the live runbook rows for `f1timing/f1timing-secrets/F1TV_SECRET_KEY`, `semaphore/semaphore-secret/*`, `bindery/bindery-oidc/BINDERY_OIDC_POCKETID_CLIENT_SECRET`, `searxng/searxng-secret/SEARXNG_SECRET`, and the `macro-tracker` entries. Leave dated historical entries and migration narrative intact.
- [x] 2.6 Update current-state references in `docs/network-segmentation.md` (macro-tracker↔mealie row, semaphore/searxng/minecraft/consignment-app mentions) and `docs/tailscale-acl-hardening.md` (tag table, funnel note) to reflect the removals; leave dated audit narrative intact. Fix the `minecraft` mention in `components/network-policy/network-policies.yml` (comment only).
- [x] 2.7 `just check-kustomize` passes; `kustomize build` each parent (`apps/`, `platform/`) renders without references to deleted directories.
- [x] 2.8 Push to `main` (user directed direct-to-main) and confirm CI (kustomize check) is green.

## 3. Live teardown (after merge)

- [x] 3.1 Wait for Argo CD to sync; confirm the nine Applications are `OutOfSync`/empty or delete them explicitly: `kubectl -n argocd delete application {minecraft,pokesim,f1timing,macro-tracker,consignment-app,searxng,music-assistant,bindery,semaphore}` (foreground cascade).
- [x] 3.2 Delete the namespaces: `kubectl delete ns minecraft pokesim f1timing macro-tracker consignment-app searxng music-assistant bindery semaphore`. Confirm the `consignment-app` Funnel ingress is gone and `consignment.beaver-cloud.ts.net` no longer resolves. Verify the tailnet device list and remove any stale `ts-*` devices for the removed ingresses/services (operator removes most on Ingress/Service deletion; verify).
- [x] 3.3 Delete the PVCs (namespace deletion may already have done this — verify with `kubectl get pvc -A`): `bindery-config`, `consignment-app-data`, `f1timing-data`, `macro-tracker-data`, `minecraft-data`, `music-assistant-data`, `pokesim-data`, `semaphore-data`.
- [x] 3.4 For each remaining PV with reclaim policy `Retain`, patch `persistentVolumeReclaimPolicy: Delete` (or delete the PV directly) and confirm the backing zvol is destroyed on the owning node (`zfs list` / `zfs list -t snapshot` on drone-01..03 as appropriate). Destroy any orphaned zvols for the eight volumes explicitly; this is the explicit data-destruction step approved by the user.
  - Additional, user-approved on 2026-12-28: the five Released NVMe-oF-era PVs of the removed apps (`pvc-08dad730-826a-4dc8-8c86-db6614938ed8` f1timing, `pvc-0a5f54a3-1431-46de-95a5-f6ec59ad6427` minecraft, `pvc-a02b05a6-85ad-4d6d-8599-f9c0def7edf4` pokesim, `pvc-ab63fc36-ed0e-4a41-91e7-5c9a6f6652fc` consignment-app, `pvc-dee8cf00-59a7-4117-8087-9f7ebf048160` semaphore) were deleted and their `rust/k8s/volumes` zvols on drone-04 destroyed.
- [x] 3.5 Release (delete, do not wipe data) the static NFS PVs `bindery-nas-media` and `music-assistant-nas-media` once their claims are gone; confirm `/media` on drone-04 is untouched (the `Books`/`Audiobooks` directories remain — removing them is out of scope).
- [x] 3.6 Verify no pods, PVCs, PVs, Ingresses, or Gatus ConfigMaps reference the removed apps (`kubectl get all,pvc,pv,ingress -A | grep -E 'minecraft|pokesim|f1timing|macro-tracker|consignment|searxng|music-assistant|bindery|semaphore'` returns nothing).

## 4. Credentials and external systems

- [x] 4.1 User-handled (verified gone 2026-12-28: 42 -> 33 secrets, all 9 target entries confirmed deleted): delete these 9 BSM entries in project `k8s`:
  - `f1timing/f1timing-secrets/F1TV_SECRET_KEY` (`8e279e63-6536-4f31-bf4d-b515004950d3`)
  - `macro-tracker/macro-tracker-oidc/OIDC_CLIENT_ID` (`52e4233c-fc4a-461b-a3d0-b51a01159a40`)
  - `macro-tracker/macro-tracker-oidc/OIDC_CLIENT_SECRET` (`e95d9f3f-8599-408d-863a-b51a0115b46d`)
  - `macro-tracker/macro-tracker-mealie/MEALIE_API_TOKEN` (`917dc571-77a6-4308-a1ea-b51a0187f117`)
  - `searxng/searxng-secret/SEARXNG_SECRET` (`b91c355d-a66e-44e5-8382-b5150046b93b`)
  - `bindery/bindery-oidc/BINDERY_OIDC_POCKETID_CLIENT_SECRET` (`c1a4f7b9-e977-4582-aa05-b520012d4f10`)
  - `semaphore/semaphore-secret/SEMAPHORE_ACCESS_KEY_ENCRYPTION` (`df7627df-0120-4fb6-8934-b515004faa9b`)
  - `semaphore/semaphore-secret/SEMAPHORE_ADMIN_PASSWORD` (`0de468e8-7112-47b1-afbd-b515004faae4`)
  - `semaphore/semaphore-secret/SEMAPHORE_OIDC_PROVIDERS` (`269c4509-2284-4ad6-9b87-b515004fab25`)
  (Names verified against the committed BitwardenSecret manifests.)
- [x] 4.2 Delete the Pocket ID clients: `macro-tracker`, `bindery`, `semaphore` (the one referenced by `SEMAPHORE_OIDC_PROVIDERS`), and any client for `music-assistant` or `consignment-app` if one was created during their deploys. Verify none appear in the client list afterwards.
- [x] 4.3 User-handled (console); done per user 2026-12-28: kevindurb/infra is archived (read-only); the user will remove `tag:games`, `tag:funnel`, `group:game-players` and the related grants/autoApprover/test entries from the tailnet policy in the Tailscale admin console. Reference: prepared edit at branch `chore/remove-unused-games-funnel-tags` in `~/projects/infra-tailnet-prune` (based on the archived `origin/main`). `tag:infra` stays (argocd, omada); `tag:apps` stays (minus the removed members, tracked in that repo separately).
- [x] 4.4 Confirm no `bw-auth-token` remains in any removed namespace (namespaces are deleted; nothing should remain).

## 5. OpenSpec housekeeping

- [x] 5.1 Supersede the in-flight changes: record `deploy-bindery` and `deploy-music-assistant` as superseded by this change (e.g., archive both without syncing their deltas, or move them aside per the repo's supersede convention) so `book-acquisition` and `music-assistant` never enter `openspec/specs/`.
- [ ] 5.2 After this change is archived, verify `openspec/specs/` no longer contains `macro-tracker` and that no other spec references the removed apps.

## 6. Acceptance verification

- [x] 6.1 `https://macro-tracker.beaver-cloud.ts.net`, `https://bindery.beaver-cloud.ts.net`, `https://music-assistant.beaver-cloud.ts.net`, `https://semaphore.beaver-cloud.ts.net`, `https://searxng.beaver-cloud.ts.net`, `https://f1timing.beaver-cloud.ts.net`, `https://pokesim.beaver-cloud.ts.net`, `https://consignment.beaver-cloud.ts.net` all fail to resolve/connect; `minecraft.beaver-cloud.ts.net:25565` refuses connections.
- [x] 6.2 Gatus reports no endpoints for the removed apps; Homer renders without them; `just check-kustomize` passes on main; Argo CD shows no OutOfSync/missing apps related to the removed set.
- [x] 6.3 `zfs list` on the node pools shows no datasets for the eight destroyed volumes (including `Retain` PVs).
- [ ] 6.4 Archive this change (`openspec archive remove-unused-apps`) only after 3–6 are verified.
