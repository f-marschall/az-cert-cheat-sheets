# System routes and UDRs

- Azure adds system routes for VNet address spaces, the internet default route, and reserved private ranges (next hop None unless overridden by appropriate routes).
- Peering, gateways and service endpoints add routes.

- Route selection generally uses longest prefix match, then UDR > BGP > system for equal prefixes.
- Azure has exceptions for preferred system routes associated with VNet, peering and service endpoints; service endpoint routes cannot be overridden by a route table.

| Prefix | Source | Next hop |
|---|---|---|
| 0.0.0.0/0 | UDR | Firewall |
| 10.0.0.0/8 | BGP | Gateway |
| 10.1.0.0/16 | System | Peering |
| 10.1.2.0/24 | UDR | NVA |

- 10.1.2.7 uses NVA; 10.1.5.7 uses peering; 8.8.8.8 uses firewall.
- Route tables attach to subnets.
- Next hop types include virtual appliance, virtual network gateway (supported VPN scenarios), virtual network, Internet and None.

## Example: force egress through firewall

```bash
az network route-table create -g rg-net -n rt-spoke
az network route-table route create -g rg-net --route-table-name rt-spoke -n default --address-prefix 0.0.0.0/0 --next-hop-type VirtualAppliance --next-hop-ip-address 10.0.2.4
az network vnet subnet update -g rg-net --vnet-name vnet-app -n app --route-table rt-spoke
```

- For VM-based NVAs enable NIC IP forwarding and OS forwarding.
- Ensure symmetric routes for stateful inspection.
- A default UDR does not override more specific peering routes.
- Inspect effective routes on NICs.


## Figure

```mermaid
flowchart LR
  V[VM in spoke] -->|0.0.0.0/0 UDR| F[Firewall 10.0.2.4]
  F --> I[Internet]
  V -->|More specific peering route| P[Peered VNet]
```

## Reference

https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview
