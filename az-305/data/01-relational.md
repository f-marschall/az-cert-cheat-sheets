# Relational database design

## Separate four decisions

1. **Engine/product:** SQL Server compatibility versus PostgreSQL/MySQL requirements.
2. **Deployment model:** SQL Database, Managed Instance, or SQL Server on VMs.
3. **Service tier:** storage architecture, IO latency, availability, and capacity.
4. **Compute/purchasing model:** provisioned/serverless where supported; single database/pool; vCore/DTU where offered.

A requirement for SQL Agent or instance-level dependencies changes the product shortlist before any price comparison. OS drivers or unrestricted server configuration can require VMs even when a managed database is cheaper to operate.

## SQL Database service tiers

| Tier | Typical reason to evaluate | Main tradeoff |
|---|---|---|
| General Purpose | General transactional applications | Remote storage architecture; validate IO latency needs |
| Business Critical | Demanding transaction latency and resilience | Higher cost for local storage/replica architecture |
| Hyperscale | Large databases, rapid storage growth, scalable reads | Distinct architecture, supported features, and cost model |

- Business Critical includes replica-based architecture and supported read scale-out.
- Hyperscale separates compute from a distributed storage architecture and supports additional read replicas.
- Zone redundancy is a separate supported configuration; verify tier, hardware, and region availability.
- Do not transfer every SQL Database tier capability to Managed Instance. Product-specific limits and supported features differ.

[Reference: SQL Database vCore tiers](https://learn.microsoft.com/en-us/azure/azure-sql/database/service-tiers-sql-database-vcore)

## Compute and cost

| Requirement | Evaluate |
|---|---|
| Stable workload with consistent response time | Provisioned compute |
| Intermittent single-database activity | Serverless, with suitable scaling bounds |
| Many databases peaking at different times | Elastic pool |
| Predictable long-term eligible use | Reservation/license benefit eligibility after sizing |

SQL serverless is a database compute model, not Azure Functions. Auto-pause is available for eligible General Purpose serverless configurations; current documentation also lists Hyperscale auto-pause as a preview feature. Check tier and feature support rather than assuming all serverless deployments pause. Storage still incurs charges while paused, and resume latency can violate a strict first-request target.

**Example:** A training database sits idle all weekend and tolerates resume delay. Serverless with eligible auto-pause is plausible. A continuously busy payment database does not become cheaper simply because it is labeled serverless.

[Reference: serverless behavior](https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-overview)

## Scaling and workload behavior

- Scale up when CPU/memory or a supported IO limit is the bottleneck.
- Offload eligible read-only workloads to read replicas; configure the correct connection routing.
- An elastic pool shares resources among databases; it does not combine them into one database or eliminate per-database contention.
- Sharding spreads data/writes but requires shard routing and application/data-model changes.
- Index/query tuning and connection pooling can solve demand problems before a larger service tier is necessary.

**Example:** Reports saturate a database during business hours, while writes remain modest. Evaluate a read endpoint or analytical copy before assuming write sharding is necessary.

## Protection and regional continuity

| Requirement | Mechanism |
|---|---|
| Recover after an incorrect update | Point-in-time restore from retained backups |
| Extended historical retention | Long-term backup retention |
| Database access during regional outage | Eligible geo-replication/failover configuration |
| Stable application endpoint across grouped SQL Database failover | Failover group listener |

Failover groups manage replication and failover for grouped databases on SQL Database logical servers. Connections must use the appropriate listener, retry, and reconnect. Planned failover and forced disaster failover have different data-loss implications because geo-replication is asynchronous. Include firewall/private endpoint, identity, and application dependencies in the recovery design.

Managed Instance has its own failover-group configuration and prerequisites; do not assume the SQL Database procedure applies unchanged.

[Reference: SQL Database failover groups](https://learn.microsoft.com/en-us/azure/azure-sql/database/failover-group-sql-db)

## Worked elimination exercise

Requirement: migrate a SQL Server application with instance dependencies, minimize infrastructure maintenance, support recovery in another region, and preserve a recent historical restore point.

- First assess Managed Instance compatibility; SQL Database may require application changes.
- Choose a supported tier/size from measured workload demand, rather than assuming the highest tier is necessary.
- Design a supported cross-region failover group for continuity and separate backups for historical restore.
- Validate connection strings, private DNS, logins/identities, recovery targets, and recovery-region capacity.

[Reference: SQL product selection](https://learn.microsoft.com/en-us/azure/azure-sql/azure-sql-iaas-vs-paas-what-is-overview)
