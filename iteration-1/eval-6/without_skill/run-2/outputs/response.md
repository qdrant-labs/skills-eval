Several things are working against you here. Let me break it down.

## Why your changes made it worse

**Increasing `hnsw_ef` hurts throughput.** `hnsw_ef` controls search accuracy, not speed. Higher values mean more candidates evaluated per query, which directly increases latency and kills QPS. If you raised it from the default (128) to something like 256+, that alone could halve your throughput.

**16 segments is way too many.** More segments means every query searches 16 separate HNSW indexes and merges results. That's 16x the overhead. The optimizer exists to *merge* segments, not to create more of them. You likely set `max_segment_size` too low or `default_segment_number` too high, fighting the optimizer.

## What to actually do

### 1. Fix the HNSW config (biggest win)

```json
{
  "hnsw_config": {
    "m": 16,
    "ef_construct": 128,
    "on_disk": false
  }
}
```

For search requests, set `ef` (search-time parameter) as low as your accuracy allows. Start at `64` and test accuracy. Many 384-dim workloads get >95% recall at `ef: 64`.

```json
{
  "params": {
    "hnsw_ef": 64
  }
}
```

### 2. Let segments consolidate

Remove any custom segment count config. Let the optimizer merge segments down to 2-4 large ones:

```json
{
  "optimizers_config": {
    "default_segment_number": 2,
    "max_segment_size": 0
  }
}
```

Fewer segments = fewer HNSW graphs to search per query = higher QPS.

### 3. Enable quantization

20M vectors at 384 dims = ~30GB in float32. That barely fits in your 32GB RAM, leaving almost nothing for HNSW indexes and OS cache. Scalar quantization cuts vector storage by 4x:

```json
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

This drops vector memory from ~30GB to ~7.5GB, freeing RAM for HNSW graphs and page cache. Set `always_ram: true` to keep quantized vectors in memory.

Then search with quantization oversampling:

```json
{
  "params": {
    "hnsw_ef": 64,
    "quantization": {
      "rescore": true,
      "oversampling": 1.5
    }
  }
}
```

### 4. Move original vectors to disk

With quantization doing the heavy lifting in RAM, put full vectors on disk (only used for rescoring):

```json
{
  "vectors": {
    "": {
      "on_disk": true
    }
  }
}
```

### 5. Tune concurrency

With 8 cores, you're likely underutilizing them. Increase the gRPC pool or use the gRPC interface if you're on REST:

- Use **gRPC** instead of REST (lower per-request overhead)
- Send requests in parallel from your client (at least 8-16 concurrent requests)
- If latency per query matters less than throughput, you can also try setting `hnsw_ef` even lower

## Expected impact

| Change | QPS impact |
|---|---|
| Lower `hnsw_ef` from high value to 64 | +50-100% |
| Consolidate to 2 segments | +30-50% |
| Scalar quantization + on-disk originals | +100-200% |
| gRPC + parallel clients | +20-40% |

With all of these combined on your hardware, 500 QPS at 384 dims with 20M vectors is realistic. If you still fall short after these changes, the next step is horizontal scaling (adding a second node with sharding), but try these first.
