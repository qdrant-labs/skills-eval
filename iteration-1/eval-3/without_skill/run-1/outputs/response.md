## The Problem: Segment Fragmentation from Deletes

Qdrant uses soft deletes internally. When you delete points, they're marked as deleted but still occupy space in segments and still get scanned during search (then filtered out). Over time, segments accumulate dead points, degrading both memory usage and search latency.

The cron-delete approach is the worst pattern for this exact reason.

## Better Approach: Collection Rotation with Aliases

Instead of deleting from a single collection, use **time-bucketed collections** behind an **alias**. This gives you instant, zero-fragmentation cleanup.

### Setup: Monthly Collections Behind an Alias

```python
from qdrant_client import QdrantClient

client = QdrantClient(url="http://localhost:6333")

# create collections for each active month
for month in ["2026-01", "2026-02", "2026-03"]:
    client.create_collection(
        collection_name=f"posts-{month}",
        vectors_config=models.VectorParams(size=768, distance=models.Distance.COSINE),
        # optimize for write-heavy ingest
        optimizers_config=models.OptimizersConfigDiff(
            indexing_threshold=20000,  # delay indexing until bulk ingest settles
            memmap_threshold=50000,
        ),
    )

# create alias pointing to all active collections
# for searching across months, use a single alias
client.update_collection_aliases(
    change_aliases_operations=[
        models.CreateAliasOperation(
            create_alias=models.CreateAlias(
                collection_name="posts-2026-03",
                alias_name="posts-current",
            )
        ),
    ]
)
```

### Monthly Rotation (replaces your cron delete)

```python
def rotate_month(client, new_month: str, expired_month: str):
    """Drop the oldest month, add the new one. Zero fragmentation."""

    # create next month's collection
    client.create_collection(
        collection_name=f"posts-{new_month}",
        vectors_config=models.VectorParams(size=768, distance=models.Distance.COSINE),
    )

    # swap alias to new month
    client.update_collection_aliases(
        change_aliases_operations=[
            models.CreateAliasOperation(
                create_alias=models.CreateAlias(
                    collection_name=f"posts-{new_month}",
                    alias_name="posts-current",
                )
            ),
        ]
    )

    # drop expired collection entirely. instant, no fragmentation
    client.delete_collection(f"posts-{expired_month}")
```

### Search Across All Active Months

Query each monthly collection and merge results:

```python
from qdrant_client import models

async def search_recent_posts(client, query_vector, limit=10):
    """Search across all active monthly collections."""
    active_months = ["2026-01", "2026-02", "2026-03"]

    results = []
    for month in active_months:
        hits = client.query_points(
            collection_name=f"posts-{month}",
            query=query_vector,
            limit=limit,
        ).points
        results.extend(hits)

    # re-rank merged results by score
    results.sort(key=lambda p: p.score, reverse=True)
    return results[:limit]
```

## If You Must Use a Single Collection

If collection rotation is too much operational overhead, at minimum configure the optimizer to aggressively compact after deletes:

```yaml
# collection optimizer config
optimizers_config:
  deleted_threshold: 0.1     # trigger compaction when 10% of a segment is deleted (default 0.2)
  vacuum_min_vector_number: 500  # compact smaller segments too
  flush_interval_sec: 2
```

```python
client.update_collection(
    collection_name="posts",
    optimizer_config=models.OptimizersConfigDiff(
        deleted_threshold=0.1,
    ),
)
```

This forces more frequent segment merges to reclaim space, but it still costs CPU during compaction. The rotation approach avoids this entirely.

## Recommendation

**Use collection rotation.** Dropping a collection is O(1), reclaims all resources instantly, and leaves zero fragmentation in your active collections. It's the standard pattern for time-windowed data in Qdrant. Your cron job becomes a 5-line rotation script instead of a bulk delete.
