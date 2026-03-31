Your RAM is the problem. Let me break down why and what to do.

## The Root Cause: RAM Starvation

Rough memory estimate for your dataset:

```
50M × 768 × 4 bytes × 1.5 (overhead) ≈ 230 GB
```

You have 64GB. Your working set is ~3.6x your available RAM. The OS is constantly evicting pages from cache, which causes exactly the kind of sustained latency degradation you're seeing. This isn't a "add more nodes" problem first, it's a "not enough RAM" problem.

## Recommended Path

### Step 1: Enable Scalar Quantization (immediate, no hardware change)

This cuts vector memory by ~4x, bringing your estimate from ~230GB down to ~58GB, which actually fits in 64GB.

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

Set `always_ram: true` to keep quantized vectors and HNSW index in memory. [Quantization docs](https://search.qdrant.tech/md/documentation/manage-data/quantization/)

With quantization + oversampling at query time, you'll retain good recall while drastically reducing memory pressure.

### Step 2: Tune for Latency

- **Increase segment count** to match your CPU cores (e.g., `default_segment_number: 16`). More segments = more parallel search within a single query. [Optimizer tuning](https://search.qdrant.tech/md/documentation/operations/optimize/?s=minimizing-latency)
- **Reduce `hnsw_ef`** at query time (e.g., from default 128 to 64). Trades a small amount of recall for significant latency improvement. [Search params](https://search.qdrant.tech/md/documentation/operations/optimize/?s=fine-tuning-search-parameters)
- **Use local NVMe** if you're on network-attached storage. Disk latency matters for any vectors that spill to mmap.

### Step 3: Vertical Scale if Quantization Isn't Enough

If after quantization your RAM is still tight (payload indexes, HNSW overhead, WAL all add up), scale to 96GB or 128GB. This is simpler and cheaper than going horizontal. Keep the 80% RAM rule: never run above 80% utilization, performance falls off a cliff, not gradually.

### Step 4: Go Horizontal Only If Needed

If after quantization + vertical scaling you still can't hit 50ms p99, then go distributed:

- **3 nodes, 6 shards, `replication_factor: 2`** as your baseline config
- This gives you 2 shards per node, fault tolerance, and zero-downtime maintenance
- More nodes = more independent IOPS, which helps if disk is the bottleneck

## What I'd Do in Your Shoes

1. Enable scalar quantization with `always_ram: true` today
2. Set `default_segment_number` to your CPU core count
3. Drop `hnsw_ef` to 64-96 at query time and benchmark
4. Monitor RAM via Prometheus/Grafana after reindexing completes ([Monitoring](https://search.qdrant.tech/md/documentation/manage-data/quantization/))

There's a good chance quantization alone gets you under 50ms without adding any nodes. The 200ms p99 you're seeing is almost certainly cache thrashing, not a compute problem.
