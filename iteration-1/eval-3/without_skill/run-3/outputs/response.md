## The problem

Qdrant soft-deletes points (marks them in a deletion bitmap). The HNSW graph nodes and payload indexes for deleted points stick around until the optimizer merges and rebuilds segments. With continuous bulk deletes, you get:

- Bloated HNSW graphs full of dead nodes (slower traversal)
- Wasted RAM and disk
- Optimizer constantly trying to catch up with compaction

## Better approach: collection rotation with aliases

Instead of deleting points from a live collection, create time-bucketed collections and swap an alias.

**Setup: one collection per month, one alias for search**

```python
from qdrant_client import QdrantClient

client = QdrantClient(url="http://localhost:6333")

# Create monthly collections
client.create_collection(
    collection_name="posts_2026_03",
    vectors_config=VectorParams(size=768, distance=Distance.COSINE),
    optimizers_config=OptimizersConfigDiff(
        indexing_threshold=20000,  # build HNSW after 20k points
        memmap_threshold=50000,
    ),
)

# Point the alias at active months
client.update_collection_aliases(
    change_aliases_operations=[
        CreateAliasOperation(
            create_alias=CreateAlias(
                collection_name="posts_2026_03",
                alias_name="posts_search",
            )
        ),
    ]
)
```

**Search always hits the alias:**

```python
client.query_points(
    collection_name="posts_search",  # alias, not real name
    query=embedding,
    limit=20,
)
```

**Monthly rotation cron (replaces your delete cron):**

```python
# 1. Create next month's collection
client.create_collection(collection_name="posts_2026_04", ...)

# 2. Swap alias to new + current month (drop the 3-month-old one)
client.update_collection_aliases(
    change_aliases_operations=[
        # Remove old month from alias
        DeleteAliasOperation(delete_alias=DeleteAlias(alias_name="posts_search")),
        # Recreate alias pointing to current month
        CreateAliasOperation(
            create_alias=CreateAlias(
                collection_name="posts_2026_04",
                alias_name="posts_search",
            )
        ),
    ]
)

# 3. Drop the expired collection entirely - instant, no fragmentation
client.delete_collection("posts_2026_01")
```

**To search across all 3 active months**, use the search with prefetch across multiple collections, or run parallel searches against each and merge results client-side.

## If you want a single collection (simpler but less ideal)

Tune the optimizer to compact more aggressively after deletes:

```yaml
# collection config
optimizers_config:
  deleted_threshold: 0.1       # trigger segment rebuild when 10% of points are deleted (default 0.2)
  vacuum_min_vector_number: 500 # compact smaller segments too
  flush_interval_sec: 2        # flush WAL faster
```

```python
client.update_collection(
    collection_name="posts",
    optimizer_config=OptimizersConfigDiff(
        deleted_threshold=0.1,
        vacuum_min_vector_number=500,
    ),
)
```

This helps but doesn't eliminate the problem. The optimizer still has to rebuild HNSW segments, which is CPU-intensive and causes latency spikes during compaction.

## Recommendation

Go with collection rotation. Dropping a collection is O(1) with zero fragmentation. You get:

- No HNSW graph bloat from soft deletes
- No optimizer CPU spikes from segment compaction
- Predictable, stable latency
- Cleaner capacity planning (each collection has a known size)

The alias swap is atomic, so searches never hit a missing collection.
