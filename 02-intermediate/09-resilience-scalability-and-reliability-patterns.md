# Resilience, Scalability and Reliability Patterns

> Design for failure on purpose, scale on evidence, and know which pattern answers which failure mode.

Reliability is an engineering discipline, not a checkbox on an architecture diagram. This module builds the vocabulary first, then the redundancy, scaling and stability patterns that turn those numbers into working designs. Every figure used here is illustrative and must be replaced with measured values for your workload.

## Learning objectives

- Use MTTR, MTBF, RTO and RPO correctly, and compute the availability of a composite system.
- Compare HA, DR and backup, and match active-active, active-passive, pilot light and warm standby to requirements.
- Apply scaling patterns including autoscale signals and queue-based load leveling.
- Choose caching patterns and handle invalidation without creating consistency defects.
- Implement retry with exponential backoff and jitter, circuit breaker, bulkhead and throttling.
- Recognise anti-patterns, including retry storms, chatty interfaces and single points of failure.

## Prerequisites

- [Monitoring, observability and backup](./08-monitoring-observability-and-backup.md) and [cost management and SLAs](../01-beginner/09-cost-management-and-slas.md)
- [Azure networking in depth](./04-azure-networking-in-depth.md)
- [Azure databases and data services](./06-azure-databases-and-data-services.md)

## Reliability vocabulary

| Term | Meaning | What it drives |
| --- | --- | --- |
| MTBF | Mean time between failures | How often you expect an incident |
| MTTR | Mean time to repair or recover | How long users are affected |
| RTO | Recovery time objective | Maximum acceptable outage length |
| RPO | Recovery point objective | Maximum acceptable data loss |
| SLA | Committed availability of a service | The contractual floor, not a design target |

Availability is a ratio: `uptime / (uptime + downtime)`. The commonly quoted downtime budgets are illustrative arithmetic on that ratio, not guarantees from any provider.

```mermaid
pie showData
    title Illustrative monthly downtime budget per availability target
    "99 percent, about 7.2 hours" : 432
    "99.9 percent, about 43 minutes" : 43
    "99.95 percent, about 22 minutes" : 22
    "99.99 percent, about 4.3 minutes" : 4
```

Composite availability multiplies across serial dependencies. Three services each at 99.9 percent give roughly 99.7 percent in series — the weak link dominates and redundant paths are what raise the number. Example: `0.999 x 0.999 x 0.999 = 0.997` for a strictly serial chain, whereas running two independent paths with a 50 percent split at 99.9 percent each yields approximately 99.9999 percent for the pair.

## HA, DR and backup

```mermaid
flowchart TD
    A["Failure to tolerate"] --> B{"Component level, no data loss"}
    B -->|Yes| HA["High availability: zones, replicas, load balancing, autoscale"]
    B -->|No| C{"Data loss or corruption"}
    C -->|Yes| BK["Backup: point in time restore, immutable copies"]
    C -->|No| D{"Region level outage or disaster"}
    D -->|Yes| DR["Disaster recovery: replication plus documented failover"]
    HA --> E{"Same tooling"}
    BK --> E
    DR --> E
    E -->|No| F["All three are required, not alternatives"]
```

| Aspect | High availability | Backup | Disaster recovery |
| --- | --- | --- | --- |
| Protects against | Component and zone failure | Deletion, corruption, ransomware | Region or site loss |
| Typical objective | Seconds of degradation | RPO of hours, RTO of hours | RPO of minutes, RTO of hours |
| Cost driver | Duplicate running capacity | Storage and retention | Duplicate capacity plus replication traffic |
| Proves itself by | Failover tests | Restore tests | Test failover drills |

## Redundancy patterns

```mermaid
flowchart LR
    subgraph AA["Active active"]
        R1["Region A: active"] --- R2["Region B: active"]
    end
    subgraph AP["Active passive"]
        P1["Primary: active"] -.->|"Standby, no traffic"| P2["Secondary: passive"]
    end
    subgraph PL["Pilot light"]
        L1["Primary: full"] -.->|"Data replicated, compute off"| L2["Secondary: minimal"]
    end
    subgraph WS["Warm standby"]
        W1["Primary: full"] -.->|"Small copy running"| W2["Secondary: scaled down"]
    end
```

| Pattern | Cost | Failover speed | Complexity | Fits |
| --- | --- | --- | --- | --- |
| Active-active | Highest | Near zero | Highest, needs conflict handling | Strict availability, global users |
| Active-passive | High | Minutes with automation | Medium | Tier one workloads with a clear primary |
| Warm standby | Medium | Minutes | Medium | Workloads that can run degraded briefly |
| Pilot light | Lowest of the four | Tens of minutes | Lower | Cost-sensitive, tolerant of a longer RTO |
| Backup and restore | Lowest overall | Hours | Lowest | Dev/test and genuinely non-critical data |

> [!IMPORTANT]
> A redundancy pattern you have never failed over is a hypothesis. Schedule test failover, record the achieved RTO, and fix the difference between the measured value and the design objective.

## Scaling patterns

Scale out adds instances, scale up adds capacity to an instance, and scale in removes capacity. Autoscaling signals must correlate with user impact: CPU is a proxy, while queue depth, request concurrency and latency are closer to load.

```mermaid
flowchart LR
    PROD["Producer writes messages"] --> Q["Queue buffers bursts"]
    Q --> W1["Worker replica 1"]
    Q --> W2["Worker replica 2"]
    Q --> W3["Worker replica 3"]
    Q -.->|"Depth drives KEDA scale rule"| SC["Scale controller"]
    SC -.->|"Add or remove replicas"| W3
    W1 --> DB["Database"]
    W2 --> DB
    W3 --> DB
```

Queue-based load leveling absorbs bursts, decouples producer latency from consumer capacity, and converts a scaling problem into a backlog problem with an explicit target: queue depth and message age. Add a dead-letter queue from day one, and alert on the age of the oldest message rather than on queue length alone.

Deployment stamps and sharding extend the same idea to the whole application: identical stamp deployments each serve a subset of tenants, scale units grow horizontally, and blast radius shrinks. The trade-off is operational: more deployments to keep consistent, and a routing layer that must know where each tenant lives.

## Stability patterns

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : Failure threshold exceeded
    Open --> HalfOpen : Break duration elapses
    HalfOpen --> Closed : Probe requests succeed
    HalfOpen --> Open : Probe request fails
    Closed --> Closed : Normal requests flow
    Open --> Open : Fail fast without calling dependency
```

A circuit breaker stops calling a failing dependency, which frees capacity and prevents retry storms from making an outage worse. Pair it with **retry using exponential backoff and full jitter**, a **bulkhead** that isolates resource pools per dependency, and **throttling** at the API edge so that overload degrades predictably instead of collapsing.

```mermaid
xychart-beta
    title "Illustrative retry delay in milliseconds"
    x-axis ["Attempt 1", "Attempt 2", "Attempt 3", "Attempt 4", "Attempt 5"]
    y-axis "Delay in milliseconds" 0 --> 10000
    bar "Capped exponential backoff" [500, 1000, 2000, 4000, 8000]
    line "With full jitter" [180, 920, 1400, 3100, 6900]
```

The named series show capped exponential backoff against the same policy with full jitter applied. The jitter series is deliberately irregular: randomising the delay prevents thousands of clients from retrying in lockstep. Retry only idempotent operations, cap the total attempts and the total time budget, and never retry a non-transient error such as a validation failure.

## Caching patterns

```mermaid
sequenceDiagram
    participant APP as Application
    participant CACHE as Managed Redis
    participant DB as Source of truth
    APP->>CACHE: Get key
    CACHE-->>APP: Miss
    APP->>DB: Read record
    DB-->>APP: Return record
    APP->>CACHE: Set key with TTL
    APP-->>APP: Serve response
    Note over APP,DB: Later writes update the database then invalidate the key
```

Cache-aside is the default pattern: read through the cache, populate on miss, invalidate on write. Write-through writes to the cache and the store together, which improves read latency but does not remove invalidation problems. The hard part is always invalidation: prefer short TTLs plus explicit invalidation on write over long TTLs and hope, and treat the cache as disposable so a cold cache is a performance event, not an outage. For session or rate-limit data, choose an eviction policy that cannot evict the keys you depend on.

## Choosing a pattern

```mermaid
flowchart TD
    A["Reliability requirement"] --> B{"Region loss must be survivable"}
    B -->|Yes| C{"Zero downtime tolerated"}
    C -->|Yes| D["Active active with conflict handling"]
    C -->|No| E{"Cost sensitive"}
    E -->|Yes| F["Pilot light plus tested failover"]
    E -->|No| G["Warm standby or active passive"]
    B -->|No| H{"Traffic varies by more than a factor of three"}
    H -->|Yes| I["Queue based load leveling with autoscale"]
    H -->|No| J{"Dependency is slow or unreliable"}
    J -->|Yes| K["Cache aside plus circuit breaker and retry"]
    J -->|No| L["Health endpoints plus zone redundancy"]
```

## Hands-on lab: Health endpoint, autoscale signal and an alert on message age

```bash
export RG=rg-reliability-lab
export APP=app-resilience-<uniquename>
az group create --name $RG --location swedencentral
az appservice plan create --resource-group $RG --name plan-res \
  --sku P0v3 --is-linux --number-of-workers 2
az webapp create --resource-group $RG --plan plan-res --name $APP --runtime "NODE|20-lts"
az webapp config set --resource-group $RG --name $APP --generic-configurations \
  '{"healthCheckPath":"/healthz","minTlsVersion":"1.2"}'
```

**What just happened:** the app now publishes a health endpoint that App Service probes, so unhealthy instances are removed from rotation instead of serving errors. Expect `"healthCheckPath": "/healthz"` from `az webapp config show`.

```bash
az monitor autoscale create --resource-group $RG --resource plan-res \
  --resource-type Microsoft.Web/serverfarms --name autoscale-res \
  --min-count 2 --max-count 6 --count 2
az monitor autoscale rule create --resource-group $RG --autoscale-name autoscale-res \
  --condition "Http5xx > 5 avg 5m" --scale out 1
az monitor autoscale rule create --resource-group $RG --autoscale-name autoscale-res \
  --condition "CpuPercentage < 25 avg 20m" --scale in 1
```

**What just happened:** scaling is now driven by server errors as well as CPU, so a failure mode that returns 5xx responses adds capacity while a quiet period removes it. Confirm with `az monitor autoscale show`.

```bash
az monitor metrics alert create --resource-group $RG --name alert-queue-age \
  --scopes /subscriptions/<subscription-id>/resourceGroups/$RG/providers/Microsoft.ServiceBus/namespaces/sb-resilience \
  --condition "max ActiveMessages > 500" --window-size 10m --evaluation-frequency 5m \
  --severity 2 --description "Backlog growing faster than consumers drain it"
```

**What just happened:** an alert fires on backlog depth, which is a leading indicator of user-visible latency rather than a host-level symptom. Tear down with `az group delete --name $RG --yes --no-wait`.

## Anti-patterns

| Anti-pattern | Why it hurts | Instead |
| --- | --- | --- |
| Single point of failure | One component failure becomes an outage | Zone redundancy or multi-region deployment |
| Retry storm | Synchronised retries amplify an outage | Exponential backoff with jitter and a circuit breaker |
| Synchronous chatty interfaces | Latency multiplies across calls | Batch, cache or aggregate on the server |
| Shared mutable database across services | One schema change breaks several services | Own your data per service or use a contract |
| Autoscale on the wrong signal | Scaling that does not help user latency | Scale on queue depth, concurrency or latency |
| Long TTL caching without invalidation | Users see stale data and trust breaks | Short TTLs plus explicit invalidation on write |
| Designing to the SLA number | The SLA is a floor, not a target | Design above it and measure real user journeys |
| Untested failover | The RTO is unknown until an incident | Run scheduled failover and restore drills |

## Best practices

| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Set explicit RTO and RPO per workload | Without numbers, every design is a guess | Document objectives and map each to a mechanism |
| Prefer redundancy across zones before regions | Zone redundancy is cheaper and simpler | Make zone redundancy the baseline for production |
| Detect with user-facing signals | Host metrics miss most functional failures | Probe health endpoints and synthetic transactions |
| Make retries idempotent and bounded | Retries without limits cause outages | Use operation ids, caps and jitter |
| Isolate dependencies with bulkheads | One slow dependency should not drain everything | Separate connection pools and compute per dependency |
| Test failure on purpose | Untested resilience is theoretical | Inject faults in a non-production environment regularly |
| Review capacity against real telemetry | Guessing capacity wastes money or breaks SLAs | Right-size after load tests and monthly trend review |

## Common pitfalls

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Scale-out makes latency worse | Bottleneck moved to a shared dependency | Add caching or scale the dependency |
| Cache serves stale data after an update | Invalidation missing or TTL too long | Invalidate on write and shorten TTLs |
| Users see errors during a dependency outage | No circuit breaker, so calls queue and time out | Add a breaker and degrade gracefully |
| Alert fatigue hides real incidents | Too many host-level alerts | Alert on symptoms and use action rules |
| Failover takes far longer than designed | Untested runbooks, manual steps | Automate failover and rehearse it |
| One tenant uses most of the platform | No quotas or sharding | Add quotas and shard by tenant |
| Retry causes duplicate records | Non-idempotent write retried | Use idempotency keys in write operations |

## Knowledge check

1. **Q:** What is the difference between RTO and RPO? **A:** RTO bounds how long recovery may take; RPO bounds how much data may be lost, measured in time.
2. **Q:** Why does composite availability drop in a serial chain? **A:** Availability multiplies, so each additional serial dependency lowers the product; the dependencies need redundancy to raise it.
3. **Q:** What is the purpose of jitter in a retry policy? **A:** It randomises delays so clients do not retry simultaneously and amplify the failure.
4. **Q:** Which pattern makes a cache a performance optimisation rather than a dependency? **A:** Cache-aside with short TTLs and a disposable cache, so a cold cache degrades performance only.
5. **Q:** When is pilot light better than active-active? **A:** When the cost of duplicate running capacity is not justified by the required RTO, and a longer recovery window is acceptable.
6. **Q:** What does a bulkhead isolate? **A:** Resource pools such as threads, connections or compute per dependency, so one failing dependency cannot exhaust shared resources.

## Further reading

- [Azure Well-Architected Framework reliability pillar](https://learn.microsoft.com/azure/well-architected/reliability/)
- [Cloud design patterns catalogue](https://learn.microsoft.com/azure/architecture/patterns/)
- [Retry pattern](https://learn.microsoft.com/azure/architecture/patterns/retry)
- [Circuit breaker pattern](https://learn.microsoft.com/azure/architecture/patterns/circuit-breaker)
- [Queue-based load leveling pattern](https://learn.microsoft.com/azure/architecture/patterns/queue-based-load-leveling)
- [Cache-aside pattern](https://learn.microsoft.com/azure/architecture/patterns/cache-aside)
- [Chaos engineering in Azure](https://learn.microsoft.com/azure/architecture/framework/resiliency/testing)

## Next steps

- [Next: Hands-on three-tier web application](./10-hands-on-three-tier-web-application.md)
