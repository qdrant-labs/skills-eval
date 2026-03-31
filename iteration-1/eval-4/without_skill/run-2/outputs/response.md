After adding nodes to a Qdrant cluster, shards don't automatically redistribute. You need to manually move or replicate shards to the new nodes.

## Redistribute shards to new nodes

Use the **replicate + move** shard API to transfer shards from existing nodes to the new ones.

**Step 1: Check current shard distribution**

```bash
GET /collections/{collection_name}/cluster
```

This shows which shards live on which `peer_id`. You'll see all shards on nodes 0, 1, 2.

**Step 2: Move shards to new nodes**

Use the `move` operation to relocate a shard replica from an old node to a new one:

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

This creates a replica on the target node, syncs data, then removes the source replica. It's a safe, zero-downtime operation.

**Step 3: Plan your target layout**

With 5 nodes and 2 shards (assuming replication factor of 1), a balanced layout would be:

| Shard | Node |
|-------|------|
| 0     | node 3 (new) |
| 1     | node 4 (new) |

Or if you have `replication_factor: 2`, spread replicas across old and new nodes for fault tolerance.

**Step 4: If you want more parallelism, reshard**

2 shards across 5 nodes means some nodes sit idle. Consider resharding to 5 shards:

```bash
POST /collections/{collection_name}/cluster
{
  "resharding": {
    "direction": "up",
    "peer_id": 104,
    "shard_id": 2
  }
}
```

Repeat for each new shard you want to create on each new node. This splits data more evenly and lets all 5 nodes serve queries in parallel.

## Key points

- **Shard moves are online**: reads continue during transfer, no downtime.
- **One move at a time** per collection is safest. Wait for each to complete before starting the next (check status via the cluster endpoint).
- **Resharding** (adding more shards) gives better parallelism than just moving 2 shards across 5 nodes. With only 2 shards, 3 nodes will always be idle (or only hold replicas).
- After redistribution, verify balance with `GET /collections/{collection_name}/cluster` again.
