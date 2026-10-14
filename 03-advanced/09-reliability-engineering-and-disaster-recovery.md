# Reliability Engineering and Disaster Recovery

> Define reliability in numbers, spend the error budget deliberately, and prove that recovery works before you need it.

Reliability engineering turns vague promises about availability into measurable objectives, budgets and alerting that reflects user experience rather than component health. Disaster recovery is the same discipline applied to catastrophic loss, where the decisions are about RTO, RPO and how much money a shorter outage is worth. This module covers service level vocabulary and burn-rate alerting, incident management, DR strategy selection with per-service replication behaviour, failover orchestration, chaos engineering and game days, capacity limits, and a runbook template you can adopt directly.

## Learning objectives
- Define SLIs, SLOs, SLAs and error budgets for a workload, and alert on burn rate rather than raw thresholds.
- Run incident response with defined severities, roles, communication and blameless postmortems, integrated with Azure Service Health and Resource Health.
- Select a DR strategy from backup and restore, pilot light, warm standby and multi-site active-active using RTO, RPO and cost.
- Describe the replication and failover behaviour of core data services including Storage, Azure SQL, Cosmos DB, Azure Files, Event Hubs and multi-region AKS.
- Orchestrate failover with Front Door or Traffic Manager, health probes and realistic DNS TTL expectations.
- Validate readiness with Azure Chaos Studio experiments, DR game days, capacity planning and a written runbook.

## Prerequisites
- [Module 9: Resilience, scalability and reliability patterns](../02-intermediate/09-resilience-scalability-and-reliability-patterns.md) for retry, circuit breaker and queue-based load levelling fundamentals.
- [Module 2: Enterprise networking and hybrid connectivity](./02-enterprise-networking-and-hybrid-connectivity.md) for the DNS and routing behaviour that determines how fast a failover actually takes effect.
- [Module 3: Kubernetes on Azure with AKS](./03-kubernetes-on-azure-aks.md) for multi-region cluster patterns and node pool resilience.
- [Module 4: Serverless and event-driven architecture](./04-serverless-and-event-driven-architecture.md) for messaging durability and replay semantics used in DR designs.
- Access to a workload with health checks, telemetry and at least one non-production environment suitable for fault injection.

## Reliability vocabulary applied to Azure
An SLI is a measurement of user-relevant behaviour, an SLO is the target for that measurement, an SLA is a contractual commitment with financial consequences, and the error budget is the difference between perfect reliability and the SLO. Budgets convert reliability into a decision-making tool: if the budget is healthy, ship; if it is exhausted, stop feature work and fix reliability.

```mermaid
flowchart TD
    SLI["SLI: proportion of successful requests under the latency threshold"] --> SLO["SLO: 99.9 percent over 28 days"]
    SLO --> BUDGET["Error budget: 0.1 percent of requests in the window"]
    BUDGET --> FAST["Fast burn alert: 14.4 times burn over one hour"]
    BUDGET --> SLOW["Slow burn alert: 6 times burn over six hours"]
    FAST --> PAGE["Page the on-call engineer"]
    SLOW --> TICKET["Create a ticket for business hours"]
    PAGE --> ACTION{"Is the budget exhausted?"}
    ACTION -->|Yes| FREEZE["Freeze feature releases and fix reliability"]
    ACTION -->|No| SHIP["Continue delivery with monitoring"]
    TICKET --> REVIEW["Review at the weekly reliability meeting"]
```

Choose SLIs that match the workload: availability for request-driven APIs, latency at the 95th percentile for interactive services, freshness for data pipelines, and correctness for financial calculations. Define each with an explicit measurement source and denominator, because a poorly specified SLI produces endless arguments instead of action.

```kusto
let window = 28d;
let sli_requests = requests
| where timestamp > ago(1h)
| summarize Total = count(), Failed = countif(success == false or resultCode >= 500);
sli_requests
| extend BurnRate = (todouble(Failed) / todouble(MaxOf(Total, 1))) / (0.001)
| project Total, Failed, BurnRate
```

| Burn severity | Detection pattern | Action |
| --- | --- | --- |
| 14.4x burn over 1 hour | 2 percent of the 28-day budget consumed in an hour | Page immediately |
| 6x burn over 6 hours | 5 percent of budget consumed in six hours | Page during business hours at minimum |
| 3x burn over 1 day | 10 percent of budget in a day | Ticket with an owner |
| 1x burn over 3 days | On track to exhaust the budget | Review at the reliability meeting |

## Incident management and platform signals
Severity definitions should be tied to user impact, not to internal politics: a severity one is a total or major outage for customers, severity two is significant degradation or loss of a critical internal function, severity three is limited impact with a workaround, and severity four is a defect recorded for normal triage. Every incident needs a named incident commander, a communications lead, a technical lead for each workstream and a scribe, even if one person wears several hats in a small team.

```mermaid
sequenceDiagram
    participant Mon as Monitoring and alerts
    participant On as On-call engineer
    participant IC as Incident commander
    participant Comms as Communications lead
    participant Azure as Azure Service Health
    participant Post as Postmortem owner
    Mon->>On: Burn rate alert with dashboard link
    On->>Azure: Check Service Health and Resource Health
    Azure-->>On: Platform incident or healthy resource diagnosis
    On->>IC: Declare severity and open the incident channel
    IC->>Comms: Publish customer facing status update
    IC->>On: Direct mitigations and containment
    On-->>IC: Report mitigation result and residual risk
    IC->>Post: Schedule blameless postmortem within five days
    Post-->>IC: Actions with owners, dates and verification
```

Postmortems are blameless and action-oriented: capture the timeline from telemetry rather than memory, identify contributing conditions rather than a single culprit, and track actions in the same backlog as feature work with named owners.

## DR strategy selection
RTO is how long an outage may last and RPO is how much data may be lost. Both are business decisions with cost attached, and the cheapest strategy that meets both is almost always correct.

```mermaid
quadrantChart
    title Disaster recovery strategies
    x-axis Recovery time objective slow --> Recovery time objective fast
    y-axis Recovery point objective loose --> Recovery point objective tight
    quadrant-1 Fast recovery with minimal data loss
    quadrant-2 Fast recovery with some tolerated data loss
    quadrant-3 Slow recovery with some tolerated data loss
    quadrant-4 Slow recovery with minimal data loss
    "Backup and restore": [0.15, 0.2]
    "Pilot light": [0.45, 0.4]
    "Warm standby": [0.65, 0.7]
    "Multi site active active": [0.95, 0.9]
```

| Strategy | RTO typical | RPO typical | Cost profile | Considerations |
| --- | --- | --- | --- | --- |
| Backup and restore | Hours to days | Hours | Lowest, pay for backup storage only | Restore time dominates; test restores, not backups |
| Pilot light | Tens of minutes to hours | Minutes | Low, core services pre-provisioned but scaled down | Data replication runs continuously, compute starts on demand |
| Warm standby | Minutes | Near zero | Medium, duplicate scaled-down production | Failover is mostly scaling and switching traffic |
| Multi-site active-active | Seconds to minutes | Zero or near zero | Highest, full capacity in more than one region | Requires data conflict resolution and idempotent writes |

> [!WARNING]
> DR targets that are never tested are marketing, not engineering. A scheduled restore or failover exercise with a measured duration is the only evidence that an RTO is achievable.

## Data replication per service
Replication behaviour determines what is possible, and each service's guarantee differs.

| Service | Replication option | Failover behaviour | Design note |
| --- | --- | --- | --- |
| Azure Storage | LRS, ZRS, GRS, GZRS, RA-GRS, RA-GZRS | Read from the secondary endpoint is always possible with RA options; account failover promotes the secondary | Geo failover may lose the last writes because replication is asynchronous |
| Azure SQL Database | Zone redundancy, auto-failover groups, active geo-replication | Failover group listener endpoint redirects connections automatically | Endpoint stays stable, so applications need no connection string change |
| Azure SQL Managed Instance | Auto-failover groups, instance failover groups with geo-secondary | Same listener model across regions | Secondary is readable for reporting with limits |
| Cosmos DB | Multi-region writes, single-region writes with multiple read regions | Manual or automatic failover per region priority | Consistency level determines staleness and conflict behaviour |
| Azure Files | ZRS, GRS, geo-redundant with failover, Azure File Sync | Account failover promotes the secondary; File Sync supports hierarchical restore | SMB clients must reconnect to the promoted endpoint |
| Event Hubs | Zone redundant in-region, geo-disaster recovery aliases | Metadata failover to the paired namespace | Unconsumed events are not recovered; producers must retarget the alias |
| AKS | Multi-region clusters with GitOps, zone redundancy via node pools | Traffic switched by Front Door or Traffic Manager | Cluster state lives in Git; data services fail over independently |

```mermaid
flowchart LR
    APP["Multi-region application"] --> FD["Azure Front Door with health probes"]
    FD --> R1["Primary region: App Service and AKS"]
    FD --> R2["Secondary region: scaled warm standby"]
    R1 --> SQL1["Azure SQL failover group primary"]
    R2 --> SQL2["Azure SQL failover group secondary"]
    SQL1 -->|asynchronous replication| SQL2
    R1 --> COSMOS1["Cosmos DB write region"]
    R2 --> COSMOS2["Cosmos DB read region"]
    R1 --> ST1["Storage account with RA-GZRS"]
    ST1 -->|geo replication| ST2["Secondary region endpoint"]
    R2 --> ST2
    R1 --> KV["Key Vault in the primary region"]
    R2 --> KV2["Key Vault replicated or recreated by automation"]
```

## Failover orchestration
Global entry points make or break failover. Front Door provides anycast entry, layer 7 health probes, path-based routing and fast failover; Traffic Manager provides DNS-based routing with several methods, including priority and performance. The difference matters: Front Door reroutes established clients quickly because the address is anycast, while Traffic Manager depends on DNS resolution and client cache expiry.

```mermaid
stateDiagram-v2
    [*] --> Healthy
    state "Primary region healthy" as Healthy
    state "Degraded and probe failures detected" as Degraded
    state "Failover in progress" as Failover
    state "Secondary serving traffic" as Secondary
    state "Failback under review" as Failback
    Healthy --> Degraded: probe failures or health signal regression
    Degraded --> Failover: thresholds breached
    Failover --> Secondary: traffic switched and verified
    Secondary --> Failback: primary restored and validated
    Failback --> Healthy: phased traffic return
```

DNS TTLs are part of the RTO calculation. A 60 second TTL does not fail clients over in 60 seconds if resolvers cache for longer, so validate with real clients and consider keeping a stable global endpoint in front of both regions. Health probes must target a meaningful endpoint, not a static file, or they will keep serving a region whose dependencies are gone.

## Chaos engineering and game days
Chaos engineering verifies resilience assumptions by injecting controlled faults and comparing observed behaviour with a steady-state hypothesis.

```mermaid
flowchart TD
    HYP["Steady state hypothesis: error rate stays under one percent"] --> EXP["Experiment: inject fault into a zone or dependency"]
    EXP --> MON["Observe telemetry and user impact during the fault"]
    MON --> CMP{"Hypothesis holds?"}
    CMP -->|Yes| LEARN["Record confidence and increase scope gradually"]
    CMP -->|No| FIND["Finding: resilience gap identified"]
    FIND --> BACKLOG["Remediation backlog item with owner and verification test"]
    LEARN --> EXP
    BACKLOG --> VERIFY["Re-run the experiment to verify the fix"]
    VERIFY --> HYP
```

Azure Chaos Studio supplies faults across compute, network and platform targets, from killing a VM process to injecting latency on a dependency. Start in a non-production environment, define blast radius and stop conditions explicitly, and always have a documented abort procedure. Run the experiment after the game day so the fix is verified rather than assumed.

```mermaid
gantt
    title Quarterly disaster recovery game day
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m-%d
    section Preparation
        Define scope and stop conditions :a1, 2026-03-02, 5d
        Notify stakeholders and freeze changes :a2, after a1, 2d
    section Execution
        Restore from backup into an isolated scope :b1, 2026-03-10, 1d
        Fail over the database and validate data :b2, 2026-03-11, 1d
        Fail over traffic with Front Door :b3, 2026-03-12, 1d
    section Review
        Measure actual RTO and RPO :c1, after b3, 2d
        Record findings and remediation actions :c2, after c1, 3d
```

## Capacity planning, quotas and limits
Availability problems are frequently quota problems. Subscription and regional vCPU quotas, public IP limits, per-service throughput ceilings, storage account egress and ExpressRoute circuit bandwidth all cap what a failover can absorb, and a standby region that cannot scale into the traffic it inherits fails at the worst moment.

- Inventory quotas per subscription and region, and keep headroom for the full production load plus failure absorption.
- Test scale-out to the target capacity in the standby region rather than assuming it will work.
- Watch platform limits such as connections per App Service plan and partitions per Event Hubs hub.
- Track consumption with Azure Monitor and Cost Management, and raise support requests for quota increases well before they are needed.
- Add capacity review to the change process for anything that changes the traffic profile.

```bash
az vm list-usage --location westeurope -o table
az quota list --scope "/subscriptions/<subscription-id>/providers/Microsoft.Compute/locations/westeurope" -o table
az monitor action-group create --name ag-contoso-oncall --resource-group rg-contoso-ops --short-name contoso
```

## Runbook template
```markdown
# Runbook: <service name> failover to the secondary region
## When to use
Trigger conditions, for example primary region degradation confirmed by Service Health for more than 10 minutes.
## Preconditions
Access role required, break-glass procedure, and change record reference.
## Impact
Expected user impact, expected duration, and communication channel.
## Steps
1. Verify the fault is not transient, with the specific dashboard and query links.
2. Notify stakeholders using the template on the status page.
3. Execute the failover commands in order, with expected output for each.
4. Validate the secondary using the smoke test suite and the data consistency check.
5. Record the failover timestamp, measured RTO and measured data loss against RPO.
## Rollback
Exact steps to return traffic to the primary and the conditions that make rollback unsafe.
## Verification
Smoke tests, dashboard panels, alert silence and data reconciliation queries.
## Follow-up
Postmortem link, action owners and rehearsal date for the next game day.
```

## Hands-on lab: an SLO, a burn-rate alert and a rehearsed failover
Instrument a workload, alert on the right signal, and prove a failover.

**Phase 1 — Define the SLI and SLO.** Choose availability for an API, implement a request-level SLI in Application Insights, and document the SLO and error budget. Expected outcome: a query returning total, failed and success ratio over a rolling window.

**Phase 2 — Alert on burn rate.** Create two alert rules using the multi-window burn-rate pattern above, and route the fast burn alert to an action group that pages on-call. Expected outcome: a deliberately injected failure rate triggers the page within minutes.

**Phase 3 — Prepare the standby.** Deploy the workload into a secondary region with a scaled-down App Service plan, an Azure SQL failover group, and the same container image digest used in production. Expected outcome: both regions resolve the same artefact version with no manual configuration drift.

**Phase 4 — Rehearse failover.** Add both regions to Front Door with health probes, then stop the primary app and time the failover.

```bash
az afd endpoint show --profile-name afd-contoso --resource-group rg-contoso-global --endpoint-name api -o table
az webapp stop --name app-contoso-primary --resource-group rg-contoso-primary
az sql failover-group show --name fog-contoso --resource-group rg-contoso-data --server sql-contoso-primary -o table
```
Expected outcome: traffic serves from the secondary within the measured RTO, and the failover group reports the new primary role.

**Phase 5 — Measure and record.** Capture actual RTO and RPO, compare against the design target, and record the delta in the postmortem template. Expected outcome: a documented gap with an owner.

**Phase 6 — Inject chaos.** Create a Chaos Studio experiment that injects network latency to a dependency, verify the service degrades gracefully rather than failing, and add a remediation action if it does not. Expected outcome: the steady-state hypothesis either holds or produces a tracked action.

**Phase 7 — Restore and validate.** Fail back during a low-traffic window, confirm data reconciliation between regions, and schedule the next game day. Expected outcome: the primary serves traffic and the next rehearsal is on the calendar.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Alert on burn rate, not just thresholds | Symptom alerts catch user-visible pain earlier | Multi-window burn-rate rules with a fast page and slow ticket |
| Tie severity to user impact | Severity inflation destroys trust in pages | Publish severity definitions with examples |
| Test restores, not backups | A backup that cannot be restored is not a backup | Quarterly restore into an isolated scope with timing recorded |
| Keep a stable global endpoint | Client DNS caching lengthens real failover | Front Door or Traffic Manager in front of regional endpoints |
| Rehearse failover on a schedule | Untested recovery paths fail on first use | Game days with stop conditions and recorded RTO |
| Reserve capacity for failover | Standby regions must absorb full load | Quota headroom reviews and scale-out tests |
| Automate the runbook | Humans under pressure make mistakes | Scripted steps with validation output, runbook tested in the game day |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Failover takes far longer than designed | DNS TTL and resolver caching not accounted for | Use an anycast global entry point and validate with real clients |
| Data loss exceeds RPO after failover | Asynchronous replication lag not measured | Monitor replication lag and set RPO from measured behaviour |
| Standby cannot handle production load | Quota or SKU ceiling in the secondary region | Increase quota and test scale-out before the incident |
| Alerts fire constantly and get ignored | Alerts on component metrics instead of user experience | Redefine SLIs and alert on burn rate |
| Postmortem actions never complete | No owner or verification test | Track actions in the delivery backlog with a verification experiment |
| Chaos experiment damages production | Blast radius and stop conditions missing | Start in non-production, define abort criteria, add approvals |
| Same incident recurs | Root cause documented but not engineered out | Add a regression test or guard rail and verify it in the next game day |

## Knowledge check
1. **Q:** Why is burn-rate alerting preferred over a simple error threshold?  **A:** It measures how fast the error budget is being consumed relative to the SLO, so it distinguishes a brief spike from a sustained trend that will exhaust the budget.
2. **Q:** What is the main trade-off between warm standby and multi-site active-active?  **A:** Active-active costs full capacity in more than one region and requires conflict resolution, while warm standby costs less but takes longer to reach full traffic handling.
3. **Q:** Why does an Azure SQL failover group simplify DR?  **A:** It exposes a listener endpoint that stays constant across failover, so applications do not need connection string changes during an incident.
4. **Q:** Why is Event Hubs geo-disaster recovery insufficient on its own for zero data loss?  **A:** It replicates metadata only, so unconsumed events in the old namespace are not recovered after failover.
5. **Q:** Why must chaos experiments define stop conditions before execution?  **A:** Without explicit abort criteria and blast-radius limits, an experiment can escalate from a controlled test into a real outage.

## Further reading
- [Azure Well-Architected reliability pillar](https://learn.microsoft.com/azure/well-architected/reliability/)
- [Azure SQL auto-failover groups](https://learn.microsoft.com/azure/azure-sql/database/auto-failover-group-sql-db)
- [Cosmos DB multi-region distribution](https://learn.microsoft.com/azure/cosmos-db/distribute-data-globally)
- [Azure Front Door health probes](https://learn.microsoft.com/azure/frontdoor/health-probes)
- [Azure Chaos Studio](https://learn.microsoft.com/azure/chaos-studio/chaos-studio-overview)
- [Azure Storage redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy)

## Next steps
- [Next: Hands-on platform and pipeline](./10-hands-on-platform-and-pipeline.md)
- [Later: Operational excellence and SRE at scale](../04-expert/09-operational-excellence-and-sre-at-scale.md)
