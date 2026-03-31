You're doing two things that actively hurt throughput. Here's the breakdown:

## What went wrong

**1. Increasing `hnsw_ef` kills QPS.** This is a query-time parameter that controls how many candidates HNSW explores per search. Higher ef = better recall but more computation per query. For throughput, you want to *lower* it (e.g., 64 or 128), not raise it.

**2. 16 segments is backwards for throughput.** More segments = more parallelism *per query* (good for latency of a single query). But for throughput, each query now fans out across 16 segments, saturating all 8 cores on a single request. With concurrent queries competing for the same cores, you get contention and QPS drops. For throughput, set `default_segment_number: 2`.

## The real bottleneck: memory

Your vectors alone need ~30.7 GB (`20M * 384 * 4 bytes * 1.5 overhead`). On 32 GB RAM, you're almost certainly paging to disk, which destroys throughput.

## Recommended config

```yaml
# Collection creation
{
  "vectors": {
    "size": 384,
    "distance": "Cosine"
  },
  "optimizers_config": {
    "default_segment_number": 2
  },
  "quantization_config": {
    "scalar": {
      "type": "int8",
      "quantile": 0.99,
      "always_ram": true
    }
  }
}
```

```yaml
# Search requests - lower hnsw_ef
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

## Why this works

| Change | Effect |
|---|---|
| Scalar quantization (`int8`) | Reduces vector memory from ~30 GB to ~7.5 GB. Now fits in RAM. |
| `always_ram: true` | Keeps quantized vectors pinned in memory, no disk I/O for initial search |
| `rescore: true` + `oversampling: 1.5` | Re-ranks top candidates against full vectors to recover accuracy lost from quantization |
| `default_segment_number: 2` | Each query searches 2 large segments instead of 16 small ones. Frees cores for concurrent queries. |
| `hnsw_ef: 64` | Fewer candidates explored per search. Big QPS gain with minimal recall loss at 384 dims. |

## If you're still short of 500 QPS after this

1. **Batch search API**: If your client can batch requests, use the `/points/search/batch` endpoint. Searching 10 queries in one call is much faster than 10 individual calls.
2. **`optimizer_cpu_budget`**: Set to 1 to reserve only 1 core for background optimization, leaving 7 for search.
3. **Move full vectors to disk**: With quantized vectors in RAM handling the first pass, full vectors only get read for rescoring the top candidates. Set `on_disk: true` for vector storage.

If none of that gets you to 500, the next step is horizontal scaling with read replicas, not more tuning on a single node.
