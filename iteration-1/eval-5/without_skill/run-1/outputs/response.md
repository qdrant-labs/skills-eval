You have two compounding risks here. Let me break them down.

## Risk 1: Replication factor 1 means no rolling upgrade

Rolling upgrades (zero-downtime) require **replication factor 2 or higher**. With RF=1, each shard exists on only one node. When that node goes down for upgrade, those shards are unavailable. You **will** have downtime windows during each upgrade step.

## Risk 2: Three minor version gap requires step-by-step migration

Storage compatibility is only guaranteed between adjacent minor versions. You cannot jump 1.14 → 1.17 directly. You must go:

**1.14 → 1.15 → 1.16 → 1.17**

Each step requires the cluster to fully start, apply any internal storage migrations, and stabilize before proceeding to the next version.

## Safest upgrade path

### Before you start
1. **Snapshot every collection** as your rollback safety net:
   ```bash
   curl -X POST 'http://localhost:6333/collections/{collection_name}/snapshots'
   ```
   Download snapshots to external storage. Do this for every collection.

2. **Upgrade your SDKs first** to match each target version before upgrading the server (e.g., upgrade SDK to 1.15.x before upgrading server to 1.15.x).

### For each version step (repeat 3 times)

Since you have RF=1 and 2 nodes, you need to stop the whole cluster for each step:

1. Stop all Qdrant nodes
2. Update the Qdrant binary/image to the next minor version (e.g., 1.14 → 1.15)
3. Start all nodes
4. Wait for the cluster to become healthy and all shards to report `Active` state:
   ```bash
   curl 'http://localhost:6333/cluster'
   curl 'http://localhost:6333/collections/{name}/cluster'
   ```
5. Run a few test queries to verify data integrity
6. Proceed to the next version step

### After reaching 1.17

**Strongly consider increasing replication factor to 2:**

```bash
curl -X PATCH 'http://localhost:6333/collections/{collection_name}' \
  -H 'Content-Type: application/json' \
  -d '{"replication_factor": 2}'
```

With 2 nodes and RF=2, every shard will have a replica on both nodes. Future upgrades become rolling (zero-downtime), and you get fault tolerance if a node dies.

## Summary

| Step | Version | Downtime expected |
|------|---------|-------------------|
| 1 | 1.14 → 1.15 | Yes (full cluster restart) |
| 2 | 1.15 → 1.16 | Yes (full cluster restart) |
| 3 | 1.16 → 1.17 | Yes (full cluster restart) |

Three maintenance windows, snapshots before each. No shortcuts. If you're on Qdrant Cloud, the step-by-step migration is automated and you can upgrade directly.
