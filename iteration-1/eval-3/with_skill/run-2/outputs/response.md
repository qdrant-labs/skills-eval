Your problem is a classic symptom of the filter-and-delete approach: deleted points leave tombstones that degrade search until the optimizer compacts segments. With a cron job deleting continuously, the optimizer never fully catches up.

## Switch to shard rotation

This is the recommended approach for sliding time windows with natural time boundaries like months.

**How it works:**

1. Create a collection with user-defined sharding enabled ([docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding)):

```python
client.create_collection(
    collection_name="social_posts",
    vectors_config=vectors_config,
    sharding_method="custom",
)
```

2. Create one shard key per month (your 3-month window = 3 shard keys):

```python
# e.g. for March, April, May 2026
for month in ["2026-03", "2026-04", "2026-05"]:
    client.create_shard_key("social_posts", month)
```

3. Ingest into the current month's shard key:

```python
client.upsert(
    collection_name="social_posts",
    points=points,
    shard_key_selector="2026-05",
)
```

4. When a new month starts, pre-create the new shard key, then drop the oldest:

```python
# Start of June
client.create_shard_key("social_posts", "2026-06")
# Drop March (now outside 3-month window)
client.delete_shard_key("social_posts", "2026-03")
```

## Why this fixes your problem

- **Dropping a shard key reclaims all resources instantly.** No tombstones, no fragmentation, no optimizer overhead. This is the key difference from delete-by-filter.
- Queries still span all months in one request (no application-level fan-out needed).
- You can optionally use `shard_key_selector` at query time to search only specific months for efficiency.

## Migration plan

1. Create the new collection with `sharding_method="custom"`
2. Create shard keys for the current 3 months
3. Backfill existing data into the correct monthly shard keys
4. Switch your write path to target the current month's shard key
5. Replace the cron delete job with a monthly rotation job that creates the next shard key and drops the oldest
6. Pre-create the next month's shard key a day early to avoid write disruption during rotation

## If you need hot/cold tiering later

You can place the current month's shard on fast-storage nodes and move older months to cheaper nodes via shard placement, all within the same collection.
