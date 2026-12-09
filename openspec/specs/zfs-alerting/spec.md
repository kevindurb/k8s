# zfs-alerting Specification

## Purpose
Defines how the cluster's Prometheus alerts on ZFS pool capacity, integrity, and zfs-exporter availability, so storage degradation is reported without noise from fixed-size assumptions.

## Requirements

### Requirement: ZFS pool capacity is alerted by fill ratio

Prometheus SHALL alert on ZFS pool capacity using the ratio of allocated bytes to pool size: a warning above 80% full and a critical above 90% full, each sustained for 30 minutes. Prometheus SHALL NOT emit a ZFS pool capacity alert based on an absolute free-bytes floor.

#### Scenario: Pool crosses the warning threshold

- **WHEN** a ZFS pool stays above 80% allocated for 30 minutes
- **THEN** Prometheus reports a `ZfsPoolCapacityHigh` warning naming the pool

#### Scenario: Pool crosses the critical threshold

- **WHEN** a ZFS pool stays above 90% allocated for 30 minutes
- **THEN** Prometheus reports a `ZfsPoolCapacityCritical` alert naming the pool

#### Scenario: Small pool with modest usage

- **WHEN** a pool of roughly 600 GiB is only about 23% allocated and therefore holds less than 500 GB free
- **THEN** no ZFS pool capacity alert fires, because the remaining free space is not compared against a fixed floor

#### Scenario: Capacity recovers

- **WHEN** a pool drops back below its alerting threshold
- **THEN** the corresponding capacity alert resolves

### Requirement: ZFS pool integrity is alerted

Prometheus SHALL alert critically when a ZFS pool reports a health state other than `ONLINE` for 2 minutes, and SHALL warn when pool fragmentation exceeds 50% for 1 hour.

#### Scenario: Pool is not ONLINE

- **WHEN** a ZFS pool's health value indicates a state other than `ONLINE` for 2 minutes
- **THEN** Prometheus reports a `ZfsPoolUnhealthy` critical alert naming the pool

#### Scenario: Pool is heavily fragmented

- **WHEN** a ZFS pool's fragmentation ratio stays above 0.5 for 1 hour
- **THEN** Prometheus reports a `ZfsPoolFragmentationHigh` warning naming the pool

### Requirement: ZFS exporter availability is alerted

Prometheus SHALL warn when the zfs-exporter target has been unreachable for 10 minutes, including when the target disappears entirely, so that missing pool metrics are not mistaken for healthy pools.

#### Scenario: Exporter stops responding

- **WHEN** the zfs-exporter target reports `up == 0` for 10 minutes
- **THEN** Prometheus reports a `ZfsExporterDown` warning

#### Scenario: Exporter target disappears

- **WHEN** no zfs-exporter target is present in Prometheus
- **THEN** Prometheus reports a `ZfsExporterDown` warning
