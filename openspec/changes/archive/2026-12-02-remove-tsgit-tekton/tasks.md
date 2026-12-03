# Tasks

Depends on: `add-forgejo-runner` merged and proven (`dotfiles` CI green on the
forgejo runner, GitHub mirror healthy — see 1.4). Do not start until then.

## 1. Preflight

- [x] 1.1 Confirm `add-forgejo-runner` is complete: `dotfiles` CI green on the forgejo runner, push-mirror to GitHub verified. The image-building repos (`bootc`, `containers`, `box`, `ts-forge`) were deliberately **not** migrated (amd64-only runner vs multi-arch builds, owner decision 2026-11-27) and stay on GitHub Actions — they are not a blocker; see `docs/forgejo.md`
- [x] 1.2 Prove forgejo `dotfiles` contains tsgit's history. The tips will **not** match — forgejo has moved ahead — so assert ancestry, not equality: in the forgejo pod, `git -C /data/git/gitea-repositories/kevindurb/dotfiles.git merge-base --is-ancestor <tsgit-tip> <forgejo-main>` must exit 0 (checked 2026-12-02: tsgit `be37d6c` is an ancestor of forgejo `b9f83b4`); abort if not
- [x] 1.3 Inventory soon-to-be-deleted objects: `kubectl get ns | grep -E 'tekton|tsgit'`, `kubectl get applications -n argocd | grep -E 'tekton|tsgit'`, `kubectl get pipelineruns -n tekton-pipelines` (informational), `kubectl get pvc -n tsgit`
- [x] 1.4 Make the mirror actually green first: the hourly `mirror` workflow has been red since 2026-11-27 (134 consecutive failures) because GitHub carries a branch forgejo does not — `ci/verify-tailnet-runner` — and the verify step demands exact ref equality while the action never deletes refs. Delete the GitHub-only branch (`gh api -X DELETE repos/kevindurb/dotfiles/git/refs/heads/ci/verify-tailnet-runner`) and confirm the next scheduled run succeeds. 1.1's "mirror verified" is not true until then

## 2. GitOps removal (this repo)

- [x] 2.1 Remove `apps/tsgit/` and its entry in `apps/kustomization.yml`
- [x] 2.2 Remove `infrastructure/tekton/` and `infrastructure/tsgit-ci/` and their entries in `infrastructure/kustomization.yml`
- [x] 2.3 Remove the Tekton exclusions from `infrastructure/argocd/resources/config.patch.yml` (the `tekton.dev` group block)
- [x] 2.4 Remove the `tsgit-egress` ProxyGroup and `tsgit` ExternalName Service from `infrastructure/tailscale/resources.yml` (keep the others), and remove the now-dangling `Service`/`tsgit` entry from `ignoreDifferences` in `infrastructure/tailscale/app.yml`. This Application is `prune: false`, so git removal alone leaves both objects live in the cluster — 3.6 deletes them explicitly
- [x] 2.5 Remove the `tsgit` entry from the CoreDNS rewrite in `infrastructure/coredns/coredns-custom.yml` (restore `^(idp|ai)\.beaver-cloud\.ts\.net\.?$`)
- [x] 2.6 Remove the `192.168.42.222/32 # forgejo ssh` MetalLB reservation in `infrastructure/metallb/address-pool.yml`
- [x] 2.7 `just check-kustomize` passes; commit; push

## 3. Cluster deletion (out-of-band, one-way)

- [x] 3.1 Delete Argo CD Applications: `kubectl -n argocd delete application tsgit tekton tsgit-ci`
- [x] 3.2 Delete the vendored Tekton CRDs exactly as installed: `kubectl delete -f infrastructure/tekton/triggers-release.yaml -f infrastructure/tekton/triggers-interceptors.yaml` (before deleting the directory from git, or from the commit) and the Tekton Pipelines CRDs (`kubectl get crd | grep -E 'tekton\.dev|triggers\.tekton\.dev'`); accept CR deletion cascades PipelineRuns
- [x] 3.3 Delete namespaces: `kubectl delete ns tsgit tekton-pipelines`
- [x] 3.4 Delete any remaining cluster-scoped Tekton RBAC/webhooks: `kubectl get clusterrole,clusterrolebinding,mutatingwebhookconfiguration,validatingwebhookconfiguration -A | grep -iE 'tekton|pipeline'` — delete leftovers
- [x] 3.5 Delete PVCs in `tsgit` ns if they survived (they don't — namespace deletion covers them); confirm `kubectl get pvc -A | grep -E 'tsgit|tekton'` is empty
- [x] 3.6 Delete the live tailscale objects that `prune: false` leaves behind: `kubectl -n tailscale delete proxygroup tsgit-egress` and `kubectl -n tailscale delete service tsgit`. Deleting the ProxyGroup retires its two `tag:tekton` devices, so this must happen **before** the policy PR in section 4
- [x] 3.7 Sweep operator-created leftovers: the Tailscale operator's derived Services (`ts-tsgit-t6jtg`, `ts-tekton-hooks-j9tls`) carry no ownerReferences, so parent/namespace deletion may not collect them — `kubectl -n tailscale get svc | grep -E 'ts-tsgit|ts-tekton-hooks'` and delete any that survive
- [x] 3.8 Verify nothing references the removed objects: `kubectl get svc,ep -A | grep -i tsgit` empty, `kubectl get proxygroup -A | grep tsgit` empty, `kubectl get ingress -A | grep -iE 'tekton|tsgit'` empty
- [x] 3.9 Delete stray pipeline images/caches if any on nodes (skip — cosmetic)

## 4. Tailnet policy (Tailscale admin console)

The `kevindurb/infra` repo is retired; the policy is edited in the Tailscale
admin console (ACL editor) and applies on save, so there is no PR or
`terraform plan` to gate it — the checks below are the gate. Start only after
3.6: the ProxyGroup's `tag:tekton` devices must be gone from the tailnet before
the tag leaves `tagOwners`, or the tag is removed under a live device.

- [x] 4.1 In the ACL editor, remove: `tag:tekton`, `tag:tekton-hooks` and `tag:tsgit` from `tagOwners`; the `tag:tekton → tag:tsgit` tcp:443 grant carrying app `cap/repo` (read); the `tag:tsgit → tag:tekton-hooks` tcp:443 grant carrying `cap/hooks`; the funnel grant on `tag:tsgit`; the runner's migration grant `tag:ci → tag:tsgit` tcp:443 `cap/repo`; and any auto-approver entry for a `tsgit` service. `cap/repo` had two consumers (Tekton egress and the ci runner), both now gone — confirm no third remains before saving
- [x] 4.2 Confirm the edit took effect: `git ls-remote https://tsgit.beaver-cloud.ts.net/kevindurb/dotfiles.git` fails from the tailnet and from a throwaway pod; `https://forgejo.beaver-cloud.ts.net` still clones from a pod; the runner still reaches forgejo (check the next scheduled mirror run)

## 5. Docs and specs

- [x] 5.1 Delete `docs/tsgit-ci.md`; grep the repo for `tsgit|tekton` and fix the known stragglers:
  - `docs/forgejo.md` — the "still serves anything not migrated" note (lines 8-9), the `tag:tsgit:443`/`cap/repo` grant line (~104), "Tekton `ci/pipeline.yaml` is kept for reference until `remove-tsgit-tekton` lands" (~237), and the "`kevindurb/ci` stays on tsgit for now … revisit when `remove-tsgit-tekton` lands" paragraph (~243-245): the revisit is now, and the answer is the repo is discarded with the PVC (owner decision 2026-12-02, it was a one-commit experiment)
  - `docs/storage-placement.md:318` — drop the `tsgit ×2` contribution from the table row
  - `infrastructure/grafana/kustomization.yml:6` and `deployment.yml:20` — two comments citing `apps/tsgit` as the reference app pattern; repoint at a surviving app or drop the comparison
  - `infrastructure/tailscale/app.yml` — handled in 2.4; re-grep to confirm
- [x] 5.2 This change's spec deltas: `tsgit` removes the whole capability, and `forgejo-runner` drops the tsgit grant from its "same tailnet grants" requirement (Aperture + Argo CD stay). Both archive with this change
- [x] 5.3 `openspec archive add-tsgit-ci --skip-specs -y` with a note "superseded by add-forgejo-runner + remove-tsgit-tekton"; close the 1 outstanding task as moot in the archive commit message. **`--skip-specs` is load-bearing**: that change's delta is a NEW capability `tsgit-ci` (8 ADDED requirements about polling Tekton builds), so a plain archive would write `openspec/specs/tsgit-ci/spec.md` — a live spec for exactly the machinery this change deletes, and nothing here would remove it
- [x] 5.4 Verify final state: `kubectl get applications -n argocd | grep -E 'tsgit|tekton'` empty; `openspec list` shows no add-tsgit-ci; `openspec list --specs` shows neither `tsgit` nor `tsgit-ci`

## 6. Final sweep

- [x] 6.1 `grep -riE 'tsgit|tekton' --exclude-dir=.git .` now returns only archived change dirs, this change's files, and intentional historical mentions (forgejo's migration sections, the two forgejo specs, other changes' design docs). `openspec/specs/tsgit` is removed by this change's archive and no `tsgit-ci` spec was ever created. The one operational leftover — `migrate-secrets-to-bitwarden` scheduling the deleted `tsgit-auth` secret — was closed by narrowing those tasks
- [x] 6.2 `just check-kustomize` green and every touched `kustomize build` passes. Pre-commit is red for pre-existing reasons, verified at the pre-change commit `d2af3ece`: `apps/kustomization.yml` lacks `---` and indents its list at column 0; OpenSpec generates every archived `.openspec.yaml` without `---`; `ansible-lint` cannot resolve `community.general` in this environment (fails on untouched `ansible/provision.yml`). None are caused by this change
- [x] 6.3 Confirm forgejo + runner still healthy after the tailnet policy change (5.4 smoke test repeated post-policy-merge)

## Workflow follow-up

- Archive this change once merged.
