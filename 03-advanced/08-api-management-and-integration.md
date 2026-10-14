# API Management and Integration

> Expose services through a governed gateway and integrate systems with patterns that survive retries, partial failure and version change.

API Management is where policy, identity and observability converge for every inbound call, provided the runtime is deployed with the right networking and tier. Integration is where asynchronous coordination, B2B flows and on-premises connectivity live, and where orchestration and choreography choices determine how much coupling you accept. This module covers API Management in depth, including its newer v2 tiers and AI gateway role, then the integration patterns that hold up under production failure modes.

## Learning objectives
- Select an API Management tier, including v2 tiers and the self-hosted gateway, based on networking, scale and cost requirements.
- Write gateway policies for authentication, rate limiting and quota, caching, transformation, backend pools and retry.
- Manage the API lifecycle with versions, revisions, workspaces, Developer Portal and API Center governance.
- Design integration flows with the correct choice between orchestration and choreography, and between Logic Apps, Durable Functions and messaging.
- Apply Service Bus patterns such as competing consumers, priority queues, request-reply and message sessions.
- Make webhooks, callbacks and on-premises connectivity reliable with Event Grid, Azure Relay and the on-premises data gateway.

## Prerequisites
- [Module 2: App Service and web hosting](../02-intermediate/02-app-service-and-web-hosting.md) for the hosting options that typically sit behind an API gateway.
- [Module 4: Serverless and event-driven architecture](./04-serverless-and-event-driven-architecture.md) for Service Bus, Event Grid and Functions behaviour used throughout this module.
- [Module 2: Enterprise networking and hybrid connectivity](./02-enterprise-networking-and-hybrid-connectivity.md) for virtual network injection, private endpoints and DNS for internal gateways.
- [Module 6: Advanced security architecture](./06-advanced-security-architecture.md) for identity, key management and least-privilege access to backends.
- Experience designing HTTP APIs, including authentication flows such as OAuth 2.0 and OpenID Connect.

## API Management architecture and tiers
API Management separates the gateway, the management plane and the developer portal. The gateway is the runtime that matters for latency, networking and availability, and it is the component whose tier and placement you must choose deliberately.

| Tier | Networking | Scale and isolation | Typical use |
| --- | --- | --- | --- |
| Consumption | No VNet injection, regional scaling | Serverless, per-call billing | Highly variable or low traffic external APIs |
| Basic v2 and Standard v2 | Standard v2 supports outbound VNet integration, inbound private endpoint | Faster provisioning, simpler operations than classic tiers | New deployments where classic VNet injection is not required |
| Premium v2 | Outbound VNet integration plus inbound private networking | Multi-region gateway deployment and higher scale | Enterprise APIs needing private access and resilience |
| Premium classic | Full internal or external VNet injection | Multi-region, availability zones, highest scale | Existing estates with strict network injection requirements |
| Self-hosted gateway | Runs wherever containers run, including on-premises | Useful for hybrid and edge APIs | Regulated environments where traffic must not leave a network |

```mermaid
flowchart LR
    CLIENT1["External clients"] --> FD["Azure Front Door with WAF"]
    CLIENT2["Internal callers in a spoke VNet"] --> PE["Private endpoint to the gateway"]
    FD --> GW["API Management gateway with policies"]
    PE --> GW
    GW --> B1["App Service backend with private endpoint"]
    GW --> B2["AKS service through internal load balancer"]
    GW --> B3["Azure OpenAI or AI Foundry endpoint with token limits"]
    GW --> B4["Logic Apps Standard workflow"]
    GW --> SH["Self-hosted gateway in an on-premises Kubernetes cluster"]
    SH --> ONPREM["On-premises APIs over ExpressRoute"]
    GW --> MON["Application Insights and Log Analytics"]
```

> [!NOTE]
> The v2 tiers use a different network model from classic tiers: you get outbound virtual network integration plus inbound private endpoints rather than full subnet injection. Confirm current behaviour and regional availability in the documentation before designing around it.

## Policies in depth
Policies are XML fragments evaluated in four sections: inbound, backend, outbound and on-error. Order matters inside a section, and the effective policy at the operation level overrides rather than merges with the API level, so inheritance is a common source of surprise.

```xml
<policies>
  <inbound>
    <base />
    <validate-jwt header-name="Authorization" failed-validation-httpcode="401"
                  require-scheme="Bearer" output-token-variable-name="jwt">
      <openid-config url="https://login.microsoftonline.com/&lt;tenant-id&gt;/v2.0/.well-known/openid-configuration" />
      <required-claims>
        <claim name="aud" match="any">
          <value>api://contoso-orders</value>
        </claim>
      </required-claims>
    </validate-jwt>
    <rate-limit-by-key calls="300" renewal-period="60" counter-key="@(context.Subscription.Id)"
                       increment-condition="@(context.Response.StatusCode &gt;= 200)" />
    <quota-by-key calls="1000000" renewal-period="86400" counter-key="@(context.Subscription.Id)" />
    <cache-lookup vary-by-developer="false" vary-by-developer-groups="false" />
    <set-backend-service backend-id="orders-backend-pool" />
    <llm-token-limit counter-key="@(context.Subscription.Id)" tokens-per-minute="20000"
                     estimate-prompt-tokens="true" remaining-tokens-header-name="x-remaining-tokens" />
  </inbound>
  <backend>
    <retry condition="@(context.Response.StatusCode == 503)" count="3" interval="2" delta="2" first-fast-retry="true">
      <forward-request buffer-request-body="true" />
    </retry>
  </backend>
  <outbound>
    <base />
    <cache-store duration="120" />
    <set-header name="x-correlation-id" exists-action="override">
      <value>@(context.RequestId.ToString())</value>
    </set-header>
  </outbound>
  <on-error>
    <base />
    <set-body>@(new JObject(new JProperty("correlationId", context.RequestId)).ToString())</set-body>
  </on-error>
</policies>
```

| Policy concern | Policy | Design note |
| --- | --- | --- |
| Authentication | `validate-jwt`, `authentication-managed-identity` | Validate tokens at the edge so backends can trust the gateway |
| Throttling | `rate-limit-by-key`, `quota-by-key` | Key on subscription, tenant or user, and decide whether upstream failures count |
| Caching | `cache-lookup`, `cache-store`, `cache-lookup-value` | Cache only safe responses, and vary by the identity attributes that matter |
| Resilience | `retry`, `set-backend-service` with pools | Retry only idempotent operations, and prefer timeout budgets over blind retries |
| Transformation | `set-body`, `set-header`, `json-to-xml`, `liquid` | Keep transformation thin; heavy mapping belongs in the backend |
| AI gateway | `llm-token-limit`, `llm-emit-token-metric` | Apply per-tenant token budgets and emit usage metrics for chargeback |

API Management also acts as an AI gateway in front of Azure AI Foundry model endpoints, providing token-based limiting, semantic caching, load balancing across deployments and consistent authentication so model consumers never hold provider keys.

## Lifecycle, governance and API Center
Versions expose a new contract (`v2`) while revisions change an implementation without changing the contract. Publish revisions to a non-production audience, test them, then make them current. Retire versions on a published schedule with deprecation notices in the developer portal rather than disabling consumers abruptly.

```mermaid
stateDiagram-v2
    [*] --> Designed
    state "Designed and specified in OpenAPI" as Designed
    state "Revision deployed but not current" as Revision
    state "Published as current version" as Published
    state "Deprecated with communication" as Deprecated
    state "Retired and removed" as Retired
    Designed --> Revision
    Revision --> Published: tests pass and consumers notified
    Published --> Deprecated: replacement version available
    Deprecated --> Retired: sunset date reached
    Deprecated --> Published: sunset extended
    Retired --> [*]
```

Combine API Management with API Center for a governed inventory: register every API together with its lifecycle stage, owner and compliance requirements, then use analysis to find APIs that break organisational rules such as missing authentication, weak specifications or an out-of-support backend. Products and subscriptions express commercial and access packaging; workspaces let platform teams delegate API administration per team without sharing a single subscription-wide role assignment.

## Orchestration versus choreography
Orchestration puts one component in charge of the flow, which makes the state visible and compensation explicit. Choreography publishes events and lets participants react, which reduces central coupling and increases the difficulty of reasoning about end-to-end state.

```mermaid
flowchart TD
    A["Business process spanning several systems"] --> B{"Is the complete flow state needed for support or compliance?"}
    B -->|Yes| C["Orchestration with Durable Functions or Logic Apps"]
    B -->|No| D{"Do participants own their own steps independently?"}
    D -->|Yes| E["Choreography with Event Grid and Service Bus"]
    D -->|No| F["Orchestration with explicit compensating steps"]
    C --> G{"Long running with human steps?"}
    G -->|Yes| H["Logic Apps with approvals and B2B connectors"]
    G -->|No| I["Durable Functions orchestration with activities"]
    E --> J["Event driven consumers with idempotent handlers"]
    F --> K["Saga state machine with compensation on failure"]
```

- **B2B and EDI.** For trading partner integration, Logic Apps provides X12, EDIFACT and AS2 processing with trading partner agreements, schema validation and acknowledgements; keep agreements in source control and promote them with the same pipeline as workflows.

```mermaid
flowchart LR
    subgraph edge["Edge layer"]
        APIM["API Management with JWT validation and throttling"]
        FD["Front Door with WAF and global routing"]
    end
    subgraph orch["Coordination layer"]
        DUR["Durable Functions orchestrator"]
        BUS["Service Bus topics and queues"]
        EG["Event Grid topics and subscriptions"]
    end
    subgraph sys["Systems of record"]
        ERP["ERP through the on-premises data gateway"]
        CRM["Customer platform API"]
        DB["Azure SQL"]
    end
    FD --> APIM
    APIM --> DUR
    APIM --> BUS
    DUR --> ERP
    DUR --> CRM
    DUR --> DB
    BUS --> CRM
    BUS --> DB
    EG --> DUR
    EG --> NOTIFY["Notification service and webhooks"]
```

## Service Bus integration patterns
- **Competing consumers.** Several receivers on one queue for scale, with at-least-once semantics and therefore idempotent handlers.
- **Priority queues.** Separate queues for premium and standard traffic with different consumer counts, rather than a single queue with a priority property.
- **Request-reply.** The requester sets `ReplyTo` and a `CorrelationId`, the responder replies to the queue or session named in `ReplyTo`, and the client matches responses by correlation identifier.
- **Message sessions.** Session-enabled queues or subscriptions lock all messages with the same session ID to one receiver, which delivers per-entity ordering and enables stateful session handling.
- **Scheduled and deferred messages.** Schedule for future delivery, defer for out-of-order handling, and always recycle abandoned work rather than leaving it in flight.

```mermaid
sequenceDiagram
    participant C as Client service
    participant REQ as Request queue
    participant W as Worker pool
    participant REP as Reply queue
    C->>REQ: Send message with ReplyTo and CorrelationId
    W->>REQ: Receive with peek lock
    W->>REQ: Complete after processing
    W->>REP: Send reply with the same CorrelationId
    C->>REP: Receive matching reply by CorrelationId
    REP-->>C: Correlated response or timeout handling
```

## Webhooks, callbacks and on-premises connectivity
Webhook delivery is a reliability problem, not a feature. Let Event Grid own retries and dead-lettering for event notifications rather than hand-rolling HTTP retry logic, and validate webhook subscriptions properly: Event Grid validates endpoint ownership either with a validation event that the endpoint echoes or with the validation handshake using a code. For bidirectional integrations with workloads that cannot accept inbound connections, use Azure Relay Hybrid Connections or the on-premises data gateway rather than a reverse-engineered tunnel.

```mermaid
flowchart TD
    SYS["System of record"] --> TOPIC["Event Grid topic or system topic"]
    TOPIC --> SUB["Event subscription with filters and CloudEvents schema"]
    SUB --> EP["Consumer endpoint with validation handshake"]
    EP -->|200 acknowledged| DONE["Delivery recorded in metrics"]
    EP -.->|Non success response| RETRY["Exponential backoff retries"]
    RETRY -.->|Retries exhausted after the delivery window| DL["Dead letter to storage"]
    DL --> ALERT["Alert, triage and replay tooling"]
    TOPIC --> PULL["Pull delivery consumer in an Event Grid namespace"]
    PULL --> STREAM["Stream processing job"]
```

## Idempotency and exactly-once realities
No combination of gateway, broker and client provides end-to-end exactly-once delivery. Design for at-least-once with idempotent effects: accept an `Idempotency-Key` header at the gateway, store the key with the resulting response and a TTL, and return the stored response for a repeat. In messaging, enable duplicate detection for senders and make handlers idempotent as well, because duplicate detection alone does not cover redelivery after a lock expiry.

| Guarantee | Where it holds | Where it fails |
| --- | --- | --- |
| At-most-once | Receive-and-delete in Service Bus | Message loss on crash after receive |
| At-least-once | Peek-lock, Event Grid retries, Functions triggers | Duplicate side effects without idempotency |
| Ordered delivery | Sessions or a single partition consumer | Parallel consumers across partitions |
| Exactly-once at the broker | Duplicate detection within its time window | Redelivery after lock expiry or client retry |
| Exactly-once end to end | Nowhere | Always assume duplicates and design for them |

```mermaid
quadrantChart
    title API Management tier fit
    x-axis Cost low --> Cost high
    y-axis Isolation and scale low --> Isolation and scale high
    quadrant-1 Costly and highly isolated
    quadrant-2 Cheap and highly isolated
    quadrant-3 Cheap and less isolated
    quadrant-4 Costly and less isolated
    "Consumption": [0.15, 0.2]
    "Basic v2 and Standard v2": [0.35, 0.45]
    "Premium v2": [0.8, 0.85]
    "Premium classic with VNet injection": [0.9, 0.8]
```

## Hands-on lab: a governed API in front of an asynchronous integration
Publish an API through a private gateway, protect it with policy, and connect it to an asynchronous backend.

**Phase 1 — Provision the gateway and an API.**
```bash
az apim create --name apim-contoso --resource-group rg-contoso-api --publisher-email "platform@contoso.example" \
  --publisher-name "Contoso Platform" --sku-name StandardV2 --location westeurope
az apim api import --service-name apim-contoso --resource-group rg-contoso-api --path orders \
  --api-id orders-api --specification-format OpenApiJson --specification-url "https://example.internal/orders.json"
```
Expected outcome: the API appears in the gateway with operations imported from OpenAPI.

**Phase 2 — Apply policy.** Attach the policy from this module to the API, replacing the placeholder tenant, and add a backend definition pointing at the asynchronous front end. Expected outcome: unauthenticated calls return 401 and calls exceeding the limit return 429.

**Phase 3 — Publish the asynchronous contract.** Accept `POST /orders`, enqueue a message on the session-enabled Service Bus queue, return 202 with a status URL, and let a worker process the message and write the result to storage. Expected outcome: repeated posts with the same idempotency key produce one order.

**Phase 4 — Network isolation.** Create a private endpoint for the gateway, resolve it through the hub Private DNS zone, and disable public network access where the tier supports it. Expected outcome: the API is reachable from inside the spoke VNet and not from the internet.

**Phase 5 — Lifecycle and governance.** Create a `v2` version with a changed contract, publish a revision with a fix, mark `v1` deprecated, register both in API Center, and confirm the compliance analysis. Expected outcome: the inventory shows lifecycle stage and owners, with `v1` flagged as deprecated.

**Phase 6 — Resilience testing.** Force the backend to return 503, confirm retries occur, then exceed the retry budget and verify the caller receives a structured error with a correlation identifier that links to Application Insights. Expected outcome: no unhandled 500 responses and a traceable correlation identifier.

**Phase 7 — Teardown.** Delete the resource groups, retaining API exports and configuration as source-controlled artefacts.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Keep policy thin and versioned | Gateway logic is hard to test and upgrade | Prefer small fragments in source control, avoid heavy transformation |
| Validate tokens at the edge | Backends should not reimplement authentication | `validate-jwt` with audience and issuer checks, then forward identity claims |
| Throttle per consumer, not globally | Global limits let one consumer starve others | Key on subscription or tenant with separate quotas |
| Deploy front end and backend together as code | Portal-only configuration cannot be reviewed | Bicep with APIM resources or the APIM DevOps resource kit |
| Own webhook delivery in Event Grid | Hand-rolled retries lose events | Event subscriptions with filters, retries and dead-letter destinations |
| Publish idempotency contracts | Retries are unavoidable in distributed systems | `Idempotency-Key` header with stored responses and TTL |
| Retire versions on a schedule | Unexpected removal breaks consumers | Deprecation window, portal notices and usage reports before retirement |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Policy works for one operation and not another | Operation-level policy without `<base />` | Include `<base />` in the correct order to inherit parent policy |
| Gateway returns 500 from the backend with no detail | Backend errors masked by the gateway | Enable `on-error` logging and correlate with Application Insights |
| Rate limit blocks legitimate batch jobs | One key applies to all callers | Add per-key policies or a separate product for internal batch consumers |
| Duplicate orders created on retry | Non-idempotent POST handling | Idempotency key, unique constraint in the database, and deduplicated status responses |
| Webhook consumer stops receiving events | Endpoint validation failed after redeployment | Re-validate subscriptions and monitor delivery metrics and dead letters |
| Internal API unreachable after VNet changes | DNS record missing for the gateway private endpoint | Link the private DNS zone to every VNet that consumes the gateway |
| On-premises calls fail intermittently | Single gateway or relay node | Deploy multiple relay listeners or gateway instances across hosts |

## Knowledge check
1. **Q:** What does a service revision change compared with a version?  **A:** A revision changes the implementation of a version without changing the contract, while a version introduces a new contract and has its own path or header-based selection.
2. **Q:** Why must retries in the gateway be restricted to idempotent operations?  **A:** Retrying a non-idempotent operation can create duplicate business effects such as double orders or double payments.
3. **Q:** When is choreography preferable to orchestration?  **A:** When participants can own their steps independently, end-to-end state is not required for support or compliance, and reducing central coupling matters more than flow visibility.
4. **Q:** How does a request-reply pattern work over Service Bus?  **A:** The requester sets `ReplyTo` and a `CorrelationId`, the receiver processes and replies to that destination with the same correlation identifier, and the client matches the response.
5. **Q:** Why is exactly-once delivery not achievable end to end?  **A:** Multiple hops, lock expiry, client retries and non-transactional side effects each admit duplicates, so correctness must come from idempotent consumers rather than a delivery guarantee.

## Further reading
- [API Management tiers and features](https://learn.microsoft.com/azure/api-management/api-management-features)
- [API Management policy reference](https://learn.microsoft.com/azure/api-management/api-management-policies)
- [API Management as an AI gateway](https://learn.microsoft.com/azure/api-management/genai-gateway-capabilities)
- [Azure API Center](https://learn.microsoft.com/azure/api-center/overview)
- [Service Bus message sessions](https://learn.microsoft.com/azure/service-bus-messaging/message-sessions)
- [Azure Relay Hybrid Connections](https://learn.microsoft.com/azure/azure-relay/relay-hybrid-connections-protocol)

## Next steps
- [Next: Reliability engineering and disaster recovery](./09-reliability-engineering-and-disaster-recovery.md)
