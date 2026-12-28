# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repo purpose

Kevin's homelab GitOps repo: Kubernetes manifests, Ansible playbooks, and a bootc/butane node image, all reconciled by Argo CD from this git repo. There is no application source code here — changes take effect by editing YAML and letting Argo CD sync (or by running the `just`/`ansible-playbook` commands below).

## Cluster hardware

@./HARDWARE.md

Get current live details with `kubectl get nodes -o wide` / `kubectl describe node <name>`; don't assume the numbers above stay accurate — hardware gets added/changed over time.

## Common commands

Root `justfile`:

- `just check-kustomize` — builds every `kustomization.y*ml` under `apps`, `platform`, `infrastructure`, `clusters` with `kustomize build`. This is the main validation step and mirrors CI (`.github/workflows/ci.yml`).
- `just check-kustomize-changed <files...>` — same check, but scoped to the kustomization dirs owning the given changed files (used by the pre-commit hook).
- `just tmpl <type> <name>` — scaffold a new app: copies `apps/template` to `<type>/<name>` (e.g. `apps/<name>`) and rewrites `kustomization.yml`, `app.yml`, `gatus.yml`, `deployment.yml` via `yq`, then registers the new `app.yml` in the parent `kustomization.yml` via `kustomize edit add resource`. Use this instead of hand-copying an existing app when adding a new one.
- `just drain <node>` — `kubectl drain --delete-emptydir-data --ignore-daemonsets <node>`.
- `just get-kubeconfig` — pulls kubeconfig from `unimatrix-01` over SSH.
- `just pre-commit-install` — installs the pre-commit hooks (see below).

Validating a single app after editing it (faster than the full `check-kustomize`):

```
kustomize build apps/<name>
```

Pre-commit (`.pre-commit-config.yaml`): trailing-whitespace/EOF/merge-conflict/large-file/private-key checks, `yamllint` (config in `.yamllint.yml` — document-start required, 150-char line length), `ansible-lint`, and the kustomize-changed check above scoped to `apps|platform|infrastructure|clusters`.

Ansible (`ansible/justfile`, run from `ansible/`): `just ansible <args>` / `just playbook <args>` wrap `ansible`/`ansible-playbook -i ./inventory/prod.yml`. Shortcuts: `just ping [filter]`, `just reboot <filter>` (filter required, `all` rejected), `just shutdown [filter]`, `just adhoc <module> [filter]`, `just sudo-adhoc <module> [filter]`.

## Architecture

### Argo CD app-of-apps, three top-level trees

`clusters/borg/kustomization.yml` is the entrypoint applied to the (single) cluster and includes three Argo CD `Application` manifests, each pointing at a top-level directory in this repo via `sources[].path`:

- `infrastructure/` — cluster plumbing: networking (metallb, kube-vip, tailscale), storage (node-local ZFS pools via OpenEBS LocalPV-ZFS `zfs-local`, replicated with zrepl; drone-04 serves `/media` over NFS), observability (prometheus, alertmanager, kube-state-metrics, node-exporter, gatus), argocd itself, node-feature-discovery.
- `platform/` — shared platform services apps depend on: `bws-operator` (Bitwarden Secrets Manager), sealed-secrets (rollback-only until retirement), smtp-relay, pocket-id, mosquitto, zigbee2mqtt.
- `apps/` — user-facing applications (jellyfin, nextcloud, radarr/sonarr, syncthing, home-assistant, etc.), plus an `AppProject` (`apps/project.yml`) and one Argo CD `Application` per app (each app dir has its own `app.yml`).

Each subdirectory under these three trees is a Kustomize root with its own `kustomization.yml`; the parent dir's `kustomization.yml` just lists them as resources (see `apps/kustomization.yml`). Argo CD auto-syncs everything (`automated.enabled: true`, `selfHeal: true`, `prune: false`) — pruning is intentionally off, so removing an app requires deleting its resource line from the parent kustomization _and_ removing the Argo CD Application manually (or letting it go orphaned) rather than relying on prune.

### Anatomy of one app (`apps/<name>/`)

Every real app follows the layout in `apps/template/` (copy this, or use `just tmpl apps <name>`):

- `app.yml` — the Argo CD `Application` (project: `apps`, source path `apps/<name>`, destination namespace `<name>`).
- `kustomization.yml` — sets `namespace`/`namePrefix` to `<name>`/`<name>-`, lists `deployment.yml` (and any extra manifests like `postgres.yml`), pulls in shared `components/` (see below), a `gatus` ConfigMap generator for healthcheck config, and a top-level label `app.kubernetes.io/name: <name>`.
- `deployment.yml` — multi-doc YAML: `Deployment` + `Service` + `Ingress`, using YAML anchors (`&labels`/`*labels`) to keep selector/template labels in sync. Container is always named `app`, component container port always named `http`.
- `gatus.yml` — a Gatus endpoint check (`http://<name>-app-service.<name>`), wired in via the `gatus` ConfigMap generator with label `gatus.io/enabled: 'true'` for Gatus's config-reloader to pick up.

### Ingress / routing

Standard, current pattern: plain `Ingress` with `ingressClassName: tailscale` (see `apps/template/deployment.yml`), served by the Tailscale Kubernetes operator (`infrastructure/tailscale`, Helm chart `tailscale-operator`), which owns that IngressClass and exposes services on the tailnet.

`platform/envoy-gateway` (Gateway API `HTTPRoute`/`Gateway`) and the `components/http-route-refs` component used to exist but have been fully removed, with no `HTTPRoute`s left in the cluster — don't reintroduce them; plain `Ingress` with the Tailscale operator is the only supported routing path.

### Shared Kustomize components (`components/*`)

These are `kind: Component` (not plain kustomizations) mixed into apps via each app's `components:` list — they patch or add resources rather than being applied standalone. Key ones:

- `app-pod-hardening` / `pod-hardening` — JSON-patch adds a restrictive `securityContext` (runAsNonRoot, uid/gid 1000, readOnlyRootFilesystem, drop ALL caps) to Deployments/CronJobs selected by `app.kubernetes.io/component=app`.
- `app-tmp-dirs` / `tmpdirs` — emptyDir tmp mounts (paired with the read-only-root-fs hardening above).
- `nas-media` — patches in a shared NAS-backed PVC volume/mount (`nas-media` claim mounted at `/media`) for media apps like jellyfin/radarr/sonarr.
- `app-env`, `app-http-service`/`service`, `app-volume`, `host-networking`, `prometheus-scrape-app-service` — smaller composable patches/resources for env vars, extra Services, extra volumes, hostNetwork pods, and Prometheus scrape annotations respectively.

Components are additive/patch-only; always check whether an existing component covers what you need before writing new inline patches in an app's `kustomization.yml`.

### Secrets

Secrets are managed in Bitwarden Secrets Manager (BSM) and synchronized by Bitwarden's `sm-operator` (`platform/bws-operator`, namespace `sm-operator-system`). All entries live in the single BSM project `k8s`; the read-only machine account's token is bootstrapped out of band as `bw-auth-token` in each consuming namespace. Commit a mapped `BitwardenSecret` (for example `apps/linkding/oidc-bitwarden-secret.yml`) containing the organization/project IDs, explicit BSM UUID-to-key mappings, `onlyMappedSecrets: true`, and the token Secret reference. Values are consumed as ordinary native Kubernetes Secrets via `env[].valueFrom.secretKeyRef` or `envFrom.secretRef`.

`spec.secretName` must be the final post-`namePrefix` Secret name; Kustomize does not rewrite it. Choose `metadata.name` so the rendered CR gets the intended name, and never let a component rewrite `spec.secretName`. BSM entry names follow `<namespace>/<target-secret>/<secret-key>`.

The full bootstrap, token reissue, rotation, rollback, outage, and recovery procedures are in `docs/secrets.md`. Never commit raw values or machine tokens. Existing SealedSecrets are rollback-only during the migration window and are retired separately.

### Node OS / provisioning (outside the k8s tree)

- `bootc/` — Containerfile + `overlay/` building the bootc (rpm-ostree/bootc) image used for cluster nodes (`ghcr.io/kevindurb/k8s-node`), including k3s systemd units, sysctl/module config for k8s and ZFS, and a tuned profile. Built/pushed/signed (cosign) by `.github/workflows/build-bootc.yml` on changes under `bootc/**`.
- `butane/node.bu.j2` — Jinja2-templated Butane config (Ignition) for node first-boot config, rendered per-host presumably via the ansible inventory.
- `ansible/` — provisioning/upgrade playbooks (`provision.yml`, `upgrade.yml`, `pull-upgrade.yml`, `check-zfs.yml`) run against `inventory/prod.yml`; also has its own `Containerfile` building `ghcr.io/kevindurb/k8s-ansible`, built by `.github/workflows/build-ansible.yml` on changes under `ansible/**`.
- Tailnet policy (`policy.hujson`) lives in `kevindurb/infra` under `tailnet/`, managed by Terraform (`tailscale_acl`) and applied by that repo's CI. Nothing here applies it, but every `tailscale.com/tags` annotation in this repo must exist in that file's `tagOwners` (and every `svc:` name in `autoApprovers.services`), or the Ingress silently never serves.


#### Rebooting drone-04 (storage/NFS node)

drone-04 hosts the `rust` ZFS pool and exports `/media` (bulk media, including Immich's library) over NFS. It is still tainted `dedicated=storage:NoSchedule` and still runs makemkv/transcoding/healthchecks/zfs-exporter, so app pods stay off it — but it no longer serves any Kubernetes volumes (app data lives on node-local pools on drone-01..03). Reboot it like any other node (`just playbook upgrade.yml`); the only effect is a brief NFS interruption for media reads.

- App volumes are unaffected by a drone-04 reboot; there is no NVMe-oF/NVMe-based dependency left.
- Stop timeouts are 15 s, not Fedora's 90 s: `system.conf.d/zz-shutdown-timeout.conf` overrides `/usr/lib/systemd/system.conf.d/longer-default-shutdown-timeout.conf`, because container scopes that ignore SIGTERM (s6-overlay supervisors; gpu-operator's validator used to loop on `sleep 86400` until the operator was retired on 2026-11-19) each burned the full 90 s, twice if they survived SIGKILL — 3m30s to power off drone-01. The drop-in **filename is load-bearing**: system.conf.d files are applied in lexicographic order and the last assignment wins, so anything named `10-`/`90-` sorts before `longer-…` and loses.
- bootc 3-way merges `/etc`: a file hand-edited on a node keeps winning over a changed image copy. When patching a unit live, make it byte-identical to the overlay copy.
- The democratic-csi/NVMe-oF teardown (removed 2026-11-23): the `zfs-generic-nvmeof-csi` StorageClass, the driver, `nvmet.service`, and the loopback initiator on drone-04 are all gone; the 38 Released PVs and their zvols are pending deletion after the post-migration soak (5 belonged to apps removed on 2026-12-28 and were destroyed with them) (see `docs/storage-placement.md`).

### CI

GitHub Actions workflows (`.github/workflows/`) rebuild `bootc` and `ansible` container images on path-scoped pushes plus a weekly schedule, and run the kustomize check (`ci.yml`, same command as `just check-kustomize`) on PRs and pushes touching `apps|platform|infrastructure|clusters`, with an Argo CD refresh job gated to pushes to main. Renovate (`.github/renovate.json`) auto-updates image digests/versions across the k8s manifests and Argo CD `app.yml` files, and auto-merges digest/lint/patch/minor bumps.

## Conventions to follow when adding/editing an app

- Container name is always `app`; HTTP container port is always named `http`; Service port name matches (`http`).
- Use YAML anchors for label pairs shared between a Deployment's `spec.selector.matchLabels` and `spec.template.metadata.labels` (see `apps/template/deployment.yml`).
- `namespace`/`namePrefix` in `kustomization.yml` match the app directory name.
- Always add a `gatus` ConfigMap generator entry pointing at that app's `gatus.yml` with label `gatus.io/enabled: 'true'`, so it shows up in the Gatus status page.
- Ingress uses `ingressClassName: tailscale` with `tailscale.com/proxy-group`/`tailscale.com/tags` annotations, served by the Tailscale operator — plain `Ingress` only, not `HTTPRoute`/Gateway API.
- Use BSM-backed `BitwardenSecret`s (see the Secrets section and `docs/secrets.md`) for new secrets; do not add SealedSecrets.
- Run `kustomize build apps/<name>` (or `just check-kustomize`) before considering a manifest change done.
