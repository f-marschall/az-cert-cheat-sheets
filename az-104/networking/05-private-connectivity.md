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

## Configuration workflows

### Service endpoint

- Enable the supported service endpoint on the client subnet (for example Microsoft.Storage).
- Add the subnet to the storage account network rules.
- Configure storage public network access to permit selected networks.
- Authorize the client with RBAC, SAS or another supported authentication mechanism.
- The service FQDN still resolves to its public address.

### Private endpoint

- Select the target resource and subresource, such as blob or file.
- Select a VNet and subnet with available private addresses.
- Approve the connection if approval is required.
- Associate a private DNS zone and link the appropriate VNets.
- Disable public network access separately if private-only access is required.
- Validate DNS, TCP connectivity and data-plane authorization independently.

| Storage subresource | Private DNS zone |
|---|---|
| Blob | privatelink.blob.core.windows.net |
| File | privatelink.file.core.windows.net |
| Queue | privatelink.queue.core.windows.net |
| Table | privatelink.table.core.windows.net |
| DFS | privatelink.dfs.core.windows.net |

- ADLS Gen2 operations can require both blob and DFS endpoints.
- Private endpoints are not automatically created for every subresource.
- A private endpoint is not a service endpoint; the mechanisms can coexist.
- Private endpoint network policies control support for NSGs and route tables on endpoint traffic.

## DNS sequence

```mermaid
sequenceDiagram
  participant V as Client VM
  participant D as DNS
  participant P as Private endpoint
  participant S as Storage
  V->>D: account.blob.core.windows.net
  D-->>V: Private address 10.0.2.5
  V->>P: HTTPS using original hostname
  P->>S: Private Link
```

- A 403 response can indicate network restrictions or authorization failure; inspect both.
- If DNS returns a public IP, check private zone records, links and forwarding.
- If DNS returns private IP but TCP fails, investigate routing, endpoint approval and applicable network rules.

## Reference

https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview
