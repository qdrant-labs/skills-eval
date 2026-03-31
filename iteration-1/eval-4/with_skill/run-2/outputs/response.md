## Why nothing happened

Qdrant does not automatically rebalance shards when you add nodes. Shards stay where they were created. With 2 shards on a 5-node cluster, you have 2 nodes with data and 3 nodes sitting idle.

## Immediate fix: move shards manually

Use the shard move API to redistribute. You can move one shard to a new node while keeping the other in place:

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

But here's the problem: **2 shards across 5 nodes will never distribute evenly.** At best you get 2 nodes with 1 shard each and 3 nodes with nothing.

## Should you increase shard count?

Yes. 2 shards is too few for a 5-node cluster. The skill recommends **6-12 shards for 3-6 node clusters**. For 5 nodes, use either:

- **5 shards** (1 per node, perfectly even)
- **10 shards** (2 per node, better parallelism and room to grow)

Pair this with `replication_factor: 2` so each shard has a replica on another node, giving you fault tolerance.

## How to increase shard count

Two options:

1. **Resharding** (Qdrant Cloud only): available as described in the [resharding docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=resharding). This is transparent to operations but time-consuming as it moves large amounts of data between nodes.

2. **Migrate to a new collection** (self-hosted or Cloud): create a new collection with the correct shard config, then re-index your data into it. This is the recommended path for self-hosted deployments since resharding is not available there.

## Recommended target config

```http
PUT /collections/{collection_name}
{
  "shard_number": 10,
  "replication_factor": 2
}
```

This gives you 10 shards x 2 replicas = 20 shard placements across 5 nodes = 4 per node. Even distribution, fault tolerant (can lose 1 node without data loss), and room to scale to ~10 nodes without resharding again.

## What to avoid

- Don't set shard count that isn't a multiple of your node count (causes uneven distribution)
- Don't use `replication_factor: 1` in production if you need fault tolerance
- Don't scale down RAM on the original nodes after rebalancing without load testing first
