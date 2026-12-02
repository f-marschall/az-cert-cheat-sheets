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

## Reference

https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview
