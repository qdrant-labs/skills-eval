There are two critical issues with your setup that make this upgrade risky. Here's what you need to know:

## Problem 1: Replication factor 1 means downtime

With replication factor 1, each shard exists on only one node. You **cannot do a zero-downtime rolling upgrade**. Rolling upgrades require replication factor 2+ so that when one node goes down for upgrade, another node still serves that shard's data.

**Fix before upgrading:** Increase replication factor to 2 on all collections:

```http
PATCH /collections/{collection_name}
{
    "replication_factor": 2
}
```

Wait for all shards to fully replicate before starting the upgrade. Verify with:

```http
GET /collections/{collection_name}/cluster
```

Every shard should show `"state": "Active"` on both nodes.

## Problem 2: You must upgrade one minor version at a time

Storage compatibility is only guaranteed between adjacent minor versions. Jumping 1.14 to 1.17 directly **will risk data corruption or incompatibility**.

**Required path:**
```
1.14.x → 1.15.x → 1.16.x → 1.17.x
```

## Recommended upgrade procedure

1. **Increase replication factor to 2** on all collections, wait for full sync
2. **Upgrade SDKs first** to 1.15.x in your application code
3. **Rolling upgrade nodes** to 1.15.x (one node at a time, wait for it to rejoin and sync)
4. **Repeat steps 2-3** for 1.16.x, then 1.17.x
5. After reaching 1.17.x, optionally drop replication factor back to 1 if you don't want to keep it

At each version step, verify cluster health before proceeding to the next:

```http
GET /cluster
GET /collections/{collection_name}/cluster
```

## If you can't increase replication factor (not enough disk space)

You'll need to accept downtime at each step. Take a snapshot before each upgrade:

```http
POST /collections/{collection_name}/snapshots
```

Then stop the cluster, upgrade both nodes simultaneously, and restart. Do this three times (once per minor version hop). Keep the snapshots until you've confirmed the new version is stable.

**If you're on Qdrant Cloud**, the step-by-step migration is automated and you can go directly from 1.14 to 1.17. Use the [qcloud CLI](https://github.com/qdrant/qcloud-cli) to manage it.
