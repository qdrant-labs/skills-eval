## Stop creating one collection per tenant

You've hit the exact scaling wall the docs warn about. One collection per tenant doesn't scale past a few hundred, wastes resources (each collection maintains its own HNSW graph, WAL, optimizer threads), and you're already feeling the pain at 5000.

## Recommended architecture: single shared collection with payload partitioning

Migrate all tenants into **one collection** (or a small number of collections) and use a `tenant_id` payload field to partition data.

### Setup

1. **Create a single collection** with your vector config as normal.

2. **Add a tenant index with `is_tenant: true`**:
```json
PUT /collections/{collection}/index
{
  "field_name": "tenant_id",
  "field_schema": {
    "type": "keyword",
    "is_tenant": true
  }
}
```
This is critical. Without `is_tenant: true`, queries do sequential scans across all tenant data instead of jumping directly to the right partition.

3. **Every upsert includes the tenant_id**:
```json
{
  "id": 1,
  "vector": [0.1, 0.2, ...],
  "payload": {
    "tenant_id": "customer_abc"
  }
}
```

4. **Every query filters by tenant_id**:
```json
POST /collections/{collection}/points/query
{
  "query": [0.1, 0.2, ...],
  "filter": {
    "must": [{ "key": "tenant_id", "match": { "value": "customer_abc" } }]
  }
}
```

### Why this works at your scale

With ~5000 tenants and 10k-100k vectors each, you're looking at 50M-500M total vectors. That fits comfortably in a single collection (potentially across a few nodes). The `is_tenant` index ensures each query only touches that tenant's data, so performance stays constant regardless of total collection size.

### Performance calibration

For tenants with ~10k-100k vectors, tune HNSW for filtered search:
- Set `payload_m` in the HNSW config instead of relying on the global graph. This builds per-tenant graph connections that are much more efficient for filtered queries.
- Read: [Calibrate performance](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=calibrate-performance)

### If you later grow past ~100k tenants

At that point, switch to [custom sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding) to assign tenants to specific shards by tenant ID hash. This localizes tenant requests to specific nodes instead of broadcasting to all nodes.

### If some tenants grow much larger than others

Use [tiered multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=tiered-multitenancy) to promote large tenants to dedicated shards while small tenants stay on shared infrastructure.

## Migration plan

1. Create the new shared collection with the tenant index
2. Migrate tenants in batches (upsert with `tenant_id` payload)
3. Validate search quality per tenant after migration
4. Delete old per-tenant collections once verified

Full multitenancy guide: [Multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/)
