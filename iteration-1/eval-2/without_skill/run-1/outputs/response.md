# Multi-tenant architecture in Qdrant: use payload-based tenancy with tenant indexing

Your two attempts hit the two classic anti-patterns:

1. **Collection-per-tenant**: each collection carries fixed overhead (HNSW graph, WAL, segment metadata, optimizer thread). At 5000 tenants this is unsustainable.
2. **Shared collection without tenant-aware indexing**: HNSW builds one global graph, so filtered searches degrade because most traversed nodes get rejected by the filter.

## The correct approach: single collection + indexed tenant payload

Put all tenants in one collection. Add a `tenant_id` payload field. Create a **keyword index** on it. Then use the `tenant_id` as a query filter. Qdrant will use the payload index to restrict HNSW traversal to only that tenant's vectors.

### 1. Create the collection

```python
from qdrant_client import QdrantClient
from qdrant_client.models import (
    VectorParams, Distance, PayloadSchemaType,
    TokenizerType, KeywordIndexParams, PayloadIndexParams
)

client = QdrantClient(url="http://localhost:6333")

client.create_collection(
    collection_name="saas_vectors",
    vectors_config=VectorParams(
        size=1536,  # your embedding dim
        distance=Distance.COSINE,
    ),
    # critical: raise this for 5000 tenants
    optimizers_config={"indexing_threshold": 20000},
)
```

### 2. Create a keyword index on tenant_id

```python
client.create_payload_index(
    collection_name="saas_vectors",
    field_name="tenant_id",
    field_schema=PayloadSchemaType.KEYWORD,
)
```

This is what makes filtered search fast. Without it, Qdrant does a post-filter on the global HNSW graph. With it, Qdrant pre-filters using the index.

### 3. Upsert with tenant_id on every point

```python
client.upsert(
    collection_name="saas_vectors",
    points=[
        {
            "id": "point-uuid",
            "vector": [0.1, 0.2, ...],
            "payload": {
                "tenant_id": "tenant_0042",
                "title": "some document",
            }
        }
    ]
)
```

### 4. Search scoped to a tenant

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

### 5. Set `indexing_threshold` correctly

The default `indexing_threshold` is 20,000 points. Below that, Qdrant uses brute-force (plain segment) instead of HNSW. For your workload:

- Total vectors: 5000 tenants x ~50k avg = ~250M vectors
- You want HNSW active, so keep `indexing_threshold` well below your segment sizes
- 20,000 is fine for your scale. If you shard and segments get smaller, lower it.

```yaml
# qdrant config or via API
optimizers_config:
  indexing_threshold: 20000
```

## Why this works and collection-per-tenant doesn't

| Factor | Collection-per-tenant | Payload-indexed tenancy |
|---|---|---|
| Memory overhead | ~50-100MB per collection (metadata, HNSW, WAL) | One set of overhead total |
| Optimizer threads | One per collection, constant churn | One optimizer, batched |
| Filtered search speed | N/A (no filter needed) | Fast with keyword index (pre-filter) |
| At 5000 tenants | 250-500GB just in overhead | Marginal per-tenant cost |

## Additional config for your scale

**HNSW tuning** for 250M+ vectors:

```yaml
hnsw_config:
  m: 16              # default, good balance
  ef_construct: 100  # default, raise to 200 if recall matters more than ingest speed
  on_disk: true      # critical at 250M vectors, keeps HNSW graph on disk
```

**Quantization** to reduce memory:

```python
from qdrant_client.models import ScalarQuantization, ScalarQuantizationConfig, ScalarType

client.update_collection(
    collection_name="saas_vectors",
    quantization_config=ScalarQuantization(
        scalar=ScalarQuantizationConfig(
            type=ScalarType.INT8,
            quantile=0.99,
            always_ram=True,  # keep quantized vectors in RAM for speed
        )
    ),
)
```

This cuts memory per vector by ~4x (float32 to int8) while keeping the full vectors on disk for rescoring.

**Sharding** if one node isn't enough:

```python
client.create_collection(
    collection_name="saas_vectors",
    vectors_config=VectorParams(size=1536, distance=Distance.COSINE),
    shard_number=4,  # spread across nodes
)
```

## Tenant isolation for deletion/updates

To delete all data for a tenant (e.g., account cancellation):

```python
client.delete(
    collection_name="saas_vectors",
    points_selector=Filter(
        must=[
            FieldCondition(
                key="tenant_id",
                match=MatchValue(value="tenant_0042"),
            )
        ]
    ),
)
```

## Summary

- One collection, all tenants
- `tenant_id` keyword payload index (this is the critical piece)
- Filter every query by `tenant_id`
- `on_disk: true` for HNSW at your scale
- Scalar quantization with `always_ram: true` for memory efficiency
- This pattern is explicitly what Qdrant recommends for multi-tenant SaaS
