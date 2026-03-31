## You're hitting the collection-per-tenant wall. Here's what to do.

5,000 collections is well past the practical limit (a few hundred). Each collection carries its own HNSW graph, WAL, optimizer thread, and segment metadata. At 5,000 you're burning RAM on overhead, starving the optimizer, and eventually hitting hard limits.

### The fix: shared collection with payload partitioning

One collection. Every point gets a `tenant_id` field. You filter at query time.

**1. Create a single shared collection:**

```http
PUT /collections/my_saas
{
  "vectors": { "size": 768, "distance": "Cosine" },
  "optimizers_config": {
    "default_segment_number": 2
  }
}
```

**2. Create a tenant payload index with `is_tenant: true`** (this is critical):

```http
PUT /collections/my_saas/index
{
  "field_name": "tenant_id",
  "field_schema": {
    "type": "keyword",
    "is_tenant": true
  }
}
```

The `is_tenant` flag tells Qdrant to organize data on disk so that each tenant's vectors are stored sequentially. Without it, a filtered search scatters reads across the entire segment. With it, you get locality-aware sequential reads.

**3. Use `payload_m` instead of global HNSW:**

For multi-tenant collections, you don't want a single massive HNSW graph where tenants' vectors are interleaved. Set `payload_m` in the HNSW config to build per-filter subgraphs:

```http
PATCH /collections/my_saas
{
  "hnsw_config": {
    "payload_m": 16,
    "m": 0
  }
}
```

Setting `m: 0` disables the global graph. `payload_m: 16` builds filterable subgraphs that respect tenant boundaries. This is what makes filtered search fast.

**4. Query with tenant filter:**

```http
POST /collections/my_saas/points/query
{
  "query": [0.1, 0.2, ...],
  "filter": {
    "must": [{ "key": "tenant_id", "match": { "value": "tenant_42" } }]
  },
  "limit": 10
}
```

### If you outgrow payload partitioning: custom sharding

Once you pass ~10k tenants or tenants vary wildly in size, move to user-defined sharding. This lets you assign tenants to specific shards (and therefore specific nodes):

```http
PUT /collections/my_saas
{
  "shard_number": 12,
  "sharding_method": "custom",
  "vectors": { "size": 768, "distance": "Cosine" }
}
```

Then route a tenant to a shard:

```http
PUT /collections/my_saas/shards/mapping
{
  "shard_key": "tenant_42"
}
```

You can also do **tiered multitenancy**: promote your largest tenants to dedicated shards while keeping small tenants on shared shards.

### Sizing for your workload

Back-of-envelope for 5,000 tenants at ~50k vectors avg (250M vectors total), 768 dimensions:

- Full precision: `250M * 768 * 4 bytes * 1.5 = ~1.1 TB` RAM
- With scalar quantization (INT8): **~290 GB** RAM
- With binary quantization: **~36 GB** RAM (but check recall)

Scalar quantization with rescoring is usually the sweet spot for SaaS workloads. Enable it:

```http
PUT /collections/my_saas
{
  "vectors": { "size": 768, "distance": "Cosine" },
  "quantization_config": {
    "scalar": { "type": "int8", "always_ram": true }
  }
}
```

### Migration path

1. Create the new shared collection with the tenant index and `payload_m`
2. Migrate tenants in batches (upsert with `tenant_id` in payload)
3. Dual-read during migration (old collection + new collection)
4. Drop old per-tenant collections once verified

### What not to do

- Don't skip `is_tenant: true` on the index. It's the difference between fast sequential reads and scattered random I/O.
- Don't build a global HNSW graph (`m: 16`) on a multi-tenant collection. Use `payload_m` instead.
- Don't create payload indexes after HNSW is built. Create them first.
- Don't use separate collections for tenant isolation unless you have a legal/compliance requirement (e.g., per-tenant encryption keys). Payload filtering provides logical isolation.
