Here's a tuning plan to get from 150 to 500 QPS with your setup (20M vectors, 384 dims, 8 cores, 32GB RAM).

## 1. Enable Scalar Quantization (biggest win)

Your current memory footprint: ~20M * 384 * 4 bytes * 1.5 overhead = ~46GB. That exceeds your 32GB RAM, which means you're hitting disk and page cache eviction. This alone explains the low QPS.

```http
PUT /collections/{name}
{
  "quantization_config": {
    "scalar": {
      "type": "int8",
      "quantile": 0.99,
      "always_ram": true
    }
  }
}
```

This drops vector memory to ~11.5GB, fitting comfortably in RAM. `always_ram: true` is critical, do not skip it.

## 2. Tune Segments for Throughput

For max QPS (not latency), use fewer large segments:

```http
PATCH /collections/{name}
{
  "optimizers_config": {
    "default_segment_number": 2
  }
}
```

Fewer segments = less per-query overhead = higher throughput. This trades single-query latency for aggregate QPS.

## 3. Set Optimizer CPU Budget

Reserve CPU for queries by limiting indexing threads:

```http
PATCH /collections/{name}
{
  "optimizers_config": {
    "optimizer_cpu_budget": 2
  }
}
```

This gives 6 of your 8 cores to search while background optimization uses only 2.

## 4. Lower `hnsw_ef` at Query Time

Reduce the search beam width. Default is 128, try 64:

```http
POST /collections/{name}/points/search
{
  "vector": [...],
  "limit": 10,
  "params": {
    "hnsw_ef": 64
  }
}
```

This trades a small amount of recall (usually <1% drop at 384 dims) for significant latency reduction.

## 5. Use Oversampling with Rescore

Since you're quantizing, add oversampling to maintain accuracy:

```http
POST /collections/{name}/points/search
{
  "vector": [...],
  "limit": 10,
  "params": {
    "hnsw_ef": 64,
    "quantization": {
      "rescore": true,
      "oversampling": 1.5
    }
  }
}
```

## 6. Strip Unnecessary Data from Responses

If you don't need payloads or vectors in search results:

```json
{
  "with_payload": false,
  "with_vectors": false
}
```

## 7. Use Batch Search

If clients send multiple queries, batch them into a single request to amortize network and request overhead.

---

## Expected Impact

| Change | Est. QPS gain |
|---|---|
| Scalar quantization + `always_ram` | 2-3x (fixes RAM pressure) |
| Segment count = 2 | 10-20% |
| Optimizer CPU budget = 2 | 10-15% (during indexing) |
| Lower `hnsw_ef` to 64 | 20-30% |
| Batch search + strip payload | 10-15% |

The quantization change is by far the most important. Your 46GB working set on 32GB RAM means every search hits disk. Once vectors fit in RAM, you should see 300+ QPS immediately, and the other tunings push you past 500.

## If Still Not Enough

If you're still short after all of this, your next step is vertical scaling (bump to 64GB RAM) or horizontal scaling with `replication_factor: 2` to distribute reads across two nodes. But try the above first, the RAM pressure fix alone should be transformative.
