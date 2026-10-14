# Containers and Container Apps

> Package once, run anywhere in Azure, and pick the container platform whose operational cost matches the workload.

Containers solve packaging and startup-time problems that virtual machines cannot: the image is immutable, the dependency graph is explicit, and a cold start is seconds rather than minutes. Azure offers four container destinations, and the difference between them is mostly how much cluster and orchestrator responsibility you accept.

## Learning objectives

- Contrast containers with virtual machines in terms of isolation, startup and operational ownership.
- Choose an image registry tier and enable geo-replication, tasks and vulnerability scanning.
- Run single-container and multi-container workloads on Azure Container Instances.
- Design Container Apps environments, revisions, traffic splitting, KEDA scale rules, Dapr integration and jobs.
- Build, tag and push an image end to end, then deploy it with a safe revision strategy.
- Apply container security basics and select the right platform with a decision diagram.

## Prerequisites

- [Virtual machines in depth](./01-virtual-machines-in-depth.md) and [cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md)
- [App Service and web hosting](./02-app-service-and-web-hosting.md)
- Docker or an equivalent container CLI, plus Azure CLI 2.60 or later with the `containerapp` extension.

## Containers versus virtual machines

A virtual machine virtualises hardware and runs a full operating system with its own kernel. A container virtualises the operating system: processes share the host kernel and are isolated by namespaces and control groups. The consequences are practical rather than academic.

```mermaid
flowchart LR
    subgraph VMHOST["Virtual machine host"]
        HYPER["Hypervisor"] --> V1["Guest OS plus app"]
        HYPER --> V2["Guest OS plus app"]
    end
    subgraph CONHOST["Container host"]
        KERNEL["Shared host kernel"] --> C1["Container process"]
        KERNEL --> C2["Container process"]
        KERNEL --> C3["Container process"]
    end
    VMHOST -.->|Minutes to boot, GB of memory| SLOW["Higher overhead"]
    CONHOST -.->|Seconds to boot, MB of memory| FAST["Lower overhead"]
```

| Dimension | Virtual machine | Container |
| --- | --- | --- |
| Isolation boundary | Hardware virtualisation | Kernel namespaces and cgroups |
| Boot time | Minutes | Seconds or less |
| Patching owner | You patch the guest OS | You rebuild and redeploy the image |
| Density | Tens per host | Hundreds per host |
| Stateful workloads | Fully supported | Possible, but requires volumes and care |

## Azure Container Registry

Azure Container Registry (ACR) stores and distributes OCI artefacts. Tier choice decides throughput, storage and the features you can use.

| Tier | Storage | Throughput | Notable features |
| --- | --- | --- | --- |
| Basic | Limited | Low | Entry level, suitable for dev |
| Standard | Larger | Medium | Most production workloads |
| Premium | Largest | High | Geo-replication, private endpoints, customer-managed keys, zone redundancy |

Three capabilities are worth designing in from the start. **Geo-replication** (Premium) places a registry replica near each consumer region, which converts a cross-region pull into a local one and shortens cold starts. **ACR Tasks** builds images in Azure from a Dockerfile or a base-image update trigger, so you do not need a build agent. **Vulnerability scanning** can be performed by Microsoft Defender for Containers on push, or by an ACR integrated scanner, and findings should gate promotion rather than only produce dashboards.

## Azure Container Instances

Azure Container Instances (ACI) runs one or more containers as a **container group** on a shared host, with the group sharing a network namespace, lifecycle and, optionally, mounted volumes. ACI is the fastest way to run a bounded job or a small sidecar workload, and it has no orchestrator: no rolling upgrades, no autoscaling, no self-healing beyond a restart policy.

```mermaid
sequenceDiagram
    participant DEV as Developer
    participant ACR as Azure Container Registry
    participant ACI as Azure Container Instances
    participant LOG as Log Analytics
    DEV->>ACR: az acr build or docker push
    DEV->>ACI: az container create with image reference
    ACI->>ACR: Pull image with managed identity
    ACI-->>DEV: State Running with private IP
    ACI->>LOG: Stream stdout and stderr
    DEV->>ACI: az container logs and az container exec
```

Typical ACI fits: batch data processing, build or test agents, and short-lived utility containers. Typical non-fits: a web API that must scale with demand or survive a node failure without a gap.

## Azure Container Apps

Container Apps is a serverless container platform built on Kubernetes primitives, but you never see the cluster. The unit of deployment is an app inside an **environment**; the unit of versioning is a **revision**.

- **Environments** provide the shared network boundary, logging destination and (optionally) a VNet for private ingress and egress.
- **Revisions** are immutable snapshots of an app. Single revision mode replaces the previous revision; multiple revision mode keeps older revisions addressable.
- **Traffic splitting** routes a percentage of requests to named revisions, which gives canary and blue-green releases without extra infrastructure.
- **Scale rules** are declarative: HTTP concurrency or a KEDA scaler such as a Service Bus queue length, an Event Hubs lag or a Redis list length, with a minimum and maximum replica count.
- **Dapr integration** provides service-to-service invocation, pub/sub, state and secret building blocks through a sidecar, without a service registry in your code.
- **Jobs** run to completion on a manual, scheduled or event trigger, which covers the batch cases that ACI used to own.

```mermaid
flowchart TD
    SB["Service Bus queue"] -->|queue length scaler| SR["Scale rule"]
    HTTP["HTTP concurrency"] --> SR
    SR --> REV["Revision v2"]
    REV -->|replicas 0 to 30| ENV["Container Apps environment"]
    REV --> SVC["Dapr sidecar"]
    SVC --> STATE["State store"]
    SVC --> PUBSUB["Pub/sub topic"]
    JOB["Container Apps job"] --> ENV
```

```mermaid
stateDiagram-v2
    [*] --> Provisioning
    Provisioning --> Active : Revision provisioned
    Active --> ReceivingTraffic : Traffic weight above zero
    ReceivingTraffic --> Idle : Traffic weight set to zero
    Idle --> ReceivingTraffic : Traffic shifted back
    Idle --> Deactivated : No traffic and revision retired
    Active --> Failed : Health probe fails repeatedly
    Failed --> Active : New revision provisioned
```

In multiple revision mode you can progressively shift traffic, for example ten percent to the new revision, watch error rates and latency, then move the remaining ninety percent. If the new revision misbehaves, shift the weight back; the old revision is still running.

## Choosing a container platform

```mermaid
flowchart TD
    A["Container workload"] --> B{"Needs full Kubernetes API and CRDs"}
    B -->|Yes| AKS["Azure Kubernetes Service"]
    B -->|No| C{"Long-running HTTP service with autoscale"}
    C -->|Yes| D{"Wants serverless scale to zero and revisions"}
    D -->|Yes| ACA["Azure Container Apps"]
    D -->|No| ASE["App Service for containers"]
    C -->|No| E{"Runs to completion or short lived"}
    E -->|Yes| F{"Single run or scheduled batch"}
    F -->|Yes| ACI["Azure Container Instances"]
    F -->|No| G["Container Apps jobs with KEDA trigger"]
```

| Platform | You manage | Scale model | Best fit |
| --- | --- | --- | --- |
| Container Instances | Nothing beyond the container | None, fixed replicas | Bounded jobs, burst utilities |
| Container Apps | The app and its revisions | KEDA and HTTP, scale to zero | Microservices and APIs with variable load |
| App Service for containers | The app and its plan | Plan-level autoscale, no scale to zero | Lift-and-shift web apps needing slots and VNet integration |
| Azure Kubernetes Service | Nodes, upgrades, ingress, policy | Cluster autoscaler and HPA or KEDA | Complex platforms, custom operators, multi-tenant clusters |

```mermaid
quadrantChart
    title Container platforms by operational effort and control
    x-axis Low operational effort --> High operational effort
    y-axis Low control --> High control
    quadrant-1 Platform engineering
    quadrant-2 Custom platforms
    quadrant-3 Task runners
    quadrant-4 Opinionated hosting
    Container Instances: [0.08, 0.12]
    Container Apps: [0.35, 0.45]
    App Service containers: [0.45, 0.35]
    AKS: [0.92, 0.90]
```

## Building and pushing an image

```bash
export ACR=acrcontoso<uniquename>
export RG=rg-containers-lab
az group create --name $RG --location swedencentral
az acr create --resource-group $RG --name $ACR --sku Premium \
  --zone-redundancy Enabled
az acr build --registry $ACR --image webapp:1.0.0 ./src
```

**What just happened:** a Premium registry was created with zone redundancy, and ACR Tasks built the image in Azure from `./src/Dockerfile`, so no local Docker daemon was needed. Expect a run identifier and a successful build log.

```bash
az acr repository show-tags --name $ACR --repository webapp -o table
az acr replication create --registry $ACR --location westeurope
```

**What just happened:** the tag list confirms `1.0.0` exists and a second replica now serves pulls in West Europe, close to consumers in that region.

## Container security basics

```mermaid
mindmap
  root((Container security))
    n1["Base image hygiene"]
      n2["Minimal distroless or alpine"]
      n3["Pin by digest"]
    n4["Scanning"]
      n5["Scan on push"]
      n6["Block on critical findings"]
    n7["Runtime"]
      n8["Run as non-root"]
      n9["Read-only root filesystem"]
      n10["Drop Linux capabilities"]
    n11["Supply chain"]
      n12["Sign images"]
      n13["Separate build and run identities"]
```

Practical rules that prevent most incidents: never run as root, set a read-only root filesystem and mount writable volumes explicitly, pin base images by digest so a tag cannot move underneath you, keep secrets in Key Vault rather than in image layers or environment variables, and use a managed identity with `AcrPull` so no registry password exists anywhere.

## Hands-on lab: Push, deploy and canary a revision

```bash
export ENV=cae-lab
export APP=ca-web-lab
az containerapp env create --resource-group $RG --name $ENV --location swedencentral
az containerapp create --resource-group $RG --name $APP \
  --environment $ENV --image $ACR.azurecr.io/webapp:1.0.0 \
  --registry-server $ACR.azurecr.io --registry-identity system \
  --target-port 8080 --ingress external \
  --min-replicas 0 --max-replicas 10 --revision-mode multiple
```

**What just happened:** a Container Apps environment and app exist. The app pulls from the registry using its system-assigned managed identity, exposes HTTP ingress on port 8080, and can scale to zero. `az containerapp show` should report a fully qualified domain name.

```bash
az containerapp revision list --resource-group $RG --name $APP \
  --query "[].{name:name, active:properties.active}" -o table
az containerapp update --resource-group $RG --name $APP \
  --image $ACR.azurecr.io/webapp:2.0.0 \
  --revision-suffix v2
az containerapp ingress traffic set --resource-group $RG --name $APP \
  --revision-weight <revision-name>=10 latest=true
```

**What just happened:** the new image created a second revision and ten percent of traffic now goes to it. Watch request error rates, then finish the rollout with `--revision-weight latest=100`. Tear down with `az group delete --name $RG --yes --no-wait`.

## Best practices

| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Pin images by digest in production | Mutable tags silently change behaviour | Reference `image@sha256:...` in deployed manifests |
| Replicate the registry to consumer regions | Cross-region pulls inflate cold start | Add ACR replicas per region |
| Use managed identity for `AcrPull` | Removes registry credentials entirely | Assign the identity and grant the role |
| Prefer multiple revision mode | Enables canary and instant rollback | Set `--revision-mode multiple` and shift weights |
| Set realistic replica bounds | Scale to zero suits bursty APIs, not warm caches | Tune `--min-replicas` per workload |
| Gate promotion on scan results | A dashboard nobody reads does not stop a bad image | Fail the pipeline on critical findings |
| Keep images small | Smaller layers start faster and have fewer vulnerabilities | Use multi-stage builds and minimal base images |

## Common pitfalls

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Image pull fails with `UNAUTHORIZED` | Registry credentials or identity lacks `AcrPull` | Grant the role on the registry to the app identity |
| Container starts then exits repeatedly | No long-running foreground process in the image | Ensure the entrypoint stays in the foreground |
| App never scales from zero | Scale rule has no event source or min replicas is zero and ingress is internal | Add a KEDA scaler or raise the minimum |
| Scale-out does not reduce latency | Replica count rises but the downstream dependency is saturated | Scale the database or add caching |
| Cold start takes tens of seconds | Large image plus cross-region pull | Shrink the image and replicate the registry |
| Revision receives no traffic after deploy | Traffic weight still pinned to the old revision | Rebalance weights to `latest` |
| Container writes fail at runtime | Root filesystem is read-only | Mount a writable volume or temporary path |

## Knowledge check

1. **Q:** What does a container share with its host? **A:** The host kernel. Isolation comes from namespaces and cgroups, not from hardware virtualisation.
2. **Q:** When does a container group make sense on ACI? **A:** When containers must share a lifecycle, network namespace and volumes and there is no need for autoscaling or rolling upgrades.
3. **Q:** What is the difference between a revision and a deployment in Container Apps? **A:** A revision is an immutable snapshot of the app plus its scaling and traffic rules; deployments create revisions, and multiple revision mode keeps older ones addressable.
4. **Q:** Which platform gives you the Kubernetes API and CRDs? **A:** Azure Kubernetes Service. Container Apps runs on Kubernetes internally but does not expose the control plane.
5. **Q:** Why pin base images by digest? **A:** A tag can be reassigned to different content, so a digest is the only guarantee that the build used the bytes you reviewed.

## Further reading

- [Azure Container Registry overview](https://learn.microsoft.com/azure/container-registry/container-registry-intro)
- [Azure Container Instances documentation](https://learn.microsoft.com/azure/container-instances/container-instances-overview)
- [Azure Container Apps overview](https://learn.microsoft.com/azure/container-apps/overview)
- [Set up scaling rules in Container Apps](https://learn.microsoft.com/azure/container-apps/scale-app)
- [Dapr integration in Container Apps](https://learn.microsoft.com/azure/container-apps/dapr-overview)

## Next steps

- [Next: Azure networking in depth](./04-azure-networking-in-depth.md)
