# Tasks

## 1. Preflight and Aperture cleanup

- [x] 1.1 Inventory the live Application and namespace with `kubectl -n argocd get application browser -o yaml` and `kubectl -n browser get deployment,pod,service,ingress,pvc,configmap`; verify the expected browser resources are present and record the Bound `browser-data` PVC's `.spec.volumeName`. Confirm the Application has no `resources-finalizer.argocd.argoproj.io` finalizer, and stop for a revised teardown plan if one is present.
- [x] 1.2 Capture Aperture's connector list and current configuration, identify any connector targeting `https://browser-mcp.beaver-cloud.ts.net/mcp` by URL rather than assuming its ID, and save the full connector inventory for comparison without changing configuration in this step. Preflight identified the browser integration as `chrome`.
- [x] 1.3 Back up `/api/config`, remove only `connectors.servers.chrome` with the documented optimistic-concurrency `PUT`, and verify the `chrome` connector query is empty, `chrome_browser_*` tools disappear, and every other connector remains unchanged. If it disappeared before this step, record that no Aperture write was needed and verify the same invariants.

## 2. GitOps and dashboard removal

- [x] 2.1 Delete `apps/browser/` and remove `./browser/app.yml` from `apps/kustomization.yml`; verify `test ! -d apps/browser` succeeds, `kustomize build apps` succeeds, and its rendered output contains no Application named `browser` or source path `apps/browser`.
- [x] 2.2 Remove the Browser item and its `https://browser.beaver-cloud.ts.net` URL from `apps/homer/config/config.yml`; verify `kustomize build apps/homer` succeeds and the rendered Homer configuration contains neither the item nor URL.
- [x] 2.3 Run `just check-kustomize` after the manifest edits and verify every Kustomize root builds; also run `openspec validate remove-browser` and record the expected forward-reference notice for the not-yet-archived `agent-browser` capability rather than skipping the spec delta.

## 3. Documentation cleanup

- [x] 3.1 Delete `docs/agent-browser.md` and update `docs/rakazo.md` to remove active cluster-browser/Aperture integration claims while retaining the private-endpoint and broad-connector-grant cautions that apply to other connectors; verify the edited Rakazo section still explains `MCP_ALLOW_PRIVATE_ENDPOINT=true` and contains no active `Browser` connector instructions.
- [x] 3.2 Update `docs/storage-placement.md` to remove `browser` from active node responsibilities and deferred placement questions, and mark the 5 Gi `browser-data` volume as dormant retained storage; verify the historical measurements remain truthful and an operator can still discover why the volume exists.
- [x] 3.3 Search `apps/` and `docs/` for cluster-browser names, URLs, and `Browser_`/`chrome_browser_*` tool prefixes; verify remaining matches are only the intentional dormant-storage note or unrelated generic browser references, with no active browser UI/MCP instructions or links.

## 4. Publish the GitOps removal

- [ ] 4.1 Publish the reviewed changes through the normal GitOps review/merge process and wait for the Argo CD Application named `apps` to become Synced and Healthy; verify its source revision includes the removal and the `browser` Application and `browser-data` claim still exist because pruning is disabled.
- [ ] 4.2 Before live deletion, repeat the Application finalizer check and the recorded-PV comparison; verify the finalizer is still absent, `browser-data` is Bound to the same PV, and no new browser workload or connector has appeared. Abort rather than using a cascading delete if any safeguard fails.

## 5. Live service teardown

- [ ] 5.1 Delete only the Argo CD custom resource with plain `kubectl -n argocd delete application browser`; verify `kubectl -n argocd get application browser` returns NotFound while namespace `browser` and the Bound `browser-data` PVC remain on the recorded PV.
- [ ] 5.2 Delete `browser-ingress-ui` and `browser-ingress-mcp` from namespace `browser`; verify `kubectl -n browser get ingress` returns no resources and inspect Tailscale operator resources for the two ingress names, deleting only confirmed browser-derived leftovers if any remain.
- [ ] 5.3 Delete Deployment `browser-app-deployment` and Services `browser-ui-service` and `browser-mcp-service`; wait for the browser pod to terminate, then verify no browser Deployment, pod, or Service remains and the PVC is still Bound to the unchanged PV with no workload mounting it.
- [ ] 5.4 Delete generated browser monitoring configuration with `kubectl -n browser delete configmap -l gatus.io/enabled=true`; verify no ConfigMap with that label remains in the namespace and the Gatus configuration no longer contains the browser endpoint. Do not delete `kube-root-ca.crt`, the namespace, or the PVC.

## 6. Acceptance verification

- [ ] 6.1 Request `https://browser.beaver-cloud.ts.net` and `https://browser-mcp.beaver-cloud.ts.net/mcp`; verify neither returns the browser UI or a successful MCP response, and confirm cluster-wide Ingress/Service sweeps contain no browser-serving resources. Connection errors or tailnet not-found responses are acceptable; a live browser response is not.
- [ ] 6.2 Recheck Aperture's connectors and aggregated tool list; verify `chrome` and `chrome_browser_*` tools are absent and the remaining connector inventory matches the preflight baseline except for the intentional removal recorded in 1.3.
- [ ] 6.3 Open the live Homer dashboard and Gatus status page; verify neither presents a Browser entry and unrelated applications remain listed and healthy.
- [ ] 6.4 Run `kubectl -n browser get all,pvc,configmap` and verify there are no browser workloads or Services, `browser-data` is Bound to the same PV recorded in 1.1, and only intentional dormant namespace resources remain. Confirm no PV, zvol, or storage replica was deleted.

## Workflow follow-up

- Archive `add-cluster-browser-mcp` before archiving `remove-browser`; the removal delta targets the capability introduced by that change.
- After both archives, verify `openspec list --specs` no longer lists `agent-browser` and the archived requirements reflect the retired state.
- Treat any future deletion of namespace `browser`, PVC `browser-data`, its PV, zvol, or replicas as a separate change requiring explicit approval.
