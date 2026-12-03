# AZ-305 coverage review

Reviewed December 2, 2026 against the [official English outline effective April 17, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305).

## Findings and changes

The first version covered domain headings but often named services without enough selection criteria. This review expanded tradeoffs, failure behavior, and worked decisions, and added dedicated data-design pages.

| Design area | Added depth | Notes |
|---|---|---|
| Telemetry | Workspace boundaries, access, retention, cost, user-impact signals | [Monitoring](monitoring.md) |
| Authentication | PHS/PTA/federation, application proxy, workload identities | [Identity](identity-governance.md#hybrid-authentication-choices) |
| Authorization and keys | Scope, governance, vault recovery, rotation dependencies | [Identity and governance](identity-governance.md) |
| Organizational boundaries | Shared platform versus workload ownership | [Governance exercise](identity-governance.md#governance-tradeoff-exercise) |
| Relational data | Product versus service/compute tier, read scale, failover | [Relational databases](data/01-relational.md) |
| Document data | Partition choice, consistency, RU consumption, regional topology | [Cosmos DB](data/02-cosmos-db.md) |
| Objects, files, analysis | Protocols, pipelines, runtimes, batch/streaming choices | [Integration and analytics](data/03-files-integration-analytics.md) |
| Recovery | Strategy cost, restore throughput, dependency sequence, failback | [Business continuity](business-continuity.md) |
| Availability | Failure boundaries, illustrative calculations, data models | [Availability](business-continuity.md#availability-arithmetic) |
| Hosting | State, scaling signals, platform control, batch and Spot | [Compute](infrastructure/01-compute.md) |
| Application integration | Delivery semantics, API policies, cache consistency, release patterns | [Applications](infrastructure/02-application-architecture.md) |
| Migration | Landing zones, database transfer choices, cutover and rollback | [Migrations](infrastructure/03-migrations.md) |
| Network architecture | Hybrid resilience, encryption, security layers, DNS, routing | [Networking](infrastructure/04-networking.md) |

## Scenario drills

For each answer, identify the decisive requirement, the rejected alternatives, and the remaining dependency to validate.

| Requirement | Direction to investigate | Decisive distinction |
|---|---|---|
| Cloud sign-in survives a datacenter outage | PHS-based cloud authentication | PTA/federation retain runtime on-premises dependencies |
| Legacy web access with cloud preauthentication | Application proxy with supported SSO | Publishing a web app differs from full network access |
| OS-level control of SQL Server | SQL Server on VMs | Managed database tiers do not grant OS access |
| Many independently peaking SQL databases | Elastic pool | Shared capacity differs from a read replica |
| User sees their own recent document update | Cosmos DB Session consistency | Session guarantee differs from eventual convergence |
| Uneven request load despite high total RU/s | Inspect partition-key distribution | Aggregate capacity does not eliminate a hot partition |
| One-hour recovery but restore takes six hours | Prepared replication/standby design | Backup existence does not establish RTO |
| Business command retried after worker crash | Idempotent consumer and durable result | Broker delivery does not prove one business effect |
| Private web frontend plus private outbound SQL | Inbound endpoint and outbound integration | Inbound privacy does not establish outbound routing |
| Global TCP endpoint selection through DNS | Traffic Manager with suitable probes | DNS routing differs from an HTTP reverse proxy |
| Large overnight migration with narrow bandwidth | Offline transfer plus supported delta/cutover | Transfer duration differs from final application outage |
| Cheaper compute for restartable simulations | Batch/Spot with durable checkpoints | Interruptible capacity differs from guaranteed capacity |

## Cross-domain architecture exercise

Design an order platform with partner users, global web access, private data access, a transactional database, asynchronous fulfillment, and regional recovery.

1. Define recovery, latency, residency, and cost targets before selecting products.
2. Sketch identity, ingress, runtime, queues, data stores, DNS, and monitoring.
3. Trace an order through both the synchronous and asynchronous paths.
4. Simulate duplicate delivery, database corruption, and regional outage separately.
5. Explain the chosen tiers and why simpler or cheaper alternatives fail a stated requirement.
6. Include a release rollback and a regional failback plan that preserve new writes.

## Limits of this review

All outline groups have a location in these notes; that does not make the material an exhaustive course or guarantee exam readiness. Service support, previews, licensing, and limits evolve. The linked documentation and the scenario's stated constraints take precedence over a memorized service-name match.
