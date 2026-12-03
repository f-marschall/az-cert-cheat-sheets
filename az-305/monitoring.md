# Design logging and monitoring

| Need | Candidate |
|---|---|
| Numeric infrastructure signals | Azure Monitor metrics |
| Search and correlate logs with KQL | Log Analytics workspace |
| Application requests, failures, and dependencies | Application Insights |
| Azure resource management events | Activity log |
| Guest OS telemetry | Azure Monitor Agent with data collection rules |
| Notify or invoke an action after an alert | Action group |

## Collection and routing

```mermaid
flowchart LR
  R[Supported resource logs] --> D[Diagnostic settings]
  D --> W[Log Analytics]
  D --> E[Event Hubs: external consumers]
  D --> S[Storage: archive]
  V[VM guest] --> A[Monitor Agent and DCR]
  A --> W
  W --> Q[Log alert]
  Q --> G[Action group]
```

- Select categories, retention, and destinations deliberately; sending everything everywhere adds cost.
- Workspace design should account for data residency, access boundaries, retention, and cross-resource queries.
- Use metric alerts for numeric thresholds and log alerts for query-based conditions.
- **Exam trap:** Diagnostic settings do not automatically collect guest OS logs. Activity logs do not describe every application request.

## Worked scenario

Operations needs immediate failure investigation, an external analytics consumer, and an archive. Route supported resource logs to Log Analytics, Event Hubs, and Storage respectively; confirm category and destination support for each resource.

For application incidents, correlate failures and dependency latency rather than relying only on VM CPU. Define an actionable threshold and an owner for each alert.

## Workspace topology and access

| Design pressure | Consequence |
|---|---|
| Shared correlation and common operations | Favors consolidation where permitted |
| Different data residency requirements | May require separate regional workspaces |
| Strict administrative or tenant boundaries | May require separate workspaces/access models |
| Team needs only telemetry from its resources | Evaluate resource-context permissions |
| Different retention/cost requirements | First evaluate table-level controls before multiplying workspaces |

One workspace per subscription is not an automatic rule. Multiple workspaces increase cross-workspace query and administration complexity; one global workspace can violate residency or access requirements.

[Reference: workspace design](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/workspace-design)

## Retention and ingestion costs

- Choose retention based on investigation, operational, and compliance needs for each data category.
- Select supported table plans based on query frequency and feature needs; cheaper ingestion can impose query/alerting restrictions or query charges.
- Filter noisy data or transform supported streams before storage when appropriate. Do not discard evidence required for investigations.
- Sampling application telemetry reduces volume but changes how counts must be interpreted.
- A daily cap is not precise real-time spend enforcement and can create monitoring blind spots.
- Long retention alone does not make a log store immutable; use appropriate archival protection for a WORM requirement.

[Reference: Azure Monitor Logs](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-platform-logs)

## Observability design exercise

Define a user-facing success indicator, such as successful checkout latency, and trace the dependencies that can break it. Combine request traces, dependency failures, infrastructure metrics, and deployment events.

**Scenario:** CPU remains low while checkout timeouts increase. Database connections or an external dependency may be saturated; add application/dependency telemetry and alert on the user-impacting symptom. Scaling VMs solely from CPU would miss this failure.

Distinguish a dashboard, an alert condition, a notification destination, and an automated response. Each needs its own design and owner.

[Reference: Azure Monitor overview](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/overview)
