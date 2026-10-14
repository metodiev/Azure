# Cost Optimization and FinOps

> FinOps is an operating model, not a discount strategy: you cannot optimise what you cannot attribute, and you cannot sustain optimisation without accountability.

Cloud cost behaves like a product metric: it responds to engineering decisions, organisational ownership and measurement quality. This module covers the FinOps Framework phases and capabilities, allocation models that make cost legible, the commitment and discount portfolio, right-sizing and re-architecture levers, the cost of reliability and observability, unit economics, anomaly governance at scale, the cost data pipeline, and the cultural practices that keep optimisation running.

## Learning objectives
- Apply the FinOps Framework phases and capabilities to a large organisation with hundreds of subscriptions.
- Design an allocation model that supports showback and chargeback, including shared cost treatment.
- Build a commitment portfolio across reservations, savings plans, Azure Hybrid Benefit, spot and dev/test pricing using explicit break-even analysis.
- Optimise through right-sizing and re-architecture, including storage lifecycle, tiering and managed savings.
- Quantify the cost of reliability, security and observability, and manage telemetry volume deliberately.
- Establish unit economics, anomaly governance and a prioritised cost optimisation backlog.

## Prerequisites
- [Enterprise Landing Zones and Governance at Scale](./01-enterprise-landing-zones-and-governance-at-scale.md) for tagging, management groups and budgets that make allocation possible.
- [Architecture Design Methodology and the Well-Architected Framework](./02-architecture-design-methodology-and-well-architected.md) for cost as a pillar and trade-off analysis.
- [Multi-Region and Global Scale Architecture](./03-multi-region-and-global-scale-architecture.md) for the run-rate consequences of redundancy.
- Access to Cost Management data and permission to create budgets and exports.
- [Data Platform and Analytics](../03-advanced/07-data-platform-and-analytics.md) for the analytics platform used to model cost data.

## The FinOps Framework phases

> [!NOTE]
> FinOps is a vendor-neutral framework maintained by the FinOps Foundation; the phases below are the stable structure, while individual capabilities evolve. Verify current capability names against the framework documentation when you build an adoption plan.

```mermaid
flowchart TD
    subgraph INF["Inform: visibility and allocation"]
        I1["Data ingestion and export"]
        I2["Allocation and tagging"]
        I3["Reporting, showback and forecasting"]
    end
    subgraph OPT["Optimize: efficiency"]
        O1["Right-sizing and waste removal"]
        O2["Commitment portfolio"]
        O3["Rate and architecture optimisation"]
    end
    subgraph OPE["Operate: continuous practice"]
        P1["Goals and unit economics"]
        P2["Anomaly and budget governance"]
        P3["Education and accountability"]
    end
    INF --> OPT
    OPT --> OPE
    OPE -->|"new visibility gaps"| INF
```

| Phase | Capability | Enterprise-scale expression |
| --- | --- | --- |
| Inform | Cost allocation | Mandatory tags plus subscription and resource group hierarchy, with a shared cost policy |
| Inform | Reporting and analytics | Exports into a query engine, with self-service dashboards per team |
| Inform | Forecasting | Rolling forecasts reconciled against business volume drivers |
| Optimize | Workload optimisation | Right-sizing, autoscale, serverless and storage lifecycle applied per workload |
| Optimize | Rate optimisation | Reservation and savings plan portfolio with coverage and utilisation targets |
| Optimize | Licensing | Azure Hybrid Benefit where existing licences exist, and dev/test pricing for non-production |
| Operate | Accountability | Named owner per cost centre, monthly review with engineering present |
| Operate | Anomaly management | Alerts routed to owners with a defined response time |
| Operate | Unit economics | Cost per transaction or tenant published next to quality metrics |

## Allocation models and designing for attribution on day one
```mermaid
flowchart LR
    SUB["Subscription<br/>per team or workload"] --> RC["Resource group<br/>per environment"]
    RC --> TAG["Mandatory tags<br/>owner, cost centre, app, environment"]
    TAG --> ALLOC["Allocation rules engine"]
    SHARED["Shared platform services<br/>network, logging, security"] --> ALLOC
    ALLOC --> SHOW["Showback by team and app"]
    ALLOC --> CHARGE["Chargeback to cost centre"]
    SHOW --> DEC["Engineering decisions"]
    CHARGE --> FIN["Financial reporting"]
```

| Allocation mechanism | Strength | Weakness |
| --- | --- | --- |
| Subscription | Clean boundary, simple to report, supports quota and RBAC | Coarse; multiple apps in one subscription blur attribution |
| Resource group | Groups a workload's resources naturally | Requires discipline to keep membership correct |
| Tags | Fine grained, supports cost centre and application views | Incomplete without enforcement, and unreliable retrospectively |
| Shared cost allocation | Funds platform services fairly | Needs a published rule; arbitrary splits destroy trust |

Rules that survive scale: enforce mandatory tags with modify effects before enabling chargeback; define a written shared cost policy that names the basis of the split, such as headcount, revenue, transaction volume or balanced usage; re-forecast when the split basis changes; and never backdate a change in allocation rules without telling the teams paying for it.

## The commitment and discount portfolio
```mermaid
flowchart TD
    C0["Stable, predictable usage?"] -->|no| S1["Stay on demand<br/>or use spot where interruption is tolerable"]
    C0 -->|yes| C1{"Reserved requirement for specific service, region and SKU?"}
    C1 -->|yes| R1["Reservation<br/>highest discount with scope commitment"]
    C1 -->|no| C2{"Compute across several services and regions?"}
    C2 -->|yes| SP["Savings plan for compute<br/>flexible scope, smaller discount"]
    C2 -->|no| R1
    R1 --> HB{"Existing Windows Server or SQL licences with Software Assurance?"}
    SP --> HB
    HB -->|yes| AH["Apply Azure Hybrid Benefit<br/>on top of the commitment"]
    HB -->|no| COV["Target coverage around 70 to 80 percent of baseline"]
```

| Lever | Best suited to | Main risk |
| --- | --- | --- |
| Reservation | Steady-state VMs, databases, capacity in a known region and SKU | Wrong-size or wrong-region commitment for the term |
| Savings plan | Compute spread across services, SKUs or regions | Lower discount than a reservation for the same spend |
| Azure Hybrid Benefit | Windows Server and SQL Server workloads with existing licences | Licence mobility rules and audit evidence |
| Spot | Batch, rendering, non-critical stateless scale-out | Eviction, which requires interruptible design |
| Dev/test pricing | Non-production subscriptions | Mixing production workloads into a dev/test subscription |
| Serverless and consumption | Bursty or unpredictable workloads | Cost per unit higher when utilisation is consistently high |

Commitment planning is a glide path rather than a purchase: measure the stable baseline over a period, commit to roughly 70 to 80 percent of it, keep the remainder on demand, and review utilisation monthly. Break-even is the point where the discounted rate's savings recover the cost of the commitment; term length trades discount against flexibility, and a longer term is only rational when the workload's SKU and region are genuinely stable.

```mermaid
gantt
    title Commitment glide path with staggered expiries
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m
    section Baseline
        Baseline measurement and coverage target :b1, 2026-01-01, 45d
        First reservation tranche 12 months :b2, 2026-02-15, 365d
    section Expand
        Second tranche after utilisation review :b3, 2026-06-01, 365d
        Savings plan for flexible compute :b4, 2026-07-01, 365d
    section Renew
        Utilisation and sizing review before expiry :b5, 2027-01-15, 30d
        Staggered renewals to avoid single expiry cliff :b6, 2027-02-15, 365d
```

## Right-sizing and re-architecture
```mermaid
quadrantChart
    title Cost optimisation backlog by impact and effort
    x-axis "Low effort" --> "High effort"
    y-axis "Low saving" --> "High saving"
    quadrant-1 "Plan and fund"
    quadrant-2 "Do now"
    quadrant-3 "Housekeeping"
    quadrant-4 "Evaluate later"
    "Delete orphaned disks and idle resources": [0.10, 0.35]
    "Resize over-provisioned virtual machines": [0.20, 0.70]
    "Storage lifecycle and tiering": [0.35, 0.55]
    "Autoscale non-production shutdown": [0.25, 0.60]
    "Autoscale production to demand profile": [0.55, 0.72]
    "Re-platform to containers or serverless": [0.85, 0.65]
    "Rewrite chatty cross-region calls": [0.90, 0.45]
```

| Lever | Typical saving | Effort and risk |
| --- | --- | --- |
| Right-sizing from utilization data | Substantial on over-provisioned fleets | Low effort, moderate risk if peaks are misread |
| Autoscale to measured demand | Substantial for diurnal workloads | Medium effort, needs load testing to set thresholds |
| Serverless or consumption for bursty work | Large where idle time dominates | Medium effort, cost may rise at sustained high utilisation |
| Spot for interruptible work | Large on compatible workloads | Requires eviction handling and checkpointing |
| Storage lifecycle and tiering | Moderate, compounding with data growth | Low effort, watch access patterns and retrieval cost |
| Managed savings from newer service tiers | Variable, often simplifies operations | Requires validation of performance equivalence |
| Re-architecture to remove chatty calls and duplicated data egress | Large in data-heavy systems | High effort, needs a business case beyond cost |

## Elasticity versus predictability
Elastic workloads bill by usage and therefore cost exactly what they consume, but unit costs are higher. Reserved and provisioned capacity has lower unit costs but charges whether or not the workload uses it. Choose by measuring the utilization curve: consistently high utilization favours commitment, sharp and unpredictable peaks favour elasticity, and a hybrid baseline-plus-burst model is usually the cheapest correct answer.

| Workload shape | Better fit | Why |
| --- | --- | --- |
| Steady, high utilization | Reserved capacity or provisioned throughput | Commitment discount compounds over a high baseline |
| Diurnal with predictable peaks | Baseline commitment plus autoscale | Peak capacity remains on demand |
| Rare, unpredictable bursts | Consumption or serverless | No idle charge |
| Interruptible batch | Spot or low-priority capacity | Cheap capacity in exchange for eviction tolerance |

## The cost of reliability, security and observability
Availability, compliance and telemetry are the three largest hidden line items in an enterprise bill.

- Zone and region redundancy multiplies compute, storage and network charges; price the redundancy against the measured cost of downtime per hour rather than against a preference for resilience.
- Cross-region egress, geo-replication and traffic manager probing add recurring charges that are frequently omitted from business cases.
- Security controls have direct cost, particularly traffic inspection at scale, key management with managed hardware security modules, and long-term compliance evidence retention.
- Observability is the most controllable of the three and the most commonly neglected.

```mermaid
flowchart LR
    SRC["Application and platform telemetry"] --> DCR["Data collection rules<br/>filter, drop and transform at source"]
    DCR --> TIER1["Analytics tier<br/>short retention, interactive queries"]
    DCR --> TIER2["Long-term or low-cost tier<br/>compliance and trend analysis"]
    SRC --> SAMPLE["Sampling and aggregation<br/>traces and verbose logs"]
    DCR --> METRICS["Metrics and alerts<br/>cheap and high value"]
    TIER1 --> ALERT["Alerting and dashboards"]
    TIER2 --> AUDIT["Audit evidence and investigations"]
```

Telemetry cost control: drop verbose and repetitive logs at the collection rule rather than after ingestion, sample high-volume trace data instead of storing every span, keep error paths at full fidelity, aggregate high-cardinality data before storage, and split workspaces so that one team's investigation budget cannot consume another team's. Design retention per data class with the compliance owner rather than defaulting to the longest available period.

## Unit economics
```mermaid
flowchart LR
    COST["Cost data by service and tag"] --> MODEL["Unit model"]
    VOL["Business volume<br/>orders, tenants, documents"] --> MODEL
    MODEL --> UNIT["Cost per order, per tenant, per resolved task"]
    UNIT --> TREND["Trend and variance analysis"]
    TREND --> ACTION["Engineering and pricing actions"]
    ACTION --> COST
```

- Choose a unit that a business stakeholder recognises and that engineering can influence, such as cost per thousand transactions, cost per active tenant or cost per processed document.
- Publish the unit metric with quality metrics; a fall in unit cost with a fall in quality is not an improvement.
- Track variance drivers: volume growth, mix shift, rate changes and efficiency change should be attributed separately, or the trend is unusable.
- Use unit economics for pricing and for architecture choices: it converts arguments about preferences into comparisons of marginal cost.

## Anomaly detection and budget governance at scale
```mermaid
sequenceDiagram
    participant CM as Cost Management
    participant BUD as Budgets and anomaly alerts
    participant AG as Action group
    participant OWN as Workload owner
    participant FIN as FinOps function
    CM->>BUD: Daily and hourly cost data
    BUD->>AG: Threshold or anomaly breach
    AG->>OWN: Notify owner with resource and delta detail
    OWN->>FIN: Acknowledge with cause or request help
    FIN->>CM: Investigate via export query
    OWN->>CM: Remediate cause or adjust forecast
    FIN->>BUD: Tune thresholds to reduce false positives
```

Governance at scale: budgets at subscription and resource group scope with action groups that reach a human; anomaly alerts on service and resource group dimensions rather than the whole subscription, because subscription-level anomalies hide inside aggregated noise; policy-driven guardrails such as denying expensive SKUs in sandboxes and requiring tags before provisioning; and a documented escalation for unacknowledged breaches.

## The cost data pipeline at scale
Cost Management exports deliver cost and price sheets to storage on a schedule. From there, use a query engine that scales: Azure Data Explorer for very large datasets and fast aggregation, or Microsoft Fabric with OneLake and Power BI for an integrated analytics and reporting platform. Land raw exports immutably, model allocation in a transformation layer, and keep the reporting layer thin so allocation logic lives in one place rather than in dozens of reports.

| Layer | Purpose | Design note |
| --- | --- | --- |
| Export | Scheduled delivery of cost and price data | Include amortised cost, tags and reservation coverage columns |
| Landing | Immutable raw store | Retain for reconciliation and audit |
| Model | Allocation, shared cost and unit economics | Single source of allocation truth, versioned |
| Reporting | Dashboards and self-service | Row-level security per team, refreshed on a predictable schedule |

## FinOps for AI workloads
- Attribute tokens per feature and per tenant; AI cost is invisible in infrastructure metrics alone.
- Route requests to the smallest model that meets the quality bar and use caching for repeated inputs.
- Reserve only the steady baseline of inference capacity, and keep burst on demand.
- Treat evaluation frequency as a cost: full evaluations on every change are expensive, so gate schedules by risk.
- Watch the hidden costs: vector index storage and refresh, re-embedding after model changes, and the engineering time to maintain prompt and evaluation sets.

## Hands-on lab: build an allocation model and an optimisation backlog
Objective: export cost data, prove allocation coverage, and produce a prioritised backlog.

```bash
# 1. Inspect cost by tag to measure allocation coverage before charging back
az consumption usage list --start-date 2026-09-01 --end-date 2026-09-30 \
  --query "[].{resource:instanceName, cost:pretaxCost, tag:tags.CostCentre}" --output table

# 2. Create an export for the analytics pipeline
az costmanagement export create --name monthly-amortised --type ActualCost \
  --scope "/subscriptions/<subscription-id>" \
  --storage-account-id "/subscriptions/<subscription-id>/resourceGroups/rg-finops/providers/Microsoft.Storage/storageAccounts/stfinops" \
  --storage-container exports --timeframe MonthToDate --recurrence Monthly \
  --recurrence-period from=2026-01-01 to=2027-12-31

# 3. Budget and anomaly alerting on a workload subscription
az consumption budget create --budget-name notif-prod-monthly --amount 25000 --category Cost \
  --time-grain Monthly --start-date 2026-01-01 --end-date 2027-12-31
az monitor action-group create --name ag-finops-owners --resource-group rg-finops \
  --short-name finops --action email owner you@example.com

# 4. Reserved instance utilisation and coverage before the next commitment
az consumption reservation summary list --grain daily \
  --start-date 2026-09-01 --end-date 2026-09-30 --output table
```

Extension: build an allocation coverage report that lists untagged spend as a percentage of total, set a target below five percent, and convert the largest untagged resources into backlog items with owners.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Enforce tags before chargeback | Allocation built on incomplete tags destroys trust | Use modify effects and report coverage weekly until stable |
| Publish a shared cost policy | Arbitrary splits create disputes | Document basis, scope and review cadence for shared platform cost |
| Commit to the baseline only | Over-commitment wastes the discount it earned | Target roughly 70 to 80 percent coverage, staggered expiries |
| Review utilisation monthly | Commitment value decays silently | Review utilization and coverage with the owners before renewals |
| Price redundancy explicitly | Resilience is the largest hidden cost | Compare downtime cost per hour with the redundancy premium |
| Design telemetry for cost | Observability grows faster than any other line item | Filter at source, sample traces, tier retention by data class |
| Add anomaly alerting per service | Subscription-level alerts hide real causes | Alert on service and resource group deltas with owners attached |
| Report unit economics | Cost alone does not tell you whether you are improving | Publish cost per unit next to quality metrics |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Invoice surprises despite budgets | Budgets with no owner, alerts going to a shared mailbox | Route to named owners with an acknowledgement process |
| Reservations sit at low utilization | SKU, region or size changed after purchase | Review before expiry, right-size, and stagger terms |
| Cost per transaction rising while total cost falls | Volume growth masking efficiency loss | Decompose variance into volume, mix and rate effects |
| Non-production costs approach production | Environments never shut down and never right-sized | Schedule shutdowns, use dev/test pricing, cap SKUs with policy |
| Observability bill grows faster than usage | Verbose logging retained at full fidelity | Transform at collection, sample, tier retention |
| Chargeback rejected by teams | Allocation rules changed without consultation | Publish rules, give notice, model the effect before switching |
| Shared platform cost disputed | No written basis for the split | Define basis and publish monthly reconciliation |
| Optimisation stops after the project | No ongoing owner or review | Assign a FinOps function with a recurring review calendar |

## Knowledge check
1. **Q:** Why is allocation coverage a prerequisite for chargeback? **A:** Chargeback without near-complete attribution charges teams for spend they did not cause, which makes the whole FinOps model politically unviable.
2. **Q:** What target coverage should a commitment portfolio aim for, and why not higher? **A:** Roughly 70 to 80 percent of the stable baseline, because the remaining on-demand capacity absorbs growth, SKU changes and unexpected shape changes without stranding commitment value.
3. **Q:** When is a savings plan preferable to a reservation? **A:** When compute usage is spread across services, SKUs or regions where a reservation's specificity would be risky, accepting a smaller discount for flexibility.
4. **Q:** Why price resilience explicitly? **A:** Because zone and region redundancy is usually the largest controllable premium in the bill, and it is only rational when downtime cost per hour exceeds that premium.
5. **Q:** What makes a good unit economics metric? **A:** One that business stakeholders recognise and engineering can influence, published alongside quality metrics so that cost reduction cannot be achieved by degrading outcomes.

## Further reading
- [FinOps Framework](https://www.finops.org/framework/)
- [Microsoft Cost Management overview](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/overview-cost-management)
- [Azure reservations and savings plans](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/save-compute-costs-reservations)
- [Azure Hybrid Benefit](https://learn.microsoft.com/en-us/azure/azure-hybrid-benefit/)
- [Cost Management exports](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-improved-exports)
- [Log Analytics cost and retention](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cost-logs)

## Next steps
- [Next: Performance and Scale Engineering](./06-performance-and-scale-engineering.md)
