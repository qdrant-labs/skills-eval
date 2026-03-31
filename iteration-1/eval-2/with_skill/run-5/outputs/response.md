## The Fix: Single Collection + Payload Partitioning

Your instinct to consolidate was right, but the implementation was wrong. Here's the proper approach:

### 1. One shared collection, tenant key as payload index

Put all 5000 tenants in a single collection. Add a `tenant_id` payload field and create a **tenant index** on it:

```http
PUT /collections/{collection}/index
{
  "field_name": "tenant_id",
  "field_schema": {
    "type": "keyword",
    "is_tenant": true
  }
}
```

The `is_tenant: true` flag is critical. Without it, Qdrant builds a single global HNSW graph (which is exactly why your grouped-collection approach was slow). With it, Qdrant builds **per-tenant HNSW segments**, so each tenant's search only traverses its own graph.

Docs: [Partition by payload](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=partition-by-payload)

### 2. Tune the per-tenant HNSW

Since your tenants are small (10k-100k vectors), you don't need the default HNSW params. Set `payload_m` lower than the global `m` to reduce memory per tenant graph:

```http
PUT /collections/{collection}
{
  "vectors": {
    "size": <your_dim>,
    "distance": "Cosine"
  },
  "hnsw_config": {
    "m": 0,
    "payload_m": 16
  }
}
```

Setting global `m: 0` disables the global graph entirely (you don't need it since every query filters by tenant). `payload_m: 16` builds per-tenant graphs with reasonable connectivity for your vector counts.

Docs: [Calibrate performance](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=calibrate-performance)

### 3. Query with tenant filter

Every search must include the tenant filter:

```http
POST /collections/{collection}/points/query
{
  "query": [0.1, 0.2, ...],
  "filter": {
    "must": [
      { "key": "tenant_id", "match": { "value": "tenant_abc" } }
    ]
  },
  "limit": 10
}
```

### Why this works for your scale

- **5000 tenants** falls squarely in the "around 10k tenants" tier where payload partitioning is the recommended approach
- **Memory**: one collection with per-tenant indexes uses a fraction of the memory of 800+ separate collections (each collection carries its own WAL, optimizer state, HNSW graph metadata, and segment overhead)
- **Optimizer**: one collection means one optimizer thread pool instead of 800+ competing optimizers
- **Per-tenant HNSW**: search is fast because the graph only contains that tenant's vectors, not the full dataset

### If you later grow past ~10k tenants

At that point, look into [custom sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding) to hash tenants onto specific shards across a cluster. This localizes tenant queries to specific nodes instead of broadcasting. But at 5000 tenants, single-collection payload partitioning is the right call.

### Migration path

1. Create the new single collection with the config above
2. Migrate tenants in batches (upsert points with `tenant_id` payload)
3. Validate search quality per tenant
4. Drop old per-tenant collections once verified
