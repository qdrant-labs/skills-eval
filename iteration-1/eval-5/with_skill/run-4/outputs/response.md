Your devops team's plan has two critical problems. Let me break them down.

## Problem 1: You cannot skip minor versions

Storage compatibility is only guaranteed for **one minor version at a time**. Going from 1.14 directly to 1.17 risks data corruption or startup failures.

You must upgrade step by step:

```
1.14.x → 1.15.x → 1.16.x → 1.17.x
```

Each step requires the cluster to fully start, confirm health, and stabilize before moving to the next version.

## Problem 2: replication_factor 1 means downtime

Zero-downtime rolling upgrades require **replication_factor 2 or higher**. With replication_factor 1, each shard exists on only one node. When that node restarts during the upgrade, those shards are unavailable.

With a 99.9% SLA, you need to either:

1. **Increase replication_factor to 2 before upgrading** (recommended). This gives you a copy of every shard on both nodes, so one node can serve traffic while the other restarts.
2. **Schedule a maintenance window** and accept brief downtime during each of the 3 upgrade steps.

## Recommended plan

**Before the weekend:**

1. Increase replication_factor to 2 on all collections:
   ```http
   PUT /collections/{collection_name}
   {
     "replication_factor": 2
   }
   ```
2. Wait for all shards to replicate and reach `Active` state on both nodes.
3. Upgrade your SDK to 1.15.x first (SDK should be upgraded before the server).

**During the weekend (rolling upgrade, 3 steps):**

For each version bump (1.14→1.15, 1.15→1.16, 1.16→1.17):

1. Upgrade the SDK to match the target minor version.
2. Rolling restart: update one node's image tag, wait for it to fully recover and show healthy shards, then do the second node.
3. Verify cluster health and shard status before proceeding to the next version.

**After the upgrade:**

Decide whether to keep replication_factor at 2 (recommended for production with an SLA) or drop it back to 1.

## If you're on Qdrant Cloud

Qdrant Cloud automates the step-by-step migration, so you can go directly from 1.14 to 1.17. You can manage upgrades with the [qcloud CLI](https://github.com/qdrant/qcloud-cli).

More on replication and distributed deployment: [Replication factor docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication-factor)

**Bottom line:** do not swap the image tag to 1.17 and rolling restart. You will skip 2 minor versions with no replica safety net. That is the opposite of what your SLA requires.
