Here's the proper architecture for your setup.

## The problem

Both approaches you tried have known failure modes:

- **Collection-per-tenant**: Each collection carries fixed overhead (WAL, HNSW graph, segment metadata, optimizer thread). At 800+ collections, you're paying that overhead 800x. The optimizer runs per-collection, so it's constantly churning.
- **Shared collection with naive grouping**: The HNSW graph is global, so a search for one tenant still traverses the entire graph. Filtered search on top of global HNSW degrades badly.

## The solution: shared collection + payload filtering + tenant-indexed HNSW

Use **one collection** (or a small number) with a `tenant_id` payload field, and configure it so HNSW is built per-tenant, not globally.

### Step 1: Create a single collection

```http
PUT /collections/saas_vectors
{
  "vectors": {
    "size": 768,
    "distance": "Cosine"
  },
  "hnsw_config": {
    "payload_m": 16,
    "m": 0
  }
}
```

`m: 0` skips the global HNSW graph entirely. `payload_m: 16` builds HNSW edges only within payload-filtered subsets (your tenants). This is the key config that fixes your slow-search problem.

### Step 2: Create the tenant payload index with `is_tenant`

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

`is_tenant: true` is critical. It tells Qdrant to optimize sequential reads for this field and build per-tenant HNSW subgraphs. Without it, filtered search performance degrades significantly.

### Step 3: Upsert with tenant_id on every point

```python
client.upsert(
    collection_name="saas_vectors",
    points=[
        models.PointStruct(
            id=uuid,
            vector=embedding,
            payload={"tenant_id": "tenant_42", ...}
        )
    ]
)
```

### Step 4: Search always filters by tenant

```python
client.query_points(
    collection_name="saas_vectors",
    query=query_vector,
    query_filter=models.Filter(
        must=[
            models.FieldCondition(
                key="tenant_id",
                match=models.MatchValue(value="tenant_42")
            )
        ]
    ),
    limit=10
)
```

Because `payload_m` built per-tenant HNSW edges, this filtered search traverses only tenant_42's subgraph. Fast.

## For your 5000 tenants with uneven sizes (10k-100k vectors)

Since tenant sizes vary 10x, consider **tiered multitenancy**:

- **Small tenants** (10k-30k vectors): stay in the shared collection with payload filtering
- **Large tenants** (50k-100k vectors): promote to dedicated custom shards for better data locality

```http
PUT /collections/saas_vectors
{
  "shard_number": 1,
  "sharding_method": "custom",
  ...
}
```

Then create shards for large tenants:

```http
PUT /collections/saas_vectors/shards
{
  "shard_key": "tenant_big_1"
}
```

And route their data with `shard_key_selector` during upsert and search. Small tenants share the default shard.

## Memory impact

Your current 800 collections: ~800x overhead for WAL + segments + optimizer state.

After migration to 1 shared collection: 1x overhead. For 5000 tenants with 10k-100k vectors each (roughly 250M-500M total vectors at 768 dims), you're looking at a fraction of the memory since there's one HNSW graph structure with per-tenant edges instead of 5000 separate graphs.

## What NOT to do

- Do not skip `is_tenant: true` on the tenant index (kills sequential read performance)
- Do not build global HNSW for multi-tenant collections (set `m: 0`, use `payload_m` instead)
- Do not create payload indexes after HNSW is built (breaks filterable vector index, create them first)
- Do not go back to collection-per-tenant unless you have a legal/compliance requirement for per-tenant encryption keys
