# Design

## Context

See `proposal.md` for motivation and `specs/macro-tracker/spec.md` for the behavior contract. The implementation is confined to this GitOps repository; the application source and its already-published image are upstream inputs.

Repository inspection establishes these constraints:

- A normal app consists of `app.yml`, `kustomization.yml`, `deployment.yml`, and `gatus.yml`, with optional secret mappings. `apps/consignment-app` is the closest custom-container example, while `apps/linkding` and `apps/mealie` establish the PVC, Pocket ID, and BitwardenSecret patterns.
- `app-pod-hardening` runs the first container as UID/GID 1000 with `fsGroup: 1000`, a read-only root filesystem, no privilege escalation, and all capabilities dropped. `app-tmp-dirs` supplies the standard writable scratch mounts. `storage-home-drone-03` pins the pod before the `zfs-local` WaitForFirstConsumer claim is provisioned.
- Tailscale routing uses a plain Ingress with `ingress-proxy-group` and `tag:apps`. Pocket ID discovery is available at `https://idp.beaver-cloud.ts.net/.well-known/openid-configuration`, and its metadata supports authorization code flow with S256 PKCE and the `openid profile email` scopes.
- A new namespace needs an out-of-band copy of `default/bw-auth-token`. The cluster's read-only BSM machine account can synchronize existing entries but cannot create the Pocket ID client or BSM entries; those are administrator prerequisites.
- Upstream documents one static Go process on port 8080, embedded migrations, SQLite at `/data/macro-tracker.db`, a public `/healthz`, and required OIDC/public-URL environment. The image defaults to UID/GID 10001, but the binary has no CGO or init-script dependency on that numeric identity.
- `skopeo inspect --no-creds` verified that `ghcr.io/kevindurb/macro-tracker:v0.1.0` is anonymously pullable as an AMD64 image at digest `sha256:6903a03a9bbaa1330e4d1928e4bbabc18777fdb90f6d1bdeb03de72cf281ff81`. No GHCR pull Secret is needed.

## Goals / Non-Goals

**Goals:**

- Fit the existing app template and shared components rather than introducing a new deployment pattern.
- Make first startup deterministic: the OIDC client, BSM entries, and namespace token exist before the application pod is expected to become ready.
- Keep one SQLite writer on one node, with all durable state confined to `/data`.
- Make rendered manifests sufficient to verify routing, hardening, secret references, probes, and update behavior.

**Non-Goals:**

- Zero-downtime upgrades, multiple replicas, shared database infrastructure, or automatic failover between nodes.
- Runtime configuration of individual users' Mealie connections or migration of nutrition data from another service.
- New network segmentation, public exposure, image-building work, or changes to the upstream application's authentication/data model.

## Decisions

### Standard single-app Kustomize root

Create `apps/macro-tracker` with the repository template (or `just tmpl apps macro-tracker`) and retain its naming, labels, namespace Pod Security metadata, automated self-healing sync, and `prune: false`. The Kustomization includes `deployment.yml` and `oidc-bitwarden-secret.yml`, plus these components in order:

1. `storage-home-drone-03`
2. `app-pod-hardening`
3. `app-tmp-dirs`

Register `./macro-tracker/app.yml` in `apps/kustomization.yml`. Add the 1 GiB claim to the drone-03 personal-app entry in `docs/storage-placement.md`; no storage architecture documentation needs a structural rewrite.

Alternatives considered: a Helm chart or a separate Application for the secret would add machinery without improving this one-process deployment. Leaving the workload unpinned would let WaitForFirstConsumer choose an arbitrary app node and make storage placement unpredictable.

### One pinned AMD64 container and one SQLite writer

Use `ghcr.io/kevindurb/macro-tracker:v0.1.0@sha256:6903a03a9bbaa1330e4d1928e4bbabc18777fdb90f6d1bdeb03de72cf281ff81`, `replicas: 1`, and `strategy.type: Recreate`. Name the container and port `app` and `http`, use container port 8080, and start with 64 MiB memory request and 256 MiB limit, adjusting only from observed use. The tag preserves human-readable release intent while the digest makes the deployed artifact immutable and lets the existing Renovate configuration manage updates.

`Recreate` is required even on one node: a rolling update can briefly create a second pod against the RWO claim, causing either a multi-attach stall or unsupported concurrent SQLite access. The accepted cost is a short outage during upgrades and rescheduling.

Alternatives considered: `latest` without a digest (non-reproducible), a StatefulSet (no benefit for one Deployment-style app), and a separate PostgreSQL service (contrary to the upstream single-process SQLite design).

### Persistent `/data` on drone-03

Declare `data` as a 1 GiB ReadWriteOnce PVC using `zfs-local`, mount it at `/data`, and leave `DATABASE_PATH` at the image default `/data/macro-tracker.db`. The same mount holds the database and its `-wal`/`-shm` files. The storage pin and claim land in the same revision, so initial provisioning occurs on drone-03.

Keep the shared hardening component's UID/GID and `fsGroup` of 1000 rather than overriding them to the image's 10001. Kubernetes volume ownership preparation gives the pod's group write access, while the static Go process does not need a passwd entry or runtime user switching. First-boot verification must explicitly prove database creation and a subsequent write; if that fails, the local fix is to align the pod and `fsGroup` to 10001, not to make the root filesystem writable or run as root.

A 1 GiB claim is ample for a new personal SQLite database and is expandable under the verified `zfs-local` setup. NFS is rejected for database latency and locking semantics; an emptyDir would lose all application state.

### Native Pocket ID OIDC with two BSM-mapped values

Set these ordinary environment values directly on the Deployment:

- `PUBLIC_URL=https://macro-tracker.beaver-cloud.ts.net`
- `OIDC_DISCOVERY_URL=https://idp.beaver-cloud.ts.net/.well-known/openid-configuration`
- `TZ=America/Denver` for consistency with other app manifests; each workspace's own timezone remains an application setting.

Use `envFrom.secretRef.name: macro-tracker-oidc` for `OIDC_CLIENT_ID` and `OIDC_CLIENT_SECRET`. The `BitwardenSecret` has `metadata.name: oidc` but `spec.secretName: macro-tracker-oidc`, because namePrefix does not rewrite `spec.secretName`. It maps exactly two administrator-created BSM entries named:

- `macro-tracker/macro-tracker-oidc/OIDC_CLIENT_ID`
- `macro-tracker/macro-tracker-oidc/OIDC_CLIENT_SECRET`

Their actual BSM UUIDs are recorded in the manifest during implementation; placeholders must not be synced. Set `onlyMappedSecrets: true` and reference `bw-auth-token` key `token` exactly as existing apps do.

Before first sync, an administrator creates a confidential Pocket ID client named Macro Tracker, registers only `https://macro-tracker.beaver-cloud.ts.net/auth/oidc/callback`, grants the required OIDC scopes, and assigns the intended user group. Automatic workspace provisioning is safe only because that provider-side assignment is the admission boundary. No oauth2-proxy, local password mode, dynamic registration, or additional identity service is introduced.

Alternatives considered: putting the non-secret client ID directly in the Deployment (workable, but keeping the pair together matches Linkding and simplifies client replacement); committing a SealedSecret (explicitly disallowed by the current secrets policy); and deployment-time Mealie credentials (unnecessary because Mealie is a per-user optional integration).

### Namespace token bootstrap precedes workload readiness

Create the `macro-tracker` namespace and copy `default/bw-auth-token` into it using the pipeline in `docs/secrets.md`, without printing or committing the token, before enabling the child Application's first sync. Argo CD subsequently adopts the existing namespace and applies its managed Pod Security labels through `CreateNamespace=true` and `managedNamespaceMetadata`.

This avoids a predictable first-sync race in which the BitwardenSecret cannot authenticate and the Deployment starts without required OIDC values. Letting Argo create the namespace first and copying the token afterward is a valid recovery path, but is not the planned order because it produces avoidable failed reconciliation and pod startup.

### Tailscale Ingress and health endpoint share the same Service

The ClusterIP Service exposes port 80 as `http`, targeting container port `http`. A plain Tailscale Ingress uses the shared `ingress-proxy-group`, `tag:apps`, and `tls.hosts: [macro-tracker]`, producing the public-to-the-tailnet origin `https://macro-tracker.beaver-cloud.ts.net`. There is no Funnel annotation, hostNetwork, hostPort, LoadBalancer, HTTPRoute, or Gateway.

Use upstream's unauthenticated `/healthz` for startup, readiness, and liveness probes. A startup probe with up to five minutes of allowance covers image pull, migrations, and OIDC discovery without letting a broken process receive readiness traffic. Gatus checks `http://macro-tracker-app-service.macro-tracker/healthz` for status 200, avoiding the expected OIDC redirect on `/` and avoiding dependence on tailnet ingress for the basic application-health signal.

Alternatives considered: probing `/` (would conflate a sign-in redirect with health) and checking the external tailnet URL (would mix proxy/DNS failures into the basic process check).

## Risks / Trade-offs

- **Pocket ID is a startup dependency** → Prepare and verify discovery before deployment; startup probes keep the pod unready and restart it after repeated failure. An IdP outage also prevents new sign-ins, while already-running local sessions remain application-managed.
- **The standard component overrides upstream UID 10001 to 1000** → Verify the rendered `fsGroup`, database creation, a real journal write, and pod recreation. If permissions fail, consistently override UID/GID/fsGroup to 10001 rather than relaxing hardening.
- **One replica means planned and node-failure downtime** → Accept for this private single-writer workload. The node-local PV returns on drone-03; replication does not make the RWO volume concurrently attachable elsewhere.
- **SQLite contains sessions and optional plaintext Mealie tokens** → Keep the volume access restricted to this non-root workload and existing storage administration paths. Do not expose `/data` through another container or NFS share; managed encryption remains an upstream follow-up.
- **A bad OIDC or BSM prerequisite can block all application startups** → Tasks gate deployment on a synchronized `macro-tracker-oidc` Secret with the expected two keys, without reading or logging values. Keep raw values only in the administrator's Pocket ID/BSM flows.
- **Image releases are currently AMD64-only** → Pin on the matching drone-03 architecture and re-check registry architecture during upgrades. A future non-AMD64 placement requires upstream multi-architecture publishing first.
- **A rollback may cross an embedded schema migration** → Back up the SQLite volume before upgrades. Prefer rolling forward; restore a database compatible with an older image rather than blindly running that image against a newer schema.
- **Prune is disabled** → Removing the Git resource does not delete live state. Retirement requires manual Application cleanup and an explicit decision to preserve or destroy the namespace and PVC.

## Migration Plan

1. Verify the `v0.1.0` digest and architecture, create the Pocket ID client and allowed-group assignment, create both BSM entries, and capture only their UUIDs for the mapping.
2. Create the namespace and copy its BSM bootstrap token from `default` using the documented no-output pipeline.
3. Land and sync the manifests. Confirm `macro-tracker-oidc` synchronizes before treating pod startup failures as application defects; Argo creates the PVC, Deployment, Service, Ingress, and Gatus ConfigMap.
4. Verify `/healthz`, a complete Pocket ID sign-in, creation of a nutrient/meal/journal entry, and persistence across an intentional pod deletion. Confirm the PVC and pod are on drone-03 and the tailnet device has no Funnel exposure.
5. For rollback of the initial deployment, remove the parent resource line and manually delete the Argo CD Application while retaining the namespace and PVC by default. For later release rollback, use a compatible database backup and the previous tag-plus-digest together; do not assume embedded migrations are reversible.

## Open Questions

None that affect the requirements, approach, or task breakdown. Resource sizing and future Mealie use can be adjusted from runtime observation without changing this design.
