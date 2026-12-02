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

## System routes in detail

| Destination | Typical next hop |
|---|---|
| VNet address space | Virtual network |
| Peered VNet address space | Virtual network peering |
| 0.0.0.0/0 | Internet |
| 10.0.0.0/8 | None unless covered by a usable route |
| 172.16.0.0/12 | None unless covered by a usable route |
| 192.168.0.0/16 | None unless covered by a usable route |
| 100.64.0.0/10 | None unless covered by a usable route |

- The Internet next hop does not automatically provide source NAT.
- Route propagation from a gateway can be disabled on a route table where supported.
- A subnet can have one route table; the same table can be associated with multiple subnets.
- Effective routes combine system, user-defined and propagated routes.

## Route selection worked examples

| Matching routes | Selected route | Reason |
|---|---|---|
| UDR /0 and peering /16 | Peering /16 | More specific |
| System /24 and UDR /24 | UDR /24 | Same prefix, UDR priority |
| BGP /16 and UDR /8 | BGP /16 | More specific in ordinary routing |
| Peering /16 and BGP /24 for same destination | Peering | Preferred Azure system route exception |
| Service endpoint route and conflicting UDR | Service endpoint | Cannot override service endpoint route |

## Centralized inspection

```mermaid
flowchart LR
  A[Spoke A 10.1.0.0/16] -->|UDR 10.2.0.0/16| F[Hub firewall]
  F --> B[Spoke B 10.2.0.0/16]
  B -->|UDR 10.1.0.0/16| F
  F --> A
```

- Configure forward and return routing for stateful appliances.
- Permit forwarded traffic on relevant peerings.
- A route with next hop None discards matching traffic.
- Do not assume a firewall UDR automatically intercepts traffic to every private endpoint or peered network.
- Troubleshoot using effective routes, Network Watcher Next Hop and appliance logs.

## Reference

https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview
