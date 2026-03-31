## Stop creating one collection per tenant. Use a shared collection with payload-based tenancy.

Collection-per-tenant doesn't scale past a few hundred tenants. At 5,000 tenants you're well past that limit. Here's the migration path:

### Architecture: Shared Collection + Tenant Payload Index

Put all tenants in **one collection** (or a small number of collections). Partition by a `tenant_id` payload field with a dedicated index:

```python
client.create_collection(
    collection_name="main",
    vectors_config=models.VectorParams(size=768, distance=models.Distance.COSINE),
)

# Critical: mark as tenant index for sequential read optimization
client.create_payload_index(
    collection_name="main",
    field_name="tenant_id",
    field_schema=models.PayloadSchemaType.KEYWORD,
    is_tenant=True,  # <-- this is the key setting
)
```

The `is_tenant=True` flag tells Qdrant to co-locate each tenant's data on disk for sequential reads, which is critical for performance.

### Querying with tenant isolation

```python
client.query_points(
    collection_name="main",
    query=[0.1, 0.2, ...],
    query_filter=models.Filter(
        must=[models.FieldCondition(
            key="tenant_id",
            match=models.MatchValue(value="tenant_abc"),
        )]
    ),
)
```

### Scaling plan for your size

With 5,000 tenants at 10k-100k vectors each, you're looking at roughly **50M-500M total vectors**. Recommendations by stage:

| Stage | Total vectors | Setup |
|---|---|---|
| Current (5K tenants) | ~250M | 3 nodes, 6 shards, `replication_factor: 2`, default tenant partitioning |
| Growth (50K+ tenants) | 1B+ | Custom sharding with tenant ID hash to avoid broadcast queries |
| Uneven tenants | Mixed | Tiered: large tenants get dedicated shards, small tenants share |

### Indexing optimization for multi-tenant

Since each tenant's data is small (10k-100k vectors), a global HNSW index is wasteful. Use `payload_m` to build per-tenant sub-indexes:

```yaml
# Collection config
hnsw_config:
  payload_m: 16    # builds filterable HNSW subgraph per tenant
  m: 0             # skip global HNSW (no unfiltered queries needed)
```

**Important**: create the payload index with `is_tenant=True` *before* HNSW builds, so the filterable vector index gets built correctly.

### Memory optimization

With many small tenants, most are idle at any given time. Store vectors and HNSW on disk since only active tenants need to be in RAM:

```yaml
vectors:
  on_disk: true

hnsw_config:
  on_disk: true
```

Qdrant will page in only the active tenants' data. This keeps memory usage proportional to concurrent tenants, not total tenants.

### Cluster config summary

```yaml
# Minimum production setup
nodes: 3
shards: 6
replication_factor: 2

# Collection
vectors:
  size: 768          # your model dimension
  distance: cosine
  on_disk: true

hnsw_config:
  payload_m: 16
  m: 0
  on_disk: true

# Payload index
tenant_id:
  type: keyword
  is_tenant: true
```

### When to use collection-per-tenant

Only if you have a legal/compliance requirement for per-tenant encryption keys or strict data isolation. For 99% of SaaS use cases, payload-based tenancy with `is_tenant=true` is the right call.
