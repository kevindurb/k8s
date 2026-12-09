# Proposal

## Why

The `ZfsPoolFreeSpaceLow` rule compares `zfs_pool_free_bytes` against a fixed 500 GB floor, but each node-local `k8s` ZFS pool is only about 596 GiB in total. Pools sitting at roughly 23% usage — around 460 GB free — therefore alert continuously, even though they are healthy. The rule duplicates the percentage-based capacity alerts and produces noise on the two pools that triggered it.

## What Changes

- Delete the `ZfsPoolFreeSpaceLow` rule from the `ZfsExporter` rule group in `infrastructure/prometheus/config/rules/rules.yml`.
- Keep the percentage-based `ZfsPoolCapacityHigh` (>80%, warning) and `ZfsPoolCapacityCritical` (>90%, critical) alerts, plus `ZfsPoolFragmentationHigh`, `ZfsPoolUnhealthy`, `ZfsExporterDown`, and the `ZFS` group's `ZfsOfflinePool`, unchanged.
- Leave the zfs-exporter scrape job, Alertmanager routing, dashboards, and Gatus checks untouched.
- Record the resulting ZFS alerting behavior in a new `zfs-alerting` capability spec: capacity is alerted as a percentage of pool size, with no absolute free-bytes rule.

## Capabilities

### New Capabilities

- `zfs-alerting`: how Prometheus alerts on ZFS pool capacity, fragmentation and health, and on zfs-exporter availability.

### Modified Capabilities

None. No existing spec covers ZFS or Prometheus alerting.

## Impact

- `infrastructure/prometheus/config/rules/rules.yml` — one rule removed; no other rule groups change.
- Prometheus — the rules file is a hashed ConfigMap referenced by the Deployment, so the next Argo CD sync rolls the pod and loads the new rule set; no manual restart is needed.
- Alertmanager — the active `ZfsPoolFreeSpaceLow` alerts stop refreshing and are dropped after the default resolve timeout (about five minutes); no silence is required.
- Loss of an absolute free-space floor: a very large pool could pass 80% while still holding many terabytes. This is accepted, because percentage thresholds are the intended capacity signal and ZFS performance degrades by fill ratio, not by free bytes.
- Not in scope: changing the percentage thresholds, removing or altering any other ZFS alert, changing the exporter, or touching unrelated `rust`-pool capacity and fragmentation alerts.
