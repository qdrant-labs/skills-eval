

Your devops team's plan has **two critical problems** that will likely cause downtime or data loss.

## Problem 1: You cannot jump from 1.14 to 1.17 directly

Qdrant only guarantees storage compatibility between **consecutive minor versions**. Jumping 1.14 to 1.17 skips two versions and risks data corruption or failed startup.

**Required upgrade path:**
```
1.14.x → 1.15.x → 1.16.x → 1.17.x
```

Each step must fully complete (node starts, data migration finishes) before moving to the next.

## Problem 2: replication_factor 1 means zero-downtime rolling restart is impossible

With `replication_factor: 1`, each shard exists on exactly **one node**. When that node goes down for upgrade, those shards are unavailable. There is no replica to serve requests.

Qdrant's zero-downtime rolling upgrade requires `replication_factor: 2` or higher, so that at least one replica remains online while the other node restarts.

**With your current setup, every upgrade step will cause partial unavailability**, which violates your 99.9% SLA.

## What to do instead

**Option A: Increase replication factor first (recommended)**

```http
PATCH /collections/{collection_name}
{
  "replication_factor": 2
}
```

Wait for Qdrant to fully replicate all shards across both nodes, then proceed with a rolling upgrade through each minor version. This gives you true zero-downtime upgrades.

**Option B: Schedule a maintenance window**

If you can't increase replication factor (e.g., disk space constraints), plan a maintenance window and accept brief downtime at each step:

1. Stop node A, upgrade to 1.15.x, start, wait for healthy
2. Stop node B, upgrade to 1.15.x, start, wait for healthy
3. Repeat for 1.16.x
4. Repeat for 1.17.x

During each node restart, shards owned by that node will be unavailable.

**Option C: Upgrade SDK first**

Regardless of which option you pick, upgrade your client SDKs to 1.17.x **before** starting the server upgrades. The SDK is backward compatible with older servers, and this avoids compatibility issues as you step through versions.

## Summary

| Issue | Your plan | Fix |
|---|---|---|
| Version jump 1.14 to 1.17 | Skip straight | Step through 1.15, 1.16, 1.17 |
| replication_factor 1 | Rolling restart | Increase to 2, or accept downtime window |
| SDK version | Not mentioned | Upgrade SDK to 1.17.x first |

Do not swap the image tag to v1.17 and roll. You will either fail to start or corrupt data by skipping intermediate storage migrations.
