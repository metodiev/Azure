# Infrastructure as Code on Azure

> Treat every Azure resource as reviewed, versioned source that any environment can be rebuilt from.

Infrastructure as code (IaC) on Azure means describing subscriptions, policies, networks and workloads in declarative files that a deployment engine reconciles against the live platform. At this level the hard problems are no longer "how do I write a template" but who owns deployment state, how drift is detected and reverted, how a change is promoted across many subscriptions with a reviewable diff, and how pipelines authenticate without stored secrets. This module compares the toolchains that matter on Azure, explains the state and idempotency realities behind all of them, and builds the pipeline patterns, including policy as code and GitOps, that make IaC safe at enterprise scale.

## Learning objectives
- Choose between ARM templates, Bicep, Terraform, Pulumi and the Azure Developer CLI using explicit criteria rather than team preference.
- Apply Bicep module registries, template specs, deployment stacks, parameter files and the linter to build a governed module library.
- Design Terraform remote state on Azure Storage with locking, versioning and per-environment partitioning, plus an import and drift-remediation workflow.
- Explain why declarative deployments are only as idempotent as the engine's view of state, and recognise the failure modes when that view is wrong.
- Wire IaC into CI/CD with what-if or plan review gates, approvals and OpenID Connect (OIDC) federated credentials instead of stored secrets.
- Operate pull-based GitOps on Azure Kubernetes Service (AKS) with Flux or Argo CD, and enforce policy as code with IaC scanning.

## Prerequisites
- [Module 4: Azure networking in depth](../02-intermediate/04-azure-networking-in-depth.md) and [Module 5: Azure storage in depth](../02-intermediate/05-azure-storage-in-depth.md) for the networks, private endpoints and the storage account used as a Terraform state backend.
- Contributor or Owner at a management group or subscription scope, plus rights to create app registrations for federated credentials.
- Azure CLI 2.60 or later, Bicep CLI (`az bicep install`), Terraform 1.6 or later, Git, and a GitHub or Azure DevOps organisation that supports OIDC.
- Confidence with JSON, YAML, one general-purpose language and Git branching.

## Declarative versus imperative
An imperative script encodes the steps an operator would have performed: create the group, test whether the account exists, then set a property. A declarative template encodes the desired end state and lets Azure Resource Manager (ARM) derive the operations, which makes it idempotent, reviewable and re-runnable, exactly what a pipeline needs. The nuance is that "declarative" describes the interface, not a guarantee: ARM, Bicep and Terraform are declarative front ends over the same control plane, and they diverge sharply when someone changes a resource outside the pipeline.

```mermaid
stateDiagram-v2
    [*] --> Author
    state "Author in branch" as Author
    state "Plan and review" as Plan
    state "Approval gate" as Approve
    state "Apply to environment" as Apply
    Author --> Plan
    Plan --> Approve
    Approve --> Apply
    Apply --> Author
```

| Aspect | Imperative scripts | Declarative templates |
| --- | --- | --- |
| Re-run behaviour | May duplicate work or fail | Converges towards declared state |
| Review quality | Logic traced by hand | The diff is the change |
| Drift visibility | Only if you script it | What-if or plan surfaces it |
| Rollback | Write the inverse script | Re-deploy the previous commit |

## Choosing a toolchain on Azure
There is no single winner. The decision follows existing platform standards, whether the estate is Azure-only, and how much general-purpose logic and unit testing the team actually needs.

| Tool | Language | State | Strong fit | Watch out for |
| --- | --- | --- | --- | --- |
| ARM templates | JSON | Azure-side deployment history | Policy definitions and generated artefacts | Verbose, painful to modularise by hand |
| Bicep | Domain-specific, transpiles to ARM | Azure-side deployment history | Azure-only estates needing day-one features | No multi-cloud, no plan file to approve byte for byte |
| Terraform | HCL | A state file you own | Multi-cloud, mature modules, strong plan review | State is yours to protect, provider lags new features |
| Pulumi | TypeScript, Python, Go, C# | Pulumi state backend | Real programming constructs and unit tests | Smaller Azure module ecosystem |
| Azure Developer CLI | YAML over Bicep or Terraform | Delegated to the underlying tool | Application-centric developer workflows | Not a governance tool, it composes others |

```mermaid
flowchart TD
    A["Existing platform standards"] --> B{"Already standardised on Terraform?"}
    B -->|Yes| C["Terraform with the azurerm provider"]
    B -->|No| D{"Azure-only estate needing day-one features?"}
    D -->|Yes| E["Bicep with a private module registry"]
    D -->|No| F{"Need programming constructs and unit tests?"}
    F -->|Yes| G["Pulumi with an Azure-native state backend"]
    F -->|No| H["Azure Developer CLI over Bicep or Terraform"]
    C --> I["Add plan gates, policy as code and drift alerts"]
    E --> I
    G --> I
    H --> I
```

> [!IMPORTANT]
> Mixing tools per team is acceptable; mixing tools per resource is not. Assign exactly one owner per resource type so two engines never fight over the same properties.

## Bicep in production
Bicep keeps ARM semantics while removing the ceremony: decorated parameters, variables, loops, conditions, modules and a registry for versioned reuse.

```bicep
@description('Deployment environment drives naming and SKU selection.')
@allowed(['dev', 'test', 'prod'])
param environment string

param location string = resourceGroup().location
param tags object = { environment: environment, managedBy: 'bicep' }

module storage 'br:contosoregistry.azurecr.io/bicep/modules/storage:v1.4.0' = {
  name: 'storage-${environment}'
  params: {
    name: toLower('contoso${environment}sa${uniqueString(resourceGroup().id)}')
    location: location
    tags: tags
    allowBlobPublicAccess: false
  }
}

resource plans 'Microsoft.Web/serverfarms@2023-12-01' = [for app in ['api', 'worker']: {
  name: 'contoso-${environment}-plan-${app}'
  location: location
  sku: { name: environment == 'prod' ? 'P1v3' : 'B1' }
}]
```

- **What-if** predicts create, modify, delete and no-change operations without touching anything: `az deployment group what-if --resource-group rg-contoso-dev --template-file main.bicep --parameters dev.bicepparam`.
- **Parameter files** (`.bicepparam`) remove retyped values: `using './main.bicep'` followed by `param environment = 'prod'` and `param location = 'westeurope'`.
- **Linter** rules in `bicepconfig.json` can fail a build; promote `no-hardcoded-env-urls` and `adminusername-should-not-be-literal` to `error`, keep `use-recent-api-versions` at `warning`.
- **Template specs** publish a versioned, organisation-scoped artefact consumers deploy without reading: `az ts create --name contoso-storage --version 1.0 --resource-group rg-templates --template-file storage.bicep`. **Deployment stacks** own the resource lifecycle and deny out-of-band change: `az stack group create --name stack-contoso-dev --resource-group rg-contoso-dev --template-file main.bicep --action-on-unmanage deleteResources --deny-settings-mode denyDelete`.

> [!NOTE]
> Stacks and template specs solve different problems: stacks govern lifecycle of a managed set of resources, template specs govern consumption of a curated artefact. Both compose with a Bicep module registry.

## Terraform on Azure
The `azurerm` provider is mature and predictable but changes the contract: you now own a state file containing every resource attribute, including values you would never commit. Remote state on Azure Storage gives locking through blob leases, and Entra ID authentication removes storage keys from the pipeline.

```hcl
terraform {
  required_providers {
    azurerm = { source = "hashicorp/azurerm", version = "~> 4.0" }
  }
  backend "azurerm" {
    resource_group_name  = "rg-contoso-tfstate"
    storage_account_name = "stcontosotfstate"
    container_name       = "platform"
    key                  = "prod.tfstate"
    use_azuread_auth     = true
  }
}

provider "azurerm" {
  features {}
  use_oidc = true
}

module "spoke_network" {
  source        = "git::https://example.internal/contoso/tf-modules.git//network/spoke?ref=v2.3.0"
  address_space = ["10.20.0.0/16"]
}
```

- **Locking and durability.** Enable blob versioning, soft delete and a delete lock on the state container; grant the pipeline only `Storage Blob Data Contributor` on that container.
- **State partitioning.** One state per environment and per lifecycle layer: network, platform, workload. Shared state causes change collisions between teams and slow plans.
- **Workspaces.** Use workspaces for ephemeral or identical environments; use separate backends whenever blast radius or approval requirements differ.
- **Import.** Adopt existing resources explicitly: `terraform import azurerm_resource_group.existing /subscriptions/<subscription-id>/resourceGroups/rg-legacy`, then reconcile configuration until plan is empty.
- **Drift detection.** `terraform plan -detailed-exitcode` returns exit code 2 when changes are pending, which a pipeline can treat as drift rather than a build failure.

## State, idempotency and drift
Idempotency is a property of the engine plus the accuracy of its view of the world. When that view diverges from reality, the next deployment either silently reverts a hotfix or fails in a way that resembles an outage.

| Drift cause | Symptom | Practical control |
| --- | --- | --- |
| Portal or CLI hotfix | Next deploy reverts the fix | Deny settings, deployment stacks, break-glass runbook |
| Manual scaling or policy override | Plan shows unexpected changes | Azure Policy deny effects and activity log alerts |
| Duplicate ownership | Two pipelines overwrite each other | One owner per resource type, with tags and stack naming |
| Provider or API version change | Schema differences in plan output | Pin provider versions, test in a canary subscription |

> [!CAUTION]
> Never commit Terraform state, service principal passwords or publish profiles. State files contain full resource payloads and are a common breach vector.

## CI/CD integration with plan gates
A good IaC pipeline is a review process with an execution step attached: the identity that plans must be the identity that applies, otherwise the approved diff is not the diff that ships. Federated credentials replace stored secrets by exchanging a repository OIDC token for a short-lived Azure token: `az ad app federated-credential create --id "<app-client-id>" --parameters '{"name":"github-prod","issuer":"https://token.actions.githubusercontent.com","subject":"repo:contoso/platform-iac:environment:prod","audiences":["api://AzureADTokenExchange"]}'`, then `az login --service-principal --username "<app-client-id>" --tenant "<tenant-id>" --federated-token "$ID_TOKEN"`. Scope the subject to an `environment:` or `ref:` claim rather than a wildcard, and grant the narrowest role at the narrowest scope.

```mermaid
sequenceDiagram
    participant Eng as Platform engineer
    participant CI as Pipeline runner
    participant Entra as Microsoft Entra ID
    participant ARM as Azure Resource Manager
    Eng->>CI: Push commit and open pull request
    CI->>Entra: Request an OIDC token for the workload identity
    Entra-->>CI: Short-lived access token
    CI->>ARM: Run what-if against the target scope
    ARM-->>CI: Predicted create, modify and delete operations
    CI-->>Eng: Post the plan as a pull request comment
    Eng->>CI: Approve the protected environment
    CI->>ARM: Deploy the reviewed template and parameters
    ARM-->>CI: Deployment results and refreshed drift baseline
```

## GitOps with Flux or Argo CD
Pull-based delivery inverts control: the cluster continuously reconciles itself against Git, so cluster state is auditable and rollback is a revert. Push pipelines remain the better fit for subscription-level resources that no in-cluster controller owns.

```mermaid
flowchart LR
    subgraph app["Application repository"]
        BUILD["Commit then build and push image"]
    end
    subgraph aks["AKS cluster"]
        FLUX["Flux or Argo CD controller"]
        WORK["Workload namespace"]
    end
    BUILD --> REG["Azure Container Registry"]
    BASE["Configuration repository manifests"] --> FLUX
    FLUX --> WORK
    REG --> WORK
```

| Concern | Flux | Argo CD |
| --- | --- | --- |
| Control model | Kubernetes-native controllers, no server UI required | Application-centric UI with project RBAC |
| Multi-tenancy | Repository and tenant isolation | Project scoping and sync windows |
| Azure integration | AKS extension and Azure Arc for Kubernetes | AKS extension and Azure Arc for Kubernetes |

## Policy as code and scanning
Policy as code moves enforcement from review comments to a machine-checkable gate, applied before deployment and continuously afterwards through Microsoft Defender for Cloud.

| Layer | Tool | What it catches |
| --- | --- | --- |
| Template lint | Bicep linter, ARM test toolkit | Deprecated API versions, hardcoded values, missing outputs |
| Terraform lint | tflint, `terraform validate` | Invalid sizes and module contract violations |
| Security scan | Checkov, Trivy configuration scanning | Public endpoints, missing encryption, permissive rules |
| Cloud posture | Defender for Cloud regulatory compliance | Resources that drifted out of the baseline |

Run `checkov -d infra --framework bicep,terraform`, `tflint --init && tflint --recursive`, and assign guardrails with `az policy assignment create --name "deny-public-ip" --policy "<policy-definition-id>" --scope "/providers/Microsoft.Management/managementGroups/mg-contoso"`.

## Environment promotion
Promotion is how a reviewed change reaches production, and the trade-off is blast radius against operational effort. For most platforms the efficient answer is a single trunk with per-environment parameter files, plus ring-based rollout for resources that carry user traffic.

```mermaid
quadrantChart
    title Promotion strategy trade-offs
    x-axis Blast radius low --> Blast radius high
    y-axis Operational effort low --> Operational effort high
    quadrant-1 High blast radius and high effort
    quadrant-2 Low blast radius and high effort
    quadrant-3 Low blast radius and low effort
    quadrant-4 High blast radius and low effort
    "Trunk with parameter files": [0.25, 0.25]
    "Branch per environment": [0.65, 0.6]
    "Ring based rollout": [0.78, 0.72]
```

```mermaid
flowchart TD
    A["Commit merged to trunk"] --> B["Deploy to the dev subscription"]
    B --> C{"Smoke tests and policy checks pass?"}
    C -->|No| Z["Fail the pipeline and revert the commit"]
    C -->|Yes| D["Deploy to the canary ring"]
    D --> E{"Golden signals within the SLO?"}
    E -->|No| Y["Roll back to the previous artefact"]
    E -->|Yes| F["Progressively roll out to remaining rings"]
    F --> G["Record the deployment and refresh drift baseline"]
```

## Hands-on lab: a governed Bicep module with what-if gates and drift detection
Build a small module library, deploy it through a deployment stack, cause drift deliberately, then remediate it.

**Phase 1 — Scaffold and lint.** Create `platform-iac` with a `modules/storage/storage.bicep`, add a `bicepconfig.json` that raises `use-recent-api-versions` to `warning`, then run `az bicep build --file main.bicep` and `az bicep lint --file main.bicep`. Expected outcome: the build emits `main.json` with no linter errors.

**Phase 2 — Review and deploy.** Publish the module with `az bicep publish --file modules/storage/storage.bicep --target br:contosoregistry.azurecr.io/bicep/modules/storage:v1.4.0`, then:
```bash
az group create --name rg-contoso-iac-dev --location westeurope
az deployment group what-if --resource-group rg-contoso-iac-dev --template-file main.bicep --parameters dev.bicepparam
az deployment group create --name deploy-iac-dev --resource-group rg-contoso-iac-dev --template-file main.bicep --parameters dev.bicepparam
```
Expected outcome: what-if reports a create for each resource and no deletions.

**Phase 3 — Cause drift and revert it.** Change a tag manually with `az storage account update --name stcontosoiacexample --resource-group rg-contoso-iac-dev --tags drift=manual`, then repeat the what-if. Expected outcome: the tag appears as a modify operation, proving declared state wins at the next deployment.

**Phase 4 — Govern the deployment set.**
```bash
az stack group create --name stack-contoso-iac-dev --resource-group rg-contoso-iac-dev --template-file main.bicep --action-on-unmanage deleteResources --deny-settings-mode denyDelete
az stack group show --name stack-contoso-iac-dev --resource-group rg-contoso-iac-dev
```
Expected outcome: the stack reports deny settings and a managed resource count you can reconcile.

**Validation.** `az deployment group list -o table` shows named, timestamped deployments; a Terraform variant of the lab returns exit code 2 from `terraform plan -detailed-exitcode` after manual drift; removing a resource from `main.bicep` and re-deploying the stack deletes it from Azure.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| One owner per resource type | Prevents two engines fighting over the same properties | Record ownership per resource type in a platform decision record |
| Partition state per environment and layer | Limits blast radius and change collisions | Separate state containers or keys, one stack per environment |
| Review the plan, not the template | Templates hide the real diff | Require plan or what-if output before approving a pull request |
| Avoid long-lived pipeline secrets | Stored credentials are the most common breach path | Federated credentials with tight subjects and narrow roles |
| Pin module and provider versions | Reproducible deployments over time | Immutable registry tags, provider constraints upgraded by pull request |
| Deny out-of-band change | Drift is both a reliability and a security risk | Stack deny settings, policy effects, alerted break-glass runbook |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Deployment reverts a manual hotfix | Declared state differs from live state | Model the change in code or add an explicit, alerted exception |
| `ResourceGroupNotFound` on deploy | Wrong scope or missing resource group | Deploy at subscription scope or create the group in a dedicated module |
| Plan approved then apply fails | Plan and apply used different identities or state | Pin both steps to the same federated identity and backend key |
| Terraform state locked or corrupt | Interrupted run left a lease, or state is shared | Remove the lease deliberately, rescope state, enable versioning |
| Secrets visible in deployment history | Parameters passed as plain strings | Key Vault references, managed identity, secure parameters |
| Module upgrade breaks consumers | No version discipline | Publish immutable tags, test in dev, treat major versions as breaking |

## Knowledge check
1. **Q:** Why is a declarative template not automatically idempotent?  **A:** Idempotency depends on the engine's view of existing state; manual changes, duplicate owners and non-deterministic naming make the same template produce different results, so scope, state and ownership must be controlled.
2. **Q:** When is Terraform a better fit than Bicep on Azure?  **A:** When the estate spans multiple clouds or providers, when mature community modules and byte-for-byte plan review outweigh day-one Azure feature coverage, or when the platform standard is already Terraform.
3. **Q:** What do deployment stacks add over a plain resource group deployment?  **A:** They track which resources belong to a managed set, can delete resources removed from the template, and apply deny settings that block or audit out-of-band changes.
4. **Q:** Why must the identity that produces the plan also apply it?  **A:** Different identities hold different permissions and see different existing state, so the predicted diff is untrustworthy and the approved change may not match what executes.
5. **Q:** How do federated credentials reduce risk compared with service principal secrets?  **A:** They exchange a repository-issued OIDC token for a short-lived Azure token scoped to a specific environment or branch, so no reusable secret exists to leak or rotate.

## Further reading
- [Bicep documentation](https://learn.microsoft.com/azure/azure-resource-manager/bicep/overview)
- [Bicep what-if deployments](https://learn.microsoft.com/azure/azure-resource-manager/bicep/deploy-what-if)
- [Bicep linter rules](https://learn.microsoft.com/azure/azure-resource-manager/bicep/linter)
- [Deployment stacks](https://learn.microsoft.com/azure/azure-resource-manager/bicep/deployment-stacks)
- [Store Terraform state in Azure Storage](https://learn.microsoft.com/azure/developer/terraform/store-state-in-azure-storage)

## Next steps
- [Next: Enterprise networking and hybrid connectivity](./02-enterprise-networking-and-hybrid-connectivity.md)
