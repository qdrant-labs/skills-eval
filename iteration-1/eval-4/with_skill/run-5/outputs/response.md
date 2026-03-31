Qdrant doesn't automatically redistribute shards when you add nodes. You need to manually move shards using the shard move API.

## The problem

You have 2 shards across 3 nodes, now 5 nodes. With only 2 shards, at most 2 nodes can hold primary data. The other 3 nodes sit idle. Adding nodes alone doesn't trigger rebalancing.

## How to redistribute

Use the [cluster API to move shards](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=resharding) between nodes:

```bash
POST /collections/{collection_name}/cluster
{
  "move_shard": {
    "shard_id": 0,
    "from_peer_id": 101,
    "to_peer_id": 104
  }
}
```

Replace `peer_id` values with your actual node IDs. You can find them via:

```bash
GET /cluster
```

## The deeper issue

2 shards across 5 nodes is a poor fit. You can only place each shard on one node (plus replicas), so most nodes will remain underutilized. Your options:

1. **Resharding** (Qdrant Cloud only): increase shard count to 5 or 10 so shards distribute evenly across all 5 nodes.

2. **Use replication to spread load**: set `replication_factor: 3` or higher so replicas land on the extra nodes. This doesn't split data further but does spread read traffic.

3. **Recreate the collection** with a better shard count: create a new collection with `shard_number: 5` (or 10), then migrate data. This is the cleanest path for self-hosted deployments where resharding isn't available.

## Recommendation

If you're on **Qdrant Cloud**, use resharding to go to 5 or 10 shards, then the distribution handles itself.

If you're **self-hosted**, the best path is to create a new collection with `shard_number: 5` and `replication_factor: 2`, migrate your data, then swap. Over-provision shards slightly (e.g., 10) so future node additions don't require another migration.

For the immediate fix, use the shard move API to at least place one shard per node pair, but know that 2 shards across 5 nodes will always leave capacity on the table.
