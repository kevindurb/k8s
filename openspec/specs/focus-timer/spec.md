# focus-timer Specification

## Purpose
Provide the Focus Timer as a private, GitOps-managed homelab service: a server-authoritative multi-user timer with Pocket ID sign-in, durable per-account state, optional Todoist timeboxing, and web push, reachable only from the tailnet.

## Requirements

### Requirement: GitOps-managed application lifecycle

The cluster SHALL reconcile Focus Timer from this repository as an Argo CD application with an immutable pinned image reference and exactly one replica.

#### Scenario: A repository revision is synchronized

- **WHEN** Argo CD synchronizes a revision containing the Focus Timer application
- **THEN** it creates or updates the `focus-timer` namespace and all service resources without a manual manifest apply
- **AND** exactly one application pod runs the image version and digest declared in that revision

#### Scenario: A running workload drifts from the desired revision

- **WHEN** a managed workload field is changed outside Git
- **THEN** Argo CD self-healing restores the field declared by the repository
- **AND** pruning remains disabled so a sync cannot implicitly delete the application's persistent state

### Requirement: Tailnet-only web access

Users SHALL reach Focus Timer at `https://focus-timer.beaver-cloud.ts.net` through the Tailscale HTTPS ingress, and the service MUST NOT expose a public internet or LoadBalancer listener.

#### Scenario: A tailnet user opens the application

- **WHEN** an authorized tailnet peer opens the Focus Timer HTTPS origin
- **THEN** the shared Tailscale ingress routes the request to the application Service over TLS
- **AND** the origin the application believes it is served from matches its configured public URL

#### Scenario: The deployment is checked for public exposure

- **WHEN** the rendered Service and Ingress resources are inspected
- **THEN** the web Service is cluster-internal and the Ingress uses the Tailscale class without Funnel
- **AND** no HTTPRoute, Gateway, host port, or public load balancer exposes the application

### Requirement: Sign-in is delegated to Pocket ID

Interactive access SHALL require authentication through the cluster's Pocket ID OIDC provider (`https://idp.beaver-cloud.ts.net`), and the application MUST NOT offer local password login.

#### Scenario: An anonymous user requests the application

- **WHEN** a browser without a Focus Timer session requests the application shell or any API route
- **THEN** it is redirected through the Pocket ID authorization-code flow with PKCE, reaching `https://focus-timer.beaver-cloud.ts.net/auth/callback` on return
- **AND** a successful exchange establishes an `HttpOnly; Secure` session cookie for that identity

#### Scenario: An identity is not admitted

- **WHEN** Pocket ID does not authorize the identity for the Focus Timer client, or the token fails the configured group/email allow-list
- **THEN** no application session is created and no timer state is exposed

#### Scenario: The provider is unreachable at startup

- **WHEN** the application starts without reachable Pocket ID discovery metadata
- **THEN** the process reports its configuration error and exits instead of serving broken authentication

### Requirement: Timer sessions are server-authoritative

An active timer session SHALL be owned by the server, not the browser, so its end instant is fixed at start and holds regardless of connected clients or process restarts.

#### Scenario: All browsers are closed mid-session

- **WHEN** a user starts a session and closes every browser tab
- **THEN** the server finalizes the session at its computed end instant without a client connection
- **AND** the completed session appears in that account's history

#### Scenario: The pod restarts mid-session

- **WHEN** the application pod is replaced while a session is active
- **THEN** after restart the same start and end instants are reported for that session
- **AND** no duplicate completion is recorded

#### Scenario: A client's clock is wrong

- **WHEN** a device with skewed time reads application state
- **THEN** the response carries the server's current time and the countdown renders consistently with other devices

### Requirement: One active session per account

Each account SHALL have at most one active session, and starting a new one SHALL abandon the previous session rather than run two.

#### Scenario: A second session is started

- **WHEN** a user with an active session starts another
- **THEN** the previously active session is abandoned and the new session becomes the single active one

#### Scenario: A conflicting start is rejected

- **WHEN** a client attempts to create a concurrent active session for the same account without replacing it
- **THEN** the request is rejected as a conflict and the existing session is left untouched

### Requirement: Durable per-user state

The application's SQLite database SHALL persist on a node-local volume mounted at `/data` across pod replacement, holding accounts, session history, encrypted Todoist tokens, and push subscriptions.

#### Scenario: The application pod is replaced

- **WHEN** the pod is deleted and recreated
- **THEN** the replacement mounts the same volume on the same node
- **AND** prior accounts, session history, Todoist linkage, and push subscriptions remain available

#### Scenario: A new image rolls out

- **WHEN** a revision declares a different image
- **THEN** the old pod terminates before its replacement starts so only one process writes the ReadWriteOnce volume

### Requirement: Runtime hardening

The application pod SHALL run non-root with a read-only root filesystem, privilege escalation disabled, and all Linux capabilities dropped, with only the declared data volume and ephemeral mounts writable.

#### Scenario: The rendered pod security settings are inspected

- **WHEN** the Focus Timer Deployment is rendered
- **THEN** its pod and container enforce non-root execution, a read-only root filesystem, disabled privilege escalation, and dropped capabilities
- **AND** the namespace retains baseline enforcement with restricted warning and audit policies

### Requirement: Credentials remain outside Git

Pocket ID client credentials, the session-cookie key, the Todoist token encryption key, Todoist OAuth credentials, and VAPID keys SHALL be delivered from Bitwarden Secrets Manager, and neither those values nor the machine-account bootstrap token SHALL appear in repository content.

#### Scenario: The pod consumes its secrets

- **WHEN** the BitwardenSecret has synchronized successfully and the application pod starts
- **THEN** the pod receives exactly the mapped keys for OIDC, session, Todoist, and VAPID configuration
- **AND** non-secret settings such as the public URL, issuer URL, timezone, and listen address remain ordinary environment configuration

#### Scenario: Repository and namespace bootstrap are reviewed

- **WHEN** the new namespace is prepared and the committed mapping is inspected
- **THEN** the namespace's `bw-auth-token` is copied from the established source without printing its value
- **AND** Git contains only BSM entry UUIDs and Secret references, never raw credential values

### Requirement: Todoist integration degrades safely

Per-user Todoist access SHALL be optional and its access tokens SHALL be stored encrypted at rest; a revoked or rejected token MUST NOT block timer use.

#### Scenario: A user connects Todoist

- **WHEN** a signed-in user completes the Todoist OAuth flow
- **THEN** the account's tokens are stored encrypted and task listing, timeboxing, and write-back on session completion become available
- **AND** tokens are never returned to clients

#### Scenario: Todoist rejects the stored token

- **WHEN** Todoist answers with an authentication failure
- **THEN** the account is marked disconnected and the UI offers a reconnect
- **AND** existing local sessions are preserved and timer functionality continues

### Requirement: Health is observable without authentication

The application SHALL expose `/healthz` for unauthenticated probes and monitoring, returning success only while the database answers and revealing no private data.

#### Scenario: A healthy instance is monitored

- **WHEN** startup, readiness, liveness, or Gatus requests target `/healthz`
- **THEN** a healthy instance returns HTTP 200 and Gatus reports the endpoint healthy through the in-cluster Service

#### Scenario: The database is unavailable

- **WHEN** the database cannot be reached
- **THEN** `/healthz` stops returning success so the probe restarts the container and Gatus reports the failure
