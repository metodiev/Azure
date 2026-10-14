# Azure Resource Hierarchy and Governance

> Understand the five-level structure that organizes every Azure resource, and how policies, permissions and locks flow down that structure.

Before you create anything in Azure, you should know where it will live. Azure arranges everything from the identity boundary at the top down to individual resources at the bottom, and nearly every governance control inherits downward through that arrangement. Get the hierarchy right at the start and later work becomes simpler; get it wrong and you will spend weeks moving resources and reissuing permissions.

## Learning objectives
- Describe the hierarchy from the Microsoft Entra tenant down to individual resources.
- Explain how role assignments, Azure Policy and resource locks inherit across scopes.
- Choose a resource group boundary and apply a consistent naming and tagging standard.
- Compare common subscription types and the billing scopes behind them.
- Design a small hierarchy that separates environments and teams without over-engineering.
- Explain why hierarchy decisions are expensive to change later.

## Prerequisites
- [Module 1: Cloud Computing Fundamentals](./01-cloud-computing-fundamentals.md) for the idea of a subscription and consumption-based billing.
- [Module 2: Azure Global Infrastructure](./02-azure-global-infrastructure.md) for regions, because every resource group and resource has a home region.

## The five levels
Azure's management structure has five levels. Each level is a scope, and a scope is simply a boundary where a control can be applied.

- **Microsoft Entra tenant.** The top-level identity boundary for an organization. It holds users, groups, applications and the directory that authenticates them. A tenant is created with your first Azure subscription.
- **Management groups.** Containers that group subscriptions so that policy and access control can be applied once to many subscriptions. Management groups can be nested, but a subscription belongs to only one management group at a time.
- **Subscriptions.** The unit of billing, quota and access control. A subscription is a trust relationship with exactly one Entra tenant, although automation tools can grant access across tenants.
- **Resource groups.** Logical containers for resources that share a lifecycle. A resource belongs to exactly one resource group. Resource groups cannot be nested, and deleting one deletes everything inside it.
- **Resources.** The individual services you deploy, such as a virtual machine, a storage account or an App Service web app.

```mermaid
flowchart TD
    T["Microsoft Entra tenant: contoso.onmicrosoft.com"] --> R["Root management group"]
    R --> MG1["Management group: Platform"]
    R --> MG2["Management group: Workloads"]
    MG2 --> MG3["Management group: Production"]
    MG3 --> S1["Subscription: prod-apps"]
    MG1 --> S2["Subscription: connectivity"]
    S1 --> RG1["Resource group: rg-web-prod"]
    S1 --> RG2["Resource group: rg-data-prod"]
    RG1 --> RS1["App Service plan"]
    RG1 --> RS2["Web app"]
    RG2 --> RS3["Storage account"]
```

> [!NOTE]
> The tenant is an identity construct, not a billing one. One tenant can own many subscriptions, and the tenant is where the accounts that administer them live.

## Scope inheritance
Three controls travel downward from parent scopes to children: role-based access control (RBAC), Azure Policy and resource locks. Inheritance is the reason the hierarchy matters, because a change at the top quietly affects everything below.

- **RBAC** is an allow model. A role assignment at a scope grants the permissions in that role to a principal, which is a user, group, service principal or managed identity, across that scope and every child scope. Effective permissions are the union of all assignments, and there are no deny assignments to worry about in normal use.
- **Azure Policy** evaluates resources against rules and can audit, deny, modify or deploy accompanying resources. A policy assigned to a management group applies to all subscriptions underneath it unless the assignment excludes specific child scopes.
- **Resource locks** prevent accidental modification or deletion. `CanNotDelete` allows updates but blocks deletion; `ReadOnly` blocks both, including changes you might expect to be harmless. Locks inherit downward, and the most restrictive lock wins.

```mermaid
flowchart LR
    TEN["Tenant root"] --> MG["Management group"]
    MG --> SUB["Subscription"]
    SUB --> RG["Resource group"]
    RG --> RES["Resource"]
    TEN -.->|assignments inherit| MG
    MG -.->|assignments inherit| SUB
    SUB -.->|assignments inherit| RG
    RG -.->|assignments inherit| RES
```

```mermaid
sequenceDiagram
    participant D as Developer
    participant P as Azure Resource Manager
    participant PE as Policy engine
    participant RB as RBAC check
    participant RP as Resource provider
    D->>P: Deploy a storage account
    P->>RB: Does the caller have the required action
    RB-->>P: Allowed
    P->>PE: Evaluate policies at all scopes
    alt Policy denies the request
        PE-->>P: Deny
        P-->>D: Deployment rejected with policy details
    else Policy requires a tag
        PE-->>P: Modify effect adds the tag
        P->>RP: Create resource with the tag
        RP-->>D: Deployment succeeded
    end
```

## Choosing resource group boundaries
A resource group is a lifecycle container, so group resources that are created, updated and deleted together. Common patterns:

- **By application tier**, for example `rg-web-prod` and `rg-data-prod`, when tiers scale and deploy independently.
- **By application**, for example `rg-crm-dev`, when one team owns everything for that application.
- **By lifecycle**, for example temporary resources for a training event in `rg-training-2026`, so cleanup is one delete.

> [!WARNING]
> Deleting a resource group deletes every resource inside it. Never place shared production services in a resource group that someone may delete for cleanup, and add a `CanNotDelete` lock to protect long-lived containers.

```mermaid
stateDiagram-v2
    [*] --> Deployed
    Deployed --> Locked : Add CanNotDelete lock
    Locked --> Deployed : Remove lock
    Locked --> DeleteBlocked : Delete request arrives
    DeleteBlocked --> Locked : Request rejected
    Deployed --> Deleted : Delete resource group
    Deleted --> [*]
```

## Tags and naming conventions
Tags are name and value pairs attached to resources, resource groups and subscriptions. They answer questions that the hierarchy cannot, such as who owns a resource, which cost centre pays for it and whether it holds regulated data. Tags are not inherited automatically, which is why teams assign a policy that adds required tags at deployment time.

A naming convention makes resources readable in a long list and in a bill. A widely used pattern from the Cloud Adoption Framework combines a resource type abbreviation, the workload, the environment and the region, for example `rg-web-prod-weu-001` for a resource group, `app-web-prod-weu-001` for a web app and `stwebprodweu001` for a storage account, which must be globally unique and lowercase.

```mermaid
mindmap
  root((Governance controls))
    Structure
      Management groups
      Subscriptions
      Resource groups
    Access
      RBAC role assignments
      Least privilege
    Rules
      Azure Policy
      Initiatives
    Protection
      Resource locks
      Backups
    Metadata
      Tags
      Naming standard
```

## Subscription types and billing scopes
Subscriptions are the boundary for billing. The commercial agreement behind a subscription determines how you buy and how invoices are organized.

| Type | Who uses it | Notes |
| --- | --- | --- |
| Pay-as-you-go | Individuals and small teams | Credit card billing, full self-service |
| Enterprise Agreement | Large organizations | Committed spend with departments and accounts, invoiced |
| Microsoft Customer Agreement | Organizations buying through Microsoft | Billing account, billing profiles and invoice sections |
| Cloud Solution Provider | Customers buying through a partner | Partner is the billing relationship and first line of support |
| Free account and trial | Learners and evaluators | Limited time and credit, upgradeable to pay-as-you-go |

Billing scopes sit above subscriptions. A Microsoft Customer Agreement has a billing account, then invoice sections for cost rollup, then billing profiles linked to payment methods, then subscriptions. An Enterprise Agreement has an enrollment, then departments, then accounts, then subscriptions. When you analyse costs, you usually group by subscription, resource group or tag, as described in [Module 9](./09-cost-management-and-slas.md).

## Designing the hierarchy
Start simple. Most organizations need far less structure than they first design.

```mermaid
flowchart TD
    START["New workload is proposed"] --> Q1{"Do several subscriptions need the same rules?"}
    Q1 -->|yes| MG["Create or reuse a management group and assign policy there"]
    Q1 -->|no| Q2{"Is a separate billing owner required?"}
    Q2 -->|yes| SUB["Create a subscription and link it to the billing scope"]
    Q2 -->|no| Q3{"Do the resources share a lifecycle?"}
    MG --> Q2
    SUB --> Q3
    Q3 -->|yes| RG["Place them in one resource group"]
    Q3 -->|no| RG2["Split into separate resource groups"]
    RG --> TAG["Apply naming standard, tags and locks"]
    RG2 --> TAG
    TAG --> DONE["Deployment ready"]
```

```mermaid
timeline
    title Governance maturity in four stages
    section Stage 1
        Ad hoc : Resources created freely
    section Stage 2
        Naming and tags : Standards written and enforced by policy
    section Stage 3
        Scoped access : RBAC by group, locks on shared services
    section Stage 4
        Landing zones : Subscription vending and automated guardrails
```

## Hands-on lab: build a small hierarchy with the CLI
This lab creates a resource group, a tag, a policy assignment in audit mode and a lock. It creates no billable services.

```bash
# Sign in and confirm the active subscription
az login
az account show --query "{name:name, id:id, tenantId:tenantId}" -o table

# List the management groups you can see
az account management-group list -o table

# Create a resource group with tags
az group create --name rg-gov-demo --location westeurope \
  --tags owner=you@example.com costCenter=CC-1001 environment=lab

# Find a built-in tag policy and note the name it returns
az policy definition list --query "[?policyType=='BuiltIn'].{name:name, display:displayName}" \
  -o table | grep -i tag

# Audit resources that are missing the environment tag
az policy assignment create --name require-env-tag-audit \
  --display-name "Audit missing environment tag" \
  --policy "<policy-definition-name-from-previous-step>" \
  --scope "/subscriptions/<subscription-id>" \
  --params '{"tagName": {"value": "environment"}}'

# Protect the resource group from accidental deletion
az lock create --name dont-delete --lock-type CanNotDelete \
  --resource-group rg-gov-demo --notes "Protected lab container"

# Confirm what exists
az lock list --resource-group rg-gov-demo -o table
az group show --name rg-gov-demo --query tags
```

Expected outcome: the resource group is created with three tags, the policy assignment appears in `az policy assignment list` with `enforcementMode` equal to the default and audit behaviour, and the lock appears with `CanNotDelete`. The `az group show` command prints the tags you supplied.

What just happened: the resource group became a scope, the tags attached metadata to it for cost allocation, the policy assignment attached a rule that is evaluated whenever resources are created in the subscription, and the lock added a delete barrier that Azure Resource Manager checks before honoring a delete request.

Cleanup:

```bash
az lock delete --name dont-delete --resource-group rg-gov-demo
az policy assignment delete --name require-env-tag-audit --scope "/subscriptions/<subscription-id>"
az group delete --name rg-gov-demo --yes
```

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Assign access to groups, not individuals | Individual assignments become unmanageable at scale | Create Entra groups per role and assign roles to the groups |
| Apply policy at management group scope | One assignment covers every child subscription | Keep exceptions rare and document them |
| Use a naming convention from day one | Renaming resources is often impossible | Publish a standard and enforce it with a policy that audits or denies |
| Tag for cost and ownership | Untagged resources cannot be charged back | Require `owner`, `costCenter` and `environment` tags |
| Lock shared and production containers | One careless delete can destroy a service | Add `CanNotDelete` locks to resource groups holding shared services |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Deployment rejected with a policy message | An inherited policy denies the resource shape | Read the policy name in the error and either comply or narrow the assignment scope |
| Cannot delete a resource group | A `CanNotDelete` or `ReadOnly` lock is inherited | Inspect locks at every scope and remove the intended one |
| Everyone has Owner at subscription scope | Structure grew organically without review | Move to least privilege with scoped role assignments |
| Cost reports show large unallocated spending | Missing or inconsistent tags | Enforce required tags and update existing resources |
| Policy change broke an unrelated team | Policy assigned too high in the hierarchy | Scope the assignment narrowly and use exclusions deliberately |

## Knowledge check
1. **Q:** What is the top-level identity boundary in Azure? **A:** The Microsoft Entra tenant.
2. **Q:** How many resource groups can a single resource belong to? **A:** Exactly one.
3. **Q:** What is the difference between the `CanNotDelete` and `ReadOnly` lock types? **A:** `CanNotDelete` permits updates but blocks deletion; `ReadOnly` blocks both updates and deletion.
4. **Q:** Why are tags described as not inherited by default? **A:** Tags are metadata attached to a specific scope, so a child resource does not receive the parent's tags unless a policy or deployment adds them.
5. **Q:** Where should a policy be assigned so that it applies to many subscriptions at once? **A:** At a management group scope above those subscriptions.

## Further reading
- [Azure management groups overview](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
- [Azure Resource Manager overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
- [Azure role-based access control overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
- [Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
- [Lock resources to prevent changes](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)

## Next steps
- [Next: Azure Portal, CLI, PowerShell and Cloud Shell](./04-azure-portal-cli-powershell-cloud-shell.md)
