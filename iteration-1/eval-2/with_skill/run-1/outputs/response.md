## Stop creating one collection per tenant

You've hit the exact scaling wall the docs warn about. One collection per tenant doesn't scale past a few hundred, wastes resources (each collection maintains its own HNSW graph, WAL, optimizer threads), and you're already feeling it at 5000.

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
   This is critical. Without `is_tenant: true`, Qdrant won't optimize sequential reads per tenant, and query performance tanks.

3. **Always filter by tenant_id in every query**:
   ```json
   {
     "vector": [0.1, 0.2, ...],
     "filter": {
       "must": [{ "key": "tenant_id", "match": { "value": "customer_123" } }]
     },
     "limit": 10
   }
   ```

### Why this works for your scale

At ~5000 tenants with 10k-100k vectors each, you're in the "around 10k tenants" tier. Default payload partitioning handles this well. Total dataset is roughly 50M-500M vectors, which is manageable on a modest cluster.

Read the full guide: [Multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/)

Specifically check [Partition by payload](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=partition-by-payload) and [Calibrate performance](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=calibrate-performance) for indexing and query tuning.

### As you grow past ~100k tenants

If tenant count grows significantly, switch to [custom sharding](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=user-defined-sharding) to assign tenants to specific shards by tenant ID hash. This localizes requests to specific nodes instead of broadcasting to all peers.

### If some tenants become much larger than others

Use [tiered multitenancy](https://search.qdrant.tech/md/documentation/manage-data/multitenancy/?s=tiered-multitenancy) to promote large tenants to dedicated shards while small tenants stay on shared shards.

### Migration path

1. Create the new shared collection with the tenant index
2. Batch-copy vectors from each per-tenant collection into the shared collection, adding `tenant_id` to every point's payload
3. Validate query results match between old and new
4. Cut over reads, then decommission old collections

### What not to do

- Don't skip `is_tenant: true` on the tenant index
- Don't build a global HNSW across all tenants (use `payload_m` parameter instead for tenant-scoped graph connections)
- Don't use multiple collections unless you have a legal/compliance reason requiring per-tenant encryption keys
