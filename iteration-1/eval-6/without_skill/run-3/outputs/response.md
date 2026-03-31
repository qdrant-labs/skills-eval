Here's the diagnosis and specific tuning plan.

## Root cause: memory pressure

Your vectors alone consume ~30.7 GB (20M * 384 * 4 bytes). Add HNSW graph (~2.5 GB for 20M vectors) and payload indexes, and you're well over 32 GB. Qdrant is reading vectors from disk on nearly every query, which is your bottleneck.

## Fix 1: Enable scalar quantization (biggest impact)

This compresses vectors from float32 to int8, cutting vector memory from ~30 GB to ~7.5 GB. With 384 dims, precision loss is minimal.

```http
PUT /collections/{name}
{
  "vectors": {
    "size": 384,
    "distance": "Cosine"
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

For an existing collection, update it:

```http
PATCH /collections/{name}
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

## Fix 2: Reduce segment count to 2

Fewer segments = less lock contention = higher throughput.

```http
PATCH /collections/{name}
{
  "optimizers_config": {
    "default_segment_number": 2
  }
}
```

## Fix 3: Tune HNSW for throughput over precision

Lower `ef` reduces CPU per query. With 384-dim vectors and quantization rescoring, you can afford it:

```http
PATCH /collections/{name}
{
  "hnsw_config": {
    "ef_construct": 128,
    "m": 16
  }
}
```

At query time, use a lower `hnsw_ef`:

```json
{
  "params": {
    "hnsw_ef": 64
  }
}
```

## Fix 4: Reserve CPU for queries during updates

If you're ingesting data while serving queries:

```http
PATCH /collections/{name}
{
  "optimizers_config": {
    "max_optimization_threads": 2
  }
}
```

This leaves 6 of your 8 cores free for search.

## Expected impact

| Change | Effect |
|---|---|
| Scalar quantization + `always_ram` | Vectors fit in RAM. Eliminates disk reads. 3-5x QPS boost alone. |
| 2 segments | Less contention. ~20-30% throughput gain. |
| Lower `hnsw_ef` at query time | Faster per-query. ~1.5-2x if you were using high ef values. |
| Optimizer CPU budget | Prevents background work from stealing query CPU. |

With quantization alone you should clear 500 QPS. The other changes stack on top.

## If you still need more after tuning

Scale horizontally: add 1-2 replicas behind a load balancer. With the memory problem solved first, adding a second node would roughly double your throughput ceiling.
