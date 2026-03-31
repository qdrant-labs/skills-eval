## Upgrade Path: Qdrant 1.14 → 1.17

### Two problems to address

**1. Step-by-step upgrades required.** Storage compatibility is only guaranteed between consecutive minor versions. You must upgrade one minor version at a time:

```
1.14.x → 1.15.x → 1.16.x → 1.17.x
```

Skipping versions risks data corruption. (Qdrant Cloud automates this, but self-hosted does not.)

**2. Replication factor 1 means downtime.** Zero-downtime rolling upgrades require replication factor 2 or higher. With replication factor 1, each shard exists on only one node, so upgrading that node takes it offline.

### Recommended approach

**Before starting:**
- Back up your data (snapshots of all collections)
- Upgrade your SDK to match the *target* minor version at each step (e.g., upgrade SDK to 1.15.x before upgrading the server to 1.15.x)

**Option A: Accept brief downtime per step (simplest)**

For each step (1.14→1.15, 1.15→1.16, 1.16→1.17):
1. Upgrade SDK to the next minor version
2. Stop one node, upgrade it, start it
3. Stop the other node, upgrade it, start it
4. Verify cluster health before proceeding to the next step

**Option B: Increase replication factor first (zero-downtime)**

1. Increase replication factor to 2 on all collections before upgrading. See: [Replication factor](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication-factor)
2. Wait for data to replicate across both nodes
3. Perform rolling upgrades at each step: upgrade one node at a time while the other serves traffic
4. After reaching 1.17, you can optionally reduce replication factor back to 1 if storage is a concern

Option B is the safest path since it avoids any downtime, but it temporarily doubles your storage usage.

**If you're on Qdrant Cloud:** You can use the [qcloud CLI](https://github.com/qdrant/qcloud-cli) to manage the upgrade, and the intermediate version steps are handled automatically.
