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

## Reference

https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview
