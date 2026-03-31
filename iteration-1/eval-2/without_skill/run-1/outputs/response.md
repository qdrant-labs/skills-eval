Your current one-collection-per-tenant approach is the classic anti-pattern. At 5,000 tenants you're well past the scaling limit (collections carry significant per-collection overhead in memory, WAL files, optimizer threads, etc.). Here's what to do:

## Migrate to a single shared collection with payload-based tenant partitioning

**Architecture:** One collection (or a small number of collections), with a `tenant_id` field on every point. Queries filter by tenant.

### 1. Collection setup

```python
from qdrant_client import QdrantClient, models

client = QdrantClient(url="http://localhost:6333")

client.create_collection(
    collection_name="main",
    vectors_config=models.VectorParams(
        size=1536,  # your embedding dim
        distance=models.Distance.COSINE,
    ),
)
```

### 2. Create a tenant index with `is_tenant=true`

This is critical. It tells Qdrant to build per-tenant posting lists instead of a global HNSW graph, which massively improves filtering performance:

```python
client.create_payload_index(
    collection_name="main",
    field_name="tenant_id",
    field_schema=models.PayloadSchemaType.KEYWORD,
    is_tenant=True,  # do NOT skip this
)
```

### 3. Upsert with tenant_id on every point

```python
client.upsert(
    collection_name="main",
    points=[
        models.PointStruct(
            id="point-uuid",
            vector=[0.1, 0.2, ...],
            payload={"tenant_id": "tenant_123", "text": "..."},
        )
    ],
)
```

### 4. Query with tenant filter

```python
results = client.query_points(
    collection_name="main",
    query=[0.1, 0.2, ...],
    query_filter=models.Filter(
        must=[
            models.FieldCondition(
                key="tenant_id",
                match=models.MatchValue(value="tenant_123"),
            )
        ]
    ),
    limit=10,
)
```

### 5. Calibrate performance

For your scale (~5k tenants, 50M-500M total vectors), tune these:

- Set `payload_m` in HNSW config instead of relying on the global graph. This controls the per-segment graph quality for filtered searches:

```python
client.update_collection(
    collection_name="main",
    hnsw_config=models.HnswConfigDiff(
        payload_m=16,  # default is 0 (disabled), 16 is a good starting point
    ),
)
```

## If some tenants are much larger than others

Use **tiered multitenancy**: promote your largest tenants (say, those with 100k+ vectors) to dedicated shards via custom sharding, while keeping the long tail of small tenants on shared shards. This prevents a few heavy tenants from degrading performance for everyone else.

## What NOT to do

- **Don't skip `is_tenant=true`** on the tenant index. Without it, Qdrant does sequential scans per tenant instead of indexed lookups.
- **Don't build a global HNSW graph** for multi-tenant collections. Use `payload_m` instead.
- **Don't keep one-collection-per-tenant** unless you have a legal/compliance requirement for per-tenant encryption keys (and even then, minimize collection count).

## Migration path

Roll this out incrementally: create the new shared collection, migrate tenants in batches (writing to both old and new during transition), validate query results match, then cut over and drop the old collections.
