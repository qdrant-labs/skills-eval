Here's your situation and what to tune, in priority order:

## The Core Problem: You're RAM-bound

Your raw vectors alone consume ~30 GB (20M × 384 × 4 bytes). Add HNSW index (~2.5 GB) and payload indexes, and you're exceeding 32 GB. The OS is evicting page cache constantly, meaning every query hits disk. This is why you're stuck at 150 QPS.

## 1. Enable Scalar Quantization (biggest win)

This compresses vectors from 4 bytes/dim to 1 byte/dim, dropping vector memory from ~30 GB to ~7.7 GB. Keep quantized vectors in RAM:

```json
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

Use oversampling + rescore to maintain accuracy:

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

This alone should 2-3x your throughput by eliminating disk I/O on the hot path.

## 2. Reduce Segment Count to 2

Fewer, larger segments reduce per-query overhead. This is the standard throughput tuning:

```json
PUT /collections/{name}
{
  "optimizers_config": {
    "default_segment_number": 2
  }
}
```

After changing this, the optimizer will rebuild segments (takes time, monitor via `/collections/{name}`).

## 3. Limit Optimizer CPU Budget

Reserve CPU for queries instead of background indexing:

```yaml
# config.yaml
storage:
  optimizer_cpu_budget: 2
```

On your 8-core node, this reserves 6 cores for search. Without this, the optimizer can starve query threads.

## 4. Use Batch Search API

If your clients send individual queries, switch to batch search. Amortizes overhead across multiple queries in a single request:

```json
POST /collections/{name}/points/search/batch
{
  "searches": [
    {"vector": [...], "limit": 10},
    {"vector": [...], "limit": 10}
  ]
}
```

## 5. If Still Not Enough: Horizontal Scale

After tuning, if you're still CPU-saturated at ~350-400 QPS, add a second node with replication:

```json
{
  "replication_factor": 2
}
```

Each replica doubles read capacity. Two nodes with the tuning above should comfortably hit 500+ QPS.

## Expected Impact

| Change | Estimated QPS Gain |
|---|---|
| Scalar quantization + always_ram | 150 → 350-400 |
| Segments → 2 | +15-20% |
| optimizer_cpu_budget: 2 | +10-15% under write load |
| Batch search | +20-30% (client-side) |

Apply changes 1-3 first. That should get you to 400+ QPS on the single node. If you're still short, add one read replica before investing in more vertical resources.

## What NOT to Do

- Don't increase segment count (opposite of what you want for throughput)
- Don't run above 90% RAM utilization (OS cache eviction destroys performance, which is your current state)
- Don't put HNSW on disk on a throughput workload
- Don't try to optimize latency and throughput simultaneously on the same node
