## Upgrade Path: Qdrant 1.14 → 1.17

### Two problems to address

**1. You must upgrade one minor version at a time.**

Storage compatibility is only guaranteed between adjacent minor versions. Your path:

```
1.14.x → 1.15.x → 1.16.x → 1.17.x
```

Skip a version and you risk data corruption. (Qdrant Cloud automates this, but self-hosted does not.)

**2. Replication factor 1 means you cannot do a zero-downtime rolling upgrade.**

Rolling upgrades require replication factor 2 or higher. With RF=1, each shard exists on only one node. If that node goes down for upgrade, those shards are unavailable. More on replication: [Replication factor docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication-factor)

### Recommended approach

**Before starting:**
- Back up your data (snapshots of all collections)
- Upgrade your SDK to match each target version *before* upgrading the server at each step

**Option A: Accept brief downtime (simplest)**

For each step (1.14→1.15, 1.15→1.16, 1.16→1.17):
1. Upgrade SDK to the next minor version
2. Stop one node, upgrade it, start it, wait for it to be healthy
3. Stop the second node, upgrade it, start it, wait for healthy
4. Verify data integrity before proceeding to the next step

You'll have partial unavailability during each node restart.

**Option B: Increase replication factor first (zero downtime)**

1. While still on 1.14, increase replication factor to 2 on all collections
2. Wait for all shards to fully replicate across both nodes
3. Then perform rolling upgrades at each step: upgrade one node at a time while the other continues serving
4. After reaching 1.17, decide whether to keep RF=2 or drop back to RF=1

Option B is safer and avoids downtime, but doubles your storage usage.

### SDK upgrade order

At each step, upgrade in this order:
1. Upgrade client SDK to the new minor version
2. Verify your application works (SDK is backward-compatible with the previous server version)
3. Upgrade the Qdrant server
4. Confirm everything is healthy before moving to the next minor version
