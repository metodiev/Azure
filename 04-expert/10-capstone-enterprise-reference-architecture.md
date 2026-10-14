# Capstone: Enterprise Reference Architecture

> A complete worked design for a regulated multi-national, presented the way it would be defended to an architecture board: requirements, decisions, diagrams, trade-offs, risks and a review rubric.

Contoso Financial Services is a fictional European insurer and payments provider with 3.2 million customers, 4,100 employees, two data centres reaching end of life, and obligations under GDPR, PCI DSS, DORA and the EU AI Act. This capstone assembles every earlier module into one coherent design: landing zone and governance, design method, multi-region topology, AI solution architecture, FinOps, performance engineering, Zero Trust security, migration programme and SRE operating model.

## Learning objectives
- Convert a regulated enterprise's requirements and constraints into architecturally significant requirements with measurable targets.
- Produce a full reference architecture across tenant, identity, network, workload, data, security, observability, delivery, disaster recovery and cost domains.
- Defend design decisions with decision records, trade-off analysis and a Well-Architected scorecard.
- Plan deployment and migration with waves, prerequisites and measurable exit criteria.
- Evaluate the design against a board review rubric and manage the top risks with explicit mitigations.

## Prerequisites
- The complete expert track, particularly [Enterprise Landing Zones and Governance at Scale](./01-enterprise-landing-zones-and-governance-at-scale.md), [Multi-Region and Global Scale Architecture](./03-multi-region-and-global-scale-architecture.md) and [Advanced Security, Zero Trust and Compliance](./07-advanced-security-zero-trust-and-compliance.md).
- [Migration and Modernization at Scale](./08-migration-and-modernization-at-scale.md) and [Operational Excellence and SRE at Scale](./09-operational-excellence-and-sre-at-scale.md) for delivery and run phases.
- [Cloud Computing Fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) if any foundational concept needs revisiting.

## Business context, requirements and constraints
| Area | Requirement or constraint |
| --- | --- |
| Customers and scale | 3.2 million customers, 11,000 requests per second at peak, 60 percent of traffic from mobile |
| Legacy estate | 120 workloads across two data centres, 46 server-dependent applications, 12 vendor packages, 2 mainframe transaction systems |
| Regulatory obligations | GDPR with EU data residency, PCI DSS for card data, DORA resilience and incident reporting, EU AI Act for automated decisions |
| Non-negotiable constraints | No customer data outside the EU, no new long-lived secrets, no workload may depend on a single region |
| Timeline | Two data centres closed within 30 months, portal live in 12 months, claims automation live in 18 months |
| Budget | Steady-state run rate ceiling of 380,000 EUR per month after migration, with a transition budget for dual running |

## Architecturally significant requirements
| Attribute | Target | Verification |
| --- | --- | --- |
| Availability, tier 1 | 99.95 percent monthly on the customer portal, measured at the edge | Error budget burn reporting and monthly review |
| Availability, tier 3 | 99.5 percent for internal reporting services | Service level objective dashboard |
| Latency | 95th percentile under 250 ms for portal APIs within the EU, 99th under 900 ms | Edge metrics with synthetic checks per region |
| Throughput | 11,000 requests per second sustained for 30 minutes, 1.5x burst | Azure Load Testing at 2x current peak |
| Recovery, tier 1 | RTO 30 minutes, RPO 5 minutes | Quarterly regional failover drill with measured timings |
| Recovery, tier 3 | RTO 8 hours, RPO 1 hour | Annual restore validation |
| Residency | Customer data and prompts remain in EU regions | Policy initiative plus data map review |
| Cost | Run rate ceiling with cost per policy transaction as unit metric | FinOps review with allocation coverage above 95 percent |
| Operability | Deploy daily per team, change failure rate under 5 percent | Delivery metrics with ring-based release reporting |

## Solution decomposition into domains
```mermaid
flowchart TD
    D1["Experience<br/>portal, mobile, broker, contact centre"] --> D2["Engagement services<br/>API gateway, BFF, identity"]
    D2 --> D3["Core domains<br/>policy, claims, payments, billing"]
    D3 --> D4["Data and analytics<br/>operational stores, warehouses, AI"]
    D3 --> D5["Integration<br/>events, partner APIs, mainframe adapters"]
    D6["Platform<br/>landing zone, network, identity, delivery"] --> D2
    D6 --> D3
    D7["Governance and security<br/>policy, posture, detection, FinOps"] --> D6
```

## Reference architecture diagrams
**Tenant and management group structure**
```mermaid
flowchart TD
    ROOT["Tenant root group"] --> IR["Intermediate root<br/>baseline policy"]
    IR --> PLAT["Platform: identity, connectivity, management, security"]
    IR --> CORP["Corp landing zones<br/>internal systems"]
    IR --> ONLINE["Online landing zones<br/>portal and APIs"]
    IR --> REG["Regulated landing zones<br/>PCI and automated decisions"]
    IR --> SBX["Sandbox with capped budget"]
    IR --> DEC["Decommissioned<br/>deny all, retain records"]
```

**Identity architecture**
```mermaid
flowchart LR
    AD["On-premises Active Directory"] --> SYNC["Entra Connect Sync<br/>password hash sync"]
    SYNC --> ENTRA["Microsoft Entra ID"]
    ENTRA --> CA["Conditional Access<br/>device compliance and authentication strengths"]
    CA --> PIM["Privileged identity management<br/>just in time roles"]
    ENTRA --> B2B["Partner access via entitlement management"]
```

**Network topology with hybrid connectivity**
```mermaid
flowchart TD
    WAN["Azure Virtual WAN<br/>two EU hubs"] --> HUB1["Hub: Sweden Central<br/>secured hub, firewall, DNS"]
    WAN --> HUB2["Hub: West Europe<br/>secured hub, firewall, DNS"]
    HUB1 --> SP1["Spoke: online landing zone"]
    HUB1 --> SP2["Spoke: regulated PCI zone"]
    HUB2 --> SP3["Spoke: corp applications"]
    EXR["ExpressRoute with FastPath"] --> WAN
    BRANCH["Branch sites"] --> WAN
    HUB1 <-->|"inter-hub transit"| HUB2
```

**Workload architecture per tier**
```mermaid
flowchart LR
    USR["Customers and partners"] --> AFD["Front Door Premium<br/>WAF, caching, health probes"]
    AFD --> AKS1["AKS: portal and API tier 1<br/>zone redundant"]
    AFD --> WEB["App Service: brochure and low tier<br/>zone redundant"]
    AKS1 --> BUS["Service Bus and Event Hubs"]
    BUS --> WORK["Functions: claims automation"]
    WORK --> AI["Azure AI Foundry<br/>private endpoints"]
    AKS1 --> REDIS["Azure Managed Redis"]
```

**Data and integration architecture**
```mermaid
flowchart TD
    OLT["Operational stores<br/>Azure SQL with failover groups<br/>Cosmos DB for sessions"] --> EH["Event Hubs with geo-DR"]
    EH --> LAKE["Data lake storage with geo-zone redundancy"]
    LAKE --> FAB["Microsoft Fabric<br/>analytics and reporting"]
    LAKE --> IDX["Azure AI Search<br/>claims knowledge index"]
    IDX --> AI["Foundry Models with grounding"]
    MDM["Mainframe transaction systems"] --> ADAPTER["Integration adapters<br/>idempotent APIs"]
    ADAPTER --> OLT
    FAB --> GOV["Purview catalog and lineage"]
```

**Security architecture with control placement**
```mermaid
flowchart TD
    EDGE["Edge: Front Door WAF and DDoS protection"] --> NET["Network: private endpoints, no public data plane"]
    NET --> ID["Identity: Conditional Access, PIM, no standing privilege"]
    ID --> DATA["Data: sensitivity labels, customer-managed keys, Always Encrypted for card data"]
    DATA --> COMP["Compute: hardened images, Defender plans, confidential computing for claims"]
    COMP --> DET["Detection: Defender XDR and Sentinel"]
    DET --> GOV["Governance: policy regulatory compliance initiatives and audit evidence"]
```

**Observability architecture**
```mermaid
flowchart LR
    APPS["Application telemetry with OpenTelemetry"] --> DCR["Data collection rules<br/>filter and transform"]
    INFRA["Platform and gateway telemetry"] --> DCR
    DCR --> W1["Platform workspace"]
    DCR --> W2["Security workspace with Sentinel"]
    DCR --> W3["Per-workload workspaces"]
    W1 --> SLO["SLO and burn-rate alerting"]
    W3 --> DASH["Service dashboards"]
    W2 --> INC["Sentinel incidents"]
```

**CI/CD and infrastructure as code**
```mermaid
flowchart LR
    REPO["Repository with branch protection"] --> PIPE["Pipeline with workload identity federation"]
    PIPE --> SCAN["Secret, dependency and IaC scanning"]
    SCAN --> LAND["Landing zone and policy deployment"]
    LAND --> R0["Ring 0 canary cell"]
    R0 --> R1["Ring 1 internal tenants"]
    R1 --> R2["Ring 2 remaining EU tenants"]
    R2 --> VER["Automated verification and rollback"]
```

**Disaster recovery and multi-region topology**
```mermaid
flowchart TD
    GLB["Front Door with priority and latency routing"] --> P["Primary: Sweden Central<br/>active capacity"]
    GLB --> S["Secondary: West Europe<br/>warm active capacity"]
    P --> PDB["Primary data: Azure SQL primary<br/>Cosmos DB write region"]
    S --> SDB["Secondary data: readable secondary<br/>Cosmos DB read region"]
    PDB -->|"asynchronous replication"| SDB
    P --> PHUB["Primary hub and firewall"]
    S --> SHUB["Secondary hub and firewall"]
    PHUB <-->|"inter-hub transit"| SHUB
```

**Cost allocation model**
```mermaid
flowchart LR
    TAG["Mandatory tags<br/>cost centre, app, environment"] --> ALLOC["Allocation model in Fabric"]
    SHARED["Shared platform cost"] --> ALLOC
    ALLOC --> FIN["Chargeback to business unit"]
    ALLOC --> UNIT["Cost per policy transaction"]
    UNIT --> DEC["Architecture and pricing decisions"]
```

```mermaid
sequenceDiagram
    participant ONC as On-call engineer
    participant IC as Incident commander
    participant FD as Front Door
    participant DB as Data layer
    participant BUS as Comms
    ONC->>IC: Declare Sev1 for primary region degradation
    IC->>FD: Approve traffic shift to secondary region
    FD-->>ONC: Traffic served from West Europe
    IC->>DB: Approve database failover to secondary
    DB-->>ONC: Failover complete with measured data loss
    IC->>BUS: Publish customer status update
    ONC->>IC: Confirm recovery and stand down
```

## Key decision records
**ADR-001: Active-active portal with single-writer data placement.** Context: tier 1 availability target with an EU residency constraint. Options considered were active-active with multi-region writes, active-active compute with a single writer, and warm standby. Decision: active-active compute across two EU regions with a single-writer relational primary and read-only secondary, because writes are a small fraction of traffic and conflict resolution would add risk without measurable benefit. Consequences: read paths scale globally, write latency follows the primary region, and failover for writes takes minutes. Review trigger: write volume exceeding the primary's capacity or a requirement for sub-second cross-region writes.

| Record | Context and options | Decision | Consequences |
| --- | --- | --- | --- |
| ADR-002 | Network topology: hub and spoke per region pair, Virtual WAN with secured hubs, or flat with peering. Options scored on hybrid integration, inspection control and operational effort | Virtual WAN with two secured hubs and routing intent | Faster branch and ExpressRoute integration, less custom routing to maintain, routing behaviour owned partly by the platform |
| ADR-003 | Identity for mainframe-adjacent applications: keep domain controllers as virtual machines, use Entra Domain Services, or refactor to modern authentication | Domain controllers as Azure virtual machines for 18 months, refactor funded in parallel | Fast migration with inherited risk, explicit decommission date and a funded exit path |
| ADR-004 | Claims document processing: build a custom pipeline, use Document Intelligence with a RAG assistant, or outsource | Document Intelligence plus a grounded assistant in Azure AI Foundry with human review for decisions above a value threshold | Faster time to value, dependency on model quality gates and evaluation cost, mandatory human oversight for the EU AI Act |
| ADR-005 | Telemetry storage: single workspace for everything, shared platform plus security workspaces, or per-cost-centre workspaces | Shared platform workspace, dedicated security workspace, per-workload workspaces for regulated systems | Higher operational effort, honest cost allocation and residency-aligned retention |

## Trade-off analysis and Well-Architected scorecard
| Pillar | Position after the design | Residual risk accepted |
| --- | --- | --- |
| Reliability | Meets tier 1 recovery objectives with tested failover and a single-writer database | Write failover takes minutes, which the 30 minute objective accommodates |
| Security | Zero Trust sequencing complete for admins, private data planes, sensitivity labels and continuous posture | Legacy mainframe adapters retain domain controllers for 18 months |
| Cost Optimization | Run rate within ceiling with commitments on the stable baseline and unit economics published | Dual running during migration keeps cost above target until month 24 |
| Operational Excellence | SLOs, burn-rate alerting, rings, drills and an SRE function being established | SRE capability is new; the first two quarters carry elevated execution risk |
| Performance Efficiency | Modelled for 2x peak with regional read locality and edge caching | Claims inference latency depends on model and network path, evaluated monthly |
| Sustainability | Utilization improvements and retention policies reduce both cost and emissions | Model inference energy remains a monitored but immature area |

## Deployment and migration plan
```mermaid
gantt
    title Capstone delivery plan
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m
    section Foundation
        Landing zone, network and identity :f1, 2026-01-05, 90d
        Governance, FinOps and observability baseline :f2, 2026-02-02, 90d
    section Portal
        Portal platform build and SRE setup :p1, 2026-04-06, 120d
        Wave 1 internal applications :p2, 2026-04-06, 90d
        Portal go-live ring rollout :p3, 2026-08-03, 60d
    section AI and data
        Claims assistant pilot and evaluation :a1, 2026-09-01, 120d
        Data platform and Fabric migration :a2, 2026-10-01, 150d
    section Migration
        Waves 2 and 3 line of business systems :m1, 2027-01-04, 180d
        Wave 4 regulated and critical systems :m2, 2027-07-05, 180d
    section Close
        Data centre decommissioning :c1, 2027-12-01, 120d
        Optimisation and commitment alignment :c2, 2028-01-05, 120d
```

## Operational readiness, disaster recovery and cost model
Operational readiness checklist: service registered in the catalogue with owner, deputy and escalation; SLOs and burn-rate alerts live; runbook reviewed within 90 days; backup and restore validated; failover drilled with measured timings; dashboard and alert ownership confirmed; capacity and quota headroom reviewed; cost allocation tags enforced; compliance evidence generating; on-call rotation staffed with secondary.

DR runbook excerpt: declare incident and assign commander; verify Service Health to exclude provider events; confirm secondary region capacity and data replication lag; approve traffic shift and database failover; validate tier 1 journeys with synthetic tests; notify business stakeholders and, for DORA-relevant events, start the regulatory notification clock; keep the primary quiesced until rollback is ruled out; schedule the postmortem within two business days.

Cost model summary: platform services, network and security are allocated across business units by a published rule; workload cost is attributed by subscription and tags; commitments cover the stable baseline with staggered expiries; the unit metric reported monthly is cost per policy transaction, reviewed with both engineering and finance present.

## Architecture board review rubric and top risks

> [!IMPORTANT]
> Present this design as a set of decisions with measurable consequences, not as a diagram set. The board reviews whether the objectives are achievable and the risks accepted, not whether the diagrams are elegant.
| Rubric dimension | Evidence expected | Weight |
| --- | --- | --- |
| Requirements quantified | Architecturally significant requirements table with verification methods | High |
| Decision quality | ADRs with rejected options and named review triggers | High |
| Resilience | Tested failover, measured recovery objectives, dependency inventory | High |
| Security and compliance | Control placement mapped to obligations with continuous evidence | High |
| Cost and unit economics | Allocation model, commitment plan, unit metric | Medium |

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Single-writer database becomes the write ceiling | Write latency degrades at scale | Monitor write headroom, design sharding option, review quarterly |
| SRE capability not established in time | Incidents handled heroically and inconsistently | Hire or grow SRE lead in quarter one with a documented onboarding plan |

## Hands-on lab: defend the design
Objective: prepare and run a board review of your own version of this architecture.

```bash
# 1. Confirm the design is deployable as code at tenant scope
az deployment tenant validate --location westeurope --template-file landing-zone.bicep \
  --parameters main.bicep

# 2. Prove policy coverage for each regulatory landing zone
for mg in contoso-regulated contoso-online contoso-corp; do
  az policy state summarize --management-group "$mg" --output table
done

# 3. Verify recovery prerequisites rather than asserting them
az sql failover-group show --resource-group rg-core --server sql-core-primary \
  --name fg-core --query "{role:replicationRole, partner:partnerServers[0].id}"
az afd origin-group list --profile-name afd-contoso --resource-group rg-global --output table

# 4. Confirm cost allocation coverage before chargeback starts
az consumption usage list --start-date 2026-09-01 --end-date 2026-09-30 \
  --query "[?tags.CostCentre==null].{resource:instanceName}" --output table
```

Extension: present the design in ninety minutes using this structure - requirements, decomposition, ten reference diagrams, five decisions with rejected options, scorecard, plan, risks - then record every condition the board imposes as an owned action with a date.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Quantify before designing | Unmeasurable targets cannot be defended or verified | Publish architecturally significant requirements with verification methods |
| Record rejected options | The board reviews alternatives, not conclusions | Every ADR lists options considered and the trigger to revisit |
| Prove compliance continuously | Audit packs assembled by hand fail late | Map controls to policy initiatives and export evidence |
| Stage the migration by value and risk | Stalled programmes lose funding | Pilot, then scale wave size only after factory metrics prove throughput |
| Test recovery on a cadence | Untested recovery is a hypothesis | Quarterly failover and annual full DR exercise with measured results |
| Budget for change capacity | Technology is rarely the constraint | Track business validation and hypercare as first-class work |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Board rejects a design without discussion | Requirements or constraints undocumented | Present the requirements and constraints table first |
| Failover documented but unsuccessful | Prerequisites such as quota or DNS missing | Validate failover end to end and track prerequisites as design items |
| Compliance findings at audit | Evidence collection not automated | Generate evidence per control from policy compliance |
| Cost above ceiling after migration | Rehosted at allocated size with dual running | Right-size on measured usage and gate decommissioning on cost data |
| AI feature shipped without oversight | Human review threshold undefined | Set value thresholds and document oversight for regulated decisions |
| Platform team becomes a bottleneck | Self-service not prioritised | Publish golden paths and service levels for common requests |

## Knowledge check
1. **Q:** Why does this design choose a single-writer database in an active-active topology? **A:** Because writes are a small fraction of traffic, and conflict resolution would add correctness risk and operational complexity without a measurable benefit against the availability objective.
2. **Q:** How is the EU AI Act obligation handled in the claims design? **A:** Through evaluation gates, documented model and system documentation, mandatory human review above a value threshold, and logging that supports traceability of automated decisions.
3. **Q:** Why is Virtual WAN selected over hub and spoke? **A:** Because the estate spans two regions with branch and ExpressRoute integration, and secured hubs with routing intent reduce bespoke routing maintenance while keeping inspection centralised.
4. **Q:** What makes the cost model defensible to business units? **A:** Mandatory tags enforced before chargeback, a published rule for allocating shared platform cost, and a unit metric such as cost per policy transaction.
5. **Q:** What is the purpose of the review trigger in an architecture decision record? **A:** It states the observable condition that invalidates the decision, so future teams know when to revisit rather than discovering the assumption failed in production.

## Further reading
- [Azure Architecture Center reference architectures](https://learn.microsoft.com/en-us/azure/architecture/browse/)
- [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/)
- [Cloud Adoption Framework for regulated workloads](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/)
- [Azure landing zone design areas](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-areas)
- [Microsoft compliance offerings](https://learn.microsoft.com/en-us/compliance/regulatory/offering-home)

## Next steps
- You have finished the course. The expert track closes the loop: foundational concepts from [Cloud Computing Fundamentals](../01-beginner/01-cloud-computing-fundamentals.md), platform engineering from [Infrastructure as Code on Azure](../03-advanced/01-infrastructure-as-code-on-azure.md) and running workloads from [Kubernetes on Azure AKS](../03-advanced/03-kubernetes-on-azure-aks.md) all appear in the design above.
- Reuse this capstone as a template: replace contoso with your own organisation, re-derive the architecturally significant requirements, and bring the resulting diagram set to your own architecture board.
- Return to [the course home page](../README.md) to review the whole curriculum and choose the next path, whether certification preparation or a deep dive into a specific domain.
