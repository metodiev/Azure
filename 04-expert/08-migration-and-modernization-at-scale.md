# Migration and Modernization at Scale

> A migration programme is a factory: the value comes from repeatable throughput, not from a perfect plan for every workload.

Enterprises rarely migrate because the cloud is cheaper per virtual machine; they migrate for agility, resilience, licence exits, data centre obligations or the end of support on a platform. This module covers the business case, discovery and assessment, readiness, the wave and factory operating model, patterns per workload type, data and identity migration, mainframe options, application modernization patterns, cutover and hypercare, post-migration optimisation, and the failure modes that stall programmes.

## Learning objectives
- Build a migration business case from total cost of ownership plus business value rather than cost alone.
- Run discovery and assessment with Azure Migrate, dependency mapping and a defensible 7R classification.
- Prepare readiness prerequisites across landing zones, governance, connectivity and identity before wave one.
- Operate a migration factory with waves, burn-down metrics, a team structure and automated tooling.
- Choose migration and modernization patterns per workload type with an explicit effort and value comparison.
- Execute cutover with a runbook, rollback plan and hypercare, then optimise and decommission.

## Prerequisites
- [Enterprise Landing Zones and Governance at Scale](./01-enterprise-landing-zones-and-governance-at-scale.md) for the target platform and subscription vending.
- [Architecture Design Methodology and the Well-Architected Framework](./02-architecture-design-methodology-and-well-architected.md) for assessment discipline and decision records.
- [Cost Optimization and FinOps](./05-cost-optimization-and-finops.md) for the financial model and post-migration optimisation.
- An inventory of the existing estate, including business criticality and support status.
- [Enterprise Networking and Hybrid Connectivity](../03-advanced/02-enterprise-networking-and-hybrid-connectivity.md) for the connectivity prerequisites of bulk data transfer.

## Migration drivers and the business case
```mermaid
flowchart LR
    D1["Cost drivers<br/>data centre exit, licence renewal"] --> BC["Business case"]
    D2["Risk drivers<br/>Legacy platform exposure and resilience gaps"] --> BC
    D3["Value drivers<br/>time to market, elasticity, data platforms"] --> BC
    BC --> TCO["Total cost of ownership model<br/>run, change, exit, transition"]
    TCO --> INV["Investment and funding approval"]
    INV --> WAVES["Wave plan and factory operating model"]
    WAVES --> MEASURE["Value tracking per wave"]
    MEASURE --> BC
```

| Value category | How it is quantified | Common mistake |
| --- | --- | --- |
| Run cost | Infrastructure, licences, support, facilities, energy, staff | Comparing only infrastructure rates and ignoring change and exit costs |
| Agility | Lead time for new environments and releases | Claiming agility without measuring the baseline |
| Resilience | Reduced recovery objectives, tested DR | Assuming provider redundancy delivers application resilience |
| Risk retirement | End-of-support exposure, single-site risk, audit findings | Leaving risk retirement out, which weakens non-cost arguments |
| Transition cost | Migration effort, dual running, skills, exit fees | Underestimating dual running and hypercare duration |

> [!IMPORTANT]
> Publish the business case with a value-tracking plan per wave. Programmes that cannot demonstrate value by wave three lose funding before the hardest workloads move.

## Discovery and assessment
```mermaid
flowchart TD
    A0["Application inventory"] --> A1["Technical discovery<br/>servers, dependencies, versions"]
    A1 --> A2{"Dependencies fully mapped and tolerable?"}
    A2 -->|"no"| A3["Extended dependency mapping and application owner interview"]
    A2 -->|"yes"| A4{"Vendor support and re-platforming option available?"}
    A4 -->|"yes, SaaS or PaaS fit"| R1["Repurchase or replatform"]
    A4 -->|"no"| A5{"Business value justifies change?"}
    A5 -->|"no"| R2["Rehost with right-sizing"]
    A5 -->|"yes"| A6{"Is the codebase maintainable?"}
    A6 -->|"yes"| R3["Refactor in place, then replatform"]
    A6 -->|"no"| R4["Rebuild or replace with exit plan"]
    R2 --> A7["Retain or retire the remainder"]
    R1 --> A7
    R3 --> A7
    R4 --> A7
```

| 7R option | When it is right | Effort and value profile |
| --- | --- | --- |
| Retire | Application is unused or duplicated | Highest value, near-zero effort |
| Retain | Regulatory or technical blocker with a documented review date | No value soon, avoids forcing a bad move |
| Rehost | Legacy dependency or urgent data centre exit | Low effort, modest value, technical debt retained |
| Relocate | VMware estate moving with minimal change | Low effort where platform compatibility allows |
| Replatform | Managed database or container target with bounded change | Medium effort, strong run-cost and resilience value |
| Refactor | Code change to unlock scalability or remove dependency | High effort, highest long-term value |
| Repurchase | Commercial SaaS replaces the function | Medium effort, value depends on fit and data migration |
| Rebuild or replace | Application is end of life or business model changes | Highest effort and risk, justified only by strategy |

Assessment quality determines programme credibility: reconcile discovery data with application owners, validate dependency maps against real traffic rather than documentation, size for actual utilisation instead of allocated capacity, and record the classification decision as a decision record so it can be revisited.

## Readiness: the prerequisites before wave one
- Landing zone and subscription vending in place, with networking, DNS, policy and logging working for at least one pilot workload.
- Connectivity sized and redundant: ExpressRoute or VPN with bandwidth validated against bulk data transfer, not against average business traffic.
- Identity bridging designed before the first server moves, because hybrid identity problems appear as application authentication incidents.
- Governance exceptions ready for the workloads that cannot comply on day one, each with an expiry and a remediation plan.
- Operational readiness: monitoring, backup, patching and runbooks exist for migrated workloads, or they become unmanaged on arrival.

## The migration factory and wave planning
```mermaid
flowchart LR
    subgraph PLAN["Plan"]
        INV["Assessment backlog"]
        WAVE["Wave definition<br/>grouped by dependency and risk"]
    end
    subgraph BUILD["Factory"]
        ASSESS["Assessment team"]
        LAND["Landing and networking"]
        MIG["Migration engineers"]
        VER["Verification and testing"]
        CUT["Cutover and hypercare"]
    end
    subgraph RUN["Run"]
        OPS["Operations handover"]
        OPT["Optimisation and decommission"]
    end
    INV --> WAVE
    WAVE --> ASSESS
    ASSESS --> LAND
    LAND --> MIG
    MIG --> VER
    VER --> CUT
    CUT --> OPS
    OPS --> OPT
    OPT -->|"lessons feed the next wave"| WAVE
```

```mermaid
gantt
    title Migration programme waves
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m
    section Foundation
        Landing zone and connectivity :f1, 2026-01-05, 60d
        Pilot wave 0 low risk workloads :f2, 2026-03-06, 30d
    section Waves
        Wave 1 internal applications :w1, 2026-04-06, 60d
        Wave 2 line of business systems :w2, 2026-06-05, 75d
        Wave 3 data platforms :w3, 2026-08-19, 60d
        Wave 4 critical and regulated systems :w4, 2026-10-18, 90d
    section Close
        Hypercare and optimisation :c1, 2026-10-18, 120d
        Decommission source estate :c2, 2027-02-15, 90d
```

Wave design rules: group by dependency and application boundary rather than by server, put a low-risk pilot first to prove the factory and the landing zone, keep waves small enough that an individual failure cannot consume the whole schedule, and define burn-down metrics such as workloads assessed per week, migrated per week and open blockers by age. Track blockers by system of record; the top ten blocker causes are the programme's real backlog.

## Patterns per workload type
| Workload type | Preferred pattern | Effort versus value |
| --- | --- | --- |
| Static or simple websites | Replatform to App Service or Static Web Apps | Low effort, immediate value from managed platform |
| Web applications with sessions | Replatform with managed database and distributed cache | Medium effort, removes scaling ceiling and patching load |
| Custom internal line-of-business systems | Rehost first, refactor in a later funded phase | Low effort now, value deferred but risk reduced early |
| Commercial packaged software | Vendor-supported deployment per their cloud guidance, or repurchase as SaaS | Effort driven by vendor; validate licensing early |
| Containerised microservices | Replatform to AKS with IaC and GitOps | High effort, high value in delivery speed and density |
| Batch and integration jobs | Replatform to scheduled services, Logic Apps or Functions | Medium effort, value from elasticity and no server patching |
| Relational databases | Managed database with minimal change, then modernise | Medium effort, large value from patching, backups and HA |
| Analytics and data warehouse | Rebuild on Fabric or a modern data platform | High effort, high value; migration-only approaches rarely pay |
| SAP and large ERP | Platform-certified deployment on Azure with sizing validated by the vendor | Very high effort and cost; treat as its own programme |
| Mainframe workloads | Selective modernisation with partner conversion or emulation | Highest effort; migrate only the components with business value |

## Data migration
```mermaid
sequenceDiagram
    participant SRC as Source database
    participant DMS as Azure Database Migration Service
    participant TGT as Target managed database
    participant APP as Application
    participant BUS as Business validation
    SRC->>TGT: Continuous sync after initial seed with online migration
    TGT->>BUS: Row counts, checksums and business totals verified
    BUS-->>APP: Approval to schedule cutover window
    APP->>SRC: Enter read-only maintenance mode
    DMS->>TGT: Final sync and lag verification
    APP->>TGT: Switch connection strings and validate
    TGT-->>BUS: Post-cutover reconciliation report
```

| Scenario | Approach | Notes |
| --- | --- | --- |
| Small downtime tolerance | Online migration with continuous sync | Requires network path and enough bandwidth for seed plus change rate |
| Large downtime tolerance | Offline backup and restore | Simpler, needs a defined outage window |
| Very large volumes or slow links | Azure Data Box for the initial seed, then incremental sync | Offline seed plus online catch-up |
| Heterogeneous engines | Assessment tooling plus schema and stored procedure conversion | Expect manual work in procedures, collations and data types |
| Analytics data | Parallel load and rebuild | Rebuild beats migrating partitioned warehouses row by row |

Validation is not row counts alone: reconcile business totals, compare sample result sets for critical queries, validate referential integrity and check that collations, time zones and NULL semantics behave identically.

## Identity migration
- Extend the directory before moving workloads: Entra Connect or cloud sync for directory objects, password hash sync as the resilience baseline, and Conditional Access tested against real applications.
- Kerberos-dependent applications need explicit design: either keep domain controllers as Azure virtual machines, use Entra Domain Services, or re-architect the authentication path; pretending the dependency does not exist is the most common cause of stalled cutovers.
- Plan DNS cutover as a first-class migration activity with split-horizon zones, record-level time-to-live reduction in advance, and a rollback path that restores the previous resolution.
- Watch application authentication dependencies: service accounts, certificate-based authentication, SQL logins and hard-coded connection strings must be inventoried and re-pointed as part of the wave.

## Mainframe and midrange modernization
| Option | When to choose | Risk profile |
| --- | --- | --- |
| Rehost to emulation on Azure | Need to exit the data centre while preserving behaviour | Low change risk, licence and performance validation required |
| Automated code conversion with a partner | COBOL or RPG estate with business value, and code that must be maintained | Medium risk, requires a strong test harness and business involvement |
| Strangler fig on .NET or Java | Functionality can be peeled off in slices with clear interfaces | Lower risk per slice, needs an integration layer and dual running |
| CICS and IMS patterns | Transactional subsystems with clear boundaries | Requires expertise; model transactions as services with idempotent semantics |
| Replace with packaged software | Functionality is commodity and the vendor covers it | Depends on fit gap and data migration quality |

Whatever the option, the test suite is the asset: without a behavioural test harness, conversions and rewrites cannot be validated, and the programme stalls at the first regression.

## Application modernization patterns
```mermaid
stateDiagram-v2
    [*] --> LegacyOnly
    LegacyOnly --> Coexist: Facade and routing layer introduced
    Coexist --> MostlyNew: Functionality incrementally replaced
    MostlyNew --> LegacyRetired: Last slice migrated and decommissioned
    LegacyRetired --> [*]
```

```mermaid
flowchart LR
    LEG["Legacy system"] --> ACL["Anti-corruption layer<br/>translate models and contracts"]
    ACL --> NEW["Modern services"]
    EB["Event interception<br/>capture changes without touching code"] --> NEW
    BB["Branch by abstraction<br/>swap implementations behind an interface"] --> NEW
    NEW --> FACADE["Facade keeps the journey intact for callers"]
    LEG --> FACADE
```

| Pattern | Use when | Cost to accept |
| --- | --- | --- |
| Strangler fig | Legacy can be sliced along functional boundaries | Dual running, routing complexity |
| Anti-corruption layer | Legacy and modern models differ materially | Translation maintenance, mapping tests |
| Event interception | Changing legacy code is too expensive or risky | Event ordering, exactly-once expectations |
| Branch by abstraction | Same codebase is progressively modernised | Temporary abstraction debt to remove later |

## Cutover, rollback and hypercare
```mermaid
timeline
    title Cutover timeline for a tier 1 workload
    section T minus 7 days
        Read-only rehearsal and dependency freeze : Business sign-off on runbook
    section T minus 1 day
        Final backup and rollback readiness check : On-call and vendor bridges staffed
    section Cutover window
        Maintenance mode and final sync : Smoke tests : Traffic switch
    section T plus 1 day
        Hypercare begins : Business validation completed
    section T plus 14 days
        Hypercare exit review and decommission approval
```

A cutover runbook contains: named roles and contact paths, a precise ordered task list with expected durations, verification steps with expected output, decision points with defined thresholds, the rollback trigger and procedure with its own estimated duration, and a communications plan for each stage. Hypercare is time-boxed with an exit review that checks incident volume, performance against service level objectives and unresolved defects; rollback capability must remain viable until the exit review passes.

## Post-migration optimisation and decommissioning
Do not leave optimisation to a later programme: right-size using real utilisation after thirty days, remove over-provisioned capacity, adopt commitments for the stable baseline, and re-platform the workloads whose value depended on being managed rather than rehosted. Decommission deliberately: retain required records, remove network paths and trust relationships, stop licences and support contracts, delete source data under the retention policy, and record the decommission so the cost benefit is visible. A migration that leaves the old estate running has doubled the cost, not reduced it.

> [!CAUTION]
> Never decommission a source system before the rollback window closes and the retention obligations are confirmed. Deleting a source estate early converts a recoverable incident into permanent data loss.

## Hands-on lab: assess a workload and plan a wave
Objective: produce an assessment, a classification decision, a cutover runbook skeleton and a cost comparison.

```bash
# 1. Discover and assess an existing estate
az migrate project create --resource-group rg-migrate --project-name contoso-migration \
  --location westeurope --assessment-solution Migrate
az migrate assessment create --resource-group rg-migrate --project-name contoso-migration \
  --assessment-name wave1-apps --group-name wave1 --assessment-type MachineAssessment

# 2. Size the target from measured utilisation rather than allocation
az vm list-sizes --location westeurope --output table
az monitor metrics list --resource <source-vm-id> --metric Percentage CPU,Available Memory Bytes \
  --interval PT1H --output table

# 3. Validate connectivity and bandwidth for bulk data transfer
az network express-route circuit list --resource-group rg-connectivity --output table
az network vnet peering list --resource-group rg-app --vnet-name vnet-app-01 --output table

# 4. Track progress and blockers for the wave
az devops work-item query --org https://dev.azure.com/contoso \
  --project Migration --query "workItems[?fields.'System.State'=='Blocked']"
```

Extension: write the classification decision as an architecture decision record, including the rejected 7R options and the trigger that would change the decision, then add the workload to the wave plan with a named owner and a date.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Build the factory before scaling | Throughput comes from repeatability | Prove one wave end to end, then increase wave size |
| Group waves by application, not server | Server-level movement breaks application dependencies | Define waves from application boundaries and dependency maps |
| Rehearse cutover on a clone | Unrehearsed runbooks overrun | Time every step in a dry run and add explicit buffers |
| Keep rollback viable through hypercare | Confidence depends on reversibility | Define the rollback trigger and keep source writable until exit review |
| Track blockers as a class | Repeated causes consume programme time | Analyse the top ten causes and fix root patterns |
| Optimise within thirty days | Optimisation deferred is optimisation lost | Right-size on measured utilisation and commit to the baseline |
| Decommission as a gate | Unretired estate doubles cost and risk | Make decommission a wave exit criterion with cost reporting |
| Retain a behavioural test suite | Patterns and conversions need validation | Capture test cases from real usage before changing anything |

## Common pitfalls and failure modes
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Programme stalls after wave one | Landing zone not production ready, blocking every later wave | Finish platform prerequisites before scaling wave size |
| Repeated cutover overruns | Optimistic runbooks with no rehearsal | Rehearse on a clone, time each step, add buffers |
| Costs higher after migration | Rehosted at allocated size with no optimisation | Right-size on measured utilisation and adopt commitments |
| Application breaks after cutover | Hidden dependency on local IP, DNS or domain controller | Complete dependency mapping and identity design before the wave |
| Stakeholders lose confidence | Value tracking never published | Report per wave against the business case |
| Same blockers in every wave | Root causes tracked as individual tickets | Maintain a top blocker analysis and fix the class of problem |
| Data discrepancies after go-live | Validation limited to row counts | Reconcile business totals and critical query results |
| Old estate never retired | No decommission owner or gate | Make decommission a wave exit criterion with cost reporting |

## Knowledge check
1. **Q:** Why is a migration business case built on more than run-rate cost? **A:** Because most programmes are justified by agility, resilience and risk retirement, and transition costs including dual running would otherwise overwhelm a purely cost-based comparison.
2. **Q:** What determines whether rehost, replatform or refactor is the right 7R option? **A:** Vendor support and available managed targets, the business value unlocked by changing the application, and the maintainability of the existing codebase.
3. **Q:** Why must identity be designed before the first wave? **A:** Because Kerberos, DNS, service account and certificate dependencies surface as application authentication failures during cutover if they are not mapped and re-pointed beforehand.
4. **Q:** What belongs in a cutover runbook beyond the task list? **A:** Named roles and contacts, verification steps with expected output, decision points with thresholds, the rollback procedure with its duration, and the communications plan.
5. **Q:** Why is decommissioning part of the migration value, not an afterthought? **A:** Because leaving the source estate running duplicates licences, facilities and support while preserving the old risk exposure, so no cost or risk benefit is realised.

## Further reading
- [Azure Migrate documentation](https://learn.microsoft.com/en-us/azure/migrate/migrate-services-overview)
- [Cloud Adoption Framework migrate methodology](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/migrate/)
- [Azure Database Migration Service](https://learn.microsoft.com/en-us/azure/dms/dms-overview)
- [Azure Data Box](https://learn.microsoft.com/en-us/azure/databox/)
- [Application modernization patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/strangler-fig)
- [Azure landing zone for migrations](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/)
- [Entra hybrid identity design](https://learn.microsoft.com/en-us/entra/identity/hybrid/)

## Next steps
- [Next: Operational Excellence and SRE at Scale](./09-operational-excellence-and-sre-at-scale.md)
