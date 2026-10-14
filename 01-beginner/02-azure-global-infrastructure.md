# Azure Global Infrastructure

> Learn how Azure is physically organised around the world so that you can place workloads in the right location for latency, compliance, resilience and price.

Azure runs in data centres grouped into regions, and regions are grouped into geographies. Within a region, availability zones provide physical separation that keeps applications running when a single data centre loses power or cooling. Understanding this layout is the difference between a design that survives a real outage and one that merely looks fine on a diagram.

## Learning objectives
- Describe the hierarchy from geographies down to regions, availability zones and individual data centres.
- Explain region pairs and why Azure pairs some regions within a geography.
- Contrast availability sets, availability zones and multi-region deployments, and know when each is appropriate.
- Choose a region using latency, compliance, service availability and price as explicit criteria.
- Explain data residency and sovereignty obligations at a conceptual level.
- Identify sovereign clouds, edge zones and points of presence, and know how to check service availability per region.

## Prerequisites
- [Module 1: Cloud Computing Fundamentals](./01-cloud-computing-fundamentals.md), especially the ideas of availability, fault tolerance and regions.
- A web browser to explore the public Azure infrastructure map.

## The infrastructure hierarchy
Azure describes its footprint in four nested levels. Each level answers a different question: geographies answer compliance, regions answer latency and services, availability zones answer resilience, and data centres answer capacity.

- **Geography.** A discrete market, usually containing two or more regions, that preserves data residency and compliance boundaries for tax and law enforcement purposes. Examples include United States, Europe and Asia Pacific.
- **Region.** A set of data centres in a defined latency perimeter, for example East US, West Europe, Japan East or Australia East. When you deploy a resource you choose a region.
- **Availability zone.** A physically separate group of data centres within a region, each with independent power, cooling and networking. Zones are identified as zone 1, zone 2 and zone 3; zone numbers map to different physical locations in each subscription.
- **Data centre.** The building that holds servers, storage and network equipment. You never choose a data centre for a normal deployment.

```mermaid
flowchart TD
    GEO["Geography: Europe"] --> R1["Region: West Europe"]
    GEO --> R2["Region: North Europe"]
    R1 --> Z1["Availability zone 1"]
    R1 --> Z2["Availability zone 2"]
    R1 --> Z3["Availability zone 3"]
    Z1 --> DC1["Data centre A"]
    Z2 --> DC2["Data centre B"]
    Z3 --> DC3["Data centre C"]
```

## Regions, region pairs and geographies
Every Azure resource lives in a region. Most services are available in most regions, but not all services are available everywhere, and some services are global rather than regional, for example Microsoft Entra ID and Azure DNS.

Many regions are paired with another region in the same geography, for example East US with West US, and West Europe with North Europe. Pairing provides three practical benefits:

- **Sequential updates.** Platform updates roll out to one region of a pair at a time, reducing the chance that both regions are affected simultaneously.
- **Prioritised recovery.** If a large outage affects multiple regions, Microsoft restores one region in each pair first.
- **Geo-redundant storage replication.** Geo-redundant storage replicates to the paired region by default, as described in [Module 6](./06-azure-storage-fundamentals.md).

```mermaid
flowchart LR
    subgraph geo["Geography: United States"]
        subgraph primary["Region: East US"]
            PZ1["Zone 1"]
            PZ2["Zone 2"]
            PZ3["Zone 3"]
        end
        subgraph secondary["Region: West US"]
            SZ1["Zone 1"]
            SZ2["Zone 2"]
            SZ3["Zone 3"]
        end
    end
    PZ1 -.->|geo-replication| SZ1
    primary -.->|platform updates staged| secondary
```

## Availability sets, availability zones and multi-region
Resilience is a spectrum, and each option protects against a different failure. Choose the smallest option that satisfies your availability target, because each step up costs more.

| Approach | Scope | Protects against | Typical use |
| --- | --- | --- | --- |
| Availability set | One data centre | Hardware failure and planned host maintenance | Legacy single-region virtual machines |
| Availability zone | One region, separate data centres | Data centre power, cooling or network failure | Production workloads needing high availability |
| Multi-region active-passive | Two or more regions | Full regional outage | Critical line-of-business systems |
| Multi-region active-active | Two or more regions | Regional outage with continuous service | Global applications with strict availability targets |

An availability set distributes virtual machines across fault domains, which are groups of hardware sharing a power source and switch, and update domains, which are groups rebooted together during host maintenance. Fault domains and update domains operate inside a single data centre, so an availability set does not protect against a data centre failure. Availability zones do, because each zone is a separate physical location.

```mermaid
flowchart TD
    subgraph as["Availability set: one data centre"]
        FD1["Fault domain 1<br/>VM A"]
        FD2["Fault domain 2<br/>VM B"]
    end
    subgraph az["Availability zones: one region"]
        AZ1["Zone 1<br/>VM A"]
        AZ2["Zone 2<br/>VM B"]
        AZ3["Zone 3<br/>VM C"]
    end
    subgraph mr["Multi-region"]
        RG1["Region A<br/>Full stack"]
        RG2["Region B<br/>Full stack"]
    end
    as --> az
    az --> mr
```

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> ZoneFailover : One zone unreachable
    ZoneFailover --> Healthy : Traffic served by remaining zones
    Healthy --> RegionalFailover : Entire region unavailable
    RegionalFailover --> Healthy : Secondary region promoted
    RegionalFailover --> Degraded : Secondary region underprovisioned
```

## Choosing a region
Region selection is a design decision with four inputs. Write the answer down, because changing region later means recreating resources.

1. **Latency to users and dependencies.** Distance adds round-trip time. Put the workload near the people or systems that use it, and remember that chatty protocols suffer most.
2. **Compliance and data residency.** Laws, contracts or internal policy may require data to stay inside a country or geography.
3. **Service availability.** Confirm that every service and virtual machine size you need exists in the candidate region.
4. **Price.** Rates differ between regions because of local energy, real estate and tax costs. The same virtual machine can cost noticeably more in one region than another.

```mermaid
flowchart TD
    S["Choose a region"] --> C1{"Does policy require data to stay in a country?"}
    C1 -->|yes| L1["Shortlist regions in that country"]
    C1 -->|no| C2{"Is there a paired region available?"}
    C2 -->|yes| L2["Shortlist the paired region and its partner"]
    C2 -->|no| L3["Shortlist regions in the target geography"]
    L1 --> C3{"Are all required services and sizes available?"}
    L2 --> C3
    L3 --> C3
    C3 -->|no| C4["Pick another shortlisted region"]
    C4 --> C3
    C3 -->|yes| C5{"Is measured latency acceptable?"}
    C5 -->|no| C4
    C5 -->|yes| D["Confirm price with the pricing calculator"]
```

```mermaid
quadrantChart
    title Typical region trade-off profile
    x-axis Lower cost --> Higher cost
    y-axis Longer latency to users --> Shorter latency to users
    quadrant-1 Close and expensive
    quadrant-2 Far and expensive
    quadrant-3 Far and economical
    quadrant-4 Close and economical
    PrimaryRegion: [0.7, 0.9]
    PairedRegion: [0.35, 0.35]
    ComplianceRegion: [0.8, 0.45]
```

> [!TIP]
> Measure before you decide. Run a latency test from the networks that will use the application, and use `az account list-locations -o table` to see the regions and their display names available to your subscription.

## The region map in words
Azure publishes an interactive globe at the Microsoft datacentres site, but the shape of the footprint can be described without an image.

- **Americas.** The United States contains the largest concentration of regions, spanning the east and west coasts, the central states and the south. Canada has two paired regions, and Brazil and Chile, Mexico and Colombia have regions or announced regions serving South and Central America.
- **Europe.** Multiple regions run across Western and Northern Europe, plus national regions such as France Central, Germany West Central, Switzerland North, Norway East, Sweden Central, Italy North, Poland Central and Spain Central.
- **Middle East and Africa.** Regions include UAE North, Qatar Central, Israel Central, South Africa North and South Africa West.
- **Asia Pacific.** Regions span East Asia, Southeast Asia, Japan, Korea, India, Australia and New Zealand, with additional regions announced or in development.
- **Sovereign and specialised.** Azure Government regions serve United States government workloads, and Azure in China is operated by a local partner under Chinese law.

Sovereign and national clouds are isolated instances of Azure rather than ordinary regions. Azure Government and Azure operated by 21Vianet use separate portals, separate identities and separate endpoints, so a workload written for the commercial cloud usually needs configuration changes before it runs there.

## Edge zones, points of presence and the edge
Not every workload should live in a large region. Azure extends toward users in several ways.

- **Points of presence (PoPs).** Network locations distributed worldwide that keep traffic close to users for content delivery and private connectivity.
- **Azure Front Door and Content Delivery Network.** Globally distributed entry points that terminate user connections near the user and use Microsoft's backbone to reach your origin.
- **Azure ExpressRoute PoPs.** Peering locations where a private circuit from your network enters Microsoft's network.
- **Azure Edge Zones.** Smaller Azure extensions placed closer to population centres for very low latency workloads.

```mermaid
sequenceDiagram
    participant U as User
    participant POP as Nearest point of presence
    participant FD as Azure Front Door
    participant APP as App Service in region
    U->>POP: Open the application URL
    POP->>FD: Forward over Microsoft backbone
    FD->>APP: Route to the healthiest origin
    APP-->>FD: Response
    FD-->>U: Cached or live response
    Note over U,APP: Distance is hidden from the user
```

## Data residency and sovereignty
Data residency means the geographic location where data is stored at rest. Data sovereignty is the legal principle that data is subject to the laws of the country where it is collected or stored. In practice they interact: a European customer may require that content stays inside the European Union, and Microsoft supports this through its Data Protection Addendum and the EU Data Boundary commitment for core services.

Three practical rules for beginners:

- Verify that every service in your solution stores data in an allowed location. Some global services, such as identity, have their own residency model.
- Check where diagnostics and logs are sent, because telemetry is data too.
- Record the decision in your architecture documentation, including the region, the allowed data categories and the reviewer who approved it.

## Checking service availability by region
Two habits keep you out of trouble. First, read the products-by-region page for the service you intend to use, because it lists availability per region. Second, query the platform from the command line before you design around an assumption.

```bash
# List the regions available to your subscription
az account list-locations --query "[].{Name:name, Display:displayName}" -o table

# Check which regions support storage accounts
az provider show --namespace Microsoft.Storage \
  --query "resourceTypes[?resourceType=='storageAccounts'].locations[]" -o table

# Check whether a virtual machine size is offered in a region
az vm list-skus --location westeurope --size Standard_B1s --output table
```

Expected outcome: a table of regions, a list of supported locations for storage accounts, and a confirmation that the chosen virtual machine size exists in that region. If a command returns an empty list, the service or size is not available there.

## Hands-on lab: place a two-tier application
This lab is a paper exercise with command-line verification, so nothing is deployed and nothing costs money.

1. Pick a hypothetical user base, for example staff in Frankfurt and Amsterdam.
2. List three candidate regions and record the reason for each, such as proximity, compliance or price.
3. Run `az account list-locations -o table` and confirm which of your candidates appear.
4. Choose one region as primary and identify its paired region. Run `az provider show --namespace Microsoft.Storage --query "resourceTypes[?resourceType=='storageAccounts'].locations[]" -o table` and confirm at least one of the pair supports storage.
5. Decide the resilience tier: availability set, availability zones or multi-region. Justify the choice against your availability target.
6. Write down the data residency constraints and which of your two tiers holds personal data.
7. Note which cross-region dependencies exist, for example a database in the primary region read by an application in the secondary region.

Expected outcome: a one-page region decision record containing primary region, paired region, resilience tier and residency constraints. No cleanup is required because no resources were created.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Deploy user-facing tiers near users | Latency directly affects perceived performance | Choose the region closest to the majority of users and measure before deciding |
| Use availability zones for production | Protects against a whole data centre failing | Deploy two or more instances across zones and use zone-redundant services |
| Verify service availability first | Designing around a service that is absent wastes weeks | Check the products-by-region page and the provider API before committing |
| Prefer the paired region for recovery | Updates and recovery are prioritised within a pair | Target the paired region for backup and geo-replication |
| Record residency decisions | Auditors and security reviewers ask for evidence | Keep a region decision record and review it when regulations change |
| Keep cross-region traffic deliberate | Cross-region egress costs money and adds latency | Document each cross-region call and remove unnecessary ones |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Virtual machines survive a host failure but not a data centre outage | Availability set used instead of availability zones | Redeploy across zones and use zone-redundant storage |
| Users complain about sluggish screens | Workload deployed far from users | Redeploy in a nearer region or add a global entry point |
| Role assignment fails in the paired region | Resources were only deployed in the primary region | Deploy the full stack, including identity and network dependencies, in both regions |
| Storage replication lands in an unexpected country | Geo-redundant storage replicates to the paired region by default | Review the pair before enabling replication and choose the right redundancy option |
| Deployment fails with a quota error in a new region | Per-region quotas are separate | Request a quota increase or use a region with existing capacity |
| Service missing from the chosen region | Not all services are available everywhere | Check the products-by-region page and move the dependent tier |

## Knowledge check
1. **Q:** What is an availability zone? **A:** A physically separate group of data centres within a region, each with independent power, cooling and networking.
2. **Q:** What does a region pair provide? **A:** Staged platform updates, prioritised recovery for one region in the pair, and a default target for geo-redundant replication.
3. **Q:** Which resilience option protects against a data centre failure, an availability set or an availability zone? **A:** An availability zone, because zones are separate physical locations while an availability set sits inside one data centre.
4. **Q:** Name the four inputs to region selection. **A:** Latency, compliance and data residency, service availability, and price.
5. **Q:** What is the difference between data residency and data sovereignty? **A:** Residency is where data is stored at rest; sovereignty is which laws apply to that data.

## Further reading
- [Azure geographies](https://azure.microsoft.com/en-us/explore/global-infrastructure/geographies/)
- [Products available by region](https://azure.microsoft.com/en-us/explore/global-infrastructure/products-by-region/)
- [Azure availability zones overview](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview)
- [Azure regions and region pairs](https://learn.microsoft.com/en-us/azure/reliability/regions-overview)
- [Compare Azure regions and datacentres](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/az-region)

## Next steps
- [Next: Azure Resource Hierarchy and Governance](./03-azure-resource-hierarchy-and-governance.md)
