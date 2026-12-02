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

## Rule anatomy

| Field | Example |
|---|---|
| Priority | 100 |
| Direction | Inbound |
| Source | Internet service tag |
| Source port | * |
| Destination | Web ASG |
| Destination port | 443 |
| Protocol | TCP |
| Action | Allow |

- Lower numerical priority wins within the same NSG and direction.
- Custom priorities must be between 100 and 4096.
- Source ports are usually ephemeral client ports; use wildcard unless a specific requirement exists.
- Rules can use CIDR ranges, service tags and supported application security groups.
- Service tags represent maintained IP ranges, not authentication or application identities.
- NSGs cannot filter based on HTTP paths, URLs or TLS contents.

## Worked two-tier security example

| NSG | Priority | Source | Destination | Port | Action |
|---|---:|---|---|---|---|
| Web | 100 | Internet | Web ASG | 443 | Allow |
| App | 100 | Web ASG | App ASG | 8443 | Allow |
| App | 200 | VirtualNetwork | App ASG | Any | Deny |
| Database | 100 | App ASG | DB ASG | 1433 | Allow |
| Database | 200 | VirtualNetwork | DB ASG | Any | Deny |

- Custom denies override default AllowVNetInBound.
- The example assumes inbound NSGs scoped to each tier and no conflicting outbound or NIC rules.
- ASGs simplify rules when VM IP addresses change.
- Public inbound access still requires a public connectivity mechanism.

## Stateful connection example

```mermaid
sequenceDiagram
  participant C as Client 10.0.1.4
  participant N as NSG
  participant S as Server 10.0.2.4
  C->>N: TCP source 51000 destination 443
  N->>S: Allowed new connection
  S-->>N: TCP source 443 destination 51000
  N-->>C: Established return traffic allowed
```

## Exam scenarios

- Subnet NSG allows 443 at priority 100, NIC NSG denies 443 at priority 4000: denied; priorities are not compared across NSGs.
- Outbound HTTPS is allowed: no separate inbound rule is needed for established response packets.
- A deny rule is added while an SSH session is active: existing session may persist; test a new connection.
- Default VNet access is too broad: add targeted allows and an explicit deny before the defaults.

## Reference

https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
