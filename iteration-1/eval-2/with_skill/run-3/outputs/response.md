You're hitting the exact scaling wall the one-collection-per-tenant pattern is known for. It doesn't scale past a few hundred collections and wastes resources. Here's the migration path:

## Recommended Architecture: Single Shared Collection with Payload Partitioning

With ~5000 tenants, you fall into the "around 10k tenants" tier. Use one collection (or a small number) with a `tenant_id` payload field for filtering.

### How to set it up

1. **Create a single collection** with all vectors from all tenants
2. **Add a `tenant_id` payload** to every point
3. **Create a tenant index with `is_tenant: true`**:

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

The `is_tenant: true` flag is critical. It optimizes sequential reads so queries scoped to a single tenant stay fast. Without it, performance degrades significantly.

4. **Query with a filter** on every request:

```json
{
  "vector": [0.1, 0.2, ...],
  "filter": {
    "must": [{ "key": "tenant_id", "match": { "value": "tenant_abc" } }]
  }
}
```

### HNSW tuning for multi-tenant

Don't rely on the global HNSW graph. Set `payload_m` on the HNSW config to build per-tenant subgraphs, which are far more efficient for filtered searches:

```json
PUT /collections/{collection}
{
  "hnsw_config": {
    "payload_m": 16
  }
}
```

### If you later grow past ~10k tenants

At that point, add [custom sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding) to localize tenant data to specific nodes. This avoids broadcasting every query to all peers in the cluster.

### If some tenants are much larger than others

Use [tiered multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=tiered-multitenancy) to promote large tenants to dedicated shards while small tenants share common shards.

## Migration plan

1. Create the new shared collection with proper config
2. Migrate tenant data in batches, adding the `tenant_id` payload
3. Create the keyword index with `is_tenant: true`
4. Switch reads to the new collection
5. Drop old per-tenant collections

Docs for the full pattern: [Multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/) covers partition-by-payload setup and [performance calibration](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=calibrate-performance).
