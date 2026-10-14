# Enterprise Landing Zones and Governance at Scale

> Governance at scale is a provisioning pipeline, not a policy document: if a governed subscription cannot be created in minutes, teams will route around the platform.

A landing zone is the identities, policies, networks and management constructs every workload inherits before deployment. At ten subscriptions you can review everything; at three hundred subscriptions and forty teams you cannot, so correctness must be encoded in the platform. This module covers the Cloud Adoption Framework phases that produce landing zones, the Azure Landing Zone architecture, the mechanisms that make governance scale, and the operating model that keeps the platform alive.

## Learning objectives
- Map the Cloud Adoption Framework methodologies to concrete deliverables and shared platform responsibilities.
- Describe the Azure Landing Zone conceptual architecture and the platform versus application landing zone split.
- Design a management group hierarchy and subscription vending pipeline that onboards hundreds of subscriptions without manual steps.
- Implement policy as code with definitions, initiatives, exemptions and staged remediation, including versioning and testing.
- Choose between hub-and-spoke, Virtual WAN and flat network topologies using explicit decision criteria.
- Define an operating model with a cloud centre of excellence, a platform team and workload teams, with measurable platform outcomes.

## Prerequisites
- [Cloud Computing Fundamentals](../01-beginner/01-cloud-computing-fundamentals.md) for subscriptions, resource groups and the shared responsibility model.
- [Azure Global Infrastructure](../01-beginner/02-azure-global-infrastructure.md) for region and zone concepts used by every multi-region design.
- [Infrastructure as Code on Azure](../03-advanced/01-infrastructure-as-code-on-azure.md), because every landing zone element is deployed as code.
- Working knowledge of Microsoft Entra ID, Azure RBAC and virtual networking.

## The Cloud Adoption Framework as an operating system
Strategy and Plan produce decisions, Ready produces the landing zone, Adopt moves workloads onto it, and Govern, Secure and Manage run continuously and feed constraints back into Ready.

```mermaid
flowchart LR
    STR["Strategy<br/>business outcomes"] --> PLN["Plan<br/>estate and skills"]
    PLN --> RDY["Ready<br/>landing zones and platform"]
    RDY --> ADO["Adopt<br/>migrate and innovate"]
    ADO --> GOV["Govern<br/>policy and cost"]
    ADO --> SEC["Secure<br/>posture and detection"]
    ADO --> MGT["Manage<br/>operating workloads"]
    GOV -.->|"constrains delivery"| RDY
    SEC -.->|"constrains delivery"| RDY
    MGT -.->|"feedback loop"| RDY
```

| Methodology | Primary deliverable | Accountable owner at scale |
| --- | --- | --- |
| Strategy | Business outcomes, financial model, first adoption plan | CIO office with FinOps input |
| Plan | Estate rationalisation, skills plan, migration waves | Programme with platform leads |
| Ready | Landing zone, connectivity, identity, platform subscriptions | Platform team |
| Govern | Policy, cost allocation, resource consistency | Governance or risk function |
| Secure | Posture management, detection, incident response | Security operations |
| Manage | Monitoring, backup, disaster recovery, patching | Operations or SRE function |

## Azure Landing Zone conceptual architecture
Three archetypes emerge: platform landing zones providing shared services, application landing zones holding workloads, and sandboxes where teams fail safely. The eight design areas are billing and tenant, identity and access management, management groups and subscriptions, network topology and connectivity, security, management, governance, and platform automation.

```mermaid
flowchart TD
    TEN["Microsoft Entra tenant<br/>and billing agreement"] --> PLAT["Platform archetype"]
    TEN --> APPS["Application archetypes"]
    TEN --> SBX["Sandbox archetype"]
    PLAT --> IDE["Subscription: identity"]
    PLAT --> CON["Subscription: connectivity<br/>hub, firewall, gateways"]
    PLAT --> MGM["Subscription: management<br/>logs, backup, automation"]
    PLAT --> SECU["Subscription: security<br/>Sentinel and Defender"]
    APPS --> CORP["Corp workloads<br/>private, hub routed"]
    APPS --> ONL["Online workloads<br/>internet facing, inspected"]
    APPS --> SPE["Specialised workloads<br/>regulated or isolated"]
    SBX --> SBXS["Sandbox<br/>no transit, capped budget"]
    CON --> CORP
    MGM --> ONL
```

| Aspect | Platform landing zone | Application landing zone |
| --- | --- | --- |
| Owner | Platform team | Workload team |
| Change cadence | Continuous, centrally released | Per team delivery cycle |
| Services | Hub firewall, DNS, gateways, log analytics, automation | App services, AKS, databases, storage |
| Policy posture | Baseline plus documented exemptions | Baseline enforced, exemptions exceptional |
| Cost | Shared cost allocated by rule | Direct cost to the workload |

## The scaling mechanism
Four constructs do the work: management groups for inheritance, policy assignments for enforced behaviour, tags for attribution, and RBAC at high scope for delegation.

```mermaid
flowchart TD
    ROOT["Tenant root group"] --> MGIR["Intermediate root<br/>baseline policy and RBAC"]
    MGIR --> MGPL["Platform<br/>shared service exemptions"]
    MGIR --> MGLZ["Landing zones"]
    MGIR --> MGSB["Sandbox<br/>locked down, capped budget"]
    MGIR --> MGDC["Decommissioned<br/>deny all, retain data"]
    MGLZ --> MGC["Corp<br/>private connectivity required"]
    MGLZ --> MGO["Online<br/>public ingress inspected"]
    MGC --> SC1["Subscription: corp-payments"]
    MGC --> SC2["Subscription: corp-hr"]
    MGO --> SC3["Subscription: online-store"]
```

| Mechanism | Scaling property | Anti-pattern |
| --- | --- | --- |
| Management groups | Policy and RBAC inherit to every subscription below | One group per team, producing an unreadable tree |
| Policy assignments | One assignment at high scope governs hundreds of subscriptions | Reassigning the same initiative per subscription |
| Tags | Attribution for cost, ownership, data class, automation | Optional tags, which are absent when needed |
| Budgets and action groups | Financial guardrails independent of deployers | Budgets owned by nobody, alerts only after overspend |

Design rules: add a group only for a distinct policy or RBAC set, keep the tree four to six levels deep, reserve a decommissioned group with deny-all policy so nothing is deleted before cost and compliance data is retained, and version the security, residency and tagging initiatives independently.

## Management group and subscription design
Subscriptions are the unit of quota, RBAC boundary, policy scope and cost reporting. Treat them as replaceable envelopes created by a pipeline rather than permanent team artifacts.

```mermaid
sequenceDiagram
    participant REQ as Requesting team
    participant CAT as Service catalog
    participant APV as Governance approver
    participant PIPE as Vending pipeline
    participant ARM as Azure Resource Manager
    participant OBS as Observability and FinOps
    REQ->>CAT: Request subscription with workload metadata
    CAT->>APV: Route with data class and criticality
    APV-->>CAT: Approve and confirm placement
    CAT->>PIPE: Trigger vending pipeline
    PIPE->>ARM: Create subscription from billing scope
    ARM-->>PIPE: Return subscription id
    PIPE->>ARM: Move to management group with policies, budget, tags
    PIPE->>OBS: Register ownership, alerts and dashboard
    OBS-->>REQ: Handover record and exceptions
```

Vending outputs are mandatory because retrofitting is unreliable: correct management group placement, budget with action group, tags for owner, cost centre, data class, environment and criticality, diagnostic settings to the right workspace, network attachment with a security group baseline, workload identity federation, and Defender plans with service health routing. Quota is a provisioning input: regional vCPU family quotas, public IP and private endpoint limits, and per-scope role assignment counts are finite, and defaults are usually far below enterprise demand. Request known increases during vending, alert before exhaustion, and prefer more, smaller subscriptions over one large subscription.

RBAC says who may act; policy constrains what the result may look like. Definitions and initiatives are code, assignments are data produced by the pipeline, and exemptions are the pressure valve. Definitions are tested against sample payloads; initiatives are released with a changelog and a stable parameter contract; assignments carry an enforcement mode; exemptions carry an owner, a justification and an expiry date.

```mermaid
sequenceDiagram
    participant PLAT as Platform pipeline
    participant POL as Policy assignment
    participant EVAL as Compliance evaluation
    participant TASK as Remediation task
    participant MI as Remediation identity
    participant RES as Non-compliant resources
    PLAT->>POL: Assign initiative in DoNotEnforce mode
    POL->>EVAL: Evaluate on change and on scan
    EVAL-->>PLAT: Non-compliant count and offending types
    PLAT->>TASK: Create remediation after a soak period
    TASK->>MI: Assume least privilege identity
    MI->>RES: Deploy missing configuration
    RES-->>EVAL: Re-evaluate state
    EVAL-->>PLAT: Confirm compliant count and remaining waivers
    PLAT->>POL: Switch enforcement mode to Default for new deployments
```

Effects: use Deny only for irreversible risks such as public storage or unapproved regions; deployIfNotExists to make resources conform with a least-privilege identity; Modify for tags and diagnostic settings; Audit before Deny for every new control; Append only for non-critical creation defaults. Roll out in rings, canary management group then non-production then production, publishing the top offending resource types before enabling deny. Validate definitions with the Azure Policy extension for Visual Studio Code, test them against representative payloads, and expose remediation role definition ids inside the policy so pipeline permissions are known before the first remediation task runs.

```bash
az policy assignment create --name contoso-baseline \
  --scope /providers/Microsoft.Management/managementGroups/contoso-landing-zones \
  --policy-set-definition contoso-secure-baseline \
  --enforcement-mode DoNotEnforce --assign-identity --location swedencentral

az policy remediation create --name remediate-diagnostics \
  --policy-assignment <assignment-resource-id> --resource-discovery-mode ReEvaluateCompliance

az policy exemption create --name ex-legacy-hsm \
  --policy-assignment <assignment-resource-id> \
  --scope /subscriptions/<subscription-id>/resourceGroups/rg-legacy \
  --exemption-category Waiver --expires-on 2026-12-31
```

> [!WARNING]
> Manual policy assignments in the portal are invisible to the pipeline, get duplicated during onboarding, and produce compliance numbers nobody can explain. Assign only from code.

## Network topology decision
Connectivity has the longest-lived consequences of any design area; migrating from hub-and-spoke to Virtual WAN later is a programme, not a change request.

```mermaid
flowchart TD
    Q0["Scope: regions, spokes, hybrid sites"] --> Q1{"Many sites and regions needing<br/>automated any-to-any routing?"}
    Q1 -->|yes| VW["Azure Virtual WAN<br/>managed hubs and inter-hub transit"]
    Q1 -->|no| Q2{"Centralised inspection and shared services required?"}
    Q2 -->|no| FLAT["Flat or per-team network<br/>direct peering, few shared services"]
    Q2 -->|yes| Q3{"Fewer than about 50 spokes<br/>and a small region footprint?"}
    Q3 -->|yes| HUB["Hub and spoke<br/>customer managed hub"]
    Q3 -->|no| Q4{"Platform team able to run global transit routing?"}
    Q4 -->|yes| VW
    Q4 -->|no| MULTI["Hub and spoke, one hub per region pair"]
```

| Criterion | Hub and spoke | Virtual WAN | Flat |
| --- | --- | --- | --- |
| Operational effort | Medium, you operate the hub | Lower routing effort, more alignment work | Lowest initially |
| Scale ceiling | Hundreds of spokes with planning | Thousands of spokes and branches | Dozens |
| Hybrid integration | Gateways in your hub | Gateways in the managed hub | Per network or none |
| Best fit | Predictable enterprise with control needs | Global footprints, many branches | Startups, isolated workloads |

Publish one connectivity standard: address allocation, DNS resolution order with private DNS zones in the connectivity subscription, and the rule that spokes never peer with each other. Express inspection as a routing property so workloads cannot bypass it.

## Identity strategy for large organisations
Entra ID is the control plane for everything else here and the highest-value thing a governance model can standardise.

| Concern | Enterprise pattern | Constraint to respect |
| --- | --- | --- |
| Hybrid sync | Entra Connect Sync with password hash sync as baseline; it also enables leaked credential detection and survives directory outages | Entra Cloud Sync for multi-forest scenarios; federation only for hard requirements |
| Admin scoping | Administrative units plus privileged identity management with approval and just-in-time activation | Administrative units do not cover every role; validate each delegated role |
| Emergency access | Two or more cloud-only break-glass accounts, excluded from Conditional Access, alerted and tested quarterly | Never unmonitored, never used for routine administration |
| Guests and partners | Entra B2B collaboration with entitlement management access packages and periodic reviews | Guest sprawl is a governance failure, not a licensing problem |
| Workload identity | Managed identities and workload identity federation instead of secrets | Legacy services without managed identity need a documented exception |

> [!CAUTION]
> Scan for high-scope role assignments on a schedule and treat each as a finding with an owner. One Contributor assignment at management group scope silently overrides most of your governance intent.

## Managing the management plane
The management plane is a workload: it needs an owner, a service level, a change process and cost control. Data collection rules filter and transform telemetry at source before it reaches the platform workspace for infrastructure signals, the security workspace with Sentinel enabled, or per-workload workspaces that exist for cost allocation or residency reasons.

| Concern | Pattern |
| --- | --- |
| Workspace architecture | One platform workspace, one security workspace, per-workload workspaces only when allocation or residency demands |
| Alert ownership | Action groups derived from ownership tags, with a runbook required per rule |
| Provider events | Service Health and Resource Health routed to platform on-call |
| Hybrid and multicloud | Azure Arc as the single control plane for servers, Kubernetes and data services, with Update Manager and Defender for Cloud |

Centralising telemetry is simpler to operate but must be funded with sampling and retention policy; distributing it reduces cost disputes and increases operational effort.

## Organisational operating model
Platform engineering fails when the platform team is also a ticket queue. Structure so platform capabilities are products with customers and workload teams keep ownership.

```mermaid
flowchart TD
    CCOE["Cloud centre of excellence<br/>standards, reviews, guardrails"]
    CCOE --> PLAT["Platform team<br/>landing zones, network, identity, pipelines"]
    CCOE --> SECG["Security governance<br/>baseline, posture, response"]
    CCOE --> FIN["FinOps function<br/>allocation, commitments, optimisation"]
    PLAT --> IDP["Internal developer platform<br/>golden paths and self-service"]
    IDP --> WT1["Workload team: customer facing"]
    IDP --> WT2["Workload team: internal systems"]
    IDP --> WT3["Workload team: data and analytics"]
    SUB["Complicated subsystem team<br/>identity, networking, SAP"] -.->|"shared components"| PLAT
```

| Team type | Owns | Measures itself on |
| --- | --- | --- |
| Platform team | Landing zones, connectivity, identity plumbing, pipelines, observability | Onboarding lead time, change failure rate |
| Workload team | Application, data, SLOs and cost | Availability and latency SLOs, unit cost |
| CCoE or architecture function | Standards, exceptions, design reviews | Exceptions carried, review cycle time |
| Security governance | Baseline controls, posture, detection content | Mean time to remediate findings |
| FinOps function | Allocation model, commitments, anomaly response | Forecast accuracy, coverage, waste removed |

> [!TIP]
> Publish platform capabilities with an owner, a request service level such as "subscription provisioned within one business day", and a deprecation policy. That converts most escalations into ordinary roadmap work.

## Landing zone adoption maturity model
Maturity describes what you can change without a programme.

```mermaid
timeline
    title Landing zone maturity progression
    section Level 1 Ad hoc
        Portal subscriptions : No inventory : Inconsistent policy
    section Level 2 Repeatable
        Documented standards : Templates applied by hand
    section Level 3 Defined
        Subscription vending : Policy as code : Central logging
    section Level 4 Managed
        Measured SLOs : Exemption governance : Charged back cost
    section Level 5 Optimised
        Continuous compliance : Automated remediation : Platform products
```

Whereas the timeline above describes capability, the discriminating question at every level is whether change is safe and repeatable: below level three it is not, because subscriptions and controls are created by people rather than pipelines.

## Hands-on lab: build a hierarchy and vend a governed subscription
Objective: create a management group hierarchy, assign a baseline initiative in audit mode, then provision a governed subscription.

```bash
for mg in contoso-platform contoso-landing-zones contoso-corp contoso-sandbox; do
  az account management-group create --name "$mg" --display-name "$mg"
done

az policy assignment create --name contoso-baseline \
  --scope /providers/Microsoft.Management/managementGroups/contoso-landing-zones \
  --policy-set-definition contoso-secure-baseline \
  --enforcement-mode DoNotEnforce --assign-identity --location swedencentral
az policy state summarize --management-group contoso-landing-zones \
  --query "results[].policyAssignmentName" --output table

az account alias create --name contoso-corp-payments --workload Production \
  --billing-scope "/providers/Microsoft.Billing/billingAccounts/<billing-account>" \
  --display-name "corp-payments"
az account management-group subscription add --name contoso-corp --subscription <subscription-id>
az group create --name rg-payments --location swedencentral \
  --tags Owner=payments-team CostCentre=CC-4471 DataClass=confidential Environment=prod
```


## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Keep management groups shallow | Deep trees make effective policy unpredictable | Add a group only for a distinct policy or RBAC set |
| Roll out controls in rings, audit first | Deny-first rollouts stall delivery and create bypasses | Canary group, non-production, then production with soak periods |
| Make exemptions expire by default | Permanent waivers become permanent risk | Require owner, justification and expiry on every exemption |
| Automate remediation | Human remediation never keeps pace with change | deployIfNotExists with least-privilege identities |
| Include Azure Arc from day one | Hybrid assets otherwise escape governance | Onboard servers and clusters and reuse the same baseline |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Compliance never reaches 100 percent | Competing assignments or stale exemptions | Audit overlapping assignments, remove duplicates, expire waivers |
| Resources deployed in unapproved regions | Location control is audit only | Move the allowed locations initiative to deny after a transition |
| Cost reports do not reconcile | Tags optional or inconsistently applied | Enforce mandatory tags, then rebuild the allocation model |
| Policy remediation fails silently | Remediation identity lacks a required role | Read role definition ids from the policy and grant at assignment scope |

## Knowledge check
1. **Q:** Which Cloud Adoption Framework methodology produces the landing zone, and which constrain it continuously? **A:** Ready produces it; Govern, Secure and Manage constrain it and feed constraints back into Ready.
2. **Q:** Why must policy assignments be created by a pipeline rather than in the portal? **A:** Pipeline assignments are versioned, reviewable and reproducible, while manual assignments are invisible to the platform, duplicated during onboarding and produce unexplainable compliance figures.
3. **Q:** When is an exemption acceptable and what must it always include? **A:** When a documented technical or business constraint prevents compliance; it needs an owner, a justification and an expiry date, and it should be reviewed before renewal.
4. **Q:** What decides between hub-and-spoke and Virtual WAN? **A:** Scale and hybrid integration: Virtual WAN suits many regions and branch sites needing automated any-to-any routing, while hub-and-spoke suits predictable footprints where the platform team wants full inspection control.
5. **Q:** Why treat a subscription as replaceable rather than permanent? **A:** It is the unit of quota, RBAC, policy scope and cost, so it must be reproducible by a pipeline and disposable at decommissioning without losing history.

## Further reading
- [Cloud Adoption Framework overview](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/overview)
- [Azure landing zones conceptual architecture](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/)
- [Management groups in Azure](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
- [Azure Policy overview and effects](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
- [Subscription vending guidance](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/subscription-vending)
- [Azure Arc overview](https://learn.microsoft.com/en-us/azure/azure-arc/overview)

## Next steps
- [Next: Architecture Design Methodology and the Well-Architected Framework](./02-architecture-design-methodology-and-well-architected.md)
