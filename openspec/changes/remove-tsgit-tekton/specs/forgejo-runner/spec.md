# forgejo-runner Specification (delta)

## MODIFIED Requirements

### Requirement: The runner has the same tailnet grants as GitHub Actions CI

`tag:ci` SHALL authorize the VM to reach Aperture (`tag:ai:443`, `ci-agents`
bucket, `deepseek`-class models) and Argo CD (`svc:argocd:443`). No additional
per-service plumbing is required in the VM image for these. The VM SHALL NOT
hold a grant to the retired tsgit forge: its `tag:tsgit:443` / `cap/repo`
migration grant is removed with tsgit, and CI clones from forgejo through the
VM's own `tag:ci → tag:apps:443` grant.

#### Scenario: A CI job calls Aperture

- **WHEN** a job in the runner calls the Aperture gateway with `tag:ci` credentials
- **THEN** it receives the same `ci-agents` quota treatment as a GitHub Actions runner

#### Scenario: The retired tsgit grant is gone

- **WHEN** a job in the runner or a pod tries `https://tsgit.beaver-cloud.ts.net`
- **THEN** the connection is refused by the tailnet policy, because no grant to
  a `tag:tsgit` destination exists any more
