# Design

## Context

Once `add-forgejo-runner` is merged and all migrated repos are green on forgejo,
the tsgit + Tekton stack has no remaining users. Its pieces live in:

- git: `apps/tsgit/`, `infrastructure/tekton/`, `infrastructure/tsgit-ci/`,
  `infrastructure/kustomization.yml`, `clusters/borg` references via parents,
  `docs/tsgit-ci.md`, `infrastructure/kustomization.yml`, the MetallB
  reservation comment, `argocd/resources/config.patch.yml`,
  `infrastructure/tailscale/resources.yml`, `infrastructure/coredns/coredns-custom.yml`,
  plus `openspec/specs/tsgit/` and archived change artifacts.
- cluster: Argo Applications `tsgit`, `tekton`, `tsgit-ci`; Helm release
  `tekton` (CRDs `pipelines.tekton.dev`, `triggers.tekton.dev`); namespaces
  `tsgit`, `tekton-pipelines`; PVCs `tsgit-repos`, `tsgit-state`.
- tailnet policy (Tailscale admin console; the `kevindurb/infra` repo is
  retired): `tag:tekton`, `tag:tekton-hooks`, `tag:tsgit` in `tagOwners`;
  grants `tag:tekton → tag:tsgit cap/repo`, `cap/hooks` on `tag:tsgit`, and the
  runner's `tag:ci → tag:tsgit cap/repo`; any auto-approver entries for `tsgit`.

## Goals / Non-Goals

**Goals:** zero dangling resources, zero references, spec no longer describes a
dead system; the in-flight `add-tsgit-ci` change is closed out honestly.

**Non-Goals:** migrating any additional data; changing forgejo; touching any
tailnet policy beyond the listed grant removals (that is a hand edit in the
Tailscale admin console, tracked here as a checklist item).

## Decisions

### 1. Gate on proof, then delete in dependency order
Order: (1) confirm the mirror is green and forgejo has tsgit's `dotfiles`
history; (2) remove Argo Applications and git manifests (stop GitOps from
recreating); (3) `kubectl delete` namespaces/PVCs/CRDs — PVCs **after**
`tsgit-repos` has served as migration source only while still needed (it will be
unmounted; the bare repos' canonical home after migration is forgejo, so
deleting is correct) — plus the `prune: false` tailscale CRs (decision 6);
(4) the tailnet policy edit in the Tailscale admin console, only once the
`tag:tekton` devices are gone;
(5) spec removal + archive `add-tsgit-ci --skip-specs`; (6) doc sweep.
Rationale: Argo `prune: false` means git deletion alone leaves orphans — the
manual deletes are explicit, reviewable tasks, not an accident waiting to be
discovered later.

### 2. CRD deletion is a separate, explicit step
`tekton.dev` Pipelines/Triggers CRDs are cluster-scoped; deleting them
cascades deletion of all Tekton CRs (PipelineRuns etc.), which is desired.
They are not owned by any Helm uninstall (we vendored manifests, not a chart
for Triggers). Do it deliberately with `kubectl delete -f` on the vendored file
so exactly the same set goes that was installed.

### 3. `add-tsgit-ci` is archived, not completed
It reached 22/23 tasks with the final report outstanding. Archiving records
the true end state (superseded by forgejo CI) rather than pretending it was
"finished". It must be archived with `--skip-specs` (decision 7), with a note.
The one remaining task (post-merge verification report) is moot once tsgit is
gone.

### 4. `specs/tsgit/` is removed, not marked deprecated
The capability is gone; a "deprecated" spec would misdescribe the cluster. The
delta in this change carries REMOVED with Reason/Migration per requirement.

### 5. GitHub mirror stays
Push mirrors (configured in `add-forgejo-runner`) are the public read path; they
are deliberately untouched here. This change does not touch DNS, GitHub, or
GHCR.

### 6. `prune: false` makes the tailscale CRs an explicit deletion, not a sync
The `tailscale` Application is `prune: false`, so removing the `tsgit-egress`
ProxyGroup and the `tsgit` ExternalName Service from git leaves both running.
They are deleted by hand in section 3, before the policy edit: the ProxyGroup
holds two tailnet devices tagged `tag:tekton`, and removing that tag from
`tagOwners` while the devices exist turns a clean teardown into a failing
reconcile loop. The operator's derived Services (`ts-tsgit-…`, `ts-tekton-hooks-…`)
carry no ownerReferences, so they get an explicit sweep too rather than being
assumed collected.

### 7. `add-tsgit-ci` is archived with `--skip-specs`
Its delta creates a **new** capability `tsgit-ci` (8 ADDED requirements about
polling Tekton builds), not a change to `tsgit`. A plain archive would publish
`openspec/specs/tsgit-ci/spec.md` describing the stack being deleted, and this
change's delta only removes `tsgit` — so the dead spec would outlive the
cleanup and reintroduce the exact confusion the proposal set out to remove.
`--skip-specs` records the change as superseded without syncing it. The one
open task (7.3, the handoff report) is moot; the archive commit message says so.

## Risks / Trade-offs

- [Deleting `tsgit-repos` PVC loses the only copy of repos that were never
  migrated (the `ci` repo)] → Verified 2026-12-02: `ci.git` is a single commit
  of 232K ("add README", 2026-11-08) and the owner confirmed it was an
  experiment — no migration, discard is intended. The checklist asserts forgejo
  `dotfiles` *contains* tsgit's tip by ancestry (it has moved ahead, so the SHAs
  differ) before PVC removal.
- [Orphaned Argo Application confusion] → `kubectl get applications -A | grep -E 'tsgit|tekton'`
  must return empty as a final gate; same for namespaces.
- [Removing grants breaks something nobody remembered] → the removed grants
  (`cap/repo`, `cap/hooks`, `cap/funnel`) have exactly one live consumer each
  (tekton egress, tsgit webhook, funnel), all deleted in this change. Caveat:
  `cap/repo`/`tag:tsgit:443` also had the runner VM (`tag:ci`) as a consumer,
  granted for the one-time migration; it has been dead since the runner began
  cloning from forgejo, so the count is two, both dead — the edit confirms no
  third.
- [Docs drift] → `docs/tsgit-ci.md` deleted; `docs/forgejo.md` (from the
  add-forgejo-runner work) becomes the only reference.

## Migration Plan

Order: mirror green (proves the successor works) → spec delta merge → verify
(grep) → decommission cluster objects incl. the `prune: false` tailscale CRs →
policy edit in the admin console → archive `add-tsgit-ci --skip-specs` → final sweep. Rollback: none
needed at this stage — everything deleted here is already unused; restoration
would mean reverting this change's git commits and re-applying (kept possible by
git history).

## Open Questions

- Whether to keep the `.git` history of `docs/tsgit-ci.md` referenced from
  forgejo docs (a link to the archived spec maybe). Cosmetic; decide at edit time.
