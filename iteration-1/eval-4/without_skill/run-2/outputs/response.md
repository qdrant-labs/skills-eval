This is exactly the situation the Qdrant horizontal scaling docs warn about. Here's what's happening and how to fix it:

## Why nothing happened

Qdrant does **not** auto-rebalance shards when you add nodes. Your 2 shards are still pinned to the original nodes where they were created. The new nodes are idle because no one told Qdrant to move data there.

## Step 1: Increase shard count first

With 2 shards across 5 nodes, you can't distribute evenly no matter what. You need a shard count that's a multiple of your node count.

**For a 5-node cluster, use 10 shards** (2 per node). If you plan to stay at 5 nodes, this gives clean distribution.

However, there's a catch: **resharding (changing shard count on an existing collection) is only available in Qdrant Cloud, not self-hosted deployments.** For self-hosted, your options are:

1. **Create a new collection** with `shard_number: 10` and `replication_factor: 2`, then migrate data from the old collection.
2. **Over-provision shards** on future collections to avoid this problem (e.g., 10-15 shards for a 5-node cluster).

```http
PUT /collections/my_collection
{
  "vectors": {
    "size": 768,
    "distance": "Cosine"
  },
  "shard_number": 10,
  "replication_factor": 2
}
```

## Step 2: If you want to redistribute without changing shard count

If recreating the collection isn't feasible right now, you can manually move shards using the **shard move API** to at least get your 2 shards onto different nodes:

```http
POST /collections/my_collection/cluster
{
  "move_shard": {
    "shard_id": 0,
    "from_peer_id": 111,
    "to_peer_id": 444
  }
}
```

Get peer IDs from `GET /cluster` and shard placement from `GET /collections/my_collection/cluster`. But with only 2 shards across 5 nodes, 3 nodes will always be idle (unless replicas land on them).

## Recommended path forward

| Step | Action |
|------|--------|
| 1 | Create new collection with `shard_number: 10`, `replication_factor: 2` |
| 2 | Re-index/migrate data from old collection to new |
| 3 | Swap collection aliases so clients point to the new collection |
| 4 | Drop old collection |

This gives you 10 shards across 5 nodes (2 per node), plus 10 replicas distributed across the cluster for fault tolerance. Each node handles roughly equal load.

## Future-proofing

When creating collections, always pick a shard count that's a multiple of your expected max node count. For 3-6 node clusters, **6-12 shards** is the sweet spot. This avoids the painful migration you're about to do.
