## The problem: you're tuning in the wrong direction

Throughput and latency are opposite tuning directions. Both changes you made (raising `hnsw_ef` and increasing segments to 16) optimize for latency/accuracy at the cost of throughput.

**Why each change hurt you:**

1. **Higher `hnsw_ef`**: More candidates evaluated per query = more CPU per query = fewer queries can run in parallel. Only increase this if you need better recall, not more QPS.

2. **16 segments**: Each query must fan out to all 16 segments, merge results, and return. More segments = more per-query overhead. For throughput, you want **fewer, larger segments**.

## What to do instead

### Step 1: Fix segment config (biggest win)

Drop to 2 segments. This is the single most impactful change for throughput:

```json
{
  "optimizers_config": {
    "default_segment_number": 2
  }
}
```

Ref: [Maximizing throughput](https://search.qdrant.tech/md/documentation/operations/optimize/?s=maximizing-throughput)

### Step 2: Enable quantization with always_ram

20M vectors at 384 dims = ~28GB raw vectors. That's tight on 32GB RAM. Scalar quantization cuts that to ~7GB and keeps everything in RAM, eliminating disk I/O:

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

Ref: [Quantization](https://search.qdrant.tech/md/documentation/manage-data/quantization/)

### Step 3: Lower hnsw_ef back down

Set `hnsw_ef` to something reasonable for throughput (64-128 range). Higher values burn CPU for marginal recall gains:

```json
{
  "params": {
    "hnsw_config": {
      "ef": 64
    }
  }
}
```

### Step 4: Reserve CPU for queries

With 8 cores, limit the optimizer to 2 CPUs so 6 remain available for serving queries:

```json
{
  "optimizer_cpu_budget": 2
}
```

Ref: [Low latency search](https://search.qdrant.tech/md/documentation/search/low-latency-search/)

### Step 5: Use batch search API

If your clients send individual queries, switch to batch search to amortize overhead across multiple queries in one request.

Ref: [Batch search](https://search.qdrant.tech/md/documentation/search/search/?s=batch-search-api)

## Will this get you to 500 QPS?

Steps 1-3 alone should roughly 3-4x your current throughput on 8 cores. If you're still short after all five steps, you have two options:

- **Add read replicas** with `replication_factor: 2` to double query capacity. Ref: [Distributed deployment](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication)
- **Upgrade to a larger node** (16 cores) if you want to stay single-node

The general rule: do not run above ~90% RAM utilization. OS cache eviction causes severe performance degradation, and at 28GB raw vectors on 32GB RAM you're right in that danger zone. Quantization fixes this.
