# NSGs, ASGs and effective security rules

- NSGs are stateful L3/L4 filters.
- Rules contain priority (100–4096 custom), direction, source/destination, protocol, ports and allow/deny.
- Lowest priority number wins within each NSG.

| Priority | Inbound default | Outbound default |
|---|---|---|
| 65000 | AllowVNetInBound | AllowVNetOutBound |
| 65001 | AllowAzureLoadBalancerInBound | AllowInternetOutBound |
| 65500 | DenyAllInBound | DenyAllOutBound |

- Inbound: subnet NSG then NIC NSG.
- Outbound: NIC then subnet.
- Both must allow.
- Return traffic for established allowed flows needs no separate rule.
- Rule changes affect new flows; existing flows may persist.
- ASGs group NICs within a VNet; service tags represent Microsoft-managed address groups.

## Example

- Permit HTTPS to web ASG at priority 100, deny other unwanted inbound traffic at a later custom priority.
- If NIC NSG denies 443, subnet allow alone is insufficient.

```bash
az network nsg rule create -g rg-net --nsg-name nsg-web -n allow-https --priority 100 --direction Inbound --access Allow --protocol Tcp --source-address-prefixes Internet --destination-port-ranges 443
az network nic list-effective-nsg -g rg-net -n nic-web
```

- **Exam trap:** NSGs do not create routes or translate addresses.
- AzureLoadBalancer service tag is for infrastructure health probes, not arbitrary client traffic.


## Figure

```mermaid
flowchart TD
  I[Inbound packet] --> S{Subnet NSG allows?}
  S -->|Yes| N{NIC NSG allows?}
  N -->|Yes| V[VM]
  S -->|No| D[Drop]
  N -->|No| D
```

## Reference

https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
