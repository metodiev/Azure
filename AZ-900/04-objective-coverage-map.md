# AZ-900 Objective Coverage Map

> The bridge between the exam and the repository: every official objective bullet, where it is taught, how deep the tutorial tracks go, and what you must read here because nothing else covers it.

This file is the control document for your revision. Use it two ways: before you start, to plan what to read; after each practice exam, to find the exact module to restudy for every question you got wrong. If a row says the tutorial track is only partial, the AZ-900 study file is your primary source and the tutorial module is optional depth.

## How to read this map

```mermaid
flowchart LR
    Q["Practice exam question<br/>answered incorrectly"] --> R["Find the topic in Part B<br/>of the practice exam"]
    R --> M["Look the topic up in this map"]
    M --> S{"Is the tutorial<br/>track complete?"}
    S -->|Yes| T["Restudy the tutorial module"]
    S -->|Partial or none| A["Restudy the AZ-900 study file"]
    T --> V["Re-attempt the question"]
    A --> V
    V --> P{"Score above<br/>target?"}
    P -->|No| Q
    P -->|Yes| D["Book the exam"]
```

Legend for the **Tutorial track** column:

| Symbol | Meaning |
| --- | --- |
| Complete | The beginner module teaches this at or above exam depth. Reading it is sufficient. |
| Partial | The concept appears, but the exam expects more precision or a specific term. The AZ-900 study file is your primary source. |
| Expert only | Coverage exists only in the advanced or expert tracks, far beyond exam depth. Study the AZ-900 file instead. |
| This pack | No coverage elsewhere in the repository before this pack was written. The AZ-900 study file is the only source. |

```mermaid
pie showData
    title Coverage of exam objectives by source
    "Complete in beginner track" : 44
    "Partial - AZ-900 file is primary" : 7
    "Expert only or this pack" : 6
```

## Domain 1: Describe cloud concepts (25–30%)

Study file: [01-cloud-concepts.md](./01-cloud-concepts.md)

| Official objective | Tutorial track | Where to study |
| --- | --- | --- |
| Define cloud computing | Complete | [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) |
| Describe the shared responsibility model | Complete | [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) |
| Define cloud models, including public, private, and hybrid | Complete | [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) |
| Identify appropriate use cases for each cloud model | Complete | [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) |
| Describe the consumption-based model | Complete | [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) |
| Compare cloud pricing models | Complete | [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md), [Cost management and SLAs](../01-beginner/09-cost-management-and-slas.md) |
| Describe serverless | Complete | [Compute fundamentals](../01-beginner/05-azure-compute-fundamentals.md) |
| Describe the benefits of high availability and scalability in the cloud | Complete | [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) |
| Describe the benefits of reliability and predictability in the cloud | Complete | [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) |
| Describe the benefits of security and governance in the cloud | Complete | [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md), [Identity and security fundamentals](../01-beginner/08-azure-identity-and-security-fundamentals.md) |
| Describe the benefits of manageability in the cloud | Complete | [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) |
| Describe infrastructure as a service (IaaS) | Complete | [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) |
| Describe platform as a service (PaaS) | Complete | [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) |
| Describe software as a service (SaaS) | Complete | [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) |
| Identify appropriate use cases for each cloud service type | Complete | [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) |

## Domain 2: Describe Azure architecture and services (35–40%)

Study file: [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md)

| Official objective | Tutorial track | Where to study |
| --- | --- | --- |
| Describe Azure regions, region pairs, and sovereign regions | Complete | [Azure global infrastructure](../01-beginner/02-azure-global-infrastructure.md) |
| Describe availability zones | Complete | [Azure global infrastructure](../01-beginner/02-azure-global-infrastructure.md) |
| Describe Azure datacenters | Partial | [Azure global infrastructure](../01-beginner/02-azure-global-infrastructure.md), then [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| Describe Azure resources and resource groups | Complete | [Resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md) |
| Describe subscriptions | Complete | [Resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md) |
| Describe management groups | Complete | [Resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md) |
| Describe the hierarchy of resource groups, subscriptions, and management groups | Complete | [Resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md) |
| Compare compute types, including containers, virtual machines, and functions | Complete | [Compute fundamentals](../01-beginner/05-azure-compute-fundamentals.md) |
| Describe virtual machine options, including Azure virtual machines, Virtual Machine Scale Sets, availability sets, and Azure Virtual Desktop | Complete | [Compute fundamentals](../01-beginner/05-azure-compute-fundamentals.md), [Azure global infrastructure](../01-beginner/02-azure-global-infrastructure.md), [Virtual machines in depth](../02-intermediate/01-virtual-machines-in-depth.md) |
| Describe the resources required for virtual machines | Partial | [Compute fundamentals](../01-beginner/05-azure-compute-fundamentals.md), then [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| Describe application hosting options, including web apps, containers, and virtual machines | Complete | [Compute fundamentals](../01-beginner/05-azure-compute-fundamentals.md), [App Service and web hosting](../02-intermediate/02-app-service-and-web-hosting.md) |
| Describe virtual networking, including the purpose of Azure virtual networks, subnets, peering, Azure DNS, Azure VPN Gateway, and ExpressRoute | Complete | [Networking fundamentals](../01-beginner/07-azure-networking-fundamentals.md) |
| Define public and private endpoints | Partial | [Networking fundamentals](../01-beginner/07-azure-networking-fundamentals.md), then [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| Compare Azure Storage services | Complete | [Storage fundamentals](../01-beginner/06-azure-storage-fundamentals.md) |
| Describe storage tiers | Complete | [Storage fundamentals](../01-beginner/06-azure-storage-fundamentals.md) |
| Describe redundancy options | Complete | [Storage fundamentals](../01-beginner/06-azure-storage-fundamentals.md) |
| Describe storage account options and storage types | Complete | [Storage fundamentals](../01-beginner/06-azure-storage-fundamentals.md) |
| Identify options for moving files, including AzCopy, Azure Storage Explorer, and Azure File Sync | Partial | [Storage fundamentals](../01-beginner/06-azure-storage-fundamentals.md), [Storage in depth](../02-intermediate/05-azure-storage-in-depth.md), then [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| Describe migration options, including Azure Migrate and Azure Data Box | Expert only | [Storage in depth](../02-intermediate/05-azure-storage-in-depth.md) covers Data Box briefly and [Migration and modernization at scale](../04-expert/08-migration-and-modernization-at-scale.md) covers Migrate for architects — study [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) instead |
| Describe directory services in Azure, including Microsoft Entra ID and Microsoft Entra Domain Services | Complete | [Identity and security fundamentals](../01-beginner/08-azure-identity-and-security-fundamentals.md) |
| Describe authentication methods in Azure, including single sign-on (SSO), multifactor authentication (MFA), and passwordless | Partial | MFA is covered in [Identity and security fundamentals](../01-beginner/08-azure-identity-and-security-fundamentals.md). **SSO and passwordless had no coverage in the repository before this pack** — study [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| Describe external identities in Azure | This pack | **No coverage elsewhere in the repository.** Study [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| Describe Microsoft Entra Conditional Access | Complete | [Identity and security fundamentals](../01-beginner/08-azure-identity-and-security-fundamentals.md) |
| Describe Azure role-based access control (RBAC) | Complete | [Identity and security fundamentals](../01-beginner/08-azure-identity-and-security-fundamentals.md), [Identity, RBAC and governance](../02-intermediate/07-identity-rbac-and-governance.md) |
| Describe the concept of Zero Trust | Complete | [Identity and security fundamentals](../01-beginner/08-azure-identity-and-security-fundamentals.md) |
| Describe the purpose of the defense-in-depth model | This pack | Only passing mentions in [Architecture design methodology](../04-expert/02-architecture-design-methodology-and-well-architected.md). Study [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| Describe the purpose of Microsoft Defender for Cloud | Complete | [Identity and security fundamentals](../01-beginner/08-azure-identity-and-security-fundamentals.md) |

## Domain 3: Describe Azure management and governance (30–35%)

Study file: [03-management-and-governance.md](./03-management-and-governance.md)

| Official objective | Tutorial track | Where to study |
| --- | --- | --- |
| Describe factors that can affect costs in Azure | Complete | [Cost management and SLAs](../01-beginner/09-cost-management-and-slas.md) |
| Explore the pricing calculator | Complete | [Cost management and SLAs](../01-beginner/09-cost-management-and-slas.md) |
| Describe cost management capabilities in Azure | Complete | [Cost management and SLAs](../01-beginner/09-cost-management-and-slas.md) |
| Describe the purpose of tags | Complete | [Resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md), [Cost management and SLAs](../01-beginner/09-cost-management-and-slas.md) |
| Describe the purpose of Microsoft Purview in Azure | Expert only | [Data platform and analytics](../03-advanced/07-data-platform-and-analytics.md) is written for architects — study [03-management-and-governance.md](./03-management-and-governance.md) instead |
| Describe the purpose of Azure Policy | Complete | [Resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md) |
| Describe the purpose of resource locks | Complete | [Resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md) |
| Describe the Azure portal | Complete | [Portal, CLI, PowerShell and Cloud Shell](../01-beginner/04-azure-portal-cli-powershell-cloud-shell.md) |
| Describe Azure Cloud Shell, Azure CLI, and Azure PowerShell | Complete | [Portal, CLI, PowerShell and Cloud Shell](../01-beginner/04-azure-portal-cli-powershell-cloud-shell.md) |
| Describe the purpose of Azure Arc | Expert only | [Infrastructure as code on Azure](../03-advanced/01-infrastructure-as-code-on-azure.md) and [Enterprise landing zones](../04-expert/01-enterprise-landing-zones-and-governance-at-scale.md) mention it in an enterprise context — study [03-management-and-governance.md](./03-management-and-governance.md) instead |
| Describe infrastructure as code (IaC) | Partial | [Portal, CLI, PowerShell and Cloud Shell](../01-beginner/04-azure-portal-cli-powershell-cloud-shell.md) introduces templates; [Infrastructure as code on Azure](../03-advanced/01-infrastructure-as-code-on-azure.md) is the real treatment |
| Describe Azure Resource Manager (ARM) and ARM templates | Complete | [Portal, CLI, PowerShell and Cloud Shell](../01-beginner/04-azure-portal-cli-powershell-cloud-shell.md) |
| Describe the purpose of Azure Advisor | Complete | [Cost management and SLAs](../01-beginner/09-cost-management-and-slas.md) |
| Describe Azure Service Health | Expert only | [Monitoring, observability and backup](../02-intermediate/08-monitoring-observability-and-backup.md) onwards — study [03-management-and-governance.md](./03-management-and-governance.md) instead |
| Describe Azure Monitor, including Log Analytics, Azure Monitor alerts, and Azure Monitor Application Insights | Partial | [Your first deployment](../01-beginner/10-hands-on-first-azure-deployment.md) uses Application Insights; the full treatment is in [Monitoring, observability and backup](../02-intermediate/08-monitoring-observability-and-backup.md) |

## The three objectives with no prior coverage in this repository

Single sign-on and passwordless authentication, external identities, and the defense-in-depth model appear nowhere in the tutorial tracks. MFA was already covered elsewhere, which is why the authentication row is marked partial rather than missing, but the other two were written from scratch for this pack:

> [!NOTE]
> Four further objectives are marked "Expert only" above: Azure Migrate, Microsoft Purview, Azure Arc and Azure Service Health. They do exist in the repository, but only inside architect-level modules, so the AZ-900 study files are still the right place to learn them at exam depth.

```mermaid
mindmap
  root(("Newly written<br/>for AZ-900"))
    Authentication methods
      Single sign-on
      Multifactor authentication
      Passwordless
    External identities
      B2B collaboration
      Guest users
      Customer identities
    Defense in depth
      Seven layers
      Contrast with Zero Trust
```

## Coverage summary by domain

| Domain | Weight | Objectives | Complete in tutorials | Partial | Expert only or this pack |
| --- | --- | --- | --- | --- | --- |
| Cloud concepts | 25–30% | 15 | 15 | 0 | 0 |
| Architecture and services | 35–40% | 27 | 19 | 5 | 3 |
| Management and governance | 30–35% | 15 | 10 | 2 | 3 |
| **Total** | **100%** | **57** | **44** | **7** | **6** |

```mermaid
quadrantChart
    title Objective depth versus exam risk
    x-axis Low exam weight --> High exam weight
    y-axis Low tutorial coverage --> High tutorial coverage
    quadrant-1 Safe to self-study
    quadrant-2 Highest value revision
    quadrant-3 Low priority
    quadrant-4 Known blind spots
    Cloud concepts: [0.35, 0.95]
    Architecture and services: [0.9, 0.7]
    Management and governance: [0.65, 0.6]
    Authentication methods: [0.5, 0.2]
    External identities: [0.45, 0.1]
    Defense in depth: [0.4, 0.15]
    Azure Migrate and Data Box: [0.55, 0.25]
    Microsoft Purview: [0.6, 0.3]
```

## Self-assessment checklist

Work through this before booking. Tick a row only when you can explain the objective out loud, without notes, in two or three sentences.

| # | I can explain... | Covered in |
| --- | --- | --- |
| 1 | The shared responsibility model and how it shifts between IaaS, PaaS and SaaS | [01-cloud-concepts.md](./01-cloud-concepts.md) |
| 2 | When an organisation would choose hybrid over pure public cloud | [01-cloud-concepts.md](./01-cloud-concepts.md) |
| 3 | The difference between high availability, scalability, reliability and predictability | [01-cloud-concepts.md](./01-cloud-concepts.md) |
| 4 | Why the consumption-based model changes spending behaviour | [01-cloud-concepts.md](./01-cloud-concepts.md) |
| 5 | The difference between a region, a region pair, an availability zone and a datacenter | [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| 6 | What a resource group is and why resources live in exactly one | [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| 7 | The hierarchy from management group to subscription to resource group to resource | [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| 8 | When to choose a container, a virtual machine or a function | [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| 9 | The difference between a public endpoint and a private endpoint | [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| 10 | When to use a VPN Gateway and when to use ExpressRoute | [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| 11 | Which storage service to pick for blobs, files, queues, tables and disks | [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| 12 | What each redundancy option protects against | [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| 13 | When to reach for AzCopy, Storage Explorer, Azure File Sync, Azure Migrate or Data Box | [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| 14 | The difference between Microsoft Entra ID and Microsoft Entra Domain Services | [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| 15 | SSO, MFA and passwordless, and when each applies | [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| 16 | What external identities are and how guest users differ from members | [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| 17 | How Conditional Access, RBAC and Zero Trust relate | [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| 18 | The seven layers of defense in depth | [02-azure-architecture-and-services.md](./02-azure-architecture-and-services.md) |
| 19 | Which factors drive an Azure bill up or down | [03-management-and-governance.md](./03-management-and-governance.md) |
| 20 | What tags are for and why untagged resources are a governance problem | [03-management-and-governance.md](./03-management-and-governance.md) |
| 21 | What Microsoft Purview does, in one sentence | [03-management-and-governance.md](./03-management-and-governance.md) |
| 22 | The difference between Azure Policy and a resource lock | [03-management-and-governance.md](./03-management-and-governance.md) |
| 23 | Which tool to pick from the portal, Cloud Shell, CLI and PowerShell | [03-management-and-governance.md](./03-management-and-governance.md) |
| 24 | When Azure Arc is needed | [03-management-and-governance.md](./03-management-and-governance.md) |
| 25 | What infrastructure as code means and what ARM templates are | [03-management-and-governance.md](./03-management-and-governance.md) |
| 26 | The difference between Azure Advisor, Service Health and Azure Monitor | [03-management-and-governance.md](./03-management-and-governance.md) |
| 27 | What Log Analytics, Azure Monitor alerts and Application Insights each do | [03-management-and-governance.md](./03-management-and-governance.md) |

## Next steps

- [Take the 60-question practice exam](./05-practice-exam.md)
- [Back to the AZ-900 pack index](./README.md)
- [Start the beginner tutorial track](../01-beginner/01-cloud-computing-fundamentals.md)
