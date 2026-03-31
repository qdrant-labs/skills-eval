## Investigate before spending money

The jump from 30ms to 800ms crossing 50M vectors on 64GB with scalar quantization screams **RAM cache eviction**. This is almost certainly not a "need more nodes" problem yet.

### 1. Check RAM utilization right now

Estimate your working set. Assuming common embedding dimensions:

- **768d**: 50M × 768 × 1 byte (SQ) × 1.5 overhead ≈ **~57GB**
- **1024d**: 50M × 1024 × 1 × 1.5 ≈ **~77GB** (already over)
- **1536d**: 50M × 1536 × 1 × 1.5 ≈ **~115GB** (way over)

Add HNSW index (~20-30% of vector data), your `tenant_id` payload index, and WAL. If your dimensions are 768+, you've blown past the **80% RAM threshold**, which the docs describe as a performance cliff, not gradual degradation.

Check actual memory pressure:
```bash
# On the node
free -h
# Or check Qdrant metrics endpoint
curl localhost:6333/metrics | grep memory
```

### 2. Check optimizer status

Background optimizers (merging segments, rebuilding indexes) consume RAM and CPU. If they're running during query serving, they compound the cache eviction problem.

```bash
curl localhost:6333/collections/YOUR_COLLECTION | jq '.result.optimizer_status'
```

If optimizer is stuck or constantly running, that's compounding your latency. Consider setting `optimizer_cpu_budget` to limit background CPU usage during peak hours.

### 3. Check your tenant_id payload index config

Filtered searches on `tenant_id` without a proper index force full scans. Verify:

```bash
curl localhost:6333/collections/YOUR_COLLECTION | jq '.result.payload_schema'
```

If `tenant_id` isn't indexed, that's a massive latency source independent of RAM. Also check if the index is on-disk vs in-RAM. If filtering is on every query, keep it in RAM. If you're memory-constrained, moving *other* infrequent payload indexes to disk frees RAM for vectors. [On-disk payload index](https://search.qdrant.tech/md/documentation/manage-data/indexing/?s=on-disk-payload-index)

### 4. Check segment count

Default segment count may be too low. For latency optimization, increase segments to match CPU cores:

```json
"optimizers_config": {
    "default_segment_number": 16
}
```

More segments = more parallelism per query = lower latency. [Minimizing latency docs](https://search.qdrant.tech/md/documentation/operations/optimize/?s=minimizing-latency)

### The actual decision

**If your dimensions are ≤768**: upgrade to 128GB RAM. You're right at the edge. Vertical scaling is simpler, avoids distributed complexity, and a single node handles 50M vectors fine with enough RAM. The skill docs explicitly say: do not jump to horizontal before exhausting vertical options.

**If your dimensions are ≥1024**: 128GB might only buy you 6 months. Consider horizontal scaling (3 nodes, 6 shards, `replication_factor: 2`), but note that 2 nodes is not enough for consensus. Minimum is 3 for fault tolerance.

**Either way**: steps 2-4 above are free and might cut your p99 significantly before you spend anything. The payload index check especially, since unindexed filtered search on 50M vectors is brutal regardless of RAM.
