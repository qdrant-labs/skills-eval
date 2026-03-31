## Why nothing happened

Qdrant does not automatically rebalance shards when you add nodes. Shards stay where they were created. With 2 shards on a 5-node cluster, you have 2 nodes with data and 3 nodes sitting idle.

## Immediate fix: move shards manually

Use the shard move API to redistribute. With 2 shards across 5 nodes, the best you can do is put each shard on a different node, leaving 3 nodes empty. That's not great.

```bash
# Move shard 0 from node A to node D
curl -X POST 'http://localhost:6333/collections/{collection_name}/cluster' \
  -H 'Content-Type: application/json' \
  -d '{
    "move_shard": {
      "shard_id": 0,
      "from_peer_id": <source_node_id>,
      "to_peer_id": <target_node_id>
    }
  }'
```

You can check peer IDs via `GET /cluster`.

## Should you increase shard count?

Yes. 2 shards on 5 nodes is a bad ratio. The skill recommends **shard count be a multiple of node count** for even distribution. For a 5-node cluster, 5 or 10 shards would distribute evenly.

However, there's a catch:

- **Resharding** (changing shard count in-place) is only available in **Qdrant Cloud**, not self-hosted. See the [resharding docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=resharding).
- For self-hosted, your options are:
  1. **Spin up a new collection** with the correct shard count (e.g., 10 shards for 5 nodes) and migrate data into it.
  2. **Over-provision shards** on the new collection so you don't hit this again when adding nodes later.

## Recommended target config

For a 5-node cluster, a good setup would be:

```json
{
  "shard_number": 10,
  "replication_factor": 2
}
```

This gives 2 shards per node with each shard replicated, providing even distribution and fault tolerance.

## Key takeaways

- Qdrant never auto-rebalances. You must move shards explicitly or reshard.
- Always set `shard_number` as a multiple of your node count.
- For 3-6 node clusters, the recommended range is 6-12 shards.
- If you plan to grow, over-provision shards upfront (e.g., 10-12) so future node additions just need shard moves, not resharding.
- Don't use `replication_factor: 1` in production if you need fault tolerance.
