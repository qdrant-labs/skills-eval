No, that plan has two problems that will likely cause downtime or data loss. Let me break it down.

## Problem 1: You can't skip minor versions

Storage compatibility is only guaranteed for **one minor version at a time**. Jumping from 1.14 to 1.17 requires stepping through each version:

```
1.14.x → 1.15.x → 1.16.x → 1.17.x
```

Skipping versions risks data corruption or failed startup. Qdrant Cloud automates this, but since you're self-hosted with Docker, you must do each step manually.

## Problem 2: replication_factor 1 means downtime during rolling restart

Zero-downtime rolling upgrades require **replication_factor 2 or higher**. With replication_factor 1, each shard exists on only one node. When that node goes down for upgrade, those shards are unavailable.

With a 99.9% SLA, this is a serious risk.

## Recommended plan

### Step 1: Increase replication factor to 2 before upgrading

This ensures every shard has a replica on the other node, so rolling restarts don't cause unavailability.

```http
PATCH /collections/{collection_name}
{
    "replication_factor": 2
}
```

Wait for all shards to reach `Active` state on both nodes before proceeding. More on replication: [Replication factor docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication-factor)

### Step 2: Upgrade one minor version at a time, rolling restart

For each version step (1.14 → 1.15 → 1.16 → 1.17):

1. Update the SDK to the target minor version first
2. Upgrade node A's Docker image tag, restart, wait for it to rejoin and all shards to sync
3. Upgrade node B's Docker image tag, restart, wait for it to rejoin and all shards to sync
4. Verify cluster health before moving to the next version

### Step 3: Decide on replication factor post-upgrade

Keep replication_factor 2 (recommended for your SLA) or drop it back to 1 if storage costs are a concern.

## Weekend timeline estimate

Four version hops with rolling restarts on 2 nodes is doable in a weekend, but give yourself buffer. Each hop involves restarting both nodes and waiting for shard sync. The sync time depends on your data size.

## TL;DR for your devops team

- "Backward compatible" means N to N+1, not N to N+3
- replication_factor 1 = guaranteed downtime during node restarts
- Fix both issues or you'll blow your SLA
