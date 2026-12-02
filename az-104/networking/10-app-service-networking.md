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

## Inbound and outbound configuration

| Requirement | Configuration |
|---|---|
| Private access to web app | Private endpoint + private DNS |
| Restrict public inbound access | Access restrictions / public network access setting |
| App reaches private SQL | VNet Integration + SQL private endpoint and DNS |
| Fixed outbound internet IP | VNet Integration + appropriate routing + NAT Gateway |
| Dedicated isolated environment | App Service Environment where required |

- Regional VNet Integration enables outbound traffic into the VNet and connected networks.
- The integration subnet is delegated to Microsoft.Web/serverFarms.
- Reserve subnet IPs for plan instances and scaling operations.
- A private endpoint subnet must be separate from the integration subnet.
- Private endpoint connections require appropriate application and SCM DNS records.
- An App Service private endpoint does not force outbound traffic into the VNet.
- Access restrictions apply to the public entry point, not traffic through the private endpoint.
- Network access is separate from App Service authentication and database permissions.

## Worked example

```mermaid
flowchart TD
  U[Corporate client] --> E[Web private endpoint]
  E --> A[App Service]
  A --> I[VNet Integration subnet]
  I --> P[SQL private endpoint]
  P --> S[Azure SQL]
  I --> N[NAT Gateway for configured internet egress]
  N --> X[External API]
```

- Client DNS resolves app.azurewebsites.net to the web private endpoint.
- Application resolves SQL hostname to the SQL private endpoint.
- Integration routes permit the outbound SQL connection.
- Managed identity can authorize the application to SQL if configured.
- Validate inbound and outbound paths separately.

## Troubleshooting

- App is publicly reachable despite VNet Integration: configure inbound private access and public network access.
- App cannot resolve SQL private address: inspect integration DNS and private zone links.
- Deployment fails after disabling public access: ensure deployment agent can reach SCM private endpoint and resolve its hostname.

## Reference

https://learn.microsoft.com/en-us/azure/app-service/networking-features
