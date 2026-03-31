# Scaling from 150 to 500 QPS

Your bottleneck is almost certainly a combination of RAM pressure and segment configuration. Here's the math and what to do:

## 1. Enable Scalar Quantization (biggest win)

Raw vectors: 20M × 384 × 4 bytes = **~29GB**. That's nearly your entire 32GB, leaving almost nothing for OS cache or indexes.

With scalar quantization: 20M × 384 × 1 byte = **~7.3GB**. Massive difference.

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

Setting `always_ram: true` keeps quantized vectors in memory and pushes original vectors to disk, which is exactly what you want for throughput. [Quantization docs](https://search.qdrant.tech/md/documentation/manage-data/quantization/)

## 2. Reduce Segment Count

Fewer, larger segments means less per-query overhead. Set to 2 segments for your 8-core node:

```json
PUT /collections/{name}
{
  "optimizers_config": {
    "default_segment_number": 2
  }
}
```

[Maximizing throughput docs](https://search.qdrant.tech/md/documentation/operations/optimize/?s=maximizing-throughput)

## 3. Limit Optimizer CPU Budget

Reserve CPUs for queries by capping how many cores indexing/optimization can use:

```yaml
# config.yaml
storage:
  optimizer_cpu_budget: 2
```

This gives indexing 2 cores and leaves **6 cores for search**, preventing background optimizations from stealing query throughput.

[Low latency search docs](https://search.qdrant.tech/md/documentation/search/low-latency-search/)

## 4. Use Batch Search API

If your clients send individual queries, switch to batch search to amortize overhead:

```json
POST /collections/{name}/points/search/batch
{
  "searches": [
    {"vector": [...], "limit": 10},
    {"vector": [...], "limit": 10}
  ]
}
```

[Batch search docs](https://search.qdrant.tech/md/documentation/search/search/?s=batch-search-api)

## 5. Use Global Rescoring

Since original vectors will be on disk after enabling quantization with `always_ram`, use global rescoring to minimize disk reads:

```json
{
  "search_params": {
    "quantization": {
      "rescore": true
    }
  }
}
```

See the [large-scale search tutorial](https://search.qdrant.tech/md/documentation/tutorials-operations/large-scale-search/?s=search-query).

## If Still Not Enough

After these tunings, if you're still under 500 QPS, you have two options:

- **Add read replicas** with `replication_factor: 2` to double query capacity. Each replica adds independent throughput. [Replication docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication)
- **Upgrade disk** to provisioned IOPS or local NVMe, since original vectors on disk will be hit during rescoring. [Disk performance article](https://qdrant.tech/articles/memory-consumption/)

## Apply in This Order

1. Quantization (biggest impact, frees ~22GB of RAM)
2. Segment count reduction
3. Optimizer CPU budget
4. Batch search on the client side
5. Horizontal scaling only if 1-4 aren't enough

The quantization change alone should give you a dramatic jump since right now you're almost certainly thrashing between RAM and disk on every query.
