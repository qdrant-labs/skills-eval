## The Fix: Single Collection with Payload-Based Tenant Partitioning

Your experience matches exactly what the docs warn about: collection-per-tenant doesn't scale past a few hundred. Each collection carries its own HNSW graph, WAL, optimizer queue, and metadata overhead, which is why memory exploded at 800.

Your shared-collection attempt failed because you built a global HNSW graph. That's the second trap. Here's the correct approach:

### 1. Single collection, tenant key as indexed payload

Create one collection. Add a `tenant_id` field to every point and mark it as a tenant index:

```json
PUT /collections/{collection_name}/index
{
  "field_name": "tenant_id",
  "field_schema": {
    "type": "keyword",
    "is_tenant": true
  }
}
```

The `is_tenant: true` flag is critical. Without it, Qdrant does sequential scans within the tenant partition, which is what made your shared collection slow.

### 2. Use `payload_m` instead of global HNSW

This is what fixes the "search got really slow" problem. When `is_tenant` is set, Qdrant builds per-tenant HNSW subgraphs using the `payload_m` parameter instead of one giant global graph. Configure it at collection creation:

```json
PUT /collections/{collection_name}
{
  "vectors": { "size": 768, "distance": "Cosine" },
  "hnsw_config": {
    "payload_m": 16,
    "m": 0
  }
}
```

Setting `m: 0` disables the global graph entirely (saves memory). `payload_m: 16` builds per-tenant graphs. Each tenant's searches only traverse their own subgraph.

### 3. At 5000 tenants, payload partitioning is the right tier

Per the scaling guidance:
- ~10k tenants: payload filtering with `is_tenant` (you're here)
- ~100k+ tenants: add [custom sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding) to localize tenants to specific nodes
- Unevenly sized tenants: [tiered multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=tiered-multitenancy) to promote large tenants to dedicated shards

### 4. If some tenants have 100k vectors while others have 10k

That 10x size variance means your large tenants will benefit from dedicated shards. Use tiered multitenancy: keep the ~4500 small tenants on shared shards with payload filtering, and promote the ~500 largest tenants to dedicated shards via custom shard keys.

### Migration path

1. Create the new single collection with `payload_m` and `is_tenant` config
2. Migrate tenants in batches (upsert points with `tenant_id` payload)
3. Verify search quality per tenant
4. Drop old per-tenant collections one by one

### Docs

- [Multitenancy overview](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/)
- [Partition by payload](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=partition-by-payload)
- [Calibrate performance](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=calibrate-performance)
- [Tiered multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=tiered-multitenancy)
- [Custom sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding)
