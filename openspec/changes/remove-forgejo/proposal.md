# Proposal: remove-forgejo

## Why

Forgejo was stood up (2026-11-27) as the canonical forge and CI system after
tsgit was retired, but it never paid for the operational surface it adds: a
dedicated VM runner, a separate auth path (pocket-id OIDC + break-glass
admin), a bootstrap-time secret chain, and a forge whose Actions
implementation is a constant source of papercuts (no cross-repo reusable
workflows, no GHCR pushes from App tokens, string-typed booleans, unsupported
`workflow_call` secrets). GitHub already hosts the rest of the work and
serves it fine. The goal is one forge: GitHub. Forgejo, its runner, and
everything only they exist for are decommissioned in one shot.

## What Changes

**BREAKING**: the forgejo instance at `forgejo.beaver-cloud.ts.net` is
decommissioned. All forgejo-hosted repositories move to GitHub; forgejo's
issues, PRs, release notes, and Actions logs are not migrated (git history,
tags and branches are).

Repo dispositions:

- `dotfiles`: `github.com/kevindurb/dotfiles` (already the mirror target, in
  sync) becomes canonical. `.forgejo/workflows/` is replaced by an equivalent
  GitHub Actions workflow; the mirror workflow is deleted.
- `base`: GitHub repo fast-forwarded to forgejo `main`, then **archived** on
  GitHub (the OpenSpec-factory role is dropped; base is kept as read-only
  history).
- `networking`: forgejo `main` (3 commits ahead) pushed to GitHub; plain CI
  added (GitHub has none today).
- `macro-tracker`, `todo`, `tsbrowser`: created as **private** GitHub repos;
  all branches and tags pushed. Plain CI only.
- `gh-mirror`: deleted on forgejo, never recreated on GitHub — its only
  purpose was the forgejo→GitHub mirror.
- The OpenSpec `openspec-*` factory workflows are **dropped**, not ported.
  Repositories get plain build/test/lint CI on GitHub-hosted runners.
- `kevindurb-forgejo-mirror` GitHub App: uninstalled/deleted.
- New GitHub repos are private; existing public repos keep their visibility.

Cluster/this-repo:

- Remove `platform/forgejo` (Argo app, PVC, BitwardenSecrets, gatus entry)
  and `infrastructure/ci-runner` (KubeVirt VM, Argo app); the runner VM and
  its ephemeral disk go away with them. prune is off, so the Argo
  Applications and the PVC are deleted manually after verification.
- Remove the `forgejo`, `forgejo-runner`, and `github-mirror` specs.
- `docs/forgejo.md` deleted; `docs/secrets.md` updated (drop the
  forgejo-admin / forgejo-oidc / ci-runner-cloudinit entries).
- BSM entries `forgejo-admin`, `forgejo-oidc`, `ci-runner-cloudinit` deleted;
  the pocket-id `forgejo` OIDC client is removed.
- `infra` repo: check whether `tag:ci` still has any grant/user other than
  the retired runner before removing it from the tailnet policy.
- Local machine: chezmoi `origin` switches back to
  `git@github.com:kevindurb/dotfiles`.

Cutover is one-shot (no quiet period): pushes and verification happen first,
then teardown, in the same operation.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `forgejo`: all requirements removed (capability retired)
- `forgejo-runner`: all requirements removed (capability retired)
- `github-mirror`: all requirements removed (capability retired)

## Impact

- **This repo**: `platform/forgejo/`, `infrastructure/ci-runner/`,
  `platform/kustomization.yml`, `infrastructure/kustomization.yml`,
  `docs/forgejo.md`, `docs/secrets.md`, three specs, kustomization/gatus
  wiring. No application code.
- **GitHub**: new private repos `macro-tracker`, `todo`, `tsbrowser`;
  `base` fast-forwarded + archived; `networking` and `dotfiles` updated in
  place; mirror GitHub App deleted; CI workflows added/removed.
- **Other local clones / machines**: chezmoi source remote; any clone still
  pointing at forgejo breaks at teardown.
- **Cluster**: forgejo Deployment/PVC deleted; `ci-runner` VM deleted; gatus
  check disappears with the app.
- **External**: pocket-id OIDC client removed; BSM entries deleted;
  ghcr.io `kevindurb/ci-runner{,-disk}` images orphaned (optional cleanup);
  `kevindurb/infra` tailnet policy may need a `tag:ci` edit.
- **Data intentionally not migrated**: issues, PRs, review discussion,
  macro-tracker release notes (tags are kept), Actions logs.
