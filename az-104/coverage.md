# AZ-104 coverage review

Reviewed December 2, 2026 against the [official English outline effective April 17, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104).

## Findings and changes

The original networking collection had substantially more detail than the other domains. Several non-networking objectives were only named in a sentence. This review added implementation steps, distinctions, troubleshooting, and exercises for those areas.

| Previously thin area | Added detail | Location |
|---|---|---|
| Directory administration | User/guest lifecycle, group rules, licensing, reset workflow | [Identity](identity-governance.md#user-and-group-administration) |
| Resource permissions | Effective grants, data actions, assignment diagnosis | [Access](identity-governance.md#diagnose-effective-access) |
| Subscription operations | Costs, quota, Advisor, policy identities/exemptions | [Governance](identity-governance.md#subscription-administration-and-costs) |
| Template operations | Bicep example, parameters, dependencies, export/decompile, failures | [Deployments](deployments.md) |
| VM lifecycle | Provisioning, disks, encryption at host, management moves | [Compute](compute.md#vm-provisioning-and-lifecycle) |
| Container operations | Pull permissions, ports, replicas/revisions, scale triggers | [Containers](compute.md#container-configuration-and-troubleshooting) |
| Web hosting | Domain verification, TLS binding, slots, backup | [App Service](compute.md#app-service-domain-tls-and-release-workflow) |
| Storage operations | Public rules, Files permissions, replication, tools | [Storage](storage.md#storage-account-provisioning-and-network-access) |
| Observability | Aggregation, DCR associations, query meaning, alert processing | [Monitoring](monitoring.md#metrics-and-collection-configuration) |
| Recovery operations | Vault choice, restore paths, test failover and reprotect | [Recovery](monitoring.md#vault-and-policy-implementation) |

## Existing network coverage

| Study task | Notes |
|---|---|
| Plan addresses and subnets | [Addressing](networking/01-vnets-subnets.md) |
| Trace routes and transit | [Routing](networking/02-routing.md), [Peering](networking/03-peering.md) |
| Evaluate packet filtering | [NSGs and ASGs](networking/04-nsg-asg.md) |
| Choose private service access | [Endpoints](networking/05-private-connectivity.md) |
| Configure public access, egress, administration | [Public IP, NAT, Bastion](networking/06-public-ip-nat-bastion.md) |
| Resolve names and distribute traffic | [DNS](networking/07-dns.md), [Load balancing](networking/08-load-balancing.md) |
| Investigate reachability and latency | [Network Watcher](networking/09-network-watcher.md) |
| Distinguish web inbound/outbound paths | [App networking](networking/10-app-service-networking.md) |

## Practice tasks

Use a disposable lab and choose permissions appropriate to the task. These are exercises to perform, not claims that infrastructure has been deployed or tested here.

1. Assign Contributor at subscription scope and Reader on a child group. Explain the effective permission and remove the lab assignment afterward.
2. Invite a guest and explain why the invitation alone grants no resource access.
3. Use a policy assignment to restrict locations; inspect a failed deployment and the noncompliance explanation.
4. Change the Bicep example's parameter, preview the result, and inspect deployment operations.
5. Attach/expand a data disk, then perform the guest OS step needed to use its space.
6. Design a two-key rotation sequence without invalidating every client at once.
7. Grant an SMB user share-level access but restrictive directory permissions; predict the outcome.
8. Explain why a running container with the wrong ingress target port is unreachable.
9. Produce an alert during a scheduled suppression window and distinguish alert creation from notification delivery.
10. Restore a recovery point into an isolated environment and document the application checks needed before cutover.

## Limits of this review

The listed objective groups have corresponding notes, but a cheat sheet is not exhaustive training or proof of readiness. Practice portal/CLI/PowerShell operations, template interpretation, and recovery in a lab. Verify region/SKU limits against the linked service documentation when a question depends on them.
