

Your devops team's plan has **two critical problems** that will likely cause data loss or downtime. Let me break it down.

## Problem 1: You cannot jump from 1.14 to 1.17 directly

Qdrant only guarantees storage compatibility between **consecutive minor versions**. Jumping 1.14 to 1.17 skips two versions and can corrupt data or fail to start.

**You must upgrade step by step:**
```
1.14.x → 1.15.x → 1.16.x → 1.17.x
```

Each step requires the cluster to be fully running on version N before moving to N+1.

## Problem 2: replication_factor 1 means zero-downtime rolling restart is impossible

With `replication_factor: 1`, each shard exists on **exactly one node**. When that node goes down for upgrade, those shards are unavailable. There is no replica to serve traffic.

Qdrant's zero-downtime rolling upgrade requires `replication_factor: 2` or higher, so at least one replica stays online while a node restarts.

With your current setup, every restart causes a partial outage. Over 3 upgrade hops, that's at least 6 restart windows. This will violate your 99.9% SLA.

## Recommended plan

**Before the upgrade weekend:**

1. **Increase replication factor to 2** on all collections:
   ```http
   PUT /collections/{collection_name}
   {
     "replication_factor": 2
   }
   ```
   Wait for all shards to report `Active` state on both nodes before proceeding. Monitor with `GET /collections/{collection_name}/cluster`.

2. **Update your client SDKs** to 1.15.x first (SDKs should be upgraded before the server, per Qdrant's recommendation).

**During the upgrade (repeat for each version hop):**

3. **Rolling restart one node at a time:**
   - Stop node A, update image tag to next minor version, start node A
   - Wait for node A to rejoin and all shards to sync (`Active` state)
   - Stop node B, update image tag, start node B
   - Wait for full sync again

4. **Repeat step 3** for each hop: 1.14→1.15, then 1.15→1.16, then 1.16→1.17

5. **Upgrade client SDKs** to match each version as you go (or at minimum, upgrade to 1.17.x after the final server hop).

**After the upgrade:**

6. Optionally drop replication factor back to 1 if storage is a concern (though keeping it at 2 is strongly recommended for production with an uptime SLA).

## Time estimate concern

Three version hops with rolling restarts and sync waits on a 2-node cluster is not a quick operation. Each hop needs time for shard synchronization after each node restart. Budget the full weekend and test the process in staging first if possible.

**TL;DR:** Do not swap the tag directly to 1.17. You will skip storage migrations. And do not rolling-restart with replication_factor 1, as you will have downtime on every restart. Fix the replication factor first, then step through each minor version.
