## The problem: segment fragmentation from soft deletes

Qdrant doesn't physically remove points on `delete()`. It marks them as deleted (soft delete) in the current segment. The data stays on disk and the deleted points still occupy space in the HNSW graph, degrading search performance because the graph traversal hits dead ends and has to backtrack.

Your nightly cron is creating a pattern where every segment accumulates a growing ratio of deleted-to-live points. After 6 months, segments that were built when the collection was young are now mostly tombstones. The optimizer's default thresholds are too conservative to trigger a rebuild in this scenario.

**Why manual optimizer doesn't help:** The default `deleted_threshold` is `0.2` (20%). If your segments have, say, 18% deleted points each, the optimizer never kicks in. But across many segments, the aggregate effect is severe: HNSW graphs are bloated, disk pages are sparse, and every search pays the cost.

## The fix

### 1. Lower the deleted threshold aggressively

```json
PUT /collections/{name}
{
  "optimizer_config": {
    "deleted_threshold": 0.1,
    "vacuum_min_vector_number": 1000,
    "default_segment_number": 2
  }
}
```

With a 3-month rolling window deleting ~1/90th of data nightly, segments accumulate deletions fast. A `0.1` threshold (10%) triggers compaction much sooner.

### 2. Switch to date-based partitioning with shard keys

This is the real fix for rolling-window workloads. Instead of deleting by filter across the whole collection, partition by time:

```python
# Create collection with shard key on month
client.create_collection(
    collection_name="social_posts",
    vectors_config=VectorParams(size=768, distance=Distance.COSINE),
    sharding_method=ShardingMethod.CUSTOM,
)

# Create per-month shards
client.create_shard_key("social_posts", shard_key="2026-01")
client.create_shard_key("social_posts", shard_key="2026-02")
client.create_shard_key("social_posts", shard_key="2026-03")

# Upsert with shard key
client.upsert(
    collection_name="social_posts",
    points=points,
    shard_key_selector="2026-03",
)

# Search across all active months
client.query_points(
    collection_name="social_posts",
    query=embedding,
    shard_key_selector=["2026-01", "2026-02", "2026-03"],
)
```

Then your nightly cron becomes:

```python
# Drop the entire expired shard. Instant, no tombstones.
client.delete_shard_key("social_posts", shard_key="2025-12")
```

This is O(1) instead of scanning every segment. Zero fragmentation. Disk is reclaimed immediately.

### 3. Immediate relief: force segment rebuild

To fix the current degraded state right now:

```json
PUT /collections/social_posts
{
  "optimizer_config": {
    "indexing_threshold": 100
  }
}
```

This forces the optimizer to rebuild all segments by temporarily setting the indexing threshold very low. After it finishes (monitor via `GET /collections/social_posts`), set it back:

```json
PUT /collections/social_posts
{
  "optimizer_config": {
    "indexing_threshold": 20000
  }
}
```

This will compact out all the tombstones and rebuild clean HNSW graphs. Expect a temporary CPU spike and briefly degraded performance during the rebuild.

### Summary

| Action | Effect | Timeline |
|---|---|---|
| Lower `deleted_threshold` to `0.1` | Prevents future buildup | Immediate config change |
| Force segment rebuild | Fixes current 200ms latency | Hours (one-time) |
| Migrate to shard-key partitioning | Eliminates the problem entirely | Requires migration |

The shard key approach is the correct architecture for any rolling-window workload. Filter-based bulk deletes will always cause fragmentation over time, no matter how you tune the optimizer.
