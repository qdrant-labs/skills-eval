You're hitting the exact problem the skill warns about: **one collection per tenant doesn't scale past a few hundred**. At 5,000 tenants, you're well past that limit and wasting resources on per-collection overhead.

## The fix: single shared collection with payload partitioning

Consolidate all tenants into one (or a few) collections. Tag every point with a tenant ID and use payload filtering to isolate queries.

### 1. Create the collection with a tenant index

```python
from qdrant_client import QdrantClient, models

client = QdrantClient(url="http://localhost:6333")

client.create_collection(
    collection_name="my_saas",
    vectors_config=models.VectorParams(size=768, distance=models.Distance.COSINE),
)

# Critical: mark the tenant field as a tenant key
client.create_payload_index(
    collection_name="my_saas",
    field_name="tenant_id",
    field_schema=models.KeywordIndexParams(
        type=models.KeywordIndexType.KEYWORD,
        is_tenant=True,  # DO NOT skip this - enables per-tenant optimizations
    ),
)
```

Setting `is_tenant=True` tells Qdrant to optimize sequential reads per tenant rather than building one global HNSW graph. This is critical for performance.

### 2. Upsert with tenant ID on every point

```python
client.upsert(
    collection_name="my_saas",
    points=[
        models.PointStruct(
            id=1,
            vector=[0.1, 0.2, ...],
            payload={"tenant_id": "tenant_abc", "text": "..."},
        )
    ],
)
```

### 3. Query with tenant filter

```python
results = client.query_points(
    collection_name="my_saas",
    query=[0.1, 0.2, ...],
    query_filter=models.Filter(
        must=[models.FieldCondition(key="tenant_id", match=models.MatchValue(value="tenant_abc"))]
    ),
    limit=10,
)
```

## Why this works at your scale

With ~5,000 tenants at 10k-100k vectors each, you're looking at 50M-500M total vectors. That fits comfortably in a single collection (potentially across multiple shards on a cluster).

- **~10k tenants**: payload partitioning with `is_tenant=true` is the recommended default
- **~100k+ tenants**: you'd graduate to [custom sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding) to localize tenant data to specific nodes. You're not there yet.

## If some tenants are much larger than others

If a few tenants have millions of vectors while most have 10k, look into [tiered multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=tiered-multitenancy). This promotes large tenants to dedicated shards while small tenants share infrastructure.

## Migration path

1. Create the new shared collection with the tenant index
2. Migrate data from existing per-tenant collections into the shared collection (batch upserts with `tenant_id` in payload)
3. Update your query layer to add the tenant filter
4. Drop the old per-tenant collections once verified

## What to avoid

- Don't build a global HNSW for multi-tenant collections (use `payload_m` instead for the tenant-aware graph)
- Don't skip `is_tenant=true` on the index (kills performance for per-tenant queries)
- Don't keep the collection-per-tenant architecture (you're already feeling why)

Full docs: [Multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/) and [Calibrate performance](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=calibrate-performance).
