# Design

## Context

See `proposal.md` for motivation and `specs/agent-browser/spec.md` for the capability removals.

The browser is one Argo CD Application with one pod containing Chrome and Playwright MCP, two Services, two Tailscale Ingresses, a 5 Gi `browser-data` claim, and a generated Gatus ConfigMap. Its parent and child Applications both use automated sync with `selfHeal: true` and `prune: false`.

Read-only inspection on 2026-12-09 found the live Deployment and pod, both Services, both Ingresses, the claim, and `browser-gatus-5h86g87g7f`. The Argo CD Application has no deletion finalizer. Initial planning found no connector named `Browser`, but apply preflight inspected the live configuration and found a ready custom MCP connector named `chrome` targeting `https://browser-mcp.beaver-cloud.ts.net/mcp`; connector names alone are therefore insufficient to identify the integration.

The claim contained the only browser profile and potentially saved credentials. After publication, the user explicitly deleted the Application with foreground cascade, removing the claim and namespace resources; because the PV uses `Retain`, `pvc-dafc15ba-2fb1-4a2a-bf58-c13d9042a325` remains `Released` with the backing profile data. The browser uses shared `tag:apps` ingress policy; it owns no dedicated tailnet tag or policy entry.

## Goals / Non-Goals

**Goals:**

- Leave zero running browser pods, direct UI/MCP endpoints, browser health checks, or dashboard links.
- Stop GitOps and Aperture from advertising or recreating the retired service.
- Preserve the profile backing PV, zvol, and replicas without any mounted consumer after the user's cascade deletion removed the claim.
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

### Preserve Retained storage after the user's cascade deletion

The reviewed plan used a non-cascading Application deletion and an explicit workload allowlist to keep the PVC. During apply, the user instead explicitly used Argo CD's foreground cascade deletion; Argo's event and server log record `admin` deleting the Application with `cascade: true`. That removed the Deployment, Services, Ingresses, generated ConfigMap, and PVC.

No data was destroyed because the PV's reclaim policy is `Retain`: `pvc-dafc15ba-2fb1-4a2a-bf58-c13d9042a325` remains `Released` with the profile data. Accept the user's explicit choice, do not recreate a claim merely to match the earlier plan, and do not delete the PV, zvol, or replicas without separate approval. Migrating the profile or taking a new backup would expand scope and create another credential-bearing copy.

### Remove only browser-specific operational documentation

Delete `docs/agent-browser.md`; its deployment and connector instructions become obsolete. In `docs/rakazo.md`, remove claims that the Aperture connector set includes this browser and replace browser-only examples with wording that remains true for other connectors, while preserving the private-endpoint and broad-grant cautions.

In `docs/storage-placement.md`, remove `browser` from active placement responsibilities and deferred placement questions, but retain a clearly marked dormant-profile storage note so the remaining 5 Gi claim is not forgotten. Historical measurements should not be silently rewritten as if the volume never existed.

### Forward-reference the capability removal and enforce archive order

`agent-browser` is introduced by the unarchived `add-cluster-browser-mcp` change, so no main capability spec exists yet. This change still carries the truthful `REMOVED` delta. Archive `add-cluster-browser-mcp` first to establish the baseline, then archive `remove-browser` to remove that capability. Skipping specs would instead leave a live specification for a retired service.

### Leave tailnet policy unchanged

Both Ingresses use the shared `tag:apps`; removing that tag or its grants would affect other applications. Deleting the two Ingresses is sufficient to retire the browser's tailnet services. No change is needed in `kevindurb/infra`.

## Risks / Trade-offs

- **Accidental profile destruction during deletion** → The user intentionally used a foreground cascade, which deleted the PVC, but the PV's `Retain` policy preserved the backing data. Verify that same PV remains `Released` and never delete the PV, its zvol, or replicas without separate approval.
- **Argo CD recreates manually deleted resources** → Publish the Git removal first, delete the Application second, and delete workload resources only after reconciliation ownership is gone.
- **Aperture configuration changes between preflight and update** → Re-read the current hash immediately before the optimistic-concurrency `PUT`, remove only `connectors.servers.chrome`, and compare the full connector inventory afterward to catch unintended changes.
- **Direct MCP clients or bookmarked UI sessions fail after removal** → This is the intended breaking behavior. Remove the connector if present, delete both ingress paths, and verify both names no longer serve the application.
- **Generated Gatus configuration or Tailscale resources survive** → Delete the labelled browser Gatus ConfigMap explicitly and sweep cluster resources for browser-specific leftovers rather than assuming owner-reference cleanup.
- **The retained profile still contains sensitive sessions** → It has no mounted workload or network endpoint after teardown. Preserve it only as a dormant recovery copy and require separate approval before destruction or reattachment.
- **Retention is mistaken for an incomplete service removal** → Acceptance requires no workload, Service, Ingress, health check, dashboard item, or connector; only the namespace, claim, and associated storage intentionally remain.
- **Archiving out of order fails or leaves a dead capability spec** → Record and follow the required `add-cluster-browser-mcp` then `remove-browser` archive order.

## Migration Plan

1. Inventory the Application, browser resources, PVC/PV, and Aperture configuration, then back up and remove only the `chrome` connector targeting the browser MCP upstream.
2. Remove the app and dashboard entries, update documentation, run repository validation, and publish the Git changes.
3. Record the user's explicit foreground cascade deletion of the `browser` Application, which removed the workload, networking, monitoring configuration, and profile claim.
4. Verify both tailnet endpoints are gone, no browser workload or dashboard/status entry remains, no `chrome_browser_*` tools are listed, and the original PV remains `Released` with its zvol and replicas untouched.
5. Roll back before live deletion by reverting the Git edits and restoring any connector from its backup. After live deletion, restore the Git manifests and let Argo CD recreate the Application against the retained claim, then restore the connector only if it existed before. The profile is available precisely because this plan does not delete it.
6. After the retired state is verified, archive `add-cluster-browser-mcp` before archiving this change. Profile retention duration and eventual destruction remain a separate decision.
