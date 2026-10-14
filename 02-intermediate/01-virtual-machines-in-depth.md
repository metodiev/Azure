# Virtual Machines in Depth

> Turn a virtual machine from "something that boots" into a deliberately sized, patched, monitored and available workload.

Azure Virtual Machines is the IaaS anchor of the platform: you own the guest OS, the patch cadence, the network identity and the failure-domain choices, and in exchange you get the widest workload support of any Azure compute service. The beginner track shows how to create a VM. This module covers the decisions that drive its cost, performance and availability for years afterwards.

## Learning objectives

- Decode any VM size name and map a workload profile to the right family, and choose between marketplace, custom and Azure Compute Gallery images.
- Select a managed disk SKU from latency, IOPS and cost trade-offs, and explain bursting.
- Distinguish availability sets, zones and Virtual Machine Scale Sets, including fault and update domains.
- Automate configuration with cloud-init, the Custom Script Extension and update orchestration, and remove public management exposure with Bastion and JIT access.
- Cut cost with Spot VMs, Azure Hybrid Benefit, reservations and correct deallocation habits.

## Prerequisites

- [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md)
- [Azure networking fundamentals](../01-beginner/07-azure-networking-fundamentals.md), plus a subscription and Azure CLI 2.60 or later.

## VM series families

A family groups sizes that share a hardware generation and a CPU-to-memory ratio. It is the first decision because it constrains the disk controller, the network bandwidth ceiling and accelerator support.

| Family group | Representative series | vCPU to memory ratio | Typical workload |
| --- | --- | --- | --- |
| General purpose | B, D, DS, Dds | Balanced, around 1:4 | Web servers, small databases, dev/test |
| Compute optimized | F, FX | Around 1:2, high clock | Batch, gaming servers, CI agents |
| Memory optimized | E, M, Mv3 | 1:8 up to 1:32 | In-memory analytics, large caches, SAP HANA |
| Storage optimized | L, Lsv3 | High local NVMe | Cassandra, MongoDB, big data stores |
| GPU | NC, ND, NV | Attached accelerators | Training, inference, visualisation |
| FPGA | NP | Programmable fabric | Low-latency inference, network acceleration |

Burstable **B** series accrues CPU credits while idle and spends them during spikes, which makes it the cheapest build server and the wrong choice for a steady-state production database.

```mermaid
flowchart TD
    A["Workload profile"] --> B{"CPU bound at steady state"}
    B -->|Yes| C["F or FX series"]
    B -->|No| D{"Memory bound"}
    D -->|Yes| E["E or M series"]
    D -->|No| F{"Local NVMe bound"}
    F -->|Yes| G["L series"]
    F -->|No| H{"Needs an accelerator"}
    H -->|GPU| I["NC, ND or NV series"]
    H -->|FPGA| J["NP series"]
    H -->|No accelerator| K["B, D or M general purpose"]
```

### Reading a VM size name

A size such as `Standard_D4as_v5` encodes the family, the vCPU count, the CPU vendor, storage capability and the hardware generation.

```mermaid
mindmap
  root((Standard_D4as_v5))
    n1["Standard: provider prefix"]
    n2["D: family"]
    n3["4: vCPU count"]
    n4["a: AMD CPU"]
    n5["s: premium storage"]
    n6["v5: hardware generation"]
```

The optional letters are operational, not cosmetic: the trailing `s` means Premium SSD and Ultra Disk can attach, `d` means a local temporary disk exists, and `m` means a higher memory ratio. If the `s` is absent, data disks are capped at Standard SSD performance.

## Images

An image is the template for the OS disk. The choice trades adoption speed against control of the baseline.

| Source | Control | Update effort | Best for |
| --- | --- | --- | --- |
| Marketplace image | Low, vendor-patched | None, but rebuild to pick up a new version | Most Linux and Windows workloads |
| Specialised managed image | Full, no generalisation | Rebuild and re-upload per OS patch | Legacy lift-and-shift |
| Azure Compute Gallery | High, versioned and replicable | Versioned image definitions with replica regions | Platform teams publishing golden images |

Azure Compute Gallery is the only construct designed for image lifecycle at scale: you create an *image definition* (OS, generation and publisher intent) and publish *image versions* with semantic versions. Versions replicate to multiple regions so scale-out in a secondary region does not wait on a cross-region pull, and they can be shared with other subscriptions or an entire Microsoft Entra ID tenant.

> [!TIP]
> Bake the monitoring agent, certificates and baseline configuration into the image. Reinstalling them at every scale-out is slower and drifts over time.

## Managed disks

Managed disks decouple storage from the VM lifecycle. Every managed disk is kept with three synchronous replicas, which is why platform durability is high even for the cheapest SKU.

```mermaid
flowchart TD
    S["Choose a data disk"] --> Q1{"Need sub-millisecond latency"}
    Q1 -->|Yes| U["Ultra Disk"]
    Q1 -->|No| Q2{"Tune IOPS independently of capacity"}
    Q2 -->|Yes| PV2["Premium SSD v2"]
    Q2 -->|No| Q3{"Production tier one workload"}
    Q3 -->|Yes| P["Premium SSD"]
    Q3 -->|No| SS["Standard SSD or Standard HDD"]
```

| SKU | Latency profile | Tune IOPS and throughput separately | Notes |
| --- | --- | --- | --- |
| Standard HDD | Highest | No | Cheapest, backup and archive workloads |
| Standard SSD | Moderate and consistent | No | Low-traffic web tiers |
| Premium SSD | Low and predictable | No, scales with size | Most production workloads |
| Premium SSD v2 | Low | Yes | No host caching, cannot be an OS disk |
| Ultra Disk | Lowest | Yes, very high ceilings | Highest cost, most demanding databases |

Standard and Premium SSD and Standard HDD support **bursting**: smaller disks exceed baseline IOPS for short bursts. Bursting hides boot storms and backup scans, but sustained demand above baseline is throttled, so it is not a capacity plan.

```mermaid
quadrantChart
    title Disk SKUs by relative cost and capability
    x-axis Low cost --> High cost
    y-axis Low IOPS --> High IOPS
    quadrant-1 Premium tier
    quadrant-2 Overspecified
    quadrant-3 Entry tier
    quadrant-4 Legacy tier
    Standard HDD: [0.05, 0.10]
    Standard SSD: [0.25, 0.30]
    Premium SSD: [0.55, 0.60]
    Premium SSD v2: [0.75, 0.85]
    Ultra Disk: [0.95, 0.95]
```

An **ephemeral OS disk** places the OS on the VM local SSD or host cache. Reads and writes are faster and the OS disk is not billed, but OS state is lost on deallocation, reimage or host failure. It suits stateless scale-set nodes and is a poor fit for a stateful VM you intend to stop and restart.

## Availability constructs

Three constructs solve three different problems, and confusing them is the most common source of avoidable downtime.

```mermaid
flowchart LR
    W["Workload"] --> A{"One VM or a fleet"}
    A -->|One VM| B{"Tolerate a zone outage"}
    B -->|No| C["Pin the VM to one Availability Zone"]
    B -->|Yes| D["Availability Set across fault and update domains"]
    A -->|Fleet| E{"Scale automatically"}
    E -->|Yes| F["Virtual Machine Scale Set spanning zones"]
    E -->|No| G["Identical VMs in separate zones"]
```

| Construct | Failure protected | Rolling update control | Notes |
| --- | --- | --- | --- |
| Availability set | Rack and host failure in one datacenter | Update domains | No protection against zone loss |
| Availability zone | Whole datacenter failure in a region | You orchestrate per zone | Verify the region has zones |
| Scale set | Instance failure plus demand change | Rolling upgrade policy | Fleet definition with placement policy |

Fault domains share a power and network boundary; update domains group VMs that the platform may reboot together. A five fault domain and five update domain availability set is a sound baseline. Zones are physically separate datacenters, and not every region has three.

### Scale sets, autoscale and placement

**Flexible** orchestration is the current scale-set recommendation: instances are ordinary VMs in the same construct, so you can mix sizes and change the model without rebuilding the set. **Instance mix** lets one set draw capacity from several sizes and from Spot plus on-demand, which raises the chance of success in constrained regions. A production autoscale rule set combines a metric rule, a schedule and a cooldown:

- Scale out by instance count when average CPU exceeds 70 percent for 10 minutes, and in by percentage when it is below 30 percent for 15 minutes.
- Raise the minimum instance count during business hours through a schedule.
- Always set a cooldown so scale-in does not oscillate with scale-out.

A **proximity placement group** asks the platform to place member VMs in the same datacenter to minimise latency, which suits tightly coupled compute clusters. It also restricts available sizes and can fail allocation when the datacenter is full, so do not attach unrelated workloads.

## Provisioning and configuration at scale

```mermaid
sequenceDiagram
    participant OP as Operator
    participant ARM as Azure Resource Manager
    participant FC as Fabric Controller
    participant VM as Guest operating system
    participant EXT as Extension agent
    OP->>ARM: az vm create with size zone image
    ARM->>FC: Request capacity in the target zone
    ARM->>VM: Write OS disk from image
    ARM->>EXT: Execute cloud-init then extensions
    EXT-->>OP: Provisioning state Succeeded
    Note over VM,EXT: Extensions run after every reimage
```

- **cloud-init** runs once on first boot of a Linux VM and is the right place for packages, users and configuration templating. It cannot repair later drift.
- **Custom Script Extension** runs a script on demand and after reimage, which is the pragmatic choice for post-deployment configuration.

A failed extension leaves the VM running with provisioning state *Failed*, so always check `provisioningState` and not only the VM power state.

## Access, patching, eviction and licensing

Azure Bastion provides RDP and SSH over TLS through the portal or a native client, with no public IP and no exposed management port. **Just-in-time VM access**, from Microsoft Defender for Cloud, closes ports by default and opens a time-bound NSG rule only after approval, and Microsoft Entra ID sign-in for VMs removes standing local administrator credentials from the path.

Azure Update Manager assesses and installs updates for Azure, on-premises and multi-cloud machines. Define a maintenance configuration, assign it to machines or a resource group, and let Update Manager or the guest OS orchestrate reboots. It changes the patch orchestration mode, so communicate the new reboot window before assigning it rather than after the first surprise restart.

A **Spot VM** uses spare capacity at a large discount in exchange for platform eviction. Eviction policy *Deallocate* stops the VM and keeps disks and configuration; *Delete* removes the VM and its disks, which suits scale-set members rebuilt from an image.

```mermaid
stateDiagram-v2
    [*] --> Provisioning
    Provisioning --> Running : Capacity available
    Running --> Deallocated : az vm deallocate
    Running --> Evicted : Platform reclaims capacity
    Evicted --> Deallocated : Eviction policy Deallocate
    Evicted --> Deleted : Eviction policy Delete
    Running --> [*] : az vm delete
```

Spot suits batch rendering, CI runners and stateless web nodes, and never suits a single-instance database. Design for eviction: checkpoint long-running work, drain instances, and never keep the only copy of data on Spot capacity.

**Azure Hybrid Benefit** applies existing Windows Server or SQL Server licences with Software Assurance to Azure and removes the licence portion of the compute price; eligible Red Hat and SUSE subscriptions work similarly on Linux. It is a per-machine billing attribute that must be tracked for compliance. Other levers are reservations and savings plans for steady state, and the **Stop (Deallocate)** state, since only deallocation releases the compute charge. **Boot diagnostics** capture serial output and a boot screenshot, and **serial console** gives interactive access when the network is broken; enable both and keep the diagnostics storage in the same region.

## Hands-on lab: A zone-redundant autoscaling web tier with no public SSH

```bash
export RG=rg-vm-in-depth
az group create --name $RG --location swedencentral
az network vnet create --resource-group $RG --name vnet-lab \
  --address-prefixes 10.10.0.0/16 \
  --subnet-name snet-web --subnet-prefixes 10.10.1.0/24
```

**What just happened:** the resource group and a VNet with one web subnet exist; everything else lands inside `10.10.0.0/16`.

```bash
az vmss create --resource-group $RG --name vmss-web \
  --image Ubuntu2204 --vm-sku Standard_D2as_v5 \
  --instance-count 2 --zones 1 2 3 --orchestration-mode flexible \
  --vnet-name vnet-lab --subnet snet-web --public-ip-per-instance false \
  --admin-username azureuser --generate-ssh-keys --custom-data cloud-init-web.yaml
az vmss list-instances --resource-group $RG --name vmss-web \
  --query "[].{name:name, zone:zones[0], state:provisioningState}" -o table
az vmss list-instances --resource-group $RG --name vmss-web \
  --query "[].{name:name, zone:zones[0], state:provisioningState}" -o table
```

**What just happened:** a flexible scale set requested two instances across three zones with no public IPs, and cloud-init received `cloud-init-web.yaml` for first boot. Expect state `Succeeded` and instances in different zones.

```bash
az monitor autoscale create --resource-group $RG --resource vmss-web \
  --resource-type Microsoft.Compute/virtualMachineScaleSets \
  --name autoscale-web --min-count 2 --max-count 10 --count 2
az monitor autoscale rule create --resource-group $RG --autoscale-name autoscale-web \
  --condition "Percentage CPU > 70 avg 10m" --scale out 1
az network bastion create --resource-group $RG --name bastion-lab \
  --vnet-name vnet-lab --public-ip-address pip-bastion --sku Standard
```

**What just happened:** the fleet now adds one instance when average CPU stays above 70 percent for 10 minutes, and Bastion provides management access without opening port 22 to the internet. Verify with `az monitor autoscale show`, then tear down with `az group delete --name $RG --yes --no-wait`.

## Best practices

| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Right-size after telemetry, not before | Wrong size is the largest avoidable IaaS cost | Run VM insights for two weeks, then resize |
| Never rely on a single VM in production | Single-instance downtime is service-visible | Use zones or a scale set with two or more instances |
| Keep management ports closed | Public RDP and SSH are continuously scanned | Bastion plus JIT and no public IPs on VMs |
| Patch inside a maintenance window and snapshot before risky change | Uncontrolled reboots break availability, and snapshots are cheap insurance | Assign Update Manager maintenance configurations, then run `az snapshot create` |

## Common pitfalls

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| VM is stopped but compute charges continue | Stopped inside the guest OS instead of deallocated | Deallocate from the platform side |
| Spot VM cannot restart after eviction | Eviction policy Delete, or no capacity | Use Deallocate and retry, or move to on-demand |
| Scale-out fails in a secondary region | Gallery image not replicated there | Add an image version replica for the region |
| Autoscale oscillates every few minutes | Thresholds too close, no cooldown | Widen thresholds and set a cooldown |
| Low disk throughput on a large VM | Disk SKU bottleneck, not VM size | Move to Premium SSD v2 or Ultra Disk |
| Extension succeeded but config is missing | Extension ran before a dependency was ready | Declare dependencies and re-run |
| Proximity placement group fails to allocate | PPG restricts placement in a full datacenter | Remove unrelated VMs or drop the PPG |

## Knowledge check

1. **Q:** What does the `s` in `Standard_E4s_v5` change about disk options? **A:** It marks the size as premium-storage capable, so Premium SSD, Premium SSD v2 and Ultra Disk can attach.
2. **Q:** When is an ephemeral OS disk inappropriate? **A:** Whenever OS state must survive deallocation, reimage or host failure, such as a stateful VM you stop and start.
3. **Q:** Two VMs in an availability set went down together. Why? **A:** The set spans fault and update domains inside one datacenter, so a zone outage affects all of them; only zones protect against that.
4. **Q:** What does instance mix solve? **A:** It lets one scale set fulfil capacity from several sizes and Spot plus on-demand allocations, improving scale-out success.
5. **Q:** Which state releases compute billing? **A:** Deallocate. A stop from inside the guest OS keeps the compute allocation and the charge.

## Further reading

- [Virtual machine sizes overview](https://learn.microsoft.com/azure/virtual-machines/sizes/overview)
- [Azure managed disk types](https://learn.microsoft.com/azure/virtual-machines/disks-types)
- [Azure Compute Gallery overview](https://learn.microsoft.com/azure/virtual-machines/shared-image-galleries)
- [Azure Bastion documentation](https://learn.microsoft.com/azure/bastion/bastion-overview)
- [Azure Update Manager overview](https://learn.microsoft.com/azure/update-manager/overview)
- [Spot Virtual Machines](https://learn.microsoft.com/azure/virtual-machines/spot-vms)

## Next steps

- [Next: App Service and web hosting](./02-app-service-and-web-hosting.md)
