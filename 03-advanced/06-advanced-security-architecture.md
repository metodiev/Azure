# Advanced Security Architecture

> Design Azure security as layered, verified controls that assume breach, and prove the posture with evidence rather than intent.

Security architecture is the discipline of deciding which controls are preventive, which are detective, and which are compensating, then proving that they operate. Identity is the primary control plane in Azure, and everything else, from network segmentation to key custody, is a boundary around identity. This module maps Zero Trust onto concrete Azure services, covers Defender for Cloud and Microsoft Sentinel as the continuous verification layer, and closes with threat modelling, confidential computing and the maturity path most organisations actually follow.

## Learning objectives
- Map Zero Trust principles to specific Azure identity, network, data and workload controls.
- Design Microsoft Entra ID privilege management with Conditional Access, Privileged Identity Management, access reviews and JIT access to virtual machines.
- Configure Microsoft Defender for Cloud plans, secure score and regulatory compliance for a mixed workload estate.
- Build detection and response with Microsoft Sentinel connectors, analytics rules, automation rules, playbooks and workbooks.
- Threat model an Azure workload with STRIDE and translate findings into concrete Azure controls.
- Select the right confidential computing option and plan a security maturity roadmap with measurable stages.

## Prerequisites
- [Module 7: Identity, RBAC and governance](../02-intermediate/07-identity-rbac-and-governance.md) for Entra ID role assignments, managed identity and least-privilege patterns.
- [Module 2: Enterprise networking and hybrid connectivity](./02-enterprise-networking-and-hybrid-connectivity.md) for segmentation, private endpoints, firewalls and DDoS protection.
- [Module 5: DevOps and CI/CD at scale](./05-devops-and-cicd-at-scale.md) for supply chain controls and pipeline identity, which are part of the attack surface.
- Familiarity with Microsoft Entra ID objects: users, groups, app registrations, managed identities and role assignments.
- Security Administrator or Contributor permissions in a lab tenant, and an understanding of your organisation's regulatory obligations.

## Zero Trust mapped to Azure
Zero Trust is three operational ideas: verify explicitly, use least privilege access, and assume breach. In Azure each maps to services you can configure and test today, and the layers must reinforce rather than duplicate each other.

```mermaid
flowchart TD
    IDENT["Identity: Microsoft Entra ID with Conditional Access and PIM"]
    DEVICE["Devices: compliance and Defender for Endpoint signals"]
    NET["Network: segmentation, private endpoints, Azure Firewall, DDoS protection"]
    APP["Applications: managed identities, workload identity, API Management policies"]
    DATA["Data: Key Vault, Managed HSM, customer managed keys, Purview labels"]
    IDENT --> NET
    DEVICE --> IDENT
    NET --> APP
    APP --> DATA
    DATA --> SIEM["Microsoft Sentinel analytics and automation"]
    IDENT --> SIEM
    NET --> SIEM
    APP --> SIEM
    SIEM --> RESP["Incident response runbooks and playbooks"]
```

| Layer | Control | Evidence you can produce |
| --- | --- | --- |
| Identity | Conditional Access with phishing-resistant authentication, PIM, access reviews | Sign-in logs, PIM audit history, review completion reports |
| Device | Compliance policy and device health signals | Device compliance reports, conditional access grant controls |
| Network | Segmentation, private endpoints, firewall policy, WAF | Effective routes and rules, flow logs, firewall policy versions |
| Application | Managed identities, workload identity, least-privilege roles | Role assignment exports, federated credential inventory |
| Data | Key Vault and Managed HSM, customer managed keys, classification | Key rotation history, key usage audit, label reports |
| Operations | Defender for Cloud, Microsoft Sentinel, change audit | Secure score trend, incident records, automation run history |

## Identity-centric controls
Identity is where most breaches succeed and where the least privilege principle pays the largest dividend. Design Conditional Access around risk and resource sensitivity: require phishing-resistant authentication for administrators, block legacy authentication, enforce compliant devices for management planes, and use authentication strengths and session controls for sensitive applications.

```mermaid
flowchart TD
    A["Sign-in or token request"] --> B{"Administrative role activation?"}
    B -->|Yes| C["Require PIM activation with justification and approval"]
    B -->|No| D{"Sensitive application or data?"}
    D -->|Yes| E["Require phishing resistant authentication and compliant device"]
    D -->|No| F["Standard MFA and risk based policy"]
    C --> G{"Risk detected?"}
    E --> G
    F --> G
    G -->|High| H["Block and raise a Sentinel incident"]
    G -->|Medium| I["Require reauthentication or password change"]
    G -->|Low or none| J["Grant least privilege token with session limits"]
```

Practical controls worth standardising: make privileged roles eligible rather than permanent, keep a small number of break-glass accounts excluded from Conditional Access but tightly monitored, require access reviews for guest and privileged groups on a fixed cadence, and give administrators dedicated privileged access workstations or secure admin workstations rather than their daily device. For virtual machines, prefer just-in-time access through Defender for Cloud or Azure Bastion over a permanently open management port.

```mermaid
stateDiagram-v2
    [*] --> Eligible
    state "Role assignment eligible" as Eligible
    state "Activation requested" as Requested
    state "Active with time bound assignment" as Active
    state "Expired and deactivated" as Expired
    state "Access review pending" as Review
    Eligible --> Requested
    Requested --> Active: approval and justification recorded
    Active --> Expired: maximum duration reached
    Expired --> Review: periodic access review
    Review --> Eligible: entitlement confirmed
    Review --> [*]: entitlement removed
```

> [!IMPORTANT]
> Break-glass accounts must be excluded from Conditional Access but monitored by alerting rules that fire on any sign-in, so emergency access cannot be abused silently.

## Network and data controls
Network controls reduce reachability; data controls reduce impact. Use them together: a storage account with a private endpoint, public access disabled and a customer managed key fails safely on all three dimensions, while a storage account with a public endpoint and a Microsoft managed key fails openly.

- Segment workloads into spokes with network policies and deny-by-default rules between tiers.
- Publish platform services through private endpoints, and disable public network access on the service itself.
- Put Web Application Firewall in front of every internet-facing HTTP endpoint, and enable DDoS Network Protection on public IPs that carry revenue traffic.
- Hold secrets, certificates and keys in Azure Key Vault; use Managed HSM when regulatory requirements demand single-tenant key custody and key release policies.
- Use customer managed keys when key custody, rotation timing or revocation must be under your control, and automate rotation with a documented rollback.
- Classify and label data with Microsoft Purview information protection, and encrypt sensitive columns with Always Encrypted where the database engine itself must not see plaintext.

## Defender for Cloud
Defender for Cloud combines cloud security posture management with workload protection. Posture management surfaces misconfigurations, secure score quantifies them, regulatory compliance dashboards map controls to standards, and workload protection plans add runtime detection for specific resource types.

```mermaid
flowchart TD
    ROOT["Microsoft Defender for Cloud"]
    ROOT --> CSPM["CSPM: secure score, recommendations, attack paths"]
    ROOT --> COMP["Regulatory compliance: standards and assessments"]
    ROOT --> PLAN1["Defender for Servers: endpoint, vulnerability, file integrity"]
    ROOT --> PLAN2["Defender for Containers: registry scan, runtime, Kubernetes"]
    ROOT --> PLAN3["Defender for Storage and databases: anomaly detection"]
    ROOT --> PLAN4["Defender for App Service, Key Vault and APIs"]
    CSPM --> TICKET["Recommendations triaged into remediation backlog"]
    COMP --> AUDIT["Evidence exported for auditors"]
    PLAN1 --> SIEM["Alerts forwarded to Microsoft Sentinel"]
    PLAN2 --> SIEM
    PLAN3 --> SIEM
    PLAN4 --> SIEM
    SIEM --> INC["Incidents, playbooks and postmortems"]
```

```bash
az security pricing create --name VirtualMachines --tier standard
az security pricing create --name Containers --tier standard --subplan PerRegistry
az security assessment list --query "[?status.code=='Unhealthy'].[displayName,resourceDetails.Id]" -o table
az security secure-score-controls list -o table
```

> [!TIP]
> Triage recommendations by exploitability and business impact, not by score. Secure score is a trend indicator, and chasing a maximum score by exempting resources teaches the organisation to ignore the signal.

## Microsoft Sentinel and the security operations loop
Microsoft Sentinel is a cloud-native SIEM and SOAR built on a Log Analytics workspace, with data connectors, analytics rules, incidents, automation rules, playbooks built on Logic Apps, workbooks for visualisation, and role separation for SOC analysts, engineers and managers. Cost is driven by ingestion volume, so plan retention tiers, use summary rules for long-term trends, and consider the Microsoft Sentinel data lake for high-volume, low-fidelity sources where querying on demand is cheaper than continuous ingestion.

```mermaid
sequenceDiagram
    participant Source as Defender and resource logs
    participant Sentinel as Microsoft Sentinel workspace
    participant Rule as Analytics rule
    participant Inc as Incident queue
    participant Play as Automation playbook
    participant SOC as SOC analyst
    Source->>Sentinel: Continuous data connector ingestion
    Sentinel->>Rule: Scheduled or near real time correlation
    Rule->>Inc: Create incident with entities and severity
    Inc->>Play: Trigger automation rule for enrichment
    Play->>SOC: Enrich, tag and route to the correct queue
    SOC->>Inc: Investigate, contain and document findings
    SOC->>Play: Execute containment actions such as disabling a session
    Inc-->>Sentinel: Close with classification and comment
    Sentinel->>SOC: Feed findings into detection tuning
```

```kusto
let risky_admin_actions = AuditLogs
| where TimeGenerated > ago(24h)
| where OperationName has_any ("Add member to role", "Reset user password")
| summarize Actions = count() by InitiatedBy = tostring(InitiatedBy.user.userPrincipalName), bin(TimeGenerated, 1h);
risky_admin_actions
| where Actions > 20
| order by Actions desc
```

Runbooks and playbooks should start with containment options and require human approval before irreversible action. Anything automated must be reversible by a second playbook, because an automation mistake at scale is an outage.

## Threat modelling with STRIDE on Azure
Threat modelling is most useful when it produces a control, an owner and a test. Walk the data flow diagram, apply STRIDE per element, and record the residual risk you accept.

```mermaid
flowchart LR
    USER["External user"] --> FD["Azure Front Door with WAF"]
    FD --> API["API Management in internal VNet mode"]
    API --> APP["App Service with private endpoint and managed identity"]
    APP --> SQL["Azure SQL with private endpoint and TDE plus customer managed key"]
    APP --> KV["Azure Key Vault with RBAC and purge protection"]
    APP --> SB["Service Bus with managed identity"]
    APP --> AI["Application Insights"]
```

| STRIDE category | Example threat in this design | Azure control |
| --- | --- | --- |
| Spoofing | Attacker impersonates a client to the API | OAuth 2.0 with JWT validation in API Management, certificate pinning for partners |
| Tampering | Modified request body changes a transaction | Request validation, signed payloads, immutable audit logging |
| Repudiation | User denies performing an action | Correlated audit logs, non-repudiation via signed tokens and timestamps |
| Information disclosure | Data leaked through verbose errors or logs | No secrets in logs, private endpoints, column encryption, Purview labels |
| Denial of service | Traffic flood exhausts backend capacity | WAF rate limiting, DDoS protection, API Management quotas and autoscale limits |
| Elevation of privilege | Compromised app identity gains subscription control | Managed identity scoped to one resource, PIM for humans, no standing owner roles |

## Confidential computing and security baselines
Confidential computing protects data in use, complementing encryption at rest and in transit. Confidential virtual machines give full VM memory encryption with attestation; confidential containers let you run containers in a hardware-based trusted execution environment and are evolving quickly; application enclaves support narrower scenarios inside a process. Choose them where the threat model includes the platform operator, the hypervisor, or a regulated requirement for data-in-use protection.

Baselines anchor everything else. Start from the Azure Security Benchmark via Azure Policy initiatives, apply the relevant regulatory standard in Defender for Cloud, use Azure landing zone policies to enforce them at scale, and review exceptions with an expiry date rather than granting permanent exemptions.

```mermaid
quadrantChart
    title Security maturity roadmap
    x-axis Effort to implement low --> Effort to implement high
    y-axis Risk reduction low --> Risk reduction high
    quadrant-1 High effort and high risk reduction
    quadrant-2 Low effort and high risk reduction
    quadrant-3 Low effort and low risk reduction
    quadrant-4 High effort and low risk reduction
    "Enable MFA and block legacy auth": [0.15, 0.9]
    "Make privileged roles eligible": [0.3, 0.8]
    "Disable public endpoints on data stores": [0.45, 0.75]
    "Deploy Sentinel analytics content": [0.6, 0.7]
    "Customer managed keys everywhere": [0.85, 0.5]
    "Confidential computing for all tiers": [0.95, 0.35]
```

## Hands-on lab: posture, detection and response for a small workload
Wire prevention, detection and response together and prove the loop works.

**Phase 1 — Establish posture.** Enable Defender for Cloud plans for servers, containers, storage and Key Vault in a lab subscription, assign the Azure Security Benchmark initiative, and export the current recommendation list with `az security assessment list -o table`. Expected outcome: a baseline list of unhealthy recommendations with resource identifiers.

**Phase 2 — Reduce the top risks.**
```bash
read -s -p "Contoso lab Key Vault administrator password: " KV_ADMIN_PASSWORD
az keyvault secret set --vault-name kv-contoso-sec --name lab-admin-password --value "$KV_ADMIN_PASSWORD"
az storage account update --name stcontososec --resource-group rg-contoso-sec --public-network-access Disabled --allow-blob-public-access false --min-tls-version TLS1_2
az keyvault update --name kv-contoso-sec --resource-group rg-contoso-sec --enable-purge-protection true --enable-rbac-authorization true
az webapp update --name app-contoso-sec --resource-group rg-contoso-sec --https-only true
```
Expected outcome: the corresponding recommendations move to healthy within the next assessment cycle.

**Phase 3 — Enable identity protections.** Require phishing-resistant authentication for administrators, convert a standing role assignment to eligible with PIM, and create a quarterly access review for a privileged group. Expected outcome: the assignment shows as eligible with an approval requirement, and activation appears in the audit log.

**Phase 4 — Build detection and response.** Create a Log Analytics workspace, enable Microsoft Sentinel, connect Microsoft Entra ID and Defender for Cloud connectors, deploy an analytics rule from content hub, and create an automation rule that assigns severity-based incidents to a queue. Expected outcome: a simulated high-risk sign-in produces an incident with entities and an automation run.

**Phase 5 — Test response.** Create a playbook that sends a Teams notification and requires approval before disabling a session, trigger it from the incident, and record the result. Expected outcome: the incident is closed with a classification and the playbook run history shows the approval step.

**Phase 6 — Threat model.** Draw the data flow for the workload, apply STRIDE, and log one control per category with an owner. Expected outcome: a reviewable model with residual risks and target dates.

**Phase 7 — Teardown.** Delete the lab resource groups, retaining exported reports as evidence.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Make privilege temporary | Standing access multiplies breach impact | PIM eligibility with approval, justification and maximum duration |
| Prefer phishing-resistant authentication | MFA fatigue attacks defeat weaker factors | Authentication strengths and excluding legacy protocols |
| Assume breach in design | Detection must exist even with good prevention | Sentinel coverage for identity, control plane and data plane |
| Triage by exploitability | Score chasing wastes capacity | Rank recommendations by attack path and data sensitivity |
| Enforce with policy, then monitor | Manual review does not scale | Azure Policy deny effects with compliant-state dashboards |
| Keep break-glass access monitored | Emergency access bypasses normal controls | Exclusions plus high-severity alerts on any use |
| Automate only reversible actions | Automation failures become outages | Require approval for destructive playbook steps |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Secure score improves but incidents do not fall | Exemptions used to raise score | Track remediation outcomes and expire exemptions |
| Sentinel costs exceed budget | Broad ingestion of low-value logs | Use data lake or on-demand queries, filter connectors, tier retention |
| Alert fatigue in the SOC | Rules deployed without tuning | Baseline noise, correlate and suppress, review detections monthly |
| Detection gap for a real incident | No audit logs enabled for that resource | Enable diagnostic settings by policy for the whole estate |
| Playbook performs an irreversible action by mistake | Automation without approval gates | Add approvals and a compensating playbook, test in a sandbox tenant |
| Keys cannot be revoked quickly | Rotation owned by a single team with no runbook | Document key release policy, automate rotation, rehearse revocation |
| Same control everywhere regardless of data | One-size classification | Classify data first, then apply controls proportionally |

## Knowledge check
1. **Q:** Why is identity described as the primary security control plane in Azure?  **A:** Nearly every action on every resource is authorised through Entra ID, so controlling identity, privilege and session strength controls the estate regardless of network topology.
2. **Q:** What is the difference between CSPM and workload protection in Defender for Cloud?  **A:** CSPM continuously assesses configuration and posture against benchmarks and attack paths, while workload protection plans add runtime threat detection for specific resource types.
3. **Q:** Why is a break-glass account excluded from Conditional Access but alerted on?  **A:** It provides guaranteed emergency access if identity controls misconfigure, and monitoring ensures that access cannot be used without immediate scrutiny.
4. **Q:** When is confidential computing justified over standard encryption?  **A:** When the threat model includes the cloud platform or hypervisor, or when regulation requires data-in-use protection and attestation, rather than only encryption at rest and in transit.
5. **Q:** Why must automated incident response prefer reversible actions?  **A:** Automation executes at scale with limited judgement, so an incorrect destructive action can cause a wider outage than the incident it was responding to.

## Further reading
- [Azure security benchmark](https://learn.microsoft.com/security/benchmark/azure/overview)
- [Microsoft Defender for Cloud plans](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-cloud-introduction)
- [Microsoft Sentinel data connectors](https://learn.microsoft.com/azure/sentinel/connect-data-sources)
- [Privileged Identity Management](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-configure)
- [Azure confidential computing](https://learn.microsoft.com/azure/confidential-computing/overview)
- [Azure Key Vault Managed HSM](https://learn.microsoft.com/azure/key-vault/managed-hsm/overview)

## Next steps
- [Next: Data platform and analytics](./07-data-platform-and-analytics.md)
- [Later: Advanced security, Zero Trust and compliance](../04-expert/07-advanced-security-zero-trust-and-compliance.md)
