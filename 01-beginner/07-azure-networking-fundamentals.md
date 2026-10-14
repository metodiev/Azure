# Azure Networking Fundamentals

> Build a mental model of Azure networking one layer at a time, from address spaces and subnets to security rules and global load balancing.

Networking is the topic beginners find hardest, because it is invisible, layered and unforgiving of small mistakes. This module starts with the smallest useful building block, the virtual network, and adds one layer at a time: addressing, subnets, security rules, routing, name resolution, peering and load balancing. By the end you will be able to read a network diagram and explain what every box and arrow does.

## Learning objectives
- Explain why networking is difficult and how to reason about it in layers.
- Create a virtual network with subnets and a non-overlapping address plan using private ranges.
- Distinguish public and private IP addresses and the Standard public IP SKU.
- Control traffic with network security groups and application security groups.
- Describe system routes, user-defined routes and where Azure DNS is used.
- Choose between Azure Load Balancer, Application Gateway, Front Door and Traffic Manager.

## Prerequisites
- [Module 2: Azure Global Infrastructure](./02-azure-global-infrastructure.md) for regions and zones.
- [Module 5: Azure Compute Fundamentals](./05-azure-compute-fundamentals.md) for the resources that sit in subnets.
- [Module 6: Azure Storage Fundamentals](./06-azure-storage-fundamentals.md) for private endpoints to platform services.

## Why networking feels hard
Four properties make networking difficult at first.

- **It is layered.** Addresses, routes, security rules and name resolution all influence whether a connection succeeds, so a failure can come from any layer.
- **It is mostly invisible.** There is no user interface showing a dropped packet, so you work from symptoms such as a timeout.
- **Small mistakes break everything.** An overlapping address range or a rule at the wrong priority silently blocks traffic.
- **Defaults are not always what beginners expect.** A new subnetwork is open inside the virtual network and closed from the internet unless a public IP and a rule allow otherwise.

The remedy is to reason in one direction: does the address exist, is there a route, does a security rule allow it, and does the name resolve?

## Virtual networks, subnets and address space
An Azure virtual network (VNet) is a logically isolated network in one region and one subscription. It owns an address space expressed in CIDR notation, for example `10.10.0.0/16`, and it is divided into subnets such as `10.10.1.0/24` and `10.10.2.0/24`. Resources in the same VNet can communicate by default; resources in different VNets cannot until you connect them.

Use private ranges from RFC 1918 to avoid clashing with the internet: `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`. Plan the address space with room to grow, because overlapping ranges are the single most common blocker for peering and hybrid connectivity.

Azure reserves five addresses in every subnet: the network address, three addresses used for the default gateway and internal DNS, and the broadcast address. A `/24` subnet therefore offers 251 usable addresses, and the smallest supported subnet is `/29`. Certain subnets are reserved for specific services, such as `GatewaySubnet` for VPN and ExpressRoute gateways and `AzureBastionSubnet` for Azure Bastion.

```mermaid
graph TD
    subgraph vnet["VNet vnet-app 10.10.0.0/16"]
        subgraph web["Subnet snet-web 10.10.1.0/24"]
            APP["App Service integration or VM"]
        end
        subgraph appsub["Subnet snet-app 10.10.2.0/24"]
            API["API virtual machines"]
        end
        subgraph data["Subnet snet-data 10.10.3.0/24"]
            DB["Database private endpoint"]
        end
        subgraph bastion["Subnet AzureBastionSubnet 10.10.255.0/26"]
            BAST["Azure Bastion"]
        end
    end
    WEB["Internet clients"] --> BAST
    BAST --> API
    APP --> API
    API --> DB
```

## Public and private IP addresses
Every network interface has a private IP address from its subnet. A public IP address is a separate resource that can be associated with a network interface, a load balancer or a gateway.

- **Private IP addresses** can be dynamic or static, and are used for communication inside Azure, with peered networks and over VPN or ExpressRoute.
- **Public IP addresses** are reached from the internet. Standard SKU public IPs are static, closed to inbound traffic until a network security group or service rule allows it, and can be zone-redundant or zonal. The older Basic SKU has been retired for new deployments, so use Standard.
- **Service endpoints and private endpoints** give services such as storage an identity inside your network. Service endpoints keep traffic on the Microsoft backbone for a service's public endpoint, while private endpoints assign a private IP address inside your subnet through Azure Private Link and are the stronger option for most workloads.

```mermaid
flowchart LR
    NET["Internet"] --> PIP["Standard public IP address"]
    PIP --> NSG["Network security group rules"]
    NSG --> NIC["Network interface with private IP 10.10.2.4"]
    NIC --> VM["Virtual machine"]
    PE["Private endpoint 10.10.3.5"] --> SA["Storage account"]
```

## Network security groups and application security groups
A network security group (NSG) contains security rules that allow or deny traffic. Each rule specifies priority, source, source port, destination, destination port and protocol. Lower priority numbers are evaluated first, and evaluation stops at the first match. NSGs are stateful, so return traffic for an allowed connection is permitted automatically, and they can be associated with a subnet, a network interface or both.

Every NSG starts with default rules, including allow rules for traffic inside the virtual network and from the Azure load balancer health probe, followed by a deny-all inbound rule at priority 65500. Effective rules are the combination of subnet and network interface NSGs.

An application security group (ASG) groups network interfaces logically, for example all web servers, so rules can reference the group instead of individual IP addresses. This keeps rules readable as the environment changes.

```mermaid
mindmap
  root((NSG rule anatomy))
    Priority
      Lower number wins
    Source
      Address, service tag or ASG
    Destination
      Address, service tag or ASG
    Ports
      Ranges allowed
    Protocol
      TCP, UDP, ICMP or any
    Action
      Allow or deny
```

## Route tables and system routes
Azure creates system routes automatically so that traffic flows between subnets, to the internet and to connected networks. You add a user-defined route when you need to override that behaviour, for example to force internet traffic through a firewall appliance.

- **System routes** cover the virtual network, internet, and any peered or gateway-learned prefixes.
- **User-defined routes** specify an address prefix and a next hop type such as virtual appliance, virtual network gateway, virtual network, internet or none. `None` is how you deliberately drop traffic.
- **Longest prefix match wins.** When several routes match, Azure chooses the most specific prefix, and a user-defined route with the same prefix takes precedence over a system route.

## Name resolution with Azure DNS
Computers prefer names to addresses, so every network needs name resolution.

- **Azure-provided DNS** resolves Azure internal names and public names for virtual machines at the address `168.63.129.16`, with no configuration.
- **Azure DNS public zones** host your internet-facing domains on Microsoft name servers so that you can create records such as `www.contoso.com`.
- **Azure Private DNS zones** resolve names inside virtual networks, with optional automatic registration of virtual machine records. Private zones are the usual way to give a database a name such as `db.internal.contoso.com`.
- **DNS private resolver** forwards queries between on-premises and Azure when you need conditional forwarding across a hybrid connection.

## Virtual network peering
Peering connects two virtual networks so that resources communicate over the Microsoft backbone with private addresses. Peering is created in both directions, and it is non-transitive by default: if A is peered with B and B with C, A cannot reach C unless you peer A with C as well or route through a hub. Address spaces must not overlap, and peering works within a region or globally across regions.

A hub-and-spoke layout is the common pattern: a hub holds shared services such as a firewall, VPN gateway and DNS, and each spoke holds a workload. The hub is where connectivity and inspection happen, which keeps costs and rules manageable.

```mermaid
stateDiagram-v2
    [*] --> Initiated
    Initiated --> Connected : Both directions of peering created
    Connected --> Disconnected : One side deleted
    Disconnected --> Connected : Peering recreated
    Connected --> [*] : Peering removed from both sides
```

```mermaid
flowchart TD
    subgraph hub["Hub VNet 10.0.0.0/16"]
        FW["Azure Firewall"]
        GW["VPN gateway"]
        DNS["Private DNS zone"]
    end
    subgraph spoke1["Spoke VNet 10.1.0.0/16"]
        W1["Production workload"]
    end
    subgraph spoke2["Spoke VNet 10.2.0.0/16"]
        W2["Test workload"]
    end
    hub --- spoke1
    hub --- spoke2
    ONPREM["On-premises network"] --- GW
```

## The load balancing family
Azure offers four load balancing services, and they solve different problems. Load Balancer and Application Gateway are regional; Front Door and Traffic Manager are global.

| Service | Layer | Scope | Protocols | Standout capability |
| --- | --- | --- | --- | --- |
| Azure Load Balancer | Layer 4 | Regional | TCP and UDP | Extremely low latency, internal or public front end |
| Application Gateway | Layer 7 | Regional | HTTP and HTTPS | URL path routing, TLS termination, web application firewall |
| Azure Front Door | Layer 7 | Global | HTTP and HTTPS | Global anycast entry, caching, failover across regions |
| Traffic Manager | DNS | Global | Any TCP or UDP port | DNS-based routing by priority, weight, performance or geography |

```mermaid
flowchart TD
    START["I need to distribute traffic"] --> Q1{"Is the traffic HTTP or HTTPS?"}
    Q1 -->|no| Q2{"Do I need global failover?"}
    Q2 -->|yes| TM["Traffic Manager"]
    Q2 -->|no| LB["Azure Load Balancer"]
    Q1 -->|yes| Q3{"Must entry points be global?"}
    Q3 -->|yes| FD["Azure Front Door"]
    Q3 -->|no| Q4{"Do I need a web application firewall or path routing?"}
    Q4 -->|yes| AG["Application Gateway"]
    Q4 -->|no| LB
```

```mermaid
sequenceDiagram
    participant U as User
    participant FD as Azure Front Door
    participant AG as Application Gateway
    participant A as App Service in region A
    participant B as App Service in region B
    U->>FD: HTTPS request to the application hostname
    FD->>FD: Choose the closest healthy region
    FD->>AG: Forward to the regional entry point
    AG->>A: Route by path and health
    A-->>AG: Response
    AG-->>FD: Response
    FD-->>U: Response
    Note over FD,B: If region A fails, Front Door retries region B
```

## Hands-on lab: build a two-tier network with the CLI
This lab creates a virtual network with two subnets, an NSG that allows only HTTP and SSH, and a peering between two virtual networks. It creates no billable compute.

```bash
# Create the two virtual networks with non-overlapping address spaces
az network vnet create --resource-group rg-net-demo --name vnet-app \
  --address-prefixes 10.10.0.0/16 --subnet-name snet-web --subnet-prefixes 10.10.1.0/24
az network vnet subnet create --resource-group rg-net-demo --vnet-name vnet-app \
  --name snet-data --address-prefixes 10.10.3.0/24
az network vnet create --resource-group rg-net-demo --name vnet-shared \
  --address-prefixes 10.20.0.0/16 --subnet-name snet-tools --subnet-prefixes 10.20.1.0/24

# Create an NSG and add two rules, then attach it to the web subnet
az network nsg create --resource-group rg-net-demo --name nsg-web
az network nsg rule create --resource-group rg-net-demo --nsg-name nsg-web \
  --name allow-http --priority 100 --direction Inbound --access Allow \
  --protocol Tcp --destination-port-ranges 80 443 --source-address-prefixes Internet
az network nsg rule create --resource-group rg-net-demo --nsg-name nsg-web \
  --name allow-ssh --priority 110 --direction Inbound --access Allow \
  --protocol Tcp --destination-port-ranges 22 --source-address-prefixes 10.20.0.0/16
az network vnet subnet update --resource-group rg-net-demo --vnet-name vnet-app \
  --name snet-web --network-security-group nsg-web

# Peer the networks in both directions
az network vnet peering create --resource-group rg-net-demo --name app-to-shared \
  --vnet-name vnet-app --remote-vnet vnet-shared --allow-vnet-access
az network vnet peering create --resource-group rg-net-demo --name shared-to-app \
  --vnet-name vnet-shared --remote-vnet vnet-app --allow-vnet-access

# Inspect the effective rules and the peering state
az network nsg rule list --resource-group rg-net-demo --nsg-name nsg-web -o table
az network vnet peering list --resource-group rg-net-demo --vnet-name vnet-app -o table
```

Expected outcome: both peerings report `Connected`, and the NSG shows your rules above the default deny rule. What just happened: the subnets became isolated address ranges inside their VNets, the NSG began filtering traffic at the subnet boundary with first-match-wins evaluation, and the bidirectional peering created matching routes so the two address spaces can reach each other privately.

Cleanup: `az group delete --name rg-net-demo --yes`.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Plan address space before deploying | Overlapping ranges block peering and hybrid links | Allocate from RFC 1918 ranges in a documented IP plan |
| Use NSGs with service tags and ASGs | Rules stay readable and maintainable | Group servers with ASGs and reference tags such as Internet or VirtualNetwork |
| Put shared services in a hub | Centralises inspection, DNS and connectivity | Peer spokes to the hub and keep gateway transit explicit |
| Deny by default and document exceptions | Least privilege applies to networks too | Start from deny and add narrow allow rules with a comment field |
| Prefer private endpoints for platform services | Removes public exposure from storage and databases | Create private endpoints and disable public network access |
| Monitor with flow logs | Without telemetry you cannot diagnose or audit traffic | Enable virtual network flow logs with traffic analytics |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Connection times out from the internet | No public IP, or a Standard public IP with no allowing rule | Check the public IP association and add a narrow inbound rule |
| Resources in two VNets cannot reach each other | Peering missing or established in one direction only | Create peering in both directions and confirm both show `Connected` |
| Peering creation fails | Overlapping address spaces | Re-plan the address space and redeploy the overlapping VNet |
| New virtual machine unreachable after a rule change | Rule priority puts a deny above the allow | Review effective rules and adjust priorities |
| DNS names resolve on-premises but not in Azure | Private DNS zone not linked to the VNet | Link the zone to every VNet that must resolve the name |

## Knowledge check
1. **Q:** Which IP ranges should you prefer inside a virtual network? **A:** The RFC 1918 private ranges `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`.
2. **Q:** How many addresses in a `/24` subnet are usable? **A:** 251, because Azure reserves five addresses per subnet.
3. **Q:** Which security rule is evaluated when several rules match? **A:** The one with the lowest priority number, because evaluation stops at the first match.
4. **Q:** Why is virtual network peering described as non-transitive? **A:** Because peered networks do not forward traffic between each other automatically; each pair must be peered or routed through a hub.
5. **Q:** Which load balancing service would you choose for URL path routing with a web application firewall? **A:** Application Gateway.

## Further reading
- [Azure virtual network overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [Network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Virtual network peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [Azure DNS overview](https://learn.microsoft.com/en-us/azure/dns/dns-overview)
- [Load balancing options in Azure](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/load-balancing-overview)

## Next steps
- [Next: Azure Identity and Security Fundamentals](./08-azure-identity-and-security-fundamentals.md)
