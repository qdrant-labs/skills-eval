## The Problem: Tombstone Fragmentation

Your cron-based delete approach is the "filter-and-delete" strategy. The performance degradation happens because deletes in Qdrant don't immediately reclaim space. They create tombstones that degrade search quality until the optimizer compacts segments. With millions of social media posts being deleted regularly, the optimizer can't keep up.

## Recommended: Shard Rotation

Switch to **shard rotation** with [user-defined sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding). Instead of deleting individual points, you drop entire shard keys, which reclaims all resources instantly with zero fragmentation.

### Setup

1. Create the collection with user-defined sharding:

```python
client.create_collection(
    collection_name="social_posts",
    vectors_config=vectors_config,
    sharding_method="custom",
)
```

2. Create one shard key per month (matching your 3-month window):

```python
# Pre-create shard keys for each active month
for month in ["2026-01", "2026-02", "2026-03", "2026-04"]:
    client.create_shard_key("social_posts", shard_key=month)
```

3. Ingest posts into the current month's shard key:

```python
client.upsert(
    collection_name="social_posts",
    points=points,
    shard_key_selector="2026-03",
)
```

4. Monthly rotation (replace your cron delete job):

```python
# Create next month's shard key BEFORE the month starts
client.create_shard_key("social_posts", shard_key="2026-04")

# Drop the month that just fell outside the 3-month window
client.delete_shard_key("social_posts", shard_key="2025-12")
```

### Why This Fixes Your Problem

| | Filter-and-delete (current) | Shard rotation |
|---|---|---|
| Delete cost | Tombstones degrade search until compaction | Instant, full resource reclaim |
| Optimizer load | High (constant compaction) | None on delete |
| Query performance | Degrades between compactions | Stable |
| Disk reclaim | Async, delayed | Immediate |

### Operational Notes

- **Pre-create the next month's shard key** a day or two before the month boundary. If it doesn't exist when writes arrive, you get failures.
- **Queries work across all shard keys by default**, so no application changes needed for search. But you can optionally scope queries to specific months with `shard_key_selector` for efficiency.
- If you want finer granularity (e.g., weekly rotation for a 3-month window = 12 shard keys), that works too. More shard keys means more granular expiration but slightly more operational overhead.
- If you eventually want **hot/cold tiering** (recent month on fast nodes, older months on cheaper storage), shard placement lets you pin shard keys to specific nodes without changing the collection structure.
