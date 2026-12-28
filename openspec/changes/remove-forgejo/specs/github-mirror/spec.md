# Delta for github-mirror

## REMOVED Requirements

### Requirement: Mirror runs as CI, not as a forgejo-side push mirror
**Reason**: The forgejo→GitHub mirror existed to keep GitHub as a read-only copy of forgejo content. GitHub becomes the canonical remote, so there is nothing to mirror.
**Migration**: None. The `.forgejo/workflows/mirror.yml` callers are deleted; pushes land directly on GitHub.

### Requirement: Authentication uses a short-lived GitHub App installation token
**Reason**: No mirror runs; there is no minting path to secure.
**Migration**: The `kevindurb-forgejo-mirror` GitHub App is uninstalled/deleted; `MIRROR_APP_CLIENT_ID` / `MIRROR_APP_PRIVATE_KEY` forgejo user secrets die with the instance.

### Requirement: The app holds least privilege
**Reason**: The app is deleted.
**Migration**: Verify the app no longer appears under GitHub → Settings → GitHub Apps after deletion.

### Requirement: What gets mirrored
**Reason**: Mirroring is retired wholesale; GitHub is authoritative.
**Migration**: Refs live on GitHub directly; nothing to reconcile. The final forgejo→GitHub state was verified in sync before cutover.

### Requirement: Result is verified after pushing
**Reason**: No mirror push exists.
**Migration**: None. Post-cutover verification is a one-time `git ls-remote` comparison of every migrated repo, not a recurring check.

### Requirement: Missing GitHub repository fails loudly
**Reason**: Applies only to the mirror workflow, which is removed.
**Migration**: Repos that target GitHub now exist outright (`macro-tracker`, `todo`, `tsbrowser` created by this change).

### Requirement: Scheduled self-healing
**Reason**: No mirror run exists to self-heal.
**Migration**: None.

### Requirement: Failure visibility
**Reason**: No mirror run exists; failures cannot occur.
**Migration**: None.

### Requirement: GHCR pushes are out of scope
**Reason**: The GitHub App cannot push packages; this constraint is now moot — image builds never depended on the mirror.
**Migration**: Image publishing stays on GitHub-hosted runners in `bootc`/`containers`, unchanged.
