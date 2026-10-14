# Multi-Region and Global Scale Architecture

> A global architecture is a set of decisions about failure domains, data ownership and traffic steering; redundancy alone does not make a system global.

Multi-region design is driven by latency budgets, availability objectives, data residency obligations and, occasionally, capacity ceilings in a single region. Every additional region multiplies operational surface, cost and the number of consistency problems you must resolve. This module covers traffic management, deployment stamps and cells, the full spectrum of recovery strategies, the data layer options that constrain the rest, and the testing regime that proves a global topology actually works.

## Learning objectives
- Quantify the drivers and constraints of global scale: latency budgets, data gravity, residency and quota.
- Design global traffic steering with Azure Front Door or Traffic Manager, including health probes and DNS time-to-live trade-offs.
- Apply deployment stamps and cell-based architecture to bound blast radius and enable progressive rollout.
- Compare active-active, active-passive, warm standby and pilot light on cost, complexity and recovery objectives.
- Choose data strategies across Cosmos DB, Azure SQL, Storage and Event Hubs, linked explicitly to consistency and availability trade-offs.
- Design session state, idempotency and global configuration for a genuinely active-active topology, and validate it with chaos testing.

## Prerequisites
- [Architecture Design Methodology and the Well-Architected Framework](./02-architecture-design-methodology-and-well-architected.md) for recovery objectives and requirements discipline.
- [Enterprise Landing Zones and Governance at Scale](./01-enterprise-landing-zones-and-governance-at-scale.md) for regional landing zone placement and connectivity.
- [Azure Global Infrastructure](../01-beginner/02-azure-global-infrastructure.md) for regions, availability zones and paired regions.
- Experience operating a production workload across at least two availability zones.

## Global scale drivers and constraints
Four forces push a workload multi-region, and four constrain it. Separate them before designing, because the architecture for a latency driver looks nothing like the architecture for a residency driver.

```mermaid
flowchart TD
    subgraph DRIVE["Drivers"]
        D1["Latency budget for global users"]
        D2["Availability objective beyond one region"]
        D3["Regional capacity or service limits"]
        D4["Regulatory requirement for local processing"]
    end
    subgraph LIMIT["Constraints"]
        C1["Data gravity and replication cost"]
        C2["Consistency versus availability"]
        C3["Operational headcount and skills"]
        C4["Quota, egress and license cost"]
    end
    DRIVE --> DEC["Multi-region design decision"]
    LIMIT --> DEC
    DEC --> TOPO["Topology: active-active, warm standby, pilot light"]
```

| Driver or constraint | Typical trigger | Architectural consequence |
| --- | --- | --- |
| Latency budget | Users more than roughly 100 ms round trip from the primary region | Read locality at the edge, regional data copies, cache placement |
| Availability objective | Above the single-region composite service level | Multi-region deployment with independent failure domains |
| Capacity or quota | Regional vCPU or service limits reached | Additional regions as capacity cells, not just as standby |
| Residency | Data must remain in a jurisdiction | Region-pinned data with cross-region metadata only |
| Data gravity | Large volumes with write-heavy access | Keep writes local, replicate derived data, avoid round-trip joins |
| Consistency | Financial or inventory correctness | Single writer per datum, or conflict resolution with compensation |
| Operational capacity | Small on-call team | Fewer regions with honest recovery objectives beat many untested ones |

## Global traffic management
Azure Front Door operates at the HTTP layer with anycast, so it can steer by latency, weight, priority and path in real time and can fail over without depending on client DNS caching. Traffic Manager is DNS based, works for any protocol, and is bounded by DNS time-to-live behaviour.

```mermaid
flowchart TD
    USERS["Global users"] --> FD["Azure Front Door<br/>anycast, TLS, WAF, caching"]
    FD --> RT{"Routing method"}
    RT -->|"latency"| L1["Nearest healthy origin<br/>by measured latency"]
    RT -->|"weighted"| L2["Percentage split<br/>for canary and gradual shift"]
    RT -->|"priority"| L3["Primary first<br/>standby on failure"]
    RT -->|"failover"| L4["Strict primary and secondary<br/>with instant probe-driven switch"]
    L1 --> O1["Origin group: West Europe"]
    L2 --> O1
    L3 --> O1
    L4 --> O1
    O1 --> O2["Origin group: North Europe"]
```

| Option | Layer | Use when | Limitation |
| --- | --- | --- | --- |
| Azure Front Door | HTTP and HTTPS, layer 7 | Global web and API traffic, WAF, caching, path routing | Not applicable to non-HTTP protocols |
| Traffic Manager | DNS, layer 4 and below | Any protocol including SMTP and database endpoints | Client DNS caching delays failover |
| Cross-region load balancer | Layer 4, TCP and UDP | Regional endpoint failover for non-HTTP traffic | No HTTP awareness or caching |

## Health probes and DNS time-to-live
Failover speed is a function of probe design and client caching, not of the routing method alone.

```mermaid
sequenceDiagram
    participant U as Client
    participant FD as Front Door
    participant P as Primary region
    participant S as Standby region
    FD->>P: Probe every 30 seconds on a shallow path
    FD->>P: Probe a deep path exercising a downstream dependency
    P--xFD: Deep probe fails three consecutive times
    FD->>S: Begin routing new requests to standby
    FD-->>U: New requests served from standby
    U->>FD: Cached DNS resolves to Front Door anycast address
    Note over FD,S: Clients on Traffic Manager instead wait for DNS time to live expiry
```

- Probe the dependency, not just the process: a shallow probe that returns 200 while the database is unreachable produces a healthy endpoint serving errors.
- Set probe intervals and thresholds from the downtime cost per minute, not from defaults; three failures at thirty seconds is faster than five at sixty.
- Keep Traffic Manager records on a low time-to-live only during migrations, because aggressive values increase DNS query volume and cost.
- Choose failover endpoints that can serve the whole load. Half a capacity in standby turns an outage into a slowdown.
- Test probes deliberately with a dependency failure injection, since probe misconfiguration is only visible during real incidents.

## Deployment stamps and cell-based architecture
A stamp is a repeatable, full-stack deployment unit. A cell is a stamp with a bounded set of tenants or data assigned to it. Cells bound blast radius, make regional scaling uniform, and turn rollout into adding or draining a cell rather than changing a global system.

```mermaid
flowchart TD
    GLB["Global entry point<br/>Front Door and DNS"] --> ROUTER["Tenant and cell router<br/>maps tenant to cell"]
    ROUTER --> C1["Cell A: West Europe<br/>stamp with app, data, cache"]
    ROUTER --> C2["Cell B: North Europe<br/>identical stamp"]
    ROUTER --> C3["Cell C: Sweden Central<br/>identical stamp"]
    C1 --> SIN1["Cell-local data store"]
    C2 --> SIN2["Cell-local data store"]
    C3 --> SIN3["Cell-local data store"]
    C1 --> SHARED["Shared services<br/>identity, feature flags, telemetry"]
    C2 --> SHARED
    C3 --> SHARED
```

| Property | Single global deployment | Cell-based deployment |
| --- | --- | --- |
| Blast radius | Everything | One cell, typically a few percent of tenants |
| Failure domain granularity | Region | Cell, including cell-local data |
| Rollout model | Global progressive exposure | New cell or canary cell, then move tenants |
| Data placement | Central store with latency problems | Cell-local store with tenant pinning |
| Cross-cell operations | Not applicable | Requires tenant routing and rebalancing tooling |
| Best fit | Small, uniform workloads | Multi-tenant platforms at scale |

Migration between cells is the hard part: design tenant pinning and a rebalancing tool before you need it, and keep a routing table that is itself highly available and cache-tolerant.

## Recovery strategies at global scale
```mermaid
quadrantChart
    title Recovery strategy position by cost and recovery objective
    x-axis "Lower run rate" --> "Higher run rate"
    y-axis "Longer recovery time" --> "Shorter recovery time"
    quadrant-1 "Active-active"
    quadrant-2 "Warm standby"
    quadrant-3 "Backup and restore"
    quadrant-4 "Pilot light"
    "Active-active both regions serve": [0.92, 0.95]
    "Warm standby scaled down": [0.55, 0.55]
    "Pilot light core services only": [0.35, 0.30]
    "Backup and restore across regions": [0.12, 0.10]
```

| Strategy | Recovery time objective | Data loss risk | Run rate premium | Operational reality |
| --- | --- | --- | --- | --- |
| Active-active | Seconds for reads, minutes for writes during rebalancing | Conflicts must be resolved, not avoided | Roughly double plus traffic management | Continuous dual-region operations, requires idempotency |
| Warm standby | Minutes to tens of minutes | Bounded by replication lag | A fraction, dictated by standby scale | Scale-up must be scripted and tested |
| Pilot light | Tens of minutes to hours | Bounded by replication lag | Small, core services only | Deployment pipeline runs at full scale only in drills |
| Backup and restore | Hours | Up to the last backup | Storage and egress only | Cheapest, slowest, must be drilled quarterly |

> [!WARNING]
> Publishing a recovery time objective that has never been demonstrated is worse than publishing none. Every strategy in this table must be validated by a drill with measured timings before it appears in a service level commitment.

## Data layer strategies
The data layer decides how much of the rest of the topology is possible, because data placement and consistency constrain every service above it.

```mermaid
flowchart TD
    NEED["Data placement requirement"] --> Q1{"Writes must be local to each region?"}
    Q1 -->|yes| CDB["Cosmos DB with multi-region writes<br/>or per-region writable shards"]
    Q1 -->|no| Q2{"Strong relational consistency required?"}
    Q2 -->|yes| SQL["Azure SQL with auto-failover groups<br/>single writer and readable secondary"]
    Q2 -->|no| Q3{"Object data with regional read locality?"}
    Q3 -->|yes| STG["Storage with read access geo-redundant<br/>or geo-zone-redundant replication"]
    Q3 -->|no| Q4{"Streaming ingestion in several regions?"}
    Q4 -->|yes| EH["Event Hubs with geo-disaster recovery<br/>alias and paired namespaces"]
    Q4 -->|no| SINGLE["Single-region data with cross-region backups"]
```

| Service | Multi-region capability | Key trade-off to design for |
| --- | --- | --- |
| Cosmos DB | Multi-region writes with configurable consistency and conflict resolution | Session consistency is the practical default; strong consistency across regions raises latency |
| Azure SQL | Auto-failover groups, active geo-replication, readable secondaries | One writer per database; cross-region reads are asynchronous |
| Storage | Locally, zone, geo, and geo-zone redundant replication options | Geo-replication is asynchronous, so last sync time matters during failover |
| Event Hubs | Geo-disaster recovery pairing and aliases | Metadata failover only; unprocessed events in flight are not guaranteed |
| Azure Managed Redis | Geo-replication for active-passive topologies | Asynchronous replication means cache data is never authoritative |

Consistency levels in Cosmos DB map directly onto the CAP and PACELC framing: strong consistency trades availability under partition and latency even without partition, bounded staleness buys predictable lag, session consistency gives read-your-writes per client session, and eventual consistency maximises availability at the cost of ordering. PACELC is the more useful lens for multi-region design, because most of the time there is no partition, and the real question is whether you accept extra latency for stronger consistency.

For Storage, treat last sync time as a first-class operational signal: after a geo-failover, report the achievable recovery point from that timestamp rather than from the moment of failure. For Event Hubs, design consumers to be idempotent, because a namespace failover can replay or skip in-flight events.

## Consistency versus availability decision workflow
```mermaid
flowchart TD
    W0["New data interaction"] --> W1{"Can the business tolerate a stale read?"}
    W1 -->|no| W2{"Must a write succeed during a regional partition?"}
    W1 -->|yes| W3{"How stale, and for how long?"}
    W2 -->|no| CP["Choose a consistency model favouring correctness<br/>single writer with failover"]
    W2 -->|yes| AP["Choose a model favouring availability<br/>multi-writer with conflict resolution"]
    W3 --> BOUND["Bounded staleness or session consistency<br/>with a published staleness budget"]
    CP --> IDEM["Add idempotent retries and compensation logic"]
    AP --> IDEM
    BOUND --> IDEM
```

## Session state and idempotency in active-active
- Keep session state out of the request path wherever possible; if it must exist, use a globally replicated store with session affinity scoped to a region, and accept that a regional failover may require re-authentication.
- Make every write idempotent with a client-supplied operation key, so a retried request after a failover cannot create a duplicate order or payment.
- Resolve conflicts with a deterministic rule: last-writer-wins by timestamp for benign data, custom merge for counters, and reject-and-reconcile for financial data.
- Design compensation rather than distributed transactions; a saga with explicit compensating actions survives partitions that two-phase commit cannot.
- Prefer non-increasing counters or CRDT-style structures where the domain allows them; they remove conflict resolution entirely.

## Global configuration, secrets and AKS
| Concern | Pattern | Constraint |
| --- | --- | --- |
| Feature flags and configuration | Azure App Configuration with geo-replication, refreshed through a sidecar or provider library | Replication is asynchronous; define acceptable lag for flags that gate incidents |
| Secrets and keys | Key Vault per region with the same logical secret, or a multi-region key strategy for Managed HSM | Regional service availability affects the workload; cached secrets need a bounded time to live |
| Container platforms | AKS cluster per region with Front Door or a global ingress in front and zone-redundant node pools | Node image upgrades and add-on versions drift across clusters unless automated |

```mermaid
flowchart LR
    USERS["Client"] --> FD["Front Door with WAF and health probes"]
    FD --> AKS1["AKS: West Europe<br/>zone redundant node pools"]
    FD --> AKS2["AKS: North Europe<br/>zone redundant node pools"]
    AKS1 --> DB1["Regional database replica"]
    AKS2 --> DB2["Regional database replica"]
    DB1 --> GLOBAL["Global primary writer"]
    DB2 --> GLOBAL
    AKS1 --> EH["Event Hubs with geo-DR alias"]
    AKS2 --> EH
```

## Regional dependency and quota planning
- Inventory every regional dependency of the workload, including DNS zones, container registries, key vaults and monitoring workspaces; each is a failover prerequisite that is usually forgotten.
- Keep the deployment pipeline functional when a region is impaired: host pipelines and artifacts in a region that is not a failover target, or replicate them.
- Pre-validate quota in every region you intend to use. Quota is per region and per subscription, and a standby region without pre-approved vCPU quota cannot absorb load.
- Keep a service availability dependency table and re-verify it against current Azure service availability documentation each quarter; regional feature parity is not guaranteed.

## Chaos testing a global topology
```mermaid
stateDiagram-v2
    [*] --> Hypothesise
    Hypothesise --> BlastRadiusReview
    BlastRadiusReview --> Inject: approved with guardrails
    BlastRadiusReview --> [*]: rejected as too risky
    Inject --> Observe
    Observe --> Compare: against steady state baseline
    Compare --> Remediate: gap found
    Remediate --> VerifyFix
    VerifyFix --> Hypothesise: re-run the experiment
    Compare --> Document: no gap found
    Document --> [*]
```

Run these experiments on a schedule: zone failure, region failover including data layer, dependency degradation with injected latency, DNS and traffic manager failover, and a full restore of the data layer from backup. Automate them so they become routine.

> [!CAUTION]
> Never run a production chaos experiment without a written hypothesis, an explicit blast radius, a rollback trigger and an incident commander watching. Untargeted chaos in a global topology is an outage with extra steps.

## Hands-on lab: design and validate a two-region topology
Objective: stand up a minimal two-region topology behind Front Door, verify failover, and measure the recovery time.

```bash
# 1. Two regional resource groups as deployment stamps
for r in westeurope northeurope; do
  az group create --name "rg-notif-$r" --location "$r" \
    --tags Owner=notifications CostCentre=CC-4471 Environment=prod
done

# 2. Front Door profile with latency routing and health probes
az afd profile create --profile-name afd-notifications --resource-group rg-global \
  --sku Premium_AzureFrontDoor
az afd endpoint create --profile-name afd-notifications --resource-group rg-global \
  --endpoint-name notif-global
az afd origin-group create --profile-name afd-notifications --resource-group rg-global \
  --origin-group-name og-notif --probe-path /health/deep --probe-interval-in-seconds 30 \
  --probe-request-type GET --sample-size 3 --successful-samples-required 2

# 3. Inspect failover state and last sync times after an induced failure
az afd origin list --profile-name afd-notifications --resource-group rg-global \
  --origin-group-name og-notif --output table
az storage account show --name stnotifweu --resource-group rg-notif-westeurope \
  --query "{lastSyncTime: geoReplicationStats.lastSyncTime, status: geoReplicationStats.status}"
az sql failover-group show --resource-group rg-notif-westeurope --server sql-notif-weu \
  --name fg-notif --query "{role: replicationRole, secondary: partnerServers[0].id}"
```

Extension: write the experiment as a script that fails the primary region, records the time to full recovery measured at the client, and appends the result to a drill log you review in the monthly reliability meeting.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Probe dependencies, not processes | Shallow probes report healthy endpoints that cannot serve requests | Probe a path that exercises the data layer and a critical dependency |
| Keep every region at serving capacity | A standby that cannot absorb the load converts an outage into a slowdown | Size standby for full load or automate scale-up before switchover |
| Bound blast radius with cells | Global systems fail globally when the blast radius is unbounded | Pin tenants to cells and keep cells independent, including their data |
| Design for idempotency first | Failover always produces retries and duplicates | Require an operation key on every write and test replay behaviour |
| Publish staleness budgets | Unstated staleness becomes an incident-facing surprise | Define and monitor per-data-class lag objectives |
| Automate failover and failback | Manual runbooks fail under pressure | Script both directions and drill them at least twice a year |
| Test with chaos experiments | Untested recovery paths are assumptions | Run zone, region and dependency experiments on a schedule |
| Track regional dependencies | Forgotten dependencies are the most common failover defect | Maintain a dependency table and verify it quarterly |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Failover takes far longer than the objective | Manual steps and DNS time-to-live waits | Automate traffic switch and re-measure end to end |
| Duplicate transactions after failover | Non-idempotent writes retried by clients or queues | Introduce operation keys and deduplicate on write |
| Secondary region cannot absorb load | Standby sized for lower cost and never scaled up | Pre-provision or automate scale before switchover |
| Conflicting values after multi-region writes | No conflict resolution policy defined | Choose a documented policy per data class and test it |
| Massive data loss after storage failover | Failover without checking last sync time | Query last sync time and publish the achievable recovery point |
| Configuration differs between regions | Manual drift in feature data and secrets | Deploy configuration and secrets through the same pipeline as code |
| Drills never happen | No owner and no calendar slot | Assign an owner and schedule the drill with a written hypothesis |

## Knowledge check
1. **Q:** When is Traffic Manager a better fit than Azure Front Door? **A:** For non-HTTP protocols or when layer 7 features are unnecessary, while accepting that client DNS caching delays failover compared with anycast layer 7 steering.
2. **Q:** What is the difference between a deployment stamp and a cell? **A:** A stamp is a repeatable full-stack deployment unit, while a cell is a stamp with a bounded set of tenants or data assigned to it, which bounds blast radius and enables tenant rebalancing.
3. **Q:** Why is PACELC more useful than CAP for multi-region design? **A:** Because partitions are rare and the everyday question is whether you accept extra latency for stronger consistency when the system is running normally.
4. **Q:** What must be true before publishing a recovery time objective? **A:** The strategy must have been demonstrated in a drill with measured end-to-end timings, including traffic switch and data layer failover, rather than documented only.
5. **Q:** Name two failover defects caused by forgotten regional dependencies. **A:** A container registry or key vault in the failed region blocks deployment and secret retrieval, and monitoring scoped to one region leaves the surviving region without alerts.

## Further reading
- [Azure Front Door routing methods](https://learn.microsoft.com/en-us/azure/frontdoor/routing-methods)
- [Traffic Manager routing methods](https://learn.microsoft.com/en-us/azure/traffic-manager/traffic-manager-routing-methods)
- [Cosmos DB consistency levels](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels)
- [Azure SQL auto-failover groups](https://learn.microsoft.com/en-us/azure/azure-sql/database/auto-failover-group-sql-db)
- [Storage redundancy and last sync time](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)
- [Event Hubs geo-disaster recovery](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-geo-dr)

## Next steps
- [Next: AI and ML Solution Architecture](./04-ai-and-ml-solution-architecture.md)
