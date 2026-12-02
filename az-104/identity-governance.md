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

## Identity lifecycle and scope

| Identity type | Example | Notes |
|---|---|---|
| Member user | Employee | Internal directory account |
| Guest user | External contractor | B2B collaboration |
| Security group | Operations team | Assign permissions to group |
| System-assigned managed identity | VM identity | Lifecycle tied to resource |
| User-assigned managed identity | Shared workload identity | Independent Azure resource |

- SSPR requires appropriate licensing, enabled users/groups and registered authentication methods.
- Group-based licensing simplifies license assignment for supported plans.
- Azure RBAC permissions generally combine across assignments; deny assignments can override grants.
- Control-plane Actions and data-plane DataActions are distinct.
- NotActions subtract from a role definition; they are not an explicit deny across all assigned roles.

| Role | Manage resources | Assign roles | Read blob data automatically |
|---|---|---|---|
| Owner | Yes | Yes | No |
| Contributor | Yes | No | No |
| Reader | Read only | No | No |
| Storage Blob Data Reader | Limited | No | Yes |

## Policy and locks worked examples

- Deny disallowed regions: policy blocks noncompliant create/update requests.
- Audit missing tags: policy reports noncompliance but does not block creation.
- Modify missing tags: policy can add tags when configured; existing resources may need remediation.
- DeployIfNotExists: deploy related settings with required identity and permissions.
- CanNotDelete lock on resource group: prevents management-plane deletion of contained resources.
- ReadOnly lock: can also block operations implemented as management-plane POST requests.
- Tags are metadata for organization and cost allocation, not security boundaries.

## Exam scenario

- A user is Contributor at subscription scope and Reader at resource group scope.
- Answer: Contributor permissions remain inherited; Reader does not remove them.
- A team must create VMs only in approved regions.
- Answer: Azure Policy for location restriction plus RBAC for authorized operators.

## Reference

https://learn.microsoft.com/en-us/azure/role-based-access-control/overview
