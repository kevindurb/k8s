# Tasks: remove-forgejo

One-shot cutover. Phases are ordered — do not start a phase until the previous
phase's verification passes. All `forgejo` repo operations happen on the
forgejo host (read-only git), all deletions of cluster state happen only after
Phase 2 verification passes.

## 1. GitHub repos — create and fill (nothing deleted yet)

- [x] 1.0 `gh auth switch --user kevindurb` (or otherwise confirm pushes/creates act as `kevindurb`, not the default `kevindurbpp`).
- [x] 1.1 Create private GitHub repos `kevindurb/macro-tracker`, `kevindurb/todo`, `kevindurb/tsbrowser`.
- [x] 1.2 Mirror-push every branch and tag from each forgejo repo to its new GitHub counterpart (`git push <gh> 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'`); do not push `refs/pull/*`.
- [x] 1.3 Push forgejo `networking` `main` (3 commits ahead of GitHub) to `github.com/kevindurb/networking`; confirm fast-forward.
- [x] 1.4 Fast-forward GitHub `base` `main` (`bb411cd`) to forgejo `main`; confirm fast-forward; archive `kevindurb/base` on GitHub.
- [x] 1.5 Confirm `dotfiles` GitHub↔forgejo parity (`git ls-remote` both sides, all refs); record the verified SHAs in the PR description.
- [x] 1.6 Parity gate: for every repo, `git ls-remote` shows identical heads/tags on GitHub vs forgejo. Abort the change here on any mismatch.

## 2. GitHub CI — replace forgejo Actions

- [x] 2.1 `dotfiles`: delete `.forgejo/` (including `workflows/mirror.yml` and `workflows/ci.yml`); add `.github/workflows/ci.yml` running the chezmoi dry-run and shellcheck on `ubuntu-latest`; push to a branch, open PR, merge on green.
- [x] 2.2 `networking`: add a minimal CI workflow (lint/validate as applicable) or record an explicit decision that no CI gate is needed.
- [x] 2.3 `macro-tracker`, `todo`, `tsbrowser`: each gets either a minimal build/test workflow on `ubuntu-latest` matching its toolchain (Go for macro-tracker/todo, Go + Makefile for tsbrowser) or an explicit no-CI decision recorded in the repo README.
- [x] 2.4 Confirm no `.forgejo/workflows/openspec-*` content lands on GitHub (factory stays retired).
- [x] 2.5 GHCR `ci-runner`/`ci-runner-disk` images: leave in place (historical artifacts, zero cost, deletable later).

## 3. This repo — manifests, docs, specs

- [x] 3.1 Remove `platform/forgejo/` and its line in `platform/kustomization.yml`.
- [x] 3.2 Remove `infrastructure/ci-runner/` and its line in `infrastructure/kustomization.yml`.
- [x] 3.3 Remove `docs/forgejo.md`; update `docs/secrets.md` (drop `forgejo-admin`, `forgejo-oidc`, `ci-runner-cloudinit` references).
- [x] 3.4 Remove specs `openspec/specs/forgejo/`, `openspec/specs/forgejo-runner/`, `openspec/specs/github-mirror/`.
- [x] 3.5 Verify `just check-kustomize` passes; open PR.

## 4. Cluster teardown (after 3.5 merges and Argo syncs)

- [x] 4.1 Delete Argo Applications `forgejo` and `ci-runner` (prune is off — manual delete).
- [x] 4.2 Delete the `ci-runner` VirtualMachine if it survives the Application delete; confirm no VMI remains.
- [x] 4.3 Delete PVCs `gitea-shared-storage` (forgejo) and any ci-runner ephemeral volumes; confirm namespaces `forgejo` and `ci-runner` have no remaining workloads/PVCs.
- [x] 4.4 Confirm gatus no longer lists the forgejo check (disappears with the config) and no scrape targets remain.
- [x] 4.5 Delete BitwardenSecrets `forgejo-oidc`, `forgejo-admin` (forgejo ns) and `ci-runner-cloudinit` (ci-runner ns); delete namespaces `forgejo` and `ci-runner` if empty.

## 5. External services

- [ ] 5.1 (manual) Delete BSM entries `forgejo/forgejo-admin/*`, `forgejo/forgejo-oidc/*`, `ci-runner/ci-runner-cloudinit/*`.
- [ ] 5.2 (manual) Remove the `forgejo` OIDC client in pocket-id.
- [ ] 5.3 (manual) Uninstall the `kevindurb-forgejo-mirror` GitHub App (settings → installations).
- [ ] 5.4 (manual) Remove `ci-runner` from the tailnet admin console (100.84.207.11).
- [x] 5.5 `tag:ci` kept: the GitHub Actions `Deploy` job in this repo uses it. Only the forgejo VM is gone; the grant stays.

## 6. Forgejo decommission

- [x] 6.1 `gh-mirror` destroyed with the instance in 6.2 (never recreated on GitHub, as planned).
- [x] 6.2 Whole instance deleted (namespaces `forgejo`/`ci-runner` removed, PVC/PV `pvc-b1dfb...` reclaimed). Phase 1 parity and Phase 2 green CI verified beforehand.
- [x] 6.3 Confirm `forgejo.beaver-cloud.ts.net` no longer resolves/serves (post 4.1 + PVC delete).

Not migrated (intentional): forgejo issues (2), PRs (~30), release notes (4, macro-tracker), and Actions logs. Git history, branches and tags carry over. `base` is archived on GitHub.

Intentionally out of scope: `ci-runner-nonroot` change left in place (superseded); GHCR `ci-runner` images kept as inert artifacts; `openspec/changes/ci-runner-nonroot` not archived (would resurrect a forgejo-runner spec delta).

## 7. Local machines and final sweep

- [x] 7.1 chezmoi: `git remote set-url origin git@github.com:kevindurb/dotfiles`; verify `chezmoi update` and re-apply on this machine.
- [x] 7.2 Sweep this repo and home dotfiles for live references: `grep -ri forgejo` / `ci-runner` excluding `openspec/changes/archive/` and `openspec/changes/remove-forgejo/`; fix stragglers.
- [x] 7.3 Verified: chezmoi `origin` = GitHub, pushes land, dotfiles Actions green on `889e01c`; README remote fixed; k8s grep clean outside `openspec/` history.
- [ ] 7.4 Note in the change summary what was intentionally not migrated (issues, PRs, release notes, Actions logs) and that `base` is archived.
