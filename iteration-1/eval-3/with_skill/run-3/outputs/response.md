## Diagnosis

You're hitting the well-known tombstone fragmentation problem with filter-and-delete. Here's what's happening:

1. **Tombstone accumulation**: `client.delete(filter=...)` doesn't physically remove data. It marks points as deleted (tombstoned). Those tombstoned points still live in segments and still get touched during search, which is why latency climbed from 15ms to 200ms.

2. **Disk keeps growing**: Compaction is asynchronous and often can't keep up with millions of daily deletes. Old segments with mixed live/dead points don't get reclaimed efficiently, so disk usage creeps up even though your logical dataset size is stable.

3. **Manual optimizer doesn't help much**: The optimizer merges segments, but if you're deleting millions of points nightly, new tombstones accumulate faster than compaction can clean them. You're in a losing race.

This is exactly the scenario where filter-and-delete breaks down. The skill docs are explicit: *"Do not use filter-and-delete for high-volume time-series with millions of daily deletes (use rotation instead)."*

## Fix: Switch to Shard Rotation

This is the recommended approach for time-windowed data like social media search. Instead of deleting individual points, you drop entire shard keys, which reclaims all resources instantly with zero fragmentation.

### Migration plan

**1. Recreate the collection with user-defined sharding:**

```python
client.create_collection(
    collection_name="social_search_v2",
    vectors_config=vectors_config,  # same as current
    sharding_method="custom",       # enables user-defined sharding
)
```

Docs: [User-defined sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding)

**2. Create one shard key per month (your 3-month window):**

```python
# Pre-create current + next month
for month in ["2026-01", "2026-02", "2026-03", "2026-04"]:
    client.create_shard_key("social_search_v2", shard_key=month)
```

**3. Ingest with the shard key:**

```python
client.upsert(
    collection_name="social_search_v2",
    points=points,
    shard_key_selector="2026-03",  # current month
)
```

**4. Replace your nightly delete cron with a monthly rotation cron:**

```python
import datetime

now = datetime.date.today()
# Create next month's shard key (pre-create to avoid write disruption)
next_month = (now.replace(day=1) + datetime.timedelta(days=32)).strftime("%Y-%m")
client.create_shard_key("social_search_v2", shard_key=next_month)

# Drop the shard key that fell outside the 3-month window
expired = (now.replace(day=1) - datetime.timedelta(days=90)).strftime("%Y-%m")
client.delete_shard_key("social_search_v2", shard_key=expired)
```

Dropping a shard key is instant: no tombstones, no optimizer overhead, no disk fragmentation.

**5. Querying works the same** (searches all shards by default), or scope to specific months for efficiency:

```python
client.query_points(
    collection_name="social_search_v2",
    query=vector,
    shard_key_selector=["2026-01", "2026-02", "2026-03"],
)
```

### Immediate relief for the current collection

While you migrate, reduce the bleeding:

- **Smaller delete batches**: Instead of one massive nightly delete, run batches of 10k-50k points spread across off-peak hours
- **Index the timestamp field** if you haven't already (range filters without an index cause full scans): [Payload index](https://search.qdrant.tech/md/documentation/manage-data/indexing/?s=payload-index)

### Key rules going forward

- Always pre-create the next month's shard key before rotation starts
- Verify a period is fully outside the retention window before dropping its shard key
- If you ever need different config per period (e.g., older months with heavier quantization for cost savings), switch to collection rotation with aliases instead: [Collection aliases](https://search.qdrant.tech/md/documentation/manage-data/collections/?s=collection-aliases)
