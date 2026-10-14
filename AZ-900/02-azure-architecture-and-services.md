# AZ-900 Domain 2: Describe Azure Architecture and Services

> Cover 35–40% of the AZ-900 exam, the largest domain, by learning how Azure is physically organized, what it computes and connects, where it stores data, and how it protects all of it.

Domain 2 carries the most weight on Exam AZ-900: Microsoft Azure Fundamentals, so budget the most study time here. It moves from the physical layer — regions, availability zones and datacenters — up through compute, networking, storage and finally identity and security. The questions are still descriptive, but the vocabulary is much larger, and several terms differ by only one word, so learn the contrasts rather than the definitions alone.

## Exam objectives covered in this module

**Describe the core architectural components of Azure**

- Describe Azure regions, region pairs, and sovereign regions
- Describe availability zones
- Describe Azure datacenters
- Describe Azure resources and resource groups
- Describe subscriptions
- Describe management groups
- Describe the hierarchy of resource groups, subscriptions, and management groups

**Describe Azure compute and networking services**

- Compare compute types, including containers, virtual machines, and functions
- Describe virtual machine options, including Azure virtual machines, Azure Virtual Machine Scale Sets, availability sets, and Azure Virtual Desktop
- Describe the resources required for virtual machines
- Describe application hosting options, including web apps, containers, and virtual machines
- Describe virtual networking, including the purpose of Azure virtual networks, subnets, peering, Azure DNS, Azure VPN Gateway, and ExpressRoute
- Define public and private endpoints

**Describe Azure storage services**

- Compare Azure Storage services
- Describe storage tiers
- Describe redundancy options
- Describe storage account options and storage types
- Identify options for moving files, including AzCopy, Azure Storage Explorer, and Azure File Sync
- Describe migration options, including Azure Migrate and Azure Data Box

**Describe Azure identity, access, and security**

- Describe directory services in Azure, including Microsoft Entra ID and Microsoft Entra Domain Services
- Describe authentication methods in Azure, including single sign-on (SSO), multifactor authentication (MFA), and passwordless
- Describe external identities in Azure
- Describe Microsoft Entra Conditional Access
- Describe Azure role-based access control (RBAC)
- Describe the concept of Zero Trust
- Describe the purpose of the defense-in-depth model
- Describe the purpose of Microsoft Defender for Cloud

## How to use this module

- Work sub-area by sub-area; each one maps to a group of services you would otherwise learn separately.
- Read the bold objective lead-in, then the explanation, then trace the diagram to check the relationships.
- Follow the cross-links for hands-on depth — this file stays at exam level on purpose.
- Do the lab once; naming a region, zone, subnet and endpoint yourself makes the vocabulary stick.

## Describe the core architectural components of Azure

### Objective coverage

- **Describe Azure regions, region pairs, and sovereign regions** — A region is a set of datacenters deployed within a latency-defined perimeter and connected by a dedicated regional network; you pick one when you deploy because it determines latency, data residency and available services. Most regions are paired with another region in the same geography, typically hundreds of kilometres away, so that platform updates roll out to one region at a time and a wide-scale incident can prioritise recovery of one pair member. Sovereign regions are isolated instances of Azure for governments and regulated markets, such as US Government regions or the China regions operated by a national partner, with separate portals and endpoints. For exam purposes remember the ranking: region chooses where data lives, region pair gives geographic resilience, sovereign region satisfies legal isolation. [Module 2: Azure global infrastructure](../01-beginner/02-azure-global-infrastructure.md) covers the full geography model.
- **Describe availability zones** — An availability zone is a physically separate group of datacenters within a single region, each with independent power, cooling and networking, and regions that support zones have three of them. Deploying across zones protects an application from a datacenter-level failure while keeping latency between instances low, because zones sit inside the same region's latency perimeter. Zone-redundant services such as zone-redundant storage or zone-spread virtual machine scale sets use this automatically, while single instances placed in one zone remain exposed. Not every region supports availability zones, so a question that needs datacenter-failure tolerance must also assume a zone-enabled region. For workload-level detail see [resilience, scalability and reliability patterns](../02-intermediate/09-resilience-scalability-and-reliability-patterns.md).
- **Describe Azure datacenters** — Azure datacenters are the physical facilities that hold the servers, storage and network gear, with redundant power, cooling and connectivity, and Microsoft designs them for physical security with layered access controls such as badge and biometric entry. You never choose or visit a datacenter: you select a region or an availability zone and Azure places the workload. The datacenter is also where the shared responsibility model starts — physical security of these buildings is always Microsoft's responsibility, while the workloads you run inside them remain yours. Organizations that need Azure services on their own premises extend the same model through Azure Stack and Azure Arc, which are outside the AZ-900 scope beyond knowing they exist.
- **Describe Azure resources and resource groups** — A resource is a single manageable item such as a virtual machine, storage account or web app, and a resource group is a logical container that holds related resources for a solution. Every resource belongs to exactly one resource group, resource groups cannot be nested inside each other, and deleting a resource group deletes everything inside it, which makes it the natural unit for lab cleanup. Resources can sometimes be moved between resource groups, and the resource group also stores metadata such as its own location for compliance reasons. [Module 3: Azure resource hierarchy and governance](../01-beginner/03-azure-resource-hierarchy-and-governance.md) goes deeper on organizing resources.
- **Describe subscriptions** — A subscription is both an access boundary and a billing boundary: it is linked to exactly one Microsoft Entra tenant, it carries its own quotas and limits, and its charges appear on a single invoice. Organizations commonly run several subscriptions to separate environments, departments or cost centres, and role assignments or policies applied at subscription scope are inherited by every resource group and resource underneath. An Azure account can have access to multiple subscriptions, and subscriptions can be moved between management groups without redeploying the workloads. The exam usually tests this as "which boundary controls billing" — that is the subscription.
- **Describe management groups** — Management groups are containers that organize subscriptions so that governance is applied once and inherited everywhere below. A subscription can have only one parent management group, management groups can be nested several levels deep under a single tenant root, and all subscriptions in the tree inherit the Azure Policy and role assignments placed above them. This is how a large organization enforces rules such as allowed regions or required tags across dozens of subscriptions without editing each one. When a question mentions "apply a policy to many subscriptions at once", the answer is a management group.
- **Describe the hierarchy of resource groups, subscriptions, and management groups** — The hierarchy runs from the tenant root down through management groups, then subscriptions, then resource groups, and finally resources, and control flows downward by inheritance. A role assignment or policy at a higher level reaches everything below it, which is why governance is designed top-down and exceptions are made at the lowest practical scope. Billing and quota boundaries exist at the subscription level, while lifecycle and deletion boundaries exist at the resource group level. Learn the mnemonic order — management groups, subscriptions, resource groups, resources — because questions frequently ask which level a given control belongs to. See [enterprise landing zones and governance at scale](../04-expert/01-enterprise-landing-zones-and-governance-at-scale.md) for how this is applied at enterprise size.

```mermaid
flowchart TD
    GEO["Geography"] --> REG["Region"]
    GEO --> SOV["Sovereign region: US Gov Virginia"]
    REG --> PAIR["Region pair: East US and West US"]
    REG --> AZ["Availability zones 1 to 3"]
    AZ --> DC["Datacenters<br/>physical hosts, power, cooling"]
    ROOT["Tenant root management group"] --> MG["Management groups"]
    MG --> SUB["Subscriptions<br/>billing and quota boundary"]
    SUB --> RG["Resource groups<br/>lifecycle boundary"]
    RG --> RES["Resources: virtual machine, storage account, web app"]
```

## Describe Azure compute and networking services

> [!NOTE]
> **Azure compute capability categories.** A useful legacy exam note lists the categories of workload Azure can host: Windows and Linux servers, databases, message queues, content delivery network, batch processing jobs and file storage. Azure has more than 1,000 services, so the exam only expects you to know the categories and a handful of flagship examples such as Azure Virtual Machines, Azure SQL Database, Azure Service Bus, Azure Front Door, Azure Batch and Azure Files.

### Objective coverage

- **Compare compute types, including containers, virtual machines, and functions** — Virtual machines give you an entire operating system and the most control, but you own patching, scaling and capacity planning. Containers package an application with its dependencies and share the host kernel, so they start in seconds, pack densely and suit microservices; Azure runs them in Azure Container Instances, Azure Container Apps or Azure Kubernetes Service. Functions are serverless: event-driven code that scales to zero and bills per execution, which is the least management and the least control. The exam contrast is usually "which option minimizes operational overhead" — answer functions for event-driven code, containers for portable services, virtual machines for full control.
- **Describe virtual machine options, including Azure virtual machines, Azure Virtual Machine Scale Sets, availability sets, and Azure Virtual Desktop** — Azure virtual machines are the standard IaaS offering, sized by family and SKU for general purpose, compute, memory, storage or GPU workloads. Virtual Machine Scale Sets manage a group of identical virtual machines with autoscaling and load balancing, which is the standard answer for horizontal scale of a web tier. Availability sets spread virtual machines across fault domains and update domains inside one datacenter to survive hardware failure or planned maintenance, while availability zones give stronger protection against a whole-datacenter failure. Azure Virtual Desktop is desktop and application virtualization delivered from Azure, supporting multi-session Windows desktops, which is the correct answer when a scenario mentions remote desktops for a workforce. Continue with [virtual machines in depth](../02-intermediate/01-virtual-machines-in-depth.md).
- **Describe the resources required for virtual machines** — Before a virtual machine can exist you need a size, which determines vCPU count, memory, temporary disk, network bandwidth and supported data disks, plus an image that becomes the operating system disk. You also need a network interface placed in a subnet of a virtual network, and around it the supporting resources: the resource group for lifecycle, a network security group for traffic rules, optionally a public IP address for inbound internet access and data disks for extra storage. Related resources such as the virtual network, managed disks and load balancer are separate resources you can see and bill individually. A common exam phrasing is "which resources are required to deploy a virtual machine" — size, network interface and operating system disk are the ones you cannot skip.
- **Describe application hosting options, including web apps, containers, and virtual machines** — Web apps hosted in Azure App Service are the PaaS option: you deploy code or a container, and Microsoft manages the platform, TLS certificates, scaling and deployment slots. Containers run on Azure Container Apps for serverless scale, Azure Kubernetes Service when you need full orchestration control, or Azure Container Instances for simple bursty tasks. Virtual machines host applications when you need operating-system-level customization, legacy middleware or software that the platform will not support. Choose by how much of the platform you want to own: App Service for web workloads, containers for portability and microservices, virtual machines for maximum control. [App Service and web hosting](../02-intermediate/02-app-service-and-web-hosting.md) and [containers and container apps](../02-intermediate/03-containers-and-container-apps.md) cover the first two in detail.
- **Describe virtual networking, including the purpose of Azure virtual networks, subnets, peering, Azure DNS, Azure VPN Gateway, and ExpressRoute** — An Azure virtual network gives you an isolated network with your own address space, for example 10.0.0.0/16, inside a region, and subnets segment that space and can be delegated to services. Peering connects two virtual networks so resources talk over the Azure backbone, and it is non-transitive, so a hub network is the usual pattern. Azure DNS hosts public zones and private zones so names resolve inside virtual networks without custom servers. Azure VPN Gateway builds encrypted tunnels over the internet for site-to-site and point-to-site connectivity, while ExpressRoute is a private dedicated circuit through a connectivity provider that never touches the public internet and offers more predictable performance. See [Module 7: Azure networking fundamentals](../01-beginner/07-azure-networking-fundamentals.md) and [Enterprise networking and hybrid connectivity](../03-advanced/02-enterprise-networking-and-hybrid-connectivity.md).
- **Define public and private endpoints** — A public endpoint is an address reachable over the internet, such as a virtual machine's public IP address or the default blob endpoint of a storage account. A private endpoint is a network interface in one of your subnets, holding a private IP address that represents a PaaS service, created through Azure Private Link, so traffic to that service stays inside your virtual network and on the Azure backbone. Once a private endpoint exists you can set public network access to disabled, which is the standard way to remove internet exposure from storage accounts, databases and key vaults. Service endpoints are the older alternative: they keep traffic on the Azure backbone but the service still has a public IP address, which is exactly the distinction exam questions probe.

```mermaid
flowchart TD
    Q1{"Do you need control of the operating system?"}
    Q1 -->|Yes| VM["Azure virtual machines<br/>most control, you patch"]
    Q1 -->|No| Q2{"Is the workload event-driven and bursty?"}
    Q2 -->|Yes| FN["Azure Functions<br/>scale to zero, pay per execution"]
    Q2 -->|No| Q3{"Do you ship a container image?"}
    Q3 -->|Yes| CA["Azure Container Apps or AKS<br/>portable services"]
    Q3 -->|No| APP["Azure App Service<br/>managed web hosting"]
```

```mermaid
flowchart LR
    RG["Resource group"] --> VM["Virtual machine"]
    SIZE["Size: vCPU, memory, bandwidth"] --> VM
    IMG["Image and operating system disk"] --> VM
    NIC["Network interface"] --> VM
    NIC --> SUB["Subnet in a virtual network"]
    NSG["Network security group"] --> SUB
    PIP["Optional public IP and data disks"] --> VM
```

```mermaid
flowchart LR
    ONPREM["On-premises network"] -->|"encrypted tunnel over internet"| GW["VPN Gateway"]
    ONPREM -->|"private dedicated circuit"| ER["ExpressRoute"]
    GW --> HUB["Hub virtual network"]
    ER --> HUB
    HUB -->|"peering"| SPOKE["Spoke virtual network"]
    SPOKE --> SUB1["Subnet: web tier"]
    SPOKE --> SUB2["Subnet: data tier"]
    SPOKE --> DNS["Azure DNS private zone"]
```

```mermaid
sequenceDiagram
    participant C as Client in the virtual network
    participant PE as Private endpoint network interface
    participant ST as Storage account
    participant I as Internet client
    C->>PE: Blob request over a private IP address
    PE->>ST: Traffic stays on the Azure backbone
    ST-->>PE: Response
    PE-->>C: Response
    I->>ST: Request to the public endpoint
    ST-->>I: Rejected because public network access is disabled
```

## Describe Azure storage services

### Objective coverage

- **Compare Azure Storage services** — Azure Blob Storage holds unstructured objects such as images, video, backups and log files, and Data Lake Storage Gen2 adds a hierarchical namespace for analytics. Azure Files provides fully managed SMB and NFS shares that virtual machines and on-premises servers mount like any network drive. Azure Queue Storage carries messages between application components for asynchronous processing, and Azure Table Storage is a NoSQL key and attribute store for large semi-structured datasets. Azure managed disks are the block storage layer behind virtual machines, appearing as a resource you attach rather than a service you query. Choose by data shape: objects to Blob, shared files to Files, messages to Queue, key-value data to Table. For depth, read [Module 6: Azure storage fundamentals](../01-beginner/06-azure-storage-fundamentals.md) and [storage in depth](../02-intermediate/05-azure-storage-in-depth.md).
- **Describe storage tiers** — The hot tier is for data accessed frequently and has the highest storage cost but the lowest access cost; cool is for infrequent access with a minimum storage period measured in weeks; cold is for rarely accessed data with a longer minimum period; and archive stores data offline for hours-long retrieval with the lowest storage cost. Premium performance tiers exist for latency-sensitive workloads such as premium block blobs, premium file shares and premium page blobs for virtual machine disks. Lifecycle management policies move blobs between tiers automatically as data ages, which is the recommended way to manage cost without deleting data. The exam usually tests the direction of the trade-off: colder tier, cheaper to store, more expensive and slower to read.
- **Describe redundancy options** — Locally redundant storage replicates data three times inside a single datacenter, and zone-redundant storage spreads three copies across availability zones in one region. Geo-redundant storage adds an asynchronous copy to the paired secondary region, and geo-zone-redundant storage combines zone redundancy in the primary region with a secondary-region copy. Read-access variants, RA-GRS and RA-GZRS, make the secondary region readable, which lets you design for read availability during a regional incident. Pick the lowest option that meets the durability and availability requirement, because each step outward costs more.
- **Describe storage account options and storage types** — A storage account is the namespace and management container for all storage data, and choosing its kind and performance tier is the first decision. Standard general-purpose v2 accounts support Blob, Files, Queue, Table and Data Lake Storage Gen2 with every redundancy option, and are the default for most workloads. Premium accounts specialize: premium block blobs for high-transaction blobs, premium file shares for low-latency SMB shares and premium page blobs for virtual machine disks that need high IOPS. Account settings such as the required secure transfer, allowed network access and access tier shape every service inside it, so treat the account as a security boundary as well as a container.
- **Identify options for moving files, including AzCopy, Azure Storage Explorer, and Azure File Sync** — AzCopy is a command-line utility for fast, scriptable copies and synchronisation between local file systems and storage accounts, or between accounts, and it supports Microsoft Entra ID or SAS token authentication. Azure Storage Explorer is a cross-platform graphical tool for browsing and managing blobs, files, queues and tables, which suits interactive work across several accounts. Azure File Sync installs an agent on a Windows Server and keeps a bidirectional relationship with an Azure file share, adding cloud tiering so rarely used files stay in Azure while names and metadata remain local. Match the tool to the scenario: scripted bulk copy, manual browsing, or continuous hybrid file share.
- **Describe migration options, including Azure Migrate and Azure Data Box** — Azure Migrate is the central hub for discovery, assessment and migration of on-premises servers, databases and web applications, covering VMware, Hyper-V and physical machines, dependency analysis, cost sizing and the actual replication to Azure. Azure Data Box is a physical appliance Microsoft ships to you so that very large datasets can be loaded offline and returned to Azure, which is the right answer when bandwidth is the constraint or the transfer would take weeks online. A useful split: Azure Migrate moves whole workloads, Data Box moves bulk data, and AzCopy or Storage Explorer move files over the network. Plan the cutover with [migration and modernization at scale](../04-expert/08-migration-and-modernization-at-scale.md).

```mermaid
flowchart TD
    LRS["LRS: three copies in one datacenter"] --> ZRS["ZRS: three copies across availability zones"]
    ZRS --> GRS["GRS: primary region plus an asynchronous copy in the paired region"]
    GRS --> GZRS["GZRS: zone redundant primary plus a secondary region copy"]
    GZRS --> RA["RA-GRS and RA-GZRS: read access in the secondary region"]
```

```mermaid
flowchart TD
    Q1{"Is an entire workload moving to Azure?"}
    Q1 -->|Yes| MIG["Azure Migrate: discovery, assessment, migration"]
    Q1 -->|"No, only files"| Q2{"Network transfer or shipped appliance?"}
    Q2 -->|"Network"| Q3{"Scripted, interactive or continuous?"}
    Q2 -->|"Physical appliance"| DB["Azure Data Box"]
    Q3 -->|"Scripted copies"| AZ["AzCopy"]
    Q3 -->|"Interactive browsing"| SE["Azure Storage Explorer"]
    Q3 -->|"Keep a Windows Server in sync"| FS["Azure File Sync"]
```

## Describe Azure identity, access, and security

### Objective coverage

- **Describe directory services in Azure, including Microsoft Entra ID and Microsoft Entra Domain Services** — Microsoft Entra ID is the cloud identity provider for Azure, Microsoft 365 and thousands of SaaS applications: it stores users, groups and service principals in a tenant and speaks modern protocols such as OAuth 2.0, OpenID Connect and SAML. Microsoft Entra Domain Services provides a managed domain inside Azure with LDAP, Kerberos and NTLM authentication, domain join and Group Policy support, so legacy applications that cannot be modernized keep working without you deploying and patching domain controllers. The exam distinction is simple: Entra ID for cloud identity and modern authentication, Entra Domain Services when an application requires traditional Active Directory protocols. For depth see [Module 8: Azure identity and security fundamentals](../01-beginner/08-azure-identity-and-security-fundamentals.md) and [Identity, RBAC and governance](../02-intermediate/07-identity-rbac-and-governance.md).
- **Describe authentication methods in Azure, including single sign-on (SSO), multifactor authentication (MFA), and passwordless** — Authentication proves who a user or service is, and Microsoft Entra ID acts as the identity provider that does it once and issues tokens that other applications trust. Single sign-on means a user signs in once and reaches many applications without retyping credentials, which removes password sprawl and reduces helpdesk load; the identity provider issues a token per application rather than the user proving identity repeatedly. Multifactor authentication requires factors from more than one category — something you know such as a password or PIN, something you have such as a phone or security key, something you are such as a fingerprint — so a stolen password is not enough on its own. Passwordless methods remove the password entirely: Microsoft Authenticator phone sign-in, Windows Hello for Business using a PIN or biometric backed by a device key, and FIDO2 security keys that are phishing-resistant hardware authenticators. Use MFA everywhere, and prefer passwordless for administrators and for any environment exposed to the internet.
- **Describe external identities in Azure** — Microsoft Entra External ID covers identities that are not your employees: the workforce tenant configuration continues to manage staff, while Microsoft Entra External ID for customers provides sign-up, sign-in, branding and social or email sign-in for consumer-facing applications, replacing the earlier business-to-consumer identity service for new projects. B2B collaboration invites external partners into your own tenant as guest users who authenticate with their own credentials, so you never create or share a password, and their access is governed by cross-tenant access settings, conditional policies and periodic access reviews. Federation lets a partner's own identity provider, such as another Microsoft Entra tenant or a SAML provider, be trusted directly so their users sign in with their existing accounts. B2B direct connect extends this to scenarios such as shared channels in Microsoft Teams, where users remain in their home tenant. Decide by asking who owns the credential: guests for partners, External ID for customers, federation when a partner's directory should remain authoritative.
- **Describe Microsoft Entra Conditional Access** — Conditional Access is the policy engine in front of authentication: it evaluates signals such as the user or group, the application being accessed, device compliance and platform, network location, client application type and sign-in risk, then decides whether to grant, block, or require an extra control. Typical policies require MFA outside a trusted named location, require a compliant or hybrid-joined device for sensitive applications, or block legacy authentication protocols entirely. Session controls can limit what happens after access is granted, for example enforcing sign-in frequency or restricting downloads in unmanaged browsers. Conditional Access requires Microsoft Entra ID P1 or P2 licensing, so a question mentioning that the feature is unavailable usually points at licensing rather than configuration.
- **Describe Azure role-based access control (RBAC)** — Azure role-based access control authorizes actions on Azure resources by combining three things: a security principal such as a user, group, service principal or managed identity; a role definition that lists permitted actions, with built-in roles such as Owner, Contributor and Reader and custom roles when needed; and a scope that is a management group, subscription, resource group or single resource. Assignments inherit downward, so a Reader assignment on a subscription grants read access to everything inside it, and deny assignments take precedence over allow. Keep to least privilege by assigning the narrowest role at the narrowest scope, and remember the exam contrast: Entra roles govern the directory, Azure RBAC roles govern Azure resources.
- **Describe the concept of Zero Trust** — Zero Trust is a security approach built on three principles: verify explicitly using all available signals, grant least privilege access with just-in-time and just-enough permissions, and assume breach so that the design limits blast radius and assumes no network location is inherently safe. It applies across identity, devices, applications, data, infrastructure and networks, and it replaces the older assumption of a trusted internal network with continuous evaluation on every access request. Microsoft maps this to familiar controls: Microsoft Entra ID and Conditional Access for identity, Defender for Cloud for posture and workload protection, and private endpoints and segmentation for networks. Expect questions that pair a principle with the control that implements it, such as "assume breach" with network segmentation and least privilege. [Advanced security, Zero Trust and compliance](../04-expert/07-advanced-security-zero-trust-and-compliance.md) is the deeper treatment.
- **Describe the purpose of the defense-in-depth model** — Defense in depth is a layered model of security controls, arranged from the physical layer inward through identity and access, perimeter, network, compute and application, with data at the center because data is what attackers ultimately want. If one layer is breached, the next layer limits the attacker's progress, so the model assumes no single control is perfect. The layers are: physical security of facilities; identity and access through MFA, Conditional Access and least privilege; perimeter controls such as DDoS protection and firewalls; network controls such as segmentation, network security groups and private endpoints; compute hardening and patching; application-level secure coding and secret management; and finally data encryption, classification and access control. Defense in depth is the *where* of security controls, while Zero Trust is the *how* — the two complement each other and are often tested together, for example asking which layer mitigates a given attack.
- **Describe the purpose of Microsoft Defender for Cloud** — Microsoft Defender for Cloud is the cloud security posture management and workload protection service: it continuously assesses your Azure, hybrid and multicloud resources against security baselines and produces a secure score with prioritized recommendations. Defender plans add threat protection for specific workloads such as servers, containers, storage, databases, App Service, Key Vault and AI services, generating security alerts and enabling features such as just-in-time virtual machine access. A regulatory compliance dashboard maps your current state to standards so audits become evidence-gathering rather than archaeology. It does not replace a SIEM or your own controls; its purpose is to find misconfigurations, measure posture and detect threats across the estate.

```mermaid
flowchart TD
    P["Physical security<br/>datacenter access controls"] --> ID["Identity and access<br/>MFA, Conditional Access, least privilege"]
    ID --> PER["Perimeter<br/>DDoS protection, Azure Firewall"]
    PER --> NET["Network<br/>segmentation, network security groups, private endpoints"]
    NET --> CMP["Compute<br/>patching, hardening, endpoint protection"]
    CMP --> APP["Application<br/>secure code, secrets management"]
    APP --> DATA["Data<br/>encryption, classification, access control"]
    DATA --> GOAL["Attacker objective: data at the center"]
```

```mermaid
sequenceDiagram
    participant U as User
    participant W as Windows 11 device
    participant E as Microsoft Entra ID
    participant A as SaaS application
    U->>W: Signs in with Windows Hello
    W->>E: Device key authenticates the user, passwordless
    U->>A: Opens the application
    A->>E: Redirects for authentication
    E->>U: Requests MFA because Conditional Access requires it
    U-->>E: Approves the prompt in Microsoft Authenticator
    E-->>A: Issues a token for the application
    A-->>U: Access granted through single sign-on
```

## Hands-on lab: build a small web tier and expose storage privately

Use a free or pay-as-you-go subscription and substitute a unique suffix.

1. **Create the boundaries** — one resource group for the whole lab.

```bash
az group create --name rg-az900-net --location eastus --tags Environment=Lab Owner=you@example.com
```

2. **Create the network** — a virtual network with an application subnet, which the virtual machine and the private endpoint will share.

```bash
az network vnet create --name vnet-az900 --resource-group rg-az900-net \
  --address-prefix 10.0.0.0/16 --subnet-name subnet-app --subnet-prefix 10.0.1.0/24
```

3. **Deploy a virtual machine** — note the resources Azure creates alongside it: network interface, operating system disk, network security group and public IP address.

```bash
az vm create --resource-group rg-az900-net --name vm-az900 \
  --image Ubuntu2204 --size Standard_B1s --vnet-name vnet-az900 --subnet subnet-app \
  --admin-username azureuser --generate-ssh-keys
```

4. **Create a storage account and disable public access to it.**

```bash
az storage account create --name staz900<unique> --resource-group rg-az900-net \
  --location eastus --sku Standard_LRS --kind StorageV2 --allow-blob-public-access false
```

5. **Add a private endpoint** for the blob service and connect it to the application subnet.

```bash
ST_ID=$(az storage account show --name staz900<unique> --resource-group rg-az900-net --query id --output tsv)
az network private-endpoint create --name pe-store --resource-group rg-az900-net \
  --vnet-name vnet-az900 --subnet subnet-app --connection-name conn-store \
  --private-connection-resource-id "$ST_ID" --group-id blob
```

6. **Disable public network access** and confirm the account no longer answers on its public endpoint while the private endpoint still resolves inside the virtual network.

```bash
az storage account update --name staz900<unique> --resource-group rg-az900-net --public-network-access Disabled
nslookup staz900<unique>.blob.core.windows.net
```

7. **Inspect the hierarchy** — in the portal, open the resource group to see the virtual network, virtual machine with its supporting resources, storage account and private endpoint together, then verify the private endpoint connection state is Approved.

8. **Cleanup** — delete the resource group and everything inside it.

```bash
az group delete --name rg-az900-net --yes --no-wait
```

**Expected outcome:** one resource group holding a virtual network, subnet, virtual machine with its supporting resources, a storage account and a private endpoint, with public access to storage turned off and traffic arriving over a private IP address.

## Exam tips

- Separate "where data lives" from "how many copies exist": region answers residency, availability zone or redundancy option answers resilience.
- When a question mentions remote desktops for many users, reach for Azure Virtual Desktop rather than virtual machine scale sets.
- Pair the words "dedicated private connection, does not use the public internet" with ExpressRoute, and "encrypted tunnel over the internet" with Azure VPN Gateway.
- Read redundancy acronyms in order of protection: LRS inside one datacenter, ZRS across zones, GRS across regions, and RA- variants add read access to the secondary.
- Distinguish Azure RBAC from Entra roles, and public endpoint from private endpoint — these two pairs generate the most subtle distractors in this domain.
- The passing score is 700 out of 1000; confirm current question counts and duration on the official exam page instead of memorizing figures.

## Best practices

| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Group resources that share a lifecycle | Deleting one resource group is the safest cleanup and the clearest ownership model | Keep an environment's resources in one resource group and delete at decommissioning |
| Apply governance at the highest appropriate scope | Inherited policy and RBAC prevent per-subscription drift | Assign policies and roles at management group or subscription scope, adding exceptions lower down |
| Design for zone and region failure | A single instance in a single zone is a single point of failure | Spread production tiers across availability zones and pair regions for critical systems |
| Remove public exposure from platform services | Public endpoints are scanned continuously by attackers | Create private endpoints, then disable public network access on storage, databases and key vaults |
| Prefer passwordless authentication with MFA fallback | Passwords are phished; device-bound credentials are not | Enable Windows Hello, Microsoft Authenticator sign-in and FIDO2 keys, then enforce MFA for the rest |
| Layer controls instead of trusting one boundary | Defense in depth assumes any single layer can fail | Combine identity, network, compute, application and data controls on the same workload |

## Common pitfalls

| Symptom or wrong answer | Likely cause | Correct understanding |
| --- | --- | --- |
| Choosing an availability set for datacenter-failure protection | Availability sets are inside one datacenter | Availability sets protect against hardware faults and maintenance; availability zones protect against a datacenter failure |
| Treating Microsoft Entra Domain Services as the same thing as Microsoft Entra ID | Both carry the Entra name but serve different protocols | Entra ID is the cloud identity provider; Entra Domain Services supplies managed LDAP, Kerberos and Group Policy for legacy workloads |
| Assuming the secondary region is usable in a GRS account | The "R" for read access is a separate option | Only RA-GRS and RA-GZRS allow reads from the secondary region |
| Answering ExpressRoute for a short-term encrypted tunnel requirement | Confusing a dedicated circuit with a VPN | ExpressRoute is a private dedicated connection through a provider; VPN Gateway tunnels over the internet |
| Assigning Owner at subscription scope "because it is simple" | Skipping least privilege for convenience | Assign the narrowest role at the narrowest scope; Owner at subscription scope can change everything beneath |
| Believing Defender for Cloud replaces other controls | Posture management is not a substitute for design | Defender for Cloud assesses, recommends and detects — it complements identity, network and data controls rather than replacing them |

## Knowledge check

1. **Q:** Which storage redundancy option stores three copies across availability zones in one region?  **A:** Zone-redundant storage, or ZRS, which survives the loss of a single datacenter while staying in one region.
2. **Q:** A partner's employees must access your Azure resources using their own corporate credentials. Which capability covers this?  **A:** B2B collaboration, which invites them as guest users in your tenant, governed by cross-tenant access settings.
3. **Q:** Which Azure resources are required before a virtual machine can start?  **A:** A size, an image that becomes the operating system disk, and a network interface attached to a subnet, inside a resource group with supporting resources such as a network security group.
4. **Q:** Which service gives a storage account a private IP address inside your virtual network?  **A:** A private endpoint, created through Azure Private Link, after which public network access can be disabled.
5. **Q:** What is the difference in purpose between Zero Trust and defense in depth?  **A:** Zero Trust is the operating principle — verify explicitly, least privilege, assume breach — while defense in depth is the layered placement of controls from physical security to data.

## Further reading

- [Exam AZ-900: Microsoft Azure Fundamentals](https://learn.microsoft.com/credentials/certifications/exams/az-900/)
- [Azure regions and availability zones](https://learn.microsoft.com/azure/reliability/availability-zones-overview)
- [Azure resource management hierarchy](https://learn.microsoft.com/azure/governance/management-groups/overview)
- [Azure Private Link and private endpoints](https://learn.microsoft.com/azure/private-link/private-endpoint-overview)
- [Azure storage redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy)

## Next steps

- [Next: Describe Azure management and governance](./03-management-and-governance.md)
