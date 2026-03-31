Before spending money, investigate these in order:

## 1. Check if your index is actually in RAM

With 50M vectors and scalar quantization, your quantized vectors alone eat ~50M * dim * 1 byte. If you're using 768-dim embeddings, that's ~36GB just for quantized vectors. Add HNSW graph overhead (~50M * 4 * 16 links * 4 bytes = ~12GB) and payload indexes, and you're likely swapping to disk on a 64GB node.

```bash
# Check actual memory usage vs mmap
curl 'http://localhost:6333/collections/YOUR_COLLECTION'
```

Look at `optimizer_status` and `segments` in the response. If segments show `on_disk: true` for the HNSW index or quantized vectors, that's your problem. RAM wasn't enough and Qdrant silently switched to mmap.

## 2. Check your payload index on tenant_id

This is the most likely root cause that costs $0 to fix. Without a proper payload index, every filtered search does a full scan then post-filters.

```bash
curl 'http://localhost:6333/collections/YOUR_COLLECTION' | jq '.result.payload_schema'
```

If `tenant_id` is missing from the payload schema or shows `"points": 0`, you don't have a payload index. Create one:

```bash
curl -X PUT 'http://localhost:6333/collections/YOUR_COLLECTION/index' \
  -H 'Content-Type: application/json' \
  -d '{"field_name": "tenant_id", "field_schema": "keyword"}'
```

Even if the index exists, check whether you're hitting the **cardinality threshold problem**. If most tenants have <1000 vectors out of 50M, Qdrant should use the payload index to pre-filter. But if your query doesn't use `exact: true` filtering and the planner estimates the filter is too broad, it may fall back to post-filtering with full HNSW traversal.

## 3. Check segment count and optimizer status

```bash
curl 'http://localhost:6333/collections/YOUR_COLLECTION' | jq '.result.segments_count, .result.optimizer_status'
```

If `segments_count` is high (>10) or `optimizer_status` shows `"status": "error"`, your segments never merged properly. Too many small segments means repeated index lookups per query. This commonly happens after bulk uploads or when the optimizer can't keep up.

If the optimizer is stuck:

```bash
curl 'http://localhost:6333/collections/YOUR_COLLECTION' \
  | jq '.result.optimizer_status'
```

Check for `"error"` status. A common cause: the optimizer needs temporary disk space to merge segments, and you ran out.

## 4. Enable indexing threshold tuning

If your collection was created with defaults, the `indexing_threshold` may be too high for your segment sizes, meaning some segments run without HNSW and do brute-force search:

```bash
curl -X PATCH 'http://localhost:6333/collections/YOUR_COLLECTION' \
  -H 'Content-Type: application/json' \
  -d '{
    "optimizer_config": {
      "indexing_threshold": 10000
    }
  }'
```

## 5. Check if `on_disk_payload` is enabled

If payloads are stored in RAM alongside vectors, that's eating your memory budget:

```bash
curl 'http://localhost:6333/collections/YOUR_COLLECTION' \
  | jq '.result.config.params.on_disk_payload'
```

If `false`, enable it. Payloads for 50M records can easily consume 10-20GB of RAM that should be used for vectors and HNSW:

```bash
curl -X PATCH 'http://localhost:6333/collections/YOUR_COLLECTION' \
  -H 'Content-Type: application/json' \
  -d '{"params": {"on_disk_payload": true}}'
```

## The scaling decision (after you've checked the above)

**Add nodes (horizontal), don't upgrade RAM**, for two reasons:

1. **Tenant-based filtering maps perfectly to sharding.** Configure sharding by `tenant_id` so each tenant's data lives on one shard. Queries with a `tenant_id` filter hit exactly one shard instead of scanning the full index. This is Qdrant's custom sharding:

```bash
curl -X PUT 'http://localhost:6333/collections/NEW_COLLECTION' \
  -H 'Content-Type: application/json' \
  -d '{
    "shard_number": 6,
    "sharding_method": "custom",
    "vectors": {"size": 768, "distance": "Cosine"},
    "quantization_config": {"scalar": {"type": "int8"}}
  }'
```

2. **128GB just delays the same problem.** You'll hit it again at ~100M vectors. Three 64GB nodes with 3 shards gives you headroom to ~150M vectors and better p99 because queries parallelize across shards.

## TL;DR action list

| Priority | Action | Cost |
|----------|--------|------|
| 1 | Verify `tenant_id` has a keyword payload index | $0 |
| 2 | Check if HNSW/quantized vectors spilled to mmap | $0 |
| 3 | Enable `on_disk_payload: true` to reclaim RAM | $0 |
| 4 | Check segment count and optimizer health | $0 |
| 5 | Lower `indexing_threshold` if segments lack HNSW | $0 |
| 6 | Add 2 nodes with custom sharding on tenant_id | $$ |

Items 1-5 frequently explain exactly this symptom pattern (sudden latency spike at a vector count threshold) and cost nothing to fix.
