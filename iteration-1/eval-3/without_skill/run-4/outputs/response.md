## The problem: segment fragmentation from soft deletes

Qdrant doesn't immediately remove deleted points from disk. `client.delete()` marks points as **soft-deleted** (a bitmask flip), but the data stays in the segment files. After 6 months of nightly bulk deletes, your segments are full of tombstoned points that:

1. **Still consume disk space** (vectors, payloads, indexes all remain)
2. **Still get touched during search** (HNSW graph traversal hits deleted nodes, checks the bitmask, skips them, but the I/O and cache pollution already happened)
3. **Fragment your segments** into many small, sparse segments with poor data locality

The optimizer *does* eventually merge and compact segments, but with your pattern (continuous steady-state deletes), it often can't keep up or doesn't trigger aggressively enough because no single segment crosses the cleanup threshold.

## The fix: force segment compaction

### 1. Immediate relief: trigger a collection-level re-index

```python
from qdrant_client import QdrantClient

client = QdrantClient(url="http://localhost:6333")

# Force vacuum by updating optimizer config temporarily
client.update_collection(
    collection_name="social_media_index",
    optimizer_config={
        "deleted_threshold": 0.1,      # compact when 10% of a segment is deleted (default is 0.2)
        "vacuum_min_vector_number": 100, # don't skip small segments
        "flush_interval_sec": 1,
    },
)
```

The key parameter is `deleted_threshold`. Default is `0.2` (20%). With a 3-month rolling window and nightly deletes, each segment accumulates deleted points gradually, and many segments sit at 15-19% deleted, never triggering compaction. Lowering this to `0.1` forces cleanup earlier.

### 2. Better deletion strategy: replace filter-delete with collection aliasing

The filter-delete-and-hope-optimizer-catches-up pattern is the root cause. Switch to a **time-partitioned collection rotation**:

```python
from qdrant_client.models import CreateAlias, DeleteAlias

# You maintain 3 collections: month_01, month_02, month_03
# Your app always queries the alias "social_media_index"

# When month_01 expires:
# 1. Create month_04
client.create_collection("social_media_2026_04", vectors_config=your_config)

# 2. Swap the alias to cover months 02, 03, 04
# Use multiple collection search instead:
client.delete_alias("social_media_index")
client.create_alias("social_media_index", "social_media_2026_04")

# 3. Drop the old collection entirely (instant, no fragmentation)
client.delete_collection("social_media_2026_01")
```

Or simpler: use **two collections** with a swap. Keep a "current" and "previous" collection behind an alias, rotate monthly. Dropping a whole collection is O(1) and reclaims all disk instantly, no compaction needed.

### 3. If you must keep the single-collection pattern

Update your optimizer config permanently and add an explicit compaction trigger after your nightly delete:

```python
# In your nightly cron, after the delete:
client.delete(
    collection_name="social_media_index",
    points_filter=older_than_90_days,
)

# Force optimizer to run by briefly lowering thresholds
client.update_collection(
    collection_name="social_media_index",
    optimizer_config={
        "deleted_threshold": 0.05,  # very aggressive: compact at 5% deleted
        "max_segment_number": 8,    # force merging small segments
    },
)

# After optimizer finishes (monitor via collection info), restore normal values
# or just leave it aggressive if your write throughput can handle it
```

Monitor compaction progress:

```python
info = client.get_collection("social_media_index")
for segment in info.segments:
    print(f"points: {segment.points_count}, deleted: {segment.deleted_count}")
```

### 4. Recommended production config for rolling-window workloads

```yaml
optimizer_config:
  deleted_threshold: 0.1
  vacuum_min_vector_number: 100
  max_segment_number: 10
  default_segment_number: 4
  flush_interval_sec: 5
```

## TL;DR

Your deletes are soft-deletes. The optimizer's default `deleted_threshold: 0.2` is too lenient for your access pattern. Lower it to `0.1`, or better yet, switch to time-partitioned collections and drop expired ones entirely. The disk climb is dead vectors; the latency climb is HNSW traversing tombstoned nodes.
