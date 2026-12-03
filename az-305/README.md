# AZ-305: Azure Solutions Architect Expert

Exam-focused notes for **Designing Microsoft Azure Infrastructure Solutions**, with service comparisons, diagrams, scenarios, and exam traps. Match the design to business requirements, recovery objectives, security, cost, and operational effort.

## Certification and scope

- The Azure Solutions Architect Expert certification requires Azure Administrator Associate and AZ-305. Passing AZ-305 alone does not award the Expert certification.
- These notes follow the English exam skills measured from April 17, 2026; outline checked December 2, 2026.
- Use the [AZ-104 notes](../az-104/README.md) to review administration details.

| Exam domain | Weight | Notes |
|---|---|---|
| Identity, governance, and monitoring | 25–30% | [Identity and governance](identity-governance.md), [Monitoring](monitoring.md) |
| Data storage | 20–25% | [Data storage and integration](data-storage.md) |
| Business continuity | 15–20% | [Availability, backup, and disaster recovery](business-continuity.md) |
| Infrastructure | 30–35% | [Compute, applications, migrations, and networking](infrastructure/README.md) |

See the [coverage map and scenario exercises](coverage.md) for a review of the outline and the deeper decision notes.

## How to approach design questions

1. Extract hard constraints: compatibility, data residency, latency, downtime, and recovery targets.
2. Identify the failure scope: instance, zone, region, or accidental deletion.
3. Eliminate services or tiers that cannot meet those constraints.
4. Compare the remaining choices for cost, complexity, and administration.
5. Check dependencies: identity, DNS, networking, data replication, and monitoring.

The Well-Architected Framework evaluates workload quality across Reliability, Security, Cost Optimization, Operational Excellence, and Performance Efficiency. The Cloud Adoption Framework guides organizational adoption and landing zones.

**Example:** A managed web app with a strict regional recovery target needs more than a second web instance: examine database replication, traffic routing, secrets, and recovery procedures together.

## References

- [Certification requirements](https://learn.microsoft.com/en-us/credentials/certifications/azure-solutions-architect/)
- [Official exam study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305)
- [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/)
