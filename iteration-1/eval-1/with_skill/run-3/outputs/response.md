## Diagnosis Before Spending Money

The 30ms→800ms jump after crossing 50M vectors on 64GB is almost certainly **RAM cache eviction**, not a scaling architecture problem. This is the classic performance cliff described in the Qdrant docs: it's not gradual degradation, it's a cliff at ~80% RAM usage.

### Quick math on your setup

With scalar quantization (INT8), 50M vectors at typical dimensions:

```
50M × 768 dims × 1 byte (SQ) × 1.5 (HNSW + overhead) ≈ 57GB
```

If your vectors are 1024-dim or higher, you're well past 64GB. Even at 768-dim, 57GB on a 64GB node means you're at ~89% RAM. **You crossed the 80% threshold and hit the eviction cliff.**

### Investigate these first (costs $0)

**1. Check actual RAM and confirm the eviction theory**

Look at your Grafana/Prometheus metrics for memory usage over the past week. You should see RAM hit ceiling right when latency spiked. [Monitoring](https://search.qdrant.tech/md/documentation/operations/monitoring/)

**2. Check if `tenant_id` has a payload index**

If you're filtering on `tenant_id` without an index, every query does a full scan of payload data. This alone can explain your latency at scale:

```http
GET /collections/{collection_name}
```

Look for `tenant_id` in `payload_schema` with an indexed field. If it's missing, create one:

```http
PUT /collections/{collection_name}/index
{
  "field_name": "tenant_id",
  "field_schema": "keyword"
}
```

**3. Check optimizer status**

```http
GET /collections/{collection_name}
```

Look at `optimizer_status`. If it shows `indexing` or a non-idle state, background optimization is competing for CPU/RAM and causing latency spikes. Set `optimizer_cpu_budget` to limit how many cores the optimizer uses during peak hours.

**4. Check segment count**

If you have too few segments, each segment search takes longer. For latency optimization, increase `default_segment_number` to match your CPU core count (e.g., 16).

**5. Consider moving payload indexes to disk**

If tenant_id filtering is per-query but payload data is large, move payload storage to disk to free RAM for vectors and HNSW:

```http
PUT /collections/{collection_name}
{
  "optimizers_config": {
    "memmap_threshold": 10000
  }
}
```

### The actual decision: vertical vs horizontal

**Upgrade to 128GB RAM first.** Here's why:

- You're hitting a RAM cliff, not a throughput or distribution problem. More nodes won't help if each node still can't fit its shard in RAM.
- Adding 2 nodes means you need 3 total with `replication_factor: 2` for zero-downtime, plus resharding or migrating data. That's significant operational complexity.
- 128GB gives you ~2x headroom, enough for ~100M vectors with scalar quantization at 768-dim.
- Vertical scaling is reversible and avoids distributed system complexity.

**Go horizontal later when:** you need fault tolerance, tenant isolation via dedicated shards, or you exceed what 128GB can hold. At that point, start with 3 nodes, 6 shards, `replication_factor: 2`.

### What NOT to do

- Don't add nodes before confirming the RAM theory (you'd spend 3x and possibly still have the same problem per-node)
- Don't scale down later without load testing (the eviction cliff works in both directions)
- Don't ignore the payload index check. A missing `tenant_id` index at 50M vectors is a silent performance killer
