You're doing two things that actively hurt throughput. Here's the breakdown:

## What's wrong

**1. Increasing `hnsw_ef` kills QPS.**
`hnsw_ef` is the search-time beam width. Higher values = more nodes explored per query = better accuracy but slower searches. If you bumped this from the default (128) to something like 256 or 512, each query does 2-4x more work. Only increase `hnsw_ef` if you need better recall and are willing to pay in latency.

**2. 16 segments is the opposite of what you want.**
More segments means Qdrant must search each segment independently and merge results. With 16 segments on 8 cores, you're thrashing on segment fan-out and merging overhead. The recommendation for maximizing throughput is to **reduce** `default_segment_number` to **2**, not increase it. Fewer large segments let Qdrant's internal parallelism work more efficiently.

## What to do instead

**Step 1: Fix segment count and hnsw_ef**

```http
PUT /collections/{name}
{
  "optimizers_config": {
    "default_segment_number": 2
  }
}
```

Set `hnsw_ef` back to default (128) or even lower if you can tolerate slightly lower recall:

```json
{
  "params": {
    "hnsw_config": {
      "ef": 64
    }
  }
}
```

**Step 2: Enable scalar quantization**

20M vectors at 384 dims = ~29 GB in float32. That's nearly your entire 32 GB RAM, leaving almost nothing for HNSW indexes. Quantization cuts vector memory by 4x:

```http
PUT /collections/{name}
{
  "quantization_config": {
    "scalar": {
      "type": "int8",
      "always_ram": true
    }
  }
}
```

Then search with oversampling + rescore to maintain quality:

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

This drops your vector footprint from ~29 GB to ~7.5 GB, keeping HNSW and quantized vectors in RAM.

**Step 3: Use batch search API**

If you're sending one query at a time, switch to batch search. It lets Qdrant share segment scans across queries:

```http
POST /collections/{name}/points/query/batch
{
  "searches": [
    {"vector": [...], "limit": 10},
    {"vector": [...], "limit": 10}
  ]
}
```

**Step 4: Check optimizer status**

After changing segment count, Qdrant will re-optimize in the background. Wait for it to finish before benchmarking:

```http
GET /collections/{name}
```

Look for `"optimizer_status": "ok"`. If it says `"indexing"`, the optimizer is still running, eating your CPU, and search will be slow until it finishes.

## Expected impact

| Change | Estimated QPS gain |
|---|---|
| Segments 16 → 2 | 2-3x |
| hnsw_ef back to 128 (or 64) | 1.5-2x |
| Scalar quantization + always_ram | 2-3x (memory was your real bottleneck) |
| Batch search | 1.3-1.5x |

These compound. Going from 150 QPS to 500+ is realistic with all four changes, especially since your vectors are almost certainly spilling to disk right now at 29 GB on 32 GB RAM.
