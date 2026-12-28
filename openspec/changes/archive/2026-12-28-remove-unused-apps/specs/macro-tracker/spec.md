# Spec Delta

## REMOVED Requirements

### Requirement: GitOps-managed application lifecycle

The cluster SHALL reconcile Macro Tracker from this repository as an Argo CD application, using an immutable versioned container reference and one application replica.

**Reason**: Macro Tracker is being retired entirely; there is no application left for Argo CD to reconcile.

**Migration**: Delete the `macro-tracker` Argo CD Application and the `apps/macro-tracker/` Kustomize root; Git no longer references the app. There is no replacement service.

#### Scenario: A repository revision is synchronized

- **WHEN** Argo CD synchronizes a revision containing this removal
- **THEN** no `macro-tracker` Application or workload is recreated from Git

#### Scenario: A running workload drifts from the desired revision

- **WHEN** the retirement has been published
- **THEN** no Macro Tracker workload exists anywhere in the cluster and there is nothing to self-heal

### Requirement: Tailnet-only web access

Users SHALL reach Macro Tracker at `https://macro-tracker.beaver-cloud.ts.net` through Tailscale HTTPS ingress, and the service MUST NOT expose a public internet or LoadBalancer listener.

**Reason**: The service is being retired; its tailnet endpoint is being withdrawn, not re-exposed.

**Migration**: The `macro-tracker.beaver-cloud.ts.net` hostname stops resolving once the Tailscale Ingress is deleted. Users have no Macro Tracker replacement; browser bookmarks will fail.

#### Scenario: A tailnet user opens the application

- **WHEN** a tailnet user opens `https://macro-tracker.beaver-cloud.ts.net` after retirement
- **THEN** the request does not reach any Macro Tracker service

#### Scenario: The deployment is checked for public exposure

- **WHEN** the cluster's Ingresses are inspected after retirement
- **THEN** no Ingress routes to a Macro Tracker Service

### Requirement: Pocket ID authentication and workspace admission

Application pages SHALL require OIDC authentication through `https://idp.beaver-cloud.ts.net`, with provider-side client assignment controlling which identities may receive automatically provisioned workspaces.

**Reason**: The application is being deleted; the requirement no longer applies to any running system.

**Migration**: The `macro-tracker` Pocket ID client is deleted as part of the removal, so issuance for it stops entirely.

#### Scenario: An anonymous user requests an application page

- **WHEN** anyone requests a Macro Tracker page after retirement
- **THEN** no Pocket ID authorization flow is initiated and no session is issued

#### Scenario: An admitted identity completes sign-in

- **WHEN** the Macro Tracker client no longer exists in Pocket ID
- **THEN** Pocket ID cannot issue tokens for it and no workspace can be opened or created

### Requirement: Durable nutrition and session data

The SQLite database, including user workspaces, meals, goals, journal history, sessions, and optional Mealie metadata, SHALL persist on a node-local volume at `/data` across application pod replacement.

**Reason**: The durable state is being explicitly destroyed; the user approved deletion of the PVC and its `Delete`-reclaim zvol.

**Migration**: The `macro-tracker-data` PVC is deleted as part of the retirement; its PV reclaim policy is `Delete`, so the backing zvol and all stored workspaces, meals, goals, journal history, sessions, and Mealie metadata are destroyed. There is no restore path except from an external backup, if one was ever taken.

#### Scenario: The application pod is replaced

- **WHEN** no pod and no PVC exist after retirement
- **THEN** there is no volume to re-mount and no nutrition data to restore

### Requirement: Single-writer rollout behavior

The deployment SHALL use one replica and a `Recreate` rollout strategy so two application pods cannot concurrently attach and write the ReadWriteOnce SQLite volume.

**Reason**: No deployment exists after retirement.

**Migration**: None; the `Recreate` deployment is deleted with the application.

#### Scenario: A new image is rolled out

- **WHEN** no image is ever rolled out again
- **THEN** no rollout strategy is evaluated and no SQLite writer exists

### Requirement: Runtime hardening

The application SHALL run as a non-root user with a read-only root filesystem, privilege escalation disabled, and all Linux capabilities dropped; only declared persistent and ephemeral volumes SHALL be writable.

**Reason**: The hardened pod is being removed along with the application.

**Migration**: None; the hardened workload ceases to exist.

#### Scenario: The rendered pod security settings are inspected

- **WHEN** the rendered output of the repository is inspected after retirement
- **THEN** it contains no Macro Tracker pod or security-context requirements

### Requirement: Credentials remain outside Git

The OIDC client ID and secret SHALL be delivered through the existing Bitwarden Secrets Manager integration, and neither those values nor the machine-account bootstrap token SHALL appear in repository content.

**Reason**: The credential has no consumer after retirement; retaining it would leave a live secret with no owner.

**Migration**: The `macro-tracker/*` BSM entries (OIDC client ID/secret) are deleted and the `macro-tracker` Pocket ID client is deleted. The namespace's `bw-auth-token` copy is removed with the namespace. No Macro Tracker credential remains valid.

#### Scenario: The application consumes its OIDC configuration

- **WHEN** the BitwardenSecret has been deleted and no pod runs
- **THEN** no BSM entry is consumed; the former entries no longer exist

#### Scenario: Repository and namespace bootstrap are reviewed

- **WHEN** the repository is inspected after retirement
- **THEN** it contains no Macro Tracker credentials and no live namespace bootstrap token

### Requirement: Health is observable without authentication

The application SHALL expose `/healthz` for unauthenticated Kubernetes and Gatus checks, returning success only while the process can serve requests and revealing no private data.

**Reason**: No application exists to probe after retirement.

**Migration**: The Gatus check and the pod's probes are removed with the application; Gatus stops reporting on `macro-tracker` entirely.

#### Scenario: A healthy instance is monitored

- **WHEN** Gatus evaluates its configuration after retirement
- **THEN** no Macro Tracker endpoint is configured and no status is reported for the service
