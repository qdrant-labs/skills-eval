Qdrant doesn't automatically redistribute shards when you add nodes. You need to manually move shards using the shard move API.

## The problem

With 2 shards across 5 nodes, you can only place shards on 2 nodes (or 4 with replication_factor: 2). The remaining nodes sit idle. 2 shards don't divide evenly across 5 nodes, so you'll always have uneven distribution.

## Redistribute with the shard move API

Move a shard replica to a new node:

```bash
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

```bash
# Check cluster status and peer IDs
GET /cluster

# Check shard distribution
GET /collections/{collection_name}/cluster
```

Then plan moves so shards land on different nodes.

## The real issue: shard count is too low

2 shards across 5 nodes will never distribute well. The skill recommends **6-12 shards for 3-6 node clusters**. With only 2 shards, most of your new nodes will have no data regardless of how you move things.

Your options:

1. **Resharding** (Qdrant Cloud only): increase shard count in-place. Not available for self-hosted. See [resharding docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=resharding).

2. **Create a new collection with correct shard count and migrate data**: spin up a new collection with `shard_number: 6` (or 10, both divide well across 5 nodes), then re-index your data into it. This is the recommended path for self-hosted deployments.

3. **Use replication to spread load**: if you can't re-shard, increase `replication_factor` so replicas land on the new nodes. This doesn't add capacity (same data copied), but it does spread read load.

## Going forward

When creating the new collection:

```bash
PUT /collections/{collection_name}
{
  "vectors": { "size": 768, "distance": "Cosine" },
  "shard_number": 10,
  "replication_factor": 2
}
```

10 shards across 5 nodes = 2 shards per node (4 with replication), evenly balanced. Over-provisioning shards initially avoids this exact problem when you need to scale later.
