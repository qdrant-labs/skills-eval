After adding nodes to a Qdrant cluster, shards don't automatically move. You need to manually replicate and then remove the old replicas.

## Steps to redistribute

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

Repeat for each shard you want to move. With 2 shards and 5 nodes, a good layout is:

| Shard | Current node | Move to |
|-------|-------------|---------|
| 0     | node 1 (101) | node 4 (104) |
| 1     | node 2 (102) | node 5 (105) |

**2. Wait for replication to finish.** Check transfer status:

```http
GET /collections/{collection_name}/cluster
```

Look for `shard_transfers` to be empty, meaning all transfers completed.

**3. Drop the old replicas once the new ones are active:**

```http
POST /collections/{collection_name}/cluster
{
  "drop_replica": {
    "shard_id": 0,
    "peer_id": 101
  }
}
```

**4. Verify the final layout:**

```http
GET /collections/{collection_name}/cluster
```

Confirm each shard shows state `"Active"` on the target nodes.

## Config recommendations

- **Set `replication_factor: 2`** if you want redundancy. This keeps a copy on both old and new nodes instead of moving shards entirely.
- **Use `write_consistency_factor: 1`** during migration to avoid write failures while replicas are transferring.
- With 5 nodes and 2 shards, consider **resharding to 5 shards** (one per node) for better load distribution. Qdrant 1.13+ supports dynamic resharding:

```http
POST /collections/{collection_name}/cluster
{
  "start_resharding": {
    "direction": "up",
    "peer_id": 104,
    "shard_key": null
  }
}
```

Repeat for node 105. This creates new shards and redistributes data automatically, which is cleaner than manual shard moves when scaling up significantly.

## Quick check: get your peer IDs

```http
GET /cluster
```

This returns all peer IDs so you know which numeric ID maps to which node.
