# Monitoring and maintenance

## Monitoring

| Service | Purpose |
|---|---|
| Azure Monitor metrics | Numeric time series |
| Activity log | Subscription-level control-plane events |
| Resource logs | Service-specific operations |
| Log Analytics workspace | Central log storage and KQL |
| Application Insights | Application telemetry |
| Action group | Alert notifications/actions |
| Data collection rule | Configure supported telemetry collection |

- Diagnostic settings route supported resource logs and metrics to destinations such as Log Analytics, Event Hubs or Storage.
- Azure Monitor Agent uses data collection rules for supported VM guest data.

## Example KQL

```kusto
AzureActivity
| where TimeGenerated > ago(24h)
| where ActivityStatusValue == "Failure"
| summarize Failures=count() by ResourceGroup
```

## Backup and disaster recovery

- Recovery Services vault supports Azure VM backup and Azure Site Recovery.
- Backup vault supports selected newer backup workloads.
- Backup provides recovery points; Site Recovery orchestrates replication and failover.
- RPO measures tolerable data loss; RTO measures tolerable downtime.
- Understand backup policies, restore options, soft delete and alerts.
- Use a test failover to validate disaster recovery.

- **Exam trap:** Activity log is not a VM guest OS log.
- Diagnostic settings do not automatically collect every guest event.


## Figure

```mermaid
flowchart LR
  R[Azure resources] --> D[Diagnostic settings]
  V[VM guest] --> A[Azure Monitor Agent and DCR]
  D --> W[Log Analytics]
  A --> W
  W --> Q[Log alert]
  Q --> G[Action group]
```

## Alert types and processing

| Feature | Use |
|---|---|
| Metric alert | Threshold on numeric signals |
| Log search alert | KQL result-based condition |
| Activity log alert | Control-plane event |
| Action group | Notification or automated action |
| Alert processing rule | Suppress or modify notification routing |

- Diagnostic settings select supported categories and destinations per resource.
- Activity logs are collected by default; configure export for longer retention or central analysis.
- Guest OS telemetry requires appropriate collection configuration.
- Azure Monitor Insights offers workload-focused monitoring views.
- Action groups can invoke webhooks, email and other supported actions; they do not define the alert condition.

## KQL examples

```kusto
Heartbeat
| summarize LastSeen=max(TimeGenerated) by Computer
| order by LastSeen asc
```

```kusto
AzureActivity
| where TimeGenerated > ago(7d)
| summarize Count=count() by OperationNameValue
| order by Count desc
```

- Tables depend on enabled collection and workspace schema.
- Use where for filtering, project for columns, summarize for aggregation and bin for time buckets.

## Backup versus Site Recovery

| Requirement | Solution |
|---|---|
| Restore deleted or corrupted VM data | Azure Backup |
| Restore a specific recovery point | Azure Backup |
| Orchestrate VM failover to secondary region | Azure Site Recovery |
| Validate disaster recovery without planned outage | Test failover |
| Return workload after disaster | Reprotect and failback workflow |

- Recovery Services vault and Backup vault serve different supported workloads.
- Backup policy determines schedule and retention; restore options depend on workload.
- Vault soft delete and immutability help protect backup data.
- Site Recovery replicates workloads but is not a replacement for backup.
- RPO concerns data loss; RTO concerns time to resume service.
- Monitor backup jobs, replication health and alerts; test restore regularly.

## Worked recovery scenario

- Requirement: recover yesterday's database state after accidental deletion.
- Answer: restore from a suitable backup or application recovery mechanism.
- Requirement: primary region unavailable and VM workloads must resume in secondary region.
- Answer: Site Recovery configured before failure, with tested network and failover plans.

## Metrics and collection configuration

| Decision | Operational effect |
|---|---|
| Time range | Which time window is examined |
| Aggregation | Average, maximum, sum, or count can tell different stories |
| Time grain | Resolution of each plotted/aggregated point |
| Dimension split | Separate instances, operations, or response classes |
| Collection destination | Where the expected table or metric will exist |

For a CPU spike, a long-window average can hide a short peak; inspect maximum and a smaller time grain. For Storage, compare availability, transactions, response types, and latency rather than treating every failed request as an outage.

Azure Monitor Agent collection workflow:

1. Install the supported agent and configure its identity/prerequisites.
2. Create a DCR selecting guest sources, transformations where supported, and destinations.
3. Associate the rule with target machines.
4. Verify network access and incoming records in the intended workspace.

The agent being installed is not proof that the right DCR is associated. VM Insights and other Insights experiences need their own supported onboarding/collection. Network Watcher tools complement platform telemetry; see [network troubleshooting](networking/09-network-watcher.md).

[Reference: Azure Monitor Agent](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-overview)

## Query interpretation exercise

```kusto
AzureActivity
| where TimeGenerated > ago(24h)
| where ActivityStatusValue == "Failure"
| summarize Failures=count() by ResourceGroup, bin(TimeGenerated, 1h)
| order by TimeGenerated desc
```

This counts failed control-plane events per resource group and hourly bucket; it does not count application HTTP 500 responses. If no rows appear, check workspace, exported activity logs, time range, and actual column values before declaring the environment healthy.

## Alert rules versus notification processing

- An alert rule has scope, signal/condition, evaluation behavior, severity, and actions.
- An action group defines recipients/integrations and can be reused.
- An alert processing rule can suppress actions or add action groups for matching fired alerts, including a scheduled maintenance window.
- Suppressing notifications does not stop the original alert evaluation or erase the alert record.
- Test the intended recipient path; an active alert with no email can be a notification configuration problem.

[Reference: alert processing rules](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-processing-rules)

## Vault and policy implementation

| Vault | Typical supported workload examples |
|---|---|
| Recovery Services vault | Azure VMs, supported SQL/SAP workloads in VMs, Site Recovery |
| Backup vault | Supported disk, blob, and other newer Azure Backup workloads |

Use the workload support matrix; the vaults are not interchangeable. Select region, redundancy, protection settings, and recovery requirements before onboarding workloads. A backup policy defines schedules and retention, while the protected item's jobs confirm whether recovery points actually exist.

## VM restore choices

| Goal | Restore path |
|---|---|
| Recover a whole machine alongside the original | Create a new VM from an eligible recovery point |
| Assemble a VM manually or customize recovery | Restore disks |
| Revert an existing supported VM | Replace disks, subject to supported configurations |
| Recover selected files | File recovery where supported |
| Recover through regional outage | Preconfigured supported cross-region recovery capability |

Check recovery point consistency, target permissions, networking, and disk encryption dependencies. A restore job completing successfully is followed by OS/application validation.

[Reference: Azure VM restore](https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-restore-vms)

## Site Recovery failover sequence

1. Configure replication, target settings, network mappings, and recovery order before an outage.
2. Check replication health and recovery point freshness.
3. Run a test failover into an isolated recovery network; validate and clean it up.
4. For a real event, select an appropriate recovery point and execute the failover workflow.
5. Validate applications and routing, then commit as required by the workflow.
6. Reprotect in the reverse direction before planning failback.

Recovery plans group and order machines and can include automation/manual steps. They do not automatically supply missing target DNS or application credentials.

Monitor failed jobs, protection status, missed backup points, and replication health. Configure supported reports and diagnostic destinations; a dashboard alone is not an alerting strategy.

[Reference: disaster recovery drill](https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-tutorial-dr-drill)

## Reference

https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/overview
