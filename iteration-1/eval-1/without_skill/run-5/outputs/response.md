Here's what's going on and what to do about it.

## The Problem: Memory Pressure

50M vectors at 768 dimensions = ~150GB of raw vector data (float32). Your 64GB node can't hold the working set in RAM, so the OS is constantly evicting pages from cache. That's your 200ms p99.

## Step 1: Enable Scalar Quantization (try this first)

Scalar quantization compresses vectors 4x (float32 to uint8), bringing your vector footprint from ~150GB down to ~37GB. That fits in 64GB with room for HNSW graph and payload indexes.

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

Then search with oversampling + rescore to recover accuracy:

```json
{
  "vector": [...],
  "limit": 10,
  "params": {
    "quantization": {
      "rescore": true,
      "oversampling": 1.5
    }
  }
}
```

## Step 2: Tune HNSW and Segments for Latency

Since you're optimizing for latency (not throughput), increase segment count to parallelize search across CPU cores:

```json
{
  "optimizers_config": {
    "default_segment_number": 16
  }
}
```

Lower `hnsw_ef` at query time to trade a small amount of recall for speed:

```json
{
  "params": {
    "hnsw_ef": 64
  }
}
```

Default is 128. Drop to 64 and benchmark your recall. Most workloads see minimal recall loss.

## Step 3: Check Optimizer Status

If you recently bulk-loaded data, the optimizer may still be building indexes. Unindexed segments are searched with brute force.

```http
GET /collections/{collection_name}
```

Look at `optimizer_status`. If it says `indexing`, your searches are hitting unindexed segments. You can also test this by adding `"indexed_only": true` to your search params. If that's dramatically faster, wait for the optimizer to finish.

## Do You Need More Nodes?

**Not yet.** Quantization alone should solve your problem on a single 64GB node. If after quantization you're still above 50ms, then:

- **Vertical first**: bump to 128GB RAM. Simpler ops, no network overhead. Good up to ~100M vectors with 768 dims and quantization.
- **Horizontal only if**: you need fault tolerance, or vertical isn't enough. Minimum viable cluster is 3 nodes, 6 shards, `replication_factor: 2`.

## What NOT to Do

- Don't put HNSW on disk for a latency-sensitive workload
- Don't run at >80% resident RAM (you're likely above that now, which is the root cause)
- Don't increase segment count for throughput (fewer = better for throughput, more = better for latency)
- Don't create payload indexes on every field (wastes RAM)
- Don't jump to horizontal scaling before trying quantization. It adds operational complexity for a problem that's fundamentally about memory pressure.

**TL;DR**: Enable scalar quantization with `always_ram: true`, bump segments to 16, drop `hnsw_ef` to 64. That should get you under 50ms on your existing node without adding any hardware.
