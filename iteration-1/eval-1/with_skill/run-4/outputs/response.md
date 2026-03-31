## Diagnosis before spending money

The 30ms to 800ms jump after crossing 50M vectors on 64GB with scalar quantization is almost certainly **RAM pressure causing OS page cache eviction**. This is the performance cliff described in the Qdrant docs: it's not gradual degradation, it's a threshold effect around 80% RAM usage.

### Step 1: Confirm RAM is the bottleneck

Check actual memory usage on the node:

```bash
# RSS of qdrant process
ps aux | grep qdrant

# OS-level memory pressure (look at "available" not "free")
free -h

# Check if qdrant is using mmap (will show in /proc/<pid>/smaps)
cat /proc/$(pgrep qdrant)/status | grep -i vm
```

**Do the math for your setup.** With scalar quantization, approximate RAM for vectors alone:

```
50M vectors * <your_dimensions> * 1 byte (SQ) * 1.3 (HNSW overhead) + payload indexes + WAL
```

If you're using 1536-dim embeddings: `50M * 1536 * 1 * 1.3 ≈ 100GB`. That's way over 64GB. Even 768-dim: `50M * 768 * 1.3 ≈ 50GB`, which puts you at ~80% of 64GB before payload indexes and WAL.

### Step 2: Check optimizer status

Background optimizers competing for resources during queries cause latency spikes. Hit the telemetry endpoint:

```bash
curl http://localhost:6333/telemetry | jq '.result.collections'
```

Look for active optimizer operations. If optimizers are running constantly, they're fighting your queries for RAM and CPU. You can limit this with `optimizer_cpu_budget` or raise `indexing_threshold` during peak hours. [Optimizer tuning](https://search.qdrant.tech/md/documentation/operations/optimize/?s=minimizing-latency)

### Step 3: Check your tenant_id payload index

This is critical since every query filters on it. Verify it's indexed:

```bash
curl http://localhost:6333/collections/<name> | jq '.result.payload_schema'
```

If `tenant_id` isn't indexed, every query does a full scan before vector search. Also check if the payload index is on disk vs RAM. For a field filtered on every query, it must be in RAM.

### Step 4: Check segment count

```bash
curl http://localhost:6333/collections/<name> | jq '.result.segments_count'
```

If you have very few large segments (1-2), each segment search takes longer. For latency optimization, increase segment count to match CPU cores: `default_segment_number: 16`. [Segment tuning](https://search.qdrant.tech/md/documentation/operations/optimize/?s=minimizing-latency)

### The actual decision: vertical vs horizontal

**Upgrade to 128GB first.** Here's why:

1. Your problem is almost certainly cache eviction, and 128GB directly solves it
2. You're at ~50M vectors, well within single-node capacity (~100M with quantization)
3. Adding 2 nodes means you'd have 3 nodes total, which requires resharding (expensive, time-consuming), replication setup, and ongoing distributed system complexity
4. Vertical scaling is reversible and simple. Horizontal adds permanent operational overhead
5. With only 2 additional nodes (3 total), you'd want `replication_factor: 2` for fault tolerance, which means you're storing 2x the data across the cluster

**However**, if you also need fault tolerance or tenant isolation, then horizontal makes sense as a second step after stabilizing with more RAM.

### Quick wins right now (free)

- Set `on_disk: true` for any payload indexes you don't filter on frequently ([on-disk payload index](https://search.qdrant.tech/md/documentation/manage-data/indexing/?s=on-disk-payload-index))
- Lower `hnsw_ef` at query time if you can tolerate slightly lower recall ([search params](https://search.qdrant.tech/md/documentation/operations/optimize/?s=fine-tuning-search-parameters))
- Set `always_ram: true` for quantized vectors and HNSW to prioritize them in memory
- Limit optimizer CPU during peak hours with `optimizer_cpu_budget`

### Do NOT

- Scale down RAM later without load testing first (the 80% cliff works both ways)
- Add nodes without a plan for shard count (use multiples of node count)
- Assume this is a query tuning problem. A 26x latency regression crossing a data threshold is a resource problem.
