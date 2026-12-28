## Context

Forgejo (`forgejo.beaver-cloud.ts.net`, Helm chart in `platform/forgejo`, KubeVirt
runner in `infrastructure/ci-runner`) has been the canonical forge and CI system
since 2026-11-27. State at time of writing:

- 7 repos under `kevindurb/`: `dotfiles` (mirrored to GitHub, in sync),
  `base` (GitHub stale, ~3 weeks behind), `networking` (GitHub stale by 3
  commits), `macro-tracker`, `todo`, `tsbrowser` (never on GitHub),
  `gh-mirror` (mirror tooling).
- No issues/PRs/releases worth migrating (30 PRs, 2 issues, 4 release notes —
  all dropped; git history is preserved).
- Cluster surface: Argo app `forgejo` (Helm), PVC `gitea-shared-storage`
  (10 Gi, zfs-local), two BitwardenSecrets (`forgejo-admin`, `forgejo-oidc`),
  gatus entry; Argo app `ci-runner` with the VM and `ci-runner-cloudinit`
  BitwardenSecret; pocket-id `forgejo` OIDC client; `kevindurb-forgejo-mirror`
  GitHub App; `.forgejo/` trees in six repos.
- Local state: chezmoi source remote points at forgejo-ssh; no other local
  clones reference forgejo.

## Goals / Non-Goals

**Goals:**

- GitHub is the only forge; every forgejo repo exists on GitHub with full
  ref/tag parity before forgejo is touched destructively.
- One-shot cutover: pushes and verification complete before any deletion;
  no quiet period afterwards.
- Forgejo, its runner VM, and their supporting secrets/identities are fully
  removed from the cluster, the repos, and external services.
- Repos keep only what earns its keep: plain CI, no factory workflows.

**Non-Goals:**

- Migrating issues, PRs, release notes, or Actions logs (accepted losses).
- Replacing the CI with anything beyond plain GitHub Actions.
- Touching image-building CI in `bootc`/`containers` (already on GitHub).
- Exporting or archiving the forgejo DB/PV (git parity is the safety net;
  zrepl already covers the PVC until deletion).

## Decisions

**1. Verify-then-delete, in one operation.** The destructive steps (PVC
deletion, repo deletion, app removal) run only after `git ls-remote` parity is
confirmed for every migrated repo on both sides. "One-shot" means no idle
waiting period — not skipping the parity check, which costs seconds.

**2. GitHub is canonical; no reverse mirror, ever.** `dotfiles` reverts to its
pre-forgejo posture: push directly, CI via `.github/workflows`. The
`gh-mirror` repo and the `kevindurb-forgejo-mirror` GitHub App are deleted,
not archived — they have no post-migration purpose.

**3. `base` is fast-forwarded then archived, not deleted.** It was the
factory template; dropping the factory removes its purpose, but its history is
worth keeping. GitHub `main` goes from `bb411cd` to forgejo's `main`
(fast-forward), then the repo is archived read-only.

**4. `macro-tracker`, `todo`, `tsbrowser` become private GitHub repos.**
They were never public; matching that posture beats matching Kevin's default
public default. All branches and tags are pushed; PR refs are not
(`refs/pull/*` are not pushable and lose their review context anyway).

**5. CI is plain GitHub Actions on `ubuntu-latest`.** The OpenSpec factory
workflows are dropped, not ported. `dotfiles` gets chezmoi-dry-run +
shellcheck (its historical gate); the others get minimal build/test or no CI
if no meaningful gate exists. No self-hosted runner is recreated — the runner
VM's only tenant was forgejo.

**6. Teardown happens via Argo + explicit deletes.** prune is off, so removing
the `platform/kustomization.yml` and `infrastructure/kustomization.yml`
entries only stops reconciliation; the forgejo Deployment, PVC, the `ci-runner`
VM, and the Argo Applications themselves are deleted explicitly.
Verification (gatus gone, namespace empty, no `tag:ci` device) closes the loop.

**7. Specs are deleted, not archived.** The forgejo/forgejo-runner/github-mirror
specs describe a system that no longer exists; the archive of this change
records their removal. The tsgit-era archive remains as historical record.

**8. Target account is `kevindurb`, not the currently-active `kevindurbpp`.**
The authenticated gh CLI defaults to `kevindurbpp`; all repos stay under
`kevindurb` (where they live today). Migration steps that create repos or
push use `gh auth switch --user kevindurb` (or SSH-as-`kevindurb`), not the
default active account.

## Risks / Trade-offs

- [Last forgejo-side commit missed by the mirror or by a stale clone] →
  parity check compares `git ls-remote` output for all branches and tags on
  every repo before any deletion; abort on mismatch.
- [Force-push needed to make GitHub match forgejo for `dotfiles`] → not
  expected (mirror already force-pushes in that direction); if needed, do a
  fast-forward only, and treat any divergence as a stop condition.
- [Something still points at forgejo after teardown] (docs, bookmarks,
  chezmoi on another machine, another laptop) → grep this repo and `~` for
  `forgejo` / `ci-runner` before the final deletes; the user confirms no
  other machines push to forgejo.
- [`tag:ci` still grants/uses exist in `infra` tailnet policy] → check
  `infra` before and after; remove grants only if nothing else uses them.
- [Private GitHub repos get Actions minutes/limits] → negligible for this
  workload; and unlike forgejo there is no quota to babysit.
- [Deleting the PVC loses the only copies of issues/PRs] → accepted
  explicitly; `forgejo dump` backup intentionally skipped (user opted for
  git-history-only).

## Migration Plan

Phase A — export (no deletions):
1. Push `macro-tracker`, `todo`, `tsbrowser` (all heads/tags) to newly
   created private GitHub repos; push `networking` main; fast-forward `base`
   to forgejo main and archive it on GitHub; confirm `dotfiles` parity.
2. `git ls-remote` parity check for every repo, both sides.
3. Merge teardown PR in this repo (kustomize removals, docs/specs removal,
   gatus, secrets.md) — merging does not delete anything by itself.

Phase B — cutover (same session, after merge + Argo sync):
4. Point chezmoi `origin` at `github.com/kevindurb/dotfiles`; smoke-test
   `chezmoi update`.
5. Replace `.forgejo/workflows` with `.github/workflows` in `dotfiles`;
   push; confirm green.
6. Delete Argo Applications `forgejo` and `ci-runner`; delete the VM if it
   lingers; delete PVCs; delete BSM entries (`forgejo-admin`, `forgejo-oidc`,
   `ci-runner-cloudinit`); remove pocket-id `forgejo` client.
7. Uninstall the `kevindurb-forgejo-mirror` GitHub App; delete the `gh-mirror`
   repo on forgejo; delete forgejo repos in dependency order (or the whole
   instance/PVC at once).
8. `infra`: drop `tag:ci` grants if unused; delete the tailnet device if
   still registered (ephemeral, should be gone with the VM).
9. Final sweep: repo-wide grep for `forgejo` / `ci-runner` outside
   `openspec/changes/archive/`; expect zero live references.

Rollback: before Phase B step 6, rollback is "stop, nothing is deleted yet".
After PVC/app deletion, recovery is point-in-time ZFS restore of the PVC
snapshot — possible but disruptive; the parity gate in Phase A is the real
safety net.

## Open Questions

- Does `kevindurb/infra` policy reference `tag:ci` for anything besides the
  runner and GitHub-hosted parity? (task: inspect; remove only if sole user
  was the runner.)
- Should the `ghcr.io/kevindurb/ci-runner{,-disk}` images be deleted from
  GHCR, or left as inert artifacts? (Proposal defaults to leaving them; cheap
  to delete, zero cost to keep.)
