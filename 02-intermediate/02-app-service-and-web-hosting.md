# App Service and Web Hosting

> Host web apps and APIs on a managed platform without owning an operating system, while still controlling scale, networking and release safety.

App Service is Azure's HTTP-first platform service. You deploy code or a container, choose a plan, and let the platform handle OS patching, load balancing, TLS termination and scaling. The interesting work is not "how do I publish" but which tier matches the workload, how traffic arrives and leaves, and how you release without downtime.

## Learning objectives

- Map a workload to an App Service plan tier and explain per-app versus per-plan scaling.
- Release safely with deployment slots, warm-up and slot swap mechanics.
- Control inbound and outbound network paths with access restrictions, service tags, VNet integration and private endpoints.
- Configure custom domains and managed certificates, and validate health checks.
- Compare App Service with Static Web Apps and App Service Environment v3, and choose.
- Use App Service diagnostics and slots as a canary before a full production release.

## Prerequisites

- [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md)
- [Virtual machines in depth](./01-virtual-machines-in-depth.md)
- A subscription and Azure CLI 2.60 or later, with an existing resource group.

## Plans and tiers

An App Service plan is the unit of compute. Every app in a plan shares the same instances, so scaling the plan scales all of its apps together. That makes a plan a blast-radius and cost boundary, not just a billing object: put a noisy app in its own plan.

| Tier | Isolation | Scale out | Slots | Typical use |
| --- | --- | --- | --- | --- |
| Free and Shared | Shared front end | No autoscale | None | Evaluation only, no SLA |
| Basic | Dedicated | Manual up to three | None | Dev/test on dedicated hardware |
| Standard | Dedicated | Autoscale | Five per app | Small production workloads |
| Premium v3 | Dedicated, faster hardware | Autoscale, more instances | Twenty per app | Production with slots and zones |
| Isolated v2 | Dedicated in an App Service Environment | Autoscale to the environment limit | Twenty per app | Regulated or heavily isolated workloads |

Per-app scaling is a Premium v3 and Isolated v2 capability that lets an app scale independently of its plan. It is what makes dense packaging viable: many small apps in one plan, with only the busy app growing.

```mermaid
flowchart TD
    A["Web workload"] --> B{"Needs a private inbound address"}
    B -->|Yes| C["App Service Environment v3 or private endpoint"]
    B -->|No| D{"Needs slots and autoscale"}
    D -->|No| E["Basic plan for dev or test"]
    D -->|Yes| F{"Regulated isolation"}
    F -->|Yes| G["Isolated v2 plan"]
    F -->|No| H{"High throughput per instance"}
    H -->|Yes| I["Premium v3 plan"]
    H -->|No| J["Standard plan"]
```

```mermaid
quadrantChart
    title App Service tiers by relative cost and capability
    x-axis Low cost --> High cost
    y-axis Limited scale --> Full platform features
    quadrant-1 Enterprise isolation
    quadrant-2 Production ready
    quadrant-3 Evaluation only
    quadrant-4 Dev and test
    Free and Shared: [0.05, 0.08]
    Basic: [0.20, 0.25]
    Standard: [0.45, 0.55]
    Premium v3: [0.72, 0.85]
    Isolated v2: [0.95, 0.95]
```

## Deployment slots and swap mechanics

A slot is a live app instance with its own hostname, configuration and content, running on the same plan. **Staging** is only a convention — any name works, and non-production slots are also the place to run warm-up traffic.

```mermaid
sequenceDiagram
    participant DEV as Developer or pipeline
    participant STG as Staging slot
    participant SRC as Platform swap engine
    participant PRD as Production slot
    DEV->>STG: Deploy new build
    STG->>STG: Run application warm-up
    DEV->>SRC: az webapp deployment slot swap
    SRC->>STG: Apply production configuration values
    SRC->>PRD: Warm up production content
    SRC->>PRD: Route production traffic to new revision
    SRC-->>DEV: Swap completed
    Note over STG,PRD: The old build now serves the staging hostname
```

Two behaviours matter operationally. First, settings marked as **slot settings** travel with the app during a swap, while non-slot settings stay with the slot — that is how you keep `ASPNETCORE_ENVIRONMENT` staging during warm-up and production after the swap. Second, a swap is not instant: it warms the target before the traffic switch, which means a slow-starting app needs enough instances and a health check to be safe.

```mermaid
stateDiagram-v2
    [*] --> Cold
    Cold --> Warm : Instance starts and responds to health probe
    Warm --> Live : Slot receives traffic
    Live --> Warm : Swap moves traffic away
    Warm --> Rotated : New build deployed to slot
    Rotated --> [*] : Old build deleted
```

## Inbound and outbound networking

Inbound and outbound paths are configured separately and are commonly confused.

```mermaid
flowchart LR
    NET["Internet or corporate network"] --> AR{"Access restrictions and service tags"}
    AR -->|Allowed| APP["App Service app"]
    AR -->|Denied| BLOCK["403 Forbidden"]
    VNET["VNet subnet"] -->|Outbound only| APP
    PE["Private endpoint"] -->|Private inbound address| APP
    APP -->|Outbound via delegated subnet| DB["Azure SQL private endpoint"]
```

| Requirement | Construct | Direction | Notes |
| --- | --- | --- | --- |
| Hide the public hostname | Private endpoint | Inbound | Public access can be disabled; DNS must resolve to the private address |
| Allow only a partner IP range | Access restrictions with service tags | Inbound | Ordered allow and deny rules, evaluated before the app |
| Reach a private database | Regional VNet integration | Outbound | Requires a delegated subnet and private DNS |
| Reach on-premises over a VPN | Hybrid Connections or VNet integration | Outbound | Hybrid Connections need only an on-premises agent |
| Fixed outbound address | NAT gateway on the integrated subnet | Outbound | Otherwise outbound addresses are plan-dependent |

> [!IMPORTANT]
> VNet integration affects **outbound** traffic only. It does not make the app privately reachable. Inbound privacy requires a private endpoint or an App Service Environment.

## Domains, certificates and health checks

Custom domains are validated either by a CNAME record for a subdomain or a TXT and A record pair for an apex domain. App Service **managed certificates** are free, issued by the platform, and renew automatically, which removes most certificate expiry incidents. Bring your own certificate when you need a certificate authority you control or a wildcard on a domain you terminate elsewhere.

```mermaid
flowchart TD
    D["Custom domain request"] --> T{"Subdomain or apex"}
    T -->|Subdomain| C["Create CNAME to the app hostname"]
    T -->|Apex| A["Create A and asuid TXT records"]
    C --> V{"Validation passes"}
    A --> V
    V -->|Yes| B["Bind the domain"]
    B --> M{"Need a specific CA or wildcard"}
    M -->|No| MC["Use a managed certificate"]
    M -->|Yes| BYO["Import a Key Vault certificate"]
```

Health checks probe a path on every instance and remove unhealthy instances from the load balancer rotation. Use a lightweight endpoint that verifies dependencies you actually care about, and pair it with **Auto heal** rules that recycle an instance after repeated failures or unexpected status codes.

## Deployment methods

| Method | Best for | Notes |
| --- | --- | --- |
| Zip deploy | Simple, repeatable pipelines | `az webapp deploy` uploads a build artefact, no build on the platform |
| GitHub Actions | Repository-driven teams | Uses workload identity federation instead of publish profiles |
| Container deployment | Non-.NET runtimes or custom bases | Pulls from Azure Container Registry or another registry |
| Run from package | Read-only, faster cold start | The mounted artefact is immutable while running |

```mermaid
flowchart LR
    GIT["GitHub repository"] --> BLD["Build and test"]
    BLD --> ART["Artefact or image"]
    ART --> STG["Staging slot"]
    STG --> HC{"Health check passes"}
    HC -->|Yes| SWAP["Swap to production"]
    HC -->|No| HALT["Abort release and alert"]
```

Azure Static Web Apps is a separate service for static front ends with optional serverless API functions. It provides global distribution, GitHub and Azure DevOps integration and free TLS, but no VNet integration, no slots and no Windows runtime. Choose it for a JavaScript front end with a light API, and choose App Service when you need a long-running server, custom networking or a Windows stack.

## App Service Environment and diagnostics

App Service Environment v3 is a fully isolated, single-tenant deployment of App Service inside your VNet. It supports inbound and outbound private-only configurations, dedicated front ends and larger instance counts, and it is the answer when policy forbids a public platform. It is also the most expensive option, and it requires its own subnet with delegated management.

**App Service diagnostics** is a built-in investigative experience: it detects common configuration problems, shows deployment history, connector status and platform-level events without requiring you to enable logging first. Combine it with Application Insights for request-level telemetry.

## Hands-on lab: A slot-based release behind access restrictions

```bash
export RG=rg-appservice-lab
export PLAN=plan-web-lab
export APP=app-web-<uniquename>
az group create --name $RG --location swedencentral
az appservice plan create --resource-group $RG --name $PLAN \
  --sku P0v3 --is-linux --number-of-workers 2
az webapp create --resource-group $RG --plan $PLAN --name $APP --runtime "DOTNET|8.0"
```

**What just happened:** a Premium v3 plan with two workers exists and the app runs on it. Expect `"state": "Running"` from `az webapp show`.

```bash
az webapp deployment slot create --resource-group $RG --name $APP --slot staging
az webapp deploy --resource-group $RG --name $APP --slot staging \
  --src-path ./dist/app.zip --type zip
az webapp config appsettings set --resource-group $RG --name $APP \
  --slot staging --slot-settings ASPNETCORE_ENVIRONMENT=Production
```

**What just happened:** a staging slot received the build, and the environment variable is now a slot setting, so it keeps its value through a swap instead of following the content.

```bash
az webapp config access-restriction add --resource-group $RG --name $APP \
  --rule-name allow-corp --action Allow --ip-address 203.0.113.0/24 --priority 100
az webapp config access-restriction add --resource-group $RG --name $APP \
  --rule-name deny-all --action Deny --ip-address 0.0.0.0/0 --priority 200
az webapp deployment slot swap --resource-group $RG --name $APP \
  --slot staging --target-slot production
```

**What just happened:** the app now accepts traffic only from the example corporate range, and production serves the staging build after a warm-up. Verify with `az webapp deployment slot list`, then remove everything with `az group delete --name $RG --yes --no-wait`.

## Best practices

| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Use slots for every production release | Avoids downtime and gives a rollback path | Deploy to staging, verify health, then swap |
| Mark environment settings as slot settings | Prevents production configuration leaking into warm-up | Use `--slot-settings` for environment values |
| Separate noisy apps into their own plans | Plan-wide scaling means one app can starve others | Isolate high-traffic apps and use per-app scaling |
| Prefer managed certificates | Removes expiry as a failure mode | Bind the domain and enable the managed certificate |
| Detect bad releases automatically | Manual verification does not scale | Enable health check plus Auto heal rules |
| Configure inbound and outbound separately | They use different constructs | Private endpoint for inbound, VNet integration for outbound |

## Common pitfalls

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Private endpoint created but the app still resolves publicly | Private DNS zone not linked to the VNet | Link the zone and verify with `nslookup` |
| Outbound call to a private database times out | VNet integration missing or subnet not delegated | Add regional VNet integration and a private DNS zone |
| App restarts after a swap | Not enough warm-up capacity for the start time | Increase instances or reduce start time |
| Custom domain works, apex fails | Missing A or `asuid` TXT record | Add both records and revalidate |
| Scale-out does not help throughput | Bottleneck is downstream, for example a database | Scale the dependency or add caching |
| Staging and production share one database unexpectedly | Connection string was not a slot setting | Convert it to a slot setting |
| 403 on every request after restrictions | Deny-all rule ordered before the allow rule | Lower the priority number of the allow rule |

## Knowledge check

1. **Q:** What is the unit of scaling in App Service? **A:** The plan. All apps in a plan share instances unless per-app scaling is enabled on Premium v3 or Isolated v2.
2. **Q:** What does a slot setting do during a swap? **A:** It keeps its value with the slot, so staging keeps staging values during warm-up while the swapped-in content goes live.
3. **Q:** Does VNet integration make an app privately reachable? **A:** No. It routes outbound traffic through the subnet. Inbound privacy needs a private endpoint or App Service Environment.
4. **Q:** When is Static Web Apps the better choice? **A:** For static front ends with light serverless APIs where slots, VNet integration and a Windows runtime are not required.
5. **Q:** What removes unhealthy instances from rotation? **A:** Health checks probe instances and drop failing ones; Auto heal recycles them after repeated failures.

## Further reading

- [App Service plans overview](https://learn.microsoft.com/azure/app-service/overview-hosting-plans)
- [Set up staging environments in App Service](https://learn.microsoft.com/azure/app-service/deploy-staging-slots)
- [App Service networking features](https://learn.microsoft.com/azure/app-service/networking-features)
- [App Service Environment v3 overview](https://learn.microsoft.com/azure/app-service/environment/overview)
- [Azure Static Web Apps documentation](https://learn.microsoft.com/azure/static-web-apps/overview)

## Next steps

- [Next: Containers and Container Apps](./03-containers-and-container-apps.md)
