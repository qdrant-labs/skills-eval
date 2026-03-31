This is a common gotcha. Here's what's happening and how to fix it.

## Why nothing happened

Qdrant does **not** automatically rebalance shards when you add nodes. Your collection has 2 shards on a 5-node cluster, so 2 nodes hold a shard each, and the 3 new nodes sit idle. Adding nodes only gives the cluster capacity; you must explicitly move or replicate shards.

## Immediate fix: move shards to the new nodes

Use the **shard move API** to redistribute. You need to manually replicate and then move shards to the new nodes.

Move a shard from one node to another:

```http
POST /collections/{collection_name}/cluster
{
  "move_shard": {
    "shard_id": 0,
    "from_peer_id": 101,
    "to_peer_id": 104
  }
}
```

Get your peer IDs from `GET /cluster` and your shard distribution from `GET /collections/{collection_name}/cluster`. Then issue move operations to spread shards across nodes.

With only 2 shards on 5 nodes, you can only place each shard on one node (or use replicas to fill the others). This is your real problem.

## Should you increase the shard count?

**Yes.** 2 shards on 5 nodes means at best 2 nodes serve data and 3 are wasted. The recommended shard count for a 5-node cluster is **5 or 10 shards**, so each node holds an equal number (1 or 2 shards per node).

However, there's a catch: **resharding (changing shard count on an existing collection) is only available in Qdrant Cloud, not self-hosted deployments.**

### If you're on Qdrant Cloud:

```http
POST /collections/{collection_name}/cluster
{
  "resharding": {
    "start": {
      "shard_number": 5
    }
  }
}
```

This redistributes data transparently, though it's time-consuming for large datasets.

### If you're self-hosted:

You have two options:

1. **Recreate the collection** with the correct shard count and re-index:
```http
PUT /collections/{collection_name}
{
  "vectors": { "size": 768, "distance": "Cosine" },
  "shard_number": 5,
  "replication_factor": 2
}
```

2. **Use replicas** to get utilization on the extra nodes without changing shard count. With `replication_factor: 3`, each of your 2 shards gets 3 copies, using all 5 nodes (but this duplicates data, not distributes it):
```http
POST /collections/{collection_name}/cluster
{
  "replicate_shard": {
    "shard_id": 0,
    "from_peer_id": 101,
    "to_peer_id": 104
  }
}
```

## Recommended config going forward

For a 5-node cluster:

| Setting | Value | Reason |
|---|---|---|
| `shard_number` | 5 or 10 | Evenly divisible by node count |
| `replication_factor` | 2 | Fault tolerance without tripling storage |
| Nodes | 5 | Minimum 3 for consensus, 5 gives headroom |

This gives you 5 shards x 2 replicas = 10 shard placements across 5 nodes = 2 per node, evenly balanced.

## Key takeaway

Always set `shard_number` to a multiple of your node count **at collection creation time**. Over-provision shards slightly (e.g., 6 shards on 3 nodes) so you have room to grow without resharding.
