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

## VM provisioning and lifecycle

| Input / action | Check |
|---|---|
| Image and size | OS/runtime compatibility, architecture, VM family quota, zone availability |
| Network | NIC subnet, private/public IP, NSG, explicit outbound method |
| Storage | OS/data disks, caching, SKU compatibility, encryption |
| Identity | Managed identity and required target permissions |
| Operations | Boot diagnostics, patching, monitoring, backup |

- Reboot retains allocation. Guest shutdown can leave a VM stopped but allocated. Deallocation releases compute allocation and can affect dynamic addressing.
- Attaching a managed data disk does not initialize, partition, format, or mount it inside the OS.
- Extend disk capacity in Azure, then extend the guest partition/filesystem using the OS workflow.
- VM and disk limits both apply: a higher-throughput disk cannot exceed the VM's aggregate limit.
- Before resizing, check the available target sizes and whether deallocation is required; temporary storage contents are not durable.

## Disk encryption distinctions

| Mechanism | Coverage |
|---|---|
| Server-side encryption | Managed OS/data disks in Azure Storage; enabled by default |
| Disk encryption set | Customer-managed key configuration for supported managed disks |
| Encryption at host | Adds host-side protection, including temporary disks and disk caches |
| Azure Disk Encryption | Guest BitLocker/dm-crypt approach; scheduled to retire September 15, 2028 |

For encryption at host, verify supported VM sizes, subscription prerequisites, and incompatibilities. Existing VMs generally require deallocation before enabling the setting. Do not equate default disk encryption with encryption of every host cache or temporary disk.

[Disk encryption options](https://learn.microsoft.com/en-us/azure/virtual-machines/disk-encryption-overview) · [Encryption at host](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-enable-host-based-encryption-portal)

## Resource moves

- A resource group/subscription move changes management placement and resource IDs; it does not physically move a VM to another region.
- Cross-subscription ARM moves require supported resource types and subscriptions in the same Entra tenant.
- Validate dependencies, destination quotas, provider registration, locks, and service-specific restrictions.
- Review role assignments, scripts, monitoring, and integrations that reference old resource IDs.
- Regional relocation requires a supported relocation/redeployment process, such as Azure Resource Mover for supported workloads.

**Scenario:** Move a VM, NIC, and disks to a new subscription. Assess the entire dependency set and validate the move before selecting individual resources. Do not assume every connected resource can remain behind.

[Reference: resource moves](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription)

## VM Scale Sets operations

- An instance count is separate from the VM size; autoscale changes count according to configured rules.
- Select orchestration and upgrade behavior appropriate to the workload; do not assume all orchestration modes expose identical controls.
- Define minimum/default/maximum capacity, scale-out/scale-in signals, and cooldown periods.
- Health probes or application health reporting help prevent upgrading unhealthy application instances.
- Keep session and durable application state outside disposable instances.

## Container configuration and troubleshooting

| Symptom | Check |
|---|---|
| Image pull fails | Image/tag or digest, registry DNS/network, identity, repository permissions |
| Container repeatedly exits | Process exit code, logs, command, environment, startup dependencies |
| Container runs but cannot serve requests | Ingress setting, target port, listener address, probes |
| Queue worker never wakes from zero | Event scale rule, queue permissions, scale trigger configuration |
| Scale-out hits a ceiling | Maximum replicas, environment capacity, CPU/memory choices, quota |

- ACR stores images; runtime identities require suitable pull permissions. Classic registry RBAC commonly uses `AcrPull`; ABAC-enabled registries use the corresponding repository roles.
- Avoid using the registry admin credentials as the normal production identity.
- ACI container groups share lifecycle and networking; select CPU/memory and restart policy for the task. ACI is not a built-in HTTP autoscaling platform.
- Container Apps revisions contain deployment changes; replicas are running instances of a revision.
- Set min/max replicas and scaling rules. Zero replicas require a trigger capable of waking the workload; CPU/memory-only scaling cannot wake an app from zero.
- In multiple revision mode, explicit traffic weights support staged rollout.

[Registry authentication](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-authentication) · [Container Apps scaling](https://learn.microsoft.com/en-us/azure/container-apps/scale-app)

## App Service domain, TLS, and release workflow

1. Choose a plan with the required custom domain, slots, backup, and networking features.
2. Verify domain ownership and create the hostname binding.
3. Configure an appropriate A/alias record for an apex name or CNAME for a subdomain, with the required TXT verification record.
4. Add a supported certificate, bind it to the hostname, and configure HTTPS-only/minimum TLS as required.
5. Deploy to staging, configure slot-specific settings, validate, and swap when healthy.

- DNS ownership verification does not itself create an HTTPS certificate binding.
- SNI-based TLS permits shared IP hosting; clients must support SNI.
- Slots share plan capacity. A staging slot is not independent disaster-recovery infrastructure.
- Mark environment-specific connection strings/settings as slot settings where required.
- Custom backup needs a supported plan, storage access, schedule, and retention. Check what application data and external databases are actually included.
- Use [App Service networking](networking/10-app-service-networking.md) for private inbound access and outbound integration.

**Scenario:** A slot swap sends production traffic to an app using a test database. Check which connection settings were configured as slot-specific; rolling back code alone does not undo database changes.

[Reference: custom-domain TLS](https://learn.microsoft.com/en-us/azure/app-service/configure-ssl-bindings)

See [ARM and Bicep deployments](deployments.md) for template interpretation, conversion, deployment commands, and failure diagnosis.

## Reference

https://learn.microsoft.com/en-us/azure/virtual-machines/overview
