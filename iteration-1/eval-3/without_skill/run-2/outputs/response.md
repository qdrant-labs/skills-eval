## The problem: segment fragmentation from soft deletes

Qdrant doesn't physically remove points on `delete()`. It marks them as deleted (soft delete) in a bitmap. Your nightly cron is creating a pattern where:

1. Every night, thousands of points get soft-deleted across many segments
2. The segments still contain the deleted vectors on disk and in HNSW indexes
3. HNSW graph traversal still visits deleted nodes (they're skipped at filter time, but the graph edges remain)
4. Over 6 months, you've accumulated segments where 30-80% of points are tombstoned

This is why disk keeps growing (dead data never gets reclaimed) and searches slow down (HNSW traverses ghost nodes).

## Why manual optimizer didn't help

The default optimizer thresholds are tuned for organic workloads, not bulk-delete-heavy ones. The `indexing_optimizer` and `merge_optimizer` may not trigger compaction aggressively enough when segments have high tombstone ratios but haven't hit the merge size threshold.

## The fix

### 1. Tune the optimizer to compact aggressively after deletes

```yaml
# collection config
optimizers_config:
  deleted_threshold: 0.1       # compact when 10% of segment is deleted (default 0.2)
  vacuum_min_vector_number: 500 # don't skip small segments
  flush_interval_sec: 5
  max_segment_number: 0        # let Qdrant decide
```

```python
client.update_collection(
    collection_name="social_posts",
    optimizer_config=models.OptimizersConfigDiff(
        deleted_threshold=0.1,
        vacuum_min_vector_number=500,
    ),
)
```

`deleted_threshold: 0.1` is the key setting. It tells the vacuum optimizer to rebuild a segment when just 10% of its points are deleted, instead of waiting until 20% (default). For a retention-window workload, this is critical.

### 2. Force a full compaction now to recover

After updating the config, trigger a full re-index to clean up the 6 months of accumulated garbage:

```python
# Create a temporary empty segment to force optimizer to re-process all segments
client.update_collection(
    collection_name="social_posts",
    optimizer_config=models.OptimizersConfigDiff(
        indexing_threshold=0,  # force re-indexing
    ),
)

# Wait for optimizer to finish
import time
while True:
    info = client.get_collection("social_posts")
    if info.optimizer_status == "ok":
        break
    time.sleep(5)

# Restore normal threshold
client.update_collection(
    collection_name="social_posts",
    optimizer_config=models.OptimizersConfigDiff(
        indexing_threshold=20000,  # back to default
    ),
)
```

### 3. Restructure your deletion strategy

Instead of filter-based deletes scattered across all segments, use **collection aliasing with rotation**:

```python
# Instead of deleting from one collection, maintain rolling collections

# Week 1-12: write to "social_posts_q1"
# Week 13-24: write to "social_posts_q2"
# Alias "social_posts" always points to active collections

# When Q1 data expires, drop the whole collection (instant, no fragmentation)
client.delete_collection("social_posts_q1")
```

This avoids the fragmentation problem entirely. Dropping a collection is O(1), no tombstones, no vacuum needed.

If aliasing is too much restructuring, at minimum **batch your deletes by segment locality**. Right now your filter delete hits every segment. If you can partition by time (e.g., a `created_day` payload index), your deletes will concentrate in fewer segments, making vacuum more efficient.

### 4. Monitor going forward

Check segment health periodically:

```python
info = client.get_collection("social_posts")
for segment in info.segments:
    deleted_ratio = segment.deleted_count / (segment.points_count + segment.deleted_count)
    if deleted_ratio > 0.15:
        print(f"segment {segment} has {deleted_ratio:.0%} tombstones")
```

**Expected results after fix:** disk usage should drop 30-50% after the forced compaction, and search latency should return to the 15-25ms range once segments are clean.
