# Azure compute

## Virtual machines

| Feature | Use |
|---|---|
| Availability set | Fault/update domain separation within a region |
| Availability zones | Separate datacenter zones |
| VM scale set | Manage and scale VM instances |
| Managed disk | Persistent OS/data storage |
| Temporary disk | Nonpersistent local storage |
| Azure Compute Gallery | Share/version VM images |

- Resizing may require deallocation.
- Stopping inside the OS does not necessarily stop compute billing; deallocation does.
- Disk and other resource charges can continue.
- VM extensions perform post-deployment configuration.
- Understand disk SKU choices, encryption, VM moves and backup.

## Deployment and containers

- ARM/Bicep declaratively deploy resources; incremental mode does not delete unrelated existing resources.
- Use what-if before deployment.
- Azure Container Registry stores images; ACI runs containers without managing VMs; Container Apps adds managed revisions, ingress and scaling.
- Understand App Service plans, deployment slots, custom domains, TLS, scaling and backups.
- Scale up changes instance size; scale out adds instances.
- Slot swaps exchange application content and swappable configuration; sticky settings stay with the slot.

## Example

- Deploy a Bicep template to an existing resource group:

```bash
az deployment group what-if -g rg-app -f main.bicep
az deployment group create -g rg-app -f main.bicep
```

- **Exam trap:** Apps in the same App Service plan share compute capacity.
- VNet Integration is outbound, not private inbound access.


## Figure

```mermaid
flowchart TD
  LB[Load balancer] --> A[VM zone 1]
  LB --> B[VM zone 2]
  LB --> C[VM zone 3]
  P[App Service plan] --> S[Production slot]
  P --> T[Staging slot]
  T <-->|Swap| S
```

## VM availability and scaling

| Mechanism | Protects against | Scaling |
|---|---|---|
| Availability set | Fault/update domain events | Manual |
| Availability zones | Zone failure when workload is distributed | Manual or scale set |
| VM scale set | Instance failures with suitable configuration | Manual or autoscale |

- Availability does not imply backups or regional disaster recovery.
- Availability sets and zonal placement are deployment choices; changing placement may require recreation.
- Autoscale uses supported metrics or schedules with minimum, maximum and default capacity.
- VM size availability depends on region, zone, quota and hardware requirements.
- Managed disks persist after deallocation; disk costs can continue.

## Disk and deployment selection

| Disk type | Typical use |
|---|---|
| Standard HDD | Low-cost infrequent workloads |
| Standard SSD | Light general workloads |
| Premium SSD | Performance-sensitive workloads |
| Premium SSD v2 / Ultra | Supported demanding data-disk workloads |

- Choose disk based on IOPS, throughput, latency, capacity and VM limits.
- ARM/Bicep resources can reference parameters, variables, outputs and dependencies.
- Incremental deployments retain unrelated resources but can reset omitted properties on redeployed resources to defaults.
- What-if previews changes but does not guarantee deployment success.

## Container services

| Service | Responsibility |
|---|---|
| ACR | Store and distribute container images |
| ACI | Run individual container groups |
| Container Apps | Managed application hosting, revisions and scaling |

- Configure registry access using appropriate roles/identity.
- Container Apps ingress can be internal or external.
- Revisions support deployment versioning and traffic distribution.
- ACI is useful for short-lived or simple container workloads without orchestration management.

## App Service plans and slots

- Apps in a plan share its underlying compute capacity.
- Scale up changes pricing tier or instance size.
- Scale out changes instance count.
- Custom domains require DNS verification and TLS configuration for HTTPS.
- Deployment slots require supported tiers; slot-specific settings remain with their slots.
- Backups require supported plans and storage/configuration.
- Warm staging slot and validate before swapping.

```mermaid
flowchart LR
  U[Users] --> P[Production slot]
  D[Deployment] --> S[Staging slot]
  S <-->|Swap| P
  P --> C[Shared App Service plan]
  S --> C
```

## Reference

https://learn.microsoft.com/en-us/azure/virtual-machines/overview
