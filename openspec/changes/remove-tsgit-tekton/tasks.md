# Tasks

Depends on: `add-forgejo-runner` merged and proven (`dotfiles` CI green on the
forgejo runner, GitHub mirror healthy — see 1.4). Do not start until then.

## 1. Preflight

- [ ] 1.1 Confirm `add-forgejo-runner` is complete: `dotfiles` CI green on the forgejo runner, push-mirror to GitHub verified. The image-building repos (`bootc`, `containers`, `box`, `ts-forge`) were deliberately **not** migrated (amd64-only runner vs multi-arch builds, owner decision 2026-11-27) and stay on GitHub Actions — they are not a blocker; see `docs/forgejo.md`
- [ ] 1.2 Prove forgejo `dotfiles` contains tsgit's history. The tips will **not** match — forgejo has moved ahead — so assert ancestry, not equality: in the forgejo pod, `git -C /data/git/gitea-repositories/kevindurb/dotfiles.git merge-base --is-ancestor <tsgit-tip> <forgejo-main>` must exit 0 (checked 2026-12-02: tsgit `be37d6c` is an ancestor of forgejo `b9f83b4`); abort if not
- [ ] 1.3 Inventory soon-to-be-deleted objects: `kubectl get ns | grep -E 'tekton|tsgit'`, `kubectl get applications -n argocd | grep -E 'tekton|tsgit'`, `kubectl get pipelineruns -n tekton-pipelines` (informational), `kubectl get pvc -n tsgit`
- [ ] 1.4 Make the mirror actually green first: the hourly `mirror` workflow has been red since 2026-11-27 (134 consecutive failures) because GitHub carries a branch forgejo does not — `ci/verify-tailnet-runner` — and the verify step demands exact ref equality while the action never deletes refs. Delete the GitHub-only branch (`gh api -X DELETE repos/kevindurb/dotfiles/git/refs/heads/ci/verify-tailnet-runner`) and confirm the next scheduled run succeeds. 1.1's "mirror verified" is not true until then

## 2. GitOps removal (this repo)

- [ ] 2.1 Remove `apps/tsgit/` and its entry in `apps/kustomization.yml`
- [ ] 2.2 Remove `infrastructure/tekton/` and `infrastructure/tsgit-ci/` and their entries in `infrastructure/kustomization.yml`
- [ ] 2.3 Remove the Tekton exclusions from `infrastructure/argocd/resources/config.patch.yml` (the `tekton.dev` group block)
- [ ] 2.4 Remove the `tsgit-egress` ProxyGroup and `tsgit` ExternalName Service from `infrastructure/tailscale/resources.yml` (keep the others), and remove the now-dangling `Service`/`tsgit` entry from `ignoreDifferences` in `infrastructure/tailscale/app.yml`. This Application is `prune: false`, so git removal alone leaves both objects live in the cluster — 3.6 deletes them explicitly
- [ ] 2.5 Remove the `tsgit` entry from the CoreDNS rewrite in `infrastructure/coredns/coredns-custom.yml` (restore `^(idp|ai)\.beaver-cloud\.ts\.net\.?$`)
- [ ] 2.6 Remove the `192.168.42.222/32 # forgejo ssh` MetalLB reservation in `infrastructure/metallb/address-pool.yml`
- [ ] 2.7 `just check-kustomize` passes; commit; push

## 3. Cluster deletion (out-of-band, one-way)

- [ ] 3.1 Delete Argo CD Applications: `kubectl -n argocd delete application tsgit tekton tsgit-ci`
- [ ] 3.2 Delete the vendored Tekton CRDs exactly as installed: `kubectl delete -f infrastructure/tekton/triggers-release.yaml -f infrastructure/tekton/triggers-interceptors.yaml` (before deleting the directory from git, or from the commit) and the Tekton Pipelines CRDs (`kubectl get crd | grep -E 'tekton\.dev|triggers\.tekton\.dev'`); accept CR deletion cascades PipelineRuns
- [ ] 3.3 Delete namespaces: `kubectl delete ns tsgit tekton-pipelines`
- [ ] 3.4 Delete any remaining cluster-scoped Tekton RBAC/webhooks: `kubectl get clusterrole,clusterrolebinding,mutatingwebhookconfiguration,validatingwebhookconfiguration -A | grep -iE 'tekton|pipeline'` — delete leftovers
- [ ] 3.5 Delete PVCs in `tsgit` ns if they survived (they don't — namespace deletion covers them); confirm `kubectl get pvc -A | grep -E 'tsgit|tekton'` is empty
- [ ] 3.6 Delete the live tailscale objects that `prune: false` leaves behind: `kubectl -n tailscale delete proxygroup tsgit-egress` and `kubectl -n tailscale delete service tsgit`. Deleting the ProxyGroup retires its two `tag:tekton` devices, so this must happen **before** the policy PR in section 4
- [ ] 3.7 Sweep operator-created leftovers: the Tailscale operator's derived Services (`ts-tsgit-t6jtg`, `ts-tekton-hooks-j9tls`) carry no ownerReferences, so parent/namespace deletion may not collect them — `kubectl -n tailscale get svc | grep -E 'ts-tsgit|ts-tekton-hooks'` and delete any that survive
- [ ] 3.8 Verify nothing references the removed objects: `kubectl get svc,ep -A | grep -i tsgit` empty, `kubectl get proxygroup -A | grep tsgit` empty, `kubectl get ingress -A | grep -iE 'tekton|tsgit'` empty
- [ ] 3.9 Delete stray pipeline images/caches if any on nodes (skip — cosmetic)

## 4. kevindurb/infra PR (separate repo)

Start only after 3.6: the ProxyGroup's `tag:tekton` devices must be gone from the tailnet before the tag leaves `tagOwners`, or the PR removes the tag under a live device.

- [ ] 4.1 Branch + PR removing from `tailnet/policy.hujson`: `tag:tekton`, `tag:tekton-hooks`, `tag:tsgit` from `tagOwners`; `cap/repo` (tekton→tsgit), `cap/hooks` and `cap/funnel` on `tag:tsgit`; any `autoApprovers.services` entries for the above; keep the PR's `terraform plan` output clean (only removals). Note: `cap/repo`/`tag:tsgit:443` was also granted to the runner VM (`tag:ci`) for the one-time migration, so it has two consumers, not one — both are dead once tsgit is gone; confirm no third consumer survives
- [ ] 4.2 After merge and CI apply: from a throwaway pod, confirm `git ls-remote https://tsgit.beaver-cloud.ts.net` fails (no route/no grant) and the forgejo path works

## 5. Docs and specs

- [ ] 5.1 Delete `docs/tsgit-ci.md`; grep the repo for `tsgit|tekton` and fix the known stragglers:
  - `docs/forgejo.md` — the "still serves anything not migrated" note (lines 8-9), the `tag:tsgit:443`/`cap/repo` grant line (~104), "Tekton `ci/pipeline.yaml` is kept for reference until `remove-tsgit-tekton` lands" (~237), and the "`kevindurb/ci` stays on tsgit for now … revisit when `remove-tsgit-tekton` lands" paragraph (~243-245): the revisit is now, and the answer is the repo is discarded with the PVC (owner decision 2026-12-02, it was a one-commit experiment)
  - `docs/storage-placement.md:318` — drop the `tsgit ×2` contribution from the table row
  - `infrastructure/grafana/kustomization.yml:6` and `deployment.yml:20` — two comments citing `apps/tsgit` as the reference app pattern; repoint at a surviving app or drop the comparison
  - `infrastructure/tailscale/app.yml` — handled in 2.4; re-grep to confirm
- [ ] 5.2 The `tsgit` spec delta in this change removes the capability entirely — archived with this change's archive
- [ ] 5.3 `openspec archive add-tsgit-ci --skip-specs -y` with a note "superseded by add-forgejo-runner + remove-tsgit-tekton"; close the 1 outstanding task as moot in the archive commit message. **`--skip-specs` is load-bearing**: that change's delta is a NEW capability `tsgit-ci` (8 ADDED requirements about polling Tekton builds), so a plain archive would write `openspec/specs/tsgit-ci/spec.md` — a live spec for exactly the machinery this change deletes, and nothing here would remove it
- [ ] 5.4 Verify final state: `kubectl get applications -n argocd | grep -E 'tsgit|tekton'` empty; `openspec list` shows no add-tsgit-ci; `openspec list --specs` shows neither `tsgit` nor `tsgit-ci`

## 6. Final sweep

- [ ] 6.1 `grep -riE 'tsgit|tekton' --exclude-dir=.git .` returns only: archived change dirs under `openspec/changes/archive/`, this change's files, and intentional historical mentions (design docs). `openspec/specs/` must be clean of both `tsgit` and `tsgit-ci`
- [ ] 6.2 `just check-kustomize` green; `kustomize build` every touched tree; pre-commit passes
- [ ] 6.3 Confirm forgejo + runner still healthy after the tailnet policy change (5.4 smoke test repeated post-policy-merge)

## Workflow follow-up

- Archive this change once merged.
