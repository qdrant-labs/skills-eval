Your RAM is way undersized for this workload, and that's the primary cause of the slow searches. Let me break it down.

## The Problem: RAM

Approximate RAM needed for your dataset (full precision):

```
50M × 768 × 4 bytes × 1.5 ≈ 230 GB
```

You have 64GB. Your working set is ~3.6x what fits in RAM, so the OS is constantly evicting pages from cache. This causes the exact sustained latency degradation you're seeing. The 80% RAM threshold is a performance cliff, not a gradual slope.

## Recommended Path

### Step 1: Add Scalar Quantization (immediate, no new hardware)

Scalar quantization reduces vector memory by ~4x, bringing your estimate down to ~57GB. That fits in 64GB, but with zero headroom (you need ~20% for HNSW index, payload indexes, WAL, and optimizer operations).

```http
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

Docs: [Quantization](https://search.qdrant.tech/md/documentation/manage-data/quantization/)

### Step 2: Scale up RAM to 128GB (strongly recommended)

Even with quantization, 64GB leaves no headroom. A 128GB node gives you comfortable room for quantized vectors + HNSW in RAM + payload indexes + optimizer operations. This is the simplest fix and avoids distributed system complexity.

If you're on Qdrant Cloud, resize through the [Cloud Console](https://cloud.qdrant.io/). For self-hosted, resize the VM/container.

### Step 3: Tune for latency

Once data fits in RAM, these settings will push you well under 50ms:

- **Increase segment count** to match CPU cores (e.g., `default_segment_number: 16`) so queries parallelize across segments. Docs: [Minimizing latency](https://search.qdrant.tech/md/documentation/operations/optimize/?s=minimizing-latency)
- **Reduce `hnsw_ef`** at query time (e.g., 64 or 128 instead of default 512). Trades a small amount of recall for significant speed. Docs: [Search params](https://search.qdrant.tech/md/documentation/operations/optimize/?s=fine-tuning-search-parameters)
- **Keep quantized vectors and HNSW in RAM** (`always_ram: true`)
- **Use local NVMe** if you aren't already. Network-attached storage adds latency.

### Do You Need Horizontal Scaling?

**Not yet.** At 50M vectors with quantization on a 128GB node, you should be well within single-node capacity. Go horizontal only if:

- You need fault tolerance (then: 3 nodes, 6 shards, `replication_factor: 2`)
- CPU is still maxed after tuning
- You're planning significant data growth beyond ~100M vectors

Jumping to horizontal adds permanent operational complexity. Vertical + quantization should get you under 50ms comfortably.

## Summary

| Action | Impact | Effort |
|---|---|---|
| Scalar quantization | ~4x RAM reduction | Config change, re-index |
| Scale to 128GB RAM | Eliminates cache eviction | Node resize |
| Increase segments to 16 | Parallelizes queries | Config change |
| Lower `hnsw_ef` to 128 | Faster search, slight recall tradeoff | Query param |

Do quantization + RAM upgrade first, then tune segments and `hnsw_ef`. You should see p99 drop dramatically once the working set fits in RAM.
