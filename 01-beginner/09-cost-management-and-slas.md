# Cost Management and Service Level Agreements

> Learn how Azure charges for what you use, how to keep spending predictable, and how to read a service level agreement without being misled by it.

Two questions decide whether a cloud project succeeds: what will it cost, and what happens when it fails. This module explains how billing works beneath the portal, which tools estimate and track spending, how support is organized, and how service level agreements combine into an availability commitment you can actually reason about.

## Learning objectives
- Explain meters, usage records, resource IDs and how they become an invoice.
- Estimate costs with the pricing calculator and monitor them with Microsoft Cost Management.
- Set budgets and alerts and allocate spending with tags for showback.
- Use Azure Advisor and the right support plan for your needs.
- Distinguish SLA, SLO and SLI and calculate a composite SLA from dependent components.
- Explain service credits, measurement windows and contractual exclusions.

## Prerequisites
- [Module 3: Azure Resource Hierarchy and Governance](./03-azure-resource-hierarchy-and-governance.md) for subscriptions, tags and billing scopes.
- [Module 5: Azure Compute Fundamentals](./05-azure-compute-fundamentals.md) for the pricing models you will compare.

## How Azure billing works
Billing is a pipeline that turns activity into money. Knowing each stage explains why some resources appear on an invoice and others do not.

- **Resource instance.** Every resource has a unique resource ID built from the subscription, resource group, provider and name. It is the unit that cost records are attributed to.
- **Meter.** A meter describes how a resource is charged, for example virtual machine hours for a specific size in a specific region, or gigabytes stored per month. Prices live on the meter, not on the resource type.
- **Usage record.** Each meter emits usage, aggregated daily into usage records that carry quantity, the meter and the resource instance.
- **Cost record.** Cost Management multiplies quantity by price, applies discounts, reservations, savings plans and credits, and produces retrievable cost records.
- **Invoice.** Billing scopes, such as billing accounts, invoice sections and subscriptions, roll the cost records into an invoice at the end of the billing period.

```mermaid
flowchart LR
    R["Resources"] --> M["Meters per resource type and region"]
    M --> U["Usage records, aggregated daily"]
    U --> C["Cost records with discounts applied"]
    C --> I["Invoice at the billing scope"]
    C --> CA["Cost analysis in the portal"]
    CA --> EX["Scheduled exports to a storage account"]
```

> [!NOTE]
> Meters are regional and size-specific, so the same virtual machine can have a different price in each region. This is why changing region or size changes the bill even when nothing else in the architecture changes.

## Estimating and analysing cost
Three tools cover the whole lifecycle of cost awareness.

- **Azure Pricing Calculator.** Build an estimate before you deploy by adding services, regions and quantities. Use it for design decisions and for the cost estimate you attach to a proposal.
- **Total cost of ownership comparison.** Historically Microsoft provided a separate calculator to compare an on-premises estate with Azure. Microsoft has been consolidating cost tooling, so verify current availability and use the pricing calculator for new estimates.
- **Microsoft Cost Management.** Observe actual spending after deployment through cost analysis views, budgets, alerts, exports and the Cost Management APIs. Every subscription, resource group and tag can be a view.

Cost analysis supports grouping and filtering by resource, resource group, subscription, service name, meter, tag and reservation. Exports run on a schedule and write cost files to a storage account, which is how finance teams ingest Azure cost into their own reporting.

```mermaid
timeline
    title A practical monthly cost rhythm
    section Start of month
        Review Advisor : Apply high impact cost recommendations
    section During the month
        Watch budgets : Investigate alerts and anomaly spikes
    section End of month
        Close the books : Check cost analysis against forecast
    section Next month
        Optimise commitments : Adjust reservations and savings plans
```

## Budgets, alerts and allocation
A budget in Cost Management is a spending threshold for a scope, such as a subscription or a resource group, with alerts that fire at percentages of the threshold. Budgets do not stop spending by themselves; they notify you, and an action group can trigger automation if you configure one.

- **Budget alerts** evaluate actual or forecast cost against the threshold and notify subscribers or action groups.
- **Credit alerts** warn when a monetary commitment or credit is nearly exhausted.
- **Anomaly detection** highlights unusual spending patterns where the feature is available in your agreement.

Tags are the practical way to allocate cost. If every resource carries `owner`, `environment` and `costCenter`, cost analysis can group by those values and produce a showback report that names the team responsible for each charge. Chargeback, where money actually moves between internal accounts, needs a stricter tagging policy and a data-quality review process.

```mermaid
stateDiagram-v2
    [*] --> Tracking
    Tracking --> Warning : Actual cost reaches the warning threshold
    Warning --> Critical : Actual or forecast cost reaches the critical threshold
    Critical --> ActionTriggered : Action group runs automation
    Warning --> Tracking : Cost falls back below the threshold
    ActionTriggered --> Closed : Review completed and documented
    Closed --> [*]
```

## Getting recommendations and support
Azure Advisor produces free, personalised recommendations across cost, reliability, security, operational excellence and performance. The cost category is where most beginners should start, because it points at idle resources, unused reservations, underutilised virtual machines and orphaned disks.

```mermaid
flowchart TD
    START["The bill is higher than expected"] --> Q1{"Are there idle or orphaned resources?"}
    Q1 -->|yes| D1["Delete unused disks, public IPs and idle virtual machines"]
    Q1 -->|no| Q2{"Is utilisation of virtual machines low?"}
    Q2 -->|yes| D2["Right-size or consolidate before committing"]
    Q2 -->|no| Q3{"Is usage steady and predictable?"}
    Q3 -->|yes| D3["Buy reserved instances or a savings plan"]
    Q3 -->|no| Q4{"Is the workload interruptible?"}
    Q4 -->|yes| D4["Use Spot capacity for the interruptible part"]
    Q4 -->|no| D5["Optimise data tiers and storage redundancy"]
    D3 --> CHECK["Re-check Advisor and cost analysis next month"]
    D4 --> CHECK
    D5 --> CHECK
```

Support is sold separately from Azure consumption. Basic support is free and includes billing and subscription assistance plus access to documentation and community channels. Paid plans such as Developer, Standard and Professional Direct add faster response targets, technical guidance and escalation paths, and enterprise agreements typically include a unified support arrangement. The right plan follows the criticality of the workload, not the size of the bill.

```mermaid
pie title Illustrative cost drivers for a small web workload
    "App Service plan" : 45
    "Database" : 30
    "Storage and egress" : 15
    "Monitoring and logs" : 10
```

## SLA, SLO and SLI
These three acronyms are frequently confused, so separate them clearly.

- **Service level indicator (SLI)** is a measurement, for example the percentage of requests that completed successfully within a latency target.
- **Service level objective (SLO)** is the internal target your team sets, for example 99.95% of requests succeed per month.
- **Service level agreement (SLA)** is the contractual commitment Microsoft publishes for a service, together with the remediation, usually a service credit, if the commitment is missed.

Each Azure SLA states the availability percentage, how downtime is measured, the measurement window, and the exclusions. Typical exclusions include scheduled maintenance, issues caused by your configuration or code, force majeure events, features in preview, and free or shared tiers. Credits must usually be requested through a support ticket within a defined period, and the credit is a percentage of the monthly fee for the affected service rather than compensation for lost revenue.

| Illustrative monthly uptime | Typical credit pattern for a 99.9% SLA | Downtime in a 30 day month |
| --- | --- | --- |
| Below 99.9% | 10% of the monthly service fee | More than about 43 minutes |
| Below 99.0% | 25% of the monthly service fee | More than about 7 hours |
| Below 95.0% | 100% of the monthly service fee | More than about 36 hours |

> [!WARNING]
> The table above illustrates a common structure. Every Azure service publishes its own SLA with its own thresholds, credit percentages and exclusions, so always read the specific SLA for the services you depend on.

## Composite SLA and dependencies
A solution is usually several services in a chain, and a chain is only as available as its weakest link. Multiply the individual SLAs to get the composite for a serial dependency.

A worked example: a web application served by App Service at 99.95% that calls Azure SQL Database at 99.99% over a synchronous dependency.

- Composite availability = 0.9995 × 0.9999 = 0.99940005, which is about 99.94%.
- Downtime in a 30 day month = 43,200 minutes × (1 − 0.9994) ≈ 26 minutes.

Now add redundancy instead of dependence. Two independent App Service instances each at 99.95%, behind a load balancer that fails over, give 1 − (1 − 0.9995)² = 0.99999975, which is about 99.9999%. Redundancy raises availability far more effectively than choosing a slightly better single component, which is why the availability design in [Module 2](./02-azure-global-infrastructure.md) matters more than the last decimal place of one service's SLA.

```mermaid
flowchart TD
    subgraph users["Client path"]
        U["Users"] --> FD["Azure Front Door 99.99%"]
    end
    subgraph app["Application tier, serial dependencies"]
        FD --> AG["Application Gateway 99.95%"]
        AG --> AS["App Service 99.95%"]
        AS --> DB["Azure SQL Database 99.99%"]
    end
    subgraph calc["Composite calculation"]
        C1["Front Door 0.9999"] --> C2["Gateway 0.9995"]
        C2 --> C3["App Service 0.9995"]
        C3 --> C4["SQL 0.9999"]
        C4 --> C5["Composite about 99.87%"]
    end
```

```mermaid
sequenceDiagram
    participant D as Developer
    participant CM as Microsoft Cost Management
    participant AG as Action group
    participant T as Team channel
    D->>CM: Create a budget of a chosen amount with alerts
    CM->>CM: Evaluate actual and forecast cost daily
    CM->>AG: Trigger alert at the threshold percentage
    AG->>T: Post a notification with the current spend
    T->>D: Someone investigates the largest cost increase
    Note over D,T: Budgets notify, they do not stop spending
```

## Hands-on lab: set a budget and inspect cost data
This lab uses read-only queries plus a budget, and creates no billable resources.

```bash
# What am I currently using and paying for?
az consumption usage list --top 10 -o table

# Query month-to-date cost with the Cost Management API
az costmanagement query --type ActualCost --timeframe MonthToDate \
  --scope "/subscriptions/<subscription-id>" \
  --dataset-aggregation '{"totalCost":{"name":"PreTaxCost","function":"Sum"}}' -o table

# Create a budget with alerts at 80 and 100 percent of the amount
az consumption budget create --budget-name budget-lab \
  --amount 20 --time-grain Monthly \
  --category Cost --start-date 2026-01-01 --end-date 2026-12-31 \
  --resource-group rg-cost-demo

# See what Advisor suggests for cost
az advisor recommendation list --category Cost -o table
```

Expected outcome: the usage list shows recent meter consumption, the cost query returns a total for the current month, the budget appears under Microsoft Cost Management, and Advisor returns cost recommendations such as shutting down idle resources. What just happened: usage records were aggregated into cost records, the budget attached a threshold and notification to a scope, and Advisor evaluated resource telemetry against Microsoft's cost rules.

Cleanup: `az consumption budget delete --budget-name budget-lab --resource-group rg-cost-demo`.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Estimate before deploying | Design decisions are cheaper to change than invoices | Use the pricing calculator and record assumptions in the design |
| Set budgets on every scope | Alerts surface drift early | Create subscription and resource group budgets with two thresholds |
| Tag for allocation, not decoration | Untagged cost cannot be charged to anyone | Require `owner`, `environment` and `costCenter` and report by them |
| Right-size before committing | Reservations on the wrong size lock in waste | Review utilisation for weeks, then reserve |
| Design for availability, not the SLA number | Serial dependencies multiply failure probability | Add redundancy where the composite target falls short |
| Read the exclusions in each SLA | Credits are narrower than expectations | Track the SLA of every dependency and document accepted gaps |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Bill rises after adding a downstream service | Composite SLA and cost both changed | Recalculate availability and re-check the cost estimate for the new tier |
| Budget alert never fired | Alert thresholds or recipients not configured | Add actual and forecast thresholds with a real action group |
| Reservation shows no savings | Reserved region or size does not match deployed resources | Exchange or refund the reservation, then re-scope it |
| Cost analysis shows one large untagged group | Tagging policy not enforced | Enforce required tags with Azure Policy and backfill existing resources |
| Service credit request rejected | Downtime fell in an excluded category or was reported late | Log incidents promptly and check exclusions before filing |
| Availability target missed despite 99.99% services | Serial dependency chain with no redundancy | Introduce redundancy at the weakest link in the chain |

## Knowledge check
1. **Q:** What is a meter in Azure billing? **A:** The unit that describes how a resource is charged, including the price, for a specific resource type in a specific region.
2. **Q:** Does a budget stop spending when it is exceeded? **A:** No, it notifies; automation must be configured through an action group if you want a response.
3. **Q:** What is the difference between SLA, SLO and SLI? **A:** An SLI is a measurement, an SLO is your internal target, and an SLA is the contract with remediation.
4. **Q:** What is the composite SLA of 99.9% and 99.95% in series? **A:** 0.999 × 0.9995 = 0.9985005, about 99.85%.
5. **Q:** Why does redundancy often beat choosing a better single component? **A:** In parallel, availability is 1 − (1 − a)(1 − b), so two mediocre components can exceed one excellent component unavailable to fail over.

## Further reading
- [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/)
- [Azure pricing overview](https://azure.microsoft.com/en-us/pricing/)
- [What is Microsoft Cost Management?](https://learn.microsoft.com/en-us/azure/cost-management-billing/cost-management-billing-overview)
- [Create and manage budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
- [Azure Advisor overview](https://learn.microsoft.com/en-us/azure/advisor/advisor-overview)
- [Azure support plans](https://azure.microsoft.com/en-us/support/plans)
- [Service level agreements for Microsoft online services](https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services)

## Next steps
- [Next: Hands-On: Your First Azure Deployment](./10-hands-on-first-azure-deployment.md)
