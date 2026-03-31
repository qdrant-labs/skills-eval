Before spending on hardware, investigate these in order:

## 1. Check if your index is actually in RAM

With 50M vectors and scalar quantization on 64GB, you're likely right at the edge. Verify:

```bash
# Check collection info for actual memory usage
curl -s localhost:6333/collections/YOUR_COLLECTION | jq '.result.optimizer_status, .result.vectors_count, .result.indexed_vectors_count'
```

If `indexed_vectors_count` < `vectors_count`, the optimizer hasn't finished building the HNSW index. That alone explains your latency spike. The optimizer stalls when memory is tight.

Also check:

```bash
curl -s localhost:6333/telemetry | jq '.result.collections'
```

Look at `mmap_mapped_bytes` vs total. If HNSW got pushed to mmap because RAM filled up, that's your problem. Disk-backed HNSW is 10-20x slower.

## 2. Check your payload index on `tenant_id`

This is the most likely culprit people miss. Without a proper payload index, every filtered search does a full scan:

```bash
curl -s localhost:6333/collections/YOUR_COLLECTION | jq '.result.payload_schema'
```

If `tenant_id` is not listed with `"data_type": "keyword"` and `"points": <count>`, create it:

```http
PUT /collections/YOUR_COLLECTION/index
{
  "field_name": "tenant_id",
  "field_schema": "keyword"
}
```

This alone can drop filtered search latency from seconds to milliseconds. At 50M vectors with many tenants, an unindexed filter is catastrophic.

## 3. Check `indexed_only` setting

If you have many tenants with small vector counts each, the default HNSW threshold (20k points) means small-tenant segments never get indexed. Set this on your searches:

```json
{
  "vector": [...],
  "filter": { "must": [{ "key": "tenant_id", "match": { "value": "abc" } }] },
  "params": {
    "indexed_only": false
  }
}
```

Or better, lower the indexing threshold:

```http
PATCH /collections/YOUR_COLLECTION
{
  "optimizer_config": {
    "indexing_threshold": 5000
  }
}
```

## 4. Check optimizer status

```bash
curl -s localhost:6333/collections/YOUR_COLLECTION | jq '.result.optimizer_status'
```

If it says `"status": "error"` or shows many unmerged segments, the optimizer is stuck. Too many small segments = too many brute-force scans. Common when writes outpace merging under memory pressure.

## 5. Check segment count

```bash
curl -s localhost:6333/telemetry | jq '.result.collections[].segments'
```

If you have dozens of segments instead of a few large ones, that's your problem. Each segment requires its own HNSW graph traversal during search.

## The actual recommendation

**Don't scale yet.** The investigation order is:

1. **Payload index on `tenant_id`** (free, 5 minutes, likely the fix)
2. **Optimizer status and segment count** (free, diagnostic)
3. **HNSW mmap check** (tells you if it's actually a RAM problem)

If after all that you genuinely need more capacity:

- **Add 2 nodes with sharding**, not 128GB RAM. Multi-tenant workloads benefit from sharding by `tenant_id` because each node handles a subset of tenants, keeping the hot working set small. A single 128GB node still forces every search to traverse one massive HNSW graph.

Configure sharding for your tenant workload:

```http
PUT /collections/YOUR_COLLECTION
{
  "shard_number": 3,
  "sharding_method": "custom"
}
```

Then route tenants to specific shards so each node only holds a portion of the data. This also gives you horizontal write throughput.

**TL;DR**: 90% chance this is a missing `tenant_id` payload index, not a hardware problem.
