# Macro Tracker Specification

## Purpose

Provide Macro Tracker as a private, GitOps-managed homelab service with durable nutrition data, Pocket ID sign-in, and tailnet-only access.

## Requirements

### Requirement: GitOps-managed application lifecycle

The cluster SHALL reconcile Macro Tracker from this repository as an Argo CD application, using an immutable versioned container reference and one application replica.

#### Scenario: A repository revision is synchronized

- **WHEN** Argo CD synchronizes a revision containing the Macro Tracker application
- **THEN** it creates or updates the `macro-tracker` namespace and all service resources without a manual manifest apply
- **AND** exactly one application pod runs the version and digest declared in that revision

#### Scenario: A running workload drifts from the desired revision

- **WHEN** a managed workload field is changed outside Git
- **THEN** Argo CD self-healing restores the field declared by the repository
- **AND** pruning remains disabled so a sync cannot implicitly delete the application's persistent state

### Requirement: Tailnet-only web access

Users SHALL reach Macro Tracker at `https://macro-tracker.beaver-cloud.ts.net` through Tailscale HTTPS ingress, and the service MUST NOT expose a public internet or LoadBalancer listener.

#### Scenario: A tailnet user opens the application

- **WHEN** an authorized tailnet peer opens the Macro Tracker HTTPS origin
- **THEN** the shared Tailscale ingress routes the request to the application Service
- **AND** the externally visible origin matches the configured public URL

#### Scenario: The deployment is checked for public exposure

- **WHEN** the rendered Service and Ingress resources are inspected
- **THEN** the web Service is cluster-internal and the Ingress uses the Tailscale class without Funnel
- **AND** no HTTPRoute, Gateway, host port, or public load balancer exposes the application

### Requirement: Pocket ID authentication and workspace admission

Application pages SHALL require OIDC authentication through `https://idp.beaver-cloud.ts.net`, with provider-side client assignment controlling which identities may receive automatically provisioned workspaces.

#### Scenario: An anonymous user requests an application page

- **WHEN** a browser without a Macro Tracker session requests a protected page with GET or HEAD
- **THEN** it is redirected through the Pocket ID authorization flow using the confidential client and `openid profile email` scopes
- **AND** the registered callback is `https://macro-tracker.beaver-cloud.ts.net/auth/oidc/callback`

#### Scenario: An admitted identity completes sign-in

- **WHEN** Pocket ID admits an identity assigned to the Macro Tracker client and returns a valid authorization response
- **THEN** Macro Tracker establishes its own session and opens or creates that identity's independent workspace
- **AND** the stable issuer and subject identify the workspace rather than its mutable email address

#### Scenario: Provider discovery is unavailable at startup

- **WHEN** the application starts without reachable or valid Pocket ID discovery metadata
- **THEN** it does not report ready or serve apparently usable protected pages with broken authentication
- **AND** restoring valid discovery allows the workload to recover through its normal restart behavior

### Requirement: Durable nutrition and session data

The SQLite database, including user workspaces, meals, goals, journal history, sessions, and optional Mealie metadata, SHALL persist on a node-local volume at `/data` across application pod replacement.

#### Scenario: The application pod is replaced

- **WHEN** a user has saved nutrition data and the application pod is deleted and recreated
- **THEN** the replacement pod mounts the same database volume on drone-03
- **AND** the previously saved workspace, meals, goals, and journal entries remain available

#### Scenario: Database migrations run on a persistent volume

- **WHEN** a new application version starts against the existing volume
- **THEN** its embedded migrations apply to the persistent database without an initialization container
- **AND** SQLite WAL sidecars remain on the same persistent filesystem as the database

### Requirement: Single-writer rollout behavior

The deployment SHALL use one replica and a `Recreate` rollout strategy so two application pods cannot concurrently attach and write the ReadWriteOnce SQLite volume.

#### Scenario: A new image is rolled out

- **WHEN** Argo CD applies a revision with a different application image
- **THEN** the old pod is terminated before its replacement is created
- **AND** no rolling-update overlap introduces a second SQLite writer or a volume multi-attach conflict

### Requirement: Runtime hardening

The application SHALL run as a non-root user with a read-only root filesystem, privilege escalation disabled, and all Linux capabilities dropped; only declared persistent and ephemeral volumes SHALL be writable.

#### Scenario: The rendered pod security settings are inspected

- **WHEN** the Macro Tracker Deployment is rendered
- **THEN** its pod and container enforce non-root execution, a read-only root filesystem, disabled privilege escalation, and dropped capabilities
- **AND** the namespace retains baseline enforcement with restricted warning and audit policies

#### Scenario: The process needs temporary or durable storage

- **WHEN** the application writes runtime temporary files or its database
- **THEN** temporary writes use declared ephemeral mounts and durable writes use `/data`
- **AND** no host path or privileged container is introduced

### Requirement: Credentials remain outside Git

The OIDC client ID and secret SHALL be delivered through the existing Bitwarden Secrets Manager integration, and neither those values nor the machine-account bootstrap token SHALL appear in repository content.

#### Scenario: The application consumes its OIDC configuration

- **WHEN** the BitwardenSecret has synchronized successfully and the application pod starts
- **THEN** the pod receives exactly the mapped `OIDC_CLIENT_ID` and `OIDC_CLIENT_SECRET` keys from `macro-tracker-oidc`
- **AND** non-secret discovery and public URL settings remain ordinary environment configuration

#### Scenario: Repository and namespace bootstrap are reviewed

- **WHEN** the new namespace is prepared and the committed mapping is inspected
- **THEN** the namespace's `bw-auth-token` is copied from the established source without printing its value
- **AND** Git contains only BSM entry UUIDs and Secret references, never raw OIDC or machine-token values

### Requirement: Health is observable without authentication

The application SHALL expose `/healthz` for unauthenticated Kubernetes and Gatus checks, returning success only while the process can serve requests and revealing no private data.

#### Scenario: A healthy instance is monitored

- **WHEN** startup, readiness, liveness, or Gatus requests target `/healthz`
- **THEN** a healthy application returns HTTP 200 with its minimal health response
- **AND** Gatus reports the Macro Tracker endpoint as healthy through the in-cluster Service

#### Scenario: The application becomes unresponsive

- **WHEN** the application stops answering its health endpoint beyond the configured thresholds
- **THEN** the liveness probe restarts the container
- **AND** Gatus reports the failed check rather than treating an authentication redirect as health
