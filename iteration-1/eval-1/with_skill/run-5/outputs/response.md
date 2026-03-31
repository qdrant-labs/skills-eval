Your RAM is severely undersized for this workload, and that's the primary cause of your latency issues. Let me break it down.

## The Problem: RAM

Approximate RAM needed for 50M × 768-dim vectors:

```
50,000,000 × 768 × 4 bytes × 1.5 ≈ 230 GB
```

You have 64GB. Your working set is ~3.6x your available RAM, which means the OS is constantly evicting pages from cache. This isn't gradual degradation; it's a performance cliff. 200ms p99 is actually not surprising here.

## Recommended Path

### Step 1: Enable Scalar Quantization (do this first, biggest bang)

Scalar quantization reduces vector memory by ~4x, bringing your footprint from ~230GB down to ~60GB, which fits in 64GB. [Quantization docs](https://search.qdrant.tech/md/documentation/manage-data/quantization/)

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

Setting `always_ram: true` keeps quantized vectors pinned in memory. This alone might get you under 50ms on a single node.

### Step 2: Tune for latency

- **Increase segment count** to match your CPU cores so queries parallelize across segments:
  ```json
  "optimizers_config": {
    "default_segment_number": 16
  }
  ```
  [Minimizing latency docs](https://search.qdrant.tech/md/documentation/operations/optimize/?s=minimizing-latency)

- **Reduce `hnsw_ef` at query time** (e.g., from default 128 to 64 or 32). Trades a small amount of recall for significant latency reduction. [Search params](https://search.qdrant.tech/md/documentation/operations/optimize/?s=fine-tuning-search-parameters)

### Step 3: Vertical scale the RAM

Even with quantization, 64GB leaves almost no headroom (you want 20% free for optimizers and OS cache). **Scale up to 96GB or 128GB**. This is simpler than going horizontal and directly addresses the root cause.

### Step 4: Go horizontal only if needed

If after quantization + vertical scaling you still can't hit 50ms, then go to a 3-node cluster with `replication_factor: 2` and 6 shards. More segments across more nodes means each node searches less data per query. But try the above first, because horizontal scaling adds permanent operational complexity.

## What NOT to do

- Don't add nodes before fixing the RAM problem. More nodes with the same undersized RAM just distributes the same cache eviction problem.
- Don't run above 80% RAM utilization. The degradation is severe and can persist for days after the pressure is relieved.
- Don't try to optimize latency and throughput simultaneously on the same node.

**TL;DR:** Enable scalar quantization with `always_ram: true`, bump to 128GB RAM, increase segment count, and lower `hnsw_ef`. That should get you well under 50ms without adding nodes.
