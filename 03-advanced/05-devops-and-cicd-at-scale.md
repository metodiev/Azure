# DevOps and CI/CD at Scale

> Build a delivery system where every change is reviewed, tested, observed while it rolls out, and reversible within minutes.

At scale, the pipeline stops being a build script and becomes a product with consumers, versions and an owner. Platform teams must support hundreds of repositories without duplicating YAML, deploy across many environments with approvals that satisfy auditors, and keep deployment risk low through progressive exposure rather than hope. This module covers the platform choices, the branching and approval models, the deployment strategies, the supply chain controls and the rollback mechanics that make high-frequency delivery boring.

## Learning objectives
- Choose between Azure DevOps and GitHub Actions based on existing investment, integration surface and governance requirements.
- Design branching and trunk-based development models that keep integration frequent and rollback trivial.
- Build reusable workflows, composite actions and environment gates that serve many teams without copy-paste YAML.
- Implement rolling, blue/green, canary, ring-based and feature-flag deployments, and know which one each workload needs.
- Integrate database change management, testing pyramids and shift-left quality gates into the same pipeline as application code.
- Secure the software supply chain with dependency scanning, code scanning, SBOM generation, artefact signing and deployment-time verification.

## Prerequisites
- [Module 7: Identity, RBAC and governance](../02-intermediate/07-identity-rbac-and-governance.md) for managed identity, role assignment and governance patterns that pipelines depend on.
- [Module 1: Infrastructure as code on Azure](./01-infrastructure-as-code-on-azure.md) for pipeline gates around Bicep or Terraform deployments.
- [Module 3: Kubernetes on Azure with AKS](./03-kubernetes-on-azure-aks.md) for progressive delivery into clusters and GitOps reconciliation.
- [Module 4: Serverless and event-driven architecture](./04-serverless-and-event-driven-architecture.md) for feature-flag and event-driven rollout patterns.
- Administrator access to a GitHub organisation or Azure DevOps organisation, and permission to create federated credentials and protected environments.

## Azure DevOps versus GitHub Actions
Both are first-class Azure delivery platforms. The decision is usually organisational rather than technical: what the teams already use daily, how much enterprise process is required, and which ecosystem the work is embedded in.

| Dimension | Azure DevOps | GitHub Actions |
| --- | --- | --- |
| Strengths | Boards, Repos, Pipelines, Test Plans and Artifacts in one product with mature enterprise process | Native to code, huge marketplace, excellent matrix and reusable workflow model |
| Reusable logic | Templates with parameters and extends | Reusable workflows and composite actions |
| Approvals and gates | Environment approvals, checks and release gates | Protected environments, required reviewers, custom deployment protection rules |
| Artifacts | Azure Artifacts feeds with upstream sources | GitHub Packages and OCI registries |
| Identity | Service connections with federated workload identity | OIDC federated credentials per environment |
| Best fit | Regulated organisations already standardised on the suite | Teams living in GitHub with infrastructure embedded in the repo |

```mermaid
flowchart LR
    PR["Pull request opened"] --> G1["Lint, unit tests and code scanning"]
    G1 --> G2["Build and sign the artefact"]
    G2 --> G3["IaC what-if or plan against dev"]
    G3 --> AP["Human approval for protected environment"]
    AP --> DEV["Deploy to dev"]
    DEV --> TEST["Automated integration tests"]
    TEST --> CAN["Canary ring with progressive exposure"]
    CAN --> OBS["Observe golden signals and feature flags"]
    OBS --> FULL["Full rollout to remaining rings"]
    OBS -->|Regression detected| RB["Automated rollback to previous artefact"]
    FULL --> DONE["Record deployment, metrics and change ticket"]
```

> [!IMPORTANT]
> Standardise the pipeline, not the application. Teams should inherit stages, scanners and deployment mechanics, while keeping freedom over build steps specific to their stack.

## Branching and integration model
Trunk-based development with short-lived branches keeps integration cost low and makes the deployed artefact train well defined. Long-lived release branches multiply the number of code lines that must be tested and patched, and they hide integration problems until the worst moment.

```mermaid
gitGraph
    commit id: "baseline"
    branch feature-a
    commit id: "scaffold"
    commit id: "tests"
    checkout main
    merge feature-a id: "PR 101" tag: "v1.10.0"
    branch feature-b
    commit id: "refactor"
    checkout main
    branch hotfix
    commit id: "fix"
    checkout main
    merge hotfix id: "PR 102" tag: "v1.10.1"
    checkout feature-b
    commit id: "follow up"
    checkout main
    merge feature-b id: "PR 103" tag: "v1.11.0"
```

| Model | Integration frequency | Rollback story | When it is justified |
| --- | --- | --- | --- |
| Trunk-based with feature flags | Several times a day | Revert commit or disable flag | Default for product teams |
| Short-lived feature branches | Daily to weekly | Revert merge commit | Teams needing review windows |
| Release branches | Weekly to monthly | Cherry-pick to the release branch | Versioned products with support obligations |
| Environment branches | Per environment | Repoint the environment | Avoid for infrastructure, it hides divergence |

## Environments, approvals and gates
Model each environment as a protected environment with its own identity, secrets, reviewers and checks. Keep the same artefact identity flowing through every stage and change only configuration, so what production runs has been executed everywhere else first. Approval gates should verify evidence (test reports, plan diffs, security findings) rather than ask a reviewer to trust a pipeline.

| Gate | Purpose | Typical enforcement |
| --- | --- | --- |
| Plan or what-if review | Show what will change in Azure | Required reviewer with plan attached to the run |
| Security scan | Block known vulnerabilities | Fail on high severity findings with no expiry |
| Policy compliance | Enforce platform standards | Azure Policy deny effects plus pipeline check |
| Change record | Satisfy audit and change management | Automated ticket creation with deployment link |
| Business hours window | Limit blast radius of bad changes | Scheduled deployment or maintenance window |

## Deployment strategies
Strategy choice trades deployment cost and complexity against blast radius and feedback speed.

```mermaid
quadrantChart
    title Deployment strategy trade-offs
    x-axis Infrastructure cost low --> Infrastructure cost high
    y-axis Risk reduction low --> Risk reduction high
    quadrant-1 Costly and low risk
    quadrant-2 Cheap and low risk
    quadrant-3 Cheap and higher risk
    quadrant-4 Costly and higher risk
    "Rolling update": [0.3, 0.5]
    "Ring based rollout": [0.4, 0.8]
    "Canary with flags": [0.35, 0.85]
    "Blue green with duplicate stack": [0.9, 0.75]
```

```mermaid
sequenceDiagram
    participant Dev as Delivery pipeline
    participant Flags as Azure App Configuration
    participant Canary as Canary ring
    participant Mon as Azure Monitor and Grafana
    participant All as All rings
    Dev->>Flags: Publish new feature flag as disabled
    Dev->>Canary: Deploy new artefact to canary ring
    Dev->>Flags: Enable flag for internal tenants
    Canary-->>Mon: Emit latency, error rate and saturation
    Mon-->>Dev: Compare against the baseline window
    Dev->>All: Promote artefact to remaining rings
    Dev->>Flags: Ramp exposure by percentage
    Mon-->>Dev: Confirm golden signals within SLO
    Dev->>Flags: Enable for all tenants
```

Feature flags deserve the same discipline as code: name them, own them, expire them, and evaluate them at a boundary rather than scattering conditions through a codebase. Azure App Configuration supplies the flag store, with snapshot and label support for ring-based exposure.

```mermaid
stateDiagram-v2
    [*] --> Prepared
    state "Artefact published and verified" as Prepared
    state "Deploying to ring" as Deploying
    state "Observing golden signals" as Observing
    state "Rolling back" as RollingBack
    state "Completed" as Completed
    Prepared --> Deploying
    Deploying --> Observing
    Observing --> Completed: signals within SLO
    Observing --> RollingBack: regression or breached budget
    RollingBack --> Prepared: previous artefact restored
    Completed --> [*]
```

```mermaid
gantt
    title Ring based rollout in one week
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m-%d
    section Internal ring
        Deploy and validate :a1, 2026-02-02, 1d
    section Early adopters
        Serve five percent of tenants :b1, 2026-02-03, 2d
    section Broad ring
        Serve fifty percent of tenants :c1, 2026-02-05, 2d
    section Everyone
        Enable for all tenants :d1, 2026-02-07, 1d
```

## Reusable workflows, artefacts and versioning
Composite actions bundle steps; reusable workflows bundle whole jobs and are called with `uses`, which is the mechanism that lets one platform team serve many repositories without duplication. Pin everything you consume: third-party actions by commit SHA, container images by digest, and internal workflows by tag or SHA.

```yaml
name: deploy-service
on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      image_digest:
        required: true
        type: string
permissions:
  id-token: write
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
      - uses: actions/checkout@v4
      - uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
      - run: az deployment group create --resource-group "rg-${{ inputs.environment }}" --template-file main.bicep --parameters "env=${{ inputs.environment }}" imageDigest=${{ inputs.image_digest }}
```

Version artefacts immutably: a semantic version for the release, the commit SHA for provenance, and the image digest for the runtime. Never deploy a mutable tag such as `latest`, because the artefact that passed testing must be the artefact that ships.

## Database change management
Databases break the symmetry of immutable deployment. Apply migrations as a separate pipeline stage with the same review discipline as code, use expand-and-contract changes so old and new application versions can coexist during rollout, keep migrations idempotent and forward-only, and always test the rollback path or the compensating change. Never let an application self-migrate at startup in a multi-instance deployment.

## Testing and shift-left quality gates
- Unit tests run on every commit and block the merge.
- Contract tests validate API and event schemas between producer and consumer before integration.
- Integration tests run against a deployed ephemeral environment with real dependencies where feasible.
- End-to-end smoke tests run immediately after deployment and gate promotion.
- Load and resilience tests run on a schedule and before major releases, with results stored alongside the artefact.
- Security, dependency and licence scans run in the same pipeline, failing the build on policy violations rather than reporting them afterwards.

## Supply chain security
```mermaid
flowchart LR
    SRC["Source commit"] --> DEP["Dependabot and dependency review"]
    SRC --> CODE["CodeQL and secret scanning"]
    DEP --> BUILD["Build with pinned dependencies"]
    CODE --> BUILD
    BUILD --> SBOM["Generate SBOM in CycloneDX format"]
    BUILD --> SIGN["Sign artefact with a trusted certificate"]
    SBOM --> ATTEST["Attest provenance and store in the registry"]
    SIGN --> ATTEST
    ATTEST --> GATE["Deployment verifies signature and provenance"]
    GATE --> DEPLOY["Deploy to AKS or App Service"]
    DEPLOY --> DEF["Microsoft Defender for Cloud posture and code security findings"]
    DEF --> TRIAGE["Triage and remediation backlog"]
```

## Hands-on lab: a reusable pipeline with progressive delivery and automated rollback
Build a pipeline that a platform team could offer to a hundred teams.

**Phase 1 — Create the reusable workflow.** Commit the workflow above as `.github/workflows/deploy-service.yml` in a platform repository, grant the calling repository access, and add a caller workflow with `uses: contoso/platform/.github/workflows/deploy-service.yml@v1`. Expected outcome: the caller repository runs the shared workflow without copying steps.

**Phase 2 — Add federated identity and protected environments.** Create the app registration, add a federated credential for the environment claim, create `dev`, `test` and `prod` environments with required reviewers, and store client, tenant and subscription identifiers as repository or environment variables. Expected outcome: `azure/login` succeeds with no stored secret.

**Phase 3 — Add progressive delivery.** Deploy to a canary ring first, then promote. Use App Configuration for the flag and an Azure Monitor alert on error rate as the gate.

```bash
az appconfig kv set --name appcs-contoso --key ".appconfig.featureflag/NewCheckout" --value '{"id":"NewCheckout","enabled":false}' --content-type application/vnd.microsoft.appconfig.ff+json
az monitor metrics alert create --name alert-error-rate --resource-group rg-contoso-prod --scopes "<app-insights-resource-id>" --condition "avg requests/failed > 5" --window-size 5m --evaluation-frequency 1m
```
Expected outcome: the pipeline stops promotion and reverts when the alert fires.

**Phase 4 — Exercise rollback.** Deploy a deliberately failing build to the canary ring, confirm the pipeline detects the alert, reverts to the previous artefact, disables the flag, and records a failed deployment event. Expected outcome: mean time to recovery is measured in minutes without manual intervention.

**Phase 5 — Verify supply chain controls.** Confirm Dependabot raised a pull request, CodeQL produced no new high findings, the SBOM was published as a build artefact, and the deployment step verified the image signature. Expected outcome: a tampered image fails the deployment gate.

**Phase 6 — Teardown.** Disable the workflow, delete the lab environments and resource groups, and retain the run logs as evidence.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| One artefact promoted across environments | Testing must apply to what ships | Build once, store by digest, change configuration only |
| Reusable workflows over copy-paste | Drift in pipelines creates weekly outages | Central platform repository with versioned reusable workflows |
| Federated credentials everywhere | Secrets in pipelines are the top breach vector | OIDC with environment-scoped subjects and narrow roles |
| Gate on evidence, not opinion | Approvals must be auditable | Attach plan diffs, test reports and scan results to the run |
| Automate rollback | Manual recovery extends outages | Health-gated promotion with automatic revert to the previous digest |
| Expire feature flags | Stale flags hide dead code and change behaviour | Track flags with owners and removal dates |
| Measure deployment outcomes | Delivery metrics drive improvement | Track lead time, deployment frequency, change failure rate and time to restore |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Pipeline works for one team and breaks for others | Reusable workflow expects implicit repository settings | Parameterise inputs and document required variables and permissions |
| Deployments succeed but production fails | Environment configuration drift | Use IaC for configuration and compare environments before promotion |
| Rollback takes an hour | Artefact not immutable, or migrations not backward compatible | Deploy by digest, use expand-and-contract migrations |
| Approval fatigue and rubber stamping | Too many gates with no evidence | Reduce gates, attach evidence, require reviewers only for blast radius |
| Flaky tests block releases | Integration tests sharing state | Isolate test environments per run and quarantine flaky tests with owners |
| Secrets leak through logs | Debug logging of request bodies | Mask outputs, use `::add-mask::`, and scan logs as artefacts |
| Feature flags accumulate forever | No lifecycle ownership | Require owner and expiry at creation, review the flag inventory quarterly |

## Knowledge check
1. **Q:** Why build once and promote the same artefact through every environment?  **A:** Because the tests and scans that validated it then apply to what production runs, and rollback is a digest change rather than a rebuild.
2. **Q:** What is the main advantage of ring-based rollout over a single canary?  **A:** It limits exposure in stages across user groups, giving several opportunities to detect regressions before all traffic is affected.
3. **Q:** Why are feature flags preferable to long-lived branches for unfinished work?  **A:** Code integrates continuously so the trunk stays releasable, while incomplete behaviour stays dark until the flag is enabled.
4. **Q:** Why must database migrations be backward compatible during a rollout?  **A:** Both old and new application versions run simultaneously, so the schema must support both until the rollout completes.
5. **Q:** What does artefact signing and provenance verification prevent?  **A:** It prevents deploying an artefact that was not produced by the trusted pipeline, such as a tampered image pushed directly to the registry.

## Further reading
- [GitHub Actions reusable workflows](https://docs.github.com/actions/using-workflows/reusing-workflows)
- [Azure DevOps environments and approvals](https://learn.microsoft.com/azure/devops/pipelines/process/environments)
- [Azure App Configuration feature flags](https://learn.microsoft.com/azure/azure-app-configuration/concept-feature-management)
- [Deployment strategies for Azure](https://learn.microsoft.com/azure/architecture/guide/technology-choices/deployment-strategies)
- [Microsoft Defender for DevOps](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-devops-introduction)
- [Supply chain security with GitHub](https://docs.github.com/code-security/supply-chain-security/end-to-end-supply-chain/end-to-end-supply-chain-overview)

## Next steps
- [Next: Advanced security architecture](./06-advanced-security-architecture.md)
