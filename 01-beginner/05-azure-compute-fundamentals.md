# Azure Compute Fundamentals

> Survey the family of Azure compute services, learn how they differ, and pick the right one for a workload instead of defaulting to virtual machines.

Azure offers many ways to run code, from a virtual machine you patch yourself to a function that runs for a few milliseconds and disappears. They differ in how much you manage, how fast they start, how they scale and how they are billed. This module maps the whole family so that later modules and the intermediate track can go deep on the ones you choose.

## Learning objectives
- Describe the main Azure compute services and the problem each one solves.
- Distinguish virtual machines from containers in terms of isolation, startup time and operating model.
- Choose between virtual machines, App Service, containers, Kubernetes and functions using a decision process.
- Compare consumption, reserved, savings plan and Spot pricing, and explain when each makes sense.
- Explain the trade-offs between serverless and always-on capacity.
- Recognise first steps for deploying each service with the Azure CLI.

## Prerequisites
- [Module 1: Cloud Computing Fundamentals](./01-cloud-computing-fundamentals.md), especially IaaS, PaaS, scaling and elasticity.
- [Module 2: Azure Global Infrastructure](./02-azure-global-infrastructure.md) for regions and availability zones.

## The compute service families
Compute services group into five families. Learn the family first, then the specific service.

- **Virtual machines.** Azure Virtual Machines are IaaS servers you configure, patch and run. Azure Virtual Machine Scale Sets (VMSS) are groups of identical virtual machines with autoscaling and load balancing, and Azure Virtual Desktop supplies virtual Windows desktops and apps to users.
- **Managed application platforms.** Azure App Service hosts web applications and APIs on Windows or Linux without exposing the operating system. It is the default choice for an ordinary web application.
- **Containers without Kubernetes.** Azure Container Instances (ACI) runs a single container quickly with no orchestration. Azure Container Apps runs containerized microservices with autoscaling, revisions and scale to zero.
- **Kubernetes.** Azure Kubernetes Service (AKS) runs a managed Kubernetes control plane and node pools for teams that need the Kubernetes API.
- **Serverless and job compute.** Azure Functions runs event-driven code without provisioning servers, and Azure Batch runs large parallel and high-performance jobs on pools of virtual machines.

```mermaid
flowchart TD
    C["Azure compute"] --> I["Infrastructure"]
    C --> P["Managed platforms"]
    C --> K["Containers and orchestration"]
    C --> S["Serverless and jobs"]
    I --> I1["Virtual Machines"]
    I --> I2["Virtual Machine Scale Sets"]
    I --> I3["Azure Virtual Desktop"]
    P --> P1["App Service"]
    K --> K1["Container Instances"]
    K --> K2["Container Apps"]
    K --> K3["AKS"]
    S --> S1["Functions"]
    S --> S2["Azure Batch"]
```

| Service | You manage | Scaling | Billing basis | Typical use |
| --- | --- | --- | --- | --- |
| Virtual Machines | Operating system and everything above | Manual or autoscale per instance | Per second while running | Lift and shift, custom software |
| VM Scale Sets | Same as virtual machines, in bulk | Automatic, identical instances | Per instance per second | Stateless web tiers, batch workers |
| App Service | Code and configuration only | Automatic, plan-based | Per plan instance per hour | Web apps, APIs, mobile back ends |
| Container Instances | Container image | Manual | Per second of CPU and memory | Short tasks, burst compute |
| Container Apps | Container image and scale rules | Automatic including scale to zero | Consumption of vCPU, memory and requests | Microservices, event-driven APIs |
| AKS | Images, node pools and cluster configuration | Cluster and pod autoscaling | Node virtual machines plus control plane tier | Complex container platforms |
| Functions | Function code only | Automatic including scale to zero | Executions and resources consumed | Event processing, glue code, timers |
| Azure Batch | Job and pool definition | Pool grows per task requirements | Virtual machines in the pool | Rendering, simulation, genomics |
| Virtual Desktop | Images, users and policies | Session hosts and host pools | Per user or per host | Remote desktops and legacy apps |

## Virtual machines compared with containers
A virtual machine includes its own operating system kernel and is isolated by a hypervisor. A container packages an application with its dependencies and shares the host operating system kernel, which makes it smaller and faster to start but means the isolation boundary is weaker and the host operating system matters.

```mermaid
flowchart LR
    subgraph vm["Virtual machines"]
        direction TB
        VMA["App A<br/>Libraries and OS"]
        VMB["App B<br/>Libraries and OS"]
        HV["Hypervisor"]
        HW1["Physical host"]
        VMA --> HV
        VMB --> HV
        HV --> HW1
    end
    subgraph ct["Containers"]
        direction TB
        CA["App A and libraries"]
        CB["App B and libraries"]
        CR["Container runtime"]
        OS["Shared host operating system"]
        HW2["Physical host"]
        CA --> CR
        CB --> CR
        CR --> OS
        OS --> HW2
    end
```

## Choosing a compute service
Start from how the workload runs and how much control you need, not from the service you know best.

```mermaid
flowchart TD
    START["A workload needs compute"] --> Q1{"Does it need an operating system you control?"}
    Q1 -->|yes| Q2{"Do you need many identical instances?"}
    Q2 -->|yes| VMSS["Virtual Machine Scale Sets"]
    Q2 -->|no| VM["Virtual Machines"]
    Q1 -->|no| Q3{"Is it a web application or API?"}
    Q3 -->|yes| APP["App Service"]
    Q3 -->|no| Q4{"Is it packaged as a container image?"}
    Q4 -->|yes| Q5{"Do you need the Kubernetes API?"}
    Q5 -->|yes| AKS["AKS"]
    Q5 -->|no| Q6{"Does it need to scale to zero?"}
    Q6 -->|yes| CA["Container Apps"]
    Q6 -->|no| ACI["Container Instances"]
    Q4 -->|no| Q7{"Is it event driven or short lived?"}
    Q7 -->|yes| FN["Functions"]
    Q7 -->|no| BATCH["Azure Batch for parallel jobs"]
    Q1 -->|needs a desktop| AVD["Azure Virtual Desktop"]
```

> [!TIP]
> Prefer the highest-level service that meets the requirement. Moving from virtual machines to App Service, Container Apps or Functions removes patching, reduces the attack surface and usually lowers cost for the same workload.

## Serverless compared with always-on
Always-on capacity is provisioned before demand arrives, so it responds instantly but bills even when idle. Serverless capacity is created on demand, so it costs nothing while idle but must start before it can serve, which introduces cold start latency.

| Aspect | Serverless, for example Functions consumption | Always-on, for example App Service plan |
| --- | --- | --- |
| Cost while idle | None | Full plan price |
| Startup latency | Cold start possible | None |
| Scaling | Automatic, including to zero | Automatic within the plan, minimum one instance |
| Predictability | Variable bill | Fixed hourly bill |
| Best fit | Spiky event workloads | Steady traffic and latency-sensitive APIs |

```mermaid
sequenceDiagram
    participant E as Event source
    participant F as Azure Functions
    participant W as Worker instance
    participant L as Application Insights
    E->>F: Queue message arrives
    F->>F: No warm instance available
    F->>W: Start a worker, cold start
    W->>W: Run the function
    W-->>F: Result returned
    F->>L: Emit execution telemetry
    Note over E,F: Idle periods bill nothing
```

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Stopped : az vm stop
    Stopped --> Deallocated : az vm deallocate
    Deallocated --> Running : az vm start
    Running --> Deallocated : az vm deallocate
    note right of Stopped : Still billed for compute
    note right of Deallocated : Not billed for compute, disks still billed
```

## Pricing models for compute
The list price you see in the portal is the pay-as-you-go rate. Four mechanisms reduce it, and each trades flexibility for a discount.

- **Pay-as-you-go.** Billed per second or per hour with no commitment and no upfront payment. Maximum flexibility, highest unit price.
- **Reserved instances.** A one-year or three-year commitment for specific virtual machine families in a region, giving substantial savings for steady workloads.
- **Azure savings plan for compute.** A commitment to a fixed hourly spend for one or three years, applied across eligible compute services, which is more flexible than a reservation but usually a smaller discount.
- **Spot pricing.** Spare capacity offered at a large discount which can be evicted when Azure needs the capacity back. Suitable for interruptible work such as rendering or test runs, never for a database.
- **Azure Hybrid Benefit.** Reuse Windows Server or SQL Server licences you already own to reduce the compute rate.

```mermaid
quadrantChart
    title Compute pricing models
    x-axis Low commitment --> High commitment
    y-axis Small discount --> Large discount
    quadrant-1 Steady production workloads
    quadrant-2 Long-term reserved capacity
    quadrant-3 Flexible experimentation
    quadrant-4 Interruptible batch work
    PayAsYouGo: [0.1, 0.05]
    Spot: [0.25, 0.85]
    SavingsPlan: [0.65, 0.6]
    ReservedInstance: [0.95, 0.75]
```

> [!WARNING]
> Spot virtual machines can be evicted with only 30 seconds of notice. Never run stateful or single-instance production workloads on Spot capacity, and design the workload to checkpoint and restart.

## Hands-on lab: create, inspect and resize a virtual machine
This lab creates a small Linux virtual machine, inspects it and removes it. Use the smallest general-purpose size available in your region to keep the cost close to a few cents per hour.

```bash
# Find sizes available in your chosen region
az vm list-sizes --location westeurope --output table | grep -i "Standard_B"

# Create a virtual machine with generated SSH keys
az vm create --resource-group rg-compute-demo --name vm-demo-01 \
  --image Ubuntu2404 --size Standard_B2s \
  --admin-username azureuser --generate-ssh-keys

# Inspect the instance, its size and its power state
az vm show --resource-group rg-compute-demo --name vm-demo-01 \
  --query "{name:name, size:hardwareProfile.vmSize, location:location}" -o table
az vm get-instance-view --resource-group rg-compute-demo --name vm-demo-01 \
  --query "instanceView.statuses[1].displayStatus" -o tsv

# Stop, deallocate and confirm billing stops
az vm deallocate --resource-group rg-compute-demo --name vm-demo-01
az vm start --resource-group rg-compute-demo --name vm-demo-01

# Create two identical instances in a scale set instead
az vmss create --resource-group rg-compute-demo --name vmss-demo \
  --image Ubuntu2404 --instance-count 2 --generate-ssh-keys
```

Expected outcome: the virtual machine reports `VM deallocated` after `az vm deallocate` and `VM running` after `az vm start`, and the scale set reports two instances. What just happened: Azure allocated a physical host, attached an operating system disk and a network interface with a private IP address, and the deallocate command released the host while keeping the disk, which is why a stopped-but-not-deallocated virtual machine still incurs compute charges.

Cleanup: `az group delete --name rg-compute-demo --yes`.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Choose the highest-level service that fits | Less patching, smaller attack surface, lower cost | Try App Service, Container Apps or Functions before virtual machines |
| Right-size before reserving | Reservations only help if the size stays stable | Watch actual utilisation for a few weeks, then commit |
| Use scale sets for stateless tiers | Manual instance management does not scale operationally | Put identical workers behind a load balancer with autoscale rules |
| Deallocate unused machines | Stopped is not free | Run `az vm deallocate` and enforce a shutdown schedule |
| Spread production instances across zones | Protects against a data centre failure | Deploy at least two instances in different availability zones |
| Tag every workload | Enables cost allocation and ownership | Require `owner`, `environment` and `costCenter` tags at creation |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Unexpected bill for a machine nobody uses | Machine stopped but not deallocated | Deallocate the instance and add a scheduled shutdown |
| Cold start causes slow first requests | Serverless plan with no warm instances | Use a premium or always-ready plan, or keep one instance warm |
| Workload evicted at the wrong moment | Spot capacity used for stateful work | Move to reserved or pay-as-you-go capacity |
| Application cannot scale past one instance | State stored on the instance disk | Move session state to a shared service such as a cache or database |
| Kubernetes cluster costs more than the workloads | Idle node pools and an expensive control plane tier | Enable cluster autoscaling, use Spot node pools for batch work |
| Reservation savings never materialise | Reserved size or region does not match what runs | Review reservations with cost analysis and exchange or refund them |

## Knowledge check
1. **Q:** Which Azure service hosts an ordinary web application without exposing an operating system? **A:** Azure App Service.
2. **Q:** What is the key difference between a virtual machine and a container? **A:** A virtual machine has its own kernel and is hypervisor-isolated, while a container shares the host kernel and packages only the application and its dependencies.
3. **Q:** Why is a stopped virtual machine still billed? **A:** Stopping from within the guest, or using `az vm stop`, keeps the host allocated; only `az vm deallocate` releases the compute capacity.
4. **Q:** When is Spot pricing appropriate? **A:** For interruptible workloads that can be evicted, such as batch rendering or test runs.
5. **Q:** What does scale to zero mean, and which services offer it? **A:** Capacity drops to no running instances when there is no demand, billing nothing; Azure Functions on a consumption plan and Azure Container Apps are examples.

## Further reading
- [Azure Virtual Machines overview](https://learn.microsoft.com/en-us/azure/virtual-machines/overview)
- [Azure Virtual Machine Scale Sets overview](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/overview)
- [Azure App Service overview](https://learn.microsoft.com/en-us/azure/app-service/overview)
- [Azure Container Apps overview](https://learn.microsoft.com/en-us/azure/container-apps/overview)
- [Azure Functions overview](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview)
- [Choose an Azure compute service](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree)
- [Azure pricing page](https://azure.microsoft.com/en-us/pricing/)

## Next steps
- [Next: Azure Storage Fundamentals](./06-azure-storage-fundamentals.md)
