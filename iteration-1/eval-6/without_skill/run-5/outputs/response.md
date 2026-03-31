You're doing two things that directly hurt throughput. Here's the breakdown.

## Problem 1: Too many segments (16 is way too high)

This is the bigger issue. More segments = more parallel index scans per query = more CPU contention. With 8 cores and 16 segments, every single query touches all 16 segments in parallel, starving other queries of CPU.

**Fix:** Set `default_segment_number` to **2** (the recommended value for maximizing throughput).

```http
PUT /collections/{collection_name}
{
  "optimizers_config": {
    "default_segment_number": 2
  }
}
```

This will trigger re-optimization. Wait for it to complete before benchmarking.

## Problem 2: Increasing `hnsw_ef` hurts throughput

`hnsw_ef` controls search precision vs speed. Higher values = more nodes visited per query = higher latency per query = lower QPS. It's a latency tuning knob, not a throughput one.

**Fix:** Lower `hnsw_ef` to the minimum that gives acceptable recall. Start at **64** (or even lower) and increase only if recall is too low:

```http
PUT /collections/{collection_name}
{
  "hnsw_config": {
    "ef": 64
  }
}
```

## Problem 3: You're likely memory-bound too

20M vectors at 384 dims (float32) = ~29 GB just for raw vectors. With 32 GB RAM total, there's almost no room for HNSW index, payload indexes, or OS overhead. This means disk thrashing on searches.

**Fix:** Enable scalar quantization to compress vectors to ~7.5 GB (4x reduction):

```http
PUT /collections/{collection_name}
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

Then search with oversampling to maintain recall:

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

## Summary of changes

| Parameter | Your value | Recommended |
|---|---|---|
| `default_segment_number` | 16 | **2** |
| `hnsw_ef` | high | **64** (tune up if recall drops) |
| Quantization | none | **int8 scalar, always_ram=true** |

Reducing segments from 16 to 2 alone should roughly double or triple your QPS. Adding quantization frees enough RAM to keep the working set in memory, which eliminates disk I/O bottlenecks. Together, 500 QPS on that hardware is realistic.

After applying these changes, wait for the optimizer to finish before benchmarking. You can check optimizer status at `GET /collections/{collection_name}` and look for `"optimizer_status": "ok"`.
