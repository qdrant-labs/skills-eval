## The Fix: Single Collection with Payload Partitioning

Your instinct to consolidate was right, but the slow search happened because you're missing the tenant-aware indexing config. Here's the proper approach:

### 1. One shared collection, tenant key on every point

```json
PUT /collections/my_saas
{
  "vectors": { "size": 768, "distance": "Cosine" },
  "optimizers_config": { "indexing_threshold": 20000 }
}
```

Every point gets a `tenant_id` field. Every query filters on it.

### 2. Create a tenant-aware payload index

This is the critical step you're missing. Without `is_tenant: true`, Qdrant builds one global HNSW graph and sequential scans kill performance:

```json
PUT /collections/my_saas/index
{
  "field_name": "tenant_id",
  "field_schema": {
    "type": "keyword",
    "is_tenant": true
  }
}
```

Setting `is_tenant: true` tells Qdrant to build per-tenant HNSW subgraphs instead of one global graph. This is why your grouped collections were slow: the global HNSW graph mixes all tenants together, so filtering after traversal wastes work.

### 3. Tune HNSW for multi-tenant access

Use `payload_m` instead of the default `m` to control the per-tenant graph connectivity:

```json
PUT /collections/my_saas
{
  "hnsw_config": {
    "payload_m": 16,
    "m": 0
  }
}
```

Setting `m: 0` disables the global HNSW graph entirely (you don't need it since every query is scoped to a tenant). `payload_m: 16` controls the per-tenant graph quality. This alone should fix your search speed.

Docs: [Calibrate performance](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=calibrate-performance)

### 4. Query with tenant filter

```json
POST /collections/my_saas/points/query
{
  "query": [0.1, 0.2, ...],
  "filter": {
    "must": [{ "key": "tenant_id", "match": { "value": "tenant_abc" } }]
  },
  "limit": 10
}
```

### Why this fixes both problems

| Problem | Root cause | Fix |
|---|---|---|
| 90%+ memory at 800 collections | Each collection has its own HNSW graph, WAL, optimizer state | One collection eliminates ~800x overhead |
| Slow search after grouping | Global HNSW graph, post-hoc filtering | `is_tenant: true` + `payload_m` builds per-tenant subgraphs, search only traverses the tenant's graph |
| Optimizer constantly running | 800 collections each triggering independent optimize cycles | One collection, one optimizer |

### At 5,000 tenants, payload partitioning is the right tier

Your tenant count (5k) falls squarely in the "use payload filtering" range. You don't need custom sharding until ~100k+ tenants. At that scale you'd use [custom sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding) to pin tenant groups to specific nodes.

### If some tenants are much larger than others

If a few tenants have 100k vectors while most have 10k, consider [tiered multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=tiered-multitenancy) to promote large tenants to dedicated shards while small tenants stay on shared shards.

### Migration path

1. Create the new single collection with the config above
2. Migrate tenant data in batches (upsert with `tenant_id` payload)
3. Verify search quality per tenant
4. Drop the old per-tenant collections

Full multitenancy guide: [Multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/)
