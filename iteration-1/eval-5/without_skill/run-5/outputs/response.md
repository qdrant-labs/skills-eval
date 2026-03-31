

Your devops team's plan has **two critical problems** that will likely cause downtime or data loss.

## Problem 1: You cannot skip minor versions

Storage compatibility is only guaranteed for **one minor version at a time**. Jumping 1.14 to 1.17 directly risks data corruption or failed startup.

You must upgrade step by step:

```
1.14.x → 1.15.x → 1.16.x → 1.17.x
```

Each hop requires the cluster to be fully running on version N before upgrading to N+1.

## Problem 2: replication_factor 1 means rolling restart = downtime

A rolling upgrade with zero downtime only works with **replication_factor 2 or higher**. With `replication_factor: 1`, each shard exists on exactly one node. When that node goes down for upgrade, those shards are unavailable. With a 2-node cluster, you lose roughly half your data availability on each restart.

This is incompatible with a 99.9% SLA.

## What to do instead

### Option A: Increase replication factor before upgrading (recommended)

```http
PATCH /collections/{collection_name}
{
    "replication_factor": 2
}
```

Wait for shard replication to complete on every collection, then proceed with the step-by-step rolling upgrade. This gives you zero-downtime upgrades. After the upgrade, you can drop back to `replication_factor: 1` if storage is a concern.

### Option B: Scheduled maintenance window

If you can't increase replication (disk constraints, etc.):

1. Schedule a maintenance window
2. Stop all traffic
3. **Snapshot every collection** before each version hop
4. Upgrade one minor version at a time: 1.14 → 1.15 → 1.16 → 1.17
5. Verify health after each hop before proceeding
6. Restore traffic

### Upgrade sequence (per minor version hop)

```bash
# 1. Update your SDK first to match the TARGET version
# e.g., before upgrading server to 1.15, update SDK to 1.15.x

# 2. Snapshot all collections (safety net)
curl -X POST 'http://localhost:6333/collections/{name}/snapshots'

# 3. Upgrade node 1: update image tag, restart
# 4. Verify node 1 is healthy
curl http://node1:6333/healthz

# 5. Upgrade node 2: update image tag, restart
# 6. Verify node 2 is healthy
curl http://node2:6333/healthz

# 7. Verify cluster consensus
curl http://localhost:6333/cluster

# Repeat for next minor version
```

## Summary

| Issue | Your plan | Fix |
|---|---|---|
| Version jump 1.14→1.17 | Skip 3 minors | Step through 1.15, 1.16, 1.17 |
| replication_factor 1 | Rolling restart loses shards | Bump to 2 before upgrade, or use maintenance window |
| SDK version | Not mentioned | Update SDK to target version **before** each server hop |
| Backups | Not mentioned | Snapshot every collection before each hop |

Do not swap the tag and rolling restart this weekend. You will either hit storage incompatibility errors or violate your SLA.
