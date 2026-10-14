# Architecture Design Methodology and the Well-Architected Framework

> Architecture is the set of decisions that are expensive to change, so the method exists to make those decisions explicit, reviewable and reversible where possible.

Most cloud architectures fail for organisational reasons: requirements were never quantified, options were never compared, and the decision was never written down. This module covers the relationship between the Cloud Adoption Framework and the Well-Architected Framework, the six pillars with their design principles and anti-patterns, a repeatable design workflow, architecture decision records, design reviews and scoring rubrics, and a worked decision across three candidate platforms.

## Learning objectives
- Explain why architecture needs an explicit method and where the Cloud Adoption Framework and Well-Architected Framework apply.
- Apply the six Well-Architected pillars, their design principles and their anti-patterns to real workloads.
- Run the design workflow from requirements and constraints to validated decision, including a working prototype.
- Write architecturally significant requirements with measurable targets and record decisions as architecture decision records.
- Review designs with an agenda, a scoring rubric and a red-flag checklist, and use Advisor and Well-Architected assessment tooling.
- Detect common architecture smells early and select patterns deliberately rather than by habit.

## Prerequisites
- [Enterprise Landing Zones and Governance at Scale](./01-enterprise-landing-zones-and-governance-at-scale.md) for the platform context in which workload architectures live.
- [Cloud Computing Fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) for service models, elasticity and the shared responsibility model.
- [Infrastructure as Code on Azure](../03-advanced/01-infrastructure-as-code-on-azure.md), because every design decision here must become deployable code.
- Experience designing or operating at least one production workload, including its incident history.

## Why architecture needs a method
An architect converts business needs into measurable requirements, chooses among options with explicit trade-offs, communicates the choice so others can implement it, and revisits it when assumptions change. Each job is unreliable without a written artefact, which is why the deliverables of a method are requirements tables, decision records, diagrams and review outcomes rather than opinions.

```mermaid
flowchart LR
    RQ["Requirements and constraints"] --> ASR["Architecturally significant requirements"]
    ASR --> OPT["Candidate options with explicit trade-offs"]
    OPT --> DEC["Decision recorded as an ADR"]
    DEC --> VAL["Validation: prototype, load test, review"]
    VAL -->|"targets not met"| OPT
    VAL -->|"targets met"| IMP["Implementation and periodic re-review"]
```

## The Cloud Adoption Framework and the Well-Architected Framework
The two frameworks answer different questions. The Cloud Adoption Framework covers the organisation and the lifecycle: which subscriptions, policies and teams exist and how they change. The Well-Architected Framework covers individual workloads: whether this design is reliable, secure, efficient and operable.

```mermaid
flowchart TD
    subgraph ORG["Organisation and lifecycle"]
        CAF["Cloud Adoption Framework<br/>strategy, plan, ready, adopt, govern"]
        LZ["Landing zones and platform"]
    end
    subgraph QUAL["Workload quality"]
        WAF["Well-Architected Framework<br/>six pillars"]
        REV["Design reviews and assessments"]
    end
    CAF --> LZ
    LZ -->|"supplies guardrails and shared services"| WAF
    WAF --> REV
    REV -->|"evidence improves platform standards"| CAF
```

| Question | Owner | Artefact |
| --- | --- | --- |
| Where can this workload run and what must it inherit? | Platform team | Landing zone and policy baseline |
| How should this workload be built? | Workload architect | Design document, diagrams, ADRs |
| Is this workload well architected? | Reviewers and workload team | Assessment score, findings backlog |
| Does the platform catalogue need to change? | Platform team and CCoE | Platform roadmap item |

## The six pillars, their principles and their anti-patterns
| Pillar | Core question | Design principles | Anti-pattern |
| --- | --- | --- | --- |
| Reliability | Will it keep working when parts fail? | Design for failure, test recovery with chaos, automate recovery, keep it simple, observe health | Single instance behind a load balancer with no zone or region story, untested backups |
| Security | Can it resist and detect attack? | Zero Trust, defence in depth, use managed identities, encrypt by default, monitor and respond | Secrets in configuration, flat network, shared administrator accounts, no key rotation |
| Cost Optimization | Is it efficient at the required quality? | Own accountability, design for usage patterns, measure and optimise continuously, commit only what is predictable | Over-provisioned steady-state capacity, no allocation tags, orphaned resources |
| Operational Excellence | Can you change it safely and often? | Automate everything repeatable, deploy progressively, observe and learn, use managed services | Manual release steps, no rollback, alerting without ownership, undocumented runbooks |
| Performance Efficiency | Does it meet targets under realistic load? | Scale out, test early with realistic data, cache deliberately, place compute near data and users | Caching to hide a design flaw, no load test, chatty synchronous calls across regions |
| Sustainability | Is the carbon intensity of the design acceptable? | Improve utilization, choose efficient regions and services, extend hardware life, measure and report | Idle over-provisioned fleets, duplicated environments that nobody uses, ignoring data lifecycle |

> [!NOTE]
> Sustainability is a first-class pillar in the Azure Well-Architected Framework. Its levers overlap heavily with cost optimisation: higher utilization, right-sized SKUs, managed services and data retention policy reduce both emissions and spend, which makes it unusually easy to fund.

## Trade-offs between pillars
Every pillar improvement has a price in at least one other pillar. The purpose of a trade-off table is not to avoid the price but to name it and accept it consciously.

```mermaid
flowchart TD
    REL["Reliability<br/>zones, regions, DR drills"] -->|"raises cost and operating effort"| COST["Cost Optimization"]
    SEC["Security<br/>inspection, keys, segmentation"] -->|"adds latency and cost"| PERF["Performance Efficiency"]
    PERF -->|"reserved and provisioned capacity"| COST
    COST -->|"fewer resources and lower redundancy"| REL
    OPS["Operational Excellence<br/>automation and observability"] -->|"enables the other five"| REL
    OPS --> SEC
    SUS["Sustainability<br/>utilization and retention"] -->|"aligns with"| COST
```

| Trade-off | Typical cost | How to decide |
| --- | --- | --- |
| Zone redundancy versus cost | Two to three times compute cost for the same capacity | Compare the cost of downtime per hour against the incremental run rate; if downtime cost exceeds the annual premium, redundancy pays |
| Multi-region active-active versus consistency | Conflict resolution, duplicated writes, higher run rate | Require it only where the recovery objective cannot be met with warm standby |
| Inspection and private endpoints versus latency | Single-digit milliseconds plus operational complexity | Inspect flows crossing trust boundaries rather than every flow |
| Caching versus correctness | Stale reads, invalidation logic, extra components | Define maximum acceptable staleness per data class and verify with a consistency test |
| Observability versus cost | Ingest and retention charges | Sample high-volume traces, keep error paths at full fidelity, tier long-term data |

## Architecturally significant requirements and quality attributes
A requirement is architecturally significant when meeting it changes the structure of the solution. Anything that does not change the structure belongs in a backlog, not in an architecture document.

| Quality attribute | Requirement form | Example target |
| --- | --- | --- |
| Availability | Service level objective per user journey | 99.95 percent monthly for checkout, measured at the edge |
| Latency | Percentile, not average | 95th percentile under 300 ms server time, 99th under 900 ms |
| Recovery | Recovery time and recovery point objectives | RTO 30 minutes, RPO 5 minutes for transaction data |
| Cost | Ceiling and unit economics | Run rate under 40,000 EUR per month at 1 million orders per year |
| Compliance | Named regimes and evidence needs | Data residency in the EU, audit evidence retained for 12 months |

> [!IMPORTANT]
> An unmeasurable requirement is an opinion. If a stakeholder cannot say how a target will be verified, write the verification method into the requirements table before designing anything.

## Architecture decision records
An architecture decision record is a short, immutable document. Immutability matters: when a decision changes, you write a new record and mark the old one superseded, so the history of reasoning survives team turnover.

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Accepted
    Proposed --> Rejected
    Accepted --> Superseded: replaced by a newer record
    Accepted --> Deprecated: no longer relevant
    Superseded --> [*]
    Deprecated --> [*]
    Rejected --> [*]
```

```markdown
# ADR-014: Use Azure SQL Database with failover groups for transaction data
- Status: Accepted - Date: 2026-02-11 - Deciders: architect, data lead, platform lead

## Context
Order data must be strongly consistent with RPO of 5 minutes and RTO of 30 minutes across two EU regions.
## Options
1. Azure SQL Database with auto-failover groups
2. Cosmos DB with strong consistency in one region and multi-region writes
3. PostgreSQL Flexible Server with streaming replication
## Decision
Option 1. The relational model, SQL skills and predictable cost outweigh the write scalability of option 2 at current volume.
## Consequences
Failover groups give a listener endpoint and one-command failover; cross-region latency for the secondary must be tolerated in reporting.
## Review
Revisit if write volume exceeds a single primary or if read scale-out becomes the constraint.
```

## Reviewing designs
A design review is a decision forum, not a presentation. Keep it to ninety minutes, circulate the design and ADRs in advance, and end with explicit outcomes: approved, approved with conditions, or returned with named gaps.

```mermaid
sequenceDiagram
    participant ARCH as Workload architect
    participant REV as Reviewers
    participant SEC as Security reviewer
    participant PLAT as Platform reviewer
    participant BOARD as Architecture board
    ARCH->>REV: Circulate design, requirements and ADRs
    REV->>ARCH: Written questions before the session
    REV->>ARCH: Challenge requirements, failure modes and unpriced risks
    SEC-->>BOARD: Security control placement and residual risk
    PLAT-->>BOARD: Platform fit, quota and supportability
    BOARD-->>ARCH: Decision, conditions and follow-up actions
```

| Rubric dimension | Weight | Evidence expected |
| --- | --- | --- |
| Requirements quantified | High | Requirements table with targets and verification methods |
| Failure mode coverage | High | Failure mode table, blast radius, tested recovery |
| Trade-offs explicit | High | Trade-off table with costs and accepted risk |
| Security control placement | High | Identity, network and data controls mapped to trust boundaries |
| Cost model | Medium | Run-rate estimate, unit economics, allocation tags |
| Operability | Medium | SLOs, alert ownership, deployment and rollback story |

Red flags: unmeasured non-functional requirements; a single point of failure justified by cost without a downtime cost figure; "high availability will be added later"; a shared database behind multiple services; secrets in configuration; no quota or limit analysis; synchronous cross-region calls on the user path; queues without dead-letter handling; no rollback plan; caching introduced to mask an unsuitable data model.

## Using Advisor, Well-Architected Review and assessments
Assessments turn principles into a scored backlog. Azure Advisor gives continuous recommendations scored per pillar, while a Well-Architected Review is a structured self-assessment against the pillar checklists, ideally with an independent reviewer.

```mermaid
flowchart LR
    SUB["Subscriptions and workloads"] --> ADV["Azure Advisor score<br/>continuous recommendations"]
    ADV --> TRI["Triage and deduplicate"]
    TRI --> WAR["Well-Architected Review<br/>pillar checklist and interviews"]
    WAR --> BACK["Findings with severity, owner and prioritised backlog"]
    BACK --> FIX["Remediation delivered as code"]
    FIX --> REV2["Re-assessment after a fixed interval"]
    REV2 --> ADV
```

- Run Advisor continuously for cost, reliability and security hygiene; treat the score as a trend, not a target.
- Schedule a full Well-Architected Review at design time, before major scale changes, and after any Sev1 incident.
- Keep findings in the same backlog as features, or they will never be funded.
- Record the review outcome as an ADR when it changes the design.

## Architecture patterns and deliberate selection
Patterns are documented solutions to recurring problems. Select by the forces in the problem, not by familiarity; the Azure Architecture Center maintains the catalogue, including cloud design patterns.

```mermaid
flowchart TD
    P0["Interaction to design"] --> P1{"Caller needs an immediate answer?"}
    P1 -->|yes| P2{"State must be transactional?"}
    P1 -->|no| P3{"Multiple consumers react to one event?"}
    P2 -->|yes| P4{"Read and write load can be separated?"}
    P2 -->|no| P5["Cache-aside with explicit staleness contract"]
    P4 -->|yes| P6["Command and query separation with read replicas"]
    P4 -->|no| P7["Single writer with queue-based load levelling"]
    P3 -->|yes| P8["Event-driven pub and sub with idempotent consumers"]
    P3 -->|no| P9["Batch or scheduled workflow with checkpointing"]
```

| Pattern | Problem it solves | Cost or risk to accept |
| --- | --- | --- |
| Queue-based load levelling | Absorbs bursts without over-provisioning | Asynchronous user experience, poison message handling |
| Cache-aside | Reduces latency and database load | Staleness, invalidation complexity, cold start |
| Command and query separation | Separates read scale from write integrity | Eventually consistent reads, two models to maintain |
| Event-driven pub and sub | Decouples producers from consumers | Eventual consistency, duplicate delivery, schema evolution |
| Strangler fig | Migrates a legacy system incrementally | Dual running cost, routing complexity, data synchronisation |
| Throttling and back pressure | Protects a downstream dependency | Rejected traffic needs a defined client contract |

## Common architecture smells and early detection
| Smell | Detection signal | Correction |
| --- | --- | --- |
| Distributed monolith | Services deploy together, change together, and share a database | Redraw service boundaries around data ownership |
| Chatty interface | Request fan-out rising with feature count, tail latency growing | Coarse-grained APIs, batching, or a facade |
| God service | One component owned by everyone and understood by nobody | Split by data and lifecycle, assign one owner |
| Snowflake environment | Manual changes not reproducible from code | Bring the resource under IaC and re-deploy it |
| Event soup | Untyped events, unknown consumers, no schema contract | Schema registry, documented event catalogue, versioning |

```mermaid
quadrantChart
    title Candidate platforms for the notification workload
    x-axis "Low delivery effort" --> "High delivery effort"
    y-axis "Low long-term fit" --> "High long-term fit"
    quadrant-1 "Invest"
    quadrant-2 "Quick wins"
    quadrant-3 "Reconsider"
    quadrant-4 "Avoid for now"
    "App Service with Service Bus": [0.30, 0.55]
    "AKS with Event Hubs": [0.80, 0.85]
    "Functions with Event Grid": [0.22, 0.35]
    "Virtual machines with MSMQ": [0.65, 0.10]
```

## Worked example: choosing a platform across three candidates
Requirement: a notification service must deliver 4,000 messages per second at peak, p95 latency under 300 ms for acceptance, 99.95 percent availability, EU data residency, a run rate ceiling of 25,000 EUR per month, and support four delivery teams with independent deployments.

| Criterion | App Service with Service Bus and Azure SQL | AKS with Event Hubs and Cosmos DB | Functions with Event Grid and Azure SQL |
| --- | --- | --- | --- |
| Reliability fit | Zone redundant App Service plus Service Bus premium; failover group for SQL | Full control of zone and region spreading, more failure modes to design | Platform-managed scaling, cold start risk under burst |
| Security fit | Managed identity throughout, private endpoints, no network plumbing | Network policy and ingress to design and maintain | Simplest identity story, less control of egress |
| Cost fit | Predictable at this scale with reserved capacity | Highest fixed cost from cluster and node overhead | Lowest at low volume, unpredictable at sustained peak |
| Operational fit | Managed patching, straightforward deployments per team | Requires platform investment in upgrades and policy | Excellent for event handling, harder for long-running workflows |
| Performance fit | Meets target with autoscale and Service Bus partitioning | Meets target with headroom and tuning control | Meets target only with premium plan and pre-warmed instances |
| Decision | Selected | Rejected for now | Rejected for this profile |

ADR-014 in shortened form: context is the table above; decision is App Service with Service Bus and Azure SQL because it meets every target with the least operational surface for four teams; consequences are a dependency on platform-managed scaling limits and a ceiling around sustained throughput that will require a re-review at roughly twice the current peak; the trigger for re-review is either a sustained peak above the tested ceiling or a requirement for sub-100 ms processing with custom runtime control.

## Hands-on lab: run a design review and produce an ADR pack
Objective: take an existing workload, produce an architecture decision pack, and score it against the pillars.

```bash
# 1. Gather evidence: continuous recommendations per pillar
az advisor recommendation list --category HighAvailability --output table
az advisor recommendation list --category Security --output table
az advisor recommendation list --category Cost --output table

# 2. Inventory the workload to check redundancy and configuration drift
az graph query -q "resources | where resourceGroup == 'rg-notifications' \
  | project name, type, location, sku = tostring(sku.name)" --output table

# 3. Verify the recovery story is real, not documented
az sql failover-group show --resource-group rg-notifications \
  --server sql-notifications-prod --name fg-notifications --output json

# 4. Check that the availability zone spread is actually configured
az vmss list-instances --resource-group rg-notifications --name vmss-notif \
  --query "[].{name:name, zone:zones[0]}" --output table

# 5. Record the outcome
mkdir -p docs/adr && printf '%s\n' \
  "# ADR-015: Accept single-region primary with warm standby" \
  "" "- Status: Accepted" "- Deciders: architect, product owner" \
  "" "## Context" "RTO is 30 minutes, measured downtime cost is 4,000 EUR per hour." \
  "## Decision" "Warm standby in a paired region with quarterly failover drills." \
  > docs/adr/015-warm-standby.md
```

Extension: score the workload with the Well-Architected Review checklists, convert every "not implemented" answer into a backlog item with an owner and a severity, then re-assess after one quarter and compare scores per pillar.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Quantify requirements before designing | Unmeasured targets cannot be validated | Require a target, a percentile and a verification method per attribute |
| Write ADRs for consequential choices | Reasoning outlives the team that made it | One page per decision, immutable, superseded rather than edited |
| Price every trade-off | Hidden costs become incidents and overspend | Add an explicit cost line to each accepted trade-off |
| Prototype the risky assumption | Architecture risk concentrates in unproven mechanisms | Time-box a spike that measures the assumption |
| Review before scale changes, not only at design time | Scale invalidates earlier assumptions | Trigger a review on 2x growth, new region, or new data class |
| Prefer reversible decisions where cost is low | Uncertainty is normal | Choose the option that is cheapest to undo when the difference in fit is small |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Design approved but unbuildable | Reviewers never saw platform constraints or quotas | Include a platform reviewer and a quota check before approval |
| Availability target missed despite redundancy | Failover never tested or dependencies not spread | Schedule failover drills and verify dependency placement |
| Reviews become ceremonial | No rubric, no conditions, no follow-up tracking | Publish rubric in advance and track conditions to closure |
| Same incident recurs | Root cause fixed in code but design unchanged | Update or write an ADR after every Sev1 |
| Teams pick patterns by preference | No selection criteria and no catalogue | Use the selection diagram and record the pattern as a decision |
| Assessment scores plateau | Findings never enter funded backlogs | Cap the open findings list and assign owners with dates |

## Knowledge check
1. **Q:** What makes a requirement architecturally significant? **A:** It changes the structure of the solution; if it does not, it belongs in a backlog rather than an architecture document.
2. **Q:** Why are ADRs immutable rather than updated in place? **A:** Superseding preserves the reasoning and assumptions at the time of the decision, which is what reviewers and future teams need in order to judge whether the decision still holds.
3. **Q:** Give two trade-offs caused by increasing reliability, and how to decide on each. **A:** Zone redundancy costs roughly two to three times compute for the same capacity, and multi-region writes cost consistency complexity; decide by comparing downtime cost and recovery objectives against the incremental premium.
4. **Q:** What is the difference between Azure Advisor score and a Well-Architected Review? **A:** Advisor offers continuous automated recommendations across pillars based on configuration, while a Well-Architected Review is a structured human assessment against pillar checklists that also covers design intent.
5. **Q:** Name three red flags in a design review and the concern each raises. **A:** Unmeasured non-functional requirements mean success cannot be verified; a shared database behind several services couples deployments; caching used to mask an unsuitable data model hides a structural problem.

## Further reading
- [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/)
- [Cloud Adoption Framework overview](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/overview)
- [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/)
- [Cloud design patterns catalogue](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [Architecture decision records guidance](https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record)

## Next steps
- [Next: Multi-Region and Global Scale Architecture](./03-multi-region-and-global-scale-architecture.md)
