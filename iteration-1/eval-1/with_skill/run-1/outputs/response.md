## Investigate before spending money

Your symptoms point to **RAM pressure causing OS page cache eviction**, which is the single most common cause of sudden latency cliffs in Qdrant. The skill docs are explicit: this is a performance cliff at ~80% RAM, not gradual degradation.

### 1. Confirm RAM is the bottleneck

Check actual memory usage on the node:

```bash
# RSS of qdrant process
ps aux | grep qdrant

# OS cache pressure
cat /proc/meminfo | grep -E 'MemAvailable|Cached|Buffers'

# Are you swapping?
vmstat 1 5
```

**Back-of-envelope math:** 50M vectors with scalar quantization (assuming 768 dims):
`50M × 768 × 1 byte × 1.5 overhead ≈ 57.6 GB`

Add HNSW index (~20-30% of vector data), payload indexes, and WAL. On a 64GB node you are almost certainly past the 80% threshold. That explains the cliff exactly.

If your dimensions are 1536, you're way past what fits.

### 2. Check if `tenant_id` has a proper payload index

This is the free win to check first. Without an explicit index, filtered searches do brute-force filtering:

```bash
# Check collection info for indexed fields
curl -s localhost:6333/collections/YOUR_COLLECTION | jq '.result.payload_schema'
```

If `tenant_id` is not listed with `"points": N` and an index type, create one:

```json
PUT /collections/{name}/index
{
  "field_name": "tenant_id",
  "field_schema": "keyword"
}
```

Missing payload index + 50M vectors = massive latency on every filtered query. This alone could explain the jump. [On-disk payload index docs](https://search.qdrant.tech/md/documentation/manage-data/indexing/?s=on-disk-payload-index)

### 3. Check optimizer status

```bash
curl -s localhost:6333/collections/YOUR_COLLECTION | jq '.result.optimizer_status'
```

If optimizers are running (merging segments, rebuilding indexes), they compete for CPU and RAM. If status shows `"ok": false` or pending optimizations, that's contributing to your spikes. You can set `optimizer_cpu_budget` to limit background optimizer CPU usage during peak hours.

### 4. Check segment count

```bash
curl -s localhost:6333/collections/YOUR_COLLECTION | jq '.result.segments_count'
```

If you have very few large segments (1-3), each segment search takes longer, hurting p99. For latency-sensitive workloads, increase `default_segment_number` to match CPU core count (e.g., 16). [Minimizing latency docs](https://search.qdrant.tech/md/documentation/operations/optimize/?s=minimizing-latency)

---

## The actual decision

**After investigating the above:**

- **If RAM is the issue (most likely):** upgrade to 128GB first. Vertical scaling is simpler, reversible, and avoids distributed system complexity. A single node handles ~100M vectors with proper quantization and enough RAM. You have headroom to ~2x your current data. [Vertical scaling guidance](https://search.qdrant.tech/md/documentation/operations/optimize/)

- **If you go horizontal (3 nodes, not 2+1):** you need minimum 3 nodes for consensus and fault tolerance. Use `shard_number: 6`, `replication_factor: 2`. But this adds permanent operational complexity. Don't do it just for 50M vectors.

- **If the payload index is missing:** fix that first. It's free and could solve the problem entirely without any scaling.

**My recommendation:** check the payload index first (5 minutes), then check RAM (5 minutes). If the index exists and RAM is >80%, upgrade to 128GB. Don't go horizontal until you're past what a single large node can handle.
