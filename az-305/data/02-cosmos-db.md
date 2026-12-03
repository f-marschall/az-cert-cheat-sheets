# Cosmos DB design

## Partition key selection

| Property | Why it matters |
|---|---|
| Many distinct values | Distributes data and requests |
| Even demand distribution | Avoids hot logical partitions |
| Alignment with common queries | Reduces cross-partition fan-out |
| Sustainable growth per key | Avoids concentrating an expanding tenant in one partition |

A logical partition groups items sharing a partition-key value. Physical partitions are managed by the service. Adding throughput does not automatically correct a badly skewed key.

**Example:** `/country` may have only a few values and one dominant market. `/customerId` may distribute better when requests normally retrieve one customer's records. Validate the largest customer's growth and access rate; high cardinality alone is insufficient.

For the NoSQL API, transactional batches operate within one logical partition. Do not assume arbitrary cross-partition relational transactions. Evaluate hierarchical partition keys for supported scenarios with large/skewed tenants.

[Reference: partitioning](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning)

## Consistency spectrum

From strongest to weakest:

| Level | Read guarantee to recognize |
|---|---|
| Strong | Reads return the latest committed version |
| Bounded staleness | Lag bounded by configured versions/time |
| Session | Guarantees such as read-your-writes within a session |
| Consistent prefix | Reads observe writes in order, possibly lagging |
| Eventual | Replicas converge without the stronger ordering/recency guarantees |

Stronger consistency trades off latency, throughput, or availability characteristics. Session tokens matter when preserving session guarantees across application instances. A client cannot request a stronger consistency level than the configured account supports.

**Examples:** A user must immediately see their own profile update: evaluate Session. A reporting feed can lag but must preserve write order: evaluate Consistent prefix. A bounded-staleness requirement needs explicit lag bounds, not a vague promise of eventual convergence.

Multi-region writes and strong consistency have configuration restrictions; validate the supported combination instead of assuming every availability/consistency option can be combined.

[Reference: consistency levels](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels)

## Throughput and cost decisions

- Request units measure request cost. Item size, indexing, query shape, and consistency affect consumption.
- Provisioned throughput suits sustained predictable use; autoscale adjusts within configured bounds.
- Serverless is a distinct consumption option with its own limits and supported regional topology.
- A point read with item ID and partition key is usually more targeted than a broad query.
- Rate limiting can indicate exhausted capacity or a hot partition. Inspect partition-level metrics before increasing account-wide capacity.
- Use SDK retry behavior with bounded application latency and avoid unbounded retry storms.

[Reference: request units](https://learn.microsoft.com/en-us/azure/cosmos-db/request-units)

## Availability and protection

- Distinguish zone redundancy within a region from distributing replicas across regions.
- Define preferred read regions, failover behavior, and whether writes are single-region or multi-region.
- Include write conflict behavior when multi-region writes are required.
- Select supported backup mode and retention for historical recovery; replicas can preserve the same accidental corruption.
- Compare the required consistency, regional topology, and recovery targets together.

**Worked scenario:** A global product catalog needs nearby reads, while users must see their own changes. Evaluate multi-region reads with Session consistency and an appropriate partition key. If the requirement changes to local writes in multiple regions, revisit write topology and conflict handling; adding another read region alone does not meet it.

[Reference: Cosmos DB reliability](https://learn.microsoft.com/en-us/azure/reliability/reliability-cosmos-db-nosql)
