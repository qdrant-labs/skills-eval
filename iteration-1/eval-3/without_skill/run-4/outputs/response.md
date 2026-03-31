The performance degradation you're seeing is expected. When Qdrant deletes points, they're soft-deleted (marked as deleted but still in segments). The Vacuum Optimizer eventually cleans these up, but with continuous bulk deletes on a 3-month rolling window, you're constantly fighting segment fragmentation and triggering reindexing.

## Better approach: Collection rotation with aliases

Instead of deleting from a live collection, use **collection aliasing** to atomically swap entire collections. Your search clients always query the alias, never the collection name directly.

### How it works

1. Your app queries alias `social_posts` (not the real collection name)
2. Monthly (or weekly), build a new collection in the background with only the last 3 months of data
3. Atomically swap the alias to the new collection
4. Drop the old collection

### Implementation

```python
from qdrant_client import QdrantClient
from qdrant_client.models import (
    VectorParams, Distance,
    CreateAliasOperation, DeleteAliasOperation,
    CreateAlias, DeleteAlias,
)

client = QdrantClient(url="http://localhost:6333")

# 1. Create the new collection
new_name = "social_posts_2026_q1"
client.create_collection(
    collection_name=new_name,
    vectors_config=VectorParams(size=768, distance=Distance.COSINE),
)

# 2. Populate it with only the last 3 months of posts
#    (batch upsert from your source of truth)

# 3. Wait for indexing to finish (green status)
client.wait_for_collection(new_name)

# 4. Atomically swap the alias
client.update_collection_aliases(
    change_aliases_operations=[
        DeleteAliasOperation(
            delete_alias=DeleteAlias(alias_name="social_posts")
        ),
        CreateAliasOperation(
            create_alias=CreateAlias(
                collection_name=new_name,
                alias_name="social_posts",
            )
        ),
    ]
)

# 5. Drop the old collection
client.delete_collection("social_posts_2025_q4")
```

The alias swap is **atomic**: no request sees a half-state. Zero downtime.

### Config recommendations for the new collections

Since you're rebuilding fresh each cycle, optimize for read-heavy search:

```json
{
  "optimizers_config": {
    "indexing_threshold": 20000,
    "max_segment_size": 200000
  },
  "hnsw_config": {
    "m": 16,
    "ef_construct": 128
  }
}
```

- `indexing_threshold: 20000`: start building HNSW early so the collection is search-ready faster after bulk upload
- `max_segment_size`: tune based on your total point count. Fewer, larger segments means fewer segment merges and better search throughput.

### Rotation schedule

For a 3-month window, rotate **weekly or biweekly** rather than monthly. This keeps new posts searchable quickly and limits the size of each rebuild. Your cron job changes from "delete old posts" to "build new collection, swap alias, drop old."

### Why this beats deleting

| | Cron delete | Collection rotation |
|---|---|---|
| Segment fragmentation | Constant, triggers vacuum + reindex | None, fresh segments every cycle |
| Memory overhead | Soft-deleted points linger in RAM | Clean collection, no waste |
| Search latency during maintenance | Degrades during vacuum | Unaffected, swap is instant |
| Complexity | Simple but painful | Slightly more setup, much better perf |

Sources:
- [Collections (Aliases)](https://qdrant.tech/documentation/manage-data/collections/)
- [Optimizer (Vacuum)](https://qdrant.tech/documentation/concepts/optimizer/)
- [Database Optimization FAQ](https://qdrant.tech/documentation/faq/database-optimization/)
