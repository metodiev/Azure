# AZ-900 Domain 1: Describe Cloud Concepts

> Cover 25–30% of the AZ-900 exam by being able to define cloud computing, the shared responsibility model, cloud models, cloud benefits and the three cloud service types in exam language.

Domain 1 is the conceptual opening of Exam AZ-900: Microsoft Azure Fundamentals and usually makes up a quarter to a third of the scored questions. Nothing here demands hands-on product knowledge — every question tests whether you can define, compare and choose, not whether you can configure. Study it as a set of contrasts: public versus private versus hybrid, consumption-based versus fixed cost, and IaaS versus PaaS versus SaaS, because the exam rarely asks a definition in isolation.

## Exam objectives covered in this module

**Describe cloud computing**

- Define cloud computing
- Describe the shared responsibility model
- Define cloud models, including public, private, and hybrid
- Identify appropriate use cases for each cloud model
- Describe the consumption-based model
- Compare cloud pricing models
- Describe serverless

**Describe the benefits of using cloud services**

- Describe the benefits of high availability and scalability in the cloud
- Describe the benefits of reliability and predictability in the cloud
- Describe the benefits of security and governance in the cloud
- Describe the benefits of manageability in the cloud

**Describe cloud service types**

- Describe infrastructure as a service (IaaS)
- Describe platform as a service (PaaS)
- Describe software as a service (SaaS)
- Identify appropriate use cases for each cloud service type (IaaS, PaaS, and SaaS)

## How to use this module

- Read the objective list above first, then find the matching bold lead-in under each sub-area; the wording is verbatim so you can map the exam to your notes in seconds.
- Read the explanation and the diagram underneath it, then answer the knowledge check without looking back.
- Follow the cross-links only when a concept still feels abstract — the beginner track teaches the same ideas with longer examples.
- Finish with the hands-on lab so that consumption, scaling and service types stop being vocabulary and become things you have seen.
- Retake the practice exam in the [objective coverage map](./04-objective-coverage-map.md) after this module and return to any bullet you miss.

## Describe cloud computing

### Objective coverage

- **Define cloud computing** — Cloud computing is the delivery of computing services such as compute, storage, networking, databases and analytics over the internet ("the cloud"), using a consumption-based pricing model instead of owning hardware. Microsoft describes it through a few essential characteristics: on-demand self-service, broad network access, resource pooling, rapid elasticity and measured service. In Azure this means you open the portal, pick a region and a size, and have a running virtual machine in minutes with no purchase order and no racking. The exam traps are answers that mention physical hardware you must buy, or "a server in your office that you access remotely" — those describe private hosting, not cloud computing. For the long-form version, read [Module 1: Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md).
- **Describe the shared responsibility model** — The shared responsibility model divides who secures what: Microsoft is always responsible for the physical datacenter, hosts and physical network, while you are always responsible for your information and data, your accounts and identities, and your devices. Everything in between — operating systems, network controls, applications — moves between you and Microsoft depending on the service type. In IaaS you patch the guest operating system of an Azure virtual machine; in PaaS such as Azure App Service, Microsoft patches the runtime and you only manage your code and data; in SaaS such as Microsoft 365 almost everything is Microsoft's except your data, identities and devices. The exam frequently asks "who is responsible for X" — recall first that data and identities never leave your side. See [Module 8: Azure identity and security fundamentals](../01-beginner/08-azure-identity-and-security-fundamentals.md) for the security view of the same model.
- **Define cloud models, including public, private, and hybrid** — A **public cloud** is owned by a provider such as Microsoft and shared by many customers over the internet, which is what an Azure subscription gives you. A **private cloud** is dedicated to a single organization, either on its own hardware in its own datacenter or hosted by a third party; Azure offers dedicated options but the classic private cloud is on-premises. A **hybrid cloud** connects the two so workloads can run where they fit best, using technologies such as Azure Arc, Azure VPN Gateway and ExpressRoute. The exam wording says "define", so be ready to distinguish the three in one sentence each rather than to design one.
- **Identify appropriate use cases for each cloud model** — Choose **public cloud** for web applications with variable demand, development and test environments, and anything that benefits from rapid global scale without capital spending. Choose **private cloud** when regulation, data residency or legacy platforms require dedicated hardware you control, or when an application cannot be modernized off specific infrastructure. Choose **hybrid cloud** for gradual migration, for keeping sensitive data on-premises while bursting compute to Azure, or for connecting on-premises Active Directory identities to cloud services. If a question mentions "some workloads must stay on-premises while others move to Azure", the expected answer is hybrid. See [Enterprise landing zones and governance at scale](../04-expert/01-enterprise-landing-zones-and-governance-at-scale.md) for how organizations scale these choices.
- **Describe the consumption-based model** — The consumption-based model means you pay only for the resources you use, for as long as you use them, with no upfront hardware purchase. It replaces large capital expenditure with operational expenditure that is metered and billed, and it removes the need to size hardware for peak demand. In Azure this is visible in ordinary operations: a virtual machine that is stopped and deallocated stops accruing compute charges, whereas storage is billed per gigabyte stored per month. Cost predictability is not automatic — the exam expects you to know that budgets, tags and cost analysis exist precisely because consumption fluctuates. [Module 9: Cost management and SLAs](../01-beginner/09-cost-management-and-slas.md) shows the mechanics.
- **Compare cloud pricing models** — Azure offers several pricing models, and the exam tests which fits a scenario. **Pay-as-you-go** charges the metered rate for what you consume and suits unpredictable or short-lived workloads. **Reserved instances** commit to one or three years for a discount on steady, predictable workloads. **Spot pricing** uses spare capacity at a large discount for interruptible workloads such as batch jobs, with the trade-off that Azure can evict the resource. **Azure Hybrid Benefit** applies existing Windows Server or SQL Server licences in Azure to reduce licence costs, and free-tier and trial offers lower the entry cost. Spend a minute on each and do not memorize numbers — read current rates on the official Azure pricing pages.
- **Describe serverless** — Serverless is a model where the platform manages the infrastructure entirely, scaling to zero when nothing runs and charging only for executions or consumed capacity. Azure Functions runs small pieces of code triggered by HTTP requests, timers, queues or events without you provisioning a server. Logic Apps covers workflow and integration scenarios in the same style, while Azure Container Apps and Container Apps jobs bring scale-to-zero to containerized workloads. The trade-offs to remember are cold-start latency and less control over the runtime, which is why [serverless and event-driven architecture](../03-advanced/04-serverless-and-event-driven-architecture.md) is a design choice rather than a default.

```mermaid
flowchart TD
    A["Shared responsibility model"] --> B["Always the customer<br/>data, identities, accounts, devices"]
    A --> C["Shared, shifts with service type<br/>operating system, network controls, application"]
    A --> D["Always Microsoft<br/>physical hosts, physical network, datacenter"]
    B --> E["IaaS: you manage the operating system"]
    C --> E
    C --> F["PaaS: Microsoft manages the runtime"]
    D --> G["SaaS: Microsoft manages nearly everything"]
```

```mermaid
flowchart TD
    Q1{"Must every workload stay on hardware dedicated to you?"}
    Q1 -->|Yes| Q2{"Can some workloads still move to Azure?"}
    Q1 -->|No| PUB["Public cloud<br/>Azure subscription, pay as you go"]
    Q2 -->|Yes| HYB["Hybrid cloud<br/>Azure Arc, VPN Gateway, ExpressRoute"]
    Q2 -->|No| PRI["Private cloud<br/>on-premises or hosted dedicated hardware"]
```

```mermaid
flowchart LR
    subgraph capex["Traditional datacenter"]
        C1["Large upfront hardware purchase"]
        C2["Capacity sized for peak demand"]
        C3["You patch, maintain and refresh it"]
    end
    subgraph opex["Consumption-based cloud"]
        O1["No upfront hardware purchase"]
        O2["Scale with demand, stop paying when idle"]
        O3["Microsoft maintains the platform"]
    end
    C1 --> O1
    C2 --> O2
    C3 --> O3
```

## Describe the benefits of using cloud services

### Objective coverage

- **Describe the benefits of high availability and scalability in the cloud** — High availability means the workload stays reachable with minimal downtime, and Azure delivers it through redundant infrastructure: availability zones inside a region, region pairs across geographies, and platforms such as Azure Load Balancer that route around failures. Scalability means capacity can grow or shrink with demand, either **vertically** by moving to a larger size or **horizontally** by adding more instances of the same size. Azure Virtual Machine Scale Sets and App Service autoscale add and remove instances automatically, which is why the cloud scales further and faster than a fixed datacenter. Expect the exam to phrase scaling as "add more virtual machines" (horizontal) versus "upgrade to a larger virtual machine" (vertical). [Module 2: Azure global infrastructure](../01-beginner/02-azure-global-infrastructure.md) covers the physical design behind high availability.
- **Describe the benefits of reliability and predictability in the cloud** — Reliability is the ability of a system to recover from failures and keep functioning, and cloud designs achieve it through redundancy, health probes, automated failover between zones or regions, and tested backups. Predictability splits into **performance predictability** (autoscaling, load balancing and traffic managers keep response times steady as load changes) and **cost predictability** (the pricing calculator estimates spend before deployment, and Cost Management budgets and forecasts track it after). Together they let a team commit to service levels without over-provisioning hardware. Reliability engineering patterns are explored further in [resilience, scalability and reliability patterns](../02-intermediate/09-resilience-scalability-and-reliability-patterns.md).
- **Describe the benefits of security and governance in the cloud** — Cloud security is a shared effort: Microsoft operates hardened physical facilities, encrypts data at rest and in transit by default, and publishes compliance certifications you inherit rather than build yourself. You then apply centralized controls such as Microsoft Entra ID for authentication, Azure role-based access control for authorization, Azure Policy for guardrails, and resource locks for accidental-change protection. Governance benefits scale because policy and identity are defined once at a management group or subscription scope and inherited by everything below. Compliance templates and audit evidence are available from the same platform, which shortens external audits. [Identity, RBAC and governance](../02-intermediate/07-identity-rbac-and-governance.md) is the deeper module.
- **Describe the benefits of manageability in the cloud** — Manageability has two halves the exam likes to separate. **Management of the cloud** is what you can do to your resources: autoscale, templates that recreate environments, automated patching, health monitoring and alerts. **Management in the cloud** is how you reach them: the Azure portal, Azure CLI, Azure PowerShell, Azure Cloud Shell and REST APIs from anywhere with a browser or terminal. Adding Azure Monitor, Advisor and Policy means a small team can operate a large estate without physically visiting anything. [Module 4: Azure portal, CLI, PowerShell and Cloud Shell](../01-beginner/04-azure-portal-cli-powershell-cloud-shell.md) walks through the tools.

```mermaid
mindmap
  root((Cloud benefits))
    High availability
      Availability zones
      Region pairs
    Scalability
      Vertical scaling
      Horizontal scaling
    Reliability and predictability
      Automated failover
      Performance and cost forecasts
    Security and governance
      Entra ID and RBAC
      Azure Policy and locks
    Manageability
      Portal and CLI
      Monitoring and infrastructure as code
```

```mermaid
sequenceDiagram
    participant U as User
    participant LB as Azure Load Balancer
    participant A as App instance in zone 1
    participant B as App instance in zone 2
    U->>LB: HTTPS request
    LB->>A: Routes to a healthy instance
    A-->>LB: Response
    LB-->>U: Response
    Note over A,B: Zone 1 fails and the health probe removes it
    U->>LB: Next request
    LB->>B: Routes to the surviving zone
    B-->>LB: Response
    LB-->>U: Response
```

```mermaid
quadrantChart
    title Cloud deployment models by control and operational effort
    x-axis Low customer control --> High customer control
    y-axis Low operational effort --> High operational effort
    quadrant-1 Most control, most effort
    quadrant-2 Dedicated but still yours to run
    quadrant-3 Fastest to adopt
    quadrant-4 Balanced for migration
    Public cloud: [0.2, 0.2]
    Hybrid cloud: [0.55, 0.6]
    Private cloud: [0.9, 0.9]
```

## Describe cloud service types

### Objective coverage

- **Describe infrastructure as a service (IaaS)** — IaaS rents the building blocks — virtual machines, disks, virtual networks, load balancers — and leaves the operating system and everything above it to you. It is the closest cloud model to a traditional datacenter and the fastest way to lift and shift an existing server without rewriting it. You keep full control of the guest operating system, which also means you own its patching, hardening and licensing. Azure examples include Azure Virtual Machines, Virtual Machine Scale Sets, managed disks and Azure Bastion; start with [Module 5: Azure compute fundamentals](../01-beginner/05-azure-compute-fundamentals.md) and continue with [virtual machines in depth](../02-intermediate/01-virtual-machines-in-depth.md).
- **Describe platform as a service (PaaS)** — PaaS provides a managed environment for your code: Microsoft runs the servers, operating system, runtime and middleware, and you bring the application, its configuration and its data. That removes patching and capacity planning from your team and shortens the path from commit to production. The trade-off is less control — you cannot install arbitrary kernel-level software, and you follow the platform's supported runtimes. Azure examples include Azure App Service, Azure SQL Database, Azure Functions and Azure Cosmos DB; [App Service and web hosting](../02-intermediate/02-app-service-and-web-hosting.md) shows the workflow.
- **Describe software as a service (SaaS)** — SaaS is finished software delivered over the internet on a subscription, usually per user per month, where Microsoft operates the entire stack. You consume the application and remain responsible only for your data, the identities that access it and the devices used to reach it. Azure-adjacent examples include Microsoft 365, Microsoft Teams and Dynamics 365, which sign in through Microsoft Entra ID and appear in the same tenant as your Azure resources. Because there is nothing to install or patch, SaaS answers in the exam usually mention productivity or business applications rather than compute. [Module 1: Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) compares all three models side by side.
- **Identify appropriate use cases for each cloud service type (IaaS, PaaS, and SaaS)** — Pick **IaaS** for lift-and-shift migrations, legacy applications that need a specific operating system, custom or third-party software you must install yourself, and temporary test environments. Pick **PaaS** when building new web applications, APIs or mobile back ends and you want the team writing features instead of patching servers, or when you prefer a managed database such as Azure SQL Database. Pick **SaaS** when a standard business capability — email, collaboration, customer relationship management — meets your needs and customization is not worth the cost. A frequent exam trap gives a scenario where a company "wants to avoid managing the operating system but still deploy code": that is PaaS, not IaaS or SaaS.

```mermaid
flowchart TD
    Q1{"Do you need full control of the operating system?"}
    Q1 -->|Yes| IaaS["IaaS<br/>lift and shift, custom software, legacy apps"]
    Q1 -->|No| Q2{"Do you want to deploy code without managing servers?"}
    Q2 -->|Yes| PaaS["PaaS<br/>web apps, APIs, managed databases"]
    Q2 -->|No| SaaS["SaaS<br/>email, collaboration, business applications"]
```

```mermaid
flowchart LR
    A["IaaS<br/>you manage the most"] --> B["PaaS<br/>you manage code and data"]
    B --> C["SaaS<br/>you manage data, identities and devices"]
    C --> D["Microsoft manages progressively more of the stack"]
```

```mermaid
stateDiagram-v2
    state "Scaled to zero" as Zero
    [*] --> Idle
    Idle --> Invoked: HTTP request or event
    Invoked --> Running: platform starts an instance
    Running --> Idle: work completes
    Idle --> Zero: no traffic
    Zero --> Running: next event causes a cold start
```

## Hands-on lab: see all three service types in one subscription

Use a free or pay-as-you-go subscription. Replace `az900lab` with something unique, and use `you@example.com` for tags.

1. **Create a resource group** and tag it so later cost reports make sense.

```bash
az group create --name rg-az900-lab --location eastus --tags Environment=Lab Owner=you@example.com
```

2. **IaaS** — deploy a small Linux virtual machine and note that you choose the operating system image, which is your responsibility under the shared responsibility model.

```bash
az vm create --resource-group rg-az900-lab --name vm-az900-lab \
  --image Ubuntu2204 --size Standard_B1s --admin-username azureuser --generate-ssh-keys
```

3. **PaaS** — create an App Service plan and a web app. You never touch an operating system here; the platform patches it.

```bash
az appservice plan create --name plan-az900-lab --resource-group rg-az900-lab --sku B1 --is-linux
az webapp create --name app-az900lab-<unique> --resource-group rg-az900-lab \
  --plan plan-az900-lab --runtime "PYTHON:3.12"
```

4. **SaaS** — open the Microsoft 365 admin center or the Microsoft Entra admin center and list the per-user services your tenant already includes. Note that these consume no Azure compute you manage.
5. **Observe the consumption model** — deallocate the virtual machine and watch that it stops accruing compute charges, then release it.

```bash
az vm deallocate --resource-group rg-az900-lab --name vm-az900-lab
az vm show --resource-group rg-az900-lab --name vm-az900-lab --show-details \
  --query "{state:powerState, size:hardwareProfile.vmSize}" --output table
```

6. **Compare pricing models** — open the Azure pricing calculator, add a virtual machine in a region of your choice, and switch the commitment option between pay-as-you-go and a multi-year reservation to see the difference. Change the region to see price variation. Consult current rates on the official pricing pages rather than recorded numbers.
7. **Cleanup** — delete the whole resource group, which removes the virtual machine, its disks, NIC and the App Service plan in one operation.

```bash
az group delete --name rg-az900-lab --yes --no-wait
```

**Expected outcome:** you have seen one workload you operate (IaaS), one where Microsoft operates the platform (PaaS), one delivered entirely as a service (SaaS), and you have watched cost change as resources stopped and as commitment options changed.

## Exam tips

- Read the verb "describe" versus "identify": "describe" asks for characteristics, where "identify" asks you to match a scenario to the correct option, and the second form is where most marks are lost.
- Expect compare-and-contrast stems such as "which model provides the least management overhead" — rank overhead as IaaS then PaaS then SaaS, and control as the reverse order.
- Remember that data, accounts and devices are always the customer's responsibility in every service type; any answer that gives Microsoft responsibility for customer data is wrong.
- When a scenario mentions interruptible batch work and cost reduction, think Spot pricing; when it mentions steady workloads over years, think reservations.
- Do not accept fixed numbers for the passing score, question count or duration from memory. The passing score is 700 out of 1000; check the official exam page for current logistics.
- Cold starts and limited runtime control are the standard "downside of serverless" distractor pair; the benefit side is pay-per-execution and automatic scaling to zero.

## Best practices

| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Tag resources at creation time | Cost reports and ownership become meaningful only if tags exist from day one | Apply `Environment`, `Owner` and `CostCenter` tags on the resource group and inherit them onto resources |
| Choose the highest abstraction that fits | PaaS and serverless remove patching and capacity work that IaaS leaves with you | Default new web and API workloads to App Service or Azure Functions and reserve virtual machines for legacy or specialized software |
| Design for failure, not for uptime promises | Availability zones and region pairs are what turn an SLA into a realized outcome | Spread production tiers across zones and pair regions for critical workloads |
| Budget before you consume | Consumption-based pricing rewards people who measure it | Set a budget and alerts in Cost Management for every subscription and lab resource group |
| Automate governance instead of reviewing it | Policy and locks prevent mistakes rather than document them | Assign Azure Policy at subscription or management group scope and lock destructive resources |
| Keep a matching cleanup step in every lab | Unmanaged lab resources are the most common surprise cost | Delete resource groups when a lab finishes and prefer `--no-wait` deletes in automation |

## Common pitfalls

| Symptom or wrong answer | Likely cause | Correct understanding |
| --- | --- | --- |
| "Microsoft secures my data in SaaS, so I am not responsible" | Over-extending the provider side of the shared responsibility model | Data, identities and devices are always yours to protect, in every service type |
| Treating a hosted virtual machine as a private cloud | Confusing dedicated hosting with a private cloud model | A private cloud is dedicated to one organization and can be on-premises or hosted; a single isolated virtual machine is not a cloud model |
| Answering PaaS for "install our own database server with custom kernel settings" | Picking abstraction over control | That scenario needs IaaS, because PaaS restricts operating-system-level changes |
| Believing the cloud is always cheaper | Assuming consumption automatically means savings | Cost depends on usage patterns and commitment choices; idle or oversized resources spend money without delivering value |
| Confusing scalability with high availability | Both describe resilience but answer different questions | Scalability handles changing demand, high availability keeps the service reachable during failures |
| Choosing vertical scaling for an unpredictable web front end | Forgetting that vertical scaling has a size ceiling and often needs a restart | Horizontal scaling with autoscale and a load balancer fits variable demand better |

## Knowledge check

1. **Q:** A team wants to move a legacy application to Azure with minimal changes, keeping full control of the operating system. Which service type fits?  **A:** IaaS, typically an Azure virtual machine, because lift-and-shift with operating-system control is the defining IaaS use case.
2. **Q:** Who is responsible for patching the operating system of an Azure App Service web app?  **A:** Microsoft, because App Service is PaaS and the platform manages the operating system, runtime and middleware while you manage your code and data.
3. **Q:** A company must keep customer records on-premises by law but wants to burst reporting workloads to Azure. Which cloud model is this?  **A:** Hybrid cloud, which connects on-premises infrastructure to Azure for workloads that can move while keeping regulated data local.
4. **Q:** Which pricing approach suits a batch job that can be interrupted and restarted?  **A:** Spot pricing, which uses spare Azure capacity at a large discount in exchange for the possibility of eviction.
5. **Q:** What is the main operational difference between serverless and a PaaS web app?  **A:** Serverless scales to zero when idle and charges per execution, while a PaaS app keeps at least the plan capacity you provisioned running and billed.

## Further reading

- [Exam AZ-900: Microsoft Azure Fundamentals](https://learn.microsoft.com/credentials/certifications/exams/az-900/)
- [Shared responsibility in the cloud](https://learn.microsoft.com/azure/security/fundamentals/shared-responsibility)
- [Describe cloud concepts](https://learn.microsoft.com/training/paths/microsoft-azure-fundamentals-describe-cloud-concepts/)
- [Azure Functions overview](https://learn.microsoft.com/azure/azure-functions/functions-overview)
- [Azure Well-Architected Framework](https://learn.microsoft.com/azure/architecture/framework/)
- [Azure pricing](https://azure.microsoft.com/pricing/)

## Next steps

- [Next: Describe Azure architecture and services](./02-azure-architecture-and-services.md)
