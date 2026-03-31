No, that plan has two critical problems that could cause data loss and downtime. Let me break it down.

## Problem 1: You cannot skip minor versions

Storage compatibility is only guaranteed for **one minor version at a time**. Going from 1.14 directly to 1.17 is not supported. You must upgrade step by step:

```
1.14.x → 1.15.x → 1.16.x → 1.17.x
```

Skipping versions risks data corruption or failed startup. (Qdrant Cloud automates this, but self-hosted Docker does not.)

## Problem 2: replication_factor 1 means downtime during upgrades

Zero-downtime rolling upgrades require **replication_factor 2 or higher**. With replication_factor 1, each shard exists on only one node. When that node restarts, those shards are unavailable.

With a 99.9% SLA, this is a real risk. You have two options:

### Option A: Increase replication factor before upgrading (recommended)

1. Increase replication_factor to 2 on all collections before starting
2. Wait for shard replication to complete
3. Then do rolling upgrades one minor version at a time (1.14 → 1.15 → 1.16 → 1.17)
4. Each step: upgrade node 1, wait for it to rejoin, then upgrade node 2
5. After the full upgrade, you can drop replication_factor back to 1 if storage is a concern

More on replication: [Replication factor docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication-factor)

### Option B: Accept brief downtime per hop

If you can't increase the replication factor (storage constraints, etc.):

1. Schedule a maintenance window
2. Upgrade both nodes together, one minor version at a time
3. Verify data integrity at each step before proceeding to the next version

## Upgrade order matters

At each minor version hop:

1. **Upgrade the SDK first** to the target minor version
2. **Then upgrade the Qdrant server** to that same minor version
3. Verify everything works
4. Repeat for the next hop

## Summary

| What your devops team said | Reality |
|---|---|
| "Just swap to v1.17" | Must go 1.14 → 1.15 → 1.16 → 1.17 |
| "Rolling restart is fine" | Not with replication_factor 1, need RF=2 for zero-downtime |
| "Backward compatible" | Only between adjacent minor versions |

For managing the upgrade process in Qdrant Cloud, you can use the [qcloud CLI](https://github.com/qdrant/qcloud-cli), which handles the step-by-step migration automatically.
