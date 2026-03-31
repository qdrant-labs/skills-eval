## The Problem: Segment Tombstone Accumulation

Qdrant uses **soft deletes**. When you call `client.delete(filter=...)`, points are marked with tombstones but not physically removed from the HNSW graph or storage. The optimizer merges segments and cleans up tombstones, but with a nightly bulk delete pattern, you're creating a steady buildup of dead points that the default optimizer config can't keep up with.

After 6 months, a significant fraction of each segment's points are tombstones. The HNSW graph still traverses deleted nodes during search (then discards them), which is why latency climbs proportionally. Disk doesn't shrink because the old segment files aren't reclaimed until a full segment rebuild.

## Why the Manual Optimizer Didn't Help

The default optimizer thresholds are tuned for low-delete workloads. With your pattern, segments may not hit the conditions that trigger a full rebuild vs. a lightweight merge. Running the optimizer "manually" via the API just re-triggers the same logic with the same thresholds.

## The Fix

### 1. Tune the Optimizer for High-Delete Workloads

```http
PUT /collections/social_search
{
  "optimizers_config": {
    "deleted_threshold": 0.1,
    "vacuum_min_vector_number": 500,
    "default_segment_number": 2,
    "max_segment_size": 200000
  }
}
```

Key parameter: **`deleted_threshold`** (default is `0.2`, meaning 20% of a segment must be tombstones before rebuild). Drop it to `0.1` or even `0.05`. This triggers segment rebuilds sooner, keeping the HNSW graph clean.

**`vacuum_min_vector_number`**: minimum segment size before vacuum kicks in. Lower it if your segments are small.

### 2. Switch from Filter-Delete to Collection Aliasing with Rolling Collections

This is the real fix for retention-window workloads. Instead of deleting from one collection, use time-bucketed collections behind an alias:

```python
from qdrant_client import QdrantClient

client = QdrantClient(url="http://localhost:6333")

# Create monthly collections
# social_search_2026_01, social_search_2026_02, social_search_2026_03

# Point the alias at the active set
client.update_collection_aliases(
    change_aliases_operations=[
        # Search alias covers last 3 months
        {"create_alias": {"collection_name": "social_search_2026_03", "alias_name": "social_current"}},
        # Drop the expired month entirely
        {"delete_alias": {"alias_name": "social_2025_12"}},
    ]
)

# Then delete the expired collection (instant, no tombstones)
client.delete_collection("social_search_2025_12")
```

Benefits:
- **Zero tombstones.** Dropping a collection is instant and reclaims all disk.
- **No optimizer pressure.** Active collections have clean HNSW graphs.
- **Predictable disk usage.** Each month's collection is self-contained.

Search across multiple collections by querying each and merging results client-side, or use a search alias pointing to all active collections.

### 3. Immediate Recovery for the Current Collection

To fix your existing degraded collection right now:

```python
# Force a full re-index by creating a snapshot, recreating, and restoring
# OR use the indexing_threshold trick to force segment rebuilds:

client.update_collection(
    collection_name="social_search",
    optimizer_config={
        "indexing_threshold": 100,  # force re-indexing of small segments
        "deleted_threshold": 0.01, # aggressively rebuild any segment with deletes
    }
)

# Wait for optimizers to finish (watch collection info until status is "green")
# Then restore normal thresholds
```

Alternatively, if you can afford downtime, recreate the collection from a clean data export. This is the fastest path to a clean HNSW graph.

### 4. Monitor Going Forward

Check the segment health periodically:

```http
GET /collections/social_search
```

Watch `points_count` vs `indexed_vectors_count` in the response. A growing gap means tombstones are accumulating again. Also monitor `segments_count`: too many small segments means the optimizer is fragmenting rather than consolidating.

## TL;DR

| Cause | Fix |
|---|---|
| Soft deletes leave tombstones in HNSW graph | Lower `deleted_threshold` to `0.1` |
| Default optimizer can't keep up with bulk nightly deletes | Switch to rolling collections with aliases (best) |
| Existing collection is already degraded | Force rebuild via aggressive optimizer config or recreate from clean data |

The rolling collection approach eliminates the problem entirely. Filter-based deletion in retention-window workloads is an antipattern in any system that uses LSM-style or append-style storage, and Qdrant's segment architecture has the same characteristic.
