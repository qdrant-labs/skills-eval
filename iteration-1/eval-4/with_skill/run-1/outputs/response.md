Qdrant doesn't automatically redistribute shards when you add nodes. You need to manually move shards using the shard move API.

## The problem

With 2 shards across 5 nodes, you can only place shards on 2 nodes (without replication). The other 3 nodes sit idle. **2 shards is too few for 5 nodes.**

## Immediate fix: move shards to new nodes

Use the [shard move API](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=resharding) to manually redistribute:

```bash
# Move shard 0 from node 1 to node 4
curl -X POST 'http://localhost:6333/collections/{collection_name}/cluster' \
  -H 'Content-Type: application/json' \
  -d '{
    "move_shard": {
      "shard_id": 0,
      "from_peer_id": 1,
      "to_peer_id": 4
    }
  }'
```

But with only 2 shards and 5 nodes, you can't evenly distribute. At best you put 1 shard per node and 3 nodes have nothing.

## Better fix: increase shard count

Your shard count should be a multiple of your node count. For 5 nodes, you'd want 5 or 10 shards. The skill recommends **6-12 shards for 3-6 node clusters**.

Two options:

1. **Resharding** (Qdrant Cloud only): increases shard count in place. Not available for self-hosted deployments.

2. **Migrate to a new collection**: create a new collection with the right shard count, then migrate data:
   ```bash
   curl -X PUT 'http://localhost:6333/collections/my_collection_v2' \
     -H 'Content-Type: application/json' \
     -d '{
       "vectors": { "size": 768, "distance": "Cosine" },
       "shard_number": 10,
       "replication_factor": 2
     }'
   ```
   Then re-index your data into the new collection.

## Recommended target config

- **5 nodes, 10 shards, replication_factor: 2** gives 4 shard copies per node (10 shards x 2 replicas = 20 placements / 5 nodes = 4 per node). Even distribution, fault tolerant.

## Key takeaway

As the skill notes: **do not add nodes without rebalancing shards**, and **do not set shard_number that isn't a multiple of node count**. Over-provision shards initially to avoid this situation.
