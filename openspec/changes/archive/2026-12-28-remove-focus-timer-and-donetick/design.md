# Design

## Context

See `proposal.md` for motivation. Both apps are conventional single-replica
Kustomize deployments behind the Tailscale ingress with `prune: false` Argo CD
Applications, one SQLite PVC each on `zfs-local` (focus-timer 1 Gi pinned to
drone-03, donetick 5 Gi), a BSM-backed `BitwardenSecret` each, a Gatus entry, a
Homer entry, and Pocket ID OIDC clients. Focus-timer additionally has an open,
unfinished change (`deploy-focus-timer`, 17/22 tasks, live-verification tasks
3.4/3.5 never done). Neither app has a capability spec in `openspec/specs/`;
focus-timer's spec exists only inside that unarchived change.

Live state observed 2026-12-17 (read-only):

- `focus-timer`: PVC `focus-timer-data` Bound, PV `pvc-a92c65cc-...` reclaim policy **Delete**; one pod, `Running`, age ~4h39m (freshly deployed).
- `donetick`: PVC `donetick-data` Bound, PV `pvc-173c4f38-...` reclaim policy **Retain**; one pod, `Running`, age 14d. A second, pre-existing `Released` PV `pvc-97645b84-...` (~4.6 Gi, `zfs-generic-nvmeof-csi`, 60d old) also references `donetick/donetick-data` and is residue from the NVMe-oF migration noted in `docs/storage-placement.md`.

## Goals / Non-Goals

**Goals:**

- Zero running workloads, Ingresses, Gatus checks, Homer entries, or Git references for either app.
- No orphaned credentials in BSM, Pocket ID, or Todoist once the apps are gone.
- Both namespaces deleted; both PVCs deleted; Git remains the single source of truth for what remains.
- The open `deploy-focus-timer` change is closed out as superseded so it cannot later be applied or archived stale.

**Non-Goals:**

- Destroying the donetick zvol behind the `Retain` PV (requires a separate, explicit decision after inspecting the Released PV; this change only deletes the PVC).
- Touching the 2026-12-17 NVMe-oF leftover PV `pvc-97645b84-...` — it is not owned by this workload and its disposition is tracked separately in `docs/storage-placement.md`.
- Editing historical narrative docs (`docs/tsidp-to-pocket-id.md`, `docs/tailscale-acl-hardening.md`, `docs/network-segmentation.md`), which describe past migrations and must remain truthful as history.
- Deleting or modifying the `kevindurb/focus-timer` source repository or the published GHCR image.
- Deleting the Pocket ID clients before the apps are torn down is out of order; clients go last so sign-in simply stops working the moment the app disappears, never before a user could still need it for export (there is no export path — deletion is the point).

## Decisions

### Remove GitOps intent first, then delete live resources

With `prune: false`, removing the app from Git does nothing to the live
cluster. The order that avoids fighting self-heal is:

1. Merge the Git change (delete `apps/focus-timer/`, `apps/donetick/`, kustomization entries, Homer entries, docs). Argo CD syncs; the two Applications remain but manage nothing new.
2. Delete the two Argo CD Applications, then delete the namespaces and PVCs explicitly.
3. Delete external credentials (BSM entries, Pocket ID clients, Todoist app).
4. Archive the spec delta.

Deleting Git first means a mid-removal crash leaves at worst stale-but-harmless
live resources that the explicit deletions in step 2 then remove; deleting live
first would let self-heal recreate pods from the still-present Git config.

### Let cascade deletion own the workload; PVC deletion is explicit and separate

Deleting each Argo CD Application with a foreground cascade removes its
Deployment, Service, Ingress, ConfigMaps (including the generated Gatus one),
and the `BitwardenSecret`. PVCs are **not** guaranteed cascade targets across
sync waves/finalizers, so PVC deletion is a deliberate, separately verified
step — and it is the step that destroys data, so it is never implicit.

Deleting `focus-timer-data` destroys the zvol (PV reclaim `Delete`): user
accounts, session history, encrypted Todoist tokens, push subscriptions.
Deleting `donetick-data` releases but does **not** destroy anything (PV reclaim
`Retain`): the 5 Gi zvol at `/donetick-data` on drone-03 survives as a
`Released` PV. If the user later wants that data gone, that is a separate
explicit action: `kubectl delete pv pvc-173c4f38-...` (or `zfs destroy` on
drone-03) after confirming no backup is wanted.

### Archive `deploy-focus-timer` with spec sync, before this change

`deploy-focus-timer` is superseded, not completed — its live-verification
tasks (3.4, 3.5) were never done and never will be. It is archived with
`openspec archive deploy-focus-timer --yes` (spec sync enabled) so the
`focus-timer` capability lands in `openspec/specs/` exactly as written. This
change's delta then removes those requirements on archive, leaving the main
spec without a `focus-timer` capability — the honest end state. Using
`--skip-specs` instead would strand the spec delta inside an archived change
and leave `openspec validate` unable to check this change's REMOVED delta; the
remove-browser change followed the same archive-first ordering.

The unchecked tasks in `deploy-focus-timer` are recorded as superseded by this
change in its archive commit message / tasks note; no attempt is made to
"finish" its verification tasks.

### Spec delta covers only `focus-timer`; donetick has no capability

Donetick never had an OpenSpec change or spec in this repo, so there is no
delta to write for it. Its retirement is fully expressed by the Git deletion,
live teardown, and task checklist. Inventing a donetick capability just to
remove it would fabricate a spec that never existed.

### Documentation scope

- `docs/secrets.md`: remove the donetick and focus-timer *rotation* rows (they describe credentials that will no longer exist); leave the 2026-12-03 rotation-log lines untouched as history.
- `docs/storage-placement.md`: remove the `donetick` row (and there is no focus-timer row to remove); add a brief note that the released `pvc-173c4f38-...` zvol on drone-03 holds the retired donetick database pending a separate deletion decision, mirroring the existing dormant-`browser-data` note.
- Historical migration/ACL documents keep their donetick references — they describe a past state that was true.

### Out-of-band cleanup is manual but enumerated

BSM deletion uses `bws secret delete <id>` for the 11 known IDs (from the two
`BitwardenSecret` manifests plus `docs/secrets.md`). Pocket ID clients are
deleted via the Pocket ID admin UI/API (`donetick`, `Focus Timer` /
`b8dc944d-5221-49f4-ada5-6399019f07a9`). The Todoist OAuth app is deleted in
the Todoist developer console. Each deletion is verified by absence
(`bws secret list` / Pocket ID client list / `curl` to the retired
endpoints failing). These steps cannot be expressed in Git and are written as
explicit checklist tasks, mirroring how `remove-browser` handled Aperture.

### Homer and Gatus

Both are plain YAML/config in Git and are handled by the GitOps step. No live
edits: Gatus reloads from the merged ConfigMapGenerator output; Homer serves
its config from the merged ConfigMap.

## Risks / Trade-offs

- **Permanent, irreversible data loss of `focus-timer-data`** → User explicitly chose to delete both PVCs; the spec delta's Migration notes state the loss. Mitigation: preflight task prints the PV reclaim policies and requires a typed confirmation before PVC deletion.
- **Deleting credentials before the apps are fully down would break nothing (nothing depends on them) but deleting them before Git lands would orphan a CrashLooping app briefly if self-heal recreated pods with missing secrets** → Order Git merge and Application deletion before credential cleanup.
- **Self-heal recreation between Git merge and Application deletion** → Argo CD may recreate Deployments from the cached revision until the Application is deleted; deleting the Application immediately after merge (before or right after sync) bounds this to seconds/minutes; the subsequent PVC/namespace deletion is idempotent.
- **Pocket ID client deleted while sessions exist** → Active browser sessions die with the app anyway; no other relying party uses these clients.
- **`deploy-focus-timer` archived with unchecked tasks** → recorded as superseded; `openspec archive --yes` accepts this with a warning, which is the intended outcome.
- **Docs drift** → the `docs/secrets.md` rows are removed in the same commit as the manifest removal, so rotation docs never reference dead credentials; the dormant-PV note keeps storage accounting honest.

## Migration Plan

1. **Merge Git changes**: delete both app directories, kustomization entries, Homer entries, doc rows; `just check-kustomize` green; Argo CD `apps` Application syncs.
2. **Tear down live state**: verify Application deletion, cascade-delete or delete resources for `donetick` and `focus-timer`; delete PVCs (after printing reclaim policies); delete namespaces; verify pods/ingresses/PVCs gone.
3. **Verify endpoints are dead**: `https://donetick.beaver-cloud.ts.net` and `https://focus-timer.beaver-cloud.ts.net` unreachable or not-found; Homer shows neither; Gatus no longer lists them.
4. **Delete external credentials**: BSM entries, Pocket ID clients, Todoist OAuth app; verify absence.
5. **Archive**: archive `deploy-focus-timer` (spec sync), then `openspec archive remove-focus-timer-and-donetick` applies this change's REMOVED delta.

Rollback: before step 4, rollback is `git revert` of the removal commit
(Argo recreates the apps; PVCs that were already deleted are **gone** — so
PVC deletion is the point of no return for focus-timer data, and for donetick
the PVC is gone but the data survives in the Released PV and could be
re-PVC'd from it if ever needed, since the zvol is untouched).
