You're at ~30GB just for raw vectors (20M × 384 × 4B), so 32GB RAM is extremely tight. That's likely your biggest bottleneck. Here's the priority order:

## 1. Enable Scalar Quantization (biggest win)

This cuts vector memory by ~4x, getting everything into RAM with room for OS cache.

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

With `always_ram: true`, quantized vectors stay in memory while originals can live on disk. This alone should dramatically increase QPS since you're almost certainly IOPS-bound right now. [Quantization docs](https://search.qdrant.tech/md/documentation/manage-data/quantization/)

## 2. Reduce Segment Count

Fewer, larger segments = less per-query overhead for throughput workloads.

```json
PUT /collections/{name}
{
  "optimizers_config": {
    "default_segment_number": 2
  }
}
```

[Maximizing throughput](https://search.qdrant.tech/md/documentation/operations/optimize/?s=maximizing-throughput)

## 3. Limit Optimizer CPU Budget

Reserve CPUs for queries instead of indexing:

```yaml
# config.yaml
optimizer_cpu_budget: 2
```

This gives 6 of your 8 cores to search, 2 to indexing. Without this, background optimization can steal CPU during writes. [Low latency search](https://search.qdrant.tech/md/documentation/search/low-latency-search/)

## 4. Use Batch Search API

If your clients send individual requests, switch to batch search to amortize overhead. [Batch search](https://search.qdrant.tech/md/documentation/search/search/?s=batch-search-api)

## 5. Use Global Rescoring with Quantization

When searching with quantized vectors, use `rescore: true` with oversampling to maintain quality while reducing disk reads:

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

[Large-scale search tutorial](https://search.qdrant.tech/md/documentation/tutorials-operations/large-scale-search/?s=search-query)

## If Still Not Enough: Horizontal Scale

After tuning, if you're still under 500 QPS, add read replicas. With `replication_factor: 2` on a second node, you roughly double query capacity without re-sharding. [Replication docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication)

## Summary

| Change | Expected Impact |
|---|---|
| Scalar quantization + `always_ram` | 2-4x (eliminates disk bottleneck) |
| 2 segments instead of default | 10-30% improvement |
| `optimizer_cpu_budget: 2` | Reduces latency spikes during writes |
| Batch search | 20-50% if currently sending individual requests |

Quantization is your first move. Getting vectors out of disk and into RAM on a 32GB node with 28.8GB of raw vectors is almost certainly why you're stuck at 150 QPS.
