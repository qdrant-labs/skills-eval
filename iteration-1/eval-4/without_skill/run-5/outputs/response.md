After adding nodes to a Qdrant cluster, shards don't automatically redistribute. You need to manually move or replicate shards to the new nodes.

## Redistribute shards to new nodes

Use the **replicate + move** approach via the cluster API:

### 1. Check current shard distribution

```bash
GET /collections/{collection_name}/cluster
```

This shows which shards live on which peer IDs. Note the `peer_id` values for your new nodes.

### 2. Move shards to new nodes

Use the `move_shard` operation to transfer a shard from an existing node to a new one:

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

Repeat for each shard you want to redistribute. With 2 shards across 5 nodes, a reasonable layout might be:

| Shard | Primary | Replicas |
|-------|---------|----------|
| 0     | Node 1  | Node 4   |
| 1     | Node 2  | Node 5   |

Node 3 can hold replicas of both shards for redundancy.

### 3. If you want replicas (recommended), use `replicate_shard` first

```bash
POST /collections/{collection_name}/cluster
{
  "replicate_shard": {
    "shard_id": 0,
    "from_peer_id": 101,
    "to_peer_id": 104
  }
}
```

This copies the shard without removing it from the source. After replication completes, you can optionally drop the original replica if you want to free up space on the old node:

```bash
POST /collections/{collection_name}/cluster
{
  "drop_replica": {
    "shard_id": 0,
    "peer_id": 101
  }
}
```

### 4. Consider resharding for better distribution

With only 2 shards across 5 nodes, you can't fully utilize all nodes. Consider resharding to increase shard count:

```bash
POST /collections/{collection_name}/cluster
{
  "start_resharding": {
    "direction": "up",
    "peer_id": 104,
    "shard_key": null
  }
}
```

This creates a new shard on the target node. Repeat for the other new node. Going from 2 to 4-5 shards gives you better parallelism across all nodes.

### Key points

- Shard transfers happen in the background and stream data from source to target
- Monitor transfer progress via `GET /collections/{collection_name}/cluster` (look for `transfers` array)
- Only one transfer per shard at a time
- Transfers are safe: the source shard stays active until the transfer completes, so reads are unaffected during redistribution
