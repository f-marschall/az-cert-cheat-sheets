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

## Reference

https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/overview
