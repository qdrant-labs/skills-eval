## Diagnosis

You're hitting the known degradation pattern of **filter-and-delete** on time-series data. Here's what's happening:

1. **Tombstone accumulation**: `client.delete(filter=...)` doesn't physically remove data. It marks points as deleted (tombstoned). These tombstones still exist in segments and are checked during search, which is why latency climbed from 15ms to 200ms.

2. **Segment fragmentation**: After 6 months of daily bulk deletes, your segments are full of holes. The optimizer compacts segments eventually, but with continuous heavy deletes it can never fully catch up, especially if your segments are large.

3. **Disk not reclaimed**: Compaction is asynchronous and creates new segments before dropping old ones. With constant churn, you get overlapping segment lifecycles that keep disk usage elevated even though logical dataset size is stable.

Running the optimizer manually doesn't help much because it's already trying to compact. The fundamental problem is that filter-and-delete is the wrong strategy for millions of daily deletes.

## Fix: Switch to Shard Rotation

This is the recommended approach for time-windowed data like social media search. [User-defined sharding docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding)

### Migration plan

**1. Recreate the collection with user-defined sharding:**

```python
client.create_collection(
    collection_name="social_search_v2",
    vectors_config=vectors_config,  # same as current
    sharding_method="custom",
)
```

**2. Create one shard key per month (your 3-month window):**

```python
# e.g., for April, May, June 2026
for month in ["2026-04", "2026-05", "2026-06"]:
    client.create_shard_key("social_search_v2", month)
```

**3. Ingest into the current month's shard key:**

```python
client.upsert(
    collection_name="social_search_v2",
    points=points,
    shard_key_selector="2026-06",
)
```

**4. Monthly rotation cron (replaces your nightly delete):**

```python
# On the 1st of each month:
next_month = "2026-07"
expired_month = "2026-04"  # 3 months ago

# Pre-create next month BEFORE writes need it
client.create_shard_key("social_search_v2", next_month)

# Drop the expired month - instant, no tombstones, no fragmentation
client.delete_shard_key("social_search_v2", expired_month)
```

### Why this fixes every symptom

| Problem | Why it goes away |
|---|---|
| 15ms to 200ms latency | No tombstones to scan during search |
| Disk keeps climbing | Dropping a shard key reclaims all resources instantly, no async compaction needed |
| Optimizer can't keep up | Nothing to compact, rotation is a clean cut |

### Optional: scope queries to recent data only

If most queries only care about the last few weeks, use `shard_key_selector` to skip older months entirely:

```python
client.query_points(
    collection_name="social_search_v2",
    query=embedding,
    shard_key_selector="2026-06",  # search only current month
)
```

Omit `shard_key_selector` to search all active months in one request (no application-level fan-out needed, unlike collection rotation).

### Key operational notes

- **Pre-create** next month's shard key a day before rotation to avoid write disruption
- Keep a `timestamp` payload index anyway for intra-month filtering ([Payload index docs](https://search.qdrant.tech/md/documentation/manage-data/indexing/?s=payload-index))
- If you want hot/cold tiering, place the current month's shard on fast-storage nodes and older months on cheaper nodes via shard placement

### Immediate relief for your current collection

While you migrate, you can reduce the pain by forcing a more aggressive compaction. Set `optimizer_config.indexing_threshold_kb` lower to trigger more frequent segment merges. But this is a bandaid. The structural fix is shard rotation.
