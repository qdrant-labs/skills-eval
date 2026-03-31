You're hitting the expected wall. **One collection per tenant does not scale past a few hundred collections.** At 5,000 tenants, you need to migrate to a shared collection with payload-based tenant partitioning.

## Recommended architecture: single shared collection with tenant filtering

**1. Create one collection, add a `tenant_id` payload field to every vector:**

```python
from qdrant_client import QdrantClient
from qdrant_client.models import (
    VectorParams, Distance, PayloadSchemaType,
    KeywordIndexParams, PayloadIndexParams
)

client = QdrantClient(url="http://localhost:6333")

client.create_collection(
    collection_name="main",
    vectors_config=VectorParams(size=1536, distance=Distance.COSINE),
)

# CRITICAL: set is_tenant=true on the tenant index
client.create_payload_index(
    collection_name="main",
    field_name="tenant_id",
    field_schema=PayloadIndexParams(
        type=PayloadSchemaType.KEYWORD,
        is_tenant=True,  # <-- do NOT skip this
    ),
)
```

**2. Upsert with tenant_id on every point:**

```python
client.upsert(
    collection_name="main",
    points=[
        {"id": 1, "vector": [...], "payload": {"tenant_id": "tenant_123", "text": "..."}},
    ],
)
```

**3. Always filter by tenant_id on search:**

```python
from qdrant_client.models import Filter, FieldCondition, MatchValue

client.query_points(
    collection_name="main",
    query=[0.1, 0.2, ...],
    query_filter=Filter(
        must=[FieldCondition(key="tenant_id", match=MatchValue(value="tenant_123"))]
    ),
    limit=10,
)
```

## Why this works at your scale

- **5,000 tenants with 10k-100k vectors each** = ~250M-500M total vectors in one collection. Payload partitioning handles this well.
- `is_tenant=true` organizes data on disk by tenant, so queries only read that tenant's segment. Without it, reads scatter across the entire collection.
- Don't build a global HNSW index across all tenants. Set `payload_m` in HNSW config instead, which builds per-tenant subgraphs:

```json
{
  "hnsw_config": {
    "payload_m": 16,
    "m": 0
  }
}
```

## If you grow past this

- **100k+ tenants**: Switch to [custom sharding](https://qdrant.tech/documentation/operations/distributed_deployment/#user-defined-sharding) where you assign tenants to specific shards by hash. This localizes queries to specific nodes instead of broadcasting to all.
- **Uneven tenant sizes** (e.g., one tenant has 10M vectors, most have 10k): Use [tiered multitenancy](https://qdrant.tech/documentation/manage-data/multitenancy/#tiered-multitenancy) to promote large tenants to dedicated shards while keeping small ones shared.

## Migration path

You'll need to read vectors from each per-tenant collection and upsert them into the shared collection with the `tenant_id` payload attached. Do this tenant-by-tenant, then delete the old collections once verified. No downtime required if you run both architectures in parallel during migration.
