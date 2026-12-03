# Design migrations

## Assess before selecting a target

1. Inventory servers, applications, databases, identities, and dependencies.
2. Measure actual utilization and identify compatibility blockers.
3. Establish downtime limits, residency, recovery targets, and expected costs.
4. Choose a migration strategy and group dependent components into waves.
5. Validate a pilot, rehearse cutover, and define rollback criteria.

| Strategy | Typical trigger |
|---|---|
| Rehost | Move quickly with limited application changes |
| Replatform | Adopt a managed platform with focused changes |
| Refactor / rearchitect | Change application design to meet new requirements |
| Replace, retain, or retire | Existing workload does not justify a direct migration |

Use the Cloud Adoption Framework for adoption planning and landing-zone readiness. Azure Catalyst, formerly Azure Migrate, supports discovery, assessment, and migration planning/execution; older study material may use Azure Migrate throughout.

[Reference: Azure Catalyst / Azure Migrate](https://learn.microsoft.com/en-us/azure/migrate/migrate-services-overview)

## Match the transfer to the workload

| Requirement | Candidate / consideration |
|---|---|
| Server discovery, sizing, and dependency assessment | Azure migration assessment tools |
| Minimal-change server move | Supported replication-based VM migration |
| Move SQL workloads | Assess compatibility and choose target-specific database migration tooling |
| Copy objects over available network bandwidth | AzCopy |
| Physical transfer when supported and network transfer is impractical | Azure Data Box |
| Ongoing hybrid file access and local caching | Azure File Sync |

- Online database migration can reduce downtime but still requires a planned cutover and validation.
- Estimate transfer time from data size and effective bandwidth; allow for ongoing changes and retries.
- Check dependencies such as DNS, firewall rules, certificates, licensing, and service accounts.
- **Exam trap:** A successful server boot does not prove that the application and its dependencies migrated successfully.

## Worked scenario

A legacy application must move quickly but depends on SQL instance features. Assess the application for VM rehosting and the database for Managed Instance compatibility. If required features are unsupported, evaluate SQL Server on VMs instead of assuming every SQL workload fits SQL Database.

Before final cutover, verify transactions, integrations, monitoring, backups, and rollback. Decommission source systems only after acceptance and required retention.

## Landing-zone prerequisites

Before moving workloads, establish subscriptions, policy guardrails, network/address ranges, hybrid DNS, identity, logging, and recovery ownership. A migration factory can reuse these foundations across waves instead of rebuilding them for each server.

## Database cutover choices

| Pattern | Downtime implication | Key validation |
|---|---|---|
| Offline backup/export and restore/import | Application stays stopped for transfer and validation | Restore duration, compatibility, data completeness |
| Initial load plus continuous changes | Smaller final outage, with more replication complexity | Replication lag, supported objects, final synchronization |
| Native engine replication/log shipping where supported | Depends on setup and cutover sequence | Engine versions, log chain, roles, permissions |

Database migration tools have source/target/version constraints. Choose a currently supported path for the exact engine pair; a generic server replication tool does not automatically provide a transactionally consistent database migration.

## Cutover runbook example

1. Complete initial copy and test the destination without redirecting production users.
2. Rehearse validation, estimate final downtime, and agree rollback triggers.
3. Freeze source writes or use the chosen supported consistency mechanism.
4. Apply final changes and verify expected replication completion/data checks.
5. Switch application connections, credentials, DNS, or routing as required.
6. Validate end-to-end business transactions and monitor error/latency changes.
7. Release the source only after acceptance and required retention.

Rollback becomes harder after new writes reach the destination: define how they are preserved or reconciled before reversing traffic. Lowering a DNS TTL does not make every client immediately reconnect.

**Transfer estimate:** A 10 TB dataset over an effective 100 Mbps link needs about 9.3 days of uninterrupted transfer, before protocol overhead and ongoing source changes. Compare online transfer with supported offline shipping and a final delta strategy.

## References

- [Cloud Adoption Framework](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/)
- [AzCopy](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10)
- [Data Box overview](https://learn.microsoft.com/en-us/azure/databox/data-box-overview)
