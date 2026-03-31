## You're tuning in the wrong direction

Both changes you made hurt throughput:

1. **Increasing `hnsw_ef`** improves recall/accuracy but makes each query slower, which directly reduces QPS. Lower `ef` = faster queries = higher throughput.

2. **16 segments is way too many.** More segments means each query has to search more segment indexes and merge more results. For throughput, you want *fewer, larger* segments so each query touches less overhead.

These are latency/accuracy knobs, not throughput knobs. Throughput and latency are opposite tuning directions.

## What to do instead

### 1. Reduce segments to 2

```json
PUT /collections/{name}
{
  "optimizers_config": {
    "default_segment_number": 2
  }
}
```

This is the single biggest win for QPS. [Maximizing throughput docs](https://search.qdrant.tech/md/documentation/operations/optimize/?s=maximizing-throughput)

### 2. Lower `hnsw_ef` back down

Drop it to 64-128 range (or whatever gives you acceptable recall). Every point of `ef` costs throughput.

### 3. Enable scalar quantization with `always_ram: true`

Your dataset: 20M vectors x 384 dims x 4 bytes = ~29GB raw vectors. That doesn't fit in 32GB RAM, so you're hitting disk. Scalar quantization cuts that to ~7.5GB, which fits comfortably.

```json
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

Search with quantized vectors in RAM, rescore top candidates from disk:

```json
POST /collections/{name}/points/query
{
  "query": [0.1, 0.2, ...],
  "params": {
    "quantization": {
      "rescore": true
    }
  }
}
```

[Quantization docs](https://search.qdrant.tech/md/documentation/manage-data/quantization/)

### 4. Use batch search API

If your queries arrive in bursts, batch them. This amortizes per-request overhead significantly. [Batch search docs](https://search.qdrant.tech/md/documentation/search/search/?s=batch-search-api)

### 5. Limit optimizer CPU budget

Reserve CPU for queries instead of background indexing:

```yaml
# config.yaml
optimizers:
  optimizer_cpu_budget: 2  # uses 2 of 8 cores for indexing, leaves 6 for search
```

[Low latency search docs](https://search.qdrant.tech/md/documentation/search/low-latency-search/)

## If you're still short after all that

With quantization in RAM + 2 segments + batching on 8 cores, you should get well past 500 QPS at 384 dims. But if not:

- **Add a read replica** (`replication_factor: 2`) to double query capacity. [Replication docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication)
- Check if disk I/O is the bottleneck (provisioned IOPS or NVMe helps). [Disk performance article](https://qdrant.tech/articles/memory-consumption/)
- On Linux, enable `io_uring` for async disk reads. [io_uring article](https://qdrant.tech/articles/io_uring/)

The core issue: you were optimizing for accuracy when you needed to optimize for throughput. Fewer segments, lower `ef`, quantization in RAM.
