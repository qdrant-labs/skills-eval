## Upgrade Path: Qdrant 1.14 → 1.17

### Two problems to address

**1. You must upgrade one minor version at a time.**
Storage compatibility is only guaranteed between adjacent minor versions. Your path:

```
1.14.x → 1.15.x → 1.16.x → 1.17.x
```

Skipping versions risks data corruption. (Qdrant Cloud automates this, but self-hosted does not.)

**2. Replication factor 1 means you cannot do zero-downtime rolling upgrades.**
Rolling upgrades require replication factor 2 or higher so that other nodes can serve requests while one node restarts. With RF=1, each shard exists on only one node, so upgrading that node causes a brief outage for those shards.

More on replication: [Replication factor](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication-factor)

### Recommended approach

**Before starting:**
- Back up your data (snapshots of all collections)
- Upgrade your SDK to 1.15.x first, then upgrade the server to 1.15.x. The SDK should match or lead the server version.

**Option A: Accept brief downtime per step (simplest)**

For each version hop (1.14→1.15, 1.15→1.16, 1.16→1.17):
1. Upgrade SDK to the target minor version
2. Stop one node, upgrade it, start it, wait for it to be healthy
3. Stop the other node, upgrade it, start it
4. Verify cluster health and data integrity before proceeding to the next hop

You'll have partial unavailability during each node restart.

**Option B: Increase replication factor first (zero downtime)**

1. While still on 1.14, increase replication factor to 2 for all collections
2. Wait for all shards to fully replicate
3. Then perform rolling upgrades for each version step: upgrade one node at a time while the other continues serving
4. After reaching 1.17, decide whether to keep RF=2 (recommended) or drop back to RF=1

Option B is safer and avoids downtime, but requires enough disk/memory on each node to hold a full copy of all data.

### Summary

| Step | SDK version | Server version |
|------|------------|----------------|
| 1 | 1.15.x | 1.14.x (current) |
| 2 | 1.15.x | 1.15.x |
| 3 | 1.16.x | 1.15.x |
| 4 | 1.16.x | 1.16.x |
| 5 | 1.17.x | 1.16.x |
| 6 | 1.17.x | 1.17.x |

If you're on Qdrant Cloud, you can use the [qcloud CLI](https://github.com/qdrant/qcloud-cli) to manage the upgrade, and the intermediate steps are handled automatically.
