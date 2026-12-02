# VNet peering and gateway transit

- Peering provides private backbone connectivity across regions, subscriptions and tenants with permissions and nonoverlapping address spaces.
- It is not transitive.
- Configure both directions and check Connected state.

| Setting | Meaning |
|---|---|
| Allow virtual network access | Permit direct peered traffic |
| Allow forwarded traffic | Permit forwarded packets from intermediary |
| Allow gateway transit | Share local gateway |
| Use remote gateways | Consume remote gateway |

- A spoke using a remote gateway cannot have its own gateway and can use only one remote gateway.
- To connect spokes through a firewall, configure routes in both directions and permit forwarded traffic.

## Example

- Hub 10.0.0.0/16 has VPN Gateway, spoke A 10.1.0.0/16 and spoke B 10.2.0.0/16.
- Enable gateway transit on hub-side peerings and use remote gateways on spoke-side peerings.
- Spokes reach on-premises through the shared gateway, but do not automatically gain direct spoke-to-spoke reachability.

```bash
az network vnet peering list -g rg-net --vnet-name vnet-hub -o table
```

- Site-to-site VPN connects networks using IPsec; point-to-site connects clients; ExpressRoute offers private circuit connectivity, not encryption by default.


## Figure

```mermaid
flowchart TD
  O[On-premises] <-->|VPN| H[Hub with gateway and firewall]
  H <-->|Peering| A[Spoke A]
  H <-->|Peering| B[Spoke B]
  A -.- X[No automatic transitive route]
  X -.- B
```

## Peering lifecycle

- Peering is configured in both directions; Connected indicates both sides are configured.
- Initiated indicates the reciprocal peering is not yet established.
- Peering traffic uses private addressing and the Microsoft backbone.
- Global peering connects different regions; transfer charges and service limitations may apply.
- When address spaces change, synchronize affected peerings.
- Peering does not automatically share private DNS zones or NSG rules.

## Topology comparison

| Pattern | Connectivity | Trade-off |
|---|---|---|
| Full mesh | Direct peerings between VNets | n(n-1)/2 bidirectional relationships |
| Hub and spoke | Each spoke peers with hub | Central inspection needs additional routing |
| Gateway transit | Spokes use shared gateway | Reduces gateway duplication |
| Virtual WAN | Managed transit hubs | Additional service cost; less central to AZ-104 |

```mermaid
flowchart TD
  A[Spoke A] <-->|Peering| H[Hub]
  B[Spoke B] <-->|Peering| H
  H --> G[VPN Gateway]
  G <-->|IPsec| O[On-premises]
```

## Troubleshooting scenario

- Spoke A reaches the hub but cannot reach spoke B.
- Check whether a direct peering exists or a transit appliance has been configured.
- If using an appliance, verify UDRs, forwarded traffic settings, firewall policy and return path.
- If on-premises routes are missing, verify hub gateway transit and spoke remote gateway settings.
- Verify effective routes on the source NIC before changing NSGs.

## Reference

https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview
