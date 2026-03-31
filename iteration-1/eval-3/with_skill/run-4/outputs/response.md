## Switch from filter-and-delete to shard rotation

Your performance degradation is caused by tombstoned points. When you delete points, they're not immediately removed. They linger as tombstones until the optimizer compacts segments, and during that window they still get scanned during search. With a cron job deleting large batches, the optimizer can't keep up.

**Shard rotation** fixes this completely. Instead of deleting individual points, you drop entire shard keys, which reclaims resources instantly with zero fragmentation.

### Setup

1. Create a collection with [user-defined sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding) enabled

2. Create one shard key per month: `2026-01`, `2026-02`, `2026-03`, etc.

3. Write all incoming posts to the current month's shard key:
   ```json
   PUT /collections/posts/points
   {
     "shard_key": "2026-03",
     "points": [...]
   }
   ```

4. When a new month starts (e.g., April), pre-create the `2026-04` shard key **before** the month rolls over, then redirect writes to it

5. Drop the shard key that falls outside your 3-month window. When April starts, drop `2025-12`:
   ```json
   POST /collections/posts/sharding/delete-key
   {
     "shard_key": "2025-12"
   }
   ```

### Why this fixes your problem

- Dropping a shard key is an instant, atomic operation. No tombstones, no optimizer overhead, no gradual degradation.
- Queries still span all months in a single request (no application-level fan-out needed).
- You can optionally pass `shard_key_selector` at query time to search only specific months if you want even faster queries for "last 7 days" type use cases.

### Migration path

1. Create a new collection with user-defined sharding
2. Backfill the last 3 months of posts, writing each to its respective monthly shard key
3. Swap over using a [collection alias](https://search.qdrant.tech/md/documentation/manage-data/collections/?s=collection-aliases) so the cutover is atomic
4. Replace your delete cron job with a rotation cron that drops the oldest shard key and pre-creates next month's key

### What to avoid

- Don't skip pre-creating next month's shard key before rotation. Writes will fail if the shard key doesn't exist yet.
- Don't use weekly granularity unless your volume truly demands it. Monthly keeps operational overhead low for a 3-month window (only 3-4 active shard keys).
- If you also filter by timestamp within queries, make sure you still have a [payload index](https://search.qdrant.tech/md/documentation/manage-data/indexing/?s=payload-index) on the timestamp field for efficient range filtering within a shard.
