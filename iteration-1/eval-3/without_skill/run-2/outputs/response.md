Your problem is a textbook case of why filter-and-delete degrades over time. Deleted points become tombstones that linger in segments until the optimizer compacts them. With a 3-month rolling window and continuous deletes, you're constantly accumulating tombstones that slow down search.

## Recommended: Shard Rotation

Switch to **user-defined sharding** with one shard key per month. This is the best approach for your use case because dropping a shard key reclaims all resources instantly with zero fragmentation.

### Setup

```http
PUT /collections/social_posts
{
  "vectors": {
    "size": 768,
    "distance": "Cosine"
  },
  "shard_number": 1,
  "sharding_method": "custom"
}
```

### Create shard keys per month

```http
PUT /collections/social_posts/shards
{
  "shard_key": "2026-01"
}
```

Repeat for `2026-02`, `2026-03`, etc. **Pre-create next month's shard key before rotation** to avoid write disruption.

### Ingest with shard key

```http
PUT /collections/social_posts/points?shard_key_selector=2026-03
{
  "points": [...]
}
```

### Search (spans all months in one request)

No fan-out needed. Queries automatically search across all shard keys. You can optionally restrict to specific months with `shard_key_selector` for efficiency.

### Monthly rotation (replaces your cron delete job)

When April starts:
1. Create new shard key: `2026-04`
2. Redirect writes to `2026-04`
3. Drop the expired shard key: `DELETE /collections/social_posts/shards/2026-01`

Dropping the shard key is instant. No tombstones, no optimizer overhead, no gradual degradation.

## Why your current approach degrades

With filter-and-delete:
- Deleted points stay as tombstones until the optimizer compacts segments
- Compaction is asynchronous and competes with search/ingest for resources
- High delete volumes mean the optimizer can never fully catch up
- Disk isn't reclaimed instantly either

## Key things to remember

- **Index the timestamp field** if you still use it for query-time filtering (range filters without an index cause full scans)
- **Pre-create** the next month's shard key before the month boundary
- **Verify** the oldest shard key's period is fully outside your 3-month window before dropping it
- If you ever need hot/cold tiering (e.g., current month in RAM, older months on cheaper storage), shard keys can be placed on specific nodes
