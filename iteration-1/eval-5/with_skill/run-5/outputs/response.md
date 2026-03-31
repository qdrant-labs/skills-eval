## Upgrade Path: Qdrant 1.14 → 1.17

### Two problems to address

**1. You must upgrade one minor version at a time.**
Storage compatibility is only guaranteed between adjacent minor versions. Your path is:

```
1.14.x → 1.15.x → 1.16.x → 1.17.x
```

Skipping versions risks data corruption. (Qdrant Cloud automates this, but self-hosted does not.)

**2. Replication factor 1 means you cannot do a zero-downtime rolling upgrade.**
Rolling upgrades require replication factor 2 or higher so that other nodes can serve requests while one node restarts. With replication factor 1, each shard exists on only one node, so upgrading that node causes a brief outage for those shards.

More on replication: [Replication factor](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication-factor)

### Recommended approach

**Before starting:**
- Back up your data (snapshots of all collections)
- Increase replication factor to 2 if downtime is unacceptable. This lets you do rolling upgrades for each step

**If you can tolerate brief downtime per step (replication factor stays at 1):**

For each version hop (1.14→1.15, 1.15→1.16, 1.16→1.17):

1. Upgrade your SDK to the target minor version first
2. Upgrade Qdrant server on node 1, wait for it to rejoin and sync
3. Upgrade Qdrant server on node 2
4. Verify cluster health and data integrity before proceeding to the next hop

**If you need zero downtime:**

1. First, increase replication factor to 2 on all collections while still on 1.14
2. Wait for all shards to fully replicate
3. Then perform rolling upgrades (one node at a time) for each version hop: 1.14→1.15→1.16→1.17
4. After reaching 1.17, you can optionally reduce replication factor back to 1

### For Qdrant Cloud users

If you're on Qdrant Cloud, you can use the [qcloud CLI](https://github.com/qdrant/qcloud-cli) to manage the upgrade. Cloud handles the intermediate version steps automatically, so you could go directly from 1.14 to 1.17.
