Qdrant doesn't automatically rebalance shards when you add nodes. You need to manually move shards to the new nodes using the shard move API.

## The problem

With 2 shards across 5 nodes, you can only place shards on 2 nodes (or 4 if you have replicas). The new nodes sit empty because there aren't enough shards to distribute.

## Immediate fix: move shard replicas

If you have `replication_factor: 2`, you can move replicas to the new nodes:

```http
POST /collections/{collection_name}/cluster
{
  "move_shard": {
    "shard_id": 0,
    "from_peer_id": <original_node_peer_id>,
    "to_peer_id": <new_node_peer_id>
  }
}
```

Repeat for each shard/replica you want to relocate. You can find peer IDs via `GET /cluster`.

## The real problem: 2 shards is too few for 5 nodes

2 shards can never evenly distribute across 5 nodes. Even with `replication_factor: 2` (4 total shard copies), one node will always be empty.

Your options:

1. **Resharding** (Qdrant Cloud only): increase shard count to 5 or 10 so shards distribute evenly. See [Resharding docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=resharding). Not available for self-hosted deployments.

2. **Migrate to a new collection** with the right shard count: create a new collection with `shard_number: 5` or `10` (a multiple of your node count), then re-index your data. This is the self-hosted path.

3. **Scale to 4 nodes instead of 5**: with 2 shards and `replication_factor: 2`, you get 4 shard copies that distribute perfectly across 4 nodes.

## Recommendation

If you're on Qdrant Cloud, use resharding to go to 5 or 10 shards. If self-hosted, either go with 4 nodes instead of 5, or create a new collection with `shard_number: 10` and migrate. For future clusters, over-provision shards from the start (6-12 shards for 3-6 nodes) so you have room to grow without resharding.
