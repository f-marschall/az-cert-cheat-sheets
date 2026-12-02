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

## Load balancer configuration

| Component | Example |
|---|---|
| Frontend | Public IP or private IP |
| Backend pool | VM NICs or supported IP-based targets |
| Health probe | TCP 8443 or HTTP /health |
| Load-balancing rule | TCP 443 to 8443 |
| Inbound NAT rule | TCP 50001 to one VM SSH port |
| Outbound rule | SNAT through public frontend |

- Public load balancer accepts traffic through public frontend IP.
- Internal load balancer uses private frontend IP within a VNet.
- Standard load balancer is secure by default; configure NSGs for client traffic.
- Health probe success is separate from application authentication or client accessibility.
- HTTP/HTTPS health probes require a successful HTTP 200 response.
- Default distribution uses source IP, source port, destination IP, destination port and protocol.
- Session persistence can use source IP or source IP plus protocol.
- Existing TCP flows may continue after an individual backend becomes unhealthy; new flows avoid it.

## Troubleshooting checklist

- Verify frontend IP, protocol and frontend port.
- Verify rule maps to intended backend pool and backend port.
- Verify backend NIC/IP is registered in the pool.
- Check health probe port, path and health response.
- Allow AzureLoadBalancer probe traffic through NSG and guest firewall.
- Allow actual client traffic separately; probe allow does not permit clients.
- Verify application listens on the backend interface and port.
- Inspect load balancer metrics for health probe and data path availability.

## Application Gateway comparison

| Component | Layer 7 function |
|---|---|
| Listener | Accept HTTP/S on frontend |
| Routing rule | Select backend using listener/path |
| Backend settings | Configure backend protocol and port |
| Health probe | Check backend application health |
| WAF policy | Filter supported HTTP attacks |

- Choose Load Balancer for TCP/UDP distribution.
- Choose Application Gateway for regional HTTP routing and TLS termination.
- Choose Front Door for global HTTP delivery; Traffic Manager for DNS-based selection.
- Application Gateway and Front Door are useful comparisons, but prioritize Azure Load Balancer for AZ-104.

## Reference

https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview
