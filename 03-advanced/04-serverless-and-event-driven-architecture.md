# Serverless and Event-Driven Architecture

> Pick the right Azure compute and messaging primitive for each workload, and design for at-least-once delivery, ordering and back pressure.

Serverless on Azure is not one product: it is a set of hosting models, trigger types and messaging semantics that solve different problems. Functions and Logic Apps give you compute without servers, but with different scaling, isolation and development models. Event Grid, Event Hubs and Service Bus all move messages, yet one is a reactive dispatcher, one is a replayable log, and one is a transactional broker. This module builds the judgement to choose between them and the patterns that make event-driven systems reliable in practice.

## Learning objectives
- Select an Azure Functions hosting plan based on scaling, cold start tolerance, isolation and networking needs.
- Apply Durable Functions orchestration patterns, including chaining, fan-out/fan-in, async HTTP APIs, monitor and human interaction.
- Compare Logic Apps Consumption and Standard, and decide between Logic Apps, Functions and other orchestration options.
- Distinguish Event Grid, Event Hubs and Service Bus by delivery semantics, ordering, replay, throughput and cost model.
- Implement event-driven patterns such as pub/sub, event sourcing, saga, claim check, competing consumers and idempotency.
- Explain how ordering, concurrency and exactly-once claims actually behave, and design compensating controls.

## Prerequisites
- [Module 8: Monitoring, observability and backup](../02-intermediate/08-monitoring-observability-and-backup.md) for Application Insights, alerting and backup fundamentals used to observe event-driven flows.
- [Module 3: Kubernetes on Azure with AKS](./03-kubernetes-on-azure-aks.md) for a comparison point between containerised and serverless hosting.
- [Module 2: Enterprise networking and hybrid connectivity](./02-enterprise-networking-and-hybrid-connectivity.md) for private endpoints and DNS when event sources and consumers must communicate privately.
- Experience writing application code that is triggered by HTTP requests or asynchronous messages.
- Azure CLI 2.60 or later, plus familiarity with distributed system fundamentals such as retries, idempotency and back pressure.

## Choosing a Functions hosting plan
The plan determines cold start behaviour, scale ceiling, timeout, networking and price shape. Flex Consumption is the newer serverless option with virtual network integration, per-function scaling and optional always-ready instances; it is evolving, so verify current limits in the documentation before committing a design.

| Plan | Scaling | Cold start | Networking | Best fit |
| --- | --- | --- | --- | --- |
| Consumption | Event driven to zero | Likely on first request | Limited | Spiky, low-volume workloads where latency is not critical |
| Flex Consumption | Per-function concurrency, scale to zero | Reduced with always-ready instances | Virtual network integration | New serverless workloads needing isolation and scale control |
| Premium | Pre-warmed instances | Minimal | Virtual network integration | Latency-sensitive or high-throughput workloads |
| Dedicated | App Service plan scaling | None while warm | Full App Service features | Predictable load, long-running jobs, private-only estates |
| Container Apps | KEDA based, scale to zero | Configurable minimum replicas | Full container networking | Containerised workloads that still want event-driven scaling |

```mermaid
flowchart TD
    A["Serverless workload requirements"] --> B{"Tolerate cold start latency?"}
    B -->|No| C["Premium plan with pre-warmed instances"]
    B -->|Yes| D{"Need virtual network integration and per-function scale?"}
    D -->|Yes| E["Flex Consumption plan or Container Apps"]
    D -->|No| F{"Very low, spiky volume with minimal cost?"}
    F -->|Yes| G["Consumption plan"]
    F -->|No| H["Dedicated App Service plan for steady load"]
    C --> I["Apply concurrency limits per trigger"]
    E --> I
    G --> I
    H --> I
```

Triggers and bindings keep integration code declarative: a queue trigger with a blob output binding removes boilerplate, and managed identity replaces connection strings in nearly every binding. Instance concurrency is controlled per trigger, so a function that talks to a database with a connection pool ceiling must set concurrency deliberately rather than accepting defaults.

> [!WARNING]
> Consumption and Flex Consumption limits are per application, and database, storage or third-party connection pools are shared across concurrent instances. Bound concurrency before adding a database to a serverless design.

## Durable Functions and stateful orchestration
Durable Functions persist orchestration state in Azure Storage (or a configured backend), which allows long-running workflows, retries and compensation without holding a thread open. Orchestrator code must be deterministic, because it replays history on every wake-up.

```mermaid
stateDiagram-v2
    [*] --> Pending
    state "Activity scheduled" as Scheduled
    state "Activity running" as Running
    state "Waiting for external event" as Waiting
    state "Compensating failure path" as Compensating
    state "Completed" as Completed
    Pending --> Scheduled
    Scheduled --> Running
    Running --> Waiting: timer or human approval expected
    Waiting --> Completed: external event received
    Running --> Compensating: unrecoverable activity failure
    Compensating --> [*]
    Completed --> [*]
```

```mermaid
flowchart LR
    O["Orchestrator receives a batch request"] --> S["Split into shard work items"]
    S --> W1["Activity: process shard one"]
    S --> W2["Activity: process shard two"]
    S --> W3["Activity: process shard three"]
    W1 --> AGG["Aggregate results deterministically"]
    W2 --> AGG
    W3 --> AGG
    AGG --> R["Persist summary and emit completion event"]
    R --> N["Notify calling system through Event Grid"]
```

The canonical patterns map onto real requirements: chaining sequences dependant steps, fan-out/fan-in parallelises and aggregates, the async HTTP API pattern returns a status endpoint for work longer than an HTTP timeout, the monitor pattern polls with durable timers, and the human interaction pattern waits for an external event such as an approval. Concurrency settings such as `maxConcurrentActivityFunctions` should reflect the downstream resource, not the platform maximum.

```json
{
  "version": "2.0",
  "extensions": {
    "durableTask": {
      "maxConcurrentActivityFunctions": 8,
      "maxConcurrentOrchestratorFunctions": 4
    }
  }
}
```

## Logic Apps Consumption versus Standard
Logic Apps is the integration-first option: hundreds of managed connectors, a designer, and first-class B2B EDI support through X12, EDIFACT and AS2 schemas. Standard runs on the single-tenant Azure Functions runtime with built-in connectors, virtual network integration and stateless or stateful workflows, which makes it the more controllable and more portable choice for enterprise integration.

| Dimension | Consumption | Standard |
| --- | --- | --- |
| Hosting | Multi-tenant, per-execution billing | Single-tenant, plan based, can be containerised |
| Networking | Limited private connectivity | Virtual network integration and private endpoints |
| Connectors | Managed connectors, per-call cost | Built-in connectors, some only in Standard |
| Local development and CI/CD | Limited | Visual Studio Code, local runtime, standard deployment pipelines |
| B2B EDI | Integration account required | Built-in, with schema validation and trading partner management |
| Best fit | Simple, low-volume integrations | High-volume enterprise integration and regulated workloads |

Prefer Functions when the logic is code-centric, latency-sensitive or part of an application; prefer Logic Apps when the value is in the connectors, the EDI schemas, the visual workflow and the operational ownership model. Orchestration spanning many systems is usually cleaner as a Durable Functions orchestration with explicit compensation than as a deeply nested Logic App.

## Event Grid, Event Hubs and Service Bus
The three services are routinely confused because all three deliver messages. The distinction is intent: Event Grid dispatches discrete notifications about state changes, Event Hubs ingests high-volume telemetry into a replayable log, and Service Bus brokers enterprise messages with transactional guarantees.

| Aspect | Event Grid | Event Hubs | Service Bus |
| --- | --- | --- | --- |
| Primary intent | Reactive event routing | Telemetry and log-style ingestion | Business messaging and integration |
| Delivery model | Push to subscribers, pull in namespaces | Pull by consumer groups with offsets | Pull with peek-lock or receive-and-delete |
| Ordering | Not guaranteed per subscriber | Guaranteed per partition | Guaranteed within a session or partitioned queue |
| Replay | No, retry only | Yes, by resetting an offset or timestamp | No, replay requires resubmission |
| Fan-out | Many subscribers per topic | Many consumer groups per hub | Topics with subscriptions per subscriber |
| Throughput units | Events per second per region | Throughput units, processing units or dedicated capacity | Messaging units and queue or topic partitioning |
| Dead-lettering | Dead-letter destination for undelivered events | Not applicable, clients track offsets | Built-in dead-letter queue with reason and description |
| Cost driver | Operations | Throughput and retention | Operations and messaging units for Premium |

```mermaid
flowchart LR
    PUB["Publisher sends a CloudEvents payload"] --> TOPIC["Event Grid topic or system topic"]
    TOPIC --> F1["Subscription filter on subject prefix"]
    TOPIC --> F2["Subscription with advanced filters"]
    F1 --> SUB1["Subscriber: Functions endpoint"]
    F2 --> SUB2["Subscriber: Service Bus queue"]
    SUB1 --> OK["Delivery acknowledged"]
    SUB2 --> OK
    SUB1 -.->|Delivery attempt fails| RETRY["Exponential retry for up to 24 hours"]
    RETRY -.->|Still failing| DLQ["Dead letter to a storage container"]
    DLQ --> ALERT["Alert on dead-lettered events"]
```

```mermaid
flowchart LR
    PROD1["Producer with partition key"] --> P1["Partition one ordered log"]
    PROD2["Producer with partition key"] --> P2["Partition two ordered log"]
    P1 --> CG1["Consumer group: stream processing"]
    P2 --> CG1
    P1 --> CG2["Consumer group: cold path archiving"]
    P2 --> CG2
    CG1 --> SA["Stream Analytics or Spark job"]
    CG2 --> CAP["Capture to a storage account in Avro"]
    SA --> ADLS["Analytics sink"]
    SA --> ALERT["Anomaly detection alert"]
```

Two Event Hubs features change integration designs: the Kafka endpoint exposes a hub as a Kafka broker, so existing Kafka producers and consumers need only an endpoint and authentication change, and the schema registry stores Avro schemas with versioning and compatibility rules so producers and consumers agree on the contract before deployment.

> [!NOTE]
> Event Hubs geo-disaster recovery replicates metadata, not data. After a failover, producers and consumers must redirect to the paired namespace, and the events that were not yet consumed at the time of failure are not recovered.

## Service Bus patterns and reliability semantics
Service Bus remains the right choice when a message must be processed once in order, retried, scheduled, or correlated into a workflow.

```mermaid
sequenceDiagram
    participant API as Order API
    participant Q as Session enabled queue
    participant W as Competing consumer worker
    participant DLQ as Dead letter queue
    participant OPS as Operations alerting
    API->>Q: Send message with session ID set to the order ID
    API->>Q: Mark the message ID for duplicate detection
    W->>Q: Accept the session and lock the next message
    Q-->>W: Deliver the ordered message
    W->>Q: Complete on success
    W->>Q: Abandon for retry on transient failure
    Q-->>W: Redeliver until max delivery count
    W->>Q: Dead letter with a reason after max delivery count
    Q->>DLQ: Store the message with failure metadata
    DLQ->>OPS: Alert and surface the message for reprocessing
```

Practical rules that hold up in production: enable duplicate detection for idempotent senders and make consumers idempotent anyway, use sessions when per-entity ordering is required, use scheduled messages instead of timer-driven polling, keep transactions scoped to a single entity, and always alert on the dead-letter queue depth rather than discovering it during an incident.

```mermaid
quadrantChart
    title Messaging service fit
    x-axis Ordering and transactional control low --> Ordering and transactional control high
    y-axis Throughput and replay low --> Throughput and replay high
    quadrant-1 High throughput and high control
    quadrant-2 High throughput with limited control
    quadrant-3 Low throughput with limited control
    quadrant-4 Low throughput with high control
    "Event Grid notifications": [0.25, 0.3]
    "Event Hubs streaming": [0.6, 0.9]
    "Service Bus queues": [0.85, 0.45]
    "Service Bus sessions": [0.95, 0.5]
```

## Concurrency, ordering and exactly-once realities
- Every service in this module is at-least-once. Design consumers to be idempotent using a natural key, an idempotency store, or the inbox/outbox pattern.
- Ordering is a property of the partition, session or queue you chose, never of the service as a whole. Scaling consumers across partitions scales throughput and relaxes ordering together.
- Exactly-once delivery does not exist end to end. Duplicate detection narrows the window at the broker; the consumer must still tolerate repeats.
- Back pressure must be explicit: bound concurrency per instance, set maximum delivery counts, reserve capacity, and monitor lag (Event Hubs offset lag, Service Bus active message count, queue trigger backlog).
- Poison messages need a route out. Dead-letter queues without alerting are silent data loss.
- Timeouts differ per service: HTTP-triggered functions, Logic Apps actions, Service Bus lock duration and Event Hubs consumer time all need matching client-side timeouts.

## Hands-on lab: an event-driven order flow with ordering, retries and dead-lettering
Build a small flow that exercises every semantic claim in this module.

**Phase 1 — Create the messaging resources.**
```bash
az servicebus namespace create --name sb-contoso-orders --resource-group rg-contoso-events --sku Premium
az servicebus queue create --namespace-name sb-contoso-orders --resource-group rg-contoso-events \
  --name orders --enable-session true --enable-duplicate-detection true --duplicate-detection-history-time-window PT10M --max-delivery-count 5
az eventhubs namespace create --name eh-contoso-telemetry --resource-group rg-contoso-events --sku Standard --enable-auto-inflate true --maximum-throughput-units 10
az eventhubs eventhub create --namespace-name eh-contoso-telemetry --resource-group rg-contoso-events --name telemetry --partition-count 8 --retention-time 24
```
Expected outcome: a session-enabled queue with duplicate detection and a partitioned hub with auto-inflate.

**Phase 2 — Deploy the order API and worker.** Deploy a Function App with a Flex Consumption plan and a system-assigned identity, grant it `Azure Service Bus Data Owner` on the namespace, and enable virtual network integration. The API sends messages with the order ID as the session ID and message ID. Expected outcome: ordering per order ID is preserved even with multiple worker instances.

**Phase 3 — Exercise failure paths.** Send a message that always fails, watch the delivery count increment, and confirm the message lands in the dead-letter queue with a reason. Then send a duplicate message ID and confirm duplicate detection suppresses it. Expected outcome: `az servicebus queue show` reports the dead-letter count, and duplicate sends do not create a second message.

**Phase 4 — Stream telemetry and replay.** Publish events to Event Hubs, consume with a consumer group, stop the consumer, then resume from a saved offset. Expected outcome: the consumer resumes from the checkpoint rather than the beginning, and a second consumer group independently archives all events.

**Phase 5 — Wire notifications.** Add an Event Grid subscription on the storage account used for dead-lettered messages, filtered to the dead-letter subject, delivering to a Functions endpoint that raises an alert. Expected outcome: a dead-lettered message produces a notification within seconds.

**Phase 6 — Teardown.** Delete the lab resource groups once evidence and metrics are captured.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Bound concurrency per trigger | Protects downstream resources | Set instance and activity concurrency from database or API capacity limits |
| Make every consumer idempotent | Every service delivers at least once | Use natural keys with an idempotency store, or the inbox/outbox pattern |
| Alert on dead-letter and lag metrics | Silent failure is the most expensive failure | Alert on dead-letter depth, active message count and offset lag |
| Choose ordering deliberately | Ordering limits throughput by design | Use sessions or partitions per business entity, not globally |
| Prefer managed identity bindings | Removes secrets and rotation work | Use identity-based triggers and bindings everywhere supported |
| Keep orchestrator code deterministic | Replay rebuilds state from history | No random values, no direct clocks, no I/O inside orchestrators |
| Budget for retention and replay | Replay is a core Event Hubs value | Set retention and capture deliberately, and monitor storage growth |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Duplicate business operations | At-least-once delivery with non-idempotent consumer | Add an idempotency key check before side effects |
| Messages processed out of order | Competing consumers on a non-session queue | Enable sessions keyed by entity, or process per partition with a single consumer |
| Functions scale up and database errors spike | Unbounded concurrency against a fixed connection pool | Lower concurrency limits, add pooling or a queue-based load levelling layer |
| Cold start latency breaches an SLA | Consumption plan with infrequent traffic | Move to Premium with pre-warmed instances or Flex Consumption with always-ready |
| Events silently disappear | Retry exhausted without a dead-letter destination | Configure a dead-letter destination and alert on it |
| Orchestration fails after a code change | Non-deterministic orchestrator logic | Move clocks, randomness and I/O into activities |
| Consumer reprocesses everything after a restart | Offset never checkpointed | Checkpoint on a schedule or batch boundary, not per event |

## Knowledge check
1. **Q:** When is Event Hubs the wrong choice for command-style messaging?  **A:** When you need transactional processing, per-message dead-lettering with a reason, or scheduled delivery; those are Service Bus capabilities, and Event Hubs is a replayable log rather than a broker.
2. **Q:** What makes ordering possible in Service Bus?  **A:** Sessions, which lock a set of related messages so a single receiver processes them in order, or partitioned queues where a partition key routes related messages consistently.
3. **Q:** Why must Durable Functions orchestrators be deterministic?  **A:** The runtime replays orchestration history to rebuild state after each wake-up, so non-deterministic values would produce different results on replay.
4. **Q:** What does Event Hubs geo-disaster recovery actually replicate?  **A:** Namespace metadata and configuration, not message data; after failover, clients redirect to the paired namespace and unconsumed events may be lost.
5. **Q:** Why is a dead-letter queue without alerting dangerous?  **A:** Messages that exceed the delivery count leave the active path permanently, so without alerts the failure is invisible until a business process is found missing data.

## Further reading
- [Azure Functions hosting options](https://learn.microsoft.com/azure/azure-functions/functions-scale)
- [Durable Functions patterns](https://learn.microsoft.com/azure/azure-functions/durable/durable-functions-overview)
- [Logic Apps Standard versus Consumption](https://learn.microsoft.com/azure/logic-apps/single-tenant-overview-compare)
- [Event Grid delivery and retry](https://learn.microsoft.com/azure/event-grid/delivery-and-retry)
- [Event Hubs features and terminology](https://learn.microsoft.com/azure/event-hubs/event-hubs-features)
- [Service Bus queues, topics and subscriptions](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-messaging-overview)

## Next steps
- [Next: DevOps and CI/CD at scale](./05-devops-and-cicd-at-scale.md)
