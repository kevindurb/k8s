# Design

## Context

See `proposal.md` for motivation. Nine services are being retired: `minecraft`, `pokesim`, `f1timing`, `macro-tracker`, `consignment-app`, `searxng` (all `apps/`), `music-assistant` and `bindery` (`apps/`, both deployed but their `deploy-*` openspec changes were never finished), and `semaphore` (`platform/`). All are conventional single-replica Kustomize deployments behind the Tailscale ingress with `prune: false` Argo CD Applications. All data volumes are `zfs-local` (OpenEBS LocalPV-ZFS); `bindery` and `music-assistant` additionally carry static NFS PVs (`bindery-nas-media`, `music-assistant-nas-media`, 12 Ti, backed by the `/media` export).

Live state observed 2026-12-28 (read-only), PV reclaim policies:

| PVC | Size | Reclaim |
|---|---|---|
| `bindery/bindery-config` | 2 Gi | Delete |
| `consignment-app/consignment-app-data` | 1 Gi | Retain |
| `f1timing/f1timing-data` | 30 Gi | Retain |
| `macro-tracker/macro-tracker-data` | 1 Gi | Delete |
| `minecraft/minecraft-data` | 10 Gi | Retain |
| `music-assistant/music-assistant-data` | 10 Gi | Delete |
| `pokesim/pokesim-data` | 10 Gi | Retain |
| `semaphore/semaphore-data` | 5 Gi | Retain |

The user has explicitly approved destroying **all** of these volumes, including the `Retain` ones and their zvols. `searxng` has no PVC. The static NFS PVs are released, not deleted; the `/media` export and `bindery`-managed directories (`/media/Books`, `/media/Audiobooks`) are left in place — removing data from the NAS export is a separate decision.

`macro-tracker` has an OpenSpec capability spec (8 requirements) covered by the REMOVED delta in this change. `music-assistant` (`deploy-music-assistant`) and `bindery` (`deploy-bindery`) carry unarchived NEW capabilities (`music-assistant`, `book-acquisition`) that have never landed in `openspec/specs/`.

## Goals / Non-Goals

**Goals:**

- Zero running workloads, Ingresses, Gatus checks, Homer entries, or Git references for the nine apps.
- No orphaned credentials in BSM or Pocket ID once the apps are gone.
- All PVCs and PVs gone, including `Retain` PVs and their zvols (explicitly approved data destruction).
- `macro-tracker` capability removed from the spec baseline; `deploy-bindery` and `deploy-music-assistant` closed out as superseded.

**Non-Goals:**

- Deleting or modifying data on the `/media` NFS export (bindery's managed library trees, music-assistant's mounts). The static PVs are released; the export contents stay.
- Rewriting historical documentation (past migration notes, archived change artifacts).
- Removing the `minecraft-builder` agent skill or other repo tooling that mentions Minecraft — that is developer tooling, not cluster state; leave it alone.
- Touching qBittorrent, Prowlarr, Calibre, or other services bindery/music-assistant merely talked to at runtime.
- Re-scoping the surviving `*arr` suites.

## Decisions

### Remove GitOps intent first, then delete live resources

With `prune: false`, removing Git config does nothing to the live cluster, and deleting live resources first would let self-heal recreate them. Order:

1. Merge the Git change (delete the nine Kustomize roots, parent kustomization lines, Homer entries, docs rows). Argo CD syncs; the Applications remain but manage nothing new.
2. Delete the nine Argo CD Applications (foreground cascade), then delete namespaces, PVCs, then PVs.
3. Delete external credentials (BSM entries, Pocket ID clients).
4. Archive this change; close out the two superseded deploy changes.

### PVC and PV deletion, including Retain zvols

Deleting a PVC leaves a `Retain` PV behind. For the five `Retain` volumes, flip each PV's `reclaimPolicy` to `Delete` before deleting the PVC (or delete the PV after the PVC and destroy the zvol on the hosting node) so the zvol is actually destroyed rather than orphaned. `Delete`-policy PVs (`bindery-config`, `macro-tracker-data`, `music-assistant-data`) are destroyed with their PVCs. Which node hosts each zvol is determined at execution time from the PV's `csi.volumeHandle` / node topology; destruction is verified by listing zpools/datasets on the node afterwards.

### Static NFS PVs are released, not deleted

`bindery-nas-media` and `music-assistant-nas-media` are static PVs pointing at the shared `/media` export. Deleting them destroys nothing on the NAS and is unnecessary; delete the PVs once Released so they don't linger, and leave `/media` untouched.

### Superseding the in-flight deploy changes

`deploy-bindery` (20/26 tasks) and `deploy-music-assistant` (13/14) are both deployed-but-unverified. This change removes both apps, so their remaining tasks (runtime configuration, live verification) are uncompletable. They are closed out as **superseded by removal**, not archived as complete and not archived with spec sync — their `book-acquisition` and `music-assistant` deltas never enter `openspec/specs/`. Tasks for this change include an explicit step to close them out and record them as superseded.

### Credentials deleted after workloads, OIDC clients last

BSM entries and Pocket ID clients are deleted after the workloads are gone, so nothing half-alive ever depends on a missing secret. The `consignment-app` Funnel ingress disappears with the cascade delete in step 2.

## Risks / Trade-offs

- **Permanent data loss** — approved by the user per app, but irreversible: macro-tracker history, minecraft world, pokesim saves, consignment-app business data, f1timing timing history, semaphore config/history, bindery config, music-assistant config. → Tasks call out the explicit confirmation before any PV/zvol deletion; nothing is deleted implicitly by deleting a namespace.
- **`deploy-bindery` / `deploy-music-assistant` closed as superseded** — if the user reconsiders either app, work resumes from git history, not from those changes. → Recorded in this change and in the closed changes' notes.
- **Consignment-app was internet-facing** — deleting the Ingress closes the Funnel; anyone with the URL loses access immediately. → Intended; no redirect or tombstone is provided.
- **References hiding in docs/components** — e.g. `components/network-policy/network-policies.yml`, `docs/network-segmentation.md`, `docs/tailscale-acl-hardening.md`, `docs/storage-placement.md` mention some of these apps. → Tasks include a repo-wide grep gate for each app name before merge; historical narrative stays untouched.
- **Homer/Gatus drift** — removing apps without cleaning Homer/Gatus leaves dead links/checks. → Both are edited in the same commit as the Kustomize removals.
- **Order-of-operations slip** (live deletion before Git merge) lets self-heal recreate workloads. → Git lands first; live deletion is a separate, deliberate step in tasks.md.

## Migration Plan

1. **Git (PR)**: delete the nine Kustomize roots and their parent `kustomization.yml` entries; remove Homer entries; update `docs/secrets.md`, `docs/storage-placement.md` and any live-reference docs; `just check-kustomize` green.
2. **Merge**; Argo CD syncs; Applications become empty/degraded but self-heal nothing.
3. **Live teardown**: cascade-delete the nine Applications; delete namespaces; delete PVCs; flip/delete `Retain` PVs; verify zvols gone on the nodes; release the two static NFS PVs.
4. **Credentials**: delete BSM entries (`f1timing/*`, `macro-tracker/*` ×2, `searxng/*`, `bindery/bindery-oidc/*`, `semaphore/*`, plus any others found by grep) and the corresponding Pocket ID clients; delete the namespaces' `bw-auth-token` copies implicitly with the namespaces.
5. **Verify**: no Ingresses/hostnames resolve, no pods/PVCs/PVs remain, Gatus green without the removed checks, Homer clean, `just check-kustomize` on main.
6. **Spec**: delta removes `macro-tracker`; archive closes it out. Supersede `deploy-bindery` and `deploy-music-assistant`.

Rollback: before step 3, revert the Git PR. After step 3, rollback is not possible for deleted data; re-deploying from Git restores empty apps only.

## Open Questions

- Whether `docs/network-segmentation.md` / `docs/tailscale-acl-hardening.md` describe any of these apps as *current* examples (vs. history) and need a one-line touch-up — determined by the grep in tasks, not blocking.
- Exact BSM entry list for `macro-tracker` and `searxng` (exact paths) — enumerated from the `BitwardenSecret` manifests during implementation.
