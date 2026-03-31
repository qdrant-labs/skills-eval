## One collection per tenant doesn't scale. Switch to payload partitioning.

You're hitting the known ceiling: Qdrant degrades after ~1,000 collections due to per-collection overhead (HNSW indexes, WAL files, segment management). With 5,000 tenants, this approach is unsustainable.

### Recommended architecture: single shared collection with tenant payload filtering

**1. Store all tenants in one collection with a `tenant_id` payload field:**

```python
client.upsert(
    collection_name="main",
    points=[
        PointStruct(
            id=1,
            vector=[0.1, 0.2, ...],
            payload={"tenant_id": "tenant_42", "text": "..."}
        )
    ]
)
```

**2. Create a payload index on `tenant_id` with `is_tenant=true`:**

```python
client.create_payload_index(
    collection_name="main",
    field_name="tenant_id",
    field_schema=PayloadSchemaType.KEYWORD,
    is_tenant=True,  # CRITICAL - do not skip this
)
```

The `is_tenant=true` flag tells Qdrant to optimize sequential reads for this field, building per-tenant HNSW subgraphs instead of one global graph. Without it, every query scans across all tenants' vector index links, destroying performance.

**3. Query with tenant filter:**

```python
client.query_points(
    collection_name="main",
    query=[0.1, 0.2, ...],
    query_filter=Filter(
        must=[FieldCondition(key="tenant_id", match=MatchValue(value="tenant_42"))]
    ),
    limit=10,
)
```

### Collection config recommendations

```python
client.create_collection(
    collection_name="main",
    vectors_config=VectorParams(
        size=768,  # your embedding dim
        distance=Distance.COSINE,
        on_disk=True,  # most tenants are cold at any given time
    ),
    hnsw_config=HnswConfigDiff(
        payload_m=16,  # builds per-tenant HNSW links, not global
        m=0,           # disable global HNSW graph
    ),
    optimizers_config=OptimizersConfigDiff(
        indexing_threshold=20000,  # matches your avg tenant size
    ),
)
```

**Key settings explained:**
- `on_disk=True`: With 5k tenants, only a fraction are active at once. Mmap keeps hot tenants in RAM via OS page cache while cold ones stay on disk.
- `payload_m=16, m=0`: Builds HNSW connections only within each tenant's data, not across the whole collection. This is the single biggest performance win.
- Create the `tenant_id` index **before** inserting data so the HNSW graph builds correctly from the start.

### Total data size estimate

5,000 tenants x ~50k avg vectors = ~250M vectors. At 768 dims, that's roughly 750 GB of vector data. For this scale:

- **3 nodes minimum**, `replication_factor: 2` for fault tolerance
- **3-6 shards** to distribute load across nodes
- If specific tenants are much larger than others, consider promoting them to dedicated shards via custom shard keys

### When you'd need custom sharding instead

If you grow past ~50k tenants or need strict data locality per tenant (e.g., regional compliance), use custom shard keys to route tenants to specific shards. But at 5k tenants with 10k-100k vectors each, payload partitioning with `is_tenant=true` is the right call.
