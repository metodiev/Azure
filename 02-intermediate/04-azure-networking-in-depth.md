# Azure Networking in Depth

> Connect virtual networks, control every packet path, and pick the right load balancer for the layer you actually need.

Networking is where most Azure designs succeed or fail quietly. Address planning, peering topology, private access to platform services and the choice of load balancer determine what is possible later. This module covers the constructs an administrator configures repeatedly: peering and routing, private connectivity, DNS, edge load balancing and the diagnostic tools that explain why a connection failed.

## Learning objectives

- Design VNet peering topologies and explain gateway transit, transitivity limits and hub-and-spoke routing.
- Force traffic through a network virtual appliance with user-defined routes, and know when that is necessary.
- Choose between service endpoints, private endpoints and Azure Private Link using a comparison table.
- Plan name resolution across public zones, private zones, auto-registration and DNS Private Resolver.
- Select from the load balancing family by layer, scope and feature set, and route with Traffic Manager methods.
- Diagnose connectivity with Network Watcher tools and NSG flow logs.

## Prerequisites

- [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md)
- [Azure networking fundamentals](../01-beginner/07-azure-networking-fundamentals.md)
- [Virtual machines in depth](./01-virtual-machines-in-depth.md)
- A subscription and Azure CLI 2.60 or later.

## Peering

Peering joins two VNets over the Microsoft backbone, with no gateway and no public internet hop. Peering is **non-transitive**: if A peers with B and B peers with C, A cannot reach C unless you also peer A with C or route through a network virtual appliance in B.

```mermaid
flowchart TD
    subgraph HUB["Hub VNet 10.0.0.0/16"]
        FW["Azure Firewall subnet 10.0.1.0/24"]
        GW["VPN or ExpressRoute gateway"]
        DS["DNS Private Resolver"]
    end
    subgraph SPOKE1["Spoke VNet 10.1.0.0/16"]
        APP1["App subnet 10.1.1.0/24"]
    end
    subgraph SPOKE2["Spoke VNet 10.2.0.0/16"]
        APP2["App subnet 10.2.1.0/24"]
    end
    APP1 <-->|"VNet peering regional"| FW
    APP2 <-->|"VNet peering global"| FW
    GW -->|"gateway transit enabled"| APP1
    APP1 -.->|"no transitive route by default"| APP2
    FW -->|"user-defined route"| APP2
```

| Property | Regional peering | Global peering |
| --- | --- | --- |
| Regions | Same region | Different regions |
| Latency | Lower | Depends on backbone distance |
| Cost | Lower | Higher egress charge |
| Gateway transit | Supported | Supported, with caveats on both sides |

Design rules that avoid rebuilds later: never overlap address space, size the VNet before deployment because addresses cannot be changed freely afterwards, enable gateway transit on the hub and use the remote gateway on spokes rather than deploying a gateway per spoke, and treat the hub as the only place where shared services live.

## User-defined routes and network virtual appliances

Azure creates system routes for the VNet, peering and the internet. A **user-defined route** (UDR) overrides them for a subnet, which is how traffic is forced through a firewall or an appliance.

```mermaid
flowchart LR
    WK["Workload subnet 10.1.1.0/24"] --> RT{"Route table on the subnet"}
    RT -->|"0.0.0.0/0 to VirtualAppliance"| NVA["Firewall or NVA 10.0.1.4"]
    RT -->|"10.2.0.0/16 to VirtualAppliance"| NVA
    NVA --> INSPECT{"Policy allows the flow"}
    INSPECT -->|Yes| DEST["Destination VNet or internet"]
    INSPECT -->|No| DROP["Packet dropped and logged"]
```

Two details cause most incidents. First, `0.0.0.0/0` to a virtual appliance breaks the appliance's own management traffic unless you also define a route back to the source and allow the appliance subnet to reach the gateway. Second, peering must have **Allow forwarded traffic** enabled for traffic transiting through the peered VNet to be accepted.

## Service endpoints versus private endpoints

Both constructs expose a PaaS service on your network, but they are not comparable in strength.

```mermaid
flowchart TD
    P["Access platform service privately"] --> Q1{"Need an inbound private IP in the VNet"}
    Q1 -->|Yes| PE["Private endpoint and Private Link"]
    Q1 -->|No| Q2{"Only need to restrict the service firewall"}
    Q2 -->|Yes| SE["Service endpoint on the subnet"]
    Q2 -->|No| FW["Service firewall rules with public access"]
    PE --> DNS["Private DNS zone A record"]
    PE --> EXFIL{"Prevent data exfiltration to other tenants"}
    EXFIL -->|Yes| APPR["Private endpoint approval workflow"]
```

| Aspect | Service endpoint | Private endpoint |
| --- | --- | --- |
| Address | Service keeps its public IP, subnet is granted access | Private IP from your subnet |
| DNS | No change | Requires a private DNS zone record |
| Traffic path | Microsoft backbone, service public endpoint | Entirely inside your VNet |
| On-premises access | Limited | Works over VPN and ExpressRoute |
| Exfiltration control | None | Approval and policy can block it |
| Cost | Free | Per-hour and per-gigabyte charge |

> [!WARNING]
> A private endpoint without a linked private DNS zone usually fails silently: clients resolve the public address, connect to the public endpoint, and appear to work until public access is disabled.

## DNS

Azure DNS hosts **public zones** that answer from Azure name servers and **private zones** that answer only inside linked VNets. Private zones can enable **auto-registration**, which creates and removes A records for VM NICs automatically — convenient for VM-to-VM traffic, not applicable to private endpoints.

```mermaid
sequenceDiagram
    participant C as Client in VNet
    participant R as DNS forwarding ruleset
    participant PR as DNS Private Resolver
    participant Z as Private DNS zone
    participant P as Private endpoint
    C->>R: Resolve storage account FQDN
    R->>PR: Forward conditional query
    PR->>Z: Look up zone privatelink.blob.core.windows.net
    Z-->>PR: Return 10.1.4.7
    PR-->>C: Resolve to private address
    C->>P: Connect on port 443
    Note over C,P: Traffic never leaves the VNet
```

DNS Private Resolver closes the last hybrid gap: an inbound endpoint lets on-premises clients resolve Azure private zones, and an outbound endpoint with forwarding rulesets lets Azure workloads resolve on-premises names. Without it, hybrid split-horizon resolution requires conditional forwarders on every on-premises DNS server.

## The load balancing family

```mermaid
flowchart TD
    A["Traffic to distribute"] --> B{"Layer 4 or layer 7"}
    B -->|Layer 4| C{"Single region"}
    C -->|Yes| D["Azure Load Balancer"]
    C -->|No| E["Traffic Manager for DNS based distribution"]
    B -->|Layer 7| F{"Serving globally or regionally"}
    F -->|Regionally| G{"Need WAF and URL routing"}
    G -->|Yes| H["Application Gateway v2 with WAF"]
    F -->|Globally| I["Azure Front Door with caching and WAF"]
    D --> J{"Zone redundant"}
    J -->|Yes| K["Standard SKU"]
```

| Service | Layer | Scope | Routing capability | Security features |
| --- | --- | --- | --- | --- |
| Load Balancer | Layer 4 | Regional | 5-tuple hashing, HA ports | DDoS protection at the platform edge |
| Application Gateway v2 | Layer 7 | Regional | URL path, host, header based | WAF with OWASP rules, autoscaling |
| Front Door | Layer 7 | Global | Path based, latency and priority | WAF, bot protection, caching, TLS offload |
| Traffic Manager | DNS | Global | Priority, weighted, performance, geographic, multivalue, subnet | None; it only answers DNS queries |

Traffic Manager answers a DNS query and then steps out of the path, so it cannot fail over a broken path between client and endpoint. Front Door terminates the connection and can reroute, which is why it is the default choice for globally distributed HTTP workloads.

```mermaid
quadrantChart
    title Load balancing options by scope and protocol awareness
    x-axis Regional --> Global
    y-axis Layer 4 --> Layer 7 aware
    quadrant-1 Global application delivery
    quadrant-2 Regional application delivery
    quadrant-3 Transport layer
    quadrant-4 DNS steering
    Load Balancer: [0.05, 0.05]
    Application Gateway v2: [0.15, 0.90]
    Front Door: [0.92, 0.95]
    Traffic Manager: [0.85, 0.20]
```

## Firewall, NAT and egress

Azure Firewall is a managed, stateful, zone-redundant firewall with FQDN filtering, threat intelligence and network or application rule collections. It is deployed in its own subnet named `AzureFirewallSubnet` and typically paired with a UDR that sends all egress traffic to it. The **Basic** SKU is not zone redundant and has feature limits; the standard and premium tiers add features rather than changing the model.

A **NAT gateway** gives an entire subnet a predictable, scalable outbound address. Without one, outbound SNAT ports are shared and finite, which surfaces as intermittent timeouts under load. Attach a NAT gateway to every subnet that makes many outbound connections.

## Bastion SKUs

Bastion gives RDP and SSH over TLS through the portal or a native client without exposing management ports, and the SKU decides capacity and features.

| SKU | Notable capability | Fits |
| --- | --- | --- |
| Developer | Single concurrent user | Testing only |
| Basic | Portal sessions for small teams | Small environments |
| Standard | Native client, shareable links, manual scaling | Most production environments |
| Premium | Session recording, private-only deployment | Regulated workloads |

Standard is the practical baseline for production, and Premium adds session recording for audit plus private-only deployment, which removes the public IP from the Bastion host itself.

## Diagnosing connectivity

```mermaid
flowchart LR
    FAIL["Connection fails"] --> CT["Connection troubleshoot"]
    CT -->|"Reachability reported"| IPF["IP flow verify on the VM NIC"]
    IPF -->|"NSG denies the flow"| FIXNSG["Correct the NSG rule"]
    IPF -->|"NSG allows but no reply"| RT["Effective routes on the NIC"]
    CT -->|"No reachability"| NSGF["NSG flow logs in a storage account"]
    NSGF --> TA["Traffic Analytics for patterns"]
```

- **Connection troubleshoot** tests the full path between a source and destination and reports the hop that blocks it.
- **IP flow verify** evaluates a specific 5-tuple against the effective NSG rules on a NIC, which is faster when you already suspect a rule.
- **Effective routes** show which system or user route wins for a destination.
- **NSG flow logs** record allowed and denied flows for retrospective analysis, and Traffic Analytics turns them into a queryable dataset.

> [!TIP]
> Enable flow logs before the incident, not during it. Cost scales with the volume of flows recorded, so scope logging to the subnets that matter and set a retention policy.

## Hands-on lab: Peering, a private endpoint and a route table

```bash
export RG=rg-network-lab
az group create --name $RG --location swedencentral
az network vnet create --resource-group $RG --name vnet-hub \
  --address-prefixes 10.20.0.0/16 --subnet-name snet-app --subnet-prefixes 10.20.1.0/24
az network vnet create --resource-group $RG --name vnet-spoke \
  --address-prefixes 10.21.0.0/16 --subnet-name snet-app --subnet-prefixes 10.21.1.0/24
```

**What just happened:** two non-overlapping VNets exist with a single subnet each. Expect both to report their address spaces from `az network vnet list --query "[].{name:name, space:addressSpace.addressPrefixes}"`.

```bash
az network vnet peering create --resource-group $RG --name hub-to-spoke \
  --vnet-name vnet-hub --remote-vnet vnet-spoke --allow-vnet-access \
  --allow-forwarded-traffic
az network vnet peering create --resource-group $RG --name spoke-to-hub \
  --vnet-name vnet-spoke --remote-vnet vnet-hub --allow-vnet-access \
  --allow-forwarded-traffic
```

**What just happened:** peering is bidirectional only if both directions exist. `"peeringState": "Connected"` on both objects is the confirmation; a single direction leaves the link in `Initiated`.

```bash
az network private-dns zone create --resource-group $RG \
  --name privatelink.blob.core.windows.net
az network private-dns link vnet create --resource-group $RG \
  --zone-name privatelink.blob.core.windows.net --name link-spoke \
  --virtual-network vnet-spoke --registration-enabled false
az network private-endpoint create --resource-group $RG --name pe-storage \
  --vnet-name vnet-spoke --subnet snet-app --private-connection-resource-id \
  "/subscriptions/<subscription-id>/resourceGroups/$RG/providers/Microsoft.Storage/storageAccounts/<storage-name>" \
  --group-id blob --connection-name conn-storage
az network private-dns record-set list --resource-group $RG \
  --zone-name privatelink.blob.core.windows.net -o table
```

**What just happened:** the zone is linked to the spoke and the private endpoint created an A record pointing at the subnet address, so `nslookup <storage-name>.blob.core.windows.net` from the spoke resolves privately. Tear down with `az group delete --name $RG --yes --no-wait`.

## Best practices

| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Plan address space before deployment | Overlapping ranges cannot be peered | Reserve a range per region and workload class |
| Use hub and spoke with a single egress point | Central inspection and fewer peering meshes | Peer each spoke to the hub, route `0.0.0.0/0` to the firewall |
| Prefer private endpoints for PaaS | Removes the public data path and enables exfiltration control | Create the endpoint and link the private DNS zone |
| Attach a NAT gateway to egress-heavy subnets | SNAT port exhaustion causes intermittent failures | Attach at the subnet level, not per VM |
| Enable Network Watcher in every region | Diagnostics require an instance in the resource region | Enable automatically through policy |
| Standardise with WAF in front of HTTP | Blocks common exploits before the app | Use Application Gateway v2 or Front Door |

## Common pitfalls

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Spoke cannot reach another spoke | Peering is not transitive | Route through the hub appliance or add a direct peering |
| Peering shows `Initiated` | Only one direction was created | Create the reverse peering |
| Private endpoint reachable by IP but not by name | Private DNS zone not linked | Link the zone to every VNet that must resolve it |
| All egress breaks after a UDR is added | Default route sent to an appliance that cannot forward | Allow the required source ranges and check the appliance route table |
| Intermittent outbound timeouts at scale | SNAT port exhaustion | Attach a NAT gateway to the subnet |

## Knowledge check

1. **Q:** Why can two spokes not reach each other after both peer with the hub? **A:** Peering is non-transitive; traffic needs either a direct peering or a routed path through an appliance in the hub.
2. **Q:** What must exist for private endpoint name resolution to work? **A:** A private DNS zone such as `privatelink.blob.core.windows.net` linked to every VNet that must resolve the name.
3. **Q:** When is Traffic Manager insufficient for failover? **A:** When the failure is not visible in DNS, for example a hung backend; Traffic Manager answers DNS and is then out of the path.
4. **Q:** Which tool tells you whether an NSG rule is blocking a specific flow? **A:** IP flow verify on the network interface.
5. **Q:** What problem does DNS Private Resolver solve? **A:** Hybrid split-horizon resolution in both directions, using inbound and outbound endpoints with forwarding rulesets.

## Further reading

- [Virtual network peering overview](https://learn.microsoft.com/azure/virtual-network/virtual-network-peering-overview)
- [What is Azure Private Link](https://learn.microsoft.com/azure/private-link/private-link-overview)
- [Azure DNS Private Resolver](https://learn.microsoft.com/azure/dns/dns-private-resolver-overview)
- [Load balancing options in Azure](https://learn.microsoft.com/azure/architecture/guide/technology-choices/load-balancing-overview)
- [Network Watcher overview](https://learn.microsoft.com/azure/network-watcher/network-watcher-overview)

## Next steps

- [Next: Azure storage in depth](./05-azure-storage-in-depth.md)
