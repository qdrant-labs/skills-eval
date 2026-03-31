You have two compounding risks here. Let me break them down.

## Risk 1: Replication factor 1 means no rolling upgrade

With `replication_factor: 1`, each shard exists on only one node. When that node goes down for upgrade, those shards are unavailable. **You cannot do a zero-downtime rolling upgrade.** Rolling upgrades require `replication_factor: 2` or higher.

## Risk 2: Three minor version gap requires step-by-step migration

Storage compatibility is only guaranteed between adjacent minor versions. You **cannot** jump directly from 1.14 to 1.17. You must go:

```
1.14 → 1.15 → 1.16 → 1.17
```

Each step involves a restart, and with RF=1, each restart means downtime.

## Safest upgrade path

### Option A: Increase replication first (recommended)

Before upgrading, increase replication factor to 2 so you can do rolling upgrades with no downtime at each step:

```http
PATCH /collections/{collection_name}
{
    "replication_factor": 2
}
```

Wait for shard replication to complete on both nodes. Then do rolling upgrades one minor version at a time:

1. Upgrade node 1 to 1.15, wait for it to rejoin
2. Upgrade node 2 to 1.15, wait for it to rejoin
3. Repeat for 1.16, then 1.17

After finishing, you can drop replication factor back to 1 if storage is a concern.

### Option B: Upgrade with planned downtime

If you can't increase replication (e.g., not enough disk space for replicas):

1. **Take a snapshot** of every collection before starting:
   ```http
   POST /collections/{collection_name}/snapshots
   ```
2. **Copy snapshots off-cluster** to safe storage
3. Stop all nodes, upgrade both to 1.15, start both, verify health
4. Repeat for 1.16, then 1.17
5. At each step, verify with `GET /collections/{collection_name}` that status is `green`

**Do not skip intermediate versions.** Even if the cluster appears to start, storage migration logic only handles one-version jumps. Skipping versions risks silent data corruption.

### SDK upgrades

At each step, upgrade your client SDK **before** upgrading the server. For example, before moving the server to 1.15, update your SDK to 1.15 first. The old server (1.14) is backward-compatible with the 1.15 SDK for existing features.

### Summary

| | RF=1 (your current setup) | RF=2 (recommended) |
|---|---|---|
| Downtime per step | Yes (full cluster) | No (rolling) |
| Steps | 3 (1.15, 1.16, 1.17) | 3 (1.15, 1.16, 1.17) |
| Risk | High without snapshots | Low |

**Strong recommendation:** go with Option A. The temporary disk cost of RF=2 during the upgrade is worth the safety and availability.
