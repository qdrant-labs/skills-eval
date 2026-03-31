## The Problem: Soft Deletes and Segment Fragmentation

Qdrant uses **soft deletes**. When you call `client.delete(filter=...)`, points are not physically removed. They get marked with a tombstone in the segment's ID tracker. The data (vectors, payloads) stays on disk. During search, the engine still loads these segments and skips deleted points post-scan.

After 6 months of nightly bulk deletes, you have segments full of tombstones. The optimizer's default thresholds are too conservative to trigger compaction on these zombie segments, so they pile up.

**Why manual optimizer didn't help:** the default `deleted_threshold` is `0.2` (20%). If your deletes are spread across many segments, no single segment hits 20% deleted, so the optimizer never triggers a merge+compact on any of them. But collectively, you're scanning 2-3x the actual live data.

## The Fix

### 1. Lower the deleted threshold to trigger compaction

```python
from qdrant_client import models

client.update_collection(
    collection_name="social_posts",
    optimizer_config=models.OptimizersConfigDiff(
        deleted_threshold=0.1,       # compact at 10% deleted (default 0.2)
        vacuum_min_vector_number=500, # don't skip small segments
    ),
)
```

This tells the optimizer to rewrite segments once 10% of their points are tombstoned. For a high-churn workload like yours, you may even want `0.05`.

### 2. Force a full compaction now (one-time recovery)

To clean up the existing mess, trigger indexing on all segments:

```python
# Force re-indexing by temporarily setting a very aggressive threshold
client.update_collection(
    collection_name="social_posts",
    optimizer_config=models.OptimizersConfigDiff(
        deleted_threshold=0.01,  # temporarily very aggressive
        flush_interval_sec=1,
    ),
)

# Wait for optimizers to finish
import time
while True:
    info = client.get_collection("social_posts")
    if info.optimizer_status == "ok":
        break
    time.sleep(5)

# Then set your production threshold
client.update_collection(
    collection_name="social_posts",
    optimizer_config=models.OptimizersConfigDiff(
        deleted_threshold=0.1,
        flush_interval_sec=5,
    ),
)
```

**Warning:** this will cause CPU/IO spike as segments are rewritten. Run during low-traffic hours.

### 3. Restructure your deletion pattern

Instead of filter-based deletes across the whole collection, consider time-partitioned sharding or a two-collection rotation:

```python
# Option A: Two-collection rotation (simpler)
# "social_posts_current" and "social_posts_previous"
# Every 45 days, swap: drop the old one, create a fresh one
# Search both with a multi-collection query
# Dropping a whole collection is instant, no tombstones

# Option B: Use a date-based payload index + scroll-then-delete by ID
# More targeted, avoids scattered tombstones across segments
client.create_payload_index(
    collection_name="social_posts",
    field_name="created_at",
    field_schema=models.PayloadSchemaType.DATETIME,
)
```

### 4. Recommended optimizer config for high-churn collections

```python
client.update_collection(
    collection_name="social_posts",
    optimizer_config=models.OptimizersConfigDiff(
        deleted_threshold=0.1,
        vacuum_min_vector_number=500,
        default_segment_number=4,       # fewer, larger segments
        max_segment_size=200_000,        # tune to your dataset
        memmap_threshold=50_000,         # mmap larger segments to reduce RAM
        flush_interval_sec=5,
    ),
)
```

### Why this happened

| Month | Live points | Tombstones | Segments scanned | Effective scan size |
|-------|------------|------------|-----------------|-------------------|
| 1     | 1M         | 0          | 4               | 1M                |
| 3     | 1M         | 300K       | 6               | 1.3M              |
| 6     | 1M         | 1.5M+      | 10+             | 2.5M+             |

The segment count grows because the optimizer creates new segments for incoming data but never compacts the old ones (tombstone ratio per-segment stays below threshold). Search latency scales with total scanned data, not live data.

**TL;DR:** Lower `deleted_threshold` to `0.1`, force a one-time compaction, and consider collection rotation for time-windowed data to avoid the tombstone problem entirely.
