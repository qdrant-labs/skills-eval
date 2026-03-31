## Why nothing happened

Qdrant does not automatically rebalance shards when you add nodes. Shards stay where they were created. With 2 shards on a 5-node cluster, you have 2 nodes with data and 3 nodes sitting idle.

## Immediate fix: move shards manually

Use the shard move API to redistribute. With 2 shards across 5 nodes, you can only place each shard on one node, so 3 nodes will always be empty. You need to move shards to different nodes if the current placement is suboptimal, but you can't spread 2 shards across 5 nodes evenly.

```bash
# Move a shard from one node to another
curl -X POST 'http://localhost:6333/collections/{collection_name}/cluster' \
  -H 'Content-Type: application/json' \
  -d '{
    "move_shard": {
      "shard_id": 0,
      "from_peer_id": 111,
      "to_peer_id": 444
    }
  }'
```

Get peer IDs from `GET /cluster` and shard placement from `GET /collections/{collection_name}/cluster`.

## You should increase shard count

2 shards on 5 nodes is a bad ratio. The skill recommends **6-12 shards for 3-6 node clusters**. For 5 nodes, go with **5 or 10 shards** so they divide evenly across nodes.

**However, there's a catch with resharding:**

- If you're on **Qdrant Cloud**: resharding is available and works transparently during operations (with some performance impact). See the [resharding docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=resharding).
- If you're **self-hosted**: resharding is not available. Your options are:
  1. Create a new collection with the correct shard count (e.g., `shard_number: 10`) and migrate data into it
  2. Over-provision shards on new collections going forward

## Recommended target config

```json
{
  "shard_number": 10,
  "replication_factor": 2
}
```

This gives you 2 shards per node across 5 nodes, with each shard replicated once (20 shard placements total across 5 nodes = 4 per node). That's even distribution with fault tolerance.

## Key takeaways

- Qdrant never auto-rebalances. Adding nodes just adds capacity; you must move or create shards explicitly.
- `shard_number` should always be a multiple of your node count to avoid uneven distribution.
- With `replication_factor: 2`, you can lose a node without downtime. With `replication_factor: 1`, you can't guarantee that even for point-level operations.
- Don't scale down RAM on existing nodes after redistribution without load testing first.
