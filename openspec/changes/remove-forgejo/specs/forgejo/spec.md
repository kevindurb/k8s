# Delta for forgejo

## REMOVED Requirements

### Requirement: Tailnet-only reachability
**Reason**: The forgejo instance is decommissioned; there is no forge UI, HTTPS git endpoint, or SSH endpoint to reach.
**Migration**: All repositories live on GitHub. Access git and the web UI via github.com over HTTPS/SSH as for any GitHub repo.

### Requirement: Single sign-on via pocket-id
**Reason**: The forgejo OIDC client in pocket-id is removed with the instance; no forge remains to authenticate against.
**Migration**: GitHub authentication (SSH keys / PATs / web session) replaces pocket-id for all repository access. The pocket-id `forgejo` client is deleted.

### Requirement: Repositories are private by default and mirrorable
**Reason**: Forgejo is removed; its privacy and mirroring behavior no longer exists.
**Migration**: The previously mirrored `dotfiles` repo is canonical on GitHub. New repos (`macro-tracker`, `todo`, `tsbrowser`) are created private on GitHub. The forgejo→GitHub mirror is retired; GitHub is the only canonical remote.

### Requirement: Migration completeness
**Reason**: Historical record of the tsgit→forgejo migration; the forgejo instance it certifies is being shut down.
**Migration**: None needed; `dotfiles` full history is verified present on GitHub by this change's verification step.

### Requirement: Forge data durability
**Reason**: The forgejo PVC and its replication are removed with the instance.
**Migration**: Git data now lives under GitHub's durability model. All refs are verified pushed to GitHub before the PVC is deleted.

### Requirement: Repository creation on first push
**Reason**: Push-to-create was a forgejo convenience; GitHub has no equivalent by design (repos are created explicitly, then pushed).
**Migration**: Create the repository on GitHub (`gh repo create`) before the first push.
