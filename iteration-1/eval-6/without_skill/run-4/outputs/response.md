Several things are working against you here. Let me break down the issues and fixes.

## Why your changes made it worse

**Increasing `hnsw_ef` hurts QPS.** This parameter controls search precision, not speed. Higher `ef` means more candidates evaluated per query, which directly increases latency and kills throughput. If you raised it from the default (128) to something like 256+, that alone could halve your QPS.

**16 segments is too many.** Each query must search every segment independently, then merge results. More segments = more overhead. With 20M vectors you want fewer, larger segments so the HNSW graph is better connected and each search is more efficient.

## Concrete fixes to get to 500 QPS

### 1. Reduce `hnsw_ef` for search (biggest win)

Don't confuse `ef_construct` (build-time, keep high) with `ef` (search-time). Lower search `ef` to the minimum that meets your precision needs:

```http
POST /collections/{name}/points/query
{
  "query": [0.1, 0.2, ...],
  "params": {
    "hnsw_ef": 64
  },
  "limit": 10
}
```

Start at 64, test precision. Many workloads are fine at 48. This alone could 2-3x your QPS.

### 2. Reduce segment count

Let Qdrant manage segments automatically, or set a low count:

```json
"optimizers_config": {
  "default_segment_number": 2
}
```

With 8 cores and 20M vectors, 2-4 segments is the sweet spot. This lets the optimizer build large, well-connected HNSW graphs.

### 3. Enable on-disk vectors, keep index in RAM

Your dataset: 20M vectors x 384 dims x 4 bytes = ~29 GB. That barely fits in 32 GB RAM alongside the HNSW index. You're likely swapping.

```json
"vectors": {
  "size": 384,
  "distance": "Cosine",
  "on_disk": true
}
```

The HNSW graph itself is much smaller (~2-3 GB) and stays in RAM. The OS page cache will handle hot vectors. This eliminates memory pressure.

### 4. Use quantization (biggest throughput multiplier)

Scalar quantization cuts memory per vector by 4x and speeds up distance computation:

```json
"quantization_config": {
  "scalar": {
    "type": "int8",
    "quantile": 0.99,
    "always_ram": true
  }
}
```

With `always_ram: true`, quantized vectors (~1.8 GB) stay in memory for fast initial scoring, and full vectors on disk are used only for rescoring the top candidates. This is the standard pattern for your memory/data ratio.

### 5. Tune HNSW build params (rebuild required)

```json
"hnsw_config": {
  "m": 16,
  "ef_construct": 128,
  "on_disk": false
}
```

`m: 16` is good for 384-dim vectors. Keep the HNSW graph in RAM (`on_disk: false`), put the vectors on disk.

### 6. Enable prefetch and I/O tuning

```json
"optimizers_config": {
  "default_segment_number": 2,
  "memmap_threshold_kb": 20000
}
```

## Expected impact

| Change | Estimated QPS gain |
|---|---|
| Lower `hnsw_ef` 128→64 | 150 → 250-300 |
| Reduce segments 16→2 | +30-50% |
| Scalar quantization + on-disk vectors | +2-3x |
| Combined | 500+ QPS realistic |

## TL;DR

You optimized in the wrong direction. `hnsw_ef` and segment count are precision/overhead knobs, not speed knobs. The real bottleneck is memory pressure (29 GB data in 32 GB RAM). Fix that with on-disk vectors + scalar quantization with `always_ram`, drop segments to 2, and lower search `ef`. You should comfortably hit 500 QPS on that hardware.
