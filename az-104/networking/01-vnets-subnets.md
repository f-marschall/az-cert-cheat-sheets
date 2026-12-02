# VNets, subnets and IP addressing

- A VNet is regional; subnets span availability zones.
- CIDR ranges must be nonoverlapping within a VNet and across peered VNets.
- Azure reserves the first four and last IPv4 addresses per subnet.

| CIDR | Total | Usable |
|---|---:|---:|
| /24 | 256 | 251 |
| /25 | 128 | 123 |
| /26 | 64 | 59 |
| /27 | 32 | 27 |
| /28 | 16 | 11 |
| /29 | 8 | 3 |

- Usable IPv4 addresses = 2^(32-prefix) - 5.
- For 10.0.1.0/24, .0 is network, .1 gateway, .2 and .3 reserved, .255 reserved; .4 through .254 usable.

| Dedicated subnet | Size guidance |
|---|---|
| GatewaySubnet | /27 or larger recommended |
| AzureBastionSubnet | /26 or larger for typical dedicated Bastion deployments |
| AzureFirewallSubnet | /26 or larger |
| AzureFirewallManagementSubnet | /26 or larger when required |

- Subnet associations: NSG, route table, NAT Gateway.
- NIC private IP allocation can be dynamic or static; configure static allocation in Azure rather than manually in the guest.

## Example

- 60 VMs need at least /25 because /26 provides only 59 usable addresses.

```bash
az network vnet create -g rg-net -n vnet-app --address-prefixes 10.0.0.0/16 --subnet-name web --subnet-prefixes 10.0.1.0/24
az network vnet subnet create -g rg-net --vnet-name vnet-app -n app --address-prefixes 10.0.2.0/24
```


## Figure

```mermaid
flowchart TD
  subgraph VNet[10.0.0.0/16]
    subgraph Web[Web 10.0.1.0/24]
      W[VM 10.0.1.4]
    end
    subgraph App[App 10.0.2.0/24]
      A[VM 10.0.2.4]
    end
    W --> A
  end
```

## Reference

https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq
