Qdrant doesn't automatically redistribute shards when you add nodes. You need to manually move shards using the shard move API.

## The problem

With 2 shards across 5 nodes, you can only place each shard on 2 nodes max (with replication). The remaining nodes sit idle. 2 shards don't divide evenly across 5 nodes, so you'll always have uneven distribution.

## Immediate fix: move shards manually

Use the [shard move API](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=resharding) to redistribute:

```http
POST /collections/{collection_name}/cluster
{
  "move_shard": {
    "shard_id": 0,
    "from_peer_id": 101,
    "to_peer_id": 104,
    "method": "stream_records"
  }
}
```

Get your peer IDs and current shard distribution first:

```http
GET /collections/{collection_name}/cluster
```

This shows which shards live on which nodes.

## The real issue: shard count

2 shards across 5 nodes is a bad ratio. Even after moving, you can only use 2 nodes (or up to 4 with `replication_factor: 2`). One node will always be empty.

**Recommended fix:** increase your shard count. For 5 nodes, use 5 or 10 shards so they distribute evenly. Options:

1. **If on Qdrant Cloud:** use resharding to increase shard count online.
2. **If self-hosted:** resharding is not available. Create a new collection with the correct shard count (e.g., `shard_number: 10`) and migrate your data.

## Better target config for 5 nodes

```json
{
  "shard_number": 10,
  "replication_factor": 2
}
```

This gives each node 4 shards (10 shards x 2 replicas = 20 shard placements / 5 nodes = 4 per node), balancing load evenly.

## Going forward

The skill recommends over-provisioning shards initially (6-12 for 3-6 node clusters) to avoid this exact situation. A shard count that's a multiple of your node count prevents uneven distribution.
