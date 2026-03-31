## Diagnosis

You're hitting the known degradation pattern of **filter-and-delete** at scale. Here's what's happening:

1. **Tombstone accumulation**: `client.delete(filter=...)` doesn't physically remove data. It marks points as deleted (tombstoned). These tombstoned points still exist on disk and still get touched during search, which explains your latency climbing from 15ms to 200ms.

2. **Segment fragmentation**: After 6 months of daily bulk deletes, your segments are riddled with holes. The optimizer compacts segments in the background, but if your delete volume outpaces compaction (or segments are large), it never fully catches up. This is why manual optimizer runs don't help much: the cycle repeats every night.

3. **Disk growth**: Compaction is asynchronous and doesn't reclaim space immediately. Old segment files linger until the optimizer finishes rebuilding, and with nightly deletes creating new tombstones constantly, you're in a losing race.

**Bottom line**: filter-and-delete is the wrong strategy for millions of daily deletes with a rolling window. The skill docs call this out explicitly: "Do not use filter-and-delete for high-volume time-series with millions of daily deletes (use rotation instead)."

## Fix: Migrate to Shard Rotation

This is the recommended approach for time-windowed social media data. One collection, one query path, instant cleanup.

### Step 1: Create a new collection with user-defined sharding

```python
from qdrant_client import QdrantClient, models

client = QdrantClient(url="your-url")

client.create_collection(
    collection_name="social_search_v2",
    vectors_config=models.VectorParams(
        size=your_dim,
        distance=models.Distance.COSINE,
    ),
    sharding_method=models.ShardingMethod.CUSTOM,
)
```

Docs: [User-defined sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding)

### Step 2: Create shard keys per month

```python
# Create shard keys for the current retention window + next month
for month in ["2026-01", "2026-02", "2026-03", "2026-04"]:
    client.create_shard_key(
        collection_name="social_search_v2",
        shard_key=month,
    )
```

### Step 3: Ingest into the current month's shard key

```python
client.upsert(
    collection_name="social_search_v2",
    shard_key_selector="2026-03",
    points=your_points,
)
```

### Step 4: Replace your nightly cron

Instead of `client.delete(filter=older_than_90_days)`, your cron does:

```python
import datetime

now = datetime.date.today()
# Delete the shard key that just fell outside the 3-month window
expired_month = (now - datetime.timedelta(days=90)).strftime("%Y-%m")

# Pre-create next month's shard key BEFORE deleting the old one
next_month = (now + datetime.timedelta(days=31)).strftime("%Y-%m")
client.create_shard_key(
    collection_name="social_search_v2",
    shard_key=next_month,
)

# Now drop the expired shard key - instant, no tombstones, no fragmentation
client.delete_shard_key(
    collection_name="social_search_v2",
    shard_key=expired_month,
)
```

This reclaims all resources instantly. No tombstones, no optimizer pressure, no disk bloat.

### Step 5: Query (no changes needed)

Queries automatically span all shard keys in the collection. If you want to narrow to a specific month for efficiency:

```python
results = client.query_points(
    collection_name="social_search_v2",
    query=your_vector,
    using="default",
    shard_key_selector=["2026-01", "2026-02", "2026-03"],
)
```

## Migration Plan

1. Create `social_search_v2` with the shard rotation setup above
2. Backfill from your current collection (or from source data, bucketed by month)
3. Swap your application to read/write from the new collection (use a [collection alias](https://search.qdrant.tech/md/documentation/manage-data/collections/?s=collection-aliases) to make the swap atomic)
4. Drop the old collection
5. Replace your nightly delete cron with the shard rotation cron above

**Key rule**: always pre-create the next month's shard key before rotation to avoid write failures during the switchover.
