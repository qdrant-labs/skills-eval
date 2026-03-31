## The problem: tombstone buildup from deletes

Your cron job deletes points, but Qdrant doesn't reclaim space immediately. Deleted points become tombstones that still get scanned during search until the optimizer compacts segments. With continuous bulk deletes, compaction can't keep up, and performance degrades over time.

## The fix: shard rotation with monthly shard keys

Instead of deleting individual points, rotate entire shards. Dropping a shard key reclaims all resources instantly with zero fragmentation.

**Setup:**

1. Create the collection with user-defined sharding:

```json
PUT /collections/social_posts
{
  "vectors": { "size": 768, "distance": "Cosine" },
  "shard_number": 1,
  "sharding_method": "custom"
}
```

2. Create shard keys per month (current + 3 months of retention):

```json
PUT /collections/social_posts/shards
{ "shard_key": "2026-01" }

PUT /collections/social_posts/shards
{ "shard_key": "2026-02" }

PUT /collections/social_posts/shards
{ "shard_key": "2026-03" }
```

3. Ingest with the current month's shard key:

```json
PUT /collections/social_posts/points
{
  "shard_key_selector": "2026-03",
  "points": [...]
}
```

4. At month rollover, pre-create next month's shard key, then drop the oldest:

```json
PUT /collections/social_posts/shards
{ "shard_key": "2026-04" }

DELETE /collections/social_posts/shards
{ "shard_key": "2026-01" }
```

**Key operational details:**

- Pre-create the next month's shard key *before* the month starts so writes never fail during rotation
- Dropping a shard key is instant, no optimizer work, no tombstones, no gradual degradation
- Queries without `shard_key_selector` automatically search all shards (all 3 months), so no application changes needed for reads
- Optionally use `shard_key_selector` at query time to restrict to specific months for faster queries

**Your cron job becomes:** one call to create a shard key + one call to drop a shard key, instead of deleting millions of individual points.

Docs: [User-defined sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding)

## If you also want hot/cold tiering

Place the current month's shard on fast-storage nodes and older months on cheaper nodes via shard placement. All queries still go through a single collection, no fan-out needed.
