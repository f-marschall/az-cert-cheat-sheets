# App Service networking

| Feature | Direction | Purpose |
|---|---|---|
| Regional VNet Integration | Outbound | Reach private resources |
| Private Endpoint | Inbound | Private application access |
| Access restrictions | Inbound | Filter public endpoint |
| NAT Gateway with integration and routing | Outbound | Predictable public egress |

- VNet Integration uses a delegated subnet (Microsoft.Web/serverFarms).
- Private Endpoint uses a separate subnet.
- Supported plan and subnet sizing matter.
- Route internet-bound traffic through integration when required (Route All / outbound routing settings).
- Private DNS zone for App Service is privatelink.azurewebsites.net; SCM endpoint also requires appropriate DNS for private deployment access.

## Example

- Private web app reaches SQL Private Endpoint: configure inbound App Service private endpoint, disable public access as required, integrate app with VNet for outbound access, configure SQL private DNS and database authorization.
- Private endpoint on web app alone does not provide outbound connectivity.

```bash
az webapp vnet-integration add -g rg-app -n <app> --vnet <vnet-id> --subnet integration
```

- **Exam trap:** VNet Integration does not make the application's frontend private.
- Access restrictions do not apply to traffic arriving through its private endpoint.


## Figure

```mermaid
flowchart LR
  C[Private client] --> P[App private endpoint]
  P --> W[App Service]
  W --> I[Delegated integration subnet]
  I --> S[SQL private endpoint]
  S --> D[Azure SQL]
```

## Reference

https://learn.microsoft.com/en-us/azure/app-service/networking-features
