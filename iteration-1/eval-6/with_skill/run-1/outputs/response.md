## What's going wrong

You're tuning in the wrong direction. Both changes you made hurt throughput:

1. **Increasing `hnsw_ef`** increases search accuracy but makes each query do more work, reducing QPS. It's a latency/accuracy knob, not a throughput knob.

2. **16 segments** is way too many. Each query must search every segment independently, so more segments = more overhead per query. For throughput, you want **fewer, larger segments** (e.g., `default_segment_number: 2`). [Maximizing throughput docs](https://search.qdrant.tech/md/documentation/operations/optimize/?s=maximizing-throughput)

## Step 1: Fix the config

```json
{
  "optimizers_config": {
    "default_segment_number": 2
  },
  "hnsw_config": {
    "ef": 64
  }
}
```

Drop `hnsw_ef` back to something reasonable (64-128). Only increase it if you need higher recall, understanding it costs QPS.

## Step 2: Enable quantization

Your dataset is ~20M x 384 dims x 4 bytes = ~29GB raw vectors, which barely fits in 32GB RAM (leaving almost nothing for the OS, indexes, or payload). You're almost certainly hitting disk I/O.

Enable **scalar quantization** with `always_ram: true` to cut vector memory by ~4x:

```json
{
  "quantization_config": {
    "scalar": {
      "type": "int8",
      "always_ram": true
    }
  }
}
```

This drops vector RAM usage to ~7-8GB, keeping everything in memory and eliminating disk bottleneck. [Quantization docs](https://search.qdrant.tech/md/documentation/manage-data/quantization/)

## Step 3: Use batch search

If you're sending 500 individual search requests, switch to the **batch search API** to amortize per-request overhead. [Batch search docs](https://search.qdrant.tech/md/documentation/search/search/?s=batch-search-api)

## Step 4: Limit optimizer CPU budget

Set `optimizer_cpu_budget: 2` so indexing only uses 2 of your 8 cores, reserving 6 for queries. This prevents background optimization from stealing CPU during search. [Low latency search docs](https://search.qdrant.tech/md/documentation/search/low-latency-search/)

## Will this get you to 500 QPS?

Steps 1-4 on a single 8-core node should get you a significant jump from 150. Whether it hits 500 depends on your query complexity (filters, rescoring, etc.).

If you're still short after these changes, you need **horizontal scaling with read replicas**. Set `replication_factor: 2` or `3` across multiple nodes, each replica adds independent query capacity. [Replication docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication)

With 2 replicas + the tuning above, 500 QPS on this dataset size is realistic.
