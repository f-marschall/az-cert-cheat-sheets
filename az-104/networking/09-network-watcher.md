# Network Watcher and troubleshooting

| Tool | Question answered |
|---|---|
| IP Flow Verify | Which NSG rule allows/denies a hypothetical flow? |
| Next Hop | Which route/next hop is selected? |
| Effective routes | Which routes apply to NIC? |
| Effective security rules | Which NSG rules apply? |
| Connection Troubleshoot | Why does point-to-point connectivity fail? |
| Connection Monitor | Is connectivity/latency healthy over time? |
| Packet Capture | What packets actually traverse VM interface? |
| VPN Troubleshoot | Is VPN gateway/connection healthy? |
| VNet flow logs | What network flows were recorded? |

- Use VNet flow logs for new deployments; new NSG flow logs are no longer supported and existing ones are scheduled for retirement in 2027.

## Example

- VM cannot reach SQL private endpoint on TCP 1433.
- Resolve hostname, verify private IP, inspect effective routes, verify source outbound and destination inbound security as applicable, inspect firewall and server listener, then test connection.

```bash
az network nic show-effective-route-table -g rg-net -n nic-app
az network nic list-effective-nsg -g rg-net -n nic-app
```

- **Exam trap:** Next Hop diagnoses routing, not NSG filtering.
- IP Flow Verify is not a full end-to-end application test.


## Figure

```mermaid
flowchart TD
  A[Connection fails] --> B{DNS correct?}
  B -->|No| D[Fix DNS]
  B -->|Yes| R{Route correct?}
  R -->|No| U[Inspect effective routes and Next Hop]
  R -->|Yes| S{Security allows?}
  S -->|No| N[Inspect NSG and firewall]
  S -->|Yes| T[Test listener, probes and packets]
```

## Diagnostic workflow

| Symptom | First diagnostic | Follow-up |
|---|---|---|
| VM inbound 443 denied | IP Flow Verify | Effective NSGs / guest firewall |
| Traffic bypasses firewall | Next Hop | Effective route table |
| Hostname resolves public IP | DNS query | Private DNS links / forwarding |
| Intermittent network failures | Connection Monitor | Flow logs / packet capture |
| Load balancer backend unhealthy | Health probe metrics | Listener and NSG |
| VPN connection down | VPN Troubleshoot | Gateway and on-premises configuration |

- Network Watcher is regional; verify availability and permissions.
- Effective security rules consolidate applicable subnet and NIC NSG rules.
- IP Flow Verify tests a hypothetical packet against supported security rules; it is not a TCP handshake.
- Connection Troubleshoot tests actual connectivity and identifies supported issues along the path.
- Connection Monitor periodically tests endpoints and measures reachability/latency.
- Packet capture requires supported agent/extension configuration and storage for captures.
- VNet flow logs record metadata about flows, not complete packet payloads.
- New NSG flow logs stopped being supported after June 30, 2025; retirement is September 30, 2027.

## Worked troubleshooting case

- VM A 10.0.1.4 cannot reach VM B 10.0.2.4 on TCP 443.
- DNS returns expected private address.
- Next Hop reports Virtual network: routing is consistent with direct intra-VNet communication.
- IP Flow Verify reports AllowVNetInBound on destination.
- Check source outbound rules, guest firewall and service listener.
- If the server responds to SYN with RST, investigate whether the application is listening.
- If connection times out, inspect security filtering and packet flow; timeout alone does not prove an NSG deny.

```bash
# From a Linux client
getent hosts app.internal.example
curl -v --connect-timeout 5 https://app.internal.example
# From a Windows client
# Test-NetConnection app.internal.example -Port 443
```

## Reference

https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-overview
