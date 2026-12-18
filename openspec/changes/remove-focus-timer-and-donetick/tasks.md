# Tasks

## 1. Preflight and inventory

- [x] 1.1 Inventory live state: `kubectl -n focus-timer get application,deploy,svc,ingress,pvc,configmap` via Argo (`kubectl -n argocd get application focus-timer donetick -o yaml`) and the same in namespace `donetick`; record pod ages, PVC names (`focus-timer-data`, `donetick-data`), and bound PV names. Verify nothing else in the cluster references either Service (grep rendered manifests for `focus-timer` / `donetick`).
- [x] 1.2 Confirm PV reclaim policies before any deletion: `kubectl get pv pvc-a92c65cc-d314-4865-8f0c-bf404680c0f8 pvc-173c4f38-826a-453e-b79c-2ad374f21ed6 -o custom-columns=NAME:.metadata.name,RECLAIM:.spec.persistentVolumeReclaimPolicy` — expect `Delete` (focus-timer) and `Retain` (donetick). Record both in the change notes. Do not proceed with PVC deletion unless the user re-confirms, especially the irrevocable focus-timer zvol destruction. (Verified 2026-12-17: focus-timer PV `Delete`, donetick PV `Retain`. Both apps Synced/Healthy; only refs in rendered manifests are their own.)
- [x] 1.3 Record baseline for post-removal checks: `kubectl get ingress -A | grep -E 'focus-timer|donetick'`, Gatus ConfigMaps in both namespaces (`gatus.io/enabled=true`), and homer entries, so the removal can be verified against a known-good baseline. (Recorded: ingresses `donetick-ingress`/`focus-timer-ingress` on `tailscale` class; gatus ConfigMaps `donetick-gatus-g4g788fddt`, `focus-timer-gatus-4tt64cmbh4`; 1 pod each, donetick 14d / focus-timer 5h.)

## 2. GitOps removal

- [x] 2.1 Delete `apps/focus-timer/` and `apps/donetick/` and remove `./focus-timer/app.yml` and `./donetick/app.yml` from `apps/kustomization.yml`; verify `kustomize build apps` contains no `focus-timer` or `donetick` Application or path, and `just check-kustomize` passes.
- [x] 2.2 Remove the `Focus Timer` entry (Apps section) and the `Donetick` entry from `apps/homer/config/config.yml`; verify `yq . apps/homer/config/config.yml` parses and `kustomize build apps/homer` renders no reference to either hostname.
- [x] 2.3 Edit `docs/secrets.md`: remove the `donetick/donetick-secrets/DT_OAUTH2_CLIENT_SECRET` and `donetick/donetick-secrets/DT_JWT_SECRET` rows, and the `focus-timer/focus-timer-secrets/*` rows (OIDC_CLIENT_SECRET, SESSION_SECRET, TOKEN_ENCRYPTION_KEY, VAPID_PRIVATE_KEY, TODOIST_CLIENT_SECRET). Keep the 2026-12-03 rotation-log lines. Verify no `donetick`/`focus-timer` credential row remains with `grep -Ei 'donetick|focus-timer' docs/secrets.md` (rotation log matches are expected).
- [x] 2.4 Edit `docs/storage-placement.md`: remove the `donetick | 5Gi / ~0` row from the drone-02 table and add a short dormant-volume note that retired `donetick` data survives in the `Retain` PV `pvc-173c4f38-826a-453e-b79c-2ad374f21ed6` on drone-03 pending a separate deletion decision. Verify no active placement table lists either app.
- [x] 2.5 Search the repo for stragglers and fix or justify any hit: `grep -ri -E 'donetick|focus-timer' --exclude-dir=.git --exclude-dir=openspec .` — remaining matches may only be in `docs/tsidp-to-pocket-id.md`, `docs/tailscale-acl-hardening.md`, `docs/network-segmentation.md` (historical narratives) and this change's own artifacts.
- [x] 2.6 Commit the removal on a branch and open a PR (or push per repo convention); wait for the `apps` Argo CD Application to report Synced/Healthy at the merge revision. (PR #716 merged as ec9ea871; CI Review needed a rerun after an infra-flavored bot failure; Argo CD webhook refresh was broken repo-wide (Tailscale token exchange 404 in the CI deploy job, affects #715 too), so `apps` was refreshed manually; OutOfSync resolved once the orphaned Applications were deleted in 3.1 — the parent is now Synced/Healthy at ec9ea871.)

## 3. Live teardown

- [x] 3.1 Delete the two Applications with foreground cascade: `kubectl -n argocd delete application focus-timer donetick --cascade=foreground` (use `--wait` and inspect events); verify no new pods are created afterwards and `kubectl -n argocd get application focus-timer donetick` returns NotFound. (Note: the Applications had no deletion finalizer, so the cascade removed nothing — pods/Services/Ingresses/ConfigMaps/Secrets were still present and were deleted explicitly in 3.2.)
- [x] 3.2 Delete residual workload resources the cascade did not remove, if any: `kubectl -n focus-timer get all` / `kubectl -n donetick get all` — delete leftover Deployments/Services/Ingresses/ConfigMaps explicitly; verify the Tailscale operator tears down both Ingresses (no lingering Ingress proxy pods in `tailscale` namespace for `focus-timer`/`donetick`). (Deployment, Service, Ingress, gatus/config ConfigMaps, Secrets, BitwardenSecrets and bw-auth-token copies deleted; no tailscale proxy pods for either app remain.)
- [x] 3.3 Delete the PVCs explicitly (point of no return for focus-timer data): `kubectl -n focus-timer delete pvc focus-timer-data` and `kubectl -n donetick delete pvc donetick-data`. Verify the focus-timer PV is gone (reclaim `Delete`) and the donetick PV shows `Released` with the zvol intact — do NOT delete `pvc-173c4f38-...` or the pre-existing `Released` PV `pvc-97645b84-...`. (User re-confirmed; focus-timer PV NotFound, donetick PV `pvc-173c4f38-...` now `Released`, zvol kept.)
- [x] 3.4 Delete the namespaces: `kubectl delete namespace focus-timer donetick`; verify both reach `Terminating` then disappear, and with them the `bw-auth-token` copies and any remaining ConfigMaps/Secrets. (Both namespaces are gone.)
- [x] 3.5 Verify Gatus no longer has `focus-timer`/`donetick` endpoints (check the reloaded gatus ConfigMap/source config) and Homer renders without both entries. (Gatus: neither endpoint in `/api/v1/endpoints/statuses`; `gatus-config-*` in `gatus` namespace contains neither string. Homer: served config at `/assets/config.yml` contains neither string.)

## 4. Out-of-band credential cleanup

- [ ] 4.1 Bitwarden Secrets Manager: delete the 11 entries — `focus-timer/focus-timer-secrets/{OIDC_CLIENT_ID 386a9d04-734f-4eb9-8a87-b523014c686f, OIDC_CLIENT_SECRET 643bef78-8bcc-4c38-b848-b523014c68b6, SESSION_SECRET 5dc8aef8-741a-40f5-8ec2-b523014c6915, TOKEN_ENCRYPTION_KEY 8ff2f266-8f64-411a-b424-b523014c6962, VAPID_PUBLIC_KEY ad025db5-c9a2-4839-a0fb-b523014c69af, VAPID_PRIVATE_KEY fbaf90b9-ed53-4d6e-a1de-b523014c69f4, VAPID_SUBJECT 236140c5-fdd4-49af-a6a9-b523014c6a4d, TODOIST_CLIENT_ID d611b6f1-5292-4aac-ba3f-b523014e2f16, TODOIST_CLIENT_SECRET 5253d8fd-6272-45d2-ad13-b523014e2f6f}` and `donetick/donetick-secrets/{DT_JWT_SECRET cb612c7e-020d-4c7f-996a-b51500495003, DT_OAUTH2_CLIENT_SECRET 16df25e6-d280-407d-aadd-b51500495053}` — e.g. `bws secret delete <id>`. Verify `bws secret list` shows no remaining entry whose key starts with `focus-timer/` or `donetick/`.
- [ ] 4.2 Pocket ID: delete the `donetick` and `Focus Timer` (`b8dc944d-5221-49f4-ada5-6399019f07a9`) OIDC clients. Verify neither appears in the client list and a token request for either client fails.
- [ ] 4.3 Todoist: delete the Todoist OAuth app whose redirect was `https://focus-timer.beaver-cloud.ts.net/todoist/callback` in the Todoist developer console. Verify it no longer appears in the app list. Note in the change notes that any user-linked Todoist grants die with the app.
- [ ] 4.4 Confirm no other consumer referenced these credentials: `grep -ri -E 'focus-timer|donetick' --exclude-dir=.git --exclude-dir=openspec .` still returns only the allowed historical-doc matches from 2.5.

## 5. Acceptance verification

- [ ] 5.1 `https://focus-timer.beaver-cloud.ts.net` and `https://donetick.beaver-cloud.ts.net` no longer serve the apps (connection failure or not-found from the Tailscale ingress, not an app response); `kubectl get ingress -A` shows no matching Ingress.
- [ ] 5.2 `kubectl get ns` shows no `focus-timer`/`donetick`; `kubectl get pv | grep -E 'focus-timer|donetick'` shows only the expected `Released` donetick PV(s); no pods, services, or PVCs remain in either namespace.
- [ ] 5.3 Homer loads and shows neither entry; Gatus shows no `focus-timer`/`donetick` endpoints; no other app regressed (spot-check two unrelated apps via their Homer links).
- [ ] 5.4 `just check-kustomize` passes on the merged tree and CI is green.

## 6. Spec housekeeping (archive ordering)

- [ ] 6.1 Archive the superseded change so its capability exists for this delta: `openspec archive deploy-focus-timer --yes` (spec sync enabled). Confirm the unchecked live-verification tasks were recorded as superseded, not silently dropped, and the archive output lists the `focus-timer` spec as synced.

## Workflow follow-up

- Archive `remove-focus-timer-and-donetick` after the work above is complete; its REMOVED delta then deletes the `focus-timer` capability from `openspec/specs/`.
- Archive `deploy-focus-timer` must happen before this change is archived (see 6.1); archiving this change first would strand its REMOVED delta against a non-existent main spec.
- Deleting the retained `donetick` PV `pvc-173c4f38-826a-453e-b79c-2ad374f21ed6` and its zvol (or reclaiming the old `pvc-97645b84-...` NVMe-oF PV) requires a separate, explicit decision and is out of scope here.
