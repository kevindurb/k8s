# Proposal

## Why

The cluster browser is no longer wanted, but it currently exposes a streamed Chrome session and an MCP server with code-execution capability through two tailnet endpoints. Retiring the service and its documented Aperture integration removes that operational and security surface instead of leaving an orphaned deployment and stale configuration.

## What Changes

- **BREAKING**: Remove the `apps/browser` Kustomize root and its entry in `apps/kustomization.yml`, eliminating the streamed browser UI, browser MCP endpoint, persistent workload, and browser Gatus check from GitOps.
- **BREAKING**: Remove the `chrome` connector from Aperture's live configuration so `chrome_browser_*` tools disappear from its aggregated MCP endpoint. Initial planning checked only for `Browser`, but apply preflight found a ready `chrome` connector targeting `https://browser-mcp.beaver-cloud.ts.net/mcp`; remove only that entry using the backup and optimistic-concurrency procedure.
- Remove the Browser item from the Homer dashboard and delete the obsolete `docs/agent-browser.md` operational guide.
- Update `docs/rakazo.md` and `docs/storage-placement.md` so they no longer describe the cluster browser as an active dependency or ask for future placement decisions.
- Explicitly delete the live Argo CD `Application` and browser workload, Services, Ingresses, and generated monitoring configuration because automated pruning is disabled. Verify that both tailnet endpoints and agent tools are gone.
- Preserve the backing volume as a dormant recovery copy. After publication, the user explicitly deleted the browser Application with foreground cascade, which removed its workload, namespace contents, and `browser-data` claim; the `Retain` reclaim policy left PV `pvc-dafc15ba-2fb1-4a2a-bf58-c13d9042a325` in `Released` state. Deleting that PV, its zvol, or replicas remains outside this change and requires a separate, explicit decision.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `agent-browser`: Remove all requirements for the MCP browser surface, shared human/agent session, profile persistence, credential boundary, tailnet-only reachability, Aperture aggregation, single active instance, and operational visibility because the capability is retired. The still-unarchived `add-cluster-browser-mcp` change introduces this capability, so this delta applies after that change archives.

## Impact

- Delete `apps/browser/` and remove `./browser/app.yml` from `apps/kustomization.yml`; Argo CD no longer receives a desired `browser` Application from Git.
- Edit `apps/homer/config/config.yml`, `docs/rakazo.md`, and `docs/storage-placement.md`; delete `docs/agent-browser.md`.
- Aperture runtime configuration loses only the `chrome` connector. Its configuration is managed outside this repository and needs the documented backup and optimistic-concurrency update procedure; unrelated connectors and grants stay unchanged.
- The user's foreground cascade deletion removed the live `browser` Deployment, both Services, both Tailscale Ingresses, browser Gatus ConfigMaps, and the profile claim. A retained, `Released` PV still consumes the profile's storage until a later cleanup decision.
- Agents and users lose the cluster browser permanently; workstation browser extensions and other Aperture connectors are unaffected. Aggregated `chrome_browser_*` tools disappear when the `chrome` connector is removed.
- Archive ordering: archive `add-cluster-browser-mcp` before this change so the `agent-browser` target spec exists when this removal delta is applied.
