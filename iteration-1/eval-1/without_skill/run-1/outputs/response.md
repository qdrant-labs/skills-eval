Here's your situation and what to do about it.

## The math: you're in memory pressure

- **50M vectors x 768 dims x 4 bytes x 1.5 (overhead) = ~230 GB** for full-precision vectors + HNSW index
- Your 64GB node can't hold that in RAM. The OS is constantly evicting pages from cache, which is exactly why your p99 is 200ms.
- Running at >80% RAM utilization is a performance cliff for Qdrant. You're way past it.

## Step 1: Enable scalar quantization (before adding nodes)

This is the single biggest win. Scalar quantization (SQ) compresses float32 to int8, cutting vector memory by ~4x.

```http
PUT /collections/{collection_name}
{
  "quantization_config": {
    "scalar": {
      "type": "int8",
      "quantile": 0.99,
      "always_ram": true
    }
  }
}
```

With SQ: **~230GB / 4 = ~57GB** for quantized vectors. That fits in 64GB, but barely, with no headroom for HNSW, payload indexes, or optimizer operations.

## Step 2: Scale vertically to 128GB RAM

With quantization, 128GB gives you comfortable headroom (~45% utilization). This alone should drop your p99 well under 50ms since the entire quantized index fits in RAM.

If vertical scaling isn't an option, go horizontal (see step 3).

## Step 3 (if needed): Tune HNSW for latency

Once memory pressure is resolved, tune search params:

```json
{
  "params": {
    "hnsw_ef": 64
  }
}
```

Lower `hnsw_ef` trades a small amount of recall for faster search. Default is 128. Try 64 and measure recall impact.

Also increase segment count to parallelize search across cores:

```json
{
  "optimizers_config": {
    "default_segment_number": 16
  }
}
```

## Step 4 (if vertical isn't enough): Go horizontal

If you can't get a bigger node, go to a 3-node cluster:

- **3 nodes**, each 64GB RAM
- **6 shards**, `replication_factor: 2`
- Each node holds ~2 shards, with quantized data comfortably fitting in RAM
- This also gives you fault tolerance (can lose 1 node)

## Recommended action order

1. **Enable scalar quantization with `always_ram: true`** (immediate, no downtime)
2. **Bump RAM to 128GB** (or go to 3x64GB cluster)
3. **Set `default_segment_number: 16`** to parallelize across CPU cores
4. **Lower `hnsw_ef` to 64-96** at query time and benchmark recall vs latency

Quantization + adequate RAM should get you to sub-20ms p99 comfortably. The 200ms you're seeing is almost certainly disk thrashing from memory pressure, not a compute bottleneck.
