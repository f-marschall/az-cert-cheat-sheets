# Azure DNS and hybrid DNS

- Azure DNS hosts authoritative public zones; Azure Private DNS hosts private zones linked to VNets.
- Record types include A, AAAA, CNAME, TXT, MX, NS.
- Delegate public domains using registrar NS records.
- Private DNS registration links can register VM names; resolution links enable lookup.
- Custom DNS servers need appropriate forwarding.

- Azure-provided DNS uses virtual IP 168.63.129.16 within Azure.
- On-premises cannot directly use that address as its recursive resolver.
- DNS Private Resolver inbound endpoint receives on-premises queries; outbound endpoint plus forwarding ruleset resolves external/on-premises zones from linked VNets.

## Example

- Private endpoint zone privatelink.blob.core.windows.net holds A record account = 10.0.2.5.
- Link client VNet and resolver VNet as appropriate.
- On-premises DNS conditionally forwards service public DNS zone queries to inbound resolver, which can resolve private aliases.

```bash
az network private-dns link vnet create -g rg-net -z privatelink.blob.core.windows.net -n app-link -v <vnet-resource-id> -e false
nslookup account.blob.core.windows.net
```

- **Exam trap:** Peering does not automatically make private DNS zones resolvable; configure links or DNS forwarding.


## Figure

```mermaid
flowchart TD
  O[On-premises DNS] -->|Conditional forward| R[Private Resolver inbound]
  R --> Z[Private DNS zone]
  A[Azure VM] --> Z
  A --> F[Outbound resolver and ruleset]
  F --> O
```

## Record types

| Record | Purpose |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Alias to another hostname |
| MX | Mail server |
| TXT | Verification and text records |
| NS | Authoritative name server delegation |
| PTR | Reverse DNS mapping |

## Public DNS configuration

- Create a public zone for the domain.
- Copy Azure-assigned nameservers to the parent/registrar delegation.
- Create the required record sets and TTL values.
- Validate with a DNS query to authoritative nameservers and recursive resolvers.
- Creating a zone does not register a domain or change the registrar automatically.

## Private DNS configuration

- Create a private DNS zone and link client VNets for resolution.
- Enable auto-registration only where VM record registration is required.
- Link the hub resolver VNet to centrally hosted zones.
- With custom DNS, ensure conditional forwarding can reach the relevant Azure resolver.
- Peering and DNS resolution are separate functions.
- DNS caching and TTL can delay observed changes.

## Hybrid DNS direction

| Request origin | Destination | Component |
|---|---|---|
| On-premises | Azure private zones | Inbound resolver endpoint |
| Azure | On-premises domains | Outbound endpoint and forwarding ruleset |
| Azure VNet using Azure DNS | Linked private zone | Azure-provided DNS |

- Inbound/outbound resolver endpoints use dedicated delegated subnets.
- Private resolver avoids managing DNS forwarding VMs.
- Forward appropriate service public DNS suffixes for private endpoint resolution.
- Use original service hostnames in applications rather than hardcoding endpoint IPs.

## Exam scenario

- Spoke A resolves a storage private endpoint; spoke B does not.
- Check zone links and custom DNS configuration in both spokes.
- Do not assume another peering or a new storage account is required.

## Reference

https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview
