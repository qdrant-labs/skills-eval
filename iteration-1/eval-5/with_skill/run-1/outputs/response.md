No, that plan will break things. There are two critical issues:

## 1. You cannot skip minor versions

Storage compatibility is only guaranteed for **one minor version at a time**. Jumping from 1.14 directly to 1.17 risks data corruption or failed startup. You must upgrade step by step:

```
1.14.x → 1.15.x → 1.16.x → 1.17.x
```

Each step requires the cluster to be fully running on version N before upgrading to N+1.

(If you were on Qdrant Cloud, it automates the intermediate steps. On self-hosted Docker, you do it manually.)

## 2. Replication factor 1 means downtime during upgrades

Your devops team is wrong about the rolling restart. A rolling upgrade **without downtime** requires replication factor 2 or above. With `replication_factor: 1`, each shard exists on only one node. When that node restarts, the shard is unavailable.

With a 99.9% SLA, you need to fix this before upgrading.

## Recommended plan

**Before the upgrade weekend:**

1. Increase replication factor to 2 on all collections:
```http
PUT /collections/{collection_name}
{
  "replication_factor": 2
}
```
2. Wait for all shards to replicate and reach `Active` state on both nodes.
3. Upgrade your SDKs to match each target version before upgrading the server.

**Upgrade sequence (3 rolling restarts):**

For each version step (1.15, 1.16, 1.17):

1. Stop node A, update its image tag, start node A
2. Wait for node A to rejoin and all shards to sync to `Active`
3. Stop node B, update its image tag, start node B
4. Wait for node B to rejoin and all shards to sync to `Active`
5. Verify cluster health before proceeding to the next version

**After reaching 1.17:**

Update your SDK to 1.17.x to match.

## Bottom line

Swapping straight to v1.17 with replication_factor 1 risks both data loss and downtime. Budget time for 3 sequential rolling upgrades, and bump replication factor to 2 first. This is a multi-hour operation, not a quick image swap.

More on replication and distributed deployment: https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication-factor
