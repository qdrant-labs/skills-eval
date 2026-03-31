Here's what's happening and how to fix it.

## Why nothing happened

Qdrant does **not** automatically rebalance shards when you add nodes. Shards stay where they were created. With 2 shards on a 3-node cluster, those 2 shards landed on 2 of the original 3 nodes. Adding 2 more nodes (now 5 total) changes nothing without manual intervention.

## Step 1: Manually move shards to the new nodes

Use the [shard move API](https://qdrant.tech/documentation/guides/distributed_deployment/#moving-shards) to redistribute:

```bash
# Move shard 0 from its current node to one of the new nodes
curl -X POST "http://localhost:6333/collections/{collection_name}/cluster" \
  -H "Content-Type: application/json" \
  -d '{
    "move_shard": {
      "shard_id": 0,
      "from_peer_id": <original_node_peer_id>,
      "to_peer_id": <new_node_peer_id>
    }
  }'
```

Check your current shard placement first:

```bash
curl "http://localhost:6333/collections/{collection_name}/cluster"
```

This shows which `peer_id` holds which shard. Use this to plan your moves.

## Step 2: Yes, increase shard count

2 shards across 5 nodes means at best 2 nodes do work and 3 sit idle. You cannot distribute 2 shards evenly across 5 nodes.

**Recommended shard count for 5 nodes: 5 or 10 shards.** This gives you 1-2 shards per node with even distribution. For a 3-6 node cluster, 6-12 shards is the general recommendation, but the key rule is: **shard count should be a multiple of node count**.

### The catch: resharding is limited

- **Qdrant Cloud**: resharding is available and handles this transparently
- **Self-hosted**: resharding is **not available**. Your options:
  1. **Create a new collection** with the correct shard count and migrate data into it
  2. **Over-provision shards from the start** on future collections

### Migration approach for self-hosted

```bash
# Create new collection with proper shard config
curl -X PUT "http://localhost:6333/collections/{new_collection}" \
  -H "Content-Type: application/json" \
  -d '{
    "vectors": {
      "size": <your_dim>,
      "distance": "Cosine"
    },
    "shard_number": 5,
    "replication_factor": 2
  }'
```

Then scroll through the old collection and upsert into the new one. With `replication_factor: 2` on 5 nodes, each shard has a replica on another node, giving you fault tolerance (can lose 1 node without downtime).

## Config recommendation summary

| Parameter | Current | Recommended |
|---|---|---|
| `shard_number` | 2 | 5 or 10 |
| `replication_factor` | unknown | 2 |
| Nodes | 5 | 5 (good) |

**For future collections**, always set `shard_number` as a multiple of your node count and plan for growth. Over-provisioning shards (e.g., 10 shards on 5 nodes) gives you room to add nodes later without needing to reshard.
