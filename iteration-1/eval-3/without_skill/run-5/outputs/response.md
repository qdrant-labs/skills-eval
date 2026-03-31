Your problem is a textbook case of what happens with filter-and-delete at scale. Deleted points become tombstones that degrade search until the optimizer compacts segments, and at high delete volume, compaction can't keep up.

## Recommended: Shard Rotation

Switch to **user-defined sharding** with one shard key per month. This lets you drop an entire month instantly with zero fragmentation.

### Setup

Create the collection with user-defined sharding:

```python
from qdrant_client import QdrantClient, models

client = QdrantClient(url="http://localhost:6333")

client.create_collection(
    collection_name="social_posts",
    vectors_config=models.VectorParams(size=768, distance=models.Distance.COSINE),
    sharding_method=models.ShardingMethod.CUSTOM,
)
```

### Create shard keys per month

```python
# pre-create current + next month
client.create_shard_key("social_posts", shard_key="2026-01")
client.create_shard_key("social_posts", shard_key="2026-02")
client.create_shard_key("social_posts", shard_key="2026-03")
client.create_shard_key("social_posts", shard_key="2026-04")  # pre-create next
```

### Ingest into the current month's shard

```python
client.upsert(
    collection_name="social_posts",
    shard_key_selector="2026-03",
    points=[...],
)
```

### Search across all months (automatic) or specific months

```python
# searches all shards by default
results = client.query_points("social_posts", query=[...], limit=10)

# or restrict to recent 2 months for speed
results = client.query_points(
    "social_posts",
    query=[...],
    limit=10,
    shard_key_selector=["2026-02", "2026-03"],
)
```

### Monthly rotation cron (replaces your delete cron)

```python
import datetime

now = datetime.date.today()
# pre-create next month's shard
next_month = (now.replace(day=1) + datetime.timedelta(days=32)).strftime("%Y-%m")
client.create_shard_key("social_posts", shard_key=next_month)

# drop the month that fell outside the 3-month window
expired = (now.replace(day=1) - datetime.timedelta(days=90)).strftime("%Y-%m")
client.delete_shard_key("social_posts", shard_key=expired)
```

### Why this fixes your problem

| | Filter-and-delete (current) | Shard rotation |
|---|---|---|
| **Disk reclaim** | Async compaction, slow | Instant on shard drop |
| **Fragmentation** | Tombstones degrade search | Zero, entire shard gone |
| **Optimizer load** | Constant compaction pressure | None from deletes |
| **Query speed** | Scans tombstoned segments | Clean segments only |

**Key operational notes:**
- Always pre-create the next month's shard key before the month starts to avoid write failures during rotation
- Use `shard_key_selector` at query time to skip expired-but-not-yet-dropped shards if your cron has a delay
- If you need sub-month granularity (e.g., weekly), use weekly shard keys like `2026-W13` instead
