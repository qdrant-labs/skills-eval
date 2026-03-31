Here's what's going on and what to do about it:

## The Problem: Memory Pressure

Let's do the math on your setup:

- **Raw vector size:** 50M x 768 x 4 bytes = ~143 GB
- **With HNSW overhead (~25%):** ~179 GB
- **Your RAM:** 64 GB

You're massively over-committed. Your working set is ~3x your available RAM. The OS page cache is thrashing on every query, which is why you're at 200ms p99. This is memory pressure, not a compute problem.

## Recommended Fix: Scalar Quantization + Vertical Scale

**Step 1: Enable scalar quantization (biggest win)**

Scalar quantization compresses each float32 to INT8, cutting vector memory by 4x.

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

With scalar quantization your vector footprint drops to ~36 GB. Add HNSW overhead and you're at roughly 45 GB. That fits in 64 GB with some headroom.

Use oversampling + rescoring at query time to recover accuracy:

```json
{
  "search_params": {
    "quantization": {
      "rescore": true,
      "oversampling": 1.5
    }
  }
}
```

**Step 2: Tune for latency**

Set segment count to match your CPU core count for parallel segment search:

```http
PUT /collections/{collection_name}
{
  "optimizers_config": {
    "default_segment_number": 16
  }
}
```

Lower `hnsw_ef` at query time if you can tolerate a small recall trade-off (default is 128, try 64 or even 48):

```json
{
  "params": {
    "hnsw_ef": 64
  }
}
```

**Step 3: If still not enough, scale RAM to 96-128 GB**

If quantization alone doesn't get you under 50ms p99, bump the node to 96 GB or 128 GB. This keeps things simple: one node, no distributed complexity. A single node can handle 50M vectors with quantization comfortably at that RAM level.

## When to Add Nodes Instead

Don't go horizontal yet. You'd need it if:
- You need fault tolerance / high availability (replication)
- You need more QPS than a single node's CPU can deliver
- Data grows past what even a 128 GB node can handle with quantization

For your current setup (50M vectors, 768d, latency-focused), **scalar quantization on your existing 64 GB node** should get you well under 50ms p99 without adding any nodes.

## What NOT to Do

- Don't put HNSW on disk for a latency-sensitive workload
- Don't set `always_ram: false` on quantization (defeats the purpose)
- Don't run at >80% RAM utilization (performance cliff, not gradual degradation)
- Don't increase segment count too high for throughput workloads (more segments = lower latency but lower throughput)
