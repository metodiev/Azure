# Kubernetes on Azure with AKS

> Run production Kubernetes on Azure with deliberate choices about networking, identity, scaling and upgrade safety.

Azure Kubernetes Service (AKS) removes the burden of running a control plane, but it does not remove design work: pod addressing, ingress, identity, autoscaling, upgrade cadence and cost all remain your decisions, and each one has a failure mode that only appears under production load. This module works through the AKS architecture and the platform decisions that experienced teams revisit most often, then closes with the GitOps delivery and observability patterns that keep clusters consistent across regions and environments.

## Learning objectives
- Compare AKS Automatic and AKS Standard, and select node pool types, node images and security-hardened node options for a given workload mix.
- Choose between Azure CNI Overlay, Azure CNI Pod Subnet and legacy Kubenet, and enable a network policy engine that matches the cluster's dataplane.
- Design ingress with Application Gateway for Containers, the application routing add-on, NGINX or the Istio add-on, including egress control.
- Replace deprecated pod identity with Microsoft Entra Workload ID and Azure RBAC for Kubernetes authorisation.
- Combine HPA, VPA, KEDA, cluster autoscaler and Node Auto Provisioning without creating conflicting scaling loops.
- Plan upgrades with release channels, node image auto-upgrade, surge settings and maintenance windows, and keep secrets in Key Vault with the CSI driver.

## Prerequisites
- [Module 3: Containers and container apps](../02-intermediate/03-containers-and-container-apps.md) for container hosting options, registries and image basics.
- [Module 2: Enterprise networking and hybrid connectivity](./02-enterprise-networking-and-hybrid-connectivity.md) for hub-and-spoke networking, firewalls and private endpoints that cluster traffic depends on.
- [Module 1: Infrastructure as code on Azure](./01-infrastructure-as-code-on-azure.md) for provisioning clusters and node pools from reviewed Bicep or Terraform.
- Working knowledge of Kubernetes objects: deployments, services, ingress, config maps, horizontal pod autoscalers and pod disruption budgets.
- Azure CLI 2.60 or later with the `aks-preview` extension where needed, `kubectl`, `helm`, and a container registry you can push to.

## Control plane, node pools and node images
The AKS control plane is managed, but its availability tier is your choice: the free tier has no financially backed SLA, the standard tier offers an uptime SLA, and the premium tier adds long-term support versions and higher reliability targets. A variant decision sits alongside the tier: AKS Automatic is the opinionated cluster option that preconfigures networking, autoscaling, workload identity, policy and monitoring defaults so a team gets a production-shaped cluster with far less configuration surface, while AKS Standard remains the choice when the platform team must own those decisions. AKS Automatic capabilities and regional availability are evolving, so confirm current support before standardising on it. Node pools come in two flavours: system pools run critical add-ons and should remain small but resilient, while user pools host workloads and can be tuned per workload class.

| Pool type | Purpose | Practical guidance |
| --- | --- | --- |
| System | CoreDNS, metrics server, tunnelling | At least two nodes, armoured with taints where appropriate |
| User, general purpose | Stateless services and APIs | Enable cluster autoscaler with sensible minimum and maximum |
| Spot | Batch, CI runners, interruptible jobs | Combine with taints and tolerations, accept eviction |
| GPU | Inference and training | Use GPU node images, consider time-sharing for light loads |
| ARM64 | Cost-efficient stateless workloads | Verify multi-architecture images in the registry |
| Confidential or FIPS nodes | Regulated workloads | Choose CVM or FIPS node images, accept reduced pool size options |

```mermaid
flowchart TD
    CP["Managed AKS control plane with a chosen tier"]
    CP --> SYS["System node pool across availability zones"]
    CP --> U1["User pool for general workloads"]
    CP --> U2["Spot pool for batch and CI"]
    CP --> U3["GPU pool for inference"]
    SYS --> CPI["Container insights and managed Prometheus"]
    U1 --> APIS["Ingress and application pods"]
    U2 --> JOBS["Interruptible jobs with tolerations"]
    U3 --> INF["Model serving workloads"]
    APIS --> REG["Azure Container Registry with private endpoint"]
```

> [!IMPORTANT]
> Node image upgrades and Kubernetes version upgrades are different operations. A version upgrade moves the control plane and nodes to a new Kubernetes release; a node image upgrade applies the latest OS image and security patches at the current version.

## Networking models
Pod addressing is the decision that is hardest to change later because it touches subnet sizing, IP planning and firewall rules.

| Model | Pod IP source | Strengths | Costs |
| --- | --- | --- | --- |
| Azure CNI Overlay | Private overlay CIDR, separate from the VNet | Preserves VNet IP space, supports large clusters, simpler subnet planning | Pod IPs not directly routable from outside the cluster without configuration |
| Azure CNI Pod Subnet | Dedicated subnet for pods | Pods addressable from the VNet, direct connectivity to private endpoints | Requires careful subnet sizing as clusters grow |
| Kubenet | Route table based, overlay addresses | Small VNet footprint | Legacy, limited features, avoid for new clusters |
| Cilium dataplane | eBPF based with Azure CNI | High performance, rich network policy and observability | Requires a compatible networking and policy combination |

```mermaid
flowchart TD
    A["Cluster requirement"] --> B{"Pods must be directly addressable from the VNet?"}
    B -->|Yes| C["Azure CNI with dynamic pod IP allocation on a pod subnet"]
    B -->|No| D{"Large pod counts with constrained VNet space?"}
    D -->|Yes| E["Azure CNI Overlay with a private CIDR"]
    D -->|No| F{"Need eBPF policy and high throughput?"}
    F -->|Yes| G["Cilium dataplane with network policies"]
    F -->|No| H["Azure CNI Overlay with Azure network policy"]
    C --> I["Enable a network policy engine before workloads land"]
    E --> I
    G --> I
    H --> I
```

Enable a network policy engine at cluster creation, not afterwards: Azure network policies for basic ingress and egress rules, Calico for a broader feature set, or Cilium when the dataplane is Cilium. Combine policies with cluster egress control so workloads cannot reach arbitrary internet endpoints.

## Ingress, gateways and egress
Ingress choice determines how much of the traffic path you operate. Application Gateway for Containers integrates with the Gateway API and provides managed layer 7 load balancing; the application routing add-on delivers NGINX ingress managed by AKS; the Istio add-on adds service mesh capabilities when mutual TLS, traffic splitting and rich telemetry are required.

```mermaid
flowchart LR
    USERS["Internet clients"] --> AFD["Azure Front Door or Application Gateway with WAF"]
    AFD --> AGC["Application Gateway for Containers"]
    AFD --> NGX["NGINX ingress from the app routing add-on"]
    AGC --> SVC["Kubernetes services in user pool"]
    NGX --> SVC
    ISTIO["Istio add-on sidecars and gateways"] --> SVC
    SVC --> NP["Pods with network policies applied"]
    NP --> EGR["Egress through NAT gateway or Azure Firewall"]
    EGR --> PE["Private endpoints and required external APIs"]
    SVC --> KV["Key Vault secrets through the CSI driver"]
```

> [!TIP]
> Give egress a stable identity early. A NAT gateway with a user-assigned public IP, or egress through Azure Firewall, avoids the classic problem of a partner allow-listing an outbound address that changes when nodes are recycled.

## Identity and access
Pod-managed identity is retired; Microsoft Entra Workload ID is the supported pattern. Each workload gets a Kubernetes service account annotated with a client ID, and a federated identity credential on a user-assigned managed identity or app registration trusts that specific service account in that specific namespace, so no secret is stored in the cluster.

```mermaid
sequenceDiagram
    participant Pod as Workload pod
    participant SA as Kubernetes service account
    participant Webhook as AKS workload identity webhook
    participant Entra as Microsoft Entra ID
    participant KV as Azure Key Vault
    Pod->>SA: Request a token for the projected service account
    SA->>Webhook: Projected token mapped through the federated credential
    Webhook->>Entra: Exchange the token for an access token
    Entra-->>Pod: Access token scoped to the managed identity
    Pod->>KV: Read a secret using that identity
    KV-->>Pod: Return the secret value
```

Pair workload identity with Azure RBAC for Kubernetes authorisation so cluster access is governed by Entra groups and role assignments, disable local accounts, and keep cluster-admin bindings to a small, audited group. Use the Key Vault provider for Secrets Store CSI driver for secrets and certificates rather than committing them as Kubernetes Secrets.

## Scaling without conflicting loops
Each autoscaler solves a different problem, and combining them incorrectly produces oscillation: pods scale up, nodes scale up, then both scale down and repeat.

| Mechanism | Scales | Typical signal | Caveat |
| --- | --- | --- | --- |
| Horizontal pod autoscaler | Pod replicas | CPU, memory or custom metrics | Needs accurate requests or it misbehaves |
| Vertical pod autoscaler | Pod requests and limits | Historical usage | Restarts pods, so use recommendation mode for critical services |
| KEDA | Pod replicas from external events | Queue length, Event Hubs lag, Kafka lag | Event source credentials must stay out of the cluster |
| Cluster autoscaler | Node count per pool | Pending pods | Large node minimums defeat the purpose |
| Node Auto Provisioning | Node pool composition | Pod requirements | Newer behaviour, validate against your platform baselines |

```mermaid
flowchart TD
    A["Demand signal detected"] --> B{"Signal is CPU or memory?"}
    B -->|Yes| C["Horizontal pod autoscaler scales replicas"]
    B -->|No| D{"Signal is an external event source?"}
    D -->|Yes| E["KEDA scales replicas from queue or lag"]
    D -->|No| F["Vertical pod autoscaler adjusts requests in recommendation mode"]
    C --> G{"Pending pods remain unschedulable?"}
    E --> G
    F --> G
    G -->|Yes| H["Cluster autoscaler or Node Auto Provisioning adds nodes"]
    G -->|No| I["Review utilisation and rightsize requests monthly"]
    H --> I
```

## Upgrades, maintenance and node image hygiene
Upgrade safety is mostly about draining: pod disruption budgets that are too strict block upgrades, and surge settings that are too small make upgrades slow. Use the stable or rapid release channel according to your tolerance, enable node image auto-upgrade, and pin the actual Kubernetes versions in your infrastructure code so a channel never surprises a compliance review.

```mermaid
gantt
    title Quarterly AKS upgrade plan
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m-%d
    section Preparation
        Inventory API deprecations :a1, 2026-01-05, 10d
        Test upgrade in dev cluster :a2, after a1, 7d
    section Execution
        Upgrade system pool :b1, 2026-01-22, 2d
        Upgrade user pools with surge :b2, after b1, 5d
    section Validation
        Verify workloads and policies :c1, after b2, 3d
        Update baseline documentation :c2, after c1, 4d
```

Set maintenance windows so control plane and node image operations land outside business hours, and be explicit about `maxSurge` because the default consumes extra nodes and quota. Where hard isolation is required, use `maxUnavailable` with a lower surge instead, accepting longer upgrades.

## Storage, security and observability
- **Storage.** Azure Disk CSI for block storage with `ReadWriteOnce`, Azure Files CSI for shared `ReadWriteMany` and SMB or NFS semantics, Azure Blob CSI for object access. Match the storage class to the access pattern, and use volume snapshots for backup rather than copying files.
- **Security posture.** Microsoft Defender for Containers supplies vulnerability assessment, runtime threat detection and Kubernetes control plane hardening recommendations; Azure Policy with Gatekeeper enforces platform baselines at admission; admission policies validate images and configuration.
- **Supply chain.** Sign images with Notation and verify signatures at admission, scan images in the registry, and pin images by digest so a retagged image cannot change what runs.
- **Observability.** Container insights for cluster-level telemetry, Azure Monitor managed Prometheus for metrics with Azure Monitor managed Grafana for dashboards and alerting. Keep cardinality under control by dropping unused metrics at scrape time.
- **Cost.** Rightsize requests, use spot for interruptible work, tune autoscaler minimums, consolidate small clusters, and review idle node pools weekly. Prefer scale-to-zero patterns where latency permits.

```mermaid
flowchart TD
    AKS["AKS workload managed by Git"] --> REPO["Configuration repository with overlays"]
    AKS --> POL["Azure Policy and Gatekeeper constraints"]
    AKS --> DEF["Defender for Containers findings"]
    REPO -->|Flux or Argo CD reconcile| AKS
    DEF --> TRIAGE["Triage recommendations and exceptions"]
    POL --> TRIAGE
    TRIAGE --> BACKLOG["Remediation backlog with owners"]
    BACKLOG --> REPO
```

## Hands-on lab: a production-shaped cluster with workload identity and managed monitoring
Build a cluster that already reflects production constraints, then deploy a sample workload that authenticates without secrets.

**Phase 1 — Provision the cluster with overlay networking, workload identity and managed monitoring.**
```bash
az aks create --name aks-contoso-prod --resource-group rg-contoso-aks --location westeurope \
  --network-plugin azure --network-plugin-mode overlay --pod-cidr 192.168.0.0/16 \
  --network-policy cilium --nodepool-name system --node-count 2 \
  --enable-oidc-issuer --enable-workload-identity --enable-azure-rbac \
  --enable-managed-prometheus --enable-cluster-autoscaler --min-count 2 --max-count 6 \
  --tier standard --generate-ssh-keys
az aks get-credentials --name aks-contoso-prod --resource-group rg-contoso-aks --overwrite-existing
```
Expected outcome: `kubectl get nodes -o wide` lists two system nodes, and `az aks show` reports the OIDC issuer URL and enabled add-ons.

**Phase 2 — Add a spot pool with taints and confirm scheduling behaviour.**
```bash
az aks nodepool add --cluster-name aks-contoso-prod --resource-group rg-contoso-aks \
  --name spotpool --priority Spot --eviction-policy Delete --spot-max-price -1 \
  --node-count 1 --min-count 0 --max-count 4 --enable-cluster-autoscaler \
  --node-taints "kubernetes.azure.com/scalesetpriority=spot:NoSchedule" --labels workload=batch
```
Expected outcome: only pods with a matching toleration schedule onto the spot pool.

**Phase 3 — Wire workload identity and Key Vault.**
```bash
az identity create --name id-contoso-workload --resource-group rg-contoso-aks
az identity federated-credential create --name fc-contoso-sample \
  --identity-name id-contoso-workload --resource-group rg-contoso-aks \
  --issuer "$(az aks show -n aks-contoso-prod -g rg-contoso-aks --query oidcIssuerProfile.issuerUrl -o tsv)" \
  --subject system:serviceaccount:contoso:sample-api --audiences api://AzureADTokenExchange
```
Expected outcome: a pod in namespace `contoso` with service account `sample-api` acquires an Entra ID token and reads a Key Vault secret with no credentials in the cluster.

**Phase 4 — Deploy the sample workload with a policy, then validate.**
Apply a namespace with a `resourcequota` and a `limitrange`, deploy the sample API with an ingress route from the application routing add-on, and add a horizontal pod autoscaler. Validate with `kubectl get hpa`, `kubectl get events --field-selector reason=FailedScheduling`, and a load test against the ingress hostname. Expected outcome: replicas rise with load, nodes are added by the cluster autoscaler, and no pod is denied by policy.

**Phase 5 — Observe and rightsize.** Query managed Prometheus for `container_memory_working_set_bytes` per pod, compare with requests, adjust requests, and confirm the HPA target is still reached with the new values.

**Phase 6 — Teardown.** Delete the sample namespace, remove the spot pool with `az aks nodepool delete`, then delete the resource group when the evidence is captured.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Decide pod addressing before workloads land | Changing CNI mode later means rebuilding | Choose Overlay or pod subnet during design, verify against private endpoint access needs |
| Enable network policy at creation | Retrofitting policies leaves unknown flows | Select Cilium, Calico or Azure policies at cluster creation |
| Prefer workload identity over secrets | Credentials in clusters leak easily | Federated credentials per namespace and service account, no stored secrets |
| Separate system and user pools | Add-on disruption must not stop with workloads | Dedicated system pool with at least two nodes |
| Tune autoscaler limits per pool | Unbounded growth breaks budgets | Set maximum node counts from a cost model, alert on ceiling hits |
| Automate upgrades with maintenance windows | Manual upgrades get deferred indefinitely | Release channel, node image auto-upgrade, maintenance window, surge settings tested |
| Use managed Prometheus and Grafana | Cluster-local monitoring cannot survive cluster loss | Azure Monitor managed Prometheus with Grafana dashboards and alerts |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Pods stuck Pending during scale-out | Node pool maximum reached or quota exhausted | Raise maximum counts, check vCPU quota, review pending pod events |
| Ingress returns 502 after node recycling | Backend health probe or endpoint churn | Configure readiness probes and correct ingress annotations |
| Upgrade stalls for hours | Pod disruption budget blocks eviction | Loosen the budget, or raise surge nodes temporarily |
| Egress IP changes and partners block traffic | Traffic leaves through node public IPs | Route egress through NAT gateway or Azure Firewall with a static address |
| Workload cannot get a token | Federated credential subject mismatch | Match subject exactly to namespace and service account name |
| Autoscalers fight each other | HPA and VPA both manage the same pods | Use VPA in recommendation mode for HPA-managed deployments |
| Metrics cost spikes unexpectedly | High-cardinality custom metrics ingested | Drop unused series, review metric relabeling and retention |

## Knowledge check
1. **Q:** Why is Azure CNI Overlay often preferred over pod subnet allocation?  **A:** It allocates pod addresses from a separate private CIDR, so it preserves VNet address space and supports large clusters without sizing a pod subnet per cluster.
2. **Q:** What replaced pod-managed identity in AKS?  **A:** Microsoft Entra Workload ID, which federates a Kubernetes service account with a managed identity or app registration using OIDC and stores no credentials in the cluster.
3. **Q:** When should you use VPA rather than HPA?  **A:** When the problem is incorrect requests and limits rather than replica count; VPA in recommendation mode informs rightsizing without restarting pods.
4. **Q:** Why does `maxSurge` matter during an upgrade?  **A:** Surge nodes are created temporarily, so they consume subscription quota and cost, and a value that is too low stretches the upgrade window.
5. **Q:** What is the practical difference between a Kubernetes version upgrade and a node image upgrade?  **A:** A version upgrade changes the Kubernetes release for the control plane and nodes, while a node image upgrade applies OS and security patches without changing the Kubernetes version.

## Further reading
- [AKS networking concepts](https://learn.microsoft.com/azure/aks/concepts-network)
- [Microsoft Entra Workload ID on AKS](https://learn.microsoft.com/azure/aks/workload-identity-overview)
- [AKS cluster autoscaler](https://learn.microsoft.com/azure/aks/cluster-autoscaler)
- [KEDA on AKS](https://learn.microsoft.com/azure/aks/keda-about)
- [Azure Monitor managed Prometheus](https://learn.microsoft.com/azure/azure-monitor/essentials/prometheus-metrics-overview)
- [Application Gateway for Containers](https://learn.microsoft.com/azure/application-gateway/for-containers/overview)

## Next steps
- [Next: Serverless and event-driven architecture](./04-serverless-and-event-driven-architecture.md)
- [Later: Multi-region and global-scale architecture](../04-expert/03-multi-region-and-global-scale-architecture.md)
