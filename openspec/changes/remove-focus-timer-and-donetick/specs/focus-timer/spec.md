# Spec Delta

## REMOVED Requirements

### Requirement: GitOps-managed application lifecycle

The cluster SHALL reconcile Focus Timer from this repository as an Argo CD application with an immutable pinned image reference and exactly one replica.

**Reason**: The Focus Timer service is being retired entirely; there is no application left for Argo CD to reconcile.

**Migration**: Delete the `focus-timer` Argo CD Application and the `apps/focus-timer/` Kustomize root; Git no longer references the app. There is no replacement service.

#### Scenario: A repository revision is synchronized

- **WHEN** Argo CD synchronizes a revision containing this removal
- **THEN** no `focus-timer` Application or workload is recreated from Git

#### Scenario: A running workload drifts from the desired revision

- **WHEN** the retirement has been published
- **THEN** no Focus Timer workload exists anywhere in the cluster and there is nothing to self-heal

### Requirement: Tailnet-only web access

Users SHALL reach Focus Timer at `https://focus-timer.beaver-cloud.ts.net` through the Tailscale HTTPS ingress, and the service MUST NOT expose a public internet or LoadBalancer listener.

**Reason**: The service is being retired; its tailnet endpoint is being withdrawn, not re-exposed.

**Migration**: The `focus-timer.beaver-cloud.ts.net` hostname stops resolving once the Tailscale Ingress is deleted. Users have no Focus Timer replacement; browser bookmarks will fail.

#### Scenario: A tailnet user opens the application

- **WHEN** a tailnet user opens `https://focus-timer.beaver-cloud.ts.net` after retirement
- **THEN** the request does not reach any Focus Timer service

#### Scenario: The deployment is checked for public exposure

- **WHEN** the cluster's Ingresses are inspected after retirement
- **THEN** no Ingress routes to a Focus Timer Service

### Requirement: Sign-in is delegated to Pocket ID

Interactive access SHALL require authentication through the cluster's Pocket ID OIDC provider (`https://idp.beaver-cloud.ts.net`), and the application MUST NOT offer local password login.

**Reason**: The application is being deleted; the requirement no longer applies to any running system.

**Migration**: The `focus-timer` Pocket ID client is deleted as part of the removal, so issuance for it stops entirely.

#### Scenario: An anonymous user requests the application

- **WHEN** anyone requests the retired Focus Timer origin
- **THEN** no Pocket ID authorization flow is initiated and no session is issued

#### Scenario: An identity is not admitted

- **WHEN** the `focus-timer` client no longer exists
- **THEN** Pocket ID cannot issue tokens for it and no Focus Timer session can be created

#### Scenario: The provider is unreachable at startup

- **WHEN** the application no longer runs
- **THEN** provider reachability is irrelevant; no Focus Timer process starts

### Requirement: Timer sessions are server-authoritative

An active timer session SHALL be owned by the server, not the browser, so its end instant is fixed at start and holds regardless of connected clients or process restarts.

**Reason**: No Focus Timer processes or sessions exist after retirement.

**Migration**: None; all server-side session state was stored in the deleted `focus-timer-data` volume.

#### Scenario: All browsers are closed mid-session

- **WHEN** the service has been removed
- **THEN** no server-side session exists to finalize

#### Scenario: The pod restarts mid-session

- **WHEN** the pod no longer exists
- **THEN** there is no session to report and no completion to record

#### Scenario: A client's clock is wrong

- **WHEN** no server exists to report `server_now`
- **THEN** no countdown renders; the requirement is moot

### Requirement: One active session per account

Each account SHALL have at most one active session, and starting a new one SHALL abandon the previous session rather than run two.

**Reason**: No accounts or sessions exist after retirement.

**Migration**: None; per-account state was destroyed with the `focus-timer-data` PVC.

#### Scenario: A second session is started

- **WHEN** no Focus Timer service is running
- **THEN** no session can be started

#### Scenario: A conflicting start is rejected

- **WHEN** no Focus Timer service is running
- **THEN** the conflict path no longer exists

### Requirement: Durable per-user state

The application's SQLite database SHALL persist on a node-local volume mounted at `/data` across pod replacement, holding accounts, session history, encrypted Todoist tokens, and push subscriptions.

**Reason**: The durable state is being explicitly destroyed; the user approved deletion of the PVC even though the volume held the only copy.

**Migration**: The `focus-timer-data` PVC is deleted as part of the retirement; its `Delete`-reclaim PV causes the backing zvol and all stored accounts, history, tokens, and subscriptions to be destroyed. There is no restore path except from an external backup, if one was ever taken.

#### Scenario: The application pod is replaced

- **WHEN** no pod and no PVC exist after retirement
- **THEN** there is no volume to re-mount and no state to restore

#### Scenario: A new image rolls out

- **WHEN** no image is ever rolled out again
- **THEN** no replacement pod writes to a ReadWriteOnce volume

### Requirement: Runtime hardening

The application pod SHALL run non-root with a read-only root filesystem, privilege escalation disabled, and all Linux capabilities dropped, with only the declared data volume and ephemeral mounts writable.

**Reason**: The hardened pod is being removed along with the application.

**Migration**: None; the hardened workload ceases to exist.

#### Scenario: The rendered pod security settings are inspected

- **WHEN** the rendered output of the repository is inspected after retirement
- **THEN** it contains no Focus Timer pod or security-context requirements

### Requirement: Credentials remain outside Git

Pocket ID client credentials, the session-cookie key, the Todoist token encryption key, Todoist OAuth credentials, and VAPID keys SHALL be delivered from Bitwarden Secrets Manager, and neither those values nor the machine-account bootstrap token SHALL appear in repository content.

**Reason**: The credentials have no consumer after retirement; retaining them would leave live secrets with no owner.

**Migration**: The `focus-timer/*` BSM entries (OIDC, session, token-encryption, Todoist, VAPID) are deleted, the Todoist OAuth app is deleted, and the Pocket ID `focus-timer` client is deleted. The namespace's `bw-auth-token` copy is removed with the namespace. No focus-timer credential remains valid.

#### Scenario: The pod consumes its secrets

- **WHEN** no pod runs
- **THEN** no BSM entry is consumed; the former entries are deleted

#### Scenario: Repository and namespace bootstrap are reviewed

- **WHEN** the repository is inspected after retirement
- **THEN** it contains no Focus Timer credentials and no live namespace bootstrap tokens

### Requirement: Todoist integration degrades safely

Per-user Todoist access SHALL be optional and its access tokens SHALL be stored encrypted at rest; a revoked or rejected token MUST NOT block timer use.

**Reason**: The integration no longer exists with the service.

**Migration**: The Todoist OAuth app is deleted and the encrypted token store is destroyed with the data volume. Users who connected Todoist must revoke the app from their Todoist account settings if it is still listed there.

#### Scenario: A user connects Todoist

- **WHEN** the Todoist OAuth app no longer exists
- **THEN** no new connection can be established

#### Scenario: Todoist rejects the stored token

- **WHEN** no tokens are stored anywhere after the volume is destroyed
- **THEN** there is nothing to reject and timer use is moot

### Requirement: Health is observable without authentication

The application SHALL expose `/healthz` for unauthenticated probes and monitoring, returning success only while the database answers and revealing no private data.

**Reason**: No application or database exists to probe after retirement.

**Migration**: The Gatus check and the pod's probes are removed with the application; Gatus stops reporting on `focus-timer` entirely.

#### Scenario: A healthy instance is monitored

- **WHEN** Gatus evaluates its configuration after retirement
- **THEN** no Focus Timer endpoint is configured and no status is reported for the service

#### Scenario: The database is unavailable

- **WHEN** the database no longer exists
- **THEN** no probe can report success or failure for it
