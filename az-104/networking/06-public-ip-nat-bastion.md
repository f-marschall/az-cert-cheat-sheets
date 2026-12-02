# Public IP, NAT Gateway and Bastion

- Standard public IPs are static and secure by default for supported resources; inbound access requires appropriate security rules.
- Use explicit outbound connectivity rather than relying on implicit default outbound access.

| Service | Function |
|---|---|
| Public IP on NIC | Direct public address for VM |
| NAT Gateway | Subnet-level outbound SNAT |
| Public Load Balancer | Inbound distribution; configurable outbound rules |
| Azure Firewall | Inspection and controlled egress |
| Bastion | Managed SSH/RDP access to private VMs |

- NAT Gateway uses configured public IPs/prefixes, does not allow unsolicited inbound connections, and is not a firewall.
- A UDR directing traffic to an NVA/gateway can bypass subnet NAT for that traffic.

## Example

- Associate a NAT Gateway with an application subnet to provide predictable egress addresses.
- For administrator access, deploy Bastion (dedicated subnet for applicable SKUs) and allow required RDP/SSH from Bastion subnet rather than internet.
- VM needs no public IP.

```bash
az network vnet subnet update -g rg-net --vnet-name vnet-app -n app --nat-gateway nat-app
```

- **Exam trap:** NAT Gateway is outbound only; Bastion does not replace NSGs.


## Figure

```mermaid
flowchart LR
  U[Administrator] --> B[Bastion]
  B --> V[VM private IP]
  V --> N[NAT Gateway]
  N --> I[Internet]
```

## Inbound versus outbound

| Mechanism | Inbound | Outbound |
|---|---|---|
| NIC public IP | Supported with NSG allow | Supported |
| NAT Gateway | No unsolicited inbound | Explicit SNAT |
| Public Standard Load Balancer | Load balancing / NAT rules | Explicit outbound rule |
| Azure Firewall | DNAT when configured | SNAT and filtering |
| Bastion | Managed administrative session | Not general workload egress |

- Standard public IPs require explicit network security permissions for supported inbound scenarios.
- Use explicit outbound methods for private subnets.
- NAT Gateway is associated with a subnet rather than a single VM.
- NAT Gateway supplies scalable SNAT ports; monitor connection usage and failures.
- NAT Gateway does not give each VM a dedicated public IP.
- For internet-bound traffic using the Internet next hop, NAT Gateway normally takes precedence over VM public IP and load balancer outbound methods.
- Routes through an appliance or gateway can redirect traffic away from NAT Gateway.

## Bastion checklist

- Choose a supported Bastion SKU for required browser/native-client capabilities.
- Dedicated deployments generally require AzureBastionSubnet /26 or larger.
- Target VM needs a private address and permitted SSH/RDP from Bastion.
- Do not expose VM SSH/RDP directly to the internet solely for Bastion.
- If a dedicated Bastion subnet has an NSG, configure all required platform rules, not just 443.
- Authenticate to the VM using a supported method.

## Practice

- 200 private VMs need the same allowlisted outbound address: NAT Gateway with an appropriate public IP.
- Administrators need RDP without exposing public 3389: Azure Bastion.
- All HTTPS egress must be inspected: firewall/NVA with appropriate routing, not NAT Gateway alone.

## Reference

https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview
