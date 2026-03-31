Qdrant does **not** automatically rebalance shards when you add nodes. Shard placement is fixed at collection creation time. You need to manually move or replicate shards to the new nodes.

## Current problem

With 2 shards on a 3-node cluster (now 5 nodes), nodes 4 and 5 have nothing to do. Even if you move shards around, 2 shards across 5 nodes means 3 nodes sit idle. You almost certainly want more shards.

## Recommended fix: recreate with more shards

You can't increase shard count on an existing collection. You need to create a new collection with more shards and migrate data.

```http
PUT /collections/your_collection
{
  "vectors": { ... },
  "shard_number": 5,
  "replication_factor": 2,
  "on_disk_payload": true
}
```

**Why 5 shards:** one per node gives even distribution. With `replication_factor: 2`, each shard has one replica, so every node holds ~2 shard copies total. This gives you both distribution and fault tolerance.

If the collection is large and you want more parallelism per query, `shard_number: 10` (2 per node) is also reasonable, but start with 5.

## If you can't recreate: manual shard moves

Move existing shards to spread them across nodes using the replicate + move API:

```http
POST /collections/your_collection/cluster
{
  "replicate_shard": {
    "shard_id": 0,
    "from_peer_id": 1,
    "to_peer_id": 4
  }
}
```

Then promote the replica and remove the original:

```http
POST /collections/your_collection/cluster
{
  "move_shard": {
    "shard_id": 1,
    "from_peer_id": 2,
    "to_peer_id": 5
  }
}
```

But with only 2 shards across 5 nodes, this still leaves 3 nodes underutilized. Manual moves are a band-aid here.

## Migration strategy (zero downtime)

1. Create the new collection with 5 shards on the same cluster
2. Use the [scroll API](https://qdrant.tech/documentation/concepts/points/#scroll-points) to read all points from the old collection
3. Batch upsert into the new collection (use batches of 100-500 points)
4. Switch your application to the new collection name
5. Delete the old collection

```python
from qdrant_client import QdrantClient

client = QdrantClient(host="your-host", port=6333)

offset = None
while True:
    result = client.scroll(
        collection_name="old_collection",
        limit=500,
        offset=offset,
        with_payload=True,
        with_vectors=True,
    )
    points, offset = result
    if not points:
        break
    client.upsert(
        collection_name="new_collection",
        points=points,
    )
    if offset is None:
        break
```

## Key takeaway

General rule for shard count: **at least one shard per node**, ideally equal to node count for even distribution. With replication, each node ends up holding `(shard_number * replication_factor) / node_count` shard copies. For your 5-node cluster, `5 shards * replication_factor 2 = 10 shard copies / 5 nodes = 2 per node`, which is balanced.
