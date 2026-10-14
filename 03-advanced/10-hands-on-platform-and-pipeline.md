# Hands-on Platform and Pipeline

> Build a small internal platform end to end: governance, hub network, AKS, registry, gateway, secrets, monitoring and teardown.

This lab assembles the modules of this track into one environment you can deploy, exercise and destroy. It is deliberately small enough to finish in an afternoon and complete enough to include the parts most labs skip: management group and policy structure, a hub with a firewall, private endpoints, an AKS cluster with workload identity and managed observability, a registry, a gateway with policy, diagnostic settings on everything, a Defender triage pass, a cost review and a clean teardown. Every phase states the commands, the expected outcome and the validation step.

> [!CAUTION]
> This lab creates billable resources, including Azure Firewall, AKS node pools, API Management, private endpoints and Log Analytics ingestion. Azure Firewall and AKS are the largest line items, and API Management v2 tiers are not free. Estimate with the Azure pricing calculator first, then run the teardown phase when you finish. Figures anywhere in this module are illustrative examples, not quotes.

## Learning objectives
- Build a management group, subscription and policy structure that enforces platform standards from the first deployment.
- Deploy a hub network with Azure Firewall and peer a workload spoke without creating asymmetric routing.
- Provision AKS with Azure CNI Overlay, workload identity and managed Prometheus and Grafana.
- Wire Azure Container Registry, Key Vault and Log Analytics to private networking and managed identity.
- Deploy a sample workload through GitOps and publish it through API Management with gateway policy.
- Triage Defender for Cloud recommendations, review cost, and tear the environment down completely.

## Prerequisites
- [Module 1: Infrastructure as code on Azure](./01-infrastructure-as-code-on-azure.md), [Module 2](./02-enterprise-networking-and-hybrid-connectivity.md) and [Module 3](./03-kubernetes-on-azure-aks.md) completed, because this lab assumes those design decisions.
- [Module 5: DevOps and CI/CD at scale](./05-devops-and-cicd-at-scale.md), [Module 6](./06-advanced-security-architecture.md) and [Module 8](./08-api-management-and-integration.md) for the pipeline, identity and gateway patterns used here.
- A dedicated lab tenant or subscription where you can create management groups, and Owner at the root management group scope.
- Azure CLI 2.60 or later with the `aks-preview` extension as required, `bicep` via `az bicep install`, `kubectl`, `helm` and `git`.

## Target architecture
```mermaid
flowchart TD
    ROOT["Tenant root management group"]
    ROOT --> PLAT["Platform management group"]
    ROOT --> WORK["Workload management group"]
    PLAT --> CONN["Connectivity subscription"]
    PLAT --> IDSUB["Identity subscription"]
    PLAT --> MGMT["Management subscription"]
    WORK --> PROD["Production subscription"]
    WORK --> NONPROD["Non-production subscription"]
    PROD --> RG1["Workload resource group"]
    NONPROD --> RG2["Workload resource group"]
```

```mermaid
flowchart LR
    subgraph hub["Hub VNet 10.10.0.0/16"]
        FW["Azure Firewall Premium 10.10.0.4"]
        LAW["Log Analytics workspace"]
        KV["Key Vault with private endpoint"]
        ACR["Container registry with private endpoint"]
    end
    subgraph spoke["Workload spoke 10.20.0.0/16"]
        AKS["AKS cluster with overlay pod CIDR"]
        APIMS["API Management Standard v2"]
        PE["Private endpoints for data services"]
    end
    ONPREM["Simulated on-premises 192.168.0.0/16"] --> FW
    FW --> AKS
    FW --> APIMS
    AKS --> ACR
    AKS --> KV
    APIMS --> AKS
    AKS --> PE
    AKS --> LAW
    APIMS --> LAW
```

## Hands-on lab: phased build plan
```mermaid
gantt
    title Platform lab phases
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m-%d
    section Foundation
        Governance structure and policy :p1, 2026-04-06, 1d
        Hub network with firewall :p2, 2026-04-07, 2d
    section Platform
        Observability, key vault and registry :p3, 2026-04-09, 1d
        AKS with workload identity :p4, 2026-04-10, 2d
    section Workload
        GitOps deployment of the sample app :p5, 2026-04-13, 1d
        API Management publication :p6, 2026-04-14, 1d
    section Operate
        Defender triage and cost review :p7, 2026-04-15, 1d
        Teardown :p8, 2026-04-16, 1d
```

## Phase 1: governance and policy foundation
```bash
az account management-group create --name mg-contoso --display-name "Contoso"
az account management-group create --name mg-contoso-platform --display-name "Platform" --parent mg-contoso
az account management-group create --name mg-contoso-workloads --display-name "Workloads" --parent mg-contoso
az account management-group subscription add --name mg-contoso-platform --subscription "<subscription-id>"
az policy assignment create --name deny-public-ip --policy "<policy-definition-id>" \
  --scope "/providers/Microsoft.Management/managementGroups/mg-contoso-platform" --enforcement-mode Default
az policy assignment create --name require-tags --policy "<policy-definition-id>" \
  --scope "/providers/Microsoft.Management/managementGroups/mg-contoso-workloads" --params '{"tagName":{"value":"owner"}}'
```
Expected outcome: two management groups under a root group, the subscription attached to the platform group, and policy assignments visible at management group scope. Validate with `az account management-group show --name mg-contoso --expand --recurse`.

## Phase 2: hub network, firewall and peering
```bash
az group create --name rg-contoso-connectivity --location westeurope
az deployment sub create --name deploy-hub --location westeurope \
  --template-file platform/network/hub.bicep --parameters platform/network/hub.bicepparam
az network firewall policy create --name afwp-hub-weu --resource-group rg-contoso-connectivity --sku Premium
az network firewall create --name afw-hub-weu --resource-group rg-contoso-connectivity \
  --vnet-name vnet-hub-weu --sku AZFW_VNet --tier Premium --policy "/subscriptions/<subscription-id>/resourceGroups/rg-contoso-connectivity/providers/Microsoft.Network/firewallPolicies/afwp-hub-weu"
az network vnet peering create --name spoke-to-hub --resource-group rg-contoso-workload \
  --vnet-name vnet-spoke-app --remote-vnet "/subscriptions/<subscription-id>/resourceGroups/rg-contoso-connectivity/providers/Microsoft.Network/virtualNetworks/vnet-hub-weu" \
  --allow-forwarded-traffic --allow-gateway-transit false
az network route-table route create --route-table-name rt-spoke-app --resource-group rg-contoso-workload \
  --name default-to-firewall --address-prefix 0.0.0.0/0 --next-hop-type VirtualAppliance --next-hop-ip-address 10.10.0.4
az network route-table route create --route-table-name rt-spoke-app --resource-group rg-contoso-workload \
  --name loop-prevention --address-prefix 10.10.0.4/32 --next-hop-type VirtualAppliance --next-hop-ip-address 10.10.0.4
```
Expected outcome: hub and firewall deployed, peering connected, and the spoke subnet associated with a route table that sends internet-bound traffic to the firewall. The subscription-scope deployment creates both `rg-contoso-connectivity` and `rg-contoso-workload`. Validate with `az network nic show-effective-route-table` on a test VM and confirm denied traffic appears in firewall logs.

## Phase 3: observability, key vault and registry
```bash
az group create --name rg-contoso-mgmt --location westeurope
az monitor log-analytics workspace create --name law-contoso --resource-group rg-contoso-mgmt
az keyvault create --name kv-contoso-lab --resource-group rg-contoso-mgmt \
  --enable-rbac-authorization true --enable-purge-protection true
az acr create --name contosoregistrylab --resource-group rg-contoso-mgmt --sku Premium --public-network-enabled false
az network private-endpoint create --name pe-acr --resource-group rg-contoso-mgmt \
  --vnet-name vnet-hub-weu --subnet snet-private-endpoints --private-connection-resource-id "$(az acr show -n contosoregistrylab -g rg-contoso-mgmt --query id -o tsv)" \
  --group-id registry --connection-name acr-connection
az grafana create --name grafana-contoso-lab --resource-group rg-contoso-mgmt
```
Expected outcome: a workspace, a vault that cannot be purged accidentally, a registry with public access disabled and reachable only through the private endpoint, and a managed Grafana instance. Validate by resolving the registry name from inside the hub VNet and confirming it returns the private address.

## Phase 4: AKS with workload identity and managed monitoring
```bash
az aks create --name aks-contoso-lab --resource-group rg-contoso-workload \
  --network-plugin azure --network-plugin-mode overlay --pod-cidr 192.168.0.0/16 \
  --network-dataplane cilium --network-policy cilium --vnet-subnet-id "/subscriptions/<subscription-id>/resourceGroups/rg-contoso-workload/providers/Microsoft.Network/virtualNetworks/vnet-spoke-app/subnets/snet-aks" \
  --enable-oidc-issuer --enable-workload-identity --enable-azure-rbac \
  --enable-managed-prometheus --enable-cluster-autoscaler --min-count 2 --max-count 5 \
  --enable-addons azure-keyvault-secrets-provider --tier standard --generate-ssh-keys
az aks get-credentials --name aks-contoso-lab --resource-group rg-contoso-workload --overwrite-existing
az identity create --name id-contoso-lab-workload --resource-group rg-contoso-workload
az identity federated-credential create --name fc-contoso-sample --identity-name id-contoso-lab-workload \
  --resource-group rg-contoso-workload \
  --issuer "$(az aks show -n aks-contoso-lab -g rg-contoso-workload --query oidcIssuerProfile.issuerUrl -o tsv)" \
  --subject system:serviceaccount:apps:sample-api --audiences api://AzureADTokenExchange
az aks enable-addons --addon monitoring --name aks-contoso-lab --resource-group rg-contoso-workload
```
Expected outcome: an overlay cluster with Cilium, workload identity enabled, autoscaler between two and five nodes, and metrics flowing to managed Prometheus. Validate with `kubectl get nodes -o wide`, `kubectl get pods -n kube-system` and a metrics query in Grafana.

```mermaid
sequenceDiagram
    participant Eng as Platform engineer
    participant Bicep as Bicep and az CLI
    participant ARM as Azure Resource Manager
    participant AKS as AKS cluster
    participant ACR as Container registry
    participant APIM as API Management
    Eng->>Bicep: Run phase scripts with parameter files
    Bicep->>ARM: Deploy governance, network and platform resources
    ARM-->>Eng: Deployment outputs including resource identifiers
    Eng->>AKS: Connect with kubectl and confirm managed add-ons
    Eng->>ACR: Push the sample image and record the digest
    Eng->>AKS: Apply the custom resource that deploys the workload
    AKS->>ACR: Pull the image over the private endpoint using workload identity
    Eng->>APIM: Import the API and apply the gateway policy
    APIM->>AKS: Route authenticated traffic to the workload
    AKS-->>Eng: Emit metrics and logs to the workspace
```

## Phase 5: GitOps deployment of the sample workload
```bash
az k8s-configuration flux create --resource-group rg-contoso-workload --cluster-name aks-contoso-lab \
  --cluster-type managedClusters --name flux-platform --namespace flux-system --scope cluster \
  --url https://github.com/contoso/platform-config --branch main --kustomization name=apps path=./apps prune=true
helm upgrade --install sample-api ./charts/sample-api --namespace apps --create-namespace \
  --set image.repository=contosoregistrylab.azurecr.io/sample-api --set image.digest="sha256-<digest>" \
  --set identity.clientId="<managed-identity-client-id>"
kubectl get pods -n apps -o wide
```
Expected outcome: Flux reconciles the configuration repository, the workload runs, and the pod acquires an Entra ID token through the federated credential with no secrets in the manifest. Validate by reading a Key Vault secret from inside the pod and confirming the image digest matches what was pushed.

## Phase 6: publish through API Management
```bash
az apim create --name apim-contoso-lab --resource-group rg-contoso-workload --sku-name StandardV2 \
  --publisher-email "platform@contoso.example" --publisher-name "Contoso Platform" --location westeurope
az apim api import --service-name apim-contoso-lab --resource-group rg-contoso-workload --path sample \
  --api-id sample-api --specification-format OpenApiJson --specification-url "https://raw.githubusercontent.com/contoso/sample-api/main/openapi.json"
az apim api operation policy create --service-name apim-contoso-lab --resource-group rg-contoso-workload \
  --api-id sample-api --operation-id get-items --value @policies/rate-limit.xml
```
Expected outcome: the API is published behind the gateway with token validation and throttling, and unauthenticated calls return 401. Validate with a call using a valid token, a call without a token, and a burst that trips the rate limit.

## Phase 7: diagnostics, Defender triage and cost review
```bash
az monitor diagnostic-settings create --name to-law --resource "$(az aks show -n aks-contoso-lab -g rg-contoso-workload --query id -o tsv)" \
  --workspace "$(az monitor log-analytics workspace show -n law-contoso -g rg-contoso-mgmt --query id -o tsv)" \
  --logs '[{"category":"kube-audit-admin","enabled":true}]' --metrics '[{"category":"AllMetrics","enabled":true}]'
az security pricing create --name Containers --tier standard
az security assessment list --query "[?status.code=='Unhealthy'].[displayName,resourceDetails.Id]" -o table
az consumption usage list --top 25 --query "[].{resource:instanceName,cost:pretaxCost,currency:currency}" -o table
```
Expected outcome: audit logs and metrics land in the workspace, Defender for Containers reports findings for the cluster and registry, and the 25 largest cost items are visible. Triaging the top five recommendations and the top five cost items is the phase deliverable.

## Final reference environment
```mermaid
flowchart TD
    USERS["Clients"] --> APIMG["API Management with JWT validation and throttle"]
    APIMG --> ING["Cluster ingress to sample API"]
    ING --> PODS["Pods using workload identity"]
    PODS --> ACRP["Container registry private endpoint"]
    PODS --> KVP["Key Vault private endpoint"]
    PODS --> DATAP["Data service private endpoints"]
    PODS --> MON["Log Analytics, managed Prometheus and Grafana"]
    FLUXC["Flux reconciliation from Git"] --> PODS
    DEFC["Defender for Cloud plans"] --> MON
    POLICY["Management group policy assignments"] --> APIMG
    POLICY --> PODS
```

The pipeline that delivers the sample workload follows the same shape as the platform repository.

```mermaid
flowchart LR
    DEV["Developer pull request"] --> CI["Lint, test and build image"]
    CI --> SCAN["Scan, sign and attest the image"]
    SCAN --> PUSH["Push to the registry and record the digest"]
    PUSH --> CFG["Update the configuration repository with the digest"]
    CFG --> GITOPS["Flux reconciles the cluster"]
    GITOPS --> VERIFY["Smoke tests and golden signal checks"]
    VERIFY -->|Failure| ROLL["Revert the commit and re-reconcile"]
    VERIFY -->|Success| REC["Record deployment in the change log"]
```

## Phase 8: teardown
```mermaid
stateDiagram-v2
    [*] --> CaptureEvidence
    state "Export configs, dashboards and reports" as CaptureEvidence
    state "Delete workload namespace and Helm release" as RemoveWorkload
    state "Delete clusters and registries" as RemovePlatform
    state "Delete resource groups" as RemoveGroups
    state "Delete policy assignments and management groups" as RemoveGovernance
    CaptureEvidence --> RemoveWorkload
    RemoveWorkload --> RemovePlatform
    RemovePlatform --> RemoveGroups
    RemoveGroups --> RemoveGovernance
    RemoveGovernance --> [*]
```

```bash
helm uninstall sample-api --namespace apps
az group delete --name rg-contoso-workload --yes --no-wait
az group delete --name rg-contoso-connectivity --yes --no-wait
az group delete --name rg-contoso-mgmt --yes --no-wait
az policy assignment delete --name deny-public-ip --scope "/providers/Microsoft.Management/managementGroups/mg-contoso-platform"
az account management-group delete --name mg-contoso-platform
az account management-group delete --name mg-contoso-workloads
az account management-group delete --name mg-contoso
```
Expected outcome: all resource groups disappear, policy assignments are removed, and the subscription returns to its original state. Validate with `az group list -o table` and `az account management-group list`.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Deploy platform layers as separate deployments | Partial failures stay contained and redeployable | One Bicep deployment and parameter file per phase |
| Keep parameter files per environment | Prevents retyped values and drift | `dev` and `prod` parameter files under source control |
| Verify each phase before the next | Failures are cheaper to isolate early | Use the stated validation command as a gate |
| Keep the pod CIDR separate from the VNet | Preserves address space and simplifies peering | Overlay networking with a documented pod CIDR |
| Use managed identity everywhere | Eliminates credentials in manifests and pipelines | Federated credentials plus RBAC role assignments |
| Centralise logging in one workspace | Cross-resource queries and correlation | Diagnostic settings on every resource, ideally by policy |
| Destroy the lab when finished | Cost without learning is waste | Scheduled teardown phase with exported evidence |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| AKS creation fails with subnet errors | Subnet too small or not delegated to the cluster | Size the subnet for nodes and pods, and use the correct service association |
| Pods cannot pull from the registry | Private endpoint or DNS missing in the spoke | Link the registry private zone to the spoke VNet and confirm resolution |
| Firewall blocks the cluster's egress | Denied rules for control plane or add-on traffic | Review firewall logs and add the required destinations with justification |
| Deployments fail after policy assignment | Policy effect denies a required resource property | Check the non-compliance reason and fix the template, not the policy |
| Secrets visible in pod manifests | Values committed instead of referenced | Use the Key Vault CSI driver with workload identity |
| API returns 401 for valid tokens | Audience or issuer mismatch | Match the `aud` claim and issuer to the API registration exactly |
| Lab cost exceeds expectation | Firewall, AKS nodes and ingestion left running | Run the teardown phase and set a budget alert on the subscription |

## Knowledge check
1. **Q:** Why attach policy assignments at management group scope in a lab?  **A:** So every current and future subscription inherits the standard, which is the same mechanism used in production landing zones.
2. **Q:** Why is the firewall's own address added as a route in the spoke route table?  **A:** To prevent a routing loop, because the default route would otherwise send the firewall's own traffic back to the firewall.
3. **Q:** What does workload identity remove from this lab?  **A:** Stored credentials: the pod exchanges a projected service account token for an Entra ID token through a federated credential, so no secret exists in the cluster.
4. **Q:** Why keep the pod CIDR outside the VNet address space?  **A:** Overlay networking preserves VNet address space and avoids sizing a pod subnet per cluster, which matters when many clusters share an address plan.
5. **Q:** What evidence should be captured before teardown?  **A:** Deployment outputs, policy compliance, Defender findings, dashboards, cost reports and the architecture diagram, so the learning survives the deletion.

## Further reading
- [Azure landing zone design areas](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/design-areas)
- [AKS baseline architecture](https://learn.microsoft.com/azure/architecture/reference-architectures/containers/aks/baseline-aks)
- [Azure Firewall Premium](https://learn.microsoft.com/azure/firewall/premium-features)
- [Azure Monitor managed Prometheus](https://learn.microsoft.com/azure/azure-monitor/essentials/prometheus-metrics-overview)
- [Azure Container Registry private endpoints](https://learn.microsoft.com/azure/container-registry/container-registry-private-link)
- [Azure pricing calculator](https://azure.microsoft.com/pricing/calculator/)

## Next steps
- [Next: Enterprise landing zones and governance at scale](../04-expert/01-enterprise-landing-zones-and-governance-at-scale.md)
