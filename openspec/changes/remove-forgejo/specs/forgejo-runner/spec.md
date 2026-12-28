# Delta for forgejo-runner

## REMOVED Requirements

### Requirement: CI executes in a KubeVirt VM, not in pods
**Reason**: The dedicated runner VM existed only to serve forgejo Actions; the instance is being decommissioned.
**Migration**: CI runs on GitHub-hosted runners. No self-hosted runner VM remains.

### Requirement: The VM image is built and signed like the node image
**Reason**: The `ci-runner` / `ci-runner-disk` images exist solely for the forgejo runner VM.
**Migration**: No replacement; GitHub-hosted runners need no custom image. Publishing of the runner images is discontinued.

### Requirement: Podman works natively in job steps
**Reason**: No forgejo CI jobs remain to serve.
**Migration**: Jobs that need containers use the GitHub Actions equivalents (`docker/*` actions or the hosted runner's Docker).

### Requirement: Runner placement and capacity
**Reason**: The VM is deleted.
**Migration**: None.

### Requirement: Registration is secret-managed and rotatable
**Reason**: The runner registration token and `ci-runner-cloudinit` secret have no consumer once the VM is gone.
**Migration**: `ci-runner-cloudinit` BSM entry is deleted; nothing to rotate.

### Requirement: Workflow CI parity for dotfiles
**Reason**: The workflows in question live in `.forgejo/` and target a runner that no longer exists.
**Migration**: `dotfiles` carries an equivalent GitHub Actions workflow (chezmoi dry-run + shellcheck) running on `ubuntu-latest`.

### Requirement: Image-building repos build green on the runner
**Reason**: No image-building repo ever ran on the forgejo runner (they stayed on GitHub Actions); the runner is being removed.
**Migration**: Image builds remain on GitHub-hosted runners in `bootc`/`containers`, unchanged.

### Requirement: The runner VM is a Tailscale device tagged `tag:ci`
**Reason**: The VM is deleted; nothing holds `tag:ci` afterwards.
**Migration**: `tag:ci` grants in the tailnet policy are reviewed and removed if no other tagged device remains (`infra` repo).

### Requirement: The VM reaches forgejo through its own tailnet identity
**Reason**: Forgejo itself is removed; the `tag:ci → tag:apps:443` path has no destination.
**Migration**: None; the grant is retired with the policy review above.

### Requirement: The runner has the same tailnet grants as GitHub Actions CI
**Reason**: Aperture access from CI is unaffected (GitHub Actions CI is unchanged); the runner VM holding its own grants is moot.
**Migration**: None.

### Requirement: Inbound access is Tailscale SSH for admins only
**Reason**: The VM and its `tailscaled` are gone.
**Migration**: None.

### Requirement: MagicDNS resolution inside the VM
**Reason**: The VM is gone.
**Migration**: None.
