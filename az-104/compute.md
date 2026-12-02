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

## Reference

https://learn.microsoft.com/en-us/azure/virtual-machines/overview
