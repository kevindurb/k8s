# Spec Delta

## Purpose

Defines the homelab's automated ebook and audiobook acquisition path: a monitored Bindery instance that finds, downloads, imports and files books and audiobooks, reachable only from the tailnet, authenticated via the cluster's identity provider, and wired into the existing Calibre library.

## ADDED Requirements

### Requirement: Bindery is deployed as a managed cluster application
The system SHALL run Bindery as an Argo CD-managed application in its own namespace, following the repo's standard app layout (Kustomize root, `app.yml`, gatus check), and it SHALL recover automatically from pod or node failure without manual intervention.

#### Scenario: Pod is rescheduled
- **WHEN** the bindery pod terminates or its node is drained
- **THEN** the scheduler places it on another node and its service resumes serving without manual action

#### Scenario: Configuration drift
- **WHEN** someone mutates the live Deployment directly
- **THEN** Argo CD self-heals it back to the git-declared state

### Requirement: Bindery is reachable only on the tailnet
The system SHALL expose Bindery only through the Tailscale ingress at `https://bindery.beaver-cloud.ts.net`, with no public internet exposure, and SHALL serve it with TLS from the Tailscale operator.

#### Scenario: Access from the tailnet
- **WHEN** a tailnet user browses to `https://bindery.beaver-cloud.ts.net`
- **THEN** they reach Bindery over TLS

#### Scenario: No public exposure
- **WHEN** a client outside the tailnet attempts to reach the service
- **THEN** there is no route to Bindery other than through the tailnet ingress

### Requirement: Sign-in is via PocketID OIDC
The system SHALL authenticate interactive users through the cluster's PocketID identity provider using OpenID Connect. The OIDC client secret SHALL be delivered from Bitwarden Secrets Manager, never committed to git. Local-password login MAY remain enabled during initial rollout.

#### Scenario: OIDC login
- **WHEN** a household member selects "Sign in with PocketID" and authenticates with PocketID
- **THEN** Bindery establishes a session for them without asking for a Bindery-local password

#### Scenario: Secret material stays out of git
- **WHEN** the repository is inspected (including history of this change)
- **THEN** the OIDC client secret appears nowhere; only a BitwardenSecret reference is committed

### Requirement: Books and audiobooks land in managed library roots on shared storage
Bindery SHALL import ebooks under `/media/Books` and audiobooks under `/media/Audiobooks` on the shared `/media` NFS export, and SHALL NOT write into the Calibre library tree (`/media/eBooks`) or qBittorrent's download tree other than reading completed downloads.

#### Scenario: Ebook import
- **WHEN** an ebook download completes and passes Bindery's checks
- **THEN** the file is placed under `/media/Books` on the NAS, not under `/media/eBooks`

#### Scenario: Audiobook import
- **WHEN** an audiobook download completes and passes Bindery's checks
- **THEN** the file is placed under `/media/Audiobooks` on the NAS

### Requirement: Downloads flow through the shared, VPN-confined qBittorrent
Bindery SHALL acquire torrents exclusively through the existing qBittorrent instance using a dedicated `bindery` category saving to `/media/Downloads/bindery`, so book traffic inherits the same Mullvad confinement as the rest of the *arr stack.

#### Scenario: Download dispatched
- **WHEN** Bindery sends a release to qBittorrent
- **THEN** the torrent lands in the `bindery` category under `/media/Downloads/bindery` and traffic egresses via the Mullvad tunnel like other *arr traffic

#### Scenario: Import path is self-contained
- **WHEN** Bindery imports a completed book
- **THEN** source and destination both live on the `/media` export and the import does not depend on any other mount namespace being correct

### Requirement: Indexers come from Prowlarr
Bindery SHALL obtain its Newznab/Torznab indexers from the existing Prowlarr instance via sync rather than independently maintained per-app indexer definitions.

#### Scenario: Indexer sync
- **WHEN** an indexer is added or updated in Prowlarr for book categories and synced to Bindery
- **THEN** Bindery searches use that indexer without editing Bindery's indexer list by hand

### Requirement: Imported ebooks become visible in Calibre
Bindery SHALL register each imported ebook with the Calibre library (via the Bindery Bridge plugin or `calibredb`) so it appears in Calibre and Calibre-web without manual import.

#### Scenario: Ebook appears in Calibre
- **WHEN** Bindery imports an ebook
- **THEN** the corresponding Calibre library gains the book (or the ebook is queued for registration if Calibre is temporarily unavailable, and delivered on recovery)

#### Scenario: Audiobooks are not registered
- **WHEN** Bindery imports an audiobook
- **THEN** no Calibre registration is attempted (Calibre handoff is ebooks only)

### Requirement: The service is monitored
The system SHALL have a Gatus health check for Bindery wired into the cluster's status page like every other app.

#### Scenario: Unhealthy instance reported
- **WHEN** Bindery stops answering its health endpoint
- **THEN** the Gatus check reports it down

#### Scenario: Healthy instance reported
- **WHEN** Bindery is running normally
- **THEN** the Gatus check reports it healthy
