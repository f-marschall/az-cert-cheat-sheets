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

## Reference

https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-overview
