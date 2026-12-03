# Design business continuity

## Recovery objectives

| Term | Design question |
|---|---|
| RPO | How much recent data can be lost? |
| RTO | How long can recovery take? |
| High availability | How does the workload continue through expected component failures? |
| Disaster recovery | How does the workload recover from a major outage? |
| Backup | How do we restore an earlier data state? |

## Choose the failure scope

| Failure | Design response |
|---|---|
| One application instance | Multiple healthy instances and load balancing |
| One availability zone | Supported zone-redundant services or instances distributed across zones |
| Entire region | Secondary-region deployment, data replication, and traffic failover |
| Accidental deletion or corruption | Tested historical restore points |

Recovery targets apply to the complete workload. Include DNS, identity, network connectivity, configuration, and data dependencies. More replication usually increases cost and does not remove the need for backups.

```mermaid
flowchart LR
  U[Users] --> T[Global traffic routing]
  T --> A[Primary region application]
  T -.-> B[Recovery region application]
  A --> D[Primary data]
  D -.->|Replication| E[Secondary data]
  B --> E
```

The diagram assumes a separately designed data failover process; traffic routing alone does not promote a database.

[Reference: disaster recovery strategy](https://learn.microsoft.com/en-us/azure/well-architected/reliability/disaster-recovery)

## Workload recovery choices

| Workload / objective | Candidate |
|---|---|
| Restore Azure VMs from recovery points | Azure Backup |
| Replicate and orchestrate failover of supported VMs | Azure Site Recovery |
| Recover SQL Database to an earlier time | Automated backups and point-in-time restore |
| Retain SQL backups for extended periods | Long-term retention where supported |
| Cross-region SQL continuity | Active geo-replication or failover groups, depending on product |
| Restore deleted or overwritten objects | Suitable Blob soft delete, versioning, and backup features |

- Match Recovery Services vault versus Backup vault to the supported workload.
- Assess application-consistent recovery and database-native backup requirements.
- Use supported vault immutability and soft delete controls to protect recovery points.
- Plan recovery-region capacity and service availability before a disaster.
- **Exam trap:** An availability set does not protect against a regional failure. Site Recovery is not a replacement for historical backups.

## Worked scenario

A VM application must lose at most 15 minutes of data and resume within one hour. Evaluate replication against the RPO, then rehearse the entire recovery sequence against the RTO. A daily backup by itself cannot meet the data-loss target.

Test recovery in an isolated environment, verify application behavior, and document failback. Measure the result rather than assuming a service feature guarantees the business objective.

## Recovery strategy tradeoffs

| Strategy | Recovery work after disaster | Relative running cost |
|---|---|---|
| Backup and redeploy | Rebuild infrastructure, restore data, validate, route traffic | Lower standing compute cost; longer recovery |
| Pilot light | Start/expand application components around a minimal prepared foundation | Some ongoing cost; recovery still involves provisioning |
| Warm standby | Scale up and activate an already running reduced deployment | Higher standing cost; less provisioning during recovery |
| Active-active | Route around failed deployment and reconcile state as designed | Highest coordination/consistency complexity |

These are architectural patterns, not guaranteed RTO values. Demonstrate that provisioning, restore throughput, application startup, DNS, and validation fit the actual target.

**Example:** Restoring 4 TB at a measured 200 MB/s takes roughly 5.6 hours before application validation. A one-hour RTO cannot rely solely on that restore path; evaluate prepared replicas or a different recovery design.

## Availability arithmetic

- An SLI measures observed behavior, an SLO is the target, and an SLA is the contractual commitment with its conditions.
- For an illustrative serial path of independent components, multiply availability: `0.999 × 0.999 = 0.998001`, approximately 99.80%.
- For independent redundant alternatives that each satisfy the whole dependency, `1 - (1-A) × (1-B)` models combined availability.
- Shared regions, identity, network, deployment bugs, or data stores break independence assumptions. Do not treat arithmetic as proof of the real system SLA.
- A 99.9% monthly target allows roughly 43.2 minutes of unavailability in a 30-day month; measure the user journey, not only individual service uptime.

[Reference: reliability targets](https://learn.microsoft.com/en-us/azure/well-architected/reliability/metrics)

## Availability by data model

| Data service | Availability decision | Separate recovery decision |
|---|---|---|
| Azure SQL | Supported local/zone redundancy plus regional replica topology | PITR, long-term retention, regional recovery |
| Cosmos DB | Zones, regions, write topology, consistency, client failover | Backup mode and historical restore |
| Blob Storage | Appropriate LRS/ZRS/GRS/GZRS model | Versioning, soft delete, supported backup, immutability |
| File service | Supported zone/region strategy and client connectivity | Share snapshots, backup, file restore |

Account failover and read-only secondary access are different. A read-access geo-redundant storage endpoint can serve eligible reads before failover, but the application must be designed to use it and tolerate lag.

## Recovery plan review

1. Define who declares a disaster and who can approve a failover with possible data loss.
2. Verify recovery-region capacity and dependencies, including usable keys and certificates.
3. Recover/promote data services before dependent application tiers as required.
4. Validate business operations, then shift traffic and monitor health.
5. Reestablish protection and plan failback without creating conflicting writers.

Keep backups protected from the same credentials or mistakes that can damage production. Test both region failure and logical corruption; the latter can remain present in a healthy replica.

## References

- [Azure Backup](https://learn.microsoft.com/en-us/azure/backup/backup-overview)
- [Azure Site Recovery](https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-overview)
- [SQL Database business continuity](https://learn.microsoft.com/en-us/azure/azure-sql/database/business-continuity-high-availability-disaster-recover-hadr-overview)
