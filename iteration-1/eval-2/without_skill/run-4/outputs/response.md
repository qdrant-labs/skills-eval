This is a well-known scaling problem. The answer is **payload-indexed tenant isolation** with a single (or few) collections, not collection-per-tenant or naive grouping.

## The core problem

- **Collection-per-tenant**: Each collection has its own HNSW graph, WAL, optimizer thread, and segment metadata. At 800+ collections, the fixed overhead per collection dominates memory.
- **Naive shared collection**: Without tenant-aware indexing, every search traverses the full HNSW graph and then post-filters. At millions of vectors this is slow.

## The solution: indexed payload filtering

Use **one collection** (or a small number of sharded collections) with a `tenant_id` payload field and a **keyword index** on it. Qdrant will build per-segment filtering structures that make tenant-scoped searches fast.

### 1. Create the collection

```python
from qdrant_client import QdrantClient
from qdrant_client.models import (
    VectorParams, Distance,
    PayloadSchemaType, KeywordIndexParams,
    PayloadIndexParams,
)

client = QdrantClient(url="http://localhost:6333")

client.create_collection(
    collection_name="saas_vectors",
    vectors_config=VectorParams(size=768, distance=Distance.COSINE),
    # important: tune optimizer for your workload
    optimizers_config={
        "indexing_threshold": 20000,  # don't build HNSW for tiny segments
    },
)
```

### 2. Create a keyword index on tenant_id

This is the critical step. Without this index, filtering is a full scan.

```python
client.create_payload_index(
    collection_name="saas_vectors",
    field_name="tenant_id",
    field_schema=PayloadSchemaType.KEYWORD,
)
```

### 3. Upsert with tenant_id payload

```python
client.upsert(
    collection_name="saas_vectors",
    points=[
        {
            "id": "abc-123",
            "vector": [0.1, 0.2, ...],
            "payload": {
                "tenant_id": "tenant_0042",
                "document_title": "quarterly report",
                # ... other fields
            },
        }
    ],
)
```

### 4. Search with tenant filter

```python
from qdrant_client.models import Filter, FieldCondition, MatchValue

results = client.query_points(
    collection_name="saas_vectors",
    query=[0.1, 0.2, ...],
    query_filter=Filter(
        must=[
            FieldCondition(
                key="tenant_id",
                match=MatchValue(value="tenant_0042"),
            )
        ]
    ),
    limit=10,
)
```

## Why this is fast (not a full graph scan)

Qdrant uses a **filterable HNSW** implementation. When you search with a keyword-indexed filter:

1. The index identifies which points belong to `tenant_0042`
2. During HNSW traversal, it skips nodes that don't match the filter
3. For small tenants (10k vectors in a collection of hundreds of millions), Qdrant may switch to a **plain/brute-force scan** of just that tenant's vectors, which is actually faster than graph traversal for small result sets

This is not post-filtering. The filter is applied **during** graph traversal.

## Config recommendations for 5000 tenants

### Optimizer tuning

```yaml
# qdrant config or collection-level
optimizers_config:
  indexing_threshold: 20000
  memmap_threshold_kb: 50000   # mmap large segments to disk
  max_optimization_threads: 2  # reduce if optimizer is thrashing CPU
```

### Quantization (cut memory 4-8x)

With 5000 tenants x 50k avg vectors = ~250M vectors, memory matters. Use scalar quantization:

```python
from qdrant_client.models import ScalarQuantization, ScalarQuantizationConfig

client.update_collection(
    collection_name="saas_vectors",
    quantization_config=ScalarQuantization(
        scalar=ScalarQuantizationConfig(
            type="int8",
            quantile=0.99,
            always_ram=True,  # keep quantized vectors in RAM for speed
        )
    ),
)
```

This keeps quantized vectors in RAM for fast search and stores full vectors on disk for rescoring.

### Search with quantization rescoring

```python
from qdrant_client.models import SearchParams, QuantizationSearchParams

results = client.query_points(
    collection_name="saas_vectors",
    query=[0.1, 0.2, ...],
    query_filter=Filter(
        must=[FieldCondition(key="tenant_id", match=MatchValue(value="tenant_0042"))]
    ),
    search_params=SearchParams(
        quantization=QuantizationSearchParams(
            rescore=True,    # rescore top candidates with full vectors
            oversampling=1.5 # fetch 1.5x candidates before rescoring
        )
    ),
    limit=10,
)
```

### When to shard across multiple nodes

If 250M+ vectors on one node is too much, use **distributed deployment** with automatic sharding. But for most cases with int8 quantization, a single node with 32-64GB RAM handles this fine.

## Summary

| Approach | Collections | Memory overhead | Search speed |
|---|---|---|---|
| Collection-per-tenant | 5000 | Massive (kills you at 800+) | Fast per tenant |
| Naive shared collection | 1 | Low | Slow (full graph scan) |
| **Payload-indexed tenant_id** | **1** | **Low** | **Fast (filtered HNSW)** |

One collection, keyword index on `tenant_id`, scalar quantization, filter on every query. This is the standard pattern for multi-tenant Qdrant at scale.
