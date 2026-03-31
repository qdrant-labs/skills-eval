No, that plan has two critical problems that could cause data loss and downtime. Let me break it down.

## Problem 1: You cannot skip minor versions

Storage compatibility is only guaranteed for **one minor version at a time**. Going from 1.14 directly to 1.17 risks data corruption or failed startup.

You must upgrade step by step:

```
1.14.x → 1.15.x → 1.16.x → 1.17.x
```

Each step requires the cluster to be fully healthy before moving to the next version.

## Problem 2: replication_factor 1 means downtime during rolling restart

Zero-downtime rolling upgrades require **replication_factor 2 or higher**. With replication_factor 1, each shard exists on only one node. When that node restarts, those shards are unavailable.

With a 99.9% uptime SLA, this is a risk you cannot take.

## Recommended plan

### Step 1: Increase replication factor before upgrading

```http
PATCH /collections/{collection_name}
{
    "replication_factor": 2
}
```

Do this for every collection. Wait for all shards to reach `Active` state on both nodes before proceeding. More on replication: [Replication factor docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication-factor)

### Step 2: Upgrade one minor version at a time, rolling restart

For each version hop (1.14→1.15, 1.15→1.16, 1.16→1.17):

1. **Upgrade your SDK first** to the target minor version
2. Roll node A to the new image tag, wait for it to rejoin and all shards to sync
3. Roll node B to the new image tag, wait for healthy state
4. Verify cluster health before starting the next hop

### Step 3: (Optional) Scale replication factor back down

Once on 1.17 and stable, you can drop replication_factor back to 1 if storage cost is a concern. But for a 99.9% SLA, keeping it at 2 is strongly recommended anyway.

## Summary

| Your team's plan | Reality |
|---|---|
| Jump 1.14 → 1.17 | Storage compat only guaranteed ±1 minor version |
| Rolling restart with RF=1 | Zero-downtime rolling upgrade requires RF ≥ 2 |
| "Backward compatible" | Only between adjacent minor versions |

Budget the weekend for 3 sequential upgrades with replication enabled. Do not shortcut this.
