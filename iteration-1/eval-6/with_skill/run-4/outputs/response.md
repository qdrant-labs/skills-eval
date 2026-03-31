## You're tuning in the wrong direction

Both changes you made hurt throughput:

1. **Increasing `hnsw_ef`** increases search accuracy but makes each query slower, which directly reduces QPS. If you don't need higher recall, lower it back (default is 128, try even lower like 64-100 if your accuracy tolerance allows).

2. **16 segments is the opposite of what you want.** More segments means each query has to search more segments and merge more results. For throughput, you want **fewer, larger segments**. Set `default_segment_number: 2` on an 8-core machine. [Maximizing throughput docs](https://search.qdrant.tech/md/documentation/operations/optimize/?s=maximizing-throughput)

## Concrete plan to get from 150 to 500 QPS

### Step 1: Fix segment config and ef

```http
PUT /collections/{name}
{
  "optimizers_config": {
    "default_segment_number": 2
  }
}
```

Lower `hnsw_ef` at search time to the minimum acceptable for your recall target (start at 64, measure recall, increase only if needed).

### Step 2: Enable quantization with `always_ram`

20M vectors at 384 dims = ~28GB raw float32. That's tight on 32GB RAM. Scalar quantization cuts vector memory by 4x (~7GB), leaving headroom for HNSW index and OS cache.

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

With quantization, search runs on compressed vectors in RAM and only rescores top candidates from disk. This alone can 2-3x your throughput. [Quantization docs](https://search.qdrant.tech/md/documentation/manage-data/quantization/)

For best throughput with quantization, use global rescoring over per-segment rescoring to reduce disk reads. See the [large-scale search tutorial](https://search.qdrant.tech/md/documentation/tutorials-operations/large-scale-search/?s=search-query).

### Step 3: Use batch search API

If your clients send individual queries, switch to batch search to amortize per-request overhead. [Batch search docs](https://search.qdrant.tech/md/documentation/search/search/?s=batch-search-api)

### Step 4: Limit optimizer CPU budget

Ongoing indexing/optimization steals CPU from queries. Reserve cores for search:

```yaml
optimizer_cpu_budget: 2  # uses 2 cores for indexing, leaves 6 for queries
```

[Low latency search docs](https://search.qdrant.tech/md/documentation/search/low-latency-search/)

### Step 5: If still not enough, add a read replica

Steps 1-4 should realistically get you 3-4x improvement (450-600 QPS range). If you're still short, add a second node with `replication_factor: 2`. Each replica doubles your read capacity without re-sharding. [Replication docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication)

### What NOT to do

- Don't try to optimize throughput and latency simultaneously on the same node. They pull in opposite directions.
- Don't run at >90% RAM utilization. OS cache eviction causes severe degradation, which is another reason quantization is important for your setup.
- Don't scale horizontally before fixing the config. You'd just be replicating a bad setup.
