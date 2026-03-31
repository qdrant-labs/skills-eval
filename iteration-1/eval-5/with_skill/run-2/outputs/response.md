## Upgrade Path: Qdrant 1.14 → 1.17

### Two problems to address

**1. You must upgrade one minor version at a time.**
Storage compatibility is only guaranteed between adjacent minor versions. Your path is:

```
1.14.x → 1.15.x → 1.16.x → 1.17.x
```

Skipping versions risks data corruption. (Qdrant Cloud automates this, but self-hosted does not.)

**2. Replication factor 1 means downtime during upgrades.**
Zero-downtime rolling upgrades require replication factor 2 or above. With RF=1, each shard exists on only one node, so upgrading that node makes its data temporarily unavailable.

### Recommended steps

**Before starting:**
- Back up your data (snapshots of all collections)
- Upgrade your SDK to 1.15.x first, then upgrade the server. Repeat this pattern at each step.

**At each version hop (1.14→1.15, 1.15→1.16, 1.16→1.17):**

1. Upgrade SDK to the target minor version
2. Stop one node, upgrade it, start it, verify it's healthy
3. Stop the second node, upgrade it, start it, verify
4. Confirm cluster health and run a few test queries before proceeding to the next hop

**To avoid downtime in the future:**
Increase your replication factor to 2. With 2 nodes and RF=2, each shard has a replica on the other node, enabling true rolling upgrades with zero downtime. See: [Replication factor docs](https://search.qdrant.tech/md/documentation/operations/distributed_deployment/?s=replication-factor)

### If you're on Qdrant Cloud

Use the [qcloud CLI](https://github.com/qdrant/qcloud-cli) to manage the upgrade. Cloud handles the intermediate version steps automatically, so you can go directly from 1.14 to 1.17.
