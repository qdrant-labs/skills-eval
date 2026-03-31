## Upgrade Path: Qdrant 1.14 → 1.17

### Two problems with your current setup

**1. You must upgrade one minor version at a time.** Storage compatibility is only guaranteed between adjacent minor versions. Your path:

```
1.14.x → 1.15.x → 1.16.x → 1.17.x
```

Three sequential upgrades. You cannot skip versions (unless using Qdrant Cloud, which automates this).

**2. Replication factor 1 means downtime on each upgrade.** Rolling upgrades (zero-downtime) require replication factor 2 or higher. With RF=1, each shard exists on only one node. When that node restarts with the new version, those shards are unavailable.

### Recommended approach

**Before starting**, increase replication factor to 2:

```http
PATCH /collections/{collection_name}
{
  "replication_factor": 2
}
```

This replicates every shard across both nodes. Wait for all shards to reach `Active` state before proceeding. Verify with:

```http
GET /collections/{collection_name}/cluster
```

**Then perform three rolling upgrades**, one version at a time:

1. **Upgrade node 1** to 1.15.x, wait for it to rejoin and all shards to sync
2. **Upgrade node 2** to 1.15.x, wait for all shards to be `Active`
3. Repeat for 1.16.x (node 1, then node 2)
4. Repeat for 1.17.x (node 1, then node 2)

At each step, confirm shard health before moving to the next node or version.

**After the final upgrade**, update your SDKs to match 1.17.x.

### If you cannot increase replication factor

(e.g., not enough disk space for double the data)

You will have brief downtime at each step. The process:

1. **Take a snapshot** of every collection before each version bump
2. Stop node 1, upgrade to 1.15.x, start it
3. Stop node 2, upgrade to 1.15.x, start it
4. Verify cluster health, repeat for 1.16.x, then 1.17.x

Snapshots are your rollback plan if a version migration corrupts storage.

### Key config to verify at each step

- `storage.optimizers.indexing_threshold`: defaults may change between versions
- Check release notes for each version for any breaking config changes
- Match SDK versions after the server upgrade completes (SDK 1.17.x with server 1.17.x)
