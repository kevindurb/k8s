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
- [x] 3.5 Release (delete, do not wipe data) the static NFS PVs `bindery-nas-media` and `music-assistant-nas-media` once their claims are gone; confirm `/media` on drone-04 is untouched (the `Books`/`Audiobooks` directories remain — removing them is out of scope).
- [x] 3.6 Verify no pods, PVCs, PVs, Ingresses, or Gatus ConfigMaps reference the removed apps (`kubectl get all,pvc,pv,ingress -A | grep -E 'minecraft|pokesim|f1timing|macro-tracker|consignment|searxng|music-assistant|bindery|semaphore'` returns nothing).

## 4. Credentials and external systems

- [ ] 4.1 Delete the BSM entries — BLOCKED: cluster `bw-auth-token` is read-only; needs the read-write BSM token or the user to delete the 12 entries listed in the task.: `f1timing/f1timing-secrets/F1TV_SECRET_KEY`, `macro-tracker/...` (both the OIDC and Mealie entries — enumerate from `apps/macro-tracker/*bitwarden-secret.yml` in git before deletion), `searxng/searxng-secret/SEARXNG_SECRET`, `bindery/bindery-oidc/BINDERY_OIDC_POCKETID_CLIENT_SECRET`, `semaphore/semaphore-secret/*` (enumerate all keys in the file before deleting). Use the BSM CLI/UI; do not print secret values.
- [x] 4.2 Delete the Pocket ID clients: `macro-tracker`, `bindery`, `semaphore` (the one referenced by `SEMAPHORE_OIDC_PROVIDERS`), and any client for `music-assistant` or `consignment-app` if one was created during their deploys. Verify none appear in the client list afterwards.
- [ ] 4.3 Check the tailnet policy — BLOCKED: kevindurb/infra is archived (read-only). Policy edit prepared as commit chore/remove-unused-games-funnel-tags in a local worktree (~/projects/infra-tailnet-prune); cannot push. Retarget when the new policy repo is known. (`kevindurb/infra`, `tailnet/policy.hujson`) and open a PR there if `tag:games` (minecraft) and `tag:funnel` (consignment-app) are now unused; `tag:infra` stays (argocd, omada), `tag:apps` stays (minus the removed members, which that repo tracks separately).
- [x] 4.4 Confirm no `bw-auth-token` remains in any removed namespace (namespaces are deleted; nothing should remain).

## 5. OpenSpec housekeeping

- [x] 5.1 Supersede the in-flight changes: record `deploy-bindery` and `deploy-music-assistant` as superseded by this change (e.g., archive both without syncing their deltas, or move them aside per the repo's supersede convention) so `book-acquisition` and `music-assistant` never enter `openspec/specs/`.
- [ ] 5.2 After this change is archived, verify `openspec/specs/` no longer contains `macro-tracker` and that no other spec references the removed apps.

## 6. Acceptance verification

- [x] 6.1 `https://macro-tracker.beaver-cloud.ts.net`, `https://bindery.beaver-cloud.ts.net`, `https://music-assistant.beaver-cloud.ts.net`, `https://semaphore.beaver-cloud.ts.net`, `https://searxng.beaver-cloud.ts.net`, `https://f1timing.beaver-cloud.ts.net`, `https://pokesim.beaver-cloud.ts.net`, `https://consignment.beaver-cloud.ts.net` all fail to resolve/connect; `minecraft.beaver-cloud.ts.net:25565` refuses connections.
- [x] 6.2 Gatus reports no endpoints for the removed apps; Homer renders without them; `just check-kustomize` passes on main; Argo CD shows no OutOfSync/missing apps related to the removed set.
- [x] 6.3 `zfs list` on the node pools shows no datasets for the eight destroyed volumes (including `Retain` PVs).
- [ ] 6.4 Archive this change (`openspec archive remove-unused-apps`) only after 3–6 are verified.
