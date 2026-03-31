## Diagnosis

You're hitting the known degradation pattern of **filter-and-delete** at scale. Here's what's happening:

1. **Tombstone accumulation**: `client.delete(filter=...)` doesn't physically remove data. It marks points as deleted (tombstoned). These tombstoned points still exist on disk and still get visited during search, which is why latency climbed from 15ms to 200ms.

2. **Disk never shrinks**: Compaction is asynchronous and often can't keep up with millions of daily deletes. Segments fragment over time, so even though your logical dataset size is stable, physical disk usage grows.

3. **Manual optimizer doesn't help much**: The optimizer merges segments, but if you're deleting millions of points nightly, it's a losing battle. The optimizer creates new compacted segments while your next delete batch creates new tombstones.

This is exactly the scenario where the skill docs say: *"Do not use filter-and-delete for high-volume time-series with millions of daily deletes (use rotation instead)."*

## Fix: Switch to Shard Rotation

This is the recommended approach for time-windowed data like social media search. Instead of deleting individual points, you drop entire shard keys, which reclaims all resources instantly with zero fragmentation.

### Migration plan

**1. Recreate the collection with user-defined sharding:**

```python
client.create_collection(
    collection_name="social_search_v2",
    vectors_config=vectors_config,  # same as current
    sharding_method="custom",
)
```

Docs: [User-defined sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding)

**2. Create one shard key per month (your 3-month window):**

```python
# Create shard keys for current window + next month
for month in ["2026-01", "2026-02", "2026-03", "2026-04"]:
    client.create_shard_key("social_search_v2", shard_key=month)
```

**3. Ingest into the current month's shard key:**

```python
client.upsert(
    collection_name="social_search_v2",
    points=points,
    shard_key_selector="2026-03",
)
```

**4. Replace your nightly delete cron with a monthly rotation cron:**

```python
# On the 1st of each month:
# 1. Pre-create next month's shard key
client.create_shard_key("social_search_v2", shard_key="2026-07")

# 2. Drop the shard key that fell outside the 3-month window
client.delete_shard_key("social_search_v2", shard_key="2026-03")
```

Dropping a shard key is instant: no tombstones, no fragmentation, no optimizer overhead, disk reclaimed immediately.

**5. Querying works the same** (searches all shards by default), or you can restrict to specific months for efficiency:

```python
client.query_points(
    collection_name="social_search_v2",
    query=vector,
    shard_key_selector=["2026-04", "2026-05", "2026-06"],
)
```

### Key details

- **Pre-create the next month's shard key before rotation** to avoid write disruption during the switchover
- **No timestamp payload index needed** for retention (the shard key handles it), though you may still want one for within-window time filtering
- **Immediate performance recovery**: once you migrate to the new collection, latency should drop back to the 15ms range since there are zero tombstones
- If you want hot/cold tiering (current month in RAM, older months on cheaper storage), you can control shard placement per shard key

### For the existing collection

You can't easily convert in place. The cleanest path is: create `social_search_v2` with custom sharding, backfill your current 3 months of data into the appropriate shard keys, swap your application to the new collection, then drop the old one.
