# Proposal

## Why

The `BitwardenSecretSync` rule group was added with the Bitwarden Secrets Manager migration, but it now produces continuous false positives: on 2026-12-04 Alertmanager held 23 `BitwardenSecretSyncStale` and 3 `BitwardenSecretSyncFailed` alerts, all routed to email every 12 hours, while all 23 `BitwardenSecret` resources reported `SuccessfulSync=True`. The operator only advances `lastSuccessfulSyncTime` when it actually writes a Secret (it polls for deltas), and it records a failure as `FailedSync=False` without ever clearing it, so a stable secret looks stale forever and a recovered failure can never resolve. The alert channel is noise rather than signal.

## What Changes

- Remove the entire `BitwardenSecretSync` rule group (`BitwardenSmOperatorReconcileErrors`, `BitwardenSecretSyncFailed`, `BitwardenSecretSyncStale`) from `infrastructure/prometheus/config/rules/rules.yml`. The `Watchdog` and `ArgoCD` groups stay untouched.
- Keep the `bitwarden-sm-operator` scrape job in `infrastructure/prometheus/config/prometheus.yml` and the kube-state-metrics `BitwardenSecret` custom-resource metrics and RBAC, so operator health and per-resource status remain queryable by hand.
- Keep the Alertmanager configuration unchanged; with no Bitwarden Secrets Manager rules there is nothing for it to route.
- Update `docs/secrets.md`: the deployed-components bullet no longer claims Prometheus/Alertmanager alerting, the token-reissue verification step no longer waits on alert health, and the 2026-12-03 alert-test note is removed.
- Replace the `bitwarden-secret-sync` requirement "Synchronization failures are observable" with a status-and-metrics-only version.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `bitwarden-secret-sync`: "Synchronization failures are observable" changes from requiring alerts through the monitoring path to requiring resource status and operator metrics only, with no Bitwarden Secrets Manager alert rules. The capability is introduced by the still-unarchived `migrate-secrets-to-bitwarden` change, so this delta applies after that change archives.

## Impact

- `infrastructure/prometheus/config/rules/rules.yml` - delete the `BitwardenSecretSync` group; no other rule groups change.
- `docs/secrets.md` - remove the alerting claims and the invalid-token alert-test record.
- Prometheus - the rules file is a hashed ConfigMap referenced by the Deployment, so the next Argo CD sync rolls the pod and loads the new rule set; no manual restart or lifecycle reload is needed.
- Alertmanager - the active Bitwarden alerts stop refreshing and are dropped after the default resolve timeout (about five minutes); no silence is required.
- Loss of automated notification when the operator stops synchronizing. Detection becomes manual through the operator `up` target, `controller_runtime_reconcile_*` metrics, and `BitwardenSecret` status. This tradeoff is accepted.
- Archive ordering - this change must archive after `migrate-secrets-to-bitwarden`, because its delta modifies a requirement that change introduces.
- Not in scope: removing the operator scrape job, kube-state-metrics custom metrics or RBAC, or Alertmanager routing; adding replacement rules; changing the operator, chart, tokens, or any application Secret.
