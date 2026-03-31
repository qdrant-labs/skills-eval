## Why nothing happened

Qdrant does not automatically rebalance shards when you add nodes. Shards stay where they were created. With 2 shards on a 5-node cluster, you have 2 nodes with data and 3 empty nodes.

## Immediate fix: move shards manually

Use the shard move API to redistribute. With 2 shards and 5 nodes, you can only place 1 shard per node on 2 of 5 nodes, so 3 nodes will always be idle. You need to move shards explicitly:

```bash
# Move shard from one node to another
curl -X POST "http://localhost:6333/collections/{collection_name}/cluster" \
  -H "Content-Type: application/json" \
  -d '{
    "move_shard": {
      "shard_id": 0,
      "from_peer_id": {source_node_peer_id},
      "to_peer_id": {target_node_peer_id}
    }
  }'
```

But this only moves shards around. It doesn't split them. You still only have 2 shards for 5 nodes.

## The real problem: shard count

2 shards across 5 nodes is a bad ratio. You can't evenly distribute 2 shards across 5 nodes. This is exactly the situation the skill warns about:

> Do not set `shard_number` that isn't a multiple of node count (uneven distribution)

**Recommended shard count for a 5-node cluster: 5 or 10 shards.** This gives you 1-2 shards per node with even distribution.

## How to fix the shard count

Two options:

1. **Resharding** (Qdrant Cloud only): Available via the [resharding API](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=resharding). This is transparent to operations but time-consuming as it moves large amounts of data between nodes.

2. **Migrate to a new collection** (self-hosted): Create a new collection with `shard_number: 5` (or 10) and `replication_factor: 2`, then re-index your data into it. This is the recommended path for self-hosted deployments since resharding is not available there.

## Recommendation

If you're on **Qdrant Cloud**: use resharding to go to 5 or 10 shards, then the cluster will distribute evenly.

If you're **self-hosted**:
1. Create a new collection with `shard_number: 10, replication_factor: 2` (10 shards gives you 2 per node with room to grow)
2. Migrate data from the old collection
3. Swap your application to the new collection
4. Delete the old collection

Also consider whether you actually need 5 nodes. The skill recommends 6-12 shards for 3-6 node clusters. If your data fits on 3 nodes, you could stay at 3 nodes with 6 shards and `replication_factor: 2` instead, which is the most basic recommended distributed configuration.
