After adding nodes to a Qdrant cluster, shards don't automatically move. You need to manually replicate and then remove the old replicas.

## Step-by-step redistribution

**1. Create new replicas on the new nodes:**

```http
POST /collections/{collection_name}/cluster
{
  "replicate_shard": {
    "shard_id": 0,
    "from_peer_id": 101,
    "to_peer_id": 104
  }
}
```

```http
POST /collections/{collection_name}/cluster
{
  "replicate_shard": {
    "shard_id": 1,
    "from_peer_id": 102,
    "to_peer_id": 105
  }
}
```

Replace `peer_id` values with your actual node IDs. Get them from:

```http
GET /cluster
```

**2. Wait for replication to finish.** Monitor with:

```http
GET /collections/{collection_name}/cluster
```

Each shard replica should show `"state": "Active"` before proceeding.

**3. Remove the old replicas you want to drop:**

```http
POST /collections/{collection_name}/cluster
{
  "drop_replica": {
    "shard_id": 0,
    "peer_id": 101
  }
}
```

## Recommended layout for 5 nodes, 2 shards

With 5 nodes you have room for replication factor 2 while spreading load:

| Shard | Replica 1 | Replica 2 |
|-------|-----------|-----------|
| 0     | Node 1    | Node 4    |
| 1     | Node 2    | Node 5    |

Node 3 stays available for future growth or a third shard.

Alternatively, if you want all 5 nodes active, increase to `replication_factor: 2` and spread replicas across all nodes so each node holds roughly one shard replica.

## If you want automatic balancing

Qdrant doesn't auto-rebalance today. If you want more even distribution without manual moves, you can **re-shard** the collection (increase shard count to match node count). This requires recreating the collection with more shards:

```http
PUT /collections/{collection_name}
{
  "shard_number": 5,
  "replication_factor": 2,
  ...
}
```

Then re-index your data. This gives one shard per node, which is the most even distribution.

## Key points

- `replicate_shard` copies data to a new node while keeping the original
- `drop_replica` removes a shard copy from a node
- Always verify replicas are `Active` before dropping the source
- `move_shard` does replicate + drop in one operation but is less safe (if interrupted, you could lose data). Prefer the two-step approach for production.
