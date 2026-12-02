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

## Reference

https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/overview
