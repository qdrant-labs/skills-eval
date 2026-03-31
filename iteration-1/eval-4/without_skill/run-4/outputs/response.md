After adding nodes to a Qdrant cluster, shards don't automatically move. You need to manually replicate and then remove shards to rebalance.

## Step-by-step redistribution

**1. Check current shard distribution:**

```http
GET /collections/{collection_name}/cluster
```

This shows which shards live on which nodes (peer_id).

**2. Move shards to new nodes using replicate + drop:**

For each shard you want to move, first create a replica on the target node:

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

Then, once the replica is `Active` (check cluster info again), drop the old one:

```http
POST /collections/{collection_name}/cluster
{
  "drop_replica": {
    "shard_id": 0,
    "peer_id": 101
  }
}
```

**3. Recommended layout for 5 nodes, 2 shards:**

With replication factor 2 (recommended), you'd want something like:

| Shard | Replicas on nodes |
|-------|-------------------|
| 0     | node 1, node 4    |
| 1     | node 2, node 5    |

Node 3 stays as a spare or holds additional replicas for higher availability. If you want all 5 nodes active, increase replication factor to 3 or increase shard count.

**4. To reshard instead (increase shard count):**

If 2 shards across 5 nodes leaves capacity underutilized, you can create a new collection with more shards (e.g., 5) and migrate data. Qdrant does not support dynamic resharding of existing collections, so this requires recreating the collection:

```http
PUT /collections/{collection_name}
{
  "shard_number": 5,
  "replication_factor": 2,
  ...
}
```

Then re-index the data.

## Key points

- Shard movement is always manual: `replicate_shard` then `drop_replica`
- Always wait for the replica to reach `Active` state before dropping the source
- Use `?wait=false` on the replicate call if you don't want to block (it runs in background)
- Monitor transfer progress via `GET /collections/{collection_name}/cluster`
