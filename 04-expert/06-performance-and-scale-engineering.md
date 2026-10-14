# Performance and Scale Engineering

> Performance is an engineering discipline with a method, not a tuning ritual: define the target, model the load, measure, fix the binding constraint, and prove it moved.

Most production performance incidents are caused by an unmodelled constraint rather than a slow algorithm: a partition hot spot, a connection pool limit, a throttling quota or a single-threaded dependency. This module covers a repeatable performance method, workload modelling and capacity estimation, load testing tools, caching layers, database and storage performance, network latency sources, throttling and retry design, quotas as a scaling constraint, and the anti-patterns that reliably produce incidents.

## Learning objectives
- Run a performance engineering method from service level objectives through modelling, testing and verification.
- Model a workload quantitatively and derive capacity requirements including growth headroom.
- Design a caching hierarchy and choose between cache-aside, refresh-ahead and write-through with explicit staleness contracts.
- Diagnose database, storage and messaging throughput limits, including hot partitions and RU consumption.
- Handle throttling correctly with retry-after, exponential backoff, jitter and idempotent operations.
- Treat quotas as a scaling design input and produce a performance test plan with interpretable results.

## Prerequisites
- [Architecture Design Methodology and the Well-Architected Framework](./02-architecture-design-methodology-and-well-architected.md) for measurable quality attributes.
- [Cost Optimization and FinOps](./05-cost-optimization-and-finops.md), because performance headroom is purchased capacity.
- [Multi-Region and Global Scale Architecture](./03-multi-region-and-global-scale-architecture.md) for latency-sensitive global topologies.
- Familiarity with Azure Monitor metrics, Application Insights and a load testing tool.
- [Reliability Engineering and Disaster Recovery](../03-advanced/09-reliability-engineering-and-disaster-recovery.md) for recovery objectives a performance test must respect.

## The performance engineering method
```mermaid
flowchart LR
    SLO["Define SLOs<br/>latency percentiles and throughput"] --> MODEL["Model the workload<br/>volume, concurrency, payload"]
    MODEL --> BASE["Baseline current behaviour"]
    BASE --> TEST["Load test to realistic profiles"]
    TEST --> PROF["Profile and find the binding constraint"]
    PROF --> TUNE["Change one thing and measure"]
    TUNE --> VERIFY["Verify against the SLO"]
    VERIFY -->|"target not met"| PROF
    VERIFY -->|"target met"| HEAD["Establish headroom and alert thresholds"]
```

The method fails when steps are skipped. Testing without a baseline cannot attribute improvement; tuning without profiling optimises the wrong layer; verifying without the modelled profile proves nothing about peak behaviour.

## Workload modelling and capacity estimation
Model four quantities: request rate, concurrency, payload size and think time. Concurrency, not request rate, drives resource consumption, and it is derived from rate and response time using Little's law.

| Quantity | How to obtain it | Why it matters |
| --- | --- | --- |
| Peak request rate | Historical telemetry, business calendar, launch forecast | Sizing, autoscale thresholds and quota requests |
| Think time | Session analysis for interactive workloads | Determines concurrency for a given user count |
| Concurrency | Rate multiplied by response time | Threads, connections, memory and worker sizing |
| Payload size | Distribution, not average | Serialisation cost, network transfer, storage IOPS |
| Read to write ratio | Telemetry by operation | Caching and replica strategy |
| Growth scenarios | Business plan plus seasonal spikes | Headroom target, typically 2x current peak |

```mermaid
flowchart LR
    VOL["Business volume<br/>users, orders, messages"] --> RATE["Peak request rate"]
    RATE --> CONC["Concurrency = rate x response time"]
    CONC --> RES["Resource requirement per tier"]
    RES --> QUOTA["Quota and limit request"]
    RES --> AUTOSCALE["Autoscale thresholds and headroom"]
    QUOTA --> VALID["Validate with a load test at 2x peak"]
    AUTOSCALE --> VALID
```

> [!TIP]
> Model 2x current peak rather than 100x. Headroom beyond the achievable business plan is wasted spend; the architecture decision that changes at 2x is usually the one that matters.

## Load testing with Azure Load Testing, JMeter and k6
Use Azure Load Testing as the managed harness: it runs Apache JMeter plans or a Locust-style configuration, integrates with Application Insights for server-side correlation, and can gate a pipeline on pass and fail criteria.

| Approach | Strength | Watch for |
| --- | --- | --- |
| Azure Load Testing with JMeter plans | Managed engines, secret injection, CI gating, server-side metrics correlation | Test script quality; a poorly modelled plan produces confident nonsense |
| Self-managed JMeter or Locust | Full control of engines and network placement | Engine capacity becomes the bottleneck; maintenance burden |
| k6 with scripted scenarios | Developer-friendly scripting, good for API throughput tests | Less natural for complex browser-like flows |
| Synthetic users with Playwright or Selenium | Realistic front-end behaviour | Expensive at scale, client-side limits dominate |

Test design rules: mirror the production payload mix and read to write ratio, include slow dependencies and injected latency, ramp gradually to find the knee rather than slamming to peak, run long enough to expose resource leaks and cache expiry patterns, and always correlate client results with server-side telemetry.

```mermaid
pie title Latency budget for an interactive request
    "Application logic" : 40
    "Database and cache" : 25
    "Network and TLS" : 25
    "DNS and connection setup" : 10
```

## Caching layers
```mermaid
flowchart LR
    USER["Client"] --> CDN["Front Door and CDN edge cache<br/>static and cacheable API responses"]
    CDN --> APP["Application cache<br/>in-process or sidecar"]
    APP --> DIST["Distributed cache<br/>Azure Managed Redis"]
    DIST --> DB["Database<br/>materialised views and read replicas"]
    DB --> STORE["Durable store"]
```

| Layer | Latency saved | Correctness risk |
| --- | --- | --- |
| Client and edge cache | Tens to hundreds of milliseconds for repeat users | Stale personalisation; needs correct cache keys and varies |
| Application cache | Single-digit milliseconds | Invalidation complexity, memory pressure, per-instance inconsistency |
| Distributed cache | Low single-digit milliseconds | Network hop, hot keys, cache stampede on expiry |
| Database read models | Query cost and lock contention | Replication lag, extra storage and maintenance jobs |

Cache-aside is the default: read through the cache, populate on miss, invalidate on write. Refresh-ahead suits data that is expensive to rebuild and predictable in access pattern, because it avoids the miss penalty at the cost of background work. Write-through keeps the cache authoritative for reads at the cost of write latency. Never let cache expiry cause a stampede: use jittered expiry, per-key locking, and request coalescing for expensive keys.

## Database performance
```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> CPUBound: query plan regression or missing index
    Healthy --> IOBound: insufficient data file throughput
    Healthy --> Waits: lock, latch or log write contention
    CPUBound --> Throttled: resource governor or service tier limit
    IOBound --> Throttled
    Waits --> Throttled
    Throttled --> Degraded: latency rises and retries increase
    Degraded --> Healthy: tuning, index or tier change applied
```

- Azure SQL: find the top consumers with query store and wait statistics, tune or revert regressed plans, add covering indexes for measured hot queries, and remember that DTU and vCore models surface saturation differently; check the maximum percentage of resource used and the associated wait type rather than CPU alone.
- Elastic pools suit many databases with uncorrelated peaks; they are a poor fit for a few databases with simultaneous peaks.
- Partitioning and read scale-out address volume and read distribution; neither fixes a bad query plan.
- Cosmos DB: partition key design determines the ceiling. Avoid keys with low cardinality or a single hot value, monitor normalized request unit consumption and throttling on individual partitions, and use hierarchical keys where access patterns span tenant and entity.
- PostgreSQL and MySQL on Azure: tune connection pooling before adding compute, because connection storms look like CPU saturation; adjust work_mem or buffer pool, autovacuum or purge settings, and check storage IOPS limits against the tier.

## Storage and messaging throughput
| Concern | Constraint | Mitigation |
| --- | --- | --- |
| Blob throughput | Per account and per partition limits | Shard across accounts or containers, parallelise uploads with block staging |
| Disk performance | IOPS and throughput per disk and per VM size | Use Premium or Ultra disks for latency-sensitive data, stripe for aggregate throughput, match VM uncached limits |
| Block size and patterns | Small random writes are expensive | Batch and stream with larger blocks, avoid chatty file manipulation |
| Event Hubs ingestion | Throughput or processing units and partition count | Scale units, increase partitions at creation because they cannot be reduced later, use partition keys to avoid hot partitions |
| Service Bus | Messaging units in premium tiers, entity limits in standard | Choose premium for predictable throughput and isolation, batch sends and receives |
| Queue depth and prefetch | Consumer throughput, lock duration | Tune prefetch and concurrency, keep lock renewal and dead-letter handling correct |

```mermaid
flowchart LR
    EH["Event Hubs namespace"] --> TU{"Throughput sufficient?"}
    TU -->|no| SCALE["Increase throughput or processing units"]
    TU -->|yes| PART{"Even partition distribution?"}
    PART -->|no| KEY["Revisit partition key choice"]
    PART -->|yes| CONS["Scale consumers up to partition count"]
    CONS --> CAP["Consumer throughput ceiling reached"]
```

## Network performance
Latency sources, in the order they usually dominate: physical distance and routing, TLS and connection setup, the number of round trips in the protocol, serialisation, and application logic. Private Link removes public internet exposure but adds a hop through the private endpoint path, so measure rather than assume it is slower or faster for your traffic. Front Door dynamic acceleration can materially reduce round-trip time for distant users by optimising the edge-to-origin path, and ExpressRoute FastPath can bypass the virtual network gateway for higher throughput on hybrid traffic.

```mermaid
sequenceDiagram
    participant C as Client
    participant E as Front Door edge
    participant O as Origin service
    participant D as Database
    C->>E: TLS handshake and request
    E->>O: Request over accelerated private path
    O->>D: Query with pooled connection
    D-->>O: Result set
    O-->>E: Response
    E-->>C: Response with keep alive and compression
    Note over C,E: DNS, TLS and protocol round trips dominate before any application work
```

## Throttling: detecting it and responding correctly
```mermaid
sequenceDiagram
    participant APP as Application
    participant SVC as Throttled service
    participant MON as Monitoring
    APP->>SVC: Request at high rate
    SVC-->>APP: 429 with Retry-After header
    APP->>MON: Record throttling metric and dimension
    APP->>APP: Exponential backoff with jitter
    APP->>SVC: Retry after the indicated delay
    SVC-->>APP: Success or repeated 429
    APP->>MON: Alert when throttling persists beyond the budget
```

- Honour the retry-after header rather than a fixed delay, and add jitter so thousands of clients do not retry simultaneously.
- Cap total retries and total request time; unbounded retries convert throttling into a self-inflicted denial of service.
- Make operations idempotent so retrying is safe, and use circuit breakers to fail fast when a dependency is saturated.
- Treat sustained throttling as a capacity signal: either raise the limit through a quota request or change the access pattern, such as batching, partitioning or sharding.

## Quotas as a scaling constraint
Quota is regional, per subscription and per resource family, and it defaults well below enterprise peaks. Treat it as a design input: project peak consumption from the workload model, request increases before launch, monitor consumption against limit as an operational metric, and remember that some limits are structural rather than adjustable, such as partition counts that cannot be reduced or redesigned after creation.

## AKS and messaging scale tuning
| Area | Knob | Failure mode when wrong |
| --- | --- | --- |
| Node pool sizing | Node SKU, pod density limits, max pods per node | Pod evictions and DNS pressure at high density |
| Cluster autoscaler | Minimum and maximum node counts, scale-down delay | Thrashing on bursty load, slow scale-up under demand spikes |
| Horizontal pod autoscaler | Target utilization, stabilization windows, custom metrics | Oscillation and cold start churn at aggressive targets |
| DNS and conntrack | Node-local DNS cache, conntrack table size | Intermittent DNS timeouts and dropped connections under load |
| Ingress and gateway | Connection limits, keep-alive, timeouts | 502 responses and idle connection resets under sustained load |
| Messaging consumers | Partition count versus consumer count, prefetch and batch size | Idle consumers, hot partitions, lock loss and duplicate processing |

## Performance test plan template
| Section | Content to define |
| --- | --- |
| Objective | Which SLO, which user journey, which pass and fail threshold |
| Profile | Request mix, read to write ratio, payload distribution, think time |
| Load shape | Ramp rate, plateau duration, spike pattern, soak duration |
| Environment | Production-like data volume, network path, tier and SKU parity |
| Instrumentation | Server-side metrics, traces, database wait statistics, dependency metrics |
| Exit criteria | Pass or fail thresholds, maximum acceptable error rate, recovery behaviour |
| Interpretation | The knee of the curve, the binding constraint, and the first resource to saturate |

| Result pattern | Interpretation | Likely cause |
| --- | --- | --- |
| Latency flat then sudden knee | A single constraint saturates | Connection pool, thread pool, single-threaded dependency |
| Linear latency growth with load | Queuing with no capacity change | Under-provisioned tier or serialised work |
| Errors rise before latency | Rate limiting or connection rejection | Throttling, socket exhaustion, gateway limits |
| Latency degrades over hours | Resource leak or cache expiry pattern | Memory leak, connection leak, cache stampede |
| Throughput plateaus despite added load | Downstream ceiling reached | Database or messaging partition limit |

## Anti-patterns
| Anti-pattern | Symptom | Correction |
| --- | --- | --- |
| Load test against a scaled-down environment | Passing tests, failing production | Test with production-like data volume and tiers |
| Caching to hide a bad data model | Cache hit rate becomes a availability dependency | Fix the model, then cache deliberately |
| Chatty synchronous fan-out | Tail latency grows with feature count | Batch, coarsen interfaces, or make it asynchronous |
| Unbounded retries | Cascading failures during dependency degradation | Bounded retries with backoff, jitter and circuit breakers |
| Single hot partition | One partition throttles while others idle | Revisit partition key or shard by tenant |
| Autoscale on average CPU | Scaling too late or oscillating | Scale on the metric that saturates first, with stabilization windows |
| Ignoring quota until launch | Capacity available but unusable | Include quota requests in the provisioning workflow |

## Hands-on lab: model, test and tune one workload
Objective: measure the binding constraint of a workload and prove an improvement.

```bash
# 1. Establish the baseline from telemetry before changing anything
az monitor metrics list --resource <app-service-id> --metric Requests,Http5xx,ResponseTime \
  --interval PT1M --output table

# 2. Inspect the database for the top waits and resource consumption
az sql db show --resource-group rg-notif --server sql-notif-weu --name notif-db \
  --query "{tier:currentServiceObjectiveName, maxSizeBytes:maxSizeBytes}"

# 3. Check quota against projected peak before testing
az cognitiveservices usage list --location westeurope --output table
az vm list-usage --location westeurope --output table

# 4. Run a load test with server-side correlation enabled
az load test create --load-test-resource lt-notif --test-id notif-api \
  --load-test-config-file ./ltconfig.yaml --description "Ramp to 2x peak"
az load test-run create --load-test-resource lt-notif --test-id notif-api --test-run-id run-001

# 5. Compare per-tier metrics after tuning only one layer
az monitor app-insights query --app ai-notif-prod --analytics-query \
  "requests | summarize p95=percentile(duration,95), rps=count()/60.0 by bin(timestamp,1m)" --output table
```

Extension: repeat the test with one variable changed, record the delta in the first resource to saturate, and add the leading metric to your alerting thresholds so saturation is visible before the SLO is breached.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Model before testing | Unmodelled tests validate guesses | Derive rate, concurrency and payload from telemetry and business plans |
| Test at 2x peak with ramp | The knee matters more than the peak | Ramp gradually and record the saturation point |
| Correlate client and server | Client limits commonly mask server truth | Use Application Insights correlation in every run |
| Change one variable at a time | Attribution requires isolation | Tune, re-test, record the delta |
| Define staleness contracts | Caching without them produces correctness incidents | Publish maximum staleness per data class and monitor it |
| Retry with backoff and jitter | Prevents retry storms during throttling | Honour retry-after, cap attempts, use circuit breakers |
| Track quota as a metric | Quota exhaustion looks like an outage | Alert on consumption against limit per family |
| Keep the test plan in the repository | Institutional memory decays | Version the plan and re-run it before major releases |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Production slower than test | Smaller environment or synthetic data | Test with production-like volume and configuration |
| Latency spikes at regular intervals | Cache expiry stampede or scheduled job contention | Jitter expiry, coalesce misses, reschedule jobs |
| Throughput capped despite scaling out | Downstream partition or connection limit | Raise downstream capacity or repartition |
| 429 errors under load | Rate limits or insufficient provisioned capacity | Honour retry-after, request quota, shape traffic |
| Node scaling causes pod churn | Aggressive scale-down and cold starts | Tune stabilisation windows and pre-warm critical pods |
| Database CPU high but queries fast | Connection storms or chatty micro-queries | Add pooling and batch calls, reduce round trips |
| Memory grows until restart | Leak or unbounded cache | Bound caches, profile allocation growth in a soak test |
| Improvement claimed but SLO unchanged | Client-side or dependency bottleneck | Re-profile end to end rather than per tier |

## Knowledge check
1. **Q:** Why is concurrency more informative than request rate for sizing? **A:** Because resources are consumed while requests are in flight, so concurrency, derived from rate multiplied by response time, determines threads, connections and memory.
2. **Q:** When is refresh-ahead preferable to cache-aside? **A:** When the data is predictable in access pattern and expensive to rebuild, so background refresh avoids the miss penalty for hot keys.
3. **Q:** What does a sudden knee in the latency curve tell you? **A:** That a single constraint has saturated, which narrows investigation to the first resource to hit its limit such as a connection pool or a single-threaded dependency.
4. **Q:** How should a client respond to a 429 response? **A:** Honour the retry-after value, retry with exponential backoff and jitter, cap total attempts, and treat sustained throttling as a capacity or access-pattern problem.
5. **Q:** Why must quota planning be part of the provisioning workflow? **A:** Because quota is regional and per subscription with defaults far below peak demand, so a workload can be fully deployed and unable to scale during its first busy period.

## Further reading
- [Azure Load Testing documentation](https://learn.microsoft.com/en-us/azure/load-testing/)
- [Azure Well-Architected performance efficiency pillar](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/)
- [Cosmos DB partition key design](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning-overview)
- [Azure SQL performance tuning](https://learn.microsoft.com/en-us/azure/azure-sql/database/performance-guidance)
- [Azure Monitor and Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/overview)
- [AKS performance and scaling best practices](https://learn.microsoft.com/en-us/azure/aks/best-practices-performance-scale)

## Next steps
- [Next: Advanced Security, Zero Trust and Compliance](./07-advanced-security-zero-trust-and-compliance.md)
