# Identity, RBAC and Governance

> Give every identity exactly the access it needs, prove it, and enforce the rules automatically at scale.

Identity is the control plane for everything else in Azure. Microsoft Entra ID authenticates, Azure RBAC authorises, Azure Policy constrains what can be deployed, and resource locks and tags keep the estate orderly. This module covers the mechanics of each and shows how they combine into governance that scales beyond a single subscription.

## Learning objectives

- Explain role definitions, scopes, inheritance and effective permissions, and when a deny assignment applies.
- Design privileged access with Microsoft Entra Privileged Identity Management, access reviews and entitlement management.
- Choose between system-assigned, user-assigned managed identity and workload identity federation.
- Compare Microsoft Entra Connect with Microsoft Entra Cloud Sync for hybrid identity.
- Author Azure Policy definitions and initiatives with the right effect, and remediate non-compliance.
- Apply resource locks, tag strategy and a landing zone structure that survives growth.

## Prerequisites

- [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md)
- [Azure databases and data services](./06-azure-databases-and-data-services.md)
- A subscription, and Microsoft Entra ID P1 or P2 if you want to follow the PIM exercises.

## RBAC mechanics

A role definition is a list of `Actions`, `NotActions`, `DataActions` and `NotDataActions`. A role assignment binds that definition to a security principal at a scope. Permissions are additive across assignments and inherit downwards, so the effective permission set is the union of every assignment reaching the resource.

```mermaid
flowchart TD
    MG["Management group: contoso root"] --> SUB["Subscription: production"]
    SUB --> RG["Resource group: rg-app"]
    RG --> RES["Resource: web app"]
    RO["Role assignment: Contributor at subscription"] -.->|inherits to| RES
    RG2["Role assignment: Reader at resource group"] -.->|inherits to| RES
    RES --> EFF["Effective permissions: union of both"]
    DENY["Deny assignment"] -.->|overrides| EFF
```

`NotActions` subtract from a definition but are not a security boundary, because a broader assignment at another scope can grant the same permission. **Deny assignments** are different: they are created by the platform, for example by Azure Blueprints or managed applications, and they override allow assignments. You do not create deny assignments directly.

| Aspect | Built-in role | Custom role |
| --- | --- | --- |
| Maintenance | Microsoft keeps it current | You own updates as services change |
| Coverage | Broad, well documented | Exactly the actions you need |
| Limits | None | Bounded number of custom roles per tenant |
| Typical use | Standard job functions | Fine-grained least privilege |

> [!TIP]
> Start from a built-in role and narrow it. Custom roles should grant a missing capability that no built-in role provides, not duplicate one with a different name.

## Privileged access

Standing privileged access is the largest identity risk in most tenants. Privileged Identity Management (PIM) converts standing access into **eligible** access that must be activated, optionally with approval, MFA and a justification, for a bounded duration.

```mermaid
sequenceDiagram
    participant U as Administrator
    participant PIM as Privileged Identity Management
    participant APR as Approver
    participant AZ as Azure RBAC
    U->>PIM: Request activation of Owner on subscription
    PIM->>U: Enforce MFA and require justification
    U->>PIM: Complete MFA and justification
    PIM->>APR: Route approval request
    APR-->>PIM: Approve for two hours
    PIM->>AZ: Create eligible to active assignment
    AZ-->>U: Access active and audited
    Note over PIM,AZ: Assignment expires automatically
```

Alongside activation, three capabilities complete the picture. **Access reviews** periodically ask owners to confirm that assignments and group memberships are still required, which catches drift that no automated rule detects. **Entitlement management** packages access as access packages with policies, so requesters get a time-bound bundle of groups, apps and sites instead of ad hoc assignments. **PIM for Groups** extends activation to group membership, which is how privileged access to Azure resources is usually granted at scale.

## Managed identities and workload identity federation

A managed identity removes credentials from code entirely: Azure issues and rotates the credential, and the application requests a token from the instance metadata endpoint.

| Type | Lifecycle | Sharing | Use when |
| --- | --- | --- | --- |
| System-assigned | Tied to the resource, deleted with it | One resource only | Single resource, no sharing requirement |
| User-assigned | Independent Azure resource | Attachable to many resources | Several resources need the same permissions, or you need to pre-authorise before deployment |
| Workload identity federation | Federated credential on an app registration | External platform identity | CI/CD and Kubernetes workloads that must not hold a secret |

```mermaid
flowchart TD
    A["Workload needs an Azure identity"] --> B{"Running inside Azure"}
    B -->|Yes| C{"More than one resource needs it"}
    C -->|Yes| D["User-assigned managed identity"]
    C -->|No| E["System-assigned managed identity"]
    B -->|No| F{"Runs in GitHub or Kubernetes"}
    F -->|GitHub Actions| G["Federated credential on an app registration"]
    F -->|AKS| H["Microsoft Entra Workload ID"]
    F -->|Other external| I["OIDC federation to a service principal"]
```

Workload identity federation is now the recommended way to let GitHub Actions deploy to Azure: the workflow requests a short-lived OIDC token, Azure validates the `sub` claim against the federated credential, and no publish profile or client secret exists in the repository. The same mechanism is available to AKS through Microsoft Entra Workload ID, where a Kubernetes service account is federated to an app registration.

## Hybrid identity

Organisations with on-premises Active Directory Domain Services need a synchronisation path. There are two supported options.

| Aspect | Microsoft Entra Connect | Microsoft Entra Cloud Sync |
| --- | --- | --- |
| Agent location | Server in the datacenter, can be the sync engine | Lightweight agents, cloud-managed |
| Topologies | Multiple forests, complex transformations, custom rules | Multi-forest with simpler scope, limited transformations |
| Failover | Requires a staging server | Deploy two or more agents for resilience |
| Writeback | Password, group and device writeback | Group writeback for cloud security groups |
| Best fit | Complex synchronisation requirements | Straightforward directory sync with high availability |

Both options handle password hash synchronisation and either option can be combined with pass-through authentication or federation. Directory synchronisation remains a batch process, so design group-based assignment in Azure rather than assigning users one by one.

## Azure Policy

Azure Policy evaluates resources against business rules. A **definition** contains the policy logic and a list of **effects**; an **initiative** (policy set) groups definitions toward one outcome, for example a regulatory standard.

| Effect | Behaviour | Typical use |
| --- | --- | --- |
| Deny | Blocks the non-compliant request | Restrict allowed regions or VM sizes |
| Audit | Records non-compliance without blocking | Baseline visibility before enforcement |
| Modify | Adds or changes properties during deployment | Enforce tags or managed identity settings |
| DeployIfNotExists | Deploys a related resource when missing | Enable diagnostics with a template |
| Append | Adds fields to the request | Force specific storage properties |
| AuditIfNotExists | Reports a missing related resource | Detect resources without a private endpoint |

```mermaid
stateDiagram-v2
    [*] --> Assigned
    Assigned --> Evaluating : Definitions evaluated on resources
    Evaluating --> Compliant : Resource satisfies the rule
    Evaluating --> NonCompliant : Deny blocks new resources
    NonCompliant --> Remediating : Remediation task with managed identity
    Remediating --> Compliant : deployIfNotExists or modify applied
    Compliant --> Exempted : Exemption granted with expiry
    Exempted --> Compliant : Exemption expires
```

Deploy the enforcement progressively: audit first to measure the blast radius, then deny for new resources, then remediate existing ones. **Remediation tasks** need a managed identity with permissions to change resources, and **exemptions** are time-bound waivers for documented exceptions so that compliance reporting stays meaningful.

```mermaid
mindmap
  root((Governance controls))
    n1["RBAC: who may do what"]
    n2["Policy: what may exist"]
    n3["Locks: prevent change or delete"]
    n4["Tags: accountability and cost"]
    n5["PIM: when access activates"]
    n6["Access reviews: confirm need"]
```

Resource locks are separate from policy and simpler: `CanNotDelete` and `ReadOnly` locks protect a resource from deletion or modification even for owners. Locks apply to the resource or resource group, must be removed before a controlled change, and are not a substitute for RBAC or backup.

## Tags, landing zones and policy as code

```mermaid
flowchart TD
    ULT["Tenant root group"] --> PLAT["Platform management group"]
    ULT --> LZ["Landing zones management group"]
    ULT --> DEC["Decommissioned management group"]
    PLAT --> ID["Identity subscription"]
    PLAT --> CON["Connectivity subscription"]
    PLAT --> MGM["Management subscription"]
    LZ --> CORP["Corp landing zone subscription"]
    LZ --> OLI["Online landing zone subscription"]
    POL["Policy initiative inherited from tenant root"] -.-> CORP
    POL -.-> OLI
```

A tag is a name-value pair, and tags are **not inherited** by default: policy with the `modify` effect (or the built-in inherit-tag policies) propagates them. That is why a tag strategy ships with policy rather than with a spreadsheet. Use a small mandatory set such as `costCenter`, `owner`, `environment` and `dataClassification`, and enforce the allowed values through policy parameters.

**Policy as code** means definitions and assignments live in Git, are reviewed like application code, and are deployed by pipeline. This makes policy changes auditable, testable in a non-production management group and reversible. An **Azure Landing Zone** is the reference architecture that packages management groups, policy initiatives, networking topology, logging and identity into a repeatable starting point, either as code from the Cloud Adoption Framework accelerators or through the Azure portal experience.

## Hands-on lab: Least privilege, policy and a lock

```bash
export RG=rg-gov-lab
export APP=app-gov-<uniquename>
az group create --name $RG --location swedencentral
az group show --name $RG --query "{id:id, tags:tags}" -o json
```

**What just happened:** a resource group exists and the returned `id` is the scope string you will use for role assignments and policy. Expect the full `/subscriptions/<subscription-id>/resourceGroups/...` path.

```bash
MI_ID=$(az identity create --resource-group $RG --name id-web --query id -o tsv)
MI_PRINCIPAL=$(az identity show --resource-group $RG --name id-web --query principalId -o tsv)
az role assignment create --assignee-object-id $MI_PRINCIPAL \
  --assignee-principal-type ServicePrincipal \
  --role "Key Vault Secrets User" --scope $MI_ID
az role assignment list --assignee $MI_PRINCIPAL --all -o table
```

**What just happened:** a user-assigned managed identity was created and granted exactly one data-plane role, scoped to the identity itself for the exercise. It has no Contributor access and no secret.

```bash
az policy definition create --name "allowed-locations-contoso" \
  --rules @allowed-locations.json --params @allowed-locations-params.json \
  --display-name "Allowed locations for contoso workloads"
az policy assignment create --name "deny-non-approved-regions" \
  --policy "allowed-locations-contoso" --scope "/subscriptions/<subscription-id>" \
  --params '{"listOfAllowedLocations":{"value":["swedencentral","westeurope"]}}' \
  --enforcement-mode Default
az policy state list --resource-group $RG --filter "complianceState eq 'NonCompliant'" -o table
```

**What just happened:** a custom policy definition was assigned at subscription scope, so deployments into other regions are now denied with a clear message. The compliance query lists anything already non-compliant, which is what a remediation task would target.

```bash
az policy assignment create --name "inherit-owner-tag" \
  --policy "Inherit a tag from the resource group if missing" \
  --scope "/subscriptions/<subscription-id>" --params '{"tagName":{"value":"owner"}}'
az lock create --name lock-norename --resource-group $RG --lock-type CanNotDelete
az lock list --resource-group $RG -o table
```

**What just happened:** a built-in tag inheritance initiative now propagates an `owner` tag, and a lock prevents accidental deletion of the whole lab resource group. Remember that a lock must be removed before an authorized delete, and clean up with `az lock delete --name lock-norename --resource-group $RG` followed by `az group delete --name $RG --yes --no-wait`.

## Best practices

| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Assign roles to groups, not users | Group membership is reviewable and automatable | Create an access group per job function and assign once |
| Keep privileged access eligible, not standing | Standing Owner is the biggest identity risk | Use PIM with MFA, approval and a two-hour window |
| Prefer managed identity over secrets | Nothing to rotate or leak | Grant the data-plane role at the narrowest scope |
| Use federation for pipelines | Removes secrets from repositories | Federate the OIDC subject to an app registration |
| Audit policy before enforcing | Deny surprises block delivery teams | Ship policy in audit mode, then switch to deny |
| Keep an exemption register | Undocumented exemptions break compliance reporting | Time-bound exemptions with an owner and expiry |
| Deploy policy from Git | Manual policy changes are untraceable | Store definitions and assignments in a repository |

## Common pitfalls

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| User has access despite no assignment | Assignment inherited from a higher scope | Review effective permissions at the resource scope |
| Custom role seems ignored | Missing `Actions` or incorrect `assignableScopes` | Compare against the built-in equivalent and re-test |
| Managed identity cannot read a secret | Role assigned at the wrong scope or wrong role | Assign `Key Vault Secrets User` on the vault, not the resource group |
| GitHub Actions still needs a secret | Federated credential missing or subject mismatch | Add the federated credential with the exact `sub` claim |
| Policy denies valid deployments | Allowed-locations list incomplete or parameters unset | Add the region, or move the assignment to audit temporarily |
| Remediation task reports failures | Remediation identity lacks permissions | Grant the deployment role on the assignment scope |
| Cannot delete a resource group | Resource lock or policy with deny effect | Remove the lock and check policy compliance |

## Knowledge check

1. **Q:** What is the difference between `NotActions` and a deny assignment? **A:** `NotActions` subtract from one definition but can be overridden by a broader assignment; deny assignments are platform-created and override allow assignments.
2. **Q:** When should you choose a user-assigned managed identity? **A:** When several resources need the same permissions, or when you must grant permissions before the consuming resource exists.
3. **Q:** What makes workload identity federation better than a client secret? **A:** The external platform presents a short-lived OIDC token, so no reusable secret is stored or rotated.
4. **Q:** Which policy effect fixes tags on existing resources? **A:** `modify`, applied through a remediation task because existing resources need to be changed after the fact.
5. **Q:** Are tags inherited automatically from a resource group? **A:** No. Inheritance requires policy, typically with the `modify` effect or the built-in inherit-tag definitions.
6. **Q:** What does an exemption do compared with a lock? **A:** An exemption waives policy evaluation for a resource, usually with an expiry; a lock prevents deletion or modification of the resource itself.

## Further reading

- [Azure role-based access control overview](https://learn.microsoft.com/azure/role-based-access-control/overview)
- [What is Privileged Identity Management](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-configure)
- [Managed identities for Azure resources](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview)
- [Workload identity federation](https://learn.microsoft.com/entra/workload-id/workload-identity-federation)
- [Azure Policy overview](https://learn.microsoft.com/azure/governance/policy/overview)
- [Resource locks](https://learn.microsoft.com/azure/azure-resource-manager/management/lock-resources)
- [Azure Landing Zone design areas](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/design-areas)

## Next steps

- [Next: Monitoring, observability and backup](./08-monitoring-observability-and-backup.md)
