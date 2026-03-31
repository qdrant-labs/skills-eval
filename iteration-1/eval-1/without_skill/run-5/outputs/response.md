Before spending money, investigate these in order. The jump from 30ms to 800ms at 50M vectors with scalar quantization on a 64GB node points to a few likely culprits.

## 1. Check if vectors spilled out of RAM

Scalar quantization at 50M vectors with, say, 768 dimensions = ~50M * 768 * 1 byte (SQ) = ~36GB just for quantized vectors. Add payload indices, HNSW graph (~50M * 36 links * 8 bytes = ~14GB), and overhead, and you're likely exceeding 64GB. The HNSW graph or quantized vectors are now being read from disk.

**Verify this first:**
```bash
# Check Qdrant telemetry
curl -s localhost:6333/telemetry | jq '.result.collections'
```

Look at `optimizer_status` and whether segments show `on_disk` for vectors. Also check system memory:
```bash
free -h
# or on the Qdrant metrics endpoint
curl -s localhost:6333/metrics | grep resident_memory
```

If RSS is at or near 64GB, that's your answer. No amount of nodes helps if the problem is disk paging.

## 2. Check your payload index on tenant_id

This is the most commonly missed issue. Without a proper index, every filtered search does a full scan.

```bash
curl -s localhost:6333/collections/YOUR_COLLECTION | jq '.result.payload_schema'
```

You need to see `tenant_id` with `"points": N` confirming it's indexed. If it's not indexed:

```bash
curl -X PUT localhost:6333/collections/YOUR_COLLECTION/index \
  -H 'content-type: application/json' \
  -d '{"field_name": "tenant_id", "field_schema": "keyword"}'
```

Even if it IS indexed, check the cardinality. If you have thousands of tenants with ~5K-50K vectors each, the indexed filter path is fine. If you have 5 tenants with 10M vectors each, the filter does more work and you should consider **tenant isolation via sharding** instead.

## 3. Check if the optimizer is stuck or running

A background merge/indexing operation can tank latency. This is especially common right after crossing a threshold where segments need rebalancing.

```bash
curl -s localhost:6333/collections/YOUR_COLLECTION | jq '.result.optimizer_status'
```

If it shows `"status": "indexing"`, your latency spike may be transient. Wait for it to finish and re-measure. Also check segment count. If you have dozens of small segments, the optimizer is behind.

## 4. Check your quantization config

Scalar quantization helps, but confirm you're actually searching against quantized vectors in RAM with full vectors on disk (not loading full vectors for every search):

```json
{
  "search_params": {
    "quantization": {
      "rescore": true,
      "oversampling": 1.5
    }
  }
}
```

If `rescore` is pulling full (non-quantized) vectors from disk for every candidate, and those vectors are on disk, that's your 800ms. Try setting `oversampling` to `1.0` and `rescore: false` as a test. If latency drops dramatically, disk reads for rescoring are the bottleneck.

## 5. Evaluate indexed_only for filtered search

For tenant-filtered queries, set `indexed_only: true` in search params to avoid scanning non-indexed segments entirely. This trades recall on recently inserted (not yet indexed) points for latency stability.

## The scaling decision (after investigation)

| Scenario | Fix |
|---|---|
| RAM exhausted, single-tenant or low cardinality | Upgrade to 128GB. Adding nodes won't help if HNSW graph doesn't fit in RAM per-shard. |
| RAM exhausted, high tenant cardinality | Add 2 nodes with **sharding by tenant_id** (`shard_key`). Each node holds a subset of tenants entirely in RAM. |
| Optimizer stuck | Wait, or tune `max_segment_size` and `memmap_threshold`. |
| Missing payload index | Add it. Free fix. |
| Rescoring from disk | Disable rescore or reduce oversampling. Free fix. |

**My bet:** at 50M vectors on 64GB with scalar quantization, you've exceeded RAM capacity for the HNSW graph + quantized vectors combined. The payload index on `tenant_id` may also be missing or misconfigured, compounding the problem. Investigate both before buying hardware. If RAM is truly the bottleneck and you have clear tenant boundaries, sharding across 3 nodes by `tenant_id` is the better investment over a single 128GB node, because it gives you horizontal headroom for future growth.
