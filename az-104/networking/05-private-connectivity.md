# Private endpoints and service endpoints

| Feature | Service endpoint | Private endpoint |
|---|---|---|
| Destination | Public service IP | Private VNet IP |
| Mechanism | Subnet identity to PaaS | Private Link NIC |
| Direct on-premises access | No | Yes via private connectivity |
| DNS change | Usually no | Typically private DNS |
| Endpoint charge | No | Yes |

- Service endpoints use the Azure backbone and require service firewall configuration.
- Private endpoints target a particular service subresource (for storage, blob/file/etc.).
- Configure approval, private DNS zone and VNet links.
- Separately disable public access when required.
- Authentication remains necessary.

## Example

- Storage blob private endpoint 10.0.2.5.
- Link privatelink.blob.core.windows.net zone to client VNet.
- Resolve normal hostname account.blob.core.windows.net to private IP through DNS alias.
- Test with nslookup and authorized data-plane request.

```bash
nslookup account.blob.core.windows.net
az storage blob list --account-name <account> --container-name <container> --auth-mode login
```

- If public resolution appears, check zone links and custom DNS forwarding before changing NSGs.
- For private endpoint subnet NSG/UDR enforcement, check private endpoint network policies.


## Figure

```mermaid
flowchart LR
  V[VM] -->|Service endpoint| P[Storage public endpoint]
  V --> E[Private endpoint 10.0.2.5]
  E -->|Private Link| B[Storage blob subresource]
  D[Private DNS zone] -.-> E
```

## Reference

https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview
