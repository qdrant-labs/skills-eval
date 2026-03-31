# Scaling from 150 to 500 QPS

Your raw vector data alone is ~28.8 GB (20M × 384 × 4 bytes), which nearly fills your 32 GB RAM before accounting for indexes and OS overhead. You're almost certainly IOPS-bound. Here's the tuning path, in order of impact:

## 1. Enable Scalar Quantization (biggest win)

Quantization cuts vector memory by 4x (28.8 GB → ~7.2 GB), keeping everything in RAM and eliminating disk reads entirely.

```http
PUT /collections/{collection_name}
{
  "quantization_config": {
    "scalar": {
      "type": "int8",
      "always_ram": true
    }
  }
}
```

Set `always_ram: true` so quantized vectors never spill to disk. With 384 dims, scalar quantization has minimal quality loss. [Quantization docs](https://search.qdrant.tech/md/documentation/manage-data/quantization/)

## 2. Reduce Segment Count

Fewer, larger segments reduce per-query overhead, which directly increases throughput:

```http
PUT /collections/{collection_name}
{
  "optimizers_config": {
    "default_segment_number": 2
  }
}
```

[Maximizing throughput](https://search.qdrant.tech/md/documentation/operations/optimize/?s=maximizing-throughput)

## 3. Limit Optimizer CPU Budget

If you're indexing or updating while serving queries, the optimizer competes for CPU. Reserve cores for search:

```yaml
# config.yaml
optimizers:
  optimizer_cpu_budget: 2
```

This gives 2 cores to indexing, leaving 6 of your 8 cores for queries. [Low latency search](https://search.qdrant.tech/md/documentation/search/low-latency-search/)

## 4. Use Batch Search API

If your clients send individual queries, switch to batch search to amortize network and processing overhead:

```http
POST /collections/{collection_name}/points/search/batch
{
  "searches": [
    {"vector": [...], "limit": 10},
    {"vector": [...], "limit": 10}
  ]
}
```

[Batch search docs](https://search.qdrant.tech/md/documentation/search/search/?s=batch-search-api)

## 5. Use Global Rescoring (if using oversampling)

With quantization enabled, prefer global rescoring over per-segment rescoring to minimize disk reads for the full vectors:

```json
{
  "params": {
    "quantization": {
      "rescore": true
    }
  }
}
```

[Large-scale search tutorial](https://search.qdrant.tech/md/documentation/tutorials-operations/large-scale-search/?s=search-query)

## Expected Impact

| Change | Estimated gain |
|---|---|
| Quantization + always_ram | 2-3x (eliminates disk IO) |
| Segment reduction to 2 | 10-20% |
| Optimizer CPU budget | 10-30% (during updates) |
| Batch search | 20-40% (if currently sending individual requests) |

Quantization alone should get you from 150 to 350-450 QPS. Combined with the other changes, 500 QPS on a single node is realistic.

## If Still Not Enough

If you hit CPU saturation after these changes, the next step is adding a read replica with `replication_factor: 2`. Each replica doubles your query capacity. [Replication docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication)

Do **not** run above ~90% RAM utilization. OS cache eviction causes severe performance degradation.
