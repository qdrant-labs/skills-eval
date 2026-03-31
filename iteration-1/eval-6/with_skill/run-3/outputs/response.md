## You're tuning in the wrong direction

Both changes you made hurt throughput:

1. **Increasing `hnsw_ef`** increases search accuracy but makes each query slower, which directly reduces QPS. Only raise `ef` if you need better recall. For throughput, keep it as low as your accuracy requirements allow.

2. **16 segments is way too many.** More segments means each query must search more segments and merge more results, adding per-query overhead. For throughput workloads, you want *fewer, larger* segments so each query touches less overhead.

## What to do instead

### Step 1: Fix segment count
Set `default_segment_number: 2` (not 16). This is the single biggest throughput lever.

```http
PUT /collections/{name}
{
  "optimizers_config": {
    "default_segment_number": 2
  }
}
```

[Maximizing throughput docs](https://search.qdrant.tech/md/documentation/operations/optimize/?s=maximizing-throughput)

### Step 2: Lower `hnsw_ef` to the minimum acceptable for your recall target
If you were at `ef: 128`, try `ef: 64` or even lower. Benchmark recall vs QPS to find your sweet spot.

### Step 3: Enable quantization with `always_ram: true`
20M vectors at 384 dims = ~28GB raw vectors. That's tight on 32GB RAM. Scalar quantization cuts that to ~7GB, keeping everything in RAM and eliminating disk I/O as a bottleneck.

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

[Quantization docs](https://search.qdrant.tech/md/documentation/manage-data/quantization/)

### Step 4: Use batch search API
If your client sends queries one at a time, switch to batch search to amortize overhead across multiple queries per request.

[Batch search docs](https://search.qdrant.tech/md/documentation/search/search/?s=batch-search-api)

### Step 5: Limit optimizer CPU budget
Indexing competes with search for CPU. Reserve most cores for queries:

```yaml
optimizer_cpu_budget: 2  # uses 2 of 8 cores for indexing, leaves 6 for search
```

[Low latency search docs](https://search.qdrant.tech/md/documentation/search/low-latency-search/)

### Step 6: If still not enough, add read replicas
With the tuning above on a single 8-core node, you should see a significant jump (possibly 3-4x). If you still can't hit 500 QPS, add a second node with `replication_factor: 2` to double your read capacity.

[Replication docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication)

## The key principle

**Throughput and latency are opposite tuning directions.** You were optimizing for per-query accuracy/latency (higher ef, more segments for parallelism), which is exactly backwards for QPS. Throughput wants fewer segments, lower ef, and quantized vectors in RAM.
