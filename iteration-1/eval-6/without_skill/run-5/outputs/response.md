Here's what's going on and how to fix it:

## The core problem

20M vectors × 384 dims × 4 bytes = **~29 GB** just for raw vectors. With 32 GB RAM, you're almost certainly hitting disk reads on every search. That's your bottleneck.

## Tuning plan (in priority order)

### 1. Enable quantization (biggest win)

Scalar quantization cuts memory 4x. 29 GB becomes ~7.5 GB, fitting entirely in RAM.

```http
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

With 384 dims, scalar quantization typically loses < 1% accuracy. If you can tolerate slightly more loss, binary quantization is even more aggressive (32x compression) but at 384 dims you'd want to use oversampling and rescore:

```json
"quantization_config": {
  "binary": {
    "always_ram": true
  }
}
```

Search with:
```json
{
  "params": {
    "quantization": {
      "rescore": true,
      "oversampling": 2.0
    }
  }
}
```

**Start with scalar quantization.** It's the safe bet.

### 2. Increase HNSW `ef` carefully, but don't overdo it

Check your current `ef` at search time. Lower `ef` = faster search but lower recall. For 500 QPS you probably want:

```json
"params": {
  "hnsw_ef": 64
}
```

If you're currently using the default (128), dropping to 64 with quantization rescoring will be faster with comparable recall.

### 3. Set `on_disk_payload: true`

Keep payloads off RAM since you need that space for vectors and HNSW graph:

```http
PUT /collections/{name}
{
  "on_disk_payload": true
}
```

### 4. Tune `m` for your HNSW graph

With 20M vectors, the HNSW graph itself eats memory. Default `m=16` means the graph uses roughly `20M × 16 × 2 × 4 bytes ≈ 2.4 GB`. If you're tight on RAM after quantization, you can drop to `m=12`, but this requires a full reindex.

### 5. Use `mmap` for vectors on disk + quantized in RAM

```json
"optimizers_config": {
  "memmap_threshold": 10000
},
"quantization_config": {
  "scalar": {
    "type": "int8",
    "always_ram": true
  }
}
```

This stores full vectors on disk (used only for rescoring) while keeping quantized vectors in RAM for the main search.

### 6. Check your `grpc` vs `rest` transport

If you're using REST, switch to gRPC. At 500 QPS the serialization overhead matters. Typical improvement: 20-40% throughput gain.

### 7. If still not enough: add a second node

With quantization + the above tuning, 8 cores should handle 500 QPS at 384 dims. But if you're still short, horizontal scaling with 2 shards across 2 nodes will roughly double throughput since search parallelizes across shards.

## Expected impact

| Change | Expected QPS gain |
|---|---|
| Scalar quantization (data fits in RAM) | 150 → 350-400 |
| Lower `ef` to 64 with rescore | +50-100 |
| gRPC transport | +20-40% |
| `on_disk_payload` | frees ~GB of RAM headroom |

Quantization alone should get you close to your target. The combination should comfortably clear 500 QPS on your current hardware.
