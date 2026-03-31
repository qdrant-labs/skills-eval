## Diagnosis

You're hitting the well-known tombstone fragmentation problem with filter-and-delete. Here's what's happening:

1. **Deletes don't remove data immediately.** Each deleted point becomes a tombstone. The optimizer eventually compacts segments to reclaim space, but with millions of daily deletes, compaction can't keep up.
2. **Tombstones degrade search.** The engine still visits tombstoned points during HNSW traversal, then discards them. As tombstones accumulate, your effective dataset is much larger than your live dataset. That's your 15ms → 200ms regression.
3. **Disk keeps climbing** because compaction is asynchronous and may never fully catch up if your delete volume is high enough. Segments get rewritten but fragmented space isn't always reclaimed promptly.

Running the optimizer manually doesn't help much because the fundamental issue is structural: you're doing continuous high-volume deletes in a pattern that rotation handles far better.

## Fix: Switch to Shard Rotation

This is the recommended approach for time-windowed data. Instead of deleting individual points, you drop entire shard keys, which reclaims all resources instantly with zero fragmentation.

### Step 1: Recreate the collection with user-defined sharding

```python
client.create_collection(
    collection_name="social_search",
    vectors_config=vectors_config,  # your existing config
    sharding_method="custom",
)
```

Docs: [User-defined sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding)

### Step 2: Create one shard key per month (or week, depending on volume)

```python
# create shard keys for your retention window
for month in ["2026-01", "2026-02", "2026-03"]:
    client.create_shard_key("social_search", shard_key=month)
```

### Step 3: Ingest into the current period's shard key

```python
client.upsert(
    collection_name="social_search",
    points=batch,
    shard_key_selector="2026-03",
)
```

### Step 4: Replace your nightly cron

Instead of `client.delete(filter=older_than_90_days)`, your cron does:

```python
import datetime

now = datetime.date.today()
cutoff = now - datetime.timedelta(days=90)
expired_key = cutoff.strftime("%Y-%m")

# instant, no tombstones, no fragmentation
client.delete_shard_key("social_search", shard_key=expired_key)

# pre-create next month's shard key so writes never fail at rotation
next_month = (now.replace(day=1) + datetime.timedelta(days=32)).strftime("%Y-%m")
client.create_shard_key("social_search", shard_key=next_month)
```

### Step 5: Optionally scope queries to recent periods

```python
# search only last 2 months for even faster queries
client.query_points(
    collection_name="social_search",
    query=vector,
    shard_key_selector=["2026-02", "2026-03"],
)
```

## Migration Path

1. Create the new collection with custom sharding
2. Backfill your current 3 months of live data, partitioned by month
3. Switch your write path to the new collection
4. Switch your read path (use an [alias swap](https://search.qdrant.tech/md/documentation/manage-data/collections/?s=collection-aliases) for zero-downtime cutover)
5. Drop the old collection

## Why This Fixes Everything

| Problem | Root cause with filter-and-delete | How shard rotation fixes it |
|---|---|---|
| Latency regression | Tombstones pollute HNSW graph | Dropping a shard key removes all data instantly, no tombstones |
| Disk growth | Compaction can't keep up with delete volume | Shard key deletion reclaims all resources immediately |
| Optimizer pressure | Constant segment rewriting from deletes | No deletes means no compaction pressure |

If your retention window is exactly 90 days and monthly granularity is too coarse (you'd keep up to ~120 days of data), use weekly shard keys like `2026-W13` instead. More keys to manage, but tighter retention alignment.
