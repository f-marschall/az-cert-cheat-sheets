# Design identity and governance

## Authentication and authorization

Authentication proves identity; authorization determines allowed actions. Choose an identity approach for users and workloads separately.

| Requirement | Candidate |
|---|---|
| Cloud application sign-in and federation | Microsoft Entra ID |
| Risk, device, or location-based sign-in controls | Conditional Access |
| Azure workload accesses a supported service without stored credentials | Managed identity |
| External automation authenticates without a long-lived client secret | Workload identity federation |
| LDAP, Kerberos, or domain join for a legacy application | Evaluate AD DS on VMs or Microsoft Entra Domain Services |

- Managed identity still needs permission on the target resource.
- For hybrid workloads, assess existing AD DS dependencies and the required identity synchronization or federation model.
- **Exam trap:** Microsoft Entra ID does not directly replace every traditional domain controller function.

[Reference: identity concepts](https://learn.microsoft.com/en-us/entra/fundamentals/identity-fundamental-concepts)

## Access and governance choices

| Requirement | Design choice |
|---|---|
| Permit a team to operate Azure resources | Azure RBAC at the smallest useful scope |
| Restrict deployment to approved regions | Azure Policy |
| Temporary, approved administrative elevation | Privileged Identity Management (PIM) |
| Periodically reassess group or application access | Access reviews |
| Package and expire access for a project | Entitlement management access packages |
| Store application secrets, certificates, and keys | Azure Key Vault |
| Require dedicated hardware security modules for supported key workloads | Evaluate Managed HSM |

- Separate control-plane access from data-plane access. A resource management role does not automatically grant access to stored data.
- Key Vault network access and identity authorization are separate requirements.
- **Exam trap:** RBAC grants actions; Policy evaluates resource compliance. A resource lock does not enforce data residency.

## Resource organization

```mermaid
flowchart TD
  M[Management group: shared guardrails] --> P[Production subscription]
  M --> D[Development subscription]
  P --> A[Resource group: application lifecycle]
  D --> B[Resource group: development lifecycle]
  A --> R[Resources]
```

- Group subscriptions by governance requirements; avoid copying an organization chart without a policy reason.
- Use subscriptions for isolation, billing, and quota boundaries; resource groups for resources managed together.
- Apply tags such as owner, application, environment, and cost center. Tags do not automatically inherit from resource groups.
- Document policy exemptions and remediation; compliance reporting alone does not fix existing resources.

## Worked scenario

A finance team needs temporary production administration, deployment restrictions, and auditable access. Combine scoped RBAC, PIM, Policy assignments, and access reviews. A single permanent Owner assignment does not satisfy those requirements.

## Hybrid authentication choices

| Approach | Validation location | Main design dependency |
|---|---|---|
| Password hash synchronization (PHS) | Cloud validates against a synchronized derived hash | Synchronization freshness; cloud sign-in can continue through on-premises outage |
| Pass-through authentication (PTA) | Agents validate against on-premises AD DS | Healthy agents and available domain controllers |
| Federation | Trusted identity provider performs authentication | Federation service availability and maintenance |

Identity synchronization and sign-in validation are separate choices. PHS can also be configured to support a fallback strategy, but switching away from PTA/federation is not an automatic consequence of merely enabling hash sync.

**Scenario:** Employees need cloud application access during an on-premises datacenter outage. PHS reduces the sign-in dependency on that datacenter; a single PTA agent there would preserve the dependency.

[Reference: hybrid authentication](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/choose-ad-authn)

## On-premises applications and external users

- For an on-premises web application, evaluate Entra application proxy with preauthentication, Conditional Access, and supported SSO to the backend.
- Connectors use outbound connectivity; connector availability and access to backend applications still matter.
- Application proxy is not a general-purpose replacement for every VPN or non-web protocol requirement.
- B2B collaboration supports partner access governed in the resource tenant; customer-facing identity requirements should be evaluated separately using the appropriate External ID model.
- Cloud authentication does not erase backend Kerberos/LDAP requirements; validate protocol transitions and delegation.

[Reference: application proxy](https://learn.microsoft.com/en-us/entra/identity/app-proxy/overview-what-is-app-proxy)

## Secrets and key lifecycle

| Requirement | Design detail |
|---|---|
| Workload retrieves a secret | Managed identity plus appropriate Key Vault data role |
| Survive accidental deletion | Soft delete and tested recovery |
| Prevent early permanent deletion | Purge protection within the configured retention model |
| Customer-managed encryption keys | Compatible service, key permissions, rotation, and recovery design |
| Certificate renewal | Issuance/renewal plus delivery and binding to each consuming service |

Key rotation must account for consumers and key versions. A new certificate existing in Key Vault does not prove that every application has rebound it. Restore procedures must include permissions/integrations that are not recreated by vault recovery.

[Reference: Key Vault deletion protection](https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview)

## Governance tradeoff exercise

Two business units share central networking but require separate production policies and delegated operations. Place shared platform resources in appropriate platform subscriptions and workload resources in their own subscription boundaries. Use management groups for common guardrails and scoped exceptions for justified differences.

Avoid creating a subscription for every resource or a management group for every team unless the isolation/governance requirements warrant it. Record ownership, policy inheritance, access review cadence, and who can approve exemptions.

## References

- [Resource organization](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org)
- [Azure RBAC overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
- [Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
- [Microsoft Entra ID Governance](https://learn.microsoft.com/en-us/entra/id-governance/identity-governance-overview)
