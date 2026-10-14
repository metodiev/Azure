# Azure Cloud Guide

A structured, diagram-rich curriculum that takes you from **no cloud experience** to **enterprise Azure architect**. Every module is self-contained Markdown, and every module is built around Mermaid diagrams that render directly on GitHub — architecture maps, sequence flows, decision trees, state machines and timelines.

> [!TIP]
> Read the modules in order the first time. Each one links to the next, so you can follow the whole track as a course or jump straight to the level you need.

## The learning path

```mermaid
flowchart TD
    START["Start here<br/>no cloud experience"] --> L1["Level 1: Beginner<br/>01-beginner/"]
    L1 --> L2["Level 2: Intermediate<br/>02-intermediate/"]
    L2 --> L3["Level 3: Advanced<br/>03-advanced/"]
    L3 --> L4["Level 4: Expert<br/>04-expert/"]
    L1 -.-> C1["AZ-900 fundamentals"]
    L2 -.-> C2["AZ-104 and AZ-204 skills"]
    L3 -.-> C3["AZ-305 design skills"]
    L4 -.-> C4["Principal architect practice"]
```

```mermaid
timeline
    title Skill progression across the four levels
    Level 1 Beginner : Cloud concepts : Core services : Cost and SLAs : First deployment
    Level 2 Intermediate : Service deep dives : Networking and storage : Operations and monitoring : Three-tier lab
    Level 3 Advanced : Infrastructure as code : Kubernetes and serverless : DevOps and security : Data and integration
    Level 4 Expert : Landing zones and governance : Multi-region design : FinOps and performance : AI and capstone
```

```mermaid
mindmap
  root(("Azure curriculum"))
    Beginner
      Cloud fundamentals
      Global infrastructure
      Compute and storage
      Networking and identity
    Intermediate
      Service depth
      Observability
      Resilience patterns
    Advanced
      Infrastructure as code
      Kubernetes and serverless
      Security architecture
      Data platforms
    Expert
      Landing zones
      FinOps and performance
      Reliability engineering
      AI architecture
```

## Who this is for

| If you are... | Start at | You will end up able to |
| --- | --- | --- |
| New to cloud entirely | [Level 1](./01-beginner/01-cloud-computing-fundamentals.md) | Explain Azure concepts, deploy your first workload, understand cost and SLAs |
| An admin or developer with basic Azure experience | [Level 2](./02-intermediate/01-virtual-machines-in-depth.md) | Operate production services: networking, storage, databases, monitoring, backup |
| An engineer designing production systems | [Level 3](./03-advanced/01-infrastructure-as-code-on-azure.md) | Automate everything, secure and integrate workloads, run Kubernetes and event-driven designs |
| A principal architect or platform lead | [Level 4](./04-expert/01-enterprise-landing-zones-and-governance-at-scale.md) | Design enterprise landing zones, multi-region topologies, FinOps and AI platforms |

## Level 1 — Beginner

Foundations. No prior cloud knowledge assumed, and every term is defined when it is first used.

| # | Module | What you will learn |
| --- | --- | --- |
| 1 | [Cloud computing fundamentals](./01-beginner/01-cloud-computing-fundamentals.md) | Cloud models, IaaS/PaaS/SaaS, CapEx vs OpEx, elasticity and the shared responsibility model |
| 2 | [Azure global infrastructure](./01-beginner/02-azure-global-infrastructure.md) | Regions, availability zones, region pairs, sovereignty and how to choose a region |
| 3 | [Resource hierarchy and governance](./01-beginner/03-azure-resource-hierarchy-and-governance.md) | Tenants, management groups, subscriptions, resource groups, RBAC and policy scope |
| 4 | [Portal, CLI, PowerShell and Cloud Shell](./01-beginner/04-azure-portal-cli-powershell-cloud-shell.md) | The main control planes, deployment scopes, resource providers and the first Bicep file |
| 5 | [Compute fundamentals](./01-beginner/05-azure-compute-fundamentals.md) | VMs, App Service, containers, Functions, AKS and how to choose between them |
| 6 | [Storage fundamentals](./01-beginner/06-azure-storage-fundamentals.md) | Blobs, files, queues, tables, disks, redundancy options, access tiers and lifecycle |
| 7 | [Networking fundamentals](./01-beginner/07-azure-networking-fundamentals.md) | VNets, subnets, NSGs, IP addressing, DNS and the load balancing family |
| 8 | [Identity and security fundamentals](./01-beginner/08-azure-identity-and-security-fundamentals.md) | Microsoft Entra ID, MFA, Conditional Access, managed identities and Zero Trust |
| 9 | [Cost management and SLAs](./01-beginner/09-cost-management-and-slas.md) | Pricing models, budgets, Advisor, SLA mathematics and composite SLAs |
| 10 | [Hands-on: your first deployment](./01-beginner/10-hands-on-first-azure-deployment.md) | Deploy a web app, storage and monitoring end to end, then tear it all down |

## Level 2 — Intermediate

Operating the platform. Configuration depth, trade-offs and day-two operations.

| # | Module | What you will learn |
| --- | --- | --- |
| 1 | [Virtual machines in depth](./02-intermediate/01-virtual-machines-in-depth.md) | VM families, disk options, availability constructs, scale sets, patching and Bastion |
| 2 | [App Service and web hosting](./02-intermediate/02-app-service-and-web-hosting.md) | Plans, deployment slots, swap mechanics, autoscale, TLS and VNet integration |
| 3 | [Containers and Container Apps](./02-intermediate/03-containers-and-container-apps.md) | ACR, Container Instances, Container Apps, revisions, KEDA scaling and image hygiene |
| 4 | [Azure networking in depth](./02-intermediate/04-azure-networking-in-depth.md) | Peering, UDRs, private endpoints, Private Link, DNS designs and load balancer choices |
| 5 | [Azure storage in depth](./02-intermediate/05-azure-storage-in-depth.md) | Access tiers, immutability, security, SAS types, file shares, encryption and data movement |
| 6 | [Databases and data services](./02-intermediate/06-azure-databases-and-data-services.md) | Azure SQL, Managed Instance, PostgreSQL, MySQL, Cosmos DB, Redis and Fabric |
| 7 | [Identity, RBAC and governance](./02-intermediate/07-identity-rbac-and-governance.md) | RBAC mechanics, PIM, managed identity federation, Azure Policy and locks |
| 8 | [Monitoring, observability and backup](./02-intermediate/08-monitoring-observability-and-backup.md) | Azure Monitor, KQL, Application Insights, alerts, Azure Backup and Site Recovery |
| 9 | [Resilience and reliability patterns](./02-intermediate/09-resilience-scalability-and-reliability-patterns.md) | RTO/RPO, redundancy patterns, caching, retry, circuit breaker and deployment stamps |
| 10 | [Hands-on: three-tier web application](./02-intermediate/10-hands-on-three-tier-web-application.md) | Build a segmented, private, monitored three-tier application and tear it down |

## Level 3 — Advanced

Designing and automating production systems at scale.

| # | Module | What you will learn |
| --- | --- | --- |
| 1 | [Infrastructure as code on Azure](./03-advanced/01-infrastructure-as-code-on-azure.md) | Bicep, Terraform, AZD, state management, drift, GitOps and policy as code |
| 2 | [Enterprise networking and hybrid connectivity](./03-advanced/02-enterprise-networking-and-hybrid-connectivity.md) | Hub-and-spoke vs Virtual WAN, Azure Firewall, ExpressRoute, VPN and DNS at scale |
| 3 | [Kubernetes on Azure (AKS)](./03-advanced/03-kubernetes-on-azure-aks.md) | Cluster architecture, CNI options, ingress, workload identity, autoscaling and upgrades |
| 4 | [Serverless and event-driven architecture](./03-advanced/04-serverless-and-event-driven-architecture.md) | Functions, Logic Apps, Event Grid, Event Hubs, Service Bus and eventing patterns |
| 5 | [DevOps and CI/CD at scale](./03-advanced/05-devops-and-cicd-at-scale.md) | Delivery pipelines, progressive exposure, feature flags and supply chain security |
| 6 | [Advanced security architecture](./03-advanced/06-advanced-security-architecture.md) | Zero Trust design, Defender for Cloud, Microsoft Sentinel, encryption and threat modelling |
| 7 | [Data platform and analytics](./03-advanced/07-data-platform-and-analytics.md) | Lakehouse and medallion architectures, Fabric, Synapse, Databricks and streaming |
| 8 | [API management and integration](./03-advanced/08-api-management-and-integration.md) | APIM policies, API lifecycle, orchestration vs choreography and B2B integration |
| 9 | [Reliability engineering and disaster recovery](./03-advanced/09-reliability-engineering-and-disaster-recovery.md) | SLOs and error budgets, DR strategies, failover orchestration and chaos engineering |
| 10 | [Hands-on: platform and pipeline](./03-advanced/10-hands-on-platform-and-pipeline.md) | Build a governed platform: hub network, AKS, GitOps, APIM, Defender and teardown |

## Level 4 — Expert

Enterprise-wide design, economics, security, reliability and intelligence.

| # | Module | What you will learn |
| --- | --- | --- |
| 1 | [Enterprise landing zones and governance at scale](./04-expert/01-enterprise-landing-zones-and-governance-at-scale.md) | Azure Landing Zones, subscription vending, policy as code and operating models |
| 2 | [Architecture design methodology and Well-Architected](./04-expert/02-architecture-design-methodology-and-well-architected.md) | The WAF pillars, ADRs, trade-off analysis and architecture review practice |
| 3 | [Multi-region and global scale architecture](./04-expert/03-multi-region-and-global-scale-architecture.md) | Geodes, global routing, data consistency trade-offs and conflict resolution |
| 4 | [AI and ML solution architecture](./04-expert/04-ai-and-ml-solution-architecture.md) | RAG reference architecture, agentic patterns, AI landing zones and evaluation |
| 5 | [Cost optimization and FinOps](./04-expert/05-cost-optimization-and-finops.md) | Allocation, commitments, unit economics, anomaly detection and governance |
| 6 | [Performance and scale engineering](./04-expert/06-performance-and-scale-engineering.md) | Workload modelling, load testing, caching layers, throttling and quota planning |
| 7 | [Advanced security, Zero Trust and compliance](./04-expert/07-advanced-security-zero-trust-and-compliance.md) | Zero Trust maturity, key management, SOC maturity and regulatory mapping |
| 8 | [Migration and modernization at scale](./04-expert/08-migration-and-modernization-at-scale.md) | Assessment, the seven Rs, migration factories, waves and cutover runbooks |
| 9 | [Operational excellence and SRE at scale](./04-expert/09-operational-excellence-and-sre-at-scale.md) | Observability cost control, SLO programmes, incident management and game days |
| 10 | [Capstone: enterprise reference architecture](./04-expert/10-capstone-enterprise-reference-architecture.md) | Design a regulated multi-region platform end to end and defend it in a review |

## Exam preparation

The tracks align with Microsoft certification objectives. Use them as study material, not as a substitute for the official skills outline. For AZ-900 specifically, the [AZ-900 preparation pack](./AZ-900/README.md) maps every official objective bullet to the exact file that teaches it.

| Certification | Level | Modules to study |
| --- | --- | --- |
| AZ-900 Azure Fundamentals | Beginner | [Dedicated AZ-900 prep pack](./AZ-900/README.md): three domain study guides, an objective coverage map and a 60-question practice exam |
| AZ-104 Azure Administrator | Beginner to Intermediate | 02-intermediate modules 1 to 9, plus 01-beginner 3 and 7 |
| AZ-204 Azure Developer | Intermediate | 02-intermediate modules 2, 3, 6, 8 plus 03-advanced 4 and 8 |
| AZ-305 Solutions Architect | Advanced | All of 03-advanced, plus 04-expert 1, 2 and 3 |
| AZ-500 Azure Security Engineer | Advanced | 03-advanced 6, plus 04-expert 7 |
| AI-102 Azure AI Engineer | Advanced to Expert | 04-expert 4, plus 03-advanced 7 |

## What every module contains

```mermaid
flowchart LR
    M["Module"] --> O["Learning objectives<br/>and prerequisites"]
    M --> C["Concept sections<br/>with 5 to 12 diagrams"]
    M --> L["Hands-on lab<br/>Azure CLI and Portal steps"]
    M --> T["Best practices and<br/>common pitfalls tables"]
    M --> K["Knowledge check<br/>5 questions with answers"]
    M --> F["Further reading<br/>Microsoft Learn links"]
    M --> N["Next steps<br/>link to the next module"]
```

## Repository layout

```text
Azure/
├── README.md                  (this file - curriculum index)
├── 01-beginner/               10 modules
├── 02-intermediate/           10 modules
├── 03-advanced/               10 modules
├── 04-expert/                 10 modules
└── AZ-900/                    exam preparation pack
    ├── README.md              study plans, exam logistics, readiness checklist
    ├── 01-cloud-concepts.md                     domain 1, 25-30%
    ├── 02-azure-architecture-and-services.md    domain 2, 35-40%
    ├── 03-management-and-governance.md          domain 3, 30-35%
    ├── 04-objective-coverage-map.md             every exam objective mapped to a source
    └── 05-practice-exam.md                      60 questions with answers and explanations
```

## Diagram conventions

All diagrams use Mermaid so they render natively in GitHub, in VS Code preview, and in most Markdown tools.

| Diagram type | Used for |
| --- | --- |
| `flowchart` / `graph` | Architecture, resource hierarchy, decision trees, processes |
| `sequenceDiagram` | Request flows, authentication, deployment and failover steps |
| `stateDiagram-v2` | Resource lifecycle and deployment slot states |
| `erDiagram` | Data models and partition key relationships |
| `quadrantChart` | Trade-off analysis such as cost vs complexity |
| `gantt` | Migration waves, project plans and review cadences |
| `timeline` / `journey` | Learning and maturity progression |
| `mindmap` / `pie` | Topic maps and effort or cost splits |
| `gitGraph` | Branching and release strategies |

## Conventions used in the modules

- All examples use placeholders such as `<subscription-id>`, `contoso` and `10.0.0.0/16`. Never paste real credentials into a repository.
- Cost figures are qualitative on purpose. Always confirm current prices on the [Azure pricing page](https://azure.microsoft.com/pricing/).
- Azure CLI examples target Azure CLI 2.60 or later.
- Service names follow current branding, primarily **Microsoft Entra ID** rather than the former Azure AD name.
- Every hands-on lab includes a teardown step. Clean up resource groups when you finish to avoid unexpected charges.

## Further reading

- [Azure documentation](https://learn.microsoft.com/azure/)
- [Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/)
- [Cloud Adoption Framework](https://learn.microsoft.com/azure/cloud-adoption-framework/)
- [Azure updates](https://azure.microsoft.com/updates/)

## License

See [LICENSE](./LICENSE).
