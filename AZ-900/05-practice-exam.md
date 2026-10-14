# AZ-900 Practice Exam: 60 Questions with Answers and Explanations

Exam AZ-900 is scored on a scale where 700 or greater is required to pass, and Microsoft does not publish a pass percentage. This file mirrors that logic with a simple practice method: 60 questions, one mark each, grouped by the three official domains. Score yourself out of 60 and aim for 48 or more — 80 percent — before you book the real exam, then use Parts B, C and D to turn every miss into a specific restudy action.

> [!NOTE]
> These are original practice questions written for this repository, not real exam questions. They cover the skills measured as of 20 July 2026 at fundamentals level; the official study guide remains the authoritative source for the exam outline.

### How the questions are distributed

```mermaid
pie
    title Practice questions by domain
    "Domain 1: cloud concepts" : 16
    "Domain 2: architecture and services" : 24
    "Domain 3: management and governance" : 20
```

Domain 1 has 16 questions, Domain 2 has 24 and Domain 3 has 20, matching the relative weights of the exam outline. Answer without notes first, then check Part B.

# Part A: Questions

Each question has exactly one correct answer among A, B, C and D. Questions are grouped by domain, and the breakdowns at the start of each group match the counts above.

### Domain 1: Describe cloud concepts (questions 1 to 16)

**Question 1.** Which statement best defines cloud computing?
**A.** Using computing services delivered over the internet, with pay-as-you-go pricing. **B.** Buying software licenses once and installing them on local machines.
**C.** Storing company-owned servers in a rented facility that the company manages. **D.** Running all workloads only on hardware that the company owns.

**Question 2.** A startup wants to launch quickly without buying hardware, expects unpredictable demand, and has no special regulatory constraints. Which cloud model should it use?
**A.** Private cloud **B.** Public cloud
**C.** Hybrid cloud **D.** A colocation facility

**Question 3.** A financial institution must keep its core banking platform fully under its own control and does not share the underlying infrastructure with other organizations, but it still wants cloud-style automation and self-service. Which cloud model does this describe?
**A.** Public cloud **B.** Multicloud
**C.** Private cloud **D.** Hybrid cloud

**Question 4.** A company keeps its database on-premises for latency and compliance reasons while running its web front end in Azure, and it connects the two environments. Which cloud model does this describe?
**A.** Public cloud **B.** Private cloud
**C.** Multicloud **D.** Hybrid cloud

**Question 5.** In the shared responsibility model, which responsibility always remains with the customer, whatever the workload is IaaS, PaaS or SaaS?
**A.** Physical security of the Azure datacenters **B.** Patching the virtualization layer
**C.** The information, accounts and identities in the cloud **D.** The physical network connecting Azure datacenters

**Question 6.** A team must move an existing custom application to Azure with minimal changes. The application needs a specific operating system configuration that the team controls, and the team remains responsible for operating system patching. Which service type fits best?
**A.** Infrastructure as a service (IaaS) **B.** Platform as a service (PaaS)
**C.** Software as a service (SaaS) **D.** A serverless platform

**Question 7.** Developers want a managed platform for deploying code where the provider handles servers, operating systems and runtime updates, leaving the team responsible only for application code and data. Which service type should they choose?
**A.** Infrastructure as a service (IaaS) **B.** Platform as a service (PaaS)
**C.** Software as a service (SaaS) **D.** On-premises hosting

**Question 8.** An organization subscribes to a cloud-based email and productivity suite that it accesses over the internet, paying a monthly fee for each user. The provider manages the application and the underlying infrastructure. Which service type does this describe?
**A.** Infrastructure as a service (IaaS) **B.** Platform as a service (PaaS)
**C.** Software as a service (SaaS) **D.** A private cloud

**Question 9.** Which statement describes the consumption-based model in cloud computing?
**A.** A fixed annual fee regardless of how much you use. **B.** Buying hardware up front and depreciating it over several years.
**C.** Paying one time for a license that never expires. **D.** Paying only for the resources you use and stopping payment when you stop using them.

**Question 10.** Contoso is comparing cloud pricing models for a workload that runs continuously on predictable capacity for the next three years. Which option reduces cost compared with pay-as-you-go?
**A.** Pay-as-you-go pricing **B.** A one-year or three-year reservation for the resources
**C.** Deploying the same workload to an additional region **D.** Adding tags to the resources

**Question 11.** Which statement correctly distinguishes high availability from scalability?
**A.** High availability minimizes downtime with redundancy; scalability adjusts resources as demand changes. **B.** High availability means adding virtual machines when demand rises; scalability means recovering from failures.
**C.** The two terms mean the same thing. **D.** Scalability guarantees protection from the failure of an entire region.

**Question 12.** Which statement correctly distinguishes reliability from predictability?
**A.** Reliability means forecasting costs; predictability means recovering from failures. **B.** Predictability means the service never fails.
**C.** Reliability is the ability to recover from failures; predictability lets you forecast performance and cost. **D.** Reliability applies only to networking services.

**Question 13.** Which security benefit does the cloud typically provide?
**A.** All security responsibility transfers to the cloud provider. **B.** Workloads become automatically compliant with every regulation.
**C.** Network security becomes unnecessary in the cloud. **D.** The provider offers controls such as encryption, identity management, monitoring and threat intelligence, while the customer still secures data, identities and access.

**Question 14.** Which governance benefit does the cloud typically provide?
**A.** Every employee automatically receives all permissions. **B.** Corporate standards and regulatory requirements can be enforced consistently, with auditing and automatic remediation.
**C.** Resources can never be deleted once created. **D.** Costs are fixed and cannot change.

**Question 15.** Which manageability benefit does the cloud typically provide?
**A.** Resources can be managed through a portal, command-line tools, APIs and templates, and scaling can be automated. **B.** Resources can be managed only by contacting the provider's support team.
**C.** Management tools are no longer needed after deployment. **D.** Autoscaling removes the need for monitoring.

**Question 16.** Which statement describes serverless computing?
**A.** You run your own servers but without an operating system. **B.** Code runs only on capacity that you reserve in advance.
**C.** The provider manages the infrastructure and scales it automatically, and you pay based on execution. **D.** You must patch the underlying operating system yourself.

### Domain 2: Describe Azure architecture and services (questions 17 to 40)

**Question 17.** Which of the following correctly describes Azure regions, datacenters and availability zones?
**A.** A region is a geographic area containing datacenters; availability zones are physically separate groups of datacenters within a region. **B.** An availability zone is a geographic area that contains multiple regions.
**C.** A datacenter consists of multiple Azure regions. **D.** Every region contains exactly one datacenter and one availability zone.

**Question 18.** Contoso is planning disaster recovery for a workload. Which statement about Azure region pairs is correct?
**A.** A region pair consists of two availability zones in the same datacenter. **B.** Both regions in a pair are always updated at the same time.
**C.** Region pairs are available only for government workloads. **D.** Most regions are paired with another region in the same geography, and platform updates are rolled out to the pair sequentially.

**Question 19.** A defense agency requires a physically isolated instance of Azure with additional compliance commitments and screened operations personnel. What should you recommend?
**A.** A region pair in the commercial cloud **B.** An availability zone in the nearest commercial region
**C.** A sovereign region, such as Azure Government **D.** A resource group with additional tags

**Question 20.** Which statement about the Azure resource hierarchy is correct?
**A.** A subscription can contain management groups. **B.** Management groups can contain multiple subscriptions, subscriptions are units of billing and access management, and a resource belongs to exactly one resource group.
**C.** A resource group can span multiple subscriptions. **D.** Management groups contain resource groups directly.

**Question 21.** Which statement about containers, virtual machines and functions is correct?
**A.** Containers share the host operating system kernel and are lighter than virtual machines; functions are event-driven and scale automatically. **B.** Each container runs a complete operating system, just like a virtual machine.
**C.** Functions require a permanently running virtual machine. **D.** Virtual machines are lighter and start faster than containers.

**Question 22.** Which statement correctly distinguishes availability sets from Virtual Machine Scale Sets?
**A.** Availability sets automatically scale virtual machine counts; scale sets protect against host hardware failures. **B.** Both protect a workload from the failure of an entire region.
**C.** Both can contain only one virtual machine. **D.** Availability sets spread virtual machines across fault and update domains; scale sets manage and automatically scale groups of identical virtual machines.

**Question 23.** Contoso wants to provide remote employees with a full Windows desktop experience, including corporate applications, hosted in Azure and accessible from many device types. Which service should it use?
**A.** Azure Functions **B.** Azure Virtual Desktop
**C.** A virtual machine scale set **D.** Azure Arc

**Question 24.** You are creating an Azure virtual machine. Which resource is required for the virtual machine to communicate over an Azure virtual network?
**A.** A public IP address **B.** A load balancer
**C.** An availability set **D.** A network interface

**Question 25.** A team wants to run a web application without managing virtual machines or patching operating systems; the team wants to focus on code and get automatic scaling and built-in certificates. Which hosting option should you recommend?
**A.** Web apps in Azure App Service **B.** A set of virtual machines behind a load balancer
**C.** A container host that the team patches and manages itself **D.** Azure Virtual Desktop

**Question 26.** Which statement about Azure virtual networks and subnets is correct?
**A.** A virtual network spans all Azure regions by default. **B.** A subnet can be created without a virtual network.
**C.** A virtual network provides a private address space, and you can segment it into subnets that carry their own network rules. **D.** Subnets in a virtual network cannot have different network security rules.

**Question 27.** Contoso has two virtual networks and wants resources in them to communicate privately over the Microsoft backbone network without deploying a gateway. What should it configure?
**A.** A public IP address on each virtual machine **B.** Virtual network peering
**C.** Azure DNS **D.** An availability zone

**Question 28.** Contoso owns the public domain contoso.com and wants to host its authoritative DNS records in Azure. Which service should it use?
**A.** Azure DNS **B.** Azure Load Balancer
**C.** Azure Traffic Manager **D.** Azure VPN Gateway

**Question 29.** Which statement correctly distinguishes Azure VPN Gateway from Azure ExpressRoute?
**A.** ExpressRoute sends encrypted traffic over the public internet, while VPN Gateway provides a private dedicated connection. **B.** Both always traverse the public internet.
**C.** VPN Gateway sends encrypted traffic over the public internet, while ExpressRoute provides a private dedicated connection. **D.** Neither can connect on-premises networks to Azure.

**Question 30.** Contoso wants to reach its Azure storage account through a private IP address inside its virtual network, with no exposure through the public internet. What should it configure?
**A.** The public endpoint with an internet-facing firewall rule **B.** A virtual network peering to the storage account
**C.** An availability zone for the storage account **D.** A private endpoint for the storage account

**Question 31.** Which statement about Azure Storage services and access tiers is correct?
**A.** Azure Files stores messages that applications process asynchronously. **B.** Blob storage holds unstructured data and offers hot, cool, cold and archive access tiers.
**C.** Queue storage provides file shares that virtual machines can mount. **D.** Table storage provides high-performance virtual machine disks.

**Question 32.** Contoso wants three synchronous copies of its storage data spread across three availability zones in the primary region. Which redundancy option should it choose?
**A.** Zone-redundant storage (ZRS) **B.** Locally redundant storage (LRS)
**C.** Geo-redundant storage (GRS) **D.** Read-access geo-redundant storage (RA-GRS)

**Question 33.** Which statement about Azure data transfer tools is correct?
**A.** Storage Explorer is a command-line tool, and AzCopy is a graphical application. **B.** Azure File Sync is a physical device shipped for offline transfers.
**C.** AzCopy is a command-line utility, Storage Explorer is a graphical application, and Azure File Sync keeps an on-premises file server in sync with an Azure file share. **D.** AzCopy and Storage Explorer cannot copy data to Azure Files.

**Question 34.** Contoso must discover and assess 200 on-premises servers before migrating them to Azure. It must also transfer 50 TB of archived data where a network transfer would not finish in time, and shipping physical devices is allowed. Which combination should you recommend?
**A.** Azure Data Box for the servers; Azure Migrate for the archived data. **B.** Azure File Sync for both tasks.
**C.** Storage Explorer for the servers; AzCopy for the archived data. **D.** Azure Migrate for discovery, assessment and migration; Azure Data Box for the archived data.

**Question 35.** Contoso needs domain join, Group Policy and legacy authentication protocols for virtual machines in Azure, but it does not want to deploy or manage domain controllers. Which should it use?
**A.** Microsoft Entra ID **B.** Microsoft Entra Domain Services
**C.** Microsoft Defender for Cloud **D.** Microsoft Purview

**Question 36.** Which statement about authentication features in Microsoft Entra ID is correct?
**A.** Single sign-on covers many apps with one sign-in, MFA requires two or more verification factors, and passwordless removes passwords entirely. **B.** Single sign-on requires a separate password for every application.
**C.** MFA allows sign-in with only a username and password. **D.** Passwordless always requires typing a password first.

**Question 37.** Contoso wants partner organizations to sign in to its resources as guests, and it wants access decisions to consider signals such as user, location and device. Which combination of capabilities should it use?
**A.** Conditional Access for guest access and external identities for signal-based decisions. **B.** Azure Policy for sign-in decisions and resource locks for guest access.
**C.** External identities for guest access and Conditional Access for signal-based decisions. **D.** A VPN Gateway for sign-in decisions and network security groups for guest access.

**Question 38.** Which statement about role-based access control (RBAC) in Azure is correct?
**A.** RBAC assignments apply only at the resource group level. **B.** RBAC defines which resource types may be deployed, but not who may deploy them.
**C.** RBAC replaces the need for Microsoft Entra ID accounts. **D.** RBAC grants access through role assignments scoped to management groups, subscriptions, resource groups or resources.

**Question 39.** Which statement correctly describes Zero Trust and defense in depth?
**A.** Zero Trust trusts everything inside the corporate network, and defense in depth relies on one perimeter. **B.** Zero Trust verifies explicitly, uses least privilege and assumes breach; defense in depth layers protections across identities, networks, compute, applications and data.
**C.** Defense in depth means relying on a single strong security control. **D.** Zero Trust applies only to on-premises environments.

**Question 40.** Contoso wants continuous assessment of its security posture across Azure, hybrid and multicloud resources, plus threat protection recommendations and alerts. Which service should it use?
**A.** Microsoft Defender for Cloud **B.** Microsoft Purview
**C.** Azure Advisor **D.** Azure Service Health

### Domain 3: Describe Azure management and governance (questions 41 to 60)

**Question 41.** Which of the following can increase the cost of using Azure?
**A.** Outbound data transfer from Azure **B.** Inbound data transfer into Azure
**C.** Creating additional resource groups **D.** Applying tags to resources

**Question 42.** Contoso wants to estimate the monthly cost of a planned set of Azure services before deployment, adjusting region and size. Which tool should it use?
**A.** Azure Advisor **B.** Microsoft Cost Management
**C.** The Azure pricing calculator **D.** Microsoft Purview

**Question 43.** Contoso wants to analyze its Azure spending, watch trends and receive alerts when costs approach a budget. Which capability should it use?
**A.** Resource locks, which stop spending when a budget is exceeded. **B.** Tags, which shut down resources when a budget is reached.
**C.** Azure Advisor, which automatically lowers prices. **D.** Budgets and cost analysis in Microsoft Cost Management.

**Question 44.** What is the purpose of tags in Azure?
**A.** Tags encrypt resources at rest. **B.** Tags are name-value metadata pairs used to organize resources and support cost reporting, automation and policy.
**C.** Tags prevent resources from being deleted. **D.** Tags define the region in which a resource is deployed.

**Question 45.** Which service provides unified data governance — mapping data across on-premises, multicloud and Azure — with a data catalog and lineage?
**A.** Microsoft Purview **B.** Microsoft Defender for Cloud
**C.** Azure Policy **D.** Azure Arc

**Question 46.** Contoso must ensure that resources can be deployed only in approved Azure regions and that noncompliant configurations are identified. What should it use?
**A.** Role-based access control **B.** Resource locks
**C.** Azure Policy **D.** Tags

**Question 47.** A critical production resource must not be deleted by anyone — including subscription owners — until the protection is explicitly removed. What should you apply?
**A.** A tag that marks the resource as critical **B.** A resource lock, such as CanNotDelete
**C.** An Azure Policy audit effect **D.** A management group

**Question 48.** Which tool provides a web-based graphical interface for creating, managing and monitoring Azure resources, with customizable dashboards?
**A.** Azure Cloud Shell **B.** Azure CLI
**C.** Azure Arc **D.** The Azure portal

**Question 49.** Which statement about Azure Cloud Shell is correct?
**A.** Cloud Shell is a browser-based shell with Bash and PowerShell experiences, requiring no local installation. **B.** Cloud Shell can be used only from a local terminal.
**C.** Cloud Shell requires installing Azure CLI on your own computer first. **D.** Cloud Shell cannot run Azure PowerShell.

**Question 50.** Which statement about Azure CLI and Azure PowerShell is correct?
**A.** Azure CLI runs only on Windows, and Azure PowerShell runs only on Linux. **B.** They can manage resources only from inside the Azure portal.
**C.** Both are command-line tools that can automate Azure management and run locally or in Cloud Shell. **D.** They replace Azure Resource Manager.

**Question 51.** Contoso runs servers in its own datacenter and in another cloud, and it wants to govern and monitor them with Azure services alongside its Azure resources. What should it use?
**A.** Azure Migrate **B.** Azure Arc
**C.** Azure Data Box **D.** Azure File Sync

**Question 52.** Which statement describes infrastructure as code (IaC)?
**A.** IaC means creating resources manually through the portal. **B.** IaC means requesting infrastructure changes from support.
**C.** IaC means infrastructure definitions cannot be stored in source control. **D.** IaC defines infrastructure in declarative files that can be versioned, reviewed and deployed repeatedly.

**Question 53.** Contoso wants to deploy a standard set of Azure resources repeatedly with the same configuration, using a declarative JSON file. What should it use?
**A.** An Azure Resource Manager (ARM) template **B.** An Azure Policy definition
**C.** A resource lock **D.** A network security group

**Question 54.** Which service analyzes your deployed resources and recommends actions for reliability, security, performance, cost and operational excellence?
**A.** Azure Service Health **B.** Microsoft Purview
**C.** Azure Advisor **D.** Azure Monitor

**Question 55.** Contoso wants to know when Azure service incidents or planned maintenance in its regions might affect its workloads, and to receive personalized guidance. Which service should it use?
**A.** Azure Advisor **B.** Azure Service Health
**C.** Microsoft Cost Management **D.** Microsoft Entra ID

**Question 56.** Which service provides a central platform for collecting metrics and logs from Azure, hybrid and multicloud resources, and for creating alerts and dashboards?
**A.** Microsoft Purview **B.** Azure Policy
**C.** Azure Service Health **D.** Azure Monitor

**Question 57.** Contoso's operations team needs to run queries against collected log data to find patterns and troubleshoot issues. Which component should the team use?
**A.** A Log Analytics workspace **B.** Azure Advisor
**C.** Microsoft Cost Management **D.** A network security group

**Question 58.** Which Azure Monitor feature notifies you when a metric, such as average CPU usage, crosses a threshold?
**A.** Azure Advisor recommendations **B.** Azure Service Health
**C.** Azure Monitor alerts **D.** Microsoft Purview

**Question 59.** Which capability helps you monitor live web applications — including request rates, response times, failures and dependencies — and is part of Azure Monitor?
**A.** Azure Service Health **B.** Application Insights
**C.** Microsoft Cost Management **D.** Azure Policy

**Question 60.** Which statement correctly distinguishes Azure Policy, role-based access control and resource locks?
**A.** Azure Policy governs which configurations are allowed, RBAC governs who can perform actions, and locks prevent modification or deletion of protected resources. **B.** Azure Policy assigns permissions to users, RBAC blocks deletions, and locks restrict allowed regions.
**C.** All three tools assign permissions to users and groups. **D.** All three tools prevent resources from being deleted.

---

# Part B: Answer key

One mark per correct answer. "Domain" is the exam domain: 1 is cloud concepts, 2 is architecture and services, 3 is management and governance.

| Question | Answer | Domain | Topic |
| --- | --- | --- | --- |
| 1 | A | 1 | Definition of cloud computing |
| 2 | B | 1 | Public cloud use case |
| 3 | C | 1 | Private cloud use case |
| 4 | D | 1 | Hybrid cloud use case |
| 5 | C | 1 | Shared responsibility model |
| 6 | A | 1 | IaaS use case |
| 7 | B | 1 | PaaS use case |
| 8 | C | 1 | SaaS use case |
| 9 | D | 1 | Consumption-based model |
| 10 | B | 1 | Cloud pricing models |
| 11 | A | 1 | High availability vs scalability |
| 12 | C | 1 | Reliability and predictability |
| 13 | D | 1 | Security benefits |
| 14 | B | 1 | Governance benefits |
| 15 | A | 1 | Manageability benefits |
| 16 | C | 1 | Serverless computing |
| 17 | A | 2 | Regions, datacenters and availability zones |
| 18 | D | 2 | Region pairs |
| 19 | C | 2 | Sovereign regions |
| 20 | B | 2 | Resource groups, subscriptions and management groups |
| 21 | A | 2 | Containers, VMs and functions |
| 22 | D | 2 | Availability sets vs VM Scale Sets |
| 23 | B | 2 | Azure Virtual Desktop |
| 24 | D | 2 | Resources required for a VM |
| 25 | A | 2 | Web apps vs containers vs VMs |
| 26 | C | 2 | Virtual networks and subnets |
| 27 | B | 2 | Virtual network peering |
| 28 | A | 2 | Azure DNS |
| 29 | C | 2 | VPN Gateway vs ExpressRoute |
| 30 | D | 2 | Public vs private endpoints |
| 31 | B | 2 | Storage services and access tiers |
| 32 | A | 2 | Storage redundancy |
| 33 | C | 2 | AzCopy, Storage Explorer and File Sync |
| 34 | D | 2 | Azure Migrate and Data Box |
| 35 | B | 2 | Entra ID vs Entra Domain Services |
| 36 | A | 2 | SSO, MFA and passwordless |
| 37 | C | 2 | External identities and Conditional Access |
| 38 | D | 2 | Role-based access control |
| 39 | B | 2 | Zero Trust and defense in depth |
| 40 | A | 2 | Microsoft Defender for Cloud |
| 41 | A | 3 | Cost factors |
| 42 | C | 3 | Azure pricing calculator |
| 43 | D | 3 | Cost management capabilities |
| 44 | B | 3 | Tags |
| 45 | A | 3 | Microsoft Purview |
| 46 | C | 3 | Azure Policy |
| 47 | B | 3 | Resource locks |
| 48 | D | 3 | Azure portal |
| 49 | A | 3 | Azure Cloud Shell |
| 50 | C | 3 | Azure CLI and Azure PowerShell |
| 51 | B | 3 | Azure Arc |
| 52 | D | 3 | Infrastructure as code |
| 53 | A | 3 | ARM and ARM templates |
| 54 | C | 3 | Azure Advisor |
| 55 | B | 3 | Azure Service Health |
| 56 | D | 3 | Azure Monitor |
| 57 | A | 3 | Log Analytics |
| 58 | C | 3 | Azure Monitor alerts |
| 59 | B | 3 | Application Insights |
| 60 | A | 3 | Policy, RBAC and locks compared |

# Part C: Explanations

Each entry gives the correct answer, why it is correct, the most tempting wrong option, and the file or module to reread. Work through a wrong answer with the loop below.

```mermaid
flowchart TD
    A["Check your answer against Part B"] --> B{"Correct?"}
    B -- "No" --> C["Read the explanation for that question"]
    C --> D["Open the linked study file or module"]
    D --> E["Restudy the topic, then re-answer the question"]
    E --> B
    B -- "Yes" --> F["Move on and note the topic as reviewed"]
```

### Domain 1 answers (questions 1 to 16)

- **Q1 — A.** Cloud computing is the delivery of computing services over the internet with pay-as-you-go pricing. **Trap (C):** storing company-owned servers in a rented facility is colocation, not cloud computing. Reread: [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md).
- **Q2 — B.** A public cloud provides capacity without upfront hardware and scales with demand, which fits an unregulated startup. **Trap (A):** a private cloud is dedicated to one organization and does not match the low-cost, self-service requirement. Reread: [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md).
- **Q3 — C.** A private cloud is used by a single organization and offers the highest level of control, fitting a bank that shares no infrastructure. **Trap (D):** hybrid means combining on-premises systems with public cloud services, which the scenario does not describe. Reread: [Cloud concepts](./01-cloud-concepts.md).
- **Q4 — D.** Hybrid combines on-premises and cloud resources that are connected together. **Trap (A):** a public cloud deployment would place everything in Azure, but the database stays on-premises. Reread: [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md).
- **Q5 — C.** In the shared responsibility model the customer is always accountable for information and data, accounts and identities, whatever the service type. **Trap (A):** physical datacenter security is always Microsoft's responsibility. Reread: [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md).
- **Q6 — A.** IaaS gives the team control of the operating system while Azure supplies the hardware, matching the stated responsibility. **Trap (B):** with PaaS the provider manages the operating system and runtime, so the team would lose that control. Reread: [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md).
- **Q7 — B.** PaaS provides a managed platform for code and data while the provider handles servers, operating systems and runtime updates. **Trap (A):** IaaS would leave server and operating system management with the team. Reread: [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md).
- **Q8 — C.** SaaS delivers a complete application that the provider manages, billed per user. **Trap (A):** IaaS supplies infrastructure, not a finished productivity application. Reread: [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md).
- **Q9 — D.** Consumption-based pricing charges only for what you use, with no upfront purchase, shifting spend from capital expenditure to operating expenditure. **Trap (B):** buying hardware up front is the classic capital-expenditure model that the cloud replaces. Reread: [Cloud concepts](./01-cloud-concepts.md).
- **Q10 — B.** Reservations apply a discount when you commit to one or three years of steady use. **Trap (A):** pay-as-you-go is flexible but carries no commitment discount. Reread: [Cost management and SLAs](../01-beginner/09-cost-management-and-slas.md).
- **Q11 — A.** High availability minimizes downtime through redundancy, while scalability adds or removes resources as demand changes, vertically or horizontally. **Trap (B):** it swaps the definitions, describing scaling as availability. Reread: [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md).
- **Q12 — C.** Reliability is the ability to recover from failures and keep working; predictability lets you forecast performance and cost confidently. **Trap (A):** it assigns cost forecasting to reliability, which is wrong. Reread: [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md).
- **Q13 — D.** The provider supplies security controls and intelligence that are hard to match on-premises, but the customer still secures data, identities and access under the shared responsibility model. **Trap (A):** security responsibility is shared and never transfers completely. Reread: [Identity and security fundamentals](../01-beginner/08-azure-identity-and-security-fundamentals.md).
- **Q14 — B.** Governance in the cloud means standards and regulations are enforced consistently, with auditing and automatic remediation. **Trap (C):** nothing in the cloud prevents deletion on its own; that is what resource locks are for. Reread: [Cloud concepts](./01-cloud-concepts.md).
- **Q15 — A.** Manageability benefits include management through a portal, command-line tools, APIs and templates, plus automated scaling and deployment. **Trap (D):** autoscaling adds capacity but does not replace monitoring. Reread: [Portal, CLI, PowerShell and Cloud Shell](../01-beginner/04-azure-portal-cli-powershell-cloud-shell.md).
- **Q16 — C.** With serverless, the provider manages and scales the infrastructure, and billing follows execution rather than reserved capacity. **Trap (B):** reserving capacity describes virtual machines or scale sets, not serverless. Reread: [Cloud concepts](./01-cloud-concepts.md).

### Domain 2 answers (questions 17 to 40)

- **Q17 — A.** A region is a geographic area containing one or more datacenters, and availability zones are physically separate groups of datacenters inside it, each with independent power, cooling and networking. **Trap (D):** regions contain multiple datacenters, not exactly one. Reread: [Azure global infrastructure](../01-beginner/02-azure-global-infrastructure.md).
- **Q18 — D.** Most regions are paired within the same geography, updates roll out to a pair sequentially to limit blast radius, and pairs support geo-redundant replication. **Trap (B):** paired regions are not updated at the same time. Reread: [Azure global infrastructure](../01-beginner/02-azure-global-infrastructure.md).
- **Q19 — C.** Sovereign regions such as Azure Government are isolated instances of Azure for public-sector or compliance-driven organizations. **Trap (A):** a region pair is ordinary commercial capacity, not an isolated instance. Reread: [Azure architecture and services](./02-azure-architecture-and-services.md).
- **Q20 — B.** Management groups sit above subscriptions, subscriptions handle billing and access management, and a resource lives in exactly one resource group. **Trap (D):** management groups contain subscriptions, not resource groups directly. Reread: [Resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md).
- **Q21 — A.** Containers share the host operating system kernel and start quickly, and functions run event-driven code that scales automatically. **Trap (D):** it reverses the comparison; a virtual machine includes a full operating system per instance and is heavier. Reread: [Compute fundamentals](../01-beginner/05-azure-compute-fundamentals.md).
- **Q22 — D.** Availability sets use fault domains and update domains to keep machines available through hardware failures and planned maintenance, while scale sets manage and auto-scale identical virtual machines. **Trap (A):** it swaps the two sets of features. Reread: [Compute fundamentals](../01-beginner/05-azure-compute-fundamentals.md).
- **Q23 — B.** Azure Virtual Desktop delivers full Windows desktops and applications hosted in Azure to many device types. **Trap (C):** a scale set is for identical server virtual machines, not for delivering desktops. Reread: [Compute fundamentals](../01-beginner/05-azure-compute-fundamentals.md).
- **Q24 — D.** A network interface connects the virtual machine to a subnet in a virtual network and provides its private IP address; size, image and disks are also required. **Trap (A):** a public IP address is optional. Reread: [Compute fundamentals](../01-beginner/05-azure-compute-fundamentals.md).
- **Q25 — A.** Web apps in Azure App Service are a PaaS option: you deploy code and the platform handles operating system patching, scaling and certificates. **Trap (C):** a self-managed container host still requires operating system patching. Reread: [App Service and web hosting](../02-intermediate/02-app-service-and-web-hosting.md).
- **Q26 — C.** A virtual network is the private networking boundary for your resources, and subnets segment that address space while carrying their own network rules. **Trap (A):** a virtual network is scoped to a single region. Reread: [Networking fundamentals](../01-beginner/07-azure-networking-fundamentals.md).
- **Q27 — B.** Peering connects virtual networks directly over the Microsoft backbone, with no gateway and no public internet. **Trap (A):** public IP addresses route traffic over the internet, which is exactly what you want to avoid. Reread: [Networking fundamentals](../01-beginner/07-azure-networking-fundamentals.md).
- **Q28 — A.** Azure DNS hosts public DNS zones and records for domains you own. **Trap (C):** Traffic Manager routes traffic between endpoints; it does not host your zone. Reread: [Networking fundamentals](../01-beginner/07-azure-networking-fundamentals.md).
- **Q29 — C.** A VPN Gateway builds an encrypted tunnel over the public internet, while ExpressRoute uses a private dedicated connection from a connectivity provider. **Trap (A):** it swaps the two descriptions. Reread: [Networking fundamentals](../01-beginner/07-azure-networking-fundamentals.md).
- **Q30 — D.** A private endpoint gives the storage account a private IP address inside your virtual network through Azure Private Link. **Trap (A):** firewall rules still expose the service through its public endpoint. Reread: [Azure architecture and services](./02-azure-architecture-and-services.md).
- **Q31 — B.** Blob storage is optimized for unstructured data and offers hot, cool, cold and archive access tiers for balancing cost and access frequency. **Trap (C):** Queue storage holds messages; file shares that machines mount come from Azure Files. Reread: [Storage fundamentals](../01-beginner/06-azure-storage-fundamentals.md).
- **Q32 — A.** ZRS keeps three synchronous copies across three availability zones in the primary region. **Trap (C):** GRS replicates asynchronously to the paired region and does not spread synchronously across zones. Reread: [Storage fundamentals](../01-beginner/06-azure-storage-fundamentals.md).
- **Q33 — C.** AzCopy is the command-line transfer utility, Storage Explorer is the graphical manager, and File Sync keeps an on-premises file server in sync with an Azure file share, with optional cloud tiering. **Trap (B):** File Sync is a synchronization service, not a shipping device; physical transfer is Azure Data Box. Reread: [Azure architecture and services](./02-azure-architecture-and-services.md).
- **Q34 — D.** Azure Migrate discovers, assesses and migrates on-premises workloads, and Azure Data Box ships physical devices for offline bulk transfer when the network cannot meet the deadline. **Trap (B):** File Sync is for ongoing synchronization, not assessment or one-time bulk transfer. Reread: [Storage fundamentals](../01-beginner/06-azure-storage-fundamentals.md).
- **Q35 — B.** Microsoft Entra Domain Services provides managed domain capabilities such as domain join and Group Policy without running your own domain controllers. **Trap (A):** Microsoft Entra ID is a cloud identity and access management service that does not replace a legacy domain. Reread: [Identity and security fundamentals](../01-beginner/08-azure-identity-and-security-fundamentals.md).
- **Q36 — A.** SSO covers many apps with one sign-in, MFA demands two or more verification factors, and passwordless removes passwords in favor of methods such as Windows Hello or a passkey. **Trap (C):** a username and password alone is single-factor, not MFA. Reread: [Identity and security fundamentals](../01-beginner/08-azure-identity-and-security-fundamentals.md).
- **Q37 — C.** External identities let partners and guests access resources, and Conditional Access evaluates signals such as user, location and device before allowing access. **Trap (A):** it swaps the roles of the two capabilities. Reread: [Identity and security fundamentals](../01-beginner/08-azure-identity-and-security-fundamentals.md).
- **Q38 — D.** RBAC grants access through role assignments that can be scoped to management groups, subscriptions, resource groups or resources. **Trap (B):** RBAC is not limited to resource groups; you choose the scope for each assignment. Reread: [Identity, RBAC and governance](../02-intermediate/07-identity-rbac-and-governance.md).
- **Q39 — B.** Zero Trust means verify explicitly, use least privilege and assume breach; defense in depth adds layers so that one failure does not expose everything. **Trap (A):** trusting the internal network is the old perimeter model that Zero Trust rejects. Reread: [Azure architecture and services](./02-azure-architecture-and-services.md).
- **Q40 — A.** Defender for Cloud continuously assesses security posture and provides threat protection across Azure, hybrid and multicloud resources. **Trap (C):** Azure Advisor gives general best-practice recommendations, but Defender for Cloud is the security posture and protection service. Reread: [Identity and security fundamentals](../01-beginner/08-azure-identity-and-security-fundamentals.md).

### Domain 3 answers (questions 41 to 60)

- **Q41 — A.** Outbound data transfer is a cost factor, along with resource type, region and consumption. **Trap (B):** inbound data transfer into Azure is generally free. Reread: [Cost management and SLAs](../01-beginner/09-cost-management-and-slas.md).
- **Q42 — C.** The Azure pricing calculator estimates the cost of planned services, and you can adjust region, size and quantity. **Trap (B):** Microsoft Cost Management tracks and optimizes existing spend; it does not price future deployments. Reread: [Cost management and SLAs](../01-beginner/09-cost-management-and-slas.md).
- **Q43 — D.** Microsoft Cost Management provides cost analysis, budgets, alerts and exports. **Trap (B):** tags are metadata and cannot shut resources down. Reread: [Cost management and SLAs](../01-beginner/09-cost-management-and-slas.md).
- **Q44 — B.** Tags are name-value metadata used to organize resources, support cost reporting, and drive automation and policy. **Trap (C):** preventing deletion is the job of resource locks, not tags. Reread: [Resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md).
- **Q45 — A.** Microsoft Purview provides unified data governance: a data map, catalog, lineage and compliance capabilities across on-premises, multicloud and Azure. **Trap (B):** Defender for Cloud covers security posture, not data governance. Reread: [Management and governance](./03-management-and-governance.md).
- **Q46 — C.** Azure Policy evaluates resource configurations and can deny, audit or remediate to enforce standards such as allowed regions. **Trap (A):** RBAC controls who can perform actions, not which configurations are allowed. Reread: [Resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md).
- **Q47 — B.** Locks apply regardless of RBAC permissions: CanNotDelete prevents deletion and ReadOnly prevents any modification until the lock is removed. **Trap (A):** a tag is metadata and protects nothing. Reread: [Resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md).
- **Q48 — D.** The Azure portal is the web-based graphical interface for creating, managing and monitoring resources, including dashboards. **Trap (B):** Cloud Shell is a browser-based command line, not a graphical portal. Reread: [Portal, CLI, PowerShell and Cloud Shell](../01-beginner/04-azure-portal-cli-powershell-cloud-shell.md).
- **Q49 — A.** Cloud Shell runs in the browser with either Bash or PowerShell and keeps files in an Azure file share, so nothing needs installing locally. **Trap (C):** local installation is unnecessary in the Cloud Shell experience. Reread: [Portal, CLI, PowerShell and Cloud Shell](../01-beginner/04-azure-portal-cli-powershell-cloud-shell.md).
- **Q50 — C.** Azure CLI and Azure PowerShell are cross-platform command-line tools that automate Azure management and run locally or inside Cloud Shell. **Trap (A):** both tools run on Windows, Linux and macOS. Reread: [Portal, CLI, PowerShell and Cloud Shell](../01-beginner/04-azure-portal-cli-powershell-cloud-shell.md).
- **Q51 — B.** Azure Arc projects servers, Kubernetes clusters and data services from other environments into Azure so you can manage and govern them with Azure services. **Trap (A):** Azure Migrate moves workloads into Azure rather than managing them where they are. Reread: [Management and governance](./03-management-and-governance.md).
- **Q52 — D.** IaC describes infrastructure in declarative files that can be versioned, reviewed and applied repeatedly for consistent deployments. **Trap (A):** manual portal creation is the opposite of infrastructure as code. Reread: [Infrastructure as code on Azure](../03-advanced/01-infrastructure-as-code-on-azure.md).
- **Q53 — A.** ARM is the deployment and management layer of Azure, and an ARM template is the declarative JSON file used to deploy the same resources repeatedly. **Trap (B):** a Policy definition governs compliance; it does not deploy resources. Reread: [Portal, CLI, PowerShell and Cloud Shell](../01-beginner/04-azure-portal-cli-powershell-cloud-shell.md).
- **Q54 — C.** Azure Advisor reviews your deployed resources and recommends improvements across reliability, security, performance, cost and operational excellence. **Trap (B):** Service Health reports platform events, not optimization advice. Reread: [Cost management and SLAs](../01-beginner/09-cost-management-and-slas.md).
- **Q55 — B.** Azure Service Health personalizes notifications about service incidents, planned maintenance and health advisories for your services and regions. **Trap (A):** Advisor optimizes deployed resources; it does not report platform incidents. Reread: [Management and governance](./03-management-and-governance.md).
- **Q56 — D.** Azure Monitor is the central platform that collects metrics and logs and hosts alerts and dashboards. **Trap (C):** Service Health covers the Azure platform's health, not your resource telemetry. Reread: [Monitoring, observability and backup](../02-intermediate/08-monitoring-observability-and-backup.md).
- **Q57 — A.** Log Analytics workspaces store collected logs and support queries over that data. **Trap (B):** Advisor gives recommendations and runs no log queries. Reread: [Monitoring, observability and backup](../02-intermediate/08-monitoring-observability-and-backup.md).
- **Q58 — C.** Azure Monitor alerts fire when metrics or logs meet conditions such as a CPU threshold. **Trap (B):** Service Health is about the platform, not your metric thresholds. Reread: [Monitoring, observability and backup](../02-intermediate/08-monitoring-observability-and-backup.md).
- **Q59 — B.** Application Insights monitors live applications, tracking request rates, response times, failures and dependencies. **Trap (A):** Service Health does not instrument your application. Reread: [Monitoring, observability and backup](../02-intermediate/08-monitoring-observability-and-backup.md).
- **Q60 — A.** The three tools have different jobs: Policy governs allowed configurations, RBAC governs who can act and at what scope, and locks protect resources from modification or deletion. **Trap (B):** it swaps the roles of Policy, RBAC and locks. Reread: [Resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md).

# Part D: Score tracker

Log every attempt in the table and use the routine below if you want a guided pace.

```mermaid
gantt
    title Four-week practice exam routine
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m-%d
    section Week 1
    Read domain 1 file and answer Q1 to Q16 :w1a, 2026-01-05, 3d
    Review wrong answers from Q1 to Q16 :w1b, 2026-01-08, 4d
    section Week 2
    Read domain 2 file and answer Q17 to Q40 :w2a, 2026-01-12, 4d
    Review wrong answers from Q17 to Q40 :w2b, 2026-01-16, 3d
    section Week 3
    Read domain 3 file and answer Q41 to Q60 :w3a, 2026-01-19, 4d
    Review wrong answers from Q41 to Q60 :w3b, 2026-01-23, 3d
    section Week 4
    Full timed attempt at all 60 questions :w4a, 2026-01-26, 4d
    Restudy weak domains and book when ready :w4b, 2026-01-30, 3d
```

| Domain | Questions | Target | Attempt 1 | Attempt 2 | Notes |
| --- | --- | --- | --- | --- | --- |
| Domain 1: cloud concepts | Q1 to Q16 | 13 or more of 16 | | | |
| Domain 2: architecture and services | Q17 to Q40 | 19 or more of 24 | | | |
| Domain 3: management and governance | Q41 to Q60 | 16 or more of 20 | | | |
| Full exam | Q1 to Q60 | 48 or more of 60 | | | |

If a domain scores below 70 percent, treat it as your next study block instead of booking immediately. Reread that domain's file completely, self-check every objective in the coverage map, then re-answer that domain's questions before returning to a full timed attempt.

```mermaid
flowchart TD
    A["A domain scores below 70 percent"] -->     B["Read that domain's file completely"]
    B --> C["Self-check each objective in 04-objective-coverage-map"]
    C --> D["Re-answer that domain's questions without notes"]
    D --> E{"Now at or above the target?"}
    E -- "No" --> F["Follow the beginner module link in Part C for the weakest topics"]
    F --> D
    E -- "Yes" --> G["Return to a full timed attempt of all 60 questions"]
```

The chart below shows how the three domains might sit after a first attempt, so you can pick the right action for each score band.

```mermaid
quadrantChart
    title Study priority by practice score and content confidence
    x-axis Lower practice score --> Higher practice score
    y-axis Lower confidence in the module --> Higher confidence in the module
    quadrant-1 Polish with light review
    quadrant-2 Find blind spots with the coverage map
    quadrant-3 Restudy the whole domain from its file
    quadrant-4 Confirm with a second timed attempt
    Domain 1 cloud concepts: [0.65, 0.45]
    Domain 2 architecture and services: [0.45, 0.75]
    Domain 3 management and governance: [0.75, 0.65]
```

## Next steps

When a full timed attempt clears the target score, confirm the current exam logistics on the official study guide, then book through the certification page. If you still need to schedule your remaining study time, start from the [study plan](./README.md).
