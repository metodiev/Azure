# AZ-900 Domain 3: Describe Azure Management and Governance

> Cover 30–35% of the AZ-900 exam by learning how Azure is priced, governed, deployed and monitored — the toolset every answer in this domain is really about.

Domain 3 is the operating layer of Azure Fundamentals: cost management, governance and compliance, deployment and management tools, and monitoring. It is the second-largest domain, and almost every question here is a matching exercise between a described problem and the one tool or feature designed for it. Study it by pairing each tool with the problem it solves, then rehearse the pairs until you can move in both directions — problem to tool, and tool to purpose.

## Exam objectives covered in this module

**Describe cost management in Azure**

- Describe factors that can affect costs in Azure
- Explore the pricing calculator
- Describe cost management capabilities in Azure
- Describe the purpose of tags

**Describe features and tools in Azure for governance and compliance**

- Describe the purpose of Microsoft Purview in Azure
- Describe the purpose of Azure Policy
- Describe the purpose of resource locks

**Describe features and tools for managing and deploying Azure resources**

- Describe the Azure portal
- Describe Azure Cloud Shell, Azure CLI, and Azure PowerShell
- Describe the purpose of Azure Arc
- Describe infrastructure as code (IaC)
- Describe Azure Resource Manager (ARM) and ARM templates

**Describe monitoring tools in Azure**

- Describe the purpose of Azure Advisor
- Describe Azure Service Health
- Describe Azure Monitor, including Log Analytics, Azure Monitor alerts, and Azure Monitor Application Insights

## How to use this module

- Read each objective wording first, then the matching explanation, because this domain is tested as purpose statements more than as definitions.
- Use the decision diagrams to memorize the boundaries between tools that sound similar, such as Azure Policy, RBAC and resource locks.
- Follow the cross-links when you want to see a tool in practice; the tutorial modules go beyond exam depth.
- Run the lab on a subscription you can delete afterwards — governance is much easier to remember once you have applied a lock and a budget yourself.

## Describe cost management in Azure

### Objective coverage

- **Describe factors that can affect costs in Azure** — The largest factor is what you consume: the resource type and its size or SKU or tier, measured in units such as hours, gigabytes stored and transactions processed. Region matters because prices differ by location, and network traffic matters because bandwidth charges apply to data leaving Azure and, in some cases, moving between regions. Storage cost depends on the type, the access tier and the redundancy option you choose, and subscription type affects the rates and discounts you receive. Azure Marketplace third-party offerings are billed separately, and licensing arrangements such as Azure Hybrid Benefit change the total. Read the meter, the region and the traffic, and you can predict most of the bill before deploying. [Module 9: Cost management and SLAs](../01-beginner/09-cost-management-and-slas.md) shows the metering details, while [cost optimization and FinOps](../04-expert/05-cost-optimization-and-finops.md) covers optimization at scale.
- **Explore the pricing calculator** — The Azure pricing calculator lets you build an estimate from real service configurations: pick a service such as a virtual machine, choose the region, size, operating system and commitment options, and add as many services as the solution needs. You can adjust support and licensing choices, then share the estimate as a link or export it for a business case, with no subscription or deployment required. The distinct tool is the total cost of ownership calculator, which compares running a workload in your own datacenter with running it in Azure, including on-premises hardware, power and labour assumptions. Remember the split for the exam: pricing calculator for the monthly cost of planned Azure services, TCO calculator for the comparison against on-premises. Current rates are always on the official pricing pages, so quote structure rather than numbers.
- **Describe cost management capabilities in Azure** — Azure Cost Management and Billing is the built-in toolset: cost analysis, which lets you group and filter by resource, resource group, service, tag or time period and shows forecasts; budgets, which track spend against a threshold and raise alerts by email or action group; and recommendation surfaces that suggest resizing, shutting down idle resources or buying reservations. Exports send raw cost and usage data to storage or Power BI so finance can reconcile invoices, and cost allocation splits shared costs across teams. It works at management group, subscription, resource group and resource scope, so a large organization can delegate responsibility to the same boundaries it uses for access. Pair the tool with process: budgets only help if someone owns the alert.
- **Describe the purpose of tags** — Tags are name-value metadata pairs applied to resources, resource groups and subscriptions, declared at creation or added later. Their main purposes are cost allocation and reporting, organization and ownership, automation (for example "shut down everything tagged as non-production at night") and compliance evidence grouping. Tags are not inherited by child resources by default, so consistency comes from policy or convention rather than from the hierarchy, and they can be enforced with Azure Policy. A resource group tag does not automatically appear on the resources inside it, which is a common exam trap. Use one standard tag set everywhere: `Environment`, `Owner`, `CostCenter` and `Application`.

```mermaid
flowchart LR
    F["Factors that affect cost"] --> T["Resource type and SKU or tier"]
    F --> C["Consumption: time, gigabytes, transactions"]
    F --> R["Region and network traffic"]
    F --> S["Storage type, tier and redundancy"]
    F --> B["Subscription type and licensing"]
    F --> M["Azure Marketplace third-party offers"]
```

```mermaid
flowchart TD
    Q1{"What are you estimating?"}
    Q1 -->|"Monthly cost of planned Azure services"| PC["Azure pricing calculator"]
    Q1 -->|"Difference from running it in your own datacenter"| TCO["Total cost of ownership calculator"]
    PC --> OUT["Share or export the estimate, then compare with monitored actual spend"]
    TCO --> OUT
```

```mermaid
flowchart TD
    CM["Azure Cost Management and Billing"] --> CA["Cost analysis: group, filter, forecast"]
    CM --> BU["Budgets with alerts when thresholds are crossed"]
    CM --> RE["Recommendations: resize, shut down, reserve"]
    CM --> EX["Exports for finance and Power BI"]
    CM --> AL["Cost allocation by tag and scope"]
```

## Describe features and tools in Azure for governance and compliance

### Objective coverage

- **Describe the purpose of Microsoft Purview in Azure** — Microsoft Purview is the data governance, risk and compliance family: it builds a unified data map across Azure, on-premises and multicloud sources, catalogs data assets so people can find and understand them, and automatically classifies sensitive information. Sensitivity labels, access policies, lineage and protection controls follow the data wherever it lives, which is what makes compliance reporting and audit evidence practical rather than manual. In Azure the emphasis is cataloging, classification and governance over a sprawling estate; in Microsoft 365 the same brand covers data loss prevention, retention and eDiscovery. Its purpose on the exam is understanding and protecting your data estate and demonstrating compliance. [Data platform and analytics](../03-advanced/07-data-platform-and-analytics.md) shows catalog and governance in a working platform.
- **Describe the purpose of Azure Policy** — Azure Policy evaluates resources against rules and can deny, audit, append, modify or remediate them, so that standards apply across a scope instead of depending on human diligence. A policy definition describes a condition and an effect, an initiative groups definitions into a standard such as a regulatory baseline, and an assignment applies them at a management group, subscription or resource group where inheritance carries them downward. The compliance dashboard shows which resources are compliant and drives remediation of existing resources, not just new deployments. Common examples are allowed regions, required tags and permitted virtual machine sizes. It complements rather than replaces Azure RBAC: RBAC decides who can act, Policy decides whether the result is allowed.
- **Describe the purpose of resource locks** — Resource locks prevent accidental deletion or modification of a resource, its resource group or its subscription. `CanNotDelete` allows reading and updating but blocks deletion, while `ReadOnly` blocks both deletion and updates, which can also break operations that quietly write, such as rotating keys or writing logs. Locks are inherited by child resources and require elevated permissions to create or remove, so a support engineer cannot simply bypass one. They are preventive and targeted, which is exactly how they differ from Azure Policy: Policy enforces configuration standards at scale, a lock protects one specific resource through a change window. Apply locks to production gateways, storage accounts holding regulated data and anything expensive to rebuild. [Module 3: Azure resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md) covers the surrounding governance model.

```mermaid
flowchart LR
    SRC["Data in Azure, on-premises and other clouds"] --> MAP["Unified data map"]
    MAP --> CAT["Data catalog and lineage"]
    MAP --> CLS["Automated classification of sensitive data"]
    CLS --> POL["Access policies and protection"]
    CAT --> COMP["Compliance and risk reporting"]
    POL --> COMP
```

```mermaid
flowchart TD
    Q1{"What are you controlling?"}
    Q1 -->|"Who can act on resources"| RBAC["Azure RBAC role assignments"]
    Q1 -->|"Whether a configuration is allowed"| POL["Azure Policy definitions and initiatives"]
    Q1 -->|"Accidental deletion or change of one resource"| LOCK["Resource locks"]
    POL --> SCOPE["Assignments inherit down management groups, subscriptions and resource groups"]
    RBAC --> SCOPE
    LOCK --> SCOPE
```

```mermaid
stateDiagram-v2
    state "No lock" as S1
    state "CanNotDelete lock" as S2
    state "ReadOnly lock" as S3
    [*] --> S1
    S1 --> S2: delete blocked, updates allowed
    S2 --> S3: delete and updates blocked
    S3 --> S2: ReadOnly removed
    S2 --> S1: lock removed for the change window
```

## Describe features and tools for managing and deploying Azure resources

### Objective coverage

- **Describe the Azure portal** — The Azure portal is a web-based unified console for building, managing and monitoring everything in your subscriptions, reachable from any modern browser with no local installation. It offers guided wizards, dashboards you can pin and customize, a searchable resource list and an embedded Cloud Shell, which makes it the best place to explore an unfamiliar service or complete a one-off task. Because it is graphical and imperative, it is harder to repeat consistently than command-line or template-based approaches, and there is no review step before changes take effect. Use it to learn, to troubleshoot and to verify, not as the primary path for repeated production deployments. [Module 4: Azure portal, CLI, PowerShell and Cloud Shell](../01-beginner/04-azure-portal-cli-powershell-cloud-shell.md) works through the alternative tools.
- **Describe Azure Cloud Shell, Azure CLI, and Azure PowerShell** — Azure Cloud Shell is an authenticated browser-based shell, available in Bash or PowerShell, with common tools preinstalled and persistent files kept in an Azure file share — which makes it the answer whenever a question says "no local installation". Azure CLI is the cross-platform command-line interface (`az` commands) that works locally, in Cloud Shell or in a pipeline, and Azure PowerShell is the equivalent using the Az module with Verb-Noun cmdlets, favored by administrators who already automate with PowerShell. Both are imperative and scriptable, both authenticate through Microsoft Entra ID, and both call Azure Resource Manager behind the scenes, so anything the portal can do is scriptable. Choose CLI or PowerShell for repeatability and automation, and Cloud Shell when the machine you are on has nothing installed. Example: `az group list --output table` and `Get-AzResourceGroup` return the same inventory.
- **Describe the purpose of Azure Arc** — Azure Arc extends Azure's management and governance plane to resources that live outside Azure: on-premises servers and Kubernetes clusters, databases, and machines in other clouds such as AWS or GCP. Connected resources appear in Azure as resources in a resource group, so you can apply Azure RBAC, Azure Policy, tags, Azure Monitor and Microsoft Defender for Cloud to them with the same tools you use for native Azure resources. Its purpose is a single control plane for hybrid and multicloud estates without moving the workload itself into Azure. A scenario that says "manage on-premises servers with Azure Policy and Monitor" is an Azure Arc question, not an Azure Migrate one. See [Enterprise networking and hybrid connectivity](../03-advanced/02-enterprise-networking-and-hybrid-connectivity.md).
- **Describe infrastructure as code (IaC)** — Infrastructure as code means describing your infrastructure declaratively in files that live in source control, then deploying those files instead of clicking through consoles. The benefits follow from that: environments become reproducible and consistent, changes are reviewable in pull requests, deployments are idempotent and repeatable across development, test and production, and rebuilding a lost environment is a pipeline run rather than a project. In Azure the options are ARM templates, Bicep as a friendlier language over them, and third-party tools such as Terraform, all deployed through pipelines. The concept to hold onto for the exam is that IaC is a practice supported by tools, not a single Azure service. [Infrastructure as Code on Azure](../03-advanced/01-infrastructure-as-code-on-azure.md) and [DevOps and CI/CD at scale](../03-advanced/05-devops-and-cicd-at-scale.md) show it end to end.
- **Describe Azure Resource Manager (ARM) and ARM templates** — Azure Resource Manager is the deployment and management layer for Azure: portal, CLI, PowerShell, SDKs and templates all send requests to ARM, which authenticates with Microsoft Entra ID, checks authorization and policy, then asks the responsible resource providers to create the resources. ARM templates are declarative JSON documents that describe the resources a solution needs, their configuration and their dependencies, with parameters for values that change per environment and outputs for values you need afterwards. Deployment is idempotent — redeploying the same template converges on the same state rather than duplicating resources — and templates can be versioned, exported and shared. Bicep compiles to ARM JSON while being far easier to read, which is why it is the recommended authoring language. [Enterprise landing zones and governance at scale](../04-expert/01-enterprise-landing-zones-and-governance-at-scale.md) shows templates used as governance enforcement. A deliberately small template shows the four sections you will see in every file — parameters, variables, resources and outputs:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": { "storageName": { "type": "string" } },
  "variables": {},
  "resources": [ { "type": "Microsoft.Storage/storageAccounts", "apiVersion": "2023-01-01",
      "name": "[parameters('storageName')]", "location": "[resourceGroup().location]" } ],
  "outputs": { "storageId": { "type": "string", "value": "[resourceId('Microsoft.Storage/storageAccounts', parameters('storageName'))]" } }
}
```

```mermaid
flowchart TD
    P["Azure portal"] --> ARM["Azure Resource Manager"]
    CLI["Azure CLI and Azure PowerShell"] --> ARM
    IAC["Infrastructure as code: ARM templates and Bicep"] --> ARM
    ARM --> RP["Resource providers create and manage the resources"]
    ARC["Azure Arc"] --> EXT["Servers, Kubernetes and databases outside Azure"]
    ARC --> GOV["Azure Policy, RBAC and Monitor applied to them"]
```

```mermaid
sequenceDiagram
    participant D as Developer or pipeline
    participant ARM as Azure Resource Manager
    participant PR as Resource provider
    participant R as Deployed resources
    D->>ARM: Submits a template with parameters
    ARM->>ARM: Authenticates with Microsoft Entra ID and checks RBAC and Policy
    ARM->>PR: Requests each resource in dependency order
    PR->>R: Creates or updates the resources
    R-->>ARM: Returns provisioning state
    ARM-->>D: Returns the deployment result and outputs
```

## Describe monitoring tools in Azure

### Objective coverage

- **Describe the purpose of Azure Advisor** — Azure Advisor is a free personalised recommendation engine that analyses your deployed resources and configuration and proposes improvements in five categories: reliability, security, performance, cost and operational excellence. Recommendations are prioritized and tagged with an impact and an effort hint, and each one explains the reasoning and the fix, such as resizing an underused virtual machine or enabling soft delete on storage. It is advisory only — Advisor never changes anything for you, and it reports on best practice rather than on live incidents. The exam distinction to remember is that Advisor suggests improvements, while Service Health reports Azure incidents and Azure Monitor reports on your own workloads. Use it monthly and triage the security and cost categories first. [Cost optimization and FinOps](../04-expert/05-cost-optimization-and-finops.md) explores the cost category in depth.
- **Describe Azure Service Health** — Azure Service Health tells you what is happening to the Azure platform itself, personalised to your subscriptions, services and regions, including active service issues, planned maintenance, health advisories and security advisories. Because it is scoped to your resources, it filters out global noise and tells you whether an incident affects you, with a root-cause analysis afterwards and a downloadable notification history. You can configure service health alerts so the right people are paged when an incident, maintenance window or advisory matches their subscriptions. Resource Health is the per-resource companion and answers whether one specific virtual machine or database is available. Together they answer "is it Azure or is it us" long before logs are involved. See [Module 9: Cost management and SLAs](../01-beginner/09-cost-management-and-slas.md) and [monitoring, observability and backup](../02-intermediate/08-monitoring-observability-and-backup.md).
- **Describe Azure Monitor, including Log Analytics, Azure Monitor alerts, and Azure Monitor Application Insights** — Azure Monitor is the full-stack observability platform for your own workloads: it collects metrics and logs from Azure resources, guest operating systems, containers, applications and even on-premises machines, and turns them into dashboards, workbooks and notifications. Log Analytics workspaces are where log data lands and where you query it with Kusto Query Language, joining, filtering and aggregating signals across resources. Azure Monitor alerts evaluate metric, log or activity-log conditions and fire action groups, which notify people or trigger automation such as a runbook or autoscale action. Application Insights is the application performance monitoring feature for live applications, capturing request rates, failures, dependencies and distributed traces so you can find the slow dependency rather than the symptom. Metrics tell you something is wrong, logs tell you why, alerts tell the right person, and Application Insights connects the two for application code. [Operational excellence and SRE at scale](../04-expert/09-operational-excellence-and-sre-at-scale.md) extends this into practice.

```mermaid
flowchart TD
    Q1{"What do you need to know?"}
    Q1 -->|"Best practice recommendations for my resources"| AD["Azure Advisor"]
    Q1 -->|"Is the Azure platform healthy in my regions"| SH["Azure Service Health"]
    Q1 -->|"Metrics, logs, alerts and traces for my workloads"| MON["Azure Monitor"]
    MON --> LA["Log Analytics workspaces and KQL queries"]
    MON --> AL["Alerts with action groups"]
    MON --> AI["Application Insights for live applications"]
    SH --> RH["Resource Health for one specific resource"]
```

## Hands-on lab: tag, budget, lock and observe a small resource

Use a free or pay-as-you-go subscription. Substitute a unique suffix for the storage account name.

1. **Create a tagged resource group.** Tags are the foundation of chargeback, so start with them.

```bash
az group create --name rg-az900-gov --location eastus --tags Environment=Lab Owner=you@example.com CostCenter=1234
```

2. **Add a resource and tag it individually**, then confirm that the resource group tag did not automatically appear on the resource.

```bash
az storage account create --name staz900gov<unique> --resource-group rg-az900-gov \
  --location eastus --sku Standard_LRS --kind StorageV2
ST_ID=$(az storage account show --name staz900gov<unique> --resource-group rg-az900-gov --query id --output tsv)
az tag update --resource-id "$ST_ID" --operation Merge --tags Environment=Lab Owner=you@example.com
az tag list --resource-id "$ST_ID" --output table
```

3. **Set a budget.** In the portal open Cost Management and Billing, select your subscription, then Budgets and add a monthly budget with an alert threshold. Cost analysis next shows spend grouped by tag, which is the reporting benefit of step 2.
4. **Assign a policy.** In the portal open Azure Policy, select Definitions, choose the built-in "Allowed locations" policy, and assign it to your subscription with a single allowed region. Then try creating a resource in another region to see the denial.
5. **Protect the resource group with a lock** and prove that the lock works.

```bash
az lock create --name lab-do-not-delete --lock-type CanNotDelete --resource-group rg-az900-gov
az group delete --name rg-az900-gov --yes    # expected to fail while the lock exists
```

6. **Query logs with Log Analytics.** Create a workspace, then run a query — in Cloud Shell you can use either shell; the PowerShell example uses the Az module that is already authenticated.

```bash
az monitor log-analytics workspace create --workspace-name law-az900-gov --resource-group rg-az900-gov
LAW_ID=$(az monitor log-analytics workspace show --workspace-name law-az900-gov \
  --resource-group rg-az900-gov --query customerId --output tsv)
az monitor log-analytics query -w "$LAW_ID" --analytics-query "AzureActivity | take 10" --output table
```

```powershell
Get-AzResourceGroup -Name rg-az900-gov | Select-Object ResourceGroupName, Tags
Get-AzResourceLock -ResourceGroupName rg-az900-gov
```

7. **Review Advisor recommendations** for the subscription to see the security, cost and reliability categories in your own environment.

```bash
az advisor recommendation list --output table
```

8. **Cleanup** — remove the lock first, because a `CanNotDelete` lock blocks the deletion of the resource group, then delete everything.

```bash
az lock delete --name lab-do-not-delete --resource-group rg-az900-gov
az group delete --name rg-az900-gov --yes --no-wait
```

**Expected outcome:** a tagged resource group and storage account visible in cost analysis, a budget that alerts, a policy that blocks out-of-region deployments, a lock that prevents deletion until it is removed, a Log Analytics workspace answering queries, and a list of Advisor recommendations.

## Exam tips

- This domain tests purposes, not procedures: when two answers both sound plausible, choose the tool whose stated purpose matches the scenario exactly.
- Keep the monitoring trio straight — Advisor recommends future improvements, Service Health reports Azure platform incidents, Azure Monitor reports on your own workloads.
- Distinguish Azure Policy from Azure RBAC from resource locks in every governance question: policy decides what configuration is allowed, RBAC decides who may act, locks protect one resource from change.
- Tags are not inherited from resource groups to resources, and a lock is inherited from a parent scope down to children — the two inheritance rules are opposite and are frequently swapped in distractors.
- The passing score is 700 out of 1000, and logistics change; confirm question counts and duration on the official exam page rather than memorizing them.
- If an answer mentions costs of on-premises hardware, the question is about the TCO calculator, not the pricing calculator.

## Best practices

| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Standardize a small tag set | Reporting and automation only work if the same keys exist everywhere | Define `Environment`, `Owner`, `CostCenter` and `Application`, then enforce presence with Azure Policy |
| Budget every subscription and lab | Consumption-based pricing hides surprises until the invoice | Create budgets with alert thresholds and assign an owner to each alert |
| Prefer templates over portal builds for repeatable work | Console work cannot be reviewed, diffed or replayed | Express environments in Bicep or ARM templates stored in source control and deployed by pipeline |
| Assign policy at the highest sensible scope | Inheritance prevents per-subscription drift | Start at management group or subscription scope and add narrow exceptions |
| Lock the resources that are painful to rebuild | Accidental deletion is more common than malicious deletion | Apply `CanNotDelete` to production gateways, shared storage and identity resources |
| Alert on symptoms your users feel | Metric noise drains trust in monitoring | Define alerts on availability, latency and error rate, and route them through action groups with clear ownership |

## Common pitfalls

| Symptom or wrong answer | Likely cause | Correct understanding |
| --- | --- | --- |
| Expecting resource group tags to appear on the resources inside | Assuming tags inherit like policy | Tags are not inherited; apply them explicitly or enforce them with Azure Policy |
| Choosing Azure Policy when the requirement is to stop one resource being deleted | Confusing prevention with enforcement | Resource locks prevent deletion or modification of a specific resource; policy evaluates configuration compliance |
| Believing Advisor can fix problems automatically | Over-reading "recommendation" | Advisor only advises; changes are yours, or Azure Policy remediation handles specific cases |
| Using Service Health for application failures | Mixing platform status with workload telemetry | Service Health reports Azure incidents and maintenance; your application's errors live in Azure Monitor and Application Insights |
| Expecting `ReadOnly` locks to be harmless | Overlooking operations that write as a side effect | ReadOnly blocks updates too, and can break tools that require a write or key-listing operation |
| Quoting fixed prices from memory | Prices and SKUs change continuously | Describe what drives cost and link to the official pricing pages and calculator |

## Knowledge check

1. **Q:** Which tool estimates the monthly cost of a planned Azure solution, and which compares Azure with an on-premises datacenter?  **A:** The Azure pricing calculator estimates Azure service costs; the total cost of ownership calculator compares Azure with on-premises running costs.
2. **Q:** A team must prevent anyone, including subscription owners, from deleting a production storage account. What do you apply?  **A:** A `CanNotDelete` resource lock on the storage account, which blocks deletion until the lock is removed by someone with permission.
3. **Q:** Which Azure feature applies rules such as allowed regions and required tags across many subscriptions and reports compliance?  **A:** Azure Policy, assigned at a management group or subscription scope so that inheritance reaches all resources under it.
4. **Q:** What does Azure Arc make possible for on-premises servers?  **A:** Managing and governing them with Azure services such as RBAC, Policy, tags, Monitor and Defender for Cloud, without moving the servers into Azure.
5. **Q:** Which monitoring component stores and queries log data with KQL, and which one traces requests inside your application?  **A:** Log Analytics workspaces store and query logs with Kusto Query Language; Application Insights provides application performance monitoring and distributed traces.

## Further reading

- [Exam AZ-900: Microsoft Azure Fundamentals](https://learn.microsoft.com/credentials/certifications/exams/az-900/)
- [Azure Cost Management and Billing documentation](https://learn.microsoft.com/azure/cost-management-billing/)
- [Azure Policy overview](https://learn.microsoft.com/azure/governance/policy/overview)
- [Microsoft Purview documentation](https://learn.microsoft.com/purview/)
- [Azure Arc overview](https://learn.microsoft.com/azure/azure-arc/overview)
- [Azure Monitor overview](https://learn.microsoft.com/azure/azure-monitor/overview)

## Next steps

- [Next: AZ-900 objective coverage map](./04-objective-coverage-map.md)
