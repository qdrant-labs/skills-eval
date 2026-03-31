This is a well-known scaling problem. The answer is **payload-indexed tenant isolation** with a single (or few) collections, not collection-per-tenant or naive grouping.

## The core problem

- **Collection-per-tenant**: Each collection has its own HNSW graph, WAL, optimizer thread, and segment metadata. At 800+ collections, the fixed overhead per collection dominates memory.
- **Naive shared collection**: Without tenant-aware indexing, every search traverses the full HNSW graph and then post-filters, which kills latency.

## The proper architecture

### 1. Single collection with indexed tenant field

```http
PUT /collections/main
{
  "vectors": {
    "size": 768,
    "distance": "Cosine"
  },
  "optimizers_config": {
    "indexing_threshold": 20000
  }
}
```

Add a keyword index on the tenant field:

```http
PUT /collections/main/index
{
  "field_name": "tenant_id",
  "field_schema": "keyword"
}
```

Every point gets a `tenant_id` in its payload:

```json
{
  "id": 1,
  "vector": [0.1, 0.2, ...],
  "payload": {
    "tenant_id": "tenant_abc"
  }
}
```

### 2. Search with tenant filter

```http
POST /collections/main/points/query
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

With a keyword index on `tenant_id`, Qdrant uses **indexed filtering** rather than post-filtering the global graph. This is the key difference from your "grouping" attempt: the filter is applied during graph traversal, not after.

### 3. Enable `is_tenant` (Qdrant 1.11+)

If you're on Qdrant 1.11 or later, use the `is_tenant` flag. This tells the optimizer to build per-tenant HNSW subgraphs internally, giving you collection-per-tenant search quality without the overhead:

```http
PUT /collections/main/index
{
  "field_name": "tenant_id",
  "field_schema": {
    "type": "keyword",
    "is_tenant": true
  }
}
```

This is the single most impactful config for your use case. It restructures internal segments so that each tenant's vectors are co-located and get their own graph structure.

### 4. Optimizer tuning for 5000 tenants

```http
PATCH /collections/main
{
  "optimizers_config": {
    "indexing_threshold": 20000,
    "max_segment_size": 500000,
    "memmap_threshold": 50000
  }
}
```

- **`indexing_threshold: 20000`**: Prevents tiny segments from triggering HNSW builds. Small tenants (10k vectors) stay in a plain segment which is fast enough at that scale.
- **`max_segment_size`**: Controls segment granularity. With `is_tenant`, the optimizer groups tenants into segments intelligently.
- **`memmap_threshold: 50000`**: Offloads segments above 50k vectors to mmap, keeping RAM for hot tenants.

### 5. Scaling math

Your total data: 5000 tenants x ~50k avg vectors = ~250M vectors. For a single node:

- Without `is_tenant`: one HNSW graph over 250M vectors, filtered per query. Works but suboptimal.
- With `is_tenant`: effectively per-tenant graphs, optimizer runs are scoped. Memory overhead is a fraction of 5000 separate collections.

If 250M vectors exceeds a single node's capacity, shard across nodes, but keep it as one collection with sharding, not multiple collections:

```http
PUT /collections/main
{
  "vectors": { "size": 768, "distance": "Cosine" },
  "shard_number": 6,
  "replication_factor": 2
}
```

## Migration path

1. Create the new single collection with the config above
2. Create the `tenant_id` keyword index with `is_tenant: true`
3. Migrate tenants in batches (use the upsert API, batch size 500-1000)
4. Verify search quality per tenant against the old collection
5. Delete old per-tenant collections as you go to free memory

This is the standard pattern Qdrant recommends for multi-tenant SaaS. The `is_tenant` flag was added specifically because this question comes up so often.
