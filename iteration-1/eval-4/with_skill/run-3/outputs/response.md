## Why nothing happened

Qdrant does not automatically rebalance shards when you add nodes. Shards stay where they were created. With 2 shards on a 5-node cluster, you have 2 nodes with data and 3 empty nodes.

## Immediate fix: move shards manually

Use the shard move API to redistribute. You need to move shard replicas to the new nodes:

```http
POST /collections/{collection_name}/cluster
{
  "move_shard": {
    "shard_id": 0,
    "from_peer_id": {original_node_peer_id},
    "to_peer_id": {new_node_peer_id}
  }
}
```

But here's the core problem: **2 shards across 5 nodes will never distribute evenly.** At best you get 2 nodes with 1 shard each and 3 idle nodes.

## Should you increase shard count?

Yes. 2 shards is too few for 5 nodes. The skill recommends **6-12 shards for 3-6 node clusters**. For 5 nodes, go with **10 shards** (2 per node, evenly divisible).

However, there's a catch:

- **Resharding is only available in Qdrant Cloud** ([docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=resharding)). It's not available for self-hosted deployments.
- Resharding is transparent to user operations (searches and updates continue working) but is time-consuming since it moves large amounts of data between nodes.

## If you're self-hosted

Since resharding isn't available for self-hosted, your options are:

1. **Spin up a new cluster** with 5 nodes and 10 shards, then migrate data to it. This is the cleanest path.
2. **Live with uneven distribution** by moving the 2 shards to 2 of the 5 nodes and using the remaining 3 nodes only for replicas (set `replication_factor: 2` or `3` to put replica shards on the empty nodes).

Option 2 in practice:

```http
PUT /collections/{collection_name}
{
  "replication_factor": 3
}
```

This creates 2 additional replicas per shard, spreading read load across more nodes. It doesn't split the data, but it does utilize the new nodes for query throughput.

## Going forward

Over-provision shards from the start. When creating collections on a cluster you expect to grow, set `shard_number` to a multiple of your target node count (e.g., 10 or 12), not your current node count. Also keep `replication_factor: 2` minimum for fault tolerance and zero-downtime maintenance.
