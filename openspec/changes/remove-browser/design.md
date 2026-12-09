# Design

## Context

See `proposal.md` for motivation and `specs/agent-browser/spec.md` for the capability removals.

The browser is one Argo CD Application with one pod containing Chrome and Playwright MCP, two Services, two Tailscale Ingresses, a 5 Gi `browser-data` claim, and a generated Gatus ConfigMap. Its parent and child Applications both use automated sync with `selfHeal: true` and `prune: false`.

Read-only inspection on 2026-12-09 found the live Deployment and pod, both Services, both Ingresses, the claim, and `browser-gatus-5h86g87g7f`. The Argo CD Application has no deletion finalizer. Initial planning found no connector named `Browser`, but apply preflight inspected the live configuration and found a ready custom MCP connector named `chrome` targeting `https://browser-mcp.beaver-cloud.ts.net/mcp`; connector names alone are therefore insufficient to identify the integration.

The claim contains the only browser profile and potentially saved credentials. The namespace must therefore not be used as a shorthand deletion target. The browser uses shared `tag:apps` ingress policy; it owns no dedicated tailnet tag or policy entry.

## Goals / Non-Goals

**Goals:**

- Leave zero running browser pods, direct UI/MCP endpoints, browser health checks, or dashboard links.
- Stop GitOps and Aperture from advertising or recreating the retired service.
- Preserve the profile claim and backing storage without any mounted consumer.
- Make targeted documentation and spec updates while leaving unrelated applications and connectors untouched.

**Non-Goals:**

- Deleting, migrating, or making a new backup of the browser profile.
- Providing a replacement browser or completing the original change's unfinished browser verification.
- Changing shared tailnet policy, workstation browser tooling, or unrelated Aperture connectors and grants.
- Removing generic uses of the word "browser" in documentation or Grafana dashboard settings.

## Decisions

### Remove the connector identified by upstream URL

Identify the browser integration by `https://browser-mcp.beaver-cloud.ts.net/mcp`, not by the originally assumed `Browser` ID. Back up `/api/config`, remove only `connectors.servers.chrome`, and use the current hash for the optimistic-concurrency `PUT` before removing the upstream. Verify that `chrome_browser_*` tools disappear and every unrelated connector remains unchanged. If the entry has already disappeared, make no configuration write and verify the same end state.

### Remove GitOps intent before deleting live resources

Validate and publish the manifest removal first. With pruning disabled, this stops the Git source from defining the app but deliberately leaves the existing Application and resources alone. Then delete the `browser` Application before deleting its resources so self-healing cannot recreate them.

The alternative — deleting live resources first — would fight Argo CD self-healing. Relying on the parent sync to prune them is not an option because `prune: false` is intentional.

### Use non-cascading Application deletion and an explicit resource allowlist

Immediately before deletion, confirm that the Application still has no `resources-finalizer.argocd.argoproj.io` finalizer; abort if one appears rather than risking a cascade. Use plain `kubectl -n argocd delete application browser`, not a cascading Argo CD deletion.

Delete only the two Ingresses, the Deployment, the two Services, and ConfigMaps labelled `gatus.io/enabled=true` in the `browser` namespace. Wait for the pod to terminate. Sweep for operator-derived resources by name, but do not delete unmatched or shared infrastructure. Never delete the namespace or `browser-data` claim in this change.

Deleting namespace `browser` would be shorter, but was rejected because it would also delete the claim and could destroy the backing volume. A cascading Application delete carries the same risk.

### Retain a dormant namespace and claim

Keep `browser-data` Bound and record its PersistentVolume name before and after teardown. No pod may mount it after the Deployment is gone. Its zvol and replicas remain untouched until a separate, explicitly approved data-cleanup change.

Migrating the profile or taking a new backup would expand scope and create another credential-bearing copy. Immediate destruction is also outside the request as planned; dormant retention is the reversible default.

### Remove only browser-specific operational documentation

Delete `docs/agent-browser.md`; its deployment and connector instructions become obsolete. In `docs/rakazo.md`, remove claims that the Aperture connector set includes this browser and replace browser-only examples with wording that remains true for other connectors, while preserving the private-endpoint and broad-grant cautions.

In `docs/storage-placement.md`, remove `browser` from active placement responsibilities and deferred placement questions, but retain a clearly marked dormant-profile storage note so the remaining 5 Gi claim is not forgotten. Historical measurements should not be silently rewritten as if the volume never existed.

### Forward-reference the capability removal and enforce archive order

`agent-browser` is introduced by the unarchived `add-cluster-browser-mcp` change, so no main capability spec exists yet. This change still carries the truthful `REMOVED` delta. Archive `add-cluster-browser-mcp` first to establish the baseline, then archive `remove-browser` to remove that capability. Skipping specs would instead leave a live specification for a retired service.

### Leave tailnet policy unchanged

Both Ingresses use the shared `tag:apps`; removing that tag or its grants would affect other applications. Deleting the two Ingresses is sufficient to retire the browser's tailnet services. No change is needed in `kevindurb/infra`.

## Risks / Trade-offs

- **Accidental profile destruction during Argo CD deletion** → Require a finalizer check immediately before a plain, non-cascading Application delete; use an explicit resource allowlist and never delete the namespace or PVC. Verify the same PV remains Bound afterward.
- **Argo CD recreates manually deleted resources** → Publish the Git removal first, delete the Application second, and delete workload resources only after reconciliation ownership is gone.
- **Aperture configuration changes between preflight and update** → Re-read the current hash immediately before the optimistic-concurrency `PUT`, remove only `connectors.servers.chrome`, and compare the full connector inventory afterward to catch unintended changes.
- **Direct MCP clients or bookmarked UI sessions fail after removal** → This is the intended breaking behavior. Remove the connector if present, delete both ingress paths, and verify both names no longer serve the application.
- **Generated Gatus configuration or Tailscale resources survive** → Delete the labelled browser Gatus ConfigMap explicitly and sweep cluster resources for browser-specific leftovers rather than assuming owner-reference cleanup.
- **The retained profile still contains sensitive sessions** → It has no mounted workload or network endpoint after teardown. Preserve it only as a dormant recovery copy and require separate approval before destruction or reattachment.
- **Retention is mistaken for an incomplete service removal** → Acceptance requires no workload, Service, Ingress, health check, dashboard item, or connector; only the namespace, claim, and associated storage intentionally remain.
- **Archiving out of order fails or leaves a dead capability spec** → Record and follow the required `add-cluster-browser-mcp` then `remove-browser` archive order.

## Migration Plan

1. Inventory the Application, browser resources, PVC/PV, and Aperture configuration. Abort if the Application has gained a deletion finalizer. Back up and remove only the `chrome` connector targeting the browser MCP upstream.
2. Remove the app and dashboard entries, update documentation, and run the repository validation. Publish the Git changes and let the parent Argo CD Application sync without pruning.
3. Confirm the Application is still non-cascading, delete its custom resource, then delete the explicit browser workload and networking resources. Wait for pod termination and remove the generated Gatus ConfigMap.
4. Verify both tailnet endpoints are gone, no browser pod/Deployment/Service/Ingress remains, no browser Gatus entry or Homer item remains, and no `chrome_browser_*` tools are listed. Confirm the namespace and `browser-data` claim remain and the recorded PV is unchanged.
5. Roll back before live deletion by reverting the Git edits and restoring any connector from its backup. After live deletion, restore the Git manifests and let Argo CD recreate the Application against the retained claim, then restore the connector only if it existed before. The profile is available precisely because this plan does not delete it.
6. After the retired state is verified, archive `add-cluster-browser-mcp` before archiving this change. Profile retention duration and eventual destruction remain a separate decision.
