

Your devops team's plan has **two critical problems** that will likely cause downtime and possible data loss. Let me break it down.

## Problem 1: You cannot skip minor versions

Qdrant storage compatibility is only guaranteed for **one minor version at a time**. Going 1.14 -> 1.17 directly is not supported. You must step through each minor version:

```
1.14.x -> 1.15.x -> 1.16.x -> 1.17.x
```

If you swap the image tag straight to 1.17, the node may fail to start or corrupt data because the storage migration logic only knows how to handle a single-version jump.

## Problem 2: Rolling restart won't give you zero downtime

You have `replication_factor: 1`. That means every shard exists on exactly **one node**. During a rolling restart, when you take a node down, all shards on that node become unavailable. With 2 nodes, roughly half your data goes offline each time.

Zero-downtime rolling upgrades require **`replication_factor: 2` or higher**, so that another node can serve requests while one is being upgraded.

## What to do instead

### Step 1: Increase replication factor before upgrading (if you need zero downtime)

```http
PATCH /collections/{collection_name}
{
    "replication_factor": 2
}
```

Wait for shard transfers to complete on **every collection** before proceeding. Monitor via `GET /collections/{collection_name}`. All shards should show `"state": "Active"` on both nodes.

### Step 2: Upgrade one minor version at a time with rolling restarts

For each version hop (1.14 -> 1.15, then 1.15 -> 1.16, then 1.16 -> 1.17):

1. Update the image tag on **node 1** to the next minor version
2. Restart node 1, wait for it to rejoin the cluster and all shards to become `Active`
3. Update the image tag on **node 2** to the same version
4. Restart node 2, wait for all shards to become `Active`
5. Verify cluster health: `GET /cluster` and `GET /collections/{name}/cluster`
6. Move to the next version

### Step 3: Update your SDKs

Upgrade your client SDK **before** each server upgrade. SDK 1.15.x first, then server 1.15.x, and so on. Major/minor versions of SDK and server should match.

## If you cannot increase replication factor (not enough resources)

You'll have partial downtime during each node restart. To minimize impact:

- Schedule a **maintenance window** (your SLA likely has provisions for planned maintenance)
- Do it off-peak
- Still upgrade one minor version at a time
- Still do rolling restarts (one node at a time) to keep at least half your data available

## The weekend plan (realistic timeline)

```
Friday evening:
  - Increase replication_factor to 2 on all collections
  - Wait for shard sync to complete (time depends on data size)

Saturday morning:
  - Rolling upgrade 1.14 -> 1.15 (both nodes)
  - Verify health, run smoke tests

Saturday afternoon:
  - Rolling upgrade 1.15 -> 1.16 (both nodes)
  - Verify health, run smoke tests

Sunday morning:
  - Rolling upgrade 1.16 -> 1.17 (both nodes)
  - Verify health, run full test suite
  - Optionally drop replication_factor back to 1 if resources are tight
```

**Bottom line:** Your devops team is wrong that a simple image swap works here. The backward compatibility guarantee only covers adjacent minor versions, and your replication factor doesn't support zero-downtime restarts. Do the stepped upgrade with increased replication, or accept a maintenance window.
