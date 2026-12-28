# Proposal

## Why

Nine deployed services no longer serve a purpose Kevin uses: they cost resources, Renovate and operator attention, credential surface (BSM entries, Pocket ID clients), and — for the consignment app — a publicly reachable Tailscale Funnel endpoint. They are being retired wholesale rather than one-by-one because the removal shape is identical for all nine (the same pattern as `remove-focus-timer-and-donetick`).

## What Changes

- **BREAKING**: Remove the `apps/minecraft`, `apps/pokesim`, `apps/f1timing`, `apps/macro-tracker`, `apps/consignment-app`, `apps/searxng`, `apps/music-assistant`, and `apps/bindery` Kustomize roots and their `apps/kustomization.yml` entries, plus the `platform/semaphore` Kustomize root and its `platform/kustomization.yml` entry.
- **BREAKING**: Delete the live Argo CD Applications, workloads, Services, Ingresses, ConfigMaps (including generated Gatus config), `BitwardenSecret`s, PVCs, and PVs explicitly, because Argo CD pruning is disabled. All data volumes are destroyed, including `Retain`-policy PVs and their zvols, per explicit user decision: `pokesim-data` (10Gi), `minecraft-data` (10Gi), `f1timing-data` (30Gi), `macro-tracker-data` (1Gi, SQLite history), `consignment-app-data` (1Gi, business/inventory data), `music-assistant-data` (10Gi), `semaphore-data` (5Gi), `bindery-config` (2Gi). The static NFS PVs (`bindery-nas-media`, `music-assistant-nas-media`) reference the shared `/media` export and are released, not deleted.
- **BREAKING**: The `consignment-app` Funnel endpoint (`consignment.beaver-cloud.ts.net`, public internet) stops serving; the Ingress and its funnel configuration are deleted.
- Remove the Homer entries (Minecraft, PokeSim, F1 Timing, Consignment, SearXNG, Bindery, Semaphore) and any Gatus references.
- Delete the BSM entries and Pocket ID OIDC clients owned by these apps (macro-tracker, searxng if registered, bindery, music-assistant, consignment-app, and any others found), and remove the apps' rows from `docs/secrets.md` and `docs/storage-placement.md`.
- Supersede the in-flight `deploy-bindery` and `deploy-music-assistant` changes: both were deployed but are being removed before their remaining tasks (runtime configuration and verification) were done. Neither is archived as complete; this change records that they are superseded by removal.
- `deploy-music-assistant`'s unarchived `music-assistant` capability and `deploy-bindery`'s unarchived `book-acquisition` capability never land in `openspec/specs/`; no spec delta is needed for them here.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `macro-tracker`: remove all requirements — the service is being retired, so the GitOps-managed lifecycle, tailnet access, Pocket ID sign-in, SQLite persistence, hardening, BSM secret delivery, and health-probe requirements no longer hold.

## Impact

- **Git**: delete 8 app directories (`apps/{minecraft,pokesim,f1timing,macro-tracker,consignment-app,searxng,music-assistant,bindery}`) and `platform/semaphore/`; edit `apps/kustomization.yml`, `platform/kustomization.yml`, `apps/homer/config/config.yml`, `docs/storage-placement.md`, `docs/secrets.md` (rows for removed apps), and `docs/network-segmentation.md` / `docs/tailscale-acl-hardening.md` if they reference removed apps as live examples (historical narrative stays untouched).
- **Live cluster**: 9 namespaces deleted (`minecraft`, `pokesim`, `f1timing`, `macro-tracker`, `consignment-app`, `searxng`, `music-assistant`, `bindery`, `semaphore`); all PVCs and their backing PVs/zvols destroyed; static NFS PVs released; Funnel exposure gone.
- **OpenSpec**: REMOVED delta for `macro-tracker`; the `deploy-bindery` and `deploy-music-assistant` changes are marked superseded by this change and must not be applied or archived after this one lands.
- **Out of scope**: the Calibre/Calibre-web library layout, the `/media` NFS export, and anything not named above. Historical documentation narrative is not rewritten.
