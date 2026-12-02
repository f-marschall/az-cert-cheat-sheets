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

## Reference

https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview
