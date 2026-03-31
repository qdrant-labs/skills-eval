## Investigate before spending money

Your symptoms point to **memory pressure causing disk thrashing**, not a capacity problem that requires more nodes. Here's the diagnostic checklist in priority order:

### 1. Confirm memory pressure (check first)

```bash
# Check if resident memory exceeds 80% of RAM
curl -s localhost:6333/metrics | grep -E "rss|allocated"

# Quick test: run the same query twice back-to-back
# If the second run is significantly faster, you're paging from disk
```

At 50M vectors with scalar quantization (4x reduction), your working set is likely right at the edge of 64GB. The page cache is getting evicted, forcing disk reads on every query.

### 2. Check your tenant_id payload index configuration

This is almost certainly your biggest win. With tenant-based filtering, you need:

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

**`is_tenant: true` is critical.** Without it, Qdrant builds a single global HNSW graph and post-filters. With it, Qdrant builds per-tenant filterable subgraph links, so searches only visit vectors belonging to that tenant. This alone can drop your filtered search latency by 10-50x.

After adding/updating the index, **you must trigger a re-index** for the filterable links to build:

```http
POST /collections/{collection}/index/reindex
```

### 3. Check segment count and optimizer status

```http
GET /collections/{collection}
GET /collections/{collection}/optimizations?with=queued,completed,idle_segments
```

If you have too many small segments, each query fans out across all of them. For throughput on a single node, you want fewer, larger segments:

```json
"optimizer_config": {
  "default_segment_number": 2
}
```

If the optimizer is stuck or erroring, that explains degradation too.

### 4. Verify quantization is actually in RAM

```json
"quantization_config": {
  "scalar": {
    "type": "int8",
    "always_ram": true
  }
}
```

If `always_ram` is `false` or unset, your quantized vectors are on disk, which defeats the purpose under memory pressure.

### 5. Check HNSW `ef` at query time

If someone bumped the search `ef` parameter recently, that directly increases latency:

```json
"params": {
  "hnsw_ef": 128
}
```

Default is 128. If it got set to 256+ that would hurt. For most use cases, 64-128 is fine.

---

## The actual recommendation

**Do the tenant index fix first.** Filtered search on 50M vectors without `is_tenant: true` means Qdrant is scanning a global graph and discarding non-matching vectors. That's your 30ms to 800ms right there.

If latency is still bad after the tenant index rebuild:

- **Upgrade to 128GB RAM** (vertical) before adding nodes. Less operational complexity, and your working set is likely just slightly over what 64GB can hold with page cache. The skill guidance is clear: exhaust vertical scaling before going horizontal.
- **Adding 2 nodes** (horizontal with sharding) only makes sense if you're also CPU-bound or expect to grow well past 100M vectors. Sharding adds coordination overhead and makes filtered search slightly more complex.

**Don't scale horizontally when you're IOPS-bound without upgrading disk first.** If you're on network-attached storage, switching to local NVMe would help more than adding nodes.
