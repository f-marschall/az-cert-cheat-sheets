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

## User and group administration

| Task | What to configure or inspect |
|---|---|
| Create a cloud user | Unique UPN, verified domain, display name, initial credentials |
| Invite an external user | Guest invitation, redemption status, permitted collaboration settings |
| Assign a license | Available product seats, usage location, required service plans |
| Diagnose a group license failure | Membership, available seats, conflicting plans, user properties |
| Update a synchronized user | Change authoritative attributes in the source directory where required |

- Assigned membership is maintained explicitly; dynamic membership is evaluated from supported attribute rules and requires suitable licensing.
- Security groups organize access; Microsoft 365 groups also provide collaboration resources.
- A guest being present in a tenant does not itself grant Azure resource permissions.
- Group ownership is not equivalent to subscription ownership.
- Deleted users can normally be restored within the supported recovery window; check whether license capacity remains available.

Example dynamic user rule:

```text
(user.department -eq "Finance") and (user.accountEnabled -eq true)
```

**Scenario:** An employee joins Finance but is missing from a dynamic group. Check the actual department attribute, rule evaluation, processing status, and licensing before adding unrelated RBAC assignments.

[User administration](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-create-delete-users) · [Dynamic membership](https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-membership)

## Self-service password reset workflow

1. Confirm required licensing and select the users/groups enabled for SSPR.
2. Configure allowed authentication methods and required number of methods.
3. Ensure users register sufficient permitted methods.
4. Configure registration prompts, notifications, and help-desk information as required.
5. Test using a nonadministrator pilot user in scope.

Hybrid password reset needs supported password writeback configuration and permissions. Enabling cloud SSPR alone does not ensure the on-premises password changes.

[Reference: SSPR configuration](https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr)

## Diagnose effective access

1. Confirm tenant, subscription, signed-in principal, and resource ID.
2. Inspect direct, group-derived, and inherited assignments at all applicable scopes.
3. Identify the requested action: resource management or data access.
4. Check deny assignments, locks, conditions where applicable, and policy evaluation separately.
5. Allow for assignment/token propagation; renew credentials when appropriate.

An assignment's `NotActions` only removes actions from that role. Another role may grant them. A Reader assignment on a child scope does not reduce a Contributor grant inherited from a parent.

## Subscription administration and costs

| Mechanism | Operational use | Common mistake |
|---|---|---|
| Management group | Inherited policy and access across subscriptions | Assuming it contains resources directly |
| Resource group | Lifecycle, access, and deployment scope | Assuming all resources must share its metadata location |
| Budget | Actual/forecast spending notifications | Assuming it immediately stops compute |
| Cost analysis | Filter/group spending by scope, service, or tags | Expecting real-time metering |
| Azure Advisor | Evaluate supported optimization recommendations | Applying a recommendation without workload context |
| Quota | Limit on a supported resource family/scope | Assuming available money guarantees deployment capacity |

Budget thresholds can invoke supported actions through configured integrations; automatic shutdown is not the default budget behavior. Reservations and savings plans address eligible spend commitments, while rightsizing addresses unused capacity.

**Scenario:** A VM deployment fails for regional vCPU quota even though a budget is below its threshold. Inspect quota usage and request capacity or select a suitable alternative; raising the budget will not fix quota.

[Reference: budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets)

## Policy implementation details

- Definition: rule and effect; assignment: scope, parameter values, exclusions, and enforcement settings.
- Initiative: related definitions managed together; exemption: a recorded exception with its own scope and justification.
- `DeployIfNotExists` and applicable `Modify` remediation need an assignment identity and sufficient roles.
- A policy reporting existing resources as noncompliant does not necessarily block their current operation.
- Test an assignment at a limited scope before expanding it.

## Reference

https://learn.microsoft.com/en-us/azure/role-based-access-control/overview
