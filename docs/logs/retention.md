---
slug: /logs/retention
sidebar_position: 4
---

# Retention

CubeAPM stores logs on the disks attached to the CubeAPM instances (block storage / PVC). CubeAPM can also automatically move older logs to object stores like AWS S3 (or any object store with S3-compatible APIs), Google Cloud Storage (GCS), and Azure Blob Storage (see [Archive](./archive/archive.md)).

CubeAPM offers granular rules-based retention for logs on both block storage and object storage.

**logs.retention**: Logs older than this will be deleted automatically from block storage.

**logs.archive.retention**: Logs older than this will be deleted automatically from object storage.

**retention.config-file**: Retention rules. For CubeAPM running on virtual machines, set this to `/etc/cubeapm/retention.yml` (or any other path) and add retention rules in that file. For CubeAPM running on Kubernetes via helm chart, set retention rules inline.

## Retention rules

Granular retention rules can be configured as follows.

```yaml
logs:
  # express is block storage (faster)
  express:
    # Delete matching logs older than 48 hours from block storage
    - streams: '{log.level="info"}'
      retention: 48h
      # Advanced: Normally, CubeAPM will query logs within `retention` from
      # express storage and logs older than `retention` from archive storage.
      # However, if `retention` is increased from, say, 24 to 48h, CubeAPM
      # will not have logs for 48h in express storage immediately (they will
      # get filled up over time). In such cases, `retentionForSearch` can be
      # configured for the interim period to tell CubeAPM to go to archive
      # storage after 24h.
      # retentionForSearch should be removed once express storage fills
      # up, to avoid queries going to slower archive storage unnecessarily.
      # retentionForSearch: 24h
    # Delete matching logs older than 24 hours from block storage
    - streams: '{service="payment",log.level="info"}'
      retention: 24h
  # archive is object storage (slower)
  archive:
    # Delete matching logs older than 480 hours (20 days) from object storage
    - streams: '{env="UNSET",log.level="info"}'
      retention: 480h
    # Delete matching logs older than 120 hours (5 days) from object storage
    - streams: '{service="search",log.level="info"}'
      retention: 120h
```

`logs.retention`, `logs.archive.retention`, and all granular retention rules are applied independently. Thus, if a log entry matches multiple rules, then the effective retention for that log entry will be the smallest of the retentions of corresponding matching rules.

The recommended way to approach retention configuration is to first set `logs.retention` to the longest desired retention on block storage (no log entry on block storage can have retention longer than this), and `logs.archive.retention` to the longest desired retention on object storage (no log entry on object storage can have retention longer than this). Then define granular retention rules from broad matches to progressively narrower ones, reducing retention along the way.

:::warning
Reason about the retention rules carefully before applying. Logs once deleted cannot be recovered.
:::
