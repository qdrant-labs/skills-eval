## Stop creating one collection per tenant

You've hit the exact scaling wall the docs warn about. One collection per tenant doesn't scale past a few hundred, wastes resources (each collection has its own HNSW graph, WAL, optimizer threads), and you're already feeling it at 5000.

## Recommended architecture: single shared collection with payload partitioning

Migrate all tenants into **one collection** (or a small number of collections) and use a `tenant_id` payload field to isolate data.

### Step 1: Create the collection with a tenant index

```python
from qdrant_client import QdrantClient, models

client = QdrantClient(url="http://localhost:6333")

client.create_collection(
    collection_name="saas_vectors",
    vectors_config=models.VectorParams(size=768, distance=models.Distance.COSINE),
)

# CRITICAL: mark as tenant index
client.create_payload_index(
    collection_name="saas_vectors",
    field_name="tenant_id",
    field_schema=models.KeywordIndexParams(
        type=models.KeywordIndexType.KEYWORD,
        is_tenant=True,  # do NOT skip this
    ),
)
```

Setting `is_tenant=True` tells Qdrant to optimize the index for tenant-style access patterns (sequential reads within a tenant rather than random access across the whole collection).

### Step 2: Query with tenant filter

```python
client.query_points(
    collection_name="saas_vectors",
    query=[0.1, 0.2, ...],
    query_filter=models.Filter(
        must=[models.FieldCondition(
            key="tenant_id",
            match=models.MatchValue(value="tenant_123"),
        )]
    ),
    limit=10,
)
```

### Step 3: Calibrate performance

At ~5000 tenants with 10k-100k vectors each (50M-500M total vectors), you're in the range where default payload partitioning works well. Key tuning:

- Use `payload_m` in HNSW config instead of building a global graph. This builds per-partition subgraphs which are much more efficient for tenant-filtered queries.
- Set appropriate `indexing_threshold` based on your total vector count.

Read the full guidance: [Calibrate performance](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=calibrate-performance)

### If you grow past ~10k tenants

At that scale, add [custom sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding) to pin tenants to specific shards by tenant ID hash. This localizes queries to specific nodes instead of broadcasting to the whole cluster.

### If some tenants grow much larger than others

Use [tiered multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=tiered-multitenancy) to promote large tenants to dedicated shards while small tenants share infrastructure.

### Migration path

1. Create the new shared collection with the tenant index
2. Migrate tenants in batches (read from old collection, upsert into shared collection with `tenant_id` payload)
3. Validate query results match between old and new
4. Switch traffic per-tenant or all at once
5. Delete old per-tenant collections

Full multitenancy docs: [Multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/)
