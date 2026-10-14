# Cloud Computing Fundamentals

> A jargon-free foundation for understanding what cloud computing is, what it is not, and why almost every organization now runs part of its workload in the cloud.

Cloud computing is the on-demand delivery of computing resources, such as servers, storage, databases, networking and software, over the internet with pay-as-you-go pricing. Instead of buying and maintaining physical hardware in your own building, you rent capacity from a provider such as Microsoft Azure and pay only for what you use. This module builds the vocabulary that every later module depends on, from regions and resource groups to service level agreements and identity.

## Learning objectives
- Define cloud computing and explain the five essential characteristics described by NIST, the U.S. National Institute of Standards and Technology.
- Distinguish Infrastructure as a Service (IaaS), Platform as a Service (PaaS) and Software as a Service (SaaS) and place the responsibility boundary between you and Microsoft.
- Compare public, private, hybrid and multi-cloud deployment models.
- Explain capital expenditure versus operational expenditure and how consumption-based pricing changes spending behaviour.
- Describe vertical and horizontal scaling, plus elasticity, agility, availability and fault tolerance.
- Recognise common myths about the cloud and the real trade-offs involved in adopting it.

## Prerequisites
- Comfort using a web browser and managing files on your own computer.
- No prior cloud, Azure, networking or programming experience is required.
- This is the first module in the beginner track, so there are no earlier modules to review.

## What cloud computing actually is
A cloud provider owns and operates large data centres filled with physical servers, storage arrays and network equipment. Those data centres are connected to the internet, and the provider exposes them through self-service portals, command-line tools and application programming interfaces (APIs). You request the capacity you need, it appears within minutes, and your bill reflects the time and quantity you consumed.

The essential shift is ownership. In a traditional data centre you buy hardware, wait weeks for delivery, install it, power it and replace it when it fails. In the cloud the provider carries that burden and you consume the result. The table below contrasts the two models at a high level; the sections that follow explain each row in detail.

| Concern | Traditional data centre | Cloud consumption |
| --- | --- | --- |
| Capacity planning | Buy for peak, sit idle off-peak | Request what you need, when you need it |
| Lead time | Weeks to months | Seconds to minutes |
| Spending type | Capital expenditure up front | Operational expenditure per use |
| Failure handling | You repair hardware | Provider repairs hardware |
| Global reach | Build or lease new sites | Deploy to another region |

## The five essential characteristics
NIST defines cloud computing through five characteristics. Understanding them removes most of the confusion beginners feel when a vendor uses the word "cloud" loosely.

- **On-demand self-service.** You provision capacity yourself through a portal or API, without filing a ticket or waiting for an administrator.
- **Broad network access.** Resources are reachable over standard networks from laptops, phones and servers.
- **Resource pooling.** The provider serves many customers from shared physical infrastructure, assigning and reassigning capacity dynamically.
- **Rapid elasticity.** Capacity can grow and shrink quickly, sometimes automatically, to match demand.
- **Measured service.** Usage is metered, so you can see exactly what you consumed and pay for it.

```mermaid
mindmap
  root((Cloud computing))
    On-demand self-service
      Portal and API
    Broad network access
      Any device
    Resource pooling
      Multi-tenant hardware
    Rapid elasticity
      Scale out and in
    Measured service
      Meters and usage reports
```

## Service models: IaaS, PaaS and SaaS
Cloud services are grouped into three models that differ mainly in how much of the technology stack you manage and how much Microsoft manages.

- **Infrastructure as a Service (IaaS)** gives you virtual machines, disks and networks. You install and patch the operating system, runtime and application.
- **Platform as a Service (PaaS)** gives you a managed environment for code and data. Microsoft patches the operating system and runtime; you ship the application.
- **Software as a Service (SaaS)** gives you a finished product such as webmail or a customer relationship management system. You manage configuration, users and data.

```mermaid
flowchart LR
    subgraph iaas["IaaS: you manage most layers"]
        direction TB
        I1["Application - you"]
        I2["Data - you"]
        I3["Operating system and runtime - you"]
        I4["Physical hosts - Microsoft"]
    end
    subgraph paas["PaaS: you manage code and data"]
        direction TB
        P1["Application - you"]
        P2["Data - you"]
        P3["Operating system and runtime - Microsoft"]
        P4["Physical hosts - Microsoft"]
    end
    subgraph saas["SaaS: you manage configuration"]
        direction TB
        S1["Application - Microsoft"]
        S2["Data - you"]
        S3["Operating system and runtime - Microsoft"]
        S4["Physical hosts - Microsoft"]
    end
```

A useful rule of thumb: move toward SaaS to reduce operational work, and toward IaaS to gain control. Most real solutions mix all three, for example a SaaS email service, a PaaS web application and one IaaS virtual machine that runs a legacy component.

```mermaid
flowchart TD
    START["I need a capability"] --> Q1{"Does a finished product already exist?"}
    Q1 -->|yes| SAAS["Use SaaS"]
    Q1 -->|no| Q2{"Can the code run on a managed platform?"}
    Q2 -->|yes| PAAS["Use PaaS"]
    Q2 -->|no| Q3{"Do I need operating system control?"}
    Q3 -->|yes| IAAS["Use IaaS"]
    Q3 -->|not sure| PAAS
```

## Deployment models
Deployment models describe where your workloads run and who shares the underlying infrastructure.

- **Public cloud** is infrastructure owned by a provider and shared, in secure isolation, by many customers. Azure itself is the prime example.
- **Private cloud** is cloud technology dedicated to a single organization, often run in its own data centre or by a hosting partner.
- **Hybrid cloud** connects public cloud services to on-premises systems so data and applications can flow between them.
- **Multi-cloud** uses services from two or more providers, for example Azure for workloads and another provider for a specific best-of-breed service.

```mermaid
flowchart LR
    subgraph onprem["On-premises network"]
        LEG["Legacy application"]
        GW["VPN or ExpressRoute gateway"]
    end
    subgraph azure["Azure public cloud"]
        APP["App Service"]
        DB["Azure SQL"]
        ST["Storage account"]
    end
    LEG --- GW
    GW --- APP
    APP --> DB
    APP --> ST
    EXT["Other cloud provider"] -.->|multi-cloud| APP
```

```mermaid
sequenceDiagram
    participant U as User
    participant P as Azure portal
    participant C as Azure control plane
    participant H as Physical host
    U->>P: Request a virtual machine
    P->>C: Submit deployment request
    C->>H: Allocate capacity in the chosen region
    H-->>C: Capacity ready
    C-->>P: Resource created
    P-->>U: Virtual machine available in minutes
    Note over U,H: On-demand self-service in practice
```

## The economics: CapEx, OpEx and consumption-based pricing
Capital expenditure (CapEx) is money spent up front on assets you own, such as servers and buildings. Operational expenditure (OpEx) is ongoing spending on services you consume, such as a monthly cloud bill. Cloud computing converts most infrastructure CapEx into OpEx, which changes behaviour: teams no longer need large approvals to experiment, but they must watch ongoing spending because unused resources keep generating charges.

Consumption-based pricing, sometimes called pay-as-you-go, means you pay per unit of use such as per second of virtual machine runtime, per gigabyte stored per month, or per million function executions. Reserved capacity and committed-use discounts reduce the rate in exchange for a promise to consume for one or three years, which is discussed in [Module 5](./05-azure-compute-fundamentals.md) and [Module 9](./09-cost-management-and-slas.md).

```mermaid
pie title Illustrative: where on-premises budget goes
    "Hardware refresh" : 35
    "Facilities and power" : 25
    "Licences and support" : 25
    "Staff to run it" : 15
```

```mermaid
quadrantChart
    title Spending profile of two approaches
    x-axis Low flexibility --> High flexibility
    y-axis Low up-front cost --> High up-front cost
    quadrant-1 Flexible and expensive upfront
    quadrant-2 Inflexible and expensive upfront
    quadrant-3 Inflexible and cheap upfront
    quadrant-4 Flexible and cheap upfront
    OnPremises: [0.2, 0.9]
    ReservedCapacity: [0.35, 0.55]
    PayAsYouGo: [0.85, 0.15]
```

## Scaling, elasticity and reliability
Scaling and reliability words appear constantly in Azure documentation, so learn them precisely.

- **Vertical scaling**, also called scaling up, means moving to a larger resource, for example a virtual machine with more memory.
- **Horizontal scaling**, also called scaling out, means adding more identical resources behind a load balancer.
- **Elasticity** is the ability to scale out and back in automatically as demand rises and falls.
- **Agility** is how quickly your team can deliver a change, and the cloud shortens that feedback loop.
- **Availability** is the proportion of time a service is usable, often expressed as a percentage in a service level agreement.
- **Fault tolerance** is the ability to keep working when a component fails, typically by duplicating components across fault domains.

```mermaid
stateDiagram-v2
    [*] --> Steady
    Steady --> ScalingOut : Demand rises
    ScalingOut --> Steady : Capacity matches demand
    Steady --> ScalingIn : Demand falls
    ScalingIn --> Steady : Idle capacity removed
    Steady --> Degraded : Component failure
    Degraded --> Steady : Redundant component takes over
```

## What the cloud is not
Cloud computing is not simply "someone else's computer". That phrase hides the properties that matter, and it leads beginners to wrong decisions.

- It is not a single machine. A cloud service is a distributed system spread across many hosts, and the provider can move your workload without your involvement.
- It is not free of responsibility. You still own data classification, access control, application quality and, in most models, patching above the layer Microsoft manages.
- It is not automatically highly available. Availability depends on how you design your solution, for example whether you spread resources across availability zones.
- It is not automatically secure. The provider secures the platform; you secure your configuration, identities, data and code, as explained in [Module 8](./08-azure-identity-and-security-fundamentals.md).
- It is not necessarily cheaper. Lifting a poorly optimised workload unchanged onto a cloud can cost more than the data centre it left.
- It is not infinite in practice. Quotas, regional capacity limits and service availability in a region all constrain what you can deploy.

## Benefits and trade-offs
| Benefit | Trade-off to manage |
| --- | --- |
| Fast provisioning in minutes instead of weeks | Spending can grow quietly without budgets and alerts |
| Global reach in many regions | Data residency and compliance obligations must be honoured |
| Elastic capacity that follows demand | Applications must be designed to scale and fail over |
| Reduced hardware maintenance burden | You depend on provider uptime and service limits |
| OpEx pay-as-you-go model | Variable bills require forecasting and tagging discipline |
| Broad managed service catalogue | Skills gaps can lead to unmanaged or duplicated resources |

## Hands-on lab: map a workload to a service model
This lab uses only a browser, so you can complete it before installing any tools. The goal is to practise the mental model, not to deploy anything.

1. Write down three capabilities your organization uses today: email, an internal web application used by staff, and a nightly file transfer job between two systems.
2. For each capability, decide which service model fits. Email is typically SaaS, the internal web application is typically PaaS, and the overnight batch transfer is typically IaaS or a PaaS job scheduler.
3. For the capability you classified as IaaS, list the layers from the diagram above that you would still own: operating system, runtime, application and data.
4. For the same capability, write one sentence describing who patches the operating system in your chosen model.
5. Identify one capability where a hybrid model is required because data must stay on-premises, and note why.
6. Record your answers in a plain text file in your own workspace. Do not commit customer data to a public repository.

Expected outcome: you can justify a service model choice in one sentence for each capability, naming the layer boundary. There is no cost for this lab and nothing to clean up because no Azure resources are created.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Choose the highest-level service that meets the need | Less of the stack to patch and operate | Prefer SaaS or PaaS before considering IaaS |
| Tag resources with owner and purpose | Enables cost allocation and accountability | Agree a tag standard early, for example `owner` and `costCenter` |
| Design for failure from the start | Cloud infrastructure fails in small, routine ways | Assume one component will fail and duplicate across fault domains |
| Keep an eye on consumption | Pay-as-you-go costs follow use, including forgotten resources | Set a budget and alerts before deploying, see [Module 9](./09-cost-management-and-slas.md) |
| Treat identity as the primary security boundary | Misconfiguration and stolen credentials cause most incidents | Use Microsoft Entra ID, multifactor authentication and least privilege |
| Document the responsibility split | Ambiguity creates unpatched systems | Write down who owns each layer for every service |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Bill much higher than expected | Resources left running after testing | Delete unused resources, enable budgets and alerts |
| Application slow under load despite bigger virtual machine | Vertical scaling hit its ceiling | Move to horizontal scaling behind a load balancer |
| Data stored in a region that violates policy | Region chosen for convenience | Review data residency requirements and redeploy to an approved region |
| Workload unavailable during a zone outage | All instances placed in one availability zone | Spread instances across zones, see [Module 2](./02-azure-global-infrastructure.md) |
| Unclear who patches the operating system | Responsibility boundary never written down | Confirm the model on the service documentation page and record it |
| Unexpected surprise at renewal | Commitment purchased without measuring usage | Track usage before buying reserved capacity or savings plans |

## Knowledge check
1. **Q:** What are the five NIST characteristics of cloud computing? **A:** On-demand self-service, broad network access, resource pooling, rapid elasticity and measured service.
2. **Q:** In which service model does Microsoft manage the operating system and runtime while you manage only application and data? **A:** Platform as a Service.
3. **Q:** What is the difference between vertical and horizontal scaling? **A:** Vertical scaling means moving to a larger resource; horizontal scaling means adding more instances of the same size.
4. **Q:** Why is "the cloud is just someone else's computer" misleading? **A:** A cloud service is a distributed, metered, elastic platform, and you remain responsible for configuration, data, identity and application quality.
5. **Q:** How does consumption-based pricing change financial behaviour? **A:** It converts large up-front capital purchases into ongoing operational costs, which rewards deleting unused resources but requires budget discipline.

## Further reading
- [Describe cloud computing (Microsoft Learn)](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/)
- [What is cloud computing?](https://azure.microsoft.com/en-us/resources/cloud-computing-dictionary/what-is-cloud-computing/)
- [Cloud Adoption Framework overview](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/overview)
- [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/)
- [Shared responsibility in the cloud](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)

## Next steps
- [Next: Azure Global Infrastructure](./02-azure-global-infrastructure.md)
