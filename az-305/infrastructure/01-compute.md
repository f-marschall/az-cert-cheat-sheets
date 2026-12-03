# Design compute solutions

| Requirement | Candidate |
|---|---|
| OS control, custom agents, or legacy software | Azure VMs |
| Horizontally scaled VM fleet | Virtual Machine Scale Sets |
| Managed web application or API hosting | App Service |
| Managed container apps with revisions and event-driven scaling | Container Apps |
| Kubernetes APIs and orchestration control | Azure Kubernetes Service (AKS) |
| Simple isolated container execution | Azure Container Instances |
| Trigger-driven code | Azure Functions |
| Large scheduled parallel compute jobs | Azure Batch |

- Begin with runtime, state, networking, scaling, and operational requirements.
- Prefer a managed platform when it satisfies compatibility and control requirements.
- Check execution duration, concurrency, cold starts, and networking against the selected Functions hosting plan.
- A container image does not automatically imply a requirement for Kubernetes.
- **Exam trap:** Autoscaling compute cannot fix a database bottleneck or a single shared session store.

## Worked scenarios

- A vendor product requires a custom Windows service and local OS configuration: evaluate VMs before managed web hosting.
- A team needs container revisions and HTTP scaling without managing Kubernetes: evaluate Container Apps.
- Thousands of independent simulation tasks must run in parallel: evaluate Batch, task partitioning, and shared input/output storage.

## Availability and cost questions

1. Can instances be replaced without losing state?
2. Can the selected tier distribute across zones?
3. What is the minimum warm capacity needed for latency and recovery?
4. Are interruptible tasks suitable for Spot capacity?
5. What operational burden remains with the team?

## Design the components around the runtime

| Component | Questions to resolve |
|---|---|
| Entry point | Public/private ingress, protocol, health probes, TLS termination |
| State | Where files, sessions, and durable records survive replacement |
| Scaling signal | CPU, concurrency, queue depth, or another demand indicator |
| Identity | How the runtime authenticates to storage, databases, and registries |
| Delivery | How images/code/configuration roll out and roll back |
| Recovery | How instances, zones, and regions are replaced or failed over |

**Example:** An image-processing worker should scale from backlog and processing time, store outputs durably, and tolerate duplicate delivery. Scaling from inbound HTTP requests alone may be irrelevant because work arrives through a queue.

## Containers and serverless tradeoffs

- AKS is appropriate when Kubernetes control and ecosystem features are requirements; budget for cluster/node lifecycle and workload operations.
- Container Apps reduces platform management but exposes a different control surface; verify required networking, runtime features, and scale triggers.
- App Service suits supported web hosting without designing a Kubernetes cluster. Select plan isolation and networking to meet the application requirement.
- Functions trigger-driven execution still needs a hosting plan whose duration, concurrency, networking, and warm capacity fit the workload.
- Durable Functions can coordinate stateful function workflows; long-running business processes still need retries, timeouts, and external-effect handling.

## Batch and interruptible capacity

An Azure Batch design includes a pool of compute nodes, jobs/tasks, images/software dependencies, input/output storage, and a scheduling/scaling policy. Scale the pool for queued work and consider data transfer and licensing bottlenecks.

Spot capacity can be evicted and provides no continuity guarantee. Use it for retryable tasks with checkpoints; keep critical control services and nonrepeatable state on suitable durable infrastructure. A low maximum price does not guarantee capacity is available.

**Scenario:** Rendering tasks take two hours and tolerate retry. Store intermediate checkpoints and outputs outside each node, then evaluate Spot nodes to reduce cost. A single uncheckpointed task with a hard completion deadline is a poor match.

## References

- [Compute selection](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree)
- [Azure Batch](https://learn.microsoft.com/en-us/azure/batch/batch-technical-overview)
- [Spot VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms)
- [Functions hosting options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale)
