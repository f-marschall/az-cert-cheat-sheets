# Azure Load Balancer and Application Gateway

| Service | Layer | Typical use |
|---|---|---|
| Azure Load Balancer | L4 TCP/UDP | Public/internal VM traffic |
| Application Gateway | L7 HTTP/S | Regional URL routing and optional WAF |
| Front Door | Global L7 | Global web routing |
| Traffic Manager | DNS | Endpoint selection |

- Standard Load Balancer components: frontend IP, backend pool, health probe, load-balancing rule, inbound NAT rule and outbound rule.
- Health probes can use TCP/HTTP/HTTPS.
- Unhealthy backends stop receiving new flows.
- Default distribution uses five-tuple hash; session persistence options use fewer tuple fields.
- An inbound NAT rule targets an instance, not a load-balanced pool.
- Allow probe traffic using AzureLoadBalancer service tag and ensure guest firewall permits probe port.

## Example

- Public frontend TCP 443 maps to backend TCP 8443 on two VMs.
- TCP probe on 8443 verifies listener reachability.
- If VM2 fails probe, new connections go to healthy VM1.
- For host/path routing and TLS termination choose Application Gateway instead.

```bash
az network lb probe list -g rg-net --lb-name lb-web -o table
az network lb rule list -g rg-net --lb-name lb-web -o table
```

- **Exam trap:** Load Balancer does not terminate TLS or inspect HTTP paths.


## Figure

```mermaid
flowchart TD
  C[Client TCP 443] --> L[Load Balancer frontend]
  L -->|Healthy| A[VM1 port 8443]
  L -.->|Unhealthy: no new flows| B[VM2 port 8443]
  P[Health probe TCP 8443] --> A
  P --> B
```

## Reference

https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview
