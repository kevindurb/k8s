# Tasks

## 1. Remove the free-space rule

- [x] 1.1 Delete the `ZfsPoolFreeSpaceLow` alert block from the `ZfsExporter` group in `infrastructure/prometheus/config/rules/rules.yml`. Verify `kustomize build infrastructure/prometheus` succeeds and its output contains no `ZfsPoolFreeSpaceLow`, while `ZfsPoolCapacityHigh`, `ZfsPoolCapacityCritical`, `ZfsPoolFragmentationHigh`, `ZfsPoolUnhealthy`, and `ZfsExporterDown` are all still present.
- [x] 1.2 Confirm no other file references the removed rule: `grep -rn 'ZfsPoolFreeSpaceLow' infrastructure docs` returns no matches, and the edited file passes yamllint with the repository configuration.

## 2. Deploy and verify in the cluster

- [x] 2.1 Let Argo CD sync the Prometheus Application and confirm the changed ConfigMap hash rolled the pod: `kubectl -n prometheus rollout status deploy/prometheus-app-deployment` completes, and the mounted rules ConfigMap no longer contains `ZfsPoolFreeSpaceLow`.
- [x] 2.2 Query Prometheus `/api/v1/rules` and confirm `ZfsPoolFreeSpaceLow` is absent while the other `ZfsExporter` rules and the `ZFS` group's `ZfsOfflinePool` remain loaded.
- [x] 2.3 After the Alertmanager resolve timeout, query `/api/v2/alerts` and confirm no `ZfsPoolFreeSpaceLow` alert is active or firing, and no new free-space alert email arrives at the next repeat interval.

## 3. Validate the change

- [x] 3.1 Run `just check-kustomize` and `openspec validate remove-zfs-pool-free-space-alert`; both pass.

## Workflow follow-up

- Archive this change after the cluster verification tasks pass and the repository review requirements are satisfied.
