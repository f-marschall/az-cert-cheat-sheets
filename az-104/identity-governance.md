# Identity and governance

## Microsoft Entra ID and Azure RBAC

| Concept | Purpose |
|---|---|
| User / group | Human identities and membership |
| Service principal | Application identity |
| Managed identity | Azure-managed workload identity |
| Entra role | Directory administration |
| Azure RBAC role | Azure resource authorization |
| Azure Policy | Enforce or audit resource configuration |
| Resource lock | Prevent deletion or modification through management plane |

- RBAC assignments combine principal, role definition and scope.
- Permissions inherit down the hierarchy.
- Contributor cannot normally assign roles; Owner and appropriately authorized access administrators can.
- Reader cannot automatically read storage blob contents.
- Use Storage Blob Data Reader for data-plane access.

## Example

- Give an operations group Contributor access to a resource group, not the subscription.
- Assign an application managed identity Storage Blob Data Reader on its storage account.

```bash
az role assignment create --assignee-object-id <object-id> --assignee-principal-type Group --role Contributor --scope /subscriptions/<subscription-id>/resourceGroups/rg-app
```

## Governance

- Policy effects include Audit, Deny, Modify and DeployIfNotExists.
- Initiatives group policies.
- Existing noncompliant resources may require remediation.
- Tags do not automatically inherit.
- CanNotDelete permits modification; ReadOnly blocks management-plane writes.
- Locks do not generally protect data-plane operations.

- Know management groups, subscriptions, resource groups, budgets, cost alerts, quotas, administrative units, users, groups and licenses.
- Budgets alert rather than automatically stop resources.

- **Exam trap:** A policy denying a location is not an RBAC restriction.
- A resource lock can prevent deletion even when RBAC grants it.


## Figure

```mermaid
flowchart TD
  MG[Management group] --> S[Subscription]
  S --> RG[Resource group]
  RG --> R[Resource]
  P[RBAC assignment] --> S
  A[Policy assignment] --> MG
```

## Reference

https://learn.microsoft.com/en-us/azure/role-based-access-control/overview
