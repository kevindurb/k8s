# Design

## Context

See `proposal.md` for motivation. The relevant constraints:

- `infrastructure/prometheus` runs one native Prometheus with no Prometheus Operator; alerting rules are a local file loaded through a hashed ConfigMap. Alertmanager is native as well.
- The three rules were added by the unarchived `migrate-secrets-to-bitwarden` change (tasks 2.2 and 2.3, and its `bitwarden-secret-sync` requirement "Synchronization failures are observable").
- The pinned operator (`ghcr.io/bitwarden/sm-operator:2.1.0`) is a delta poller. `lastSuccessfulSyncTime` advances only when it patches the target Secret; when BSM reports no changes it logs "No changes ... Skipping sync" and leaves the timestamp untouched. On failure it sets a `FailedSync` condition with `Status=False` (reason `ReconciliationFailed`) and never clears it; a later success sets `SuccessfulSync=True` and bumps the timestamp only if it actually writes.
- Observed on 2026-12-04: 23 `BitwardenSecretSyncStale` and 3 `BitwardenSecretSyncFailed` alerts active while all 23 resources reported `SuccessfulSync=True`. Every last-success timestamp was frozen at the migration time, and the three failures corresponded to transient API errors on 2026-12-03 17:38, 22:14, 22:42 and 2026-12-04 11:31.

## Goals / Non-Goals

**Goals:**
- Stop all Bitwarden Secrets Manager alert notifications without touching secrets, the operator, or Alertmanager routing.
- Leave the operator scrape job and per-resource custom metrics in place so status and failures stay diagnosable by hand.
- Keep the change small and trivially reversible.

**Non-Goals:**
- Redesigning Bitwarden monitoring or adding replacement alerts.
- Fixing or upgrading the operator, or changing its refresh interval.
- Removing the kube-state-metrics custom-resource metrics, its RBAC, or the operator scrape job.

## Decisions

### Remove the whole rule group rather than rewrite expressions

Each rule is unsound against the operator's actual semantics:

- `BitwardenSecretSyncStale` treats `lastSuccessfulSyncTime` as a heartbeat, but it is a write cursor. Any unchanged secret exceeds the 900-second threshold by design, so the rule fires for the whole fleet after the first quiet period.
- `BitwardenSecretSyncFailed` treats a `FailedSync` transition newer than the last success as a live failure. Because the operator records failures as `Status=False` and never clears the condition, the comparison latches after a single transient error and only clears on the next real write — which may never come.
- `BitwardenSmOperatorReconcileErrors` is sound but only covers the moment of failure, not the per-resource state the group was meant to describe.

Alternatives considered: keep only the reconcile-error rule; alert on `SuccessfulSync == 0`; silence the alerts in Alertmanager; raise the stale threshold to days. All either keep noisy or latching behavior, or leave the same wrong assumptions in place. The user chose full removal of the alert rules.

### Keep the scrape job and custom metrics

The `bitwarden-sm-operator` job and the kube-state-metrics `BitwardenSecret` metrics are the remaining diagnostic surface: operator `up`, `controller_runtime_reconcile_*`, per-resource conditions, and last-success time. Nothing else queries them today, but they are cheap and removing them would be a separate, less reversible change. They are explicitly out of scope.

### Keep Alertmanager routing unchanged

With no Bitwarden rules there is nothing to route. Editing the route or receivers would affect every other alert and is unnecessary.

### Let Argo CD roll Prometheus through the hashed ConfigMap

`configMapGenerator` puts a content hash in the ConfigMap name and Kustomize rewrites the Deployment's volume reference to match. Changing `rules.yml` therefore changes the pod template, and Argo CD's automated sync rolls Prometheus. No `--web.enable-lifecycle` flag or manual restart is needed.

### Forward-reference the spec delta

The requirement being replaced lives in a capability introduced by an unarchived change, so `openspec/specs/bitwarden-secret-sync/` does not exist yet. A `MODIFIED` delta is still the truthful end state: `openspec validate` passes with an informational note that archive will refuse the delta until the target spec exists. The alternative — `skip_specs` — would leave the archived migration spec requiring alerts that no longer exist; editing the migration change's own artifacts would rewrite an in-progress change. Consequence: this change archives after `migrate-secrets-to-bitwarden`.

## Risks / Trade-offs

- **A stopped or failing operator goes unnoticed** → Detection is manual through the operator `up` target, `controller_runtime_reconcile_errors_total`, and `BitwardenSecret` status; `docs/secrets.md` records this. Accepted trade-off.
- **Alertmanager keeps the old alerts briefly** → Active Bitwarden alerts stop refreshing when the rules disappear and are dropped after the default resolve timeout (about five minutes). No silence is required.
- **Someone re-adds the rules later** → `docs/secrets.md` records why they were removed (delta-poll semantics and the inverted `FailedSync` condition), so a future author does not re-add them blindly.
- **Archiving out of order fails** → `openspec archive` reports a missing target spec if this change is archived first; the tasks call out the required order.
- **Unused custom metrics remain enabled** → They stay available for manual queries; the only cost is the existing CRD watch, which is already running.

## Migration Plan

1. Delete the `BitwardenSecretSync` group from `rules.yml` and update `docs/secrets.md`.
2. Let Argo CD sync; the changed ConfigMap hash rolls Prometheus.
3. Verify `/api/v1/rules` has no `BitwardenSecretSync` group, the operator target is still `up`, and Alertmanager's active alerts drop to `Watchdog`.
4. Rollback: revert the commit. Argo re-adds the group and the previous (noisy) behavior returns; there is no state to migrate.
5. Archive this change only after `migrate-secrets-to-bitwarden` has been archived.

## Open Questions

- Whether to reintroduce a single `BitwardenSmOperatorReconcileErrors` rule once upstream fixes the `FailedSync` condition semantics. This does not affect the current approach or task breakdown.
