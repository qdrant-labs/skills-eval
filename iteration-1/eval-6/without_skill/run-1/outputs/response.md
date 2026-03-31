Here's your situation and what to tune, in priority order:

## 1. Memory check first

20M vectors x 384 dims x 4 bytes = ~29 GB for raw vectors alone. With HNSW graph overhead, you're likely exceeding 32 GB RAM. This means vectors are spilling to disk, which is your biggest bottleneck.

**Fix: Enable scalar quantization with `always_ram=true`**

Scalar quantization compresses vectors to 1 byte per dimension, cutting vector RAM from ~29 GB to ~7.5 GB, leaving plenty of room for HNSW and payload indexes.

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

Use oversampling + rescore to maintain accuracy:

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

## 2. Reduce segment count

Fewer, larger segments reduce per-query overhead, which directly increases throughput.

```http
PUT /collections/{collection_name}
{
  "optimizers_config": {
    "default_segment_number": 2
  }
}
```

This triggers a re-optimization. Wait for it to complete before benchmarking.

## 3. Reserve CPU for queries

If you're doing any writes/updates, the optimizer competes for CPU. On your 8-core node:

```yaml
# config.yaml
storage:
  optimizer_cpu_budget: 2
```

This reserves 6 cores for search, 2 for indexing.

## 4. Use batch search API

If your clients send individual queries, switch to batch search to amortize network and scheduling overhead:

```http
POST /collections/{collection_name}/points/query/batch
{
  "searches": [
    {"vector": [...], "limit": 10},
    {"vector": [...], "limit": 10}
  ]
}
```

## 5. If still not enough: horizontal scaling

After the above tuning, if you're still CPU-bound at ~300-400 QPS, add a second node with replication:

```http
PUT /collections/{collection_name}
{
  "replication_factor": 2
}
```

Each replica doubles your read capacity.

## Summary of expected impact

| Change | Expected gain |
|---|---|
| Scalar quantization + `always_ram` | 2-3x (eliminates disk I/O) |
| Reduce segments to 2 | 20-40% |
| `optimizer_cpu_budget: 2` | 10-20% (if writes are active) |
| Batch search | 20-50% (depends on batch size) |

Quantization alone should get you from 150 to 350-450 QPS. Combined with segment reduction and batching, 500 QPS on a single node is realistic. If you're still short, one read replica will comfortably get you there.
