Good question. Before spending money, investigate these in order:

## 1. Check if your index is actually in RAM

With 50M vectors + scalar quantization on 64GB, you're likely right at the edge. Verify:

```bash
# Check collection info
curl -s localhost:6333/collections/YOUR_COLLECTION | jq '.result.optimizer_status'
```

If optimizer status shows `indexing` or you see `"status": "yellow"`, your HNSW index got evicted to disk. That alone explains 30ms → 800ms. Scalar quantization reduces vector storage but the HNSW graph itself still needs RAM.

Check actual memory usage:
```bash
curl -s localhost:6333/telemetry | jq '.result.collections'
```

## 2. Check your payload index on tenant_id

This is the most common miss. Without a proper payload index, every filtered search does a full scan before ANN kicks in.

```bash
curl -s localhost:6333/collections/YOUR_COLLECTION | jq '.result.payload_schema'
```

If `tenant_id` is not listed or shows `"points": 0`, you're missing the index. Create it:

```bash
curl -X PUT localhost:6333/collections/YOUR_COLLECTION/index \
  -H 'Content-Type: application/json' \
  -d '{"field_name": "tenant_id", "field_schema": "keyword"}'
```

This alone can fix everything. Filtered search without a payload index degrades catastrophically at scale.

## 3. Check if you're hitting the "large tenant" filter problem

Even with a payload index, if some tenants have millions of vectors, the default search strategy may switch from indexed to plain scan. Check your search parameters:

```json
{
  "filter": { "must": [{ "key": "tenant_id", "match": { "value": "big_customer" } }] },
  "params": {
    "indexed_only": true,
    "exact": false
  }
}
```

Setting `indexed_only: true` forces HNSW usage even for large filter cardinalities. Tradeoff: slightly lower recall for large tenants, but consistent latency.

## 4. Check optimizer and segment state

```bash
curl -s localhost:6333/collections/YOUR_COLLECTION | jq '.result.segments_count'
```

If segment count is high (50+), your segments haven't been merged. Many small segments = many sequential searches = high latency. This happens after bulk uploads without letting the optimizer catch up. You can force optimization:

```bash
curl -X POST localhost:6333/collections/YOUR_COLLECTION/optimize
```

## 5. Quantization config check

Verify scalar quantization is actually being used at search time:

```json
{
  "params": {
    "quantization": {
      "rescore": true,
      "oversampling": 1.5
    }
  }
}
```

If `rescore: true` with high `oversampling`, you're reading original vectors from disk for every result, which defeats the purpose at 50M scale. Try `oversampling: 1.0` or even `rescore: false` and measure recall impact.

## The actual recommendation

**Do this before buying anything:**

1. Add the `tenant_id` keyword payload index if missing (most likely culprit)
2. Check segment count and force optimize if fragmented
3. Verify HNSW graph fits in RAM via telemetry

**If you still need to scale after that:**

Add 2 nodes, not bigger RAM. Here's why:

- 128GB just delays the cliff. You'll hit the same wall at 80-100M vectors.
- 3 nodes with sharding gives you horizontal headroom and lets you shard by tenant_id, which perfectly matches your access pattern.
- Configure with 3 shards, replication factor 2:

```bash
curl -X PATCH localhost:6333/collections/YOUR_COLLECTION \
  -H 'Content-Type: application/json' \
  -d '{
    "optimizers_config": {
      "indexing_threshold": 20000
    }
  }'
```

For the new cluster, use a `custom` sharding key on `tenant_id` so each tenant's vectors are co-located on the same shard, eliminating cross-node fan-out for filtered queries.

But seriously, check the payload index first. That's the fix 80% of the time.
