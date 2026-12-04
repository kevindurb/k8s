# Tasks

## 1. Remove the Bitwarden alert rules

- [x] 1.1 Delete the `BitwardenSecretSync` group (all three alerts) from `infrastructure/prometheus/config/rules/rules.yml`, leaving the `Watchdog` and `ArgoCD` groups intact; verify `kustomize build infrastructure/prometheus` succeeds and the rendered rules ConfigMap contains no `BitwardenSecretSync` or `BitwardenSmOperatorReconcileErrors`.
- [x] 1.2 Confirm nothing else references the removed alerts: `grep -rn 'BitwardenSecretSync\|BitwardenSmOperatorReconcileErrors' --include='*.yml' infrastructure` returns no matches, and the edited file passes the repository's yamllint pre-commit hook.

## 2. Update the secrets documentation

- [x] 2.1 Rewrite the "Deployed synchronization components" observability bullet in `docs/secrets.md` so it states that synchronization status and operator metrics are available but no Prometheus/Alertmanager rules are maintained, and record why (delta-polling `lastSuccessfulSyncTime` and the operator's inverted, never-cleared `FailedSync` condition). Verify the section no longer claims alerts exist.
- [x] 2.2 Update the token-reissue verification step in `docs/secrets.md` to check `SuccessfulSync` status and the Prometheus target instead of alert health, and remove the 2026-12-03 invalid-token alert-test note. Verify `grep -n 'BitwardenSecretSync\|alert' docs/secrets.md` shows no current alerting claim for Bitwarden synchronization.

## 3. Deploy and verify in the cluster

- [x] 3.1 Let Argo CD sync the Prometheus Application and confirm the changed ConfigMap hash rolled the pod: `kubectl -n prometheus rollout status deploy/prometheus-app-deployment` completes and the running ConfigMap no longer contains the `BitwardenSecretSync` group.
- [x] 3.2 Query Prometheus `/api/v1/rules` and confirm the `BitwardenSecretSync` group is absent while the `Watchdog` and `ArgoCD` groups remain, and `/api/v1/targets` still reports the `bitwarden-sm-operator` target `up`.
- [x] 3.3 After the Alertmanager resolve timeout, query `/api/v2/alerts` and confirm the only active alert is `Watchdog`; confirm no new Bitwarden alert email arrives at the next repeat interval.
- [x] 3.4 Confirm the intentionally kept custom metrics still export, for example `kube_customresource_bitwardensecret_status_condition` returns one series per `BitwardenSecret` condition.

## 4. Validate the change

- [x] 4.1 Run `just check-kustomize` and `openspec validate remove-bitwarden-secret-alerts`; both pass, with the expected informational note that the `bitwarden-secret-sync` delta needs its target spec to exist before archive.

## Workflow follow-up

- Archive this change only after `migrate-secrets-to-bitwarden` is archived, so the `MODIFIED` delta finds the `bitwarden-secret-sync` capability it targets.
- Revisit a narrow `BitwardenSmOperatorReconcileErrors` rule only if upstream fixes the operator's `FailedSync` condition semantics.
