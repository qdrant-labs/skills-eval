Here's the diagnosis and plan for your setup:

## The Problem: Memory Pressure

50M vectors at 768 dims at full precision = **~230 GB** of vector data (`50M * 768 * 4 bytes * 1.5 overhead`). Your 64 GB node is way undersized. The vectors are spilling to disk, and OS page cache eviction is killing your latency. This is the #1 cause of slow search in Qdrant.

## Recommended Path (before adding nodes)

### Step 1: Enable Scalar Quantization (biggest win)

This cuts vector memory by ~4x, bringing your working set to ~57 GB, which fits in 64 GB but is still tight (>80% threshold).

```json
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

Then search with oversampling to recover accuracy:

```json
{
  "params": {
    "quantization": {
      "rescore": true,
      "oversampling": 1.5
    }
  }
}
```

### Step 2: Scale RAM to 96-128 GB

Even with quantization, 64 GB puts you right at the danger zone (~80%+ utilization). You need headroom for HNSW index (~20-30% overhead), payload indexes, and optimizer operations. **128 GB** gives you comfortable room. This is a vertical scaling move, much simpler than going horizontal.

### Step 3: Tune for Latency

Increase segment count to parallelize search across CPU cores:

```json
PUT /collections/{collection_name}
{
  "optimizers_config": {
    "default_segment_number": 16
  }
}
```

Lower `hnsw_ef` at query time (trade a bit of recall for speed):

```json
{
  "params": {
    "hnsw_ef": 64
  }
}
```

Default is 128. Drop to 64 or even 48 and measure recall impact.

### Step 4: Check Optimizer Status

Run `GET /collections/{collection_name}` and verify `optimizer_status` is `"ok"`. If optimizers are still running (common after bulk ingestion), they compete for CPU and tank latency. Set `optimizer_cpu_budget` to limit background CPU usage during peak hours.

## Do You Need More Nodes?

**Not yet.** Vertical scaling (more RAM + quantization) should get you under 50ms for 50M vectors at 768 dims on a single node. Horizontal scaling adds operational complexity (resharding, replication, network hops) and is warranted when:

- Data exceeds what one node can hold even with quantization
- You need fault tolerance / HA (then add replicas)
- Single-node CPU is maxed out

If after quantization + 128 GB RAM + segment tuning you're still above 50ms, **then** consider a 2-3 node cluster with sharding. But try the cheaper path first.
