Your 200ms p99 is almost certainly caused by RAM pressure. Let me break down why and what to do.

## The Problem: RAM

Rough RAM estimate for your dataset:
- `50M × 768 × 4 bytes × 1.5 (overhead)` ≈ **230 GB**
- You have **64 GB**. That's ~28% of what you need.

You're way past the 80% threshold where performance falls off a cliff. The OS is constantly evicting pages from cache, causing disk reads on every query. This isn't gradual degradation, it's a performance cliff.

## Step 1: Enable Quantization (do this first, biggest bang)

Scalar quantization cuts vector memory by 4x, bringing your estimate from ~230 GB down to ~60-70 GB, which fits in 64 GB.

```http
PUT /collections/{name}
{
  "vectors": {
    "on_disk": true
  },
  "quantization_config": {
    "scalar": {
      "type": "int8",
      "quantile": 0.99,
      "always_ram": true
    }
  }
}
```

With `always_ram: true`, quantized vectors stay in RAM for search while full vectors live on disk. This alone may solve your problem without adding nodes. [Quantization docs](https://search.qdrant.tech/md/documentation/manage-data/quantization/)

## Step 2: Tune for Latency

Increase segment count to parallelize search across CPU cores:

```http
PUT /collections/{name}
{
  "optimizers_config": {
    "default_segment_number": 16
  }
}
```

At query time, reduce `hnsw_ef` to trade a small amount of recall for speed:

```json
{
  "params": {
    "hnsw_ef": 64
  }
}
```

Start at 64, test recall, increase if needed. [Search params](https://search.qdrant.tech/md/documentation/operations/optimize/?s=fine-tuning-search-parameters)

## Step 3: Decide on Scaling

**If quantization gets you under 50ms on the single node:** you're done. Monitor RAM usage and keep it under 80%.

**If you still need more:** scale vertically first. A 128 GB node with quantization gives you plenty of headroom and avoids distributed system complexity.

**If you need fault tolerance too:** go horizontal with 3 nodes, 6 shards, `replication_factor: 2`. But don't jump here before trying the above. [Horizontal scaling](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=resharding)

## What NOT to Do

- Don't add nodes before trying quantization. You'd be distributing the same problem across more machines.
- Don't run at current RAM levels hoping it'll stabilize. Cache eviction degradation can persist for days.
- Don't use NVMe-less or network-attached storage if vectors are on disk. Local NVMe is critical.

**TL;DR:** Enable scalar quantization with `always_ram: true`, bump segments to 16, tune `hnsw_ef` down. That should get you well under 50ms on your existing node. If not, go to 128 GB RAM before adding nodes.
