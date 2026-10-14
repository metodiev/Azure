# Advanced Security, Zero Trust and Compliance

> Zero Trust is an architecture stance with a maturity path: you never finish it, you move verification closer to every request while reducing standing privilege.

Security at enterprise scale is a governance and detection problem as much as a control problem. Controls that cannot be enforced by policy drift; detections without ownership rot; privilege without expiry becomes permanent. This module covers Zero Trust maturity and investment sequencing, identity-centric security at scale, encryption and key management, data governance, security operations maturity, regulatory frameworks and evidence, supply chain security, threat modelling, AI workload security and the operating model that holds it together.

## Learning objectives
- Assess Zero Trust maturity across identity, devices, applications, data, network and infrastructure, and sequence investment by risk.
- Design identity-centric controls at scale: Conditional Access without policy sprawl, authentication strengths, privileged access and break-glass.
- Choose an encryption and key management strategy, including customer-managed keys, managed HSM and data-in-use protections.
- Run security operations with cost-aware ingestion, detection engineering mapped to MITRE ATT&CK, and measurable SOC effectiveness.
- Map regulatory obligations to Azure Policy regulatory compliance and produce audit evidence from the platform.
- Secure the software supply chain and AI workloads, and operate a security governance model with a control matrix.

## Prerequisites
- [Enterprise Landing Zones and Governance at Scale](./01-enterprise-landing-zones-and-governance-at-scale.md) for policy, identity baselines and management group structure.
- [AI and ML Solution Architecture](./04-ai-and-ml-solution-architecture.md) for the AI-specific threats covered at the end of this module.
- [Operational Excellence and SRE at Scale](./09-operational-excellence-and-sre-at-scale.md) for incident response integration.
- Working knowledge of Microsoft Entra ID, Azure RBAC and virtual networking.
- [Advanced Security Architecture](../03-advanced/06-advanced-security-architecture.md) and [DevOps and CI/CD at Scale](../03-advanced/05-devops-and-cicd-at-scale.md) for the platform mechanisms this module governs.

## Zero Trust maturity across six domains
```mermaid
flowchart TD
    subgraph ID["Identity: the primary control plane"]
        I1["Level 1: passwords and standing roles"] --> I2["Level 3: Conditional Access and MFA"] --> I3["Level 5: phishing-resistant, risk-based, just in time"]
    end
    subgraph DEV["Devices"]
        D1["Unmanaged endpoints"] --> D2["Compliance policy and health attestation"] --> D3["Privileged access workstations only"]
    end
    subgraph APP["Applications"]
        A1["On-network trust"] --> A2["Per-app authentication and consent review"] --> A3["Continuous authorisation and token protection"]
    end
    subgraph DAT["Data"]
        T1["Shared stores, no labels"] --> T2["Classification and encryption"] --> T3["Label-driven protection and exfiltration controls"]
    end
    subgraph NET["Network"]
        N1["Flat with implicit trust"] --> N2["Segmentation and private connectivity"] --> N3["Microsegmentation and inspection of east-west flows"]
    end
    subgraph INF["Infrastructure"]
        F1["Manual admin, no posture view"] --> F2["IaC, patching and Secure Score"] --> F3["Verified build, signed artefacts, least-privilege automation"]
    end
```

Maturity is not a score to maximise uniformly. Move each domain to the level that the risk of the workloads it protects justifies, and prove the level with evidence rather than intent.

## Sequencing Zero Trust investment
```mermaid
quadrantChart
    title Zero Trust initiatives by risk reduction and effort
    x-axis "Low effort" --> "High effort"
    y-axis "Low risk reduction" --> "High risk reduction"
    quadrant-1 "Plan and fund"
    quadrant-2 "Do now"
    quadrant-3 "Opportunistic"
    quadrant-4 "Reconsider"
    "Phishing-resistant MFA for admins": [0.20, 0.88]
    "Remove standing privileged roles": [0.35, 0.82]
    "Private endpoints for PaaS": [0.45, 0.70]
    "Enable Defender plans and posture": [0.25, 0.72]
    "Device compliance in Conditional Access": [0.55, 0.65]
    "Microsegmentation of east-west traffic": [0.90, 0.55]
    "Customer-managed keys everywhere": [0.80, 0.35]
    "Replace legacy protocol dependencies": [0.85, 0.60]
```

| Priority band | Initiatives | Why first |
| --- | --- | --- |
| Immediate | Phishing-resistant authentication for administrators, removal of standing privilege, break-glass governance, Defender plan coverage | Directly blocks the most common real-world escalation paths |
| Next | Device compliance in access decisions, private connectivity for data services, posture management and remediation at scale | Reduces credential replay and data exposure with bounded effort |
| Later | Microsegmentation, customer-managed keys for low-risk data, full token protection across legacy apps | High effort or low marginal risk reduction for the affected data |

## Identity-centric security at scale
```mermaid
flowchart LR
    SIG["Signals<br/>user, device, location, app, risk"] --> CA["Conditional Access evaluation"]
    CA --> Q1{"Risk acceptable and policy satisfied?"}
    Q1 -->|"no"| BLOCK["Block or require remediation"]
    Q1 -->|"yes"| STR["Require authentication strength<br/>phishing-resistant for privileged work"]
    STR --> TOK["Issue token with session controls"]
    TOK --> CONT["Continuous evaluation<br/>revoke on risk change"]
```

Conditional Access sprawl is the most common large-tenant problem: hundreds of overlapping policies nobody can reason about. Control it with naming that encodes intent, conditions and outcome, a policy set per persona rather than per application where possible, exclusions tracked as exceptions with owners, and a documented evaluation order for conflicts. Use authentication strengths rather than naming specific methods, require token protection for high-value applications, and manage privileged access with just-in-time activation, approval and short maximum durations. Administrative units keep delegated administration local.

```mermaid
sequenceDiagram
    participant ENG as Platform engineer
    participant PIM as Privileged identity management
    participant APR as Approver
    participant ENTRA as Microsoft Entra ID
    participant AZ as Azure RBAC scope
    ENG->>PIM: Request eligible role activation with justification
    PIM->>APR: Route for approval
    APR-->>PIM: Approve with time bound window
    PIM->>ENTRA: Activate role and require authentication strength
    ENTRA-->>AZ: Grant access for the approved duration
    ENG->>AZ: Perform the change with session recording
    AZ-->>PIM: Activation expires and access is removed
```

Break-glass accounts are a control, not a loophole: two or more cloud-only accounts, excluded from Conditional Access, credentials stored offline in a physically controlled location, sign-in alerts routed to security operations, and a documented quarterly test. Privileged access workstations or secure admin workstations separate administrative activity from browsing and email, which removes the most efficient credential theft path.

## Encryption and key management
```mermaid
flowchart TD
    K0["Requirement"] --> K1{"Regulatory mandate to own the key material?"}
    K1 -->|"no"| SM["Service-managed keys<br/>lowest operational cost"]
    K1 -->|"yes"| K2{"Key material must stay outside the cloud provider for the platform to function?"}
    K2 -->|"yes"| HYOK["Hold your own key<br/>verify supported services and failure behaviour"]
    K2 -->|"no"| K3{"Hardware-backed single-tenant key store required?"}
    K3 -->|"yes"| HSM["Managed HSM with customer-managed keys"]
    K3 -->|"no"| CMK["Key Vault customer-managed keys with rotation policy"]
    SM --> DUI["Data in use: confidential computing and Always Encrypted where required"]
    CMK --> DUI
    HSM --> DUI
```

| Option | Control level | Operational cost and risk |
| --- | --- | --- |
| Service-managed keys | Provider-managed rotation and availability | Least control, least risk of key-caused outage |
| Customer-managed keys in Key Vault | Rotation, revocation and audit under your control | Key vault availability and region become workload dependencies |
| Managed HSM | Single-tenant hardware-backed keys, FIPS-validated modules | Higher cost and change management discipline required |
| Hold your own key | Key material never resident in the provider | Limited service support, complex failure modes, weak revocability |
| Always Encrypted | Field-level protection against database administrators | Query limitations, driver and key management complexity |
| Confidential computing | Protection of data in use in memory and enclaves | Application compatibility, attestation design required |

Key management discipline: separate the key vault from the data it protects in terms of failure domain, use one vault per domain and environment where compliance demands separation, automate rotation with overlap so old keys remain valid for decrypt, alert when a vault is unreachable because the workload is then unable to write, and log every key operation to the security workspace.

## Data security and governance
| Control | Purpose | Enterprise pattern |
| --- | --- | --- |
| Sensitivity labels | Classify and enforce handling at creation | Apply automatically from content and location, protect with encryption inherited from the label |
| Data loss prevention | Stop exfiltration through sanctioned channels | Policies for cloud apps and endpoints, tuned with false-positive measurement |
| Insider risk management | Detect anomalous access and exfiltration patterns | Analytics scoped by role and sensitivity, with legal review before escalation |
| Data residency | Keep data in a jurisdiction | Region-pinned services, residency policy initiatives, geographic boundary configuration where required |
| Sovereign and national clouds | Meet specific national requirements | Choose the appropriate cloud instance; feature parity and connectivity differ, so verify against current documentation |

Data governance is where security and compliance converge: classification drives protection, protection drives evidence, and evidence answers auditors. Automate classification where possible, because manual labelling coverage at scale is always poor.

## Security operations maturity
```mermaid
flowchart LR
    SRC["Sources<br/>Azure, endpoints, identity, SaaS, multicloud"] --> ING["Cost-aware ingestion<br/>data collection rules and transformations"]
    ING --> DET["Detection engineering<br/>versioned analytics rules"]
    DET --> TRI["Triage with automation playbooks"]
    TRI --> INV["Investigation and hunting"]
    INV --> RES["Response and containment"]
    RES --> LESS["Lessons and new detections"]
    LESS --> DET
```

- Control ingestion cost deliberately: filter at the collection rule, use auxiliary and long-term data tiers for high-volume low-value sources, and reserve full-fidelity retention for identity, control plane and security-critical logs. Sentinel data stored in the Microsoft Defender portal data lake changes the cost model towards query-on-demand, so validate pricing behaviour against current documentation before designing retention.
- Practice detection engineering as code: analytics rules in source control, tested against simulated data, mapped to MITRE ATT&CK techniques, and reviewed on a schedule with a coverage matrix rather than ad hoc additions.
- Automate the first response for high-confidence detections: enrich, isolate, revoke sessions, notify. Human investigation should start after containment, not before.
- Measure SOC effectiveness with time to detect, time to acknowledge, time to contain, detection coverage by ATT&CK tactic, false positive ratio and automation rate.

> [!WARNING]
> Ingesting everything at full fidelity is a common failure mode: the security budget is consumed before coverage is complete. Decide per source what value the data provides for detection or audit, and drop the rest at the pipeline.

## Regulatory compliance and audit evidence
```mermaid
flowchart LR
    F["Framework obligations<br/>ISO, SOC, PCI, HIPAA, FedRAMP, NIS2, DORA, EU AI Act"] --> CTRL["Control statements"]
    CTRL --> MAP["Mapping to Azure Policy built-in initiatives"]
    MAP --> ASSIGN["Assignment per regulated management group"]
    ASSIGN --> EVID["Compliance view and exportable evidence"]
    EVID --> AUDIT["Internal and external audit"]
    AUDIT --> GAP["Gaps become policy or process changes"]
    GAP --> CTRL
```

| Framework | Typical trigger | Azure implications to plan |
| --- | --- | --- |
| ISO 27001, 27017, 27018 | Enterprise assurance and cloud customers | Evidence of management system, region choice, defined responsibilities |
| SOC 1, 2, 3 | Service organisations and financial customers | Shared responsibility boundary documented, monitoring and change evidence |
| PCI DSS | Card data anywhere in scope | Segmentation, key management, logging, quarterly validation |
| HIPAA and HITRUST | Health data | Access control evidence, audit trails, business associate agreements |
| FedRAMP High, IL5 | US public sector workloads | Appropriate cloud instance, control inheritance, resident support constraints |
| CMMC | Defence supply chain | Assessment evidence, controlled unclassified information handling |
| NIS2 and DORA | EU critical and financial entities | Incident reporting timelines, supply chain risk, resilience testing |
| EU AI Act | AI systems placed on the EU market | Risk classification, technical documentation, human oversight, logging |

Azure Policy regulatory compliance initiatives give a per-control view of compliance with remediation guidance, and they are the cheapest source of audit evidence you can build, provided assignments are scoped to the regulated landing zones and exemptions carry expiry. Keep evidence generation automated, because a manual evidence pack costs more each audit than the controls themselves.

## Supply chain and threat modelling
```mermaid
flowchart LR
    CODE["Source with branch protection"] --> BUILD["Isolated build with pinned dependencies"]
    BUILD --> SIGN["Sign artifacts and generate provenance"]
    SIGN --> STORE["Immutable artifact registry with retention"]
    STORE --> DEPLOY["Deploy with verification of signature and provenance"]
    DEPLOY --> ATTEST["Record attestation and scan results"]
```

- Raise supply chain maturity towards SLSA-style guarantees: hermetic builds, pinned and reviewed dependencies, provenance attestations, and deployment that refuses unsigned artefacts.
- Enable Defender for Cloud code and DevOps security across repositories to surface dependency, secret and infrastructure-as-code findings where developers work.
- Threat model at enterprise scale by focusing on attack paths rather than per-service threats: which workload can reach which data, through which identity, with what standing privilege. Attack path analysis surfaces the small number of realistic escalation routes.
- Re-do threat models when trust boundaries change: new external interface, new data class, new delegated administration, new agent with tool access.

## Securing AI workloads
| Threat | Mechanism | Control |
| --- | --- | --- |
| Prompt injection | Untrusted content in retrieved documents or user input alters instructions | Treat retrieved content as data, constrain tools, validate arguments, isolate execution |
| Data exfiltration | Model coaxed into sending data to an attacker endpoint | Egress restrictions, allow-listed tools, no model-driven browsing, output filtering |
| Model abuse | Stolen keys, quota theft, harmful content generation | Keyless identity, per-tenant quota, content filters, abuse monitoring |
| Data poisoning | Malicious content enters the retrieval index | Source allow-listing, index provenance, periodic index review |
| Oversharing | Index contains content the caller cannot read | Query-time permission trimming and access reviews on source systems |

## Security governance operating model and control matrix
| Control domain | Preventive | Detective | Corrective | Evidence |
| --- | --- | --- | --- | --- |
| Identity | Conditional Access, PIM eligibility, authentication strengths | Sign-in risk, privileged role activation alerts | Session revocation, role removal | Activation and approval logs |
| Network | Segmentation, private endpoints, deny public ingress | Flow logs, Defender network detections | Isolate resource, adjust routes | Policy compliance and flow records |
| Data | Sensitivity labels, encryption, access control | Purview alerts, anomalous access analytics | Revoke access, rotate keys | Classification coverage and access reviews |
| Compute | Hardened images, patching, Defender plans | Posture findings, runtime detections | Reimage, quarantine | Patch compliance and vulnerability reports |
| Supply chain | Pinned dependencies, branch protection, signing | Dependency and secret scanning | Block deploy, revoke artefact | Provenance and scan results |

The security governance model separates three accountabilities: the security function owns policy, standards and detection content; the platform team owns enforcement mechanisms; workload teams own the posture of their resources. Without that split, either everything is centralised and slow, or nothing is enforced and everyone is nominally responsible.

## Hands-on lab: measure posture and reduce standing privilege
Objective: quantify current exposure, remove standing privilege, and produce audit evidence.

```bash
# 1. Posture summary and top risks
az security secure-score list --output table
az security assessment list --query "[?status.code=='Unhealthy'].{name:displayName}" --output table

# 2. Find standing privileged assignments at high scope
az role assignment list --scope /providers/Microsoft.Management/managementGroups/contoso \
  --include-inherited --role Owner --query "[].{principal:principalName, scope:scope}" --output table

# 3. Confirm Conditional Access coverage for administrators
az rest --method get --url "https://graph.microsoft.com/v1.0/identity/conditionalAccess/policies" \
  --query "value[].{name:displayName, state:state}" --output table

# 4. Check policy compliance for the regulatory initiative in a regulated landing zone
az policy state list \
  --resource-group rg-payments-prod \
  --filter "policyAssignmentName eq 'contoso-iso27001-baseline'" \
  --query "[?complianceState=='NonCompliant'].{resource:resourceId}" --output table

# 5. Export evidence for the audit pack
az policy state summarize --management-group contoso-landing-zones --output json
```

Extension: convert every standing Owner or Contributor assignment at management group scope into a PIM-eligible role with an approver and a maximum duration, then re-run step two after thirty days and report the reduction.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Prefer phishing-resistant authentication | Password and SMS flows are the cheapest attacks | Require authentication strengths for admins and high-value apps |
| Remove standing privilege | Standing access is available to attackers at all times | Make roles eligible through PIM with approval and time bounds |
| Name and govern Conditional Access policies | Sprawl makes access decisions unexplainable | Encode persona, condition and outcome in the name; review quarterly |
| Keep key vaults outside the workload failure domain | Key dependency outages stop writes | Separate vault, region and subscription where compliance allows |
| Filter security telemetry at source | Unbounded ingestion consumes the security budget | Transform in collection rules, tier retention by value |
| Detection as code with coverage mapping | Ad hoc rules leave tactic gaps | Version rules, test them, track ATT&CK coverage |
| Automate evidence collection | Manual audit packs cost more than controls | Derive evidence from policy compliance and platform logs |
| Model attack paths, not just services | Escalation routes span services and identities | Review reachability and privilege quarterly with graph analysis |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Conditional Access change breaks access | Exclusions and policy precedence undocumented | Test in report-only mode, document precedence, track exceptions |
| Break-glass account locked out or misused | Exclusions wrong or credentials unmonitored | Alert on sign-in, test quarterly, store credentials offline |
| Workload cannot write after key rotation | No overlap window during rotation | Rotate with overlapping validity and automate the process |
| Cost spike in the security workspace | Verbose sources at full fidelity | Transform and tier, keep critical logs at full fidelity |
| Audit failures despite passing controls | Evidence not generated or not scoped | Automate evidence per control and validate scope coverage |
| Sudden dependency vulnerability exposure | No scanning in the build pipeline | Add dependency and secret scanning with blocking thresholds |
| Prompt injection leads to data access | Agent tools over-privileged and retrieval unfiltered | Trim index permissions, constrain tools, validate arguments |
| Security exceptions never expire | Waivers granted without expiry | Enforce expired waivers as policy non-compliance |

## Knowledge check
1. **Q:** Why sequence Zero Trust investment rather than advancing all six domains equally? **A:** Because investment returns differ: removing standing privilege and enforcing phishing-resistant authentication for administrators blocks the most common escalation paths at low effort, while microsegmentation can cost far more for less marginal risk reduction.
2. **Q:** What is the main operational risk of customer-managed keys? **A:** The key vault and its region become workload dependencies, so vault unavailability or a broken rotation can prevent the workload from reading or writing data.
3. **Q:** How should security telemetry ingestion be governed? **A:** Filter and transform at collection, tier retention by detection and audit value, and reserve full fidelity for identity, control plane and security-critical sources.
4. **Q:** What distinguishes threat modelling at enterprise scale from per-service modelling? **A:** It focuses on attack paths across identities, networks and privileges rather than listing threats per component, which reveals the small number of realistic escalation routes.
5. **Q:** How does Azure Policy support regulatory compliance and audit? **A:** Built-in regulatory compliance initiatives map controls to assessment results per scope, giving continuous, exportable evidence that replaces most manual evidence collection when scoped and exempted correctly.

## Further reading
- [Zero Trust guidance in the Cloud Adoption Framework](https://learn.microsoft.com/en-us/azure/security/fundamentals/zero-trust)
- [Microsoft Entra Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
- [Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
- [Azure Key Vault and managed HSM](https://learn.microsoft.com/en-us/azure/key-vault/managed-hsm/overview)
- [Microsoft Purview data security](https://learn.microsoft.com/en-us/purview/purview)
- [Microsoft Sentinel in the Defender portal](https://learn.microsoft.com/en-us/azure/sentinel/microsoft-sentinel-defender-portal)
- [Azure Policy regulatory compliance](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/regulatory-compliance)

## Next steps
- [Next: Migration and Modernization at Scale](./08-migration-and-modernization-at-scale.md)
