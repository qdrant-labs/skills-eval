## The Problem: You're Way Over RAM Capacity

Quick math on your working set:

```
50M vectors × 768 dims × 4 bytes × 1.5 (HNSW overhead) ≈ 230 GB
```

You have 64 GB. Your data is ~3.6x what fits in RAM, so Qdrant is constantly hitting disk via mmap. That's the root cause of your 200ms p99. No amount of tuning will fix this without addressing the RAM gap.

## Recommended Path

### Step 1: Enable Scalar Quantization (biggest single win)

Scalar quantization reduces vector memory by ~4x, bringing your working set from ~230 GB down to ~60 GB, which actually fits in 64 GB.

```json
PUT /collections/{name}
{
  "vectors": {
    "size": 768,
    "distance": "Cosine",
    "quantization_config": {
      "scalar": {
        "type": "int8",
        "always_ram": true
      }
    }
  }
}
```

Set `always_ram: true` to keep quantized vectors and HNSW index pinned in memory. [Quantization docs](https://search.qdrant.tech/md/documentation/manage-data/quantization/)

### Step 2: Vertical scale to 96-128 GB RAM

Even with quantization fitting at ~60 GB, you're right at the 80% threshold where performance cliffs. Scale to 96 GB minimum (128 GB preferred) to leave headroom for payload indexes, optimizer operations, and OS cache. Running above 80% RAM causes severe, sustained latency degradation.

### Step 3: Tune for latency

- Increase segment count to match CPU cores: `default_segment_number: 16` (or however many cores you have). More segments = more parallelism per query. [Latency optimization](https://search.qdrant.tech/md/documentation/operations/optimize/?s=minimizing-latency)
- Reduce `hnsw_ef` at query time (e.g., from default 128 down to 64). Trades a small amount of recall for significant latency reduction. [Search params](https://search.qdrant.tech/md/documentation/operations/optimize/?s=fine-tuning-search-parameters)
- Make sure you're on local NVMe, not network-attached storage.

### Step 4: If that's still not enough, go horizontal

If after quantization + vertical scaling you're still above 50ms, then go to a distributed setup:

- **3 nodes, 6 shards, replication_factor: 2** as a baseline
- This distributes search across nodes (each node searches fewer vectors = lower latency)
- Also gives you fault tolerance

## What I'd Do First

1. Enable scalar quantization with `always_ram: true` (this alone might get you under 50ms)
2. Bump RAM to 96-128 GB
3. Set `default_segment_number` to your CPU core count
4. Measure again before adding nodes

Horizontal scaling adds permanent operational complexity. Exhaust vertical + quantization first since your dataset at 50M vectors is well within single-node territory with proper quantization.
