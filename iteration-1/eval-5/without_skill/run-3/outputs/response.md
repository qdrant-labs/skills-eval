

Your devops team's plan has **two critical problems** that will likely cause downtime and possibly data loss.

## Problem 1: You cannot jump from 1.14 to 1.17 directly

Qdrant only guarantees storage compatibility between **consecutive minor versions**. Jumping 1.14 to 1.17 skips two versions and risks data corruption or failed startup.

**Required path:**
```
1.14.x → 1.15.x → 1.16.x → 1.17.x
```

Each step must fully complete (node starts, data migration finishes) before proceeding to the next.

## Problem 2: replication_factor 1 means zero-downtime rolling restart is impossible

With `replication_factor: 1`, each shard exists on **exactly one node**. When that node goes down for upgrade, those shards are unavailable. There is no replica to serve requests.

Zero-downtime rolling upgrades require `replication_factor: 2` or higher, so at least one replica stays online while the other node restarts.

**With your current setup, every node restart = partial outage.** This violates your 99.9% SLA.

## What to do instead

### Option A: Accept brief downtime windows (simplest)

Schedule a maintenance window. For each version step (1.14 → 1.15 → 1.16 → 1.17):

1. Stop node 1, upgrade image tag, start, wait until healthy
2. Stop node 2, upgrade image tag, start, wait until healthy
3. Verify cluster health before proceeding to next version

This means **3 upgrade cycles, each with downtime** while individual nodes restart. Budget ~5-10 min per node per step.

### Option B: Increase replication factor first (zero downtime)

Before upgrading, increase replication factor so each shard has a copy on both nodes:

```http
PATCH /collections/{collection_name}
{
  "replication_factor": 2
}
```

Wait for shard transfers to complete (check with `GET /collections/{collection_name}/cluster`), then do the rolling upgrade one node at a time through each version step. After upgrade, you can drop back to `replication_factor: 1` if storage is tight.

**This is the recommended approach for a 99.9% SLA.**

### Option C: Use Qdrant Cloud

Qdrant Cloud automates the step-by-step version migration and handles the intermediate versions for you. If you're self-hosting specifically to save cost, weigh that against the operational risk here.

## Pre-upgrade checklist

- **Backup**: Snapshot all collections before starting (`POST /collections/{name}/snapshots`)
- **SDK version**: Upgrade your client SDK to match each target version *before* upgrading the server at that step
- **Disk space**: Ensure enough headroom for migration artifacts at each step (~20-30% free)
- **Test in staging**: Run the full 1.14 → 1.15 → 1.16 → 1.17 path on a staging cluster with production data first

**Bottom line:** Do not swap the image tag to v1.17 directly. You must go step by step, and with `replication_factor: 1` you cannot avoid downtime unless you bump it to 2 first.
