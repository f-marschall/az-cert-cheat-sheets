# Design network solutions

## Connectivity, segmentation, and outbound access

| Requirement | Candidate |
|---|---|
| Private connectivity between virtual networks | VNet peering |
| Encrypted hybrid tunnel over the internet | Site-to-site VPN |
| Dedicated private hybrid connectivity | ExpressRoute |
| Managed connectivity across many branches and regions | Virtual WAN |
| Private IP access to a supported PaaS resource | Private Endpoint |
| Controlled outbound public IPs for subnet workloads | NAT Gateway |
| Central network inspection and filtering | Azure Firewall |
| Subnet/NIC traffic filtering | Network security groups |

- Use nonoverlapping address spaces and plan DNS resolution across hybrid and private endpoints.
- Peering is not automatically transitive; design transit through appropriate gateways or routing appliances.
- ExpressRoute private connectivity does not automatically provide end-to-end encryption.
- Private Endpoint access still requires correct DNS, routing, and service authorization.
- **Exam trap:** A private endpoint alone does not necessarily disable the service's public endpoint.

[Reference: Virtual Network](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)

## Load balancing and routing

| Service | Scope / layer | Typical requirement |
|---|---|---|
| Load Balancer | Regional L4; cross-region option for supported configurations | TCP/UDP distribution |
| Application Gateway | Regional L7 | HTTP host/path routing, TLS termination, optional WAF |
| Front Door | Global L7 | Global web routing, edge acceleration, optional WAF |
| Traffic Manager | Global DNS | DNS-based endpoint selection |

- Traffic Manager returns DNS answers; it does not proxy application traffic. DNS caching affects failover behavior.
- Match probes to application readiness, not merely an open port.
- Choose regional versus global routing and HTTP versus other protocols before selecting a service.
- WAF protects supported web traffic; it does not replace all network security controls.

[Reference: load balancing options](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/load-balancing-overview)

## Worked scenario

A global web application requires regional isolation, web attack filtering, and private database access. Evaluate Front Door with WAF, regional application backends, and Private Endpoints for data services. Validate origin access restrictions, service-tier support, and private DNS independently.

For low-latency traffic, colocate tightly coupled components, avoid unnecessary cross-region calls, and cache suitable content. Test the complete request path rather than assuming a faster circuit fixes application latency.

## Hybrid design and availability

| Requirement | Evaluate |
|---|---|
| Individual remote client reaches a VNet | Point-to-site VPN |
| Office network connects over encrypted public transport | Site-to-site VPN |
| Predictable private provider connectivity | ExpressRoute |
| Many branches with managed transit | Virtual WAN |
| Central shared network/security services | Hub-spoke topology |

- Active-active VPN designs require compatible on-premises devices, tunnels, and routing.
- A single ExpressRoute circuit's redundant links do not remove every shared location/provider risk. Evaluate diverse circuits/peering locations and an appropriate backup design.
- If encryption is required, use application TLS, supported IPsec-over-ExpressRoute designs, or MACsec on eligible ExpressRoute Direct links as appropriate. MACsec protects its link segment, not every end-to-end hop.
- Validate BGP route selection and failback; a backup link that never attracts the right routes is ineffective.

[VPN topologies](https://learn.microsoft.com/en-us/azure/vpn-gateway/design) · [ExpressRoute encryption](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-about-encryption)

## Security layers

| Mechanism | Role | Does not provide |
|---|---|---|
| NSG | Stateful traffic filtering at supported subnet/NIC scopes | HTTP payload inspection |
| Azure Firewall | Central policy, network/application filtering, supported inspection | Automatic routing of every flow through it |
| WAF | Supported HTTP attack protection | General-purpose non-HTTP filtering |
| DDoS Protection | Enhanced protection for supported public resources | Application authorization |
| Private Link | Private endpoint path to supported services | Automatic credentials or universal public-endpoint shutdown |

Plan both forward and return routing for stateful inspection. A default route to a firewall does not automatically override every more-specific peering/private route. For detailed packet-path reasoning, use the [AZ-104 routing examples](../../az-104/networking/02-routing.md).

[Reference: DDoS Protection](https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-protection-overview)

## DNS as part of the architecture

```mermaid
flowchart LR
  O[On-premises DNS] -->|Conditional forwarding| I[Private Resolver inbound endpoint]
  I --> P[Linked private DNS zones]
  V[Azure client] --> A[Azure DNS / forwarding ruleset]
  A -->|Outbound resolver| D[On-premises DNS zones]
```

Choose a consistent authority and forwarding model. Peering does not automatically link Private DNS zones. Private Endpoint clients normally use the service's original hostname so DNS and TLS continue to work together.

## Routing decision exercise

- Global HTTP application, edge acceleration, and WAF: evaluate Front Door.
- Regional private HTTP application requiring host/path routing: evaluate Application Gateway.
- Regional internal TCP service: evaluate internal Load Balancer.
- DNS-based selection across public endpoints with non-HTTP application traffic: evaluate Traffic Manager with suitable endpoint probes.

Combinations can be appropriate, but every hop adds cost, configuration, and a failure dependency. Select a second gateway only for a stated requirement.

[Reference: DNS Private Resolver](https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview)
