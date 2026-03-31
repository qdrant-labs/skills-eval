You're about 3.3x short of your target. Let me break down what's happening and the tuning path.

## Sizing reality check

20M vectors × 384 dims × 4 bytes = ~28.8GB just for raw vectors. With 32GB RAM, you're nearly RAM-bound before accounting for indexes, payloads, and OS overhead. This is your biggest bottleneck.

## Step 1: Enable quantization (biggest win)

Scalar quantization cuts vector memory by 4x (28.8GB → ~7.2GB), freeing RAM for OS cache and HNSW indexes.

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

Setting `always_ram: true` keeps quantized vectors in memory and avoids disk IO on every search. This alone should dramatically improve throughput. [Quantization docs](https://search.qdrant.tech/md/documentation/manage-data/quantization/)

## Step 2: Reduce segment count

Fewer, larger segments reduce per-query overhead. Set to 2 segments for a throughput workload:

```http
PUT /collections/{name}
{
  "optimizers_config": {
    "default_segment_number": 2
  }
}
```

[Maximizing throughput docs](https://search.qdrant.tech/md/documentation/operations/optimize/?s=maximizing-throughput)

## Step 3: Limit optimizer CPU budget

Reserve most CPUs for serving queries. On 8 cores, cap indexing at 2:

```yaml
# config.yaml
optimizer_cpu_budget: 2
```

This leaves 6 cores for query processing. [Low latency search docs](https://search.qdrant.tech/md/documentation/search/low-latency-search/)

## Step 4: Use batch search API

If your clients send individual requests, switch to batch search to amortize overhead per query. [Batch search docs](https://search.qdrant.tech/md/documentation/search/search/?s=batch-search-api)

## Step 5: If still short, add a read replica

After tuning, if you're at ~250-300 QPS but not 500, add one replica node with `replication_factor: 2`. Each replica roughly doubles read capacity. [Replication docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication)

## Recommended order

1. **Quantization + always_ram** (likely gets you from 150 → 300+ QPS)
2. **Segment count = 2** (incremental gain)
3. **optimizer_cpu_budget: 2** (stops indexing from stealing query CPUs)
4. **Batch search** (client-side change, reduces overhead)
5. **Read replica** (if the above doesn't reach 500)

The core issue is that at 32GB RAM with 28.8GB of raw vectors, you're thrashing disk. Quantization fixes that. Do that first and re-measure before adding nodes.
