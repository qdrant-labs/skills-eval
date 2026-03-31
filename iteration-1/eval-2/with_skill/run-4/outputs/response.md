## The Fix: Single Collection with Payload-Based Tenant Partitioning

Your instinct to consolidate was right, but the execution needs two key changes. Here's the proper architecture:

### 1. Single shared collection, tenant key on every point

```json
PUT /collections/saas_vectors
{
  "vectors": { "size": 768, "distance": "Cosine" },
  "shard_number": 6
}
```

Every point gets a `tenant_id` field:

```json
{ "id": 1, "vector": [...], "payload": { "tenant_id": "acme_corp", "data": "..." } }
```

### 2. Create a tenant index with `is_tenant: true`

This is the critical piece you're missing. Without it, Qdrant builds one global HNSW graph and scans it linearly for your filter, which is why search got slow in your grouped approach.

```json
PUT /collections/saas_vectors/index
{
  "field_name": "tenant_id",
  "field_schema": {
    "type": "keyword",
    "is_tenant": true
  }
}
```

`is_tenant: true` tells Qdrant to build **per-tenant HNSW segments** instead of one global graph. Each tenant's vectors get their own navigable small world, so a filtered search for `tenant_id = "acme_corp"` only traverses that tenant's graph. This solves both problems: no per-collection overhead, and no slow global graph scanning.

Docs: [Partition by payload](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=partition-by-payload) and [Calibrate performance](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=calibrate-performance)

### 3. Query with the tenant filter

```json
POST /collections/saas_vectors/points/query
{
  "query": [0.1, 0.2, ...],
  "filter": {
    "must": [{ "key": "tenant_id", "match": { "value": "acme_corp" } }]
  },
  "limit": 10
}
```

### 4. For your 5,000 tenants, the default strategy is correct

At ~5k tenants, payload partitioning handles this well without custom sharding. Custom sharding (pinning tenants to specific shards/nodes) becomes relevant around 100k+ tenants where you need to avoid broadcasting queries to all nodes.

### 5. If some tenants are much larger than others

If a few tenants have 100k vectors while most have 10k, consider [tiered multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=tiered-multitenancy): promote large tenants to dedicated shards while small tenants share shards. This prevents large tenants from dominating segment merges and optimizer cycles.

### Migration path

1. Create the new single collection with the tenant index (`is_tenant: true`)
2. Migrate tenants in batches (upsert from old collections into the shared one)
3. Validate search quality per tenant after migration
4. Delete old per-tenant collections once confirmed

### What this fixes

| Problem | Cause | Solution |
|---|---|---|
| 90%+ memory on overhead | 800 collections each with their own HNSW, WAL, segments | Single collection, one set of structures |
| Optimizer constantly running | 800 independent optimizers competing for CPU | One optimizer, fewer segments to manage |
| Slow search after grouping | Global HNSW graph, linear filter scan | `is_tenant: true` builds per-tenant HNSW |

The key takeaway: **never skip `is_tenant: true`** on the tenant index. That single flag is the difference between "global graph with slow filtering" and "per-tenant graphs with fast isolated search."
