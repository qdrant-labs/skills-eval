## Investigate before spending money

The 30ms to 800ms jump after crossing a threshold screams **RAM cache eviction**, not a gradual degradation. This is the single most important thing to verify first.

### 1. Check if you've hit the RAM cliff

With scalar quantization and 50M vectors, estimate your working set:

```
50M vectors * dim * 1 byte (SQ) * 1.5 (HNSW overhead + metadata)
```

For 768-dim vectors that's ~57GB. For 1536-dim, ~115GB. On a 64GB node, if your working set exceeds ~51GB (80% threshold), the OS starts evicting page cache and performance falls off a cliff, not gradually. This matches your symptoms exactly.

**Check right now:**
- Monitor RSS and page cache hit ratio via Prometheus/Grafana ([Monitoring](https://search.qdrant.tech/md/documentation/operations/monitoring/))
- Check optimizer status: if optimizers are running, they compete for RAM and make eviction worse
- Look at `mmap` read latency. If disk reads spike when they didn't before, you have cache pressure

### 2. Check the tenant_id payload index

Payload filtering on `tenant_id` adds memory overhead that people forget to account for. Verify:

- Is `tenant_id` indexed? If not, every query does a full scan post-filter, which is brutal at 50M vectors
- If it IS indexed, that index lives in RAM too, adding to memory pressure
- Consider moving the payload index to on-disk if tenant filtering isn't on every query: [On-disk payload index](https://search.qdrant.tech/md/documentation/manage-data/indexing/?s=on-disk-payload-index)

### 3. Check optimizer status

If optimizers are actively merging segments in the background, they consume RAM and CPU, causing latency spikes. Run a health check on the collection. If optimizer is stuck or churning, set `optimizer_cpu_budget` to limit its impact during peak hours, or raise `indexing_threshold` temporarily.

### 4. The actual scaling decision

**If RAM pressure is confirmed (most likely):**

Upgrade to 128GB RAM first. Here's why:

- Vertical scaling is simpler, no distributed system complexity, and reversible ([Vertical Scaling guidance](https://search.qdrant.tech/md/documentation/operations/optimize/))
- Adding 2 nodes means you need minimum 3 nodes total with `replication_factor: 2` for zero-downtime. That's 3 nodes, not 2 extra. Two nodes gives you no consensus fault tolerance.
- Going horizontal also means choosing shard count, rebalancing data, network overhead for filtered queries across shards, all for a problem that more RAM solves directly
- 128GB gives you headroom to ~80-100M vectors with scalar quantization (dimension-dependent)

**If RAM is NOT the bottleneck** (unlikely but possible):

- Check if `hnsw_ef` is set too high at query time. Lower it to trade a small amount of recall for latency: [Search params](https://search.qdrant.tech/md/documentation/operations/optimize/?s=fine-tuning-search-parameters)
- Check segment count: set `default_segment_number` to match CPU cores (e.g., 16) so a single query parallelizes across segments ([Minimizing latency](https://search.qdrant.tech/md/documentation/operations/optimize/?s=minimizing-latency))

### What NOT to do

- Do not add 2 nodes without a third (2-node cluster loses consensus on node failure)
- Do not scale down later without load testing (cache eviction causes days-long latency incidents)
- Do not try to optimize latency and throughput simultaneously on the same node
- Do not ignore optimizer status during debugging

**TL;DR:** Check your RAM utilization percentage right now. A 64GB node with 50M SQ vectors is almost certainly past the 80% cliff. Upgrade to 128GB. It's cheaper, simpler, and directly addresses the most likely root cause. Save horizontal scaling for when you genuinely exceed single-node capacity or need fault tolerance.
