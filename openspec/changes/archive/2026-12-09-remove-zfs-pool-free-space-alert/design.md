# Design

## Context

See `proposal.md` — Why. Relevant constraints:

- `infrastructure/prometheus` runs native Prometheus with no Prometheus Operator. Alert rules are one local file, `config/rules/rules.yml`, loaded through a hashed ConfigMap.
- The `ZfsExporter` group already carries percentage capacity alerts (`ZfsPoolCapacityHigh`, `ZfsPoolCapacityCritical`), fragmentation, health, and exporter availability rules. `ZfsPoolFreeSpaceLow` is the only absolute-size rule in the group.
- Each node-local `k8s` pool is about 596 GiB, so the 500 GB floor sits near the pool's practical capacity; the rule cannot distinguish "nearly full" from "small pool".

## Goals / Non-Goals

**Goals:**
- Remove the redundant rule with a one-block edit and no change to any other alert.
- Keep the change trivially reversible and require no manual Prometheus restart.

**Non-Goals:**
- Reworking capacity thresholds or adding a size-aware replacement rule.
- Changing the zfs-exporter, scrape configuration, or Alertmanager routing.
- Touching the `rust` pool's capacity or fragmentation alerts.

## Decisions

### Delete the rule instead of lowering its threshold

Lowering the floor to something like 100 GB would stop the current false positives, but the rule would still encode an absolute size that means different things on a 596 GiB node pool and a multi-terabyte `rust` pool. Percentage-of-pool alerts already express the condition ZFS actually cares about, because performance degrades with fill ratio, not with a fixed number of free bytes. Keeping a second, weaker signal adds maintenance for no extra coverage.

Alternative considered: keep the rule with a lower threshold. Rejected because it preserves the wrong model and would need retuning whenever pool sizes change.

### Leave the rest of the ZFS alerting untouched

`ZfsPoolCapacityHigh`, `ZfsPoolCapacityCritical`, `ZfsPoolFragmentationHigh`, `ZfsPoolUnhealthy`, `ZfsExporterDown`, and the `ZFS` group's `ZfsOfflinePool` all report distinct conditions and are unaffected. Editing them would widen the blast radius of a cleanup.

### Let Argo CD roll Prometheus through the hashed ConfigMap

`configMapGenerator` puts a content hash in the ConfigMap name and Kustomize rewrites the Deployment's volume reference. Changing `rules.yml` changes the pod template, so Argo CD's automated sync rolls Prometheus. No `--web.enable-lifecycle` flag or manual restart is required.

## Risks / Trade-offs

- **A large pool could pass 80% while still holding terabytes** → The percentage alert still fires, and 80%/90% are the thresholds that matter for ZFS performance. Accepted.
- **The rule could be re-added by habit** → The new `zfs-alerting` spec states that capacity alerting is ratio-based and has no absolute floor, so a future author has a recorded contract.
- **Alertmanager keeps the old alerts briefly** → Active `ZfsPoolFreeSpaceLow` alerts stop refreshing and resolve after the default resolve timeout (about five minutes). No silence needed.
- **ConfigMap hash change rolls Prometheus** → A brief scrape gap during the rollout; this is the normal path for every rules change in this repo.

## Migration Plan

1. Delete the `ZfsPoolFreeSpaceLow` block from `rules.yml`.
2. Let Argo CD sync; the changed ConfigMap hash rolls Prometheus.
3. Verify `/api/v1/rules` has no `ZfsPoolFreeSpaceLow` while the other `ZfsExporter` rules remain, and that Alertmanager drops the free-space alerts after the resolve timeout.
4. Rollback: revert the commit. Argo re-adds the rule and the previous noisy behavior returns; there is no state to migrate.
