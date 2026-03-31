You're at ~30% of your target QPS. Here's a prioritized tuning plan:

## 1. Enable Scalar Quantization (biggest win)

Your raw vectors take ~29GB (20M × 384 × 4 bytes), which nearly fills your 32GB RAM. You're almost certainly hitting disk I/O. Scalar quantization cuts that to ~7.5GB, keeping everything in RAM.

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

Set `always_ram: true` so quantized vectors never spill to disk. Use oversampling + rescoring to maintain accuracy:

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

Docs: [Quantization](https://search.qdrant.tech/md/documentation/manage-data/quantization/)

## 2. Reduce Segment Count

Fewer, larger segments reduce per-query overhead, which directly improves throughput.

```json
PUT /collections/{name}
{
  "optimizers_config": {
    "default_segment_number": 2
  }
}
```

Docs: [Maximizing throughput](https://search.qdrant.tech/md/documentation/operations/optimize/?s=maximizing-throughput)

## 3. Limit Optimizer CPU Budget

Reserve CPUs for queries by capping how many cores indexing/optimization can use:

```yaml
# config.yaml
optimizer_cpu_budget: 2
```

This gives 6 of your 8 cores to query serving. Without this, background optimization can steal CPU during ingestion.

Docs: [Low latency search](https://search.qdrant.tech/md/documentation/search/low-latency-search/)

## 4. Use Batch Search API

If your clients send individual requests, switch to batch search to amortize overhead:

```json
POST /collections/{name}/points/search/batch
{
  "searches": [
    {"vector": [...], "limit": 10},
    {"vector": [...], "limit": 10}
  ]
}
```

Docs: [Batch search](https://search.qdrant.tech/md/documentation/search/search/?s=batch-search-api)

## 5. If Still Not Enough: Horizontal Scaling

After tuning, if you're still under 500 QPS on a single node, add read replicas. With `replication_factor: 3` across 3 nodes, you roughly triple query capacity without re-sharding.

Docs: [Distributed deployment](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication)

## Expected Impact

| Change | Estimated gain |
|---|---|
| Quantization + `always_ram` | 2-3x (eliminates disk I/O) |
| Segment reduction to 2 | 10-30% |
| Optimizer CPU budget | 10-20% under write load |
| Batch search | 20-40% depending on batch size |

Quantization alone should get you from 150 to 350-450 QPS. Combined with segment tuning and batching, 500 QPS on your current hardware is realistic. If you're also writing data concurrently, the optimizer CPU budget matters a lot.

**Key warning:** you're at ~90% RAM usage with raw vectors. Do not skip quantization, or OS cache eviction will keep degrading performance.
