## The Fix: Single Collection + Payload Partitioning

Your instinct to move away from collection-per-tenant is correct. 800 collections is already past the practical limit. The shared collection approach failed because you're building a global HNSW graph, which means every search traverses vectors from all tenants. Here's the proper setup:

### 1. Single shared collection with a tenant payload index

Create one collection, store all vectors together, and add a `tenant_id` payload field marked as a tenant index:

```json
PUT /collections/my_collection/index
{
  "field_name": "tenant_id",
  "field_schema": {
    "type": "keyword",
    "is_tenant": true
  }
}
```

The `is_tenant: true` flag is critical. Without it, Qdrant builds one global HNSW graph and scans sequentially per tenant at query time, which is why your shared collection attempt was slow. With it, Qdrant builds per-tenant HNSW segments so each tenant search only touches that tenant's vectors.

### 2. Query with tenant filter

Every search must include the tenant filter:

```json
POST /collections/my_collection/points/query
{
  "query": [0.1, 0.2, ...],
  "filter": {
    "must": [{ "key": "tenant_id", "match": { "value": "tenant_123" } }]
  }
}
```

### 3. Tune HNSW for multi-tenant

Use `payload_m` instead of the default `m` parameter. This controls the HNSW graph connectivity for payload-partitioned segments and avoids wasting memory on a global graph:

```json
PUT /collections/my_collection
{
  "vectors": { "size": 768, "distance": "Cosine" },
  "hnsw_config": {
    "payload_m": 16,
    "m": 0
  }
}
```

Setting `m: 0` disables the global HNSW entirely since you'll never search without a tenant filter.

### 4. Why this works for your scale

With ~5,000 tenants at 10k-100k vectors each, you're in the sweet spot for the default payload partitioning strategy. The docs recommend this approach for up to ~10k tenants. Each tenant gets its own optimized HNSW segment, so search performance is proportional to tenant size, not total collection size.

Your memory problem disappears because one collection has one set of metadata overhead instead of 800+.

### If you grow past 10k tenants

Move to [custom sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding) to assign tenants to specific shards by hash. This localizes requests to specific nodes instead of broadcasting to the whole cluster.

### If some tenants are much larger than others

Use [tiered multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=tiered-multitenancy) to promote large tenants (say, those with 100k+ vectors) to dedicated shards while keeping small tenants on shared shards.

### Migration path

1. Create the new single collection with the config above
2. Migrate tenants in batches, inserting vectors with the `tenant_id` payload
3. Validate search quality per tenant against the old collections
4. Cut over and delete old collections

Full docs: [Multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/) and [Calibrate performance](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=calibrate-performance).
