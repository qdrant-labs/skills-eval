Two issues with your setup that make this upgrade risky:

## Problem 1: Replication factor 1 means downtime during upgrades

Rolling upgrades without downtime require **replication factor 2 or higher**. With RF=1, each shard exists on only one node. When that node restarts during upgrade, those shards are unavailable.

## Problem 2: You must upgrade one minor version at a time

Storage compatibility is only guaranteed between adjacent minor versions. You cannot jump from 1.14 to 1.17 directly. The required path is:

```
1.14 → 1.15 → 1.16 → 1.17
```

That's **three separate upgrade cycles**, each with potential downtime.

## Safest upgrade path

**Step 0: Increase replication factor (strongly recommended)**

You have 2 nodes but RF=1, so you're not using them for redundancy. Before upgrading, increase RF to 2:

```http
PATCH /collections/{collection_name}
{
    "replication_factor": 2
}
```

Wait for all shards to replicate fully before proceeding. Verify with:

```http
GET /collections/{collection_name}/cluster
```

All shard replicas should show `"state": "Active"`.

**Step 1: Upgrade SDKs first**

At each step, upgrade your client SDK to the target minor version *before* upgrading the server. For example, upgrade SDK to 1.15.x, then upgrade the server to 1.15.x.

**Step 2: Rolling upgrade, one minor version at a time**

With RF=2, you can do rolling upgrades without downtime:

1. Upgrade node 1 to 1.15. Wait for it to rejoin and all replicas to become `Active`.
2. Upgrade node 2 to 1.15. Wait for all replicas to become `Active`.
3. Repeat for 1.16, then 1.17.

**Step 3: Verify after each minor version**

After each step, confirm:
- All collections are healthy (`GET /collections`)
- All shard replicas are `Active` (`GET /collections/{name}/cluster`)
- Search results are correct (run a sanity query)

## If you cannot increase RF

If you must stay at RF=1, you will have downtime at each step. In that case:

1. **Snapshot every collection** before each upgrade: `POST /collections/{name}/snapshots`
2. Upgrade one node at a time, but expect shard unavailability while that node is down
3. Keep snapshots as rollback insurance

## Summary

| Config | Downtime per step | Total steps | Risk |
|---|---|---|---|
| RF=1 (current) | Yes, per node restart | 3 | High, no redundancy |
| RF=2 (recommended) | None (rolling) | 3 | Low |

The single best thing you can do before starting is bump replication factor to 2. You already have the nodes for it.
