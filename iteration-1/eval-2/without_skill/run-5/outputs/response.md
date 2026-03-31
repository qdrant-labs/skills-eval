The proper way is a **single shared collection with payload-based tenant isolation and tenant-indexed HNSW**. Here's the specific setup:

## Architecture: Payload Index on Tenant ID

Instead of one collection per tenant or naive grouping, use one (or a few) collections with a `tenant_id` payload field and configure HNSW to build per-tenant subgraphs.

### 1. Create the collection with tenant-aware indexing

```http
PUT /collections/saas_vectors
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

### 2. Create a keyword index on tenant_id with `is_tenant` flag

This is the critical part. The `is_tenant: true` parameter tells Qdrant to build **separate HNSW graphs per tenant value** instead of one global graph. This solves the slow filtered search problem you hit.

```http
PUT /collections/saas_vectors/index
{
  "field_name": "tenant_id",
  "field_schema": {
    "type": "keyword",
    "is_tenant": true
  }
}
```

### 3. Upsert with tenant_id in payload

```http
PUT /collections/saas_vectors/points
{
  "points": [
    {
      "id": 1,
      "vector": [0.1, 0.2, ...],
      "payload": {
        "tenant_id": "tenant_042",
        "title": "some document"
      }
    }
  ]
}
```

### 4. Search always filters by tenant

```http
POST /collections/saas_vectors/points/search
{
  "vector": [0.1, 0.2, ...],
  "filter": {
    "must": [
      { "key": "tenant_id", "match": { "value": "tenant_042" } }
    ]
  },
  "limit": 10
}
```

## Why This Fixes Both Problems

**Collection-per-tenant problem (memory overhead):** Each collection carries fixed overhead: its own HNSW graph metadata, WAL, optimizer state, segment files. At 5000 tenants that's 5000x overhead. A single collection has one set of overhead.

**Naive shared collection problem (slow search):** Without `is_tenant`, the HNSW graph connects all vectors globally. Filtering post-traversal means the graph walks through irrelevant tenants' vectors. With `is_tenant: true`, Qdrant builds independent HNSW subgraphs per tenant value. Search for tenant_042 only traverses tenant_042's graph. Same speed as a dedicated collection, none of the overhead.

## Config Recommendations for Your Scale

With 5000 tenants x 10k-100k vectors = ~250M vectors total:

```yaml
# optimizers_config
indexing_threshold: 20000       # small tenants (10k) stay in brute-force (fast enough), avoids building tiny HNSW graphs
memmap_threshold: 50000         # move segments to mmap after 50k points to control RAM

# hnsw_config
m: 16                          # default is fine for this vector count per tenant
ef_construct: 100              # standard quality
full_scan_threshold: 10000     # tenants under 10k vectors use exact search (faster than HNSW for small sets)
```

**Memory estimate:** With mmap enabled, RAM usage is dominated by the HNSW graphs and payload indices rather than raw vectors. Expect ~1-2 bytes per vector for the graph. For 250M vectors that's ~250-500MB for graphs, plus payload index overhead. Vastly less than 5000 separate collections.

## If You Need Even More Isolation

For tenants with strict data isolation requirements, you can use a hybrid approach:

- **Large/premium tenants** (100k+ vectors, strict SLA): dedicated collection
- **Everyone else**: shared collection with `is_tenant: true`

This keeps your collection count under ~50 instead of 5000, while giving big tenants dedicated resources.

## Migration Path

1. Create the new shared collection with the tenant index
2. Migrate tenants in batches (smallest first)
3. Update your application to route queries based on whether a tenant has been migrated
4. Delete old per-tenant collections as you go to free memory

The `is_tenant` flag on the payload index is the key feature here. It was built specifically for this use case.
