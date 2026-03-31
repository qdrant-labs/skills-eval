Here's what's happening and how to fix it.

## Why nothing happened

Qdrant does **not** auto-rebalance shards when you add nodes. Shards stay where they were created. With 2 shards on a 3-node cluster, those 2 shards live on 2 of the original 3 nodes. Adding 2 more nodes (now 5 total) changes nothing unless you explicitly move shards.

## Immediate fix: move shards manually

Use the **shard move API** to redistribute. With only 2 shards across 5 nodes, you can only place each shard on one node, so at best 2 of 5 nodes will hold data. That's the core problem.

Move a shard to a new node:

```http
POST /collections/{collection_name}/cluster
{
  "move_shard": {
    "shard_id": 0,
    "to_peer_id": <new_node_peer_id>,
    "from_peer_id": <current_node_peer_id>
  }
}
```

Get peer IDs from `GET /cluster` and shard placement from `GET /collections/{collection_name}/cluster`.

## The real problem: 2 shards is too few

With 5 nodes and 2 shards, you can never distribute evenly. You need a shard count that's a multiple of your node count (or at least evenly divisible).

**Recommended config for 5 nodes:**

| Setting | Value | Why |
|---|---|---|
| `shard_number` | 5 or 10 | Divisible by node count, 1-2 shards per node |
| `replication_factor` | 2 | Fault tolerance, survive 1 node loss |

For a 5-node cluster, **10 shards with replication_factor 2** gives you 2 shards + 2 replicas per node, which is well-balanced.

## How to fix the shard count

**If you're on Qdrant Cloud:** Use the resharding API. It's transparent to reads/writes but time-consuming.

**If you're self-hosted:** Resharding is not available. Your options:

1. **Create a new collection** with the correct shard count (`shard_number: 10`) and migrate data using scroll + upsert
2. **Use replication as a workaround**: you can add replicas of existing shards to the new nodes, which at least distributes read load (but doesn't split the data)

To add a replica to a new node:

```http
POST /collections/{collection_name}/cluster
{
  "replicate_shard": {
    "shard_id": 0,
    "to_peer_id": <new_node_peer_id>,
    "from_peer_id": <current_node_peer_id>
  }
}
```

## Recommendation

If this is production and you can tolerate a migration window: create a new collection with `shard_number: 10`, `replication_factor: 2`, migrate data, then swap. This gives you proper distribution across all 5 nodes and room to grow.

If you need a quick fix now: replicate existing shards to new nodes so they at least share read load, then plan the full migration.
