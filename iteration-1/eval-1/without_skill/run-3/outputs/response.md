Here's what's happening and how to fix it.

## The Problem: Memory Pressure

Your working set is way bigger than your RAM:

```
50M vectors × 768 dims × 4 bytes = ~143 GB (raw vectors alone)
+ HNSW index overhead (~30%)     = ~186 GB total
Available RAM                    = 64 GB
```

Your vectors are being served from disk via OS page cache, and cache eviction is killing your p99. This is the #1 cause of latency issues in Qdrant.

## Recommended Fix: Scalar Quantization + Vertical Scale

**Step 1: Enable scalar quantization** (gets you 4x vector compression)

```json
PUT /collections/{name}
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

This reduces your in-RAM vector footprint from ~143 GB to ~36 GB. With `always_ram: true`, quantized vectors stay pinned in memory.

**Step 2: Scale RAM to 128 GB**

After quantization:
- Quantized vectors: ~36 GB
- HNSW index: ~25-35 GB
- Payload indexes, WAL, overhead: ~10-15 GB
- Total: ~80-85 GB

128 GB gives you the 20% headroom you need for optimizer operations. 64 GB is still too tight even with quantization once you account for HNSW.

**Step 3: Tune segments and search params**

```yaml
# Increase segment count to parallelize search across cores
optimizers_config:
  default_segment_number: 16  # match your CPU core count

# At query time, lower hnsw_ef to trade recall for speed
search_params:
  hnsw_ef: 64  # default is 128, try 64 or even 48
```

**Step 4: Use oversampling with rescore** to recover any recall lost from quantization:

```json
{
  "search_params": {
    "hnsw_ef": 64,
    "quantization": {
      "rescore": true,
      "oversampling": 2.0
    }
  }
}
```

## Do You Need More Nodes?

**Not yet.** A single 128 GB node with quantization should handle 50M 768-dim vectors well under 50ms p99. Horizontal scaling adds operational complexity (shard management, network latency, rebalancing) that you don't need at this data size.

Consider horizontal scaling when:
- You need fault tolerance/HA (then add replication)
- QPS requirements exceed what one node can serve
- Data grows past ~100M vectors

## Quick Wins Checklist

1. Enable scalar quantization with `always_ram: true`
2. Upgrade to 128 GB RAM
3. Set `default_segment_number: 16`
4. Lower `hnsw_ef` to 64 at query time
5. Enable `rescore: true` with `oversampling: 2.0`
6. Make sure you're on local NVMe, not network-attached storage
7. Check optimizer status (`/collections/{name}`) to confirm indexing is complete before benchmarking
