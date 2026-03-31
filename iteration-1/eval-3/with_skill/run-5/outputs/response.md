## The problem: tombstone buildup from filter-and-delete

Your cron job deletes points, but Qdrant doesn't reclaim space immediately. Deleted points become tombstones that still get scanned during search until the optimizer compacts segments. With continuous deletes on social media volume, the optimizer can't keep up, and performance degrades.

## Recommended: shard rotation with monthly shard keys

Switch to [user-defined sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding) with one shard key per month. Instead of deleting individual points, you drop the entire oldest shard key, which reclaims all resources instantly with zero tombstone overhead.

**Setup:**

1. Create the collection with user-defined sharding enabled
2. Create shard keys for each active month: `2026-01`, `2026-02`, `2026-03`
3. Ingest posts into the current month's shard key
4. At month rollover, create the next shard key (`2026-04`) and drop the oldest (`2026-01`)

**Key practices:**

- **Pre-create next month's shard key** before the month starts so writes never fail during rotation
- **Use `shard_key_selector`** at query time if you want to search only specific months (e.g., last 30 days vs full 3 months)
- Dropping a shard key is atomic: no fragmentation, no optimizer churn, no gradual degradation

**Why this beats your current approach:**

| | Filter-and-delete (current) | Shard rotation |
|---|---|---|
| Cleanup cost | Tombstones degrade search until compaction | Instant, zero overhead |
| Disk reclaim | Asynchronous, delayed | Immediate |
| Optimizer load | High (continuous compaction) | None |
| Query overhead | Scans tombstoned points | Clean segments only |

If you want finer granularity (e.g., weekly instead of monthly), just use weekly shard keys like `2026-W13`. The tradeoff is more shard keys active at once, but for a 3-month window that's only ~13 keys, which is fine.

Replace your cron job with one that creates the next period's shard key and drops the expired one. No more point-by-point deletes.
