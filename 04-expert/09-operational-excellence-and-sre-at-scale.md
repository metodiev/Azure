# Operational Excellence and SRE at Scale

> Operational excellence is an operating model with owners, objectives and feedback loops: on-call, service level objectives, safe change and incident learning, applied consistently across hundreds of workloads.

At enterprise scale, reliability is delivered by structure rather than heroics: named service owners, objectives that express user experience, deployment mechanisms that limit blast radius, and incident reviews that change systems rather than blame people. This module covers ownership and on-call design, observability architecture and telemetry economy, service level objectives and error budgets, incident management, safe deployment, toil reduction, patching and image lifecycle, capacity as a process, reliability testing cadences, and the templates that make the practice repeatable.

## Learning objectives
- Design an operating model with clear service ownership, on-call rotations and escalation paths.
- Architect observability at scale, including workspace design, collection rules, correlation and telemetry cost control.
- Define service level objectives, service level indicators and error budget policies with multi-window burn-rate alerting.
- Run incident management with roles, severity definitions, communications and blameless postmortems that produce tracked actions.
- Deploy change safely with progressive exposure, rings, verification and automated rollback.
- Institutionalise reliability through game days, chaos experiments, DR drills, capacity processes and operational metrics.

## Prerequisites
- [Performance and Scale Engineering](./06-performance-and-scale-engineering.md) for objectives, load testing and saturation signals.
- [Advanced Security, Zero Trust and Compliance](./07-advanced-security-zero-trust-and-compliance.md) for detection, response and audit evidence.
- [Multi-Region and Global Scale Architecture](./03-multi-region-and-global-scale-architecture.md) for recovery objectives and failover drills.
- Familiarity with Azure Monitor, Application Insights and an incident management tool.

## Operating model and ownership
```mermaid
flowchart TD
    OWN["Service owner<br/>accountable for SLO and cost"] --> SRE["SRE or operations function<br/>platform, practices, tooling"]
    OWN --> ONC["On-call rotation<br/>workload specialists"]
    OWN --> ENG["Engineering team<br/>changes and fixes"]
    SRE --> PLAT["Platform capabilities<br/>observability, deployment, chaos"]
    ONC -->|"unresolved within the policy"| ESC["Escalation: senior engineer, then platform, then vendor"]
    ESC --> VEND["Microsoft support and service health"]
    ONC --> IC["Incident commander for major incidents"]
    IC --> COMMS["Communications lead and scribe"]
```

| Role | Accountability | Anti-pattern |
| --- | --- | --- |
| Service owner | Service level objectives, cost, roadmap, incident follow-through | Ownership recorded as a team name with no individual |
| On-call engineer | Detect, triage, mitigate, escalate | Rotations larger than eight people, or the same people every week |
| Incident commander | Coordinate response, own decisions and communications | Senior person debugging instead of commanding |
| Platform team | Observability, deployment and automation primitives | Owning workload incidents it cannot control |
| Enabling function | Upskilling teams in SRE practice | Becoming a permanent outsourced operations team |

On-call design rules: one rotation per service or small service group with a documented escalation ladder; primary and secondary with a maximum acknowledgement time; handover notes that list open risks and in-flight changes; a follow-the-sun or follow-the-workload model only when the service truly needs it; and compensation or time-off-in-lieu policies agreed before rotation starts. Alert volume per shift is an engineering metric: if the rotation receives more than a handful of actionable pages per shift, alert quality is the defect to fix.

## Observability at scale
```mermaid
flowchart LR
    subgraph COLL["Collection"]
        APP["Application telemetry<br/>OpenTelemetry instrumentation"]
        INFRA["Infrastructure and platform metrics"]
        DCR["Data collection rules<br/>transform, filter, route"]
    end
    subgraph STORE["Storage"]
        WPLAT["Platform workspace"]
        WSEC["Security workspace with Sentinel"]
        WAPP["Workload workspaces per cost unit"]
        TBL["Long-term and low-cost tiers"]
    end
    subgraph USE["Use"]
        DASH["Dashboards, alerts and action groups"]
        TRACE["Distributed traces across services"]
    end
    APP --> DCR
    INFRA --> DCR
    DCR --> WPLAT
    DCR --> WSEC
    DCR --> WAPP
    WPLAT --> DASH
    WAPP --> DASH
    APP --> TRACE
    WPLAT --> TBL
```

- Standardise on OpenTelemetry for instrumentation so traces, metrics and logs share correlation identifiers and remain portable across backends.
- Design traces around user journeys with a correlation identifier propagated across asynchronous boundaries, including message headers, so a single journey can be reconstructed end to end.
- Keep workspaces aligned with cost and access boundaries: shared platform workspace, dedicated security workspace, and per-workload workspaces where allocation or data residency demands.
- Control telemetry volume with collection rules that drop or sample at source, aggregation for high-cardinality data, and tiering so long-term retention does not sit in the expensive interactive tier.
- Define which signals are alerts and which are dashboards; only symptoms that require action should page a human.

> [!TIP]
> Require every alert rule to name an owner, a runbook and an expected first action. Rules that fail this test are deleted or converted into dashboard tiles, which is the fastest way to reduce on-call fatigue.

## Service level objectives and error budgets
```mermaid
flowchart LR
    USR["User journey<br/>from the service catalogue"] --> SLI["Service level indicator<br/>measured at the user boundary"]
    SLI --> SLO["Service level objective<br/>target and window"]
    SLO --> EB["Error budget<br/>100 percent minus the objective"]
    EB --> POL["Error budget policy<br/>freeze or prioritise reliability"]
    POL --> FAST["Fast burn alert<br/>minutes of budget consumed quickly"]
    POL --> SLOW["Slow burn alert<br/>trend over hours or days"]
```

| Element | Good example | Poor example |
| --- | --- | --- |
| Indicator | Proportion of successful checkout requests under 400 ms measured at the edge | Average CPU of the web tier |
| Objective | 99.9 percent of requests over 30 days | Five nines because it sounds impressive |
| Window | Rolling 30 days for stability plus rolling 1 hour for fast burn | Unbounded window with no reset |
| Error budget policy | Deployment freeze for non-reliability work when 50 percent of the budget is consumed before mid-window | Verbal commitment to "be more careful" |

Error budgets convert reliability into an engineering decision. Define in advance who can declare a freeze, how long it lasts, what work is prioritised, and when normal delivery resumes. Multi-window burn-rate alerting reduces alert noise: a fast window catches acute failures, a slow window catches sustained degradation, and the combination avoids paging for brief blips that the budget absorbs.

```mermaid
sequenceDiagram
    participant TEL as Telemetry pipeline
    participant BUR as Burn-rate evaluator
    participant ONC as On-call engineer
    participant IC as Incident commander
    participant OWN as Service owner
    TEL->>BUR: Request outcomes and latency at the edge
    BUR->>ONC: Fast burn alert with burn rate and affected journey
    ONC->>IC: Declare incident per severity matrix
    IC->>OWN: Notify owner and start communications
    ONC->>TEL: Mitigate and confirm recovery against the indicator
    OWN->>BUR: Review budget consumption and decide on freeze
```

## Incident management
```mermaid
stateDiagram-v2
    [*] --> Detected
    Detected --> Triaged: severity assigned
    Triaged --> Mitigating: commander and scribe assigned
    Triaged --> FalseAlarm: not service affecting
    Mitigating --> Monitoring: mitigation applied
    Monitoring --> Resolved: indicators recovered
    Monitoring --> Mitigating: mitigation failed
    Resolved --> Postmortem: within two business days
    Postmortem --> ActionsTracked
    ActionsTracked --> [*]
```

| Severity | Definition | Response |
| --- | --- | --- |
| Sev1 | Customer-visible outage or data integrity risk | Immediate page, incident commander, executive communications, status page |
| Sev2 | Significant degradation or single region loss | Page on-call, commander appointed, hourly updates |
| Sev3 | Partial degradation with workaround | Business hours response, tracked as defect |

```mermaid
sequenceDiagram
    participant MON as Monitoring
    participant ONC as On-call engineer
    participant IC as Incident commander
    participant COM as Communications
    participant CUS as Customers
    participant OPS as Operations
    MON->>ONC: Alert with severity and affected journey
    ONC->>IC: Declare and request command
    IC->>COM: Assign communications and scribe
    IC->>OPS: Direct mitigation and verification
    OPS-->>IC: Confirm indicators recovered
    COM->>CUS: Publish resolution and follow-up
    IC->>ONC: Stand down and schedule postmortem
```

Communications templates should exist before the incident: an initial acknowledgment with impact and next update time, incremental updates that state what changed, and a resolution note with the follow-up plan. Blameless postmortems focus on the conditions that allowed the failure, produce a small number of owned actions with dates, and are tracked in the same backlog as features. Integrate with Azure Service Health and Resource Health so provider-side events are distinguished from workload defects, and with Microsoft Sentinel so security incidents follow the same command structure with their own handling rules.

## Change management and safe deployment
```mermaid
flowchart LR
    DEVP["Developer change"] --> CI["Build and automated tests"]
    CI --> R0["Ring 0: canary slice, internal users"]
    R0 --> R1["Ring 1: early adopter tenants"]
    R1 --> R2["Ring 2: broader production"]
    R2 --> R3["Ring 3: remaining regions and tenants"]
    R0 -->|"verification fails"| RB["Automated rollback to previous version"]
    R1 -->|"verification fails"| RB
    R2 -->|"verification fails"| RB
```

| Control | Purpose | Implementation |
| --- | --- | --- |
| Progressive exposure | Limits blast radius of a defect | Rings by tenant, region or percentage of traffic |
| Feature flags | Separates deploy from release | Flag service with audit trail and kill switch |
| Deployment verification | Detects defects before widening | Automated checks on error rate, latency, saturation and business metrics |
| Automated rollback | Reduces time to mitigate | Immutable artefacts and one-step revert tested in drills |
| Change freeze windows | Protects high-risk business periods | Published calendar with an emergency exception process |
| Database change safety | Prevents irreversible data damage | Expand and contract migrations, backward-compatible schema first |

## Automation and toil reduction
```mermaid
quadrantChart
    title Toil reduction opportunities by impact and effort
    x-axis "Low effort" --> "High effort"
    y-axis "Low toil reduction" --> "High toil reduction"
    quadrant-1 "Plan and fund"
    quadrant-2 "Do now"
    quadrant-3 "Opportunistic"
    quadrant-4 "Reconsider"
    "Auto-remediate policy drift": [0.30, 0.70]
    "Self-service environment provisioning": [0.45, 0.85]
    "Certificate and secret rotation": [0.40, 0.65]
    "Runbook automation for top incidents": [0.55, 0.75]
    "Autonomous database failover": [0.85, 0.60]
```

Automate in the order that removes pager load: eliminate the alert, then automate the mitigation, then automate the detection. Azure Automation, Logic Apps, Functions, Azure Policy remediation, and GitOps controllers each fit different layers, but the design rule is the same: every automated action must be idempotent, logged, and reversible. Track percentage of incidents mitigated by automation as a first-class operational metric.

## Patching, image and platform lifecycle at scale
| Area | Mechanism | Cadence |
| --- | --- | --- |
| Virtual machines and Arc-enabled servers | Azure Update Manager with schedules and compliance reporting | Monthly patching with emergency path |
| Golden images | Image pipeline that rebuilds on a schedule and on base-image updates | Monthly or on vendor critical updates |
| AKS node images | Node image upgrade channels with surge settings and automatic upgrades | Weekly patch releases, minor versions per support window |
| Container base images | Rebuild on base image updates, scan in the pipeline | Continuous |
| Kubernetes add-ons and versions | Supported version window with upgrade rings | Never allow a version to fall out of support |
| Firmware and drivers | Extension-driven with maintenance windows | Per vendor guidance |

Untracked drift is the enemy: if patching cannot be reported per resource and per fleet, treat it as a compliance finding rather than an operational backlog item.

## Capacity and quota management as a process
- Forecast demand per service using business drivers, not extrapolated infrastructure metrics alone.
- Maintain a quota register per subscription and region, with consumption, headroom and the request lead time for increases.
- Review headroom monthly with the service owner and before every major release or seasonal peak.
- Model the capacity effect of planned resilience changes; a new region or zone distribution changes the run rate and the quota footprint.
- Keep commitments aligned to the stable baseline as capacity changes, so cost and reliability reviews use the same data.

## Reliability testing cadence
```mermaid
gantt
    title Reliability testing cadence
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m
    section Continuous
    section Monthly
        Game day for one service :t3, 2026-01-10, 30d
        Chaos experiment in non-production :t4, 2026-02-09, 30d
    section Quarterly
        Regional failover drill :t5, 2026-03-02, 14d
        Restore validation from backup :t6, 2026-03-16, 14d
        Load test at projected peak :t7, 2026-06-01, 14d
    section Annually
        Full disaster recovery exercise :t8, 2026-09-01, 30d
```

Every test produces a measured outcome and a list of defects; a drill that finds nothing is valuable only if it verifies an assumption that could have been wrong.

## Operational metrics and maturity
| Metric | Why it matters | Target direction |
| --- | --- | --- |
| Mean time to detect | Determines how much of the incident the customer experiences | Decreasing |
| Mean time to mitigate | Recovery speed matters more than root cause speed | Decreasing |
| Change failure rate | Quality of the deployment pipeline | Decreasing |
| Percentage of incidents with completed actions | Learning that actually changes systems | Increasing |
| Pages per shift | On-call sustainability and alert quality | Decreasing |

Maturity progression: reactive firefighting, then measured response with objectives, then proactive reliability engineering with drills and budgets, then optimisation with automation and self-service. Each step requires the previous one's evidence, which is why objectives come before automation.

## Templates
| Template | Contents |
| --- | --- |
| Service health review | SLO attainment per journey, error budget consumption, incidents by severity, top alerts by volume, deployment frequency and failure rate, open actions, capacity and quota headroom, cost trend, risks and decisions needed |
| Runbook | Service purpose and dependencies, detection signal, first diagnostic steps, mitigations in order, escalation ladder, rollback or failover procedure, verification steps, communication expectations |
| On-call handover | Open incidents and risks, changes deployed in the last 24 hours, planned maintenance, known degradations, alerts being tuned, pending escalations, and a one-line service summary |

## Hands-on lab: define an SLO and prove the alerting works
Objective: create a service level objective, a burn-rate alert and an incident template, then test detection.

```bash
# 1. Create the workspace-linked alert rules for a fast and slow burn
az monitor scheduled-query create --name slo-fast-burn \
  --resource-group rg-observability --scopes <workspace-id> \
  --condition "count 'AppRequests_FAILED' > 5" --evaluation-frequency 5m \
  --window-size 15m --action-groups ag-notif-oncall --severity 2

# 2. Inspect the underlying signal for the checkout journey
az monitor app-insights query --app ai-notif-prod --analytics-query \
  "requests | where name == 'POST /checkout' | summarize ok=countif(success==true), total=count()"

# 3. Verify action group routing and on-call contactability
az monitor action-group show --name ag-notif-oncall --resource-group rg-observability \
  --query "{email:emailReceivers[].emailAddress, sms:smsReceivers[].phoneNumber}"
az monitor action-group test-notifications create --action-group ag-notif-oncall \
  --resource-group rg-observability --alert-type servicehealth --location westeurope

# 4. Record the incident review action in the backlog with an owner
az devops work-item create --org https://dev.azure.com/contoso --project Platform \
  --type "User Story" --title "Automate certificate rotation for gateway" \
  --assigned-to you@example.com
```

Extension: deliberately break a non-production dependency to trigger the alert, record the measured detection and mitigation times, and compare them with the incident response objective in the severity matrix.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Name an owner per service | Accountability cannot be delegated to a team alias | Record owner, deputy and escalation in the service catalogue |
| Alert on symptoms, not causes | Cause-based alerts page for things that do not affect users | Alert on journey failure and saturation that predicts it |
| Define error budget policy in advance | Decisions made mid-incident are political | Agree freeze thresholds and authorities before the incident |
| Bound blast radius by design | Deployment safety is architectural | Use rings, cells and flags rather than careful intentions |
| Automate verification after deploy | Human spot checks miss regressions | Automate metric and business checks per ring |
| Keep postmortems blameless and finite | Large action lists are never completed | Limit to a few owned actions with dates, tracked to closure |
| Treat pager load as a defect | Fatigue causes the next outage | Measure pages per shift and remove noisy alerts |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Team ignores alerts | Volume too high, ownership ambiguous | Cut to actionable symptoms with owners and runbooks |
| SLO never influences decisions | No error budget policy or no consequence | Publish thresholds and freeze authority |
| Postmortem actions never complete | Too many actions, no owner or priority | Cap actions, assign owners, track as delivery work |
| Rollback takes longer than the outage | Manual steps and stateful migrations | Automate revert and make schema changes backward compatible |
| Observability cost grows unchecked | Everything stored at full fidelity | Filter at source, tier, and sample high-volume traces |
| Same incident recurs | Root cause fixed locally, not systemically | Review for missing guards, tests or alerts, then implement |

## Knowledge check
1. **Q:** Why must an SLO be measured at the user boundary? **A:** Because internal metrics such as CPU or queue length can look healthy while users experience failures, and the objective must describe the experience being promised.
2. **Q:** What is the purpose of a multi-window burn-rate alert? **A:** It combines a fast window for acute failures with a slow window for sustained degradation, so pages fire for conditions that genuinely threaten the error budget rather than brief blips.
3. **Q:** Why is measuring and improving mean time to mitigate more important than root cause analysis speed? **A:** Because customer impact ends when the service recovers, while root cause work can continue safely afterwards through postmortem actions.
4. **Q:** What makes a good postmortem action? **A:** A small number of specific, owned, dated changes that alter systems or guardrails, tracked in the delivery backlog rather than a document nobody revisits.
5. **Q:** How do rings and progressive exposure reduce operational risk? **A:** By limiting the blast radius of any defect, since verification gates stop a bad change before it reaches the remaining tenants or regions.

## Further reading
- [Azure Monitor overview](https://learn.microsoft.com/en-us/azure/azure-monitor/overview)
- [Application Insights and OpenTelemetry](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-overview)
- [Azure Well-Architected operational excellence pillar](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/)
- [Azure Update Manager](https://learn.microsoft.com/en-us/azure/update-manager/overview)
- [AKS node image upgrades](https://learn.microsoft.com/en-us/azure/aks/node-image-upgrade)
- [Safe deployment practices](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments)

## Next steps
- [Next: Capstone Enterprise Reference Architecture](./10-capstone-enterprise-reference-architecture.md)
