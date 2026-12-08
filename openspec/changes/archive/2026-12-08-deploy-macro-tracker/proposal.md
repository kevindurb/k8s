# Proposal

## Why

Macro Tracker now has a published `v0.1.0` container, but it is not running anywhere in the homelab. Deploying it through this repository will provide a private, OIDC-protected nutrition tracker with durable data, routine health monitoring, and the same GitOps lifecycle as the other personal applications.

## What Changes

- Add `apps/macro-tracker/` as a standard Argo CD application and Kustomize root in a new `macro-tracker` namespace, registered in `apps/kustomization.yml`.
- Run one replica of `ghcr.io/kevindurb/macro-tracker:v0.1.0` pinned to digest `sha256:6903a03a9bbaa1330e4d1928e4bbabc18777fdb90f6d1bdeb03de72cf281ff81`, using `Recreate` rollouts and the standard non-root, read-only-root-filesystem hardening components.
- Persist the SQLite database and its WAL sidecars at `/data` on a new 1 GiB `zfs-local` PVC, with the workload and volume placed on drone-03 through `storage-home-drone-03`; record the claim in `docs/storage-placement.md`.
- Serve the application only at `https://macro-tracker.beaver-cloud.ts.net` through the shared Tailscale Ingress proxy group, with no Funnel or public listener. Set `PUBLIC_URL` to that origin and probe the unauthenticated `/healthz` endpoint with Kubernetes and Gatus.
- Configure a confidential Pocket ID OIDC client with the callback `https://macro-tracker.beaver-cloud.ts.net/auth/oidc/callback` and an allowed user group. Synchronize `OIDC_CLIENT_ID` and `OIDC_CLIENT_SECRET` from Bitwarden Secrets Manager into `macro-tracker-oidc`; commit only the non-sensitive BSM UUID mappings.
- Bootstrap the new namespace's existing `bw-auth-token` copy out of band, as required by the current secrets workflow. The anonymously pullable GHCR image needs no registry credential.

Assumptions: the hostname is `macro-tracker`, the existing Pocket ID instance is the identity provider, drone-03 is the appropriate personal-app storage node, and 1 GiB is sufficient initial capacity for this single-process SQLite workload. Optional per-user Mealie connections are configured in the application later and need no deployment-time credentials.

Not in scope: changes to the Macro Tracker source or image publishing pipeline, public internet exposure, horizontal scaling, a multi-architecture image build, a new backup system, or initial Mealie configuration. **BREAKING**: none; no existing application behavior changes.

## Capabilities

### New Capabilities

- `macro-tracker`: the GitOps-managed Macro Tracker service, including tailnet-only HTTPS access, Pocket ID authentication, persistent SQLite state, single-writer rollout behavior, workload hardening, and health observability.

### Modified Capabilities

None. No existing capability's requirements change.

## Impact

- **New:** `apps/macro-tracker/` with its Argo CD `Application`, Deployment, Service, Ingress, PVC, `BitwardenSecret`, Gatus configuration, and Kustomization; one `macro-tracker-data` claim on drone-03.
- **Changed:** `apps/kustomization.yml` gains the Application resource and `docs/storage-placement.md` gains the volume entry.
- **External configuration:** one Pocket ID client and its allowed user group; two BSM entries under `macro-tracker/macro-tracker-oidc/`; one copied `bw-auth-token` Secret in the new namespace. No raw credential is committed.
- **Runtime:** the application performs SQLite migrations at startup and depends on Pocket ID discovery before it can become ready. It remains unavailable during a rollout because it has one replica and uses `Recreate`, protecting the RWO SQLite volume from concurrent writers.
- **Networking:** reuses `tag:apps`, `ingress-proxy-group`, and the existing cluster path to `idp.beaver-cloud.ts.net`; no tailnet policy, CoreDNS, HTTPRoute, Gateway, LoadBalancer, or NetworkPolicy change is expected.
- **Updates:** the tag-plus-digest image reference follows the repository's existing Renovate flow. The verified `v0.1.0` image is AMD64-only, matching the target worker; publishing additional architectures remains upstream work.
