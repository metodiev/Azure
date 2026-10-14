# Enterprise Networking and Hybrid Connectivity

> Design an Azure network that scales to many workloads, many subscriptions and more than one on-premises site without becoming unmanageable.

Enterprise networking on Azure is where architecture decisions become expensive to reverse. Address space, hub topology, DNS resolution and inspection paths are all easy to build once and painful to change after a hundred workloads depend on them. This module covers the two dominant topologies, the security appliances that sit in the data path, private access to platform services, hybrid DNS, and the ExpressRoute and VPN designs that keep on-premises connectivity available when a circuit or a tunnel fails.

## Learning objectives
- Choose between hub-and-spoke and Azure Virtual WAN using cost, operational effort, regional scale and routing control as explicit criteria.
- Design Azure Firewall Standard or Premium deployments with forced tunneling, policy-based rules and centralised logging.
- Plan Private Link at scale, including Private DNS zones, the Azure DNS Private Resolver, and cross-region or cross-subscription approval flows.
- Architect hybrid DNS resolution for both Azure-to-on-premises and on-premises-to-Azure name lookups.
- Design ExpressRoute and site-to-site VPN redundancy, including coexistence, route preference and failover behaviour.
- Produce a hub sizing and IP address plan that leaves room for growth, gateway SKU changes and future regions.

## Prerequisites
- [Module 8: Monitoring, observability and backup](../02-intermediate/08-monitoring-observability-and-backup.md) for flow logs, Network Watcher and diagnostic settings that make network problems observable.
- [Module 4: Azure networking in depth](../02-intermediate/04-azure-networking-in-depth.md) for virtual networks, subnets, network security groups and peering basics.
- [Module 1: Infrastructure as code on Azure](./01-infrastructure-as-code-on-azure.md) for declaring network topology in Bicep or Terraform with reviewable diffs.
- Ability to create virtual networks, route tables and gateways at subscription scope, plus knowledge of the organisation's existing IP allocations.
- Familiarity with CIDR arithmetic, BGP fundamentals and a packet capture tool such as `tcpdump` or Network Watcher packet capture.

## Hub-and-spoke versus Azure Virtual WAN
Hub-and-spoke gives you a customer-managed hub VNet containing shared services: firewall, gateways, DNS resolver and jump hosts. You control route tables and peering, which is powerful and also your problem to operate. Azure Virtual WAN is a Microsoft-managed transit hub that provides any-to-any connectivity, automated routing between spokes and branches, and optional managed security through a secured virtual hub.

| Dimension | Hub-and-spoke | Azure Virtual WAN |
| --- | --- | --- |
| Routing control | Full, via user-defined routes and BGP on gateways | Managed route tables and routing intent |
| Scale ceiling | Practical limit of roughly 500 VNet peerings per VNet | Thousands of VNets and branches per hub |
| Operational effort | You patch, monitor and capacity plan the hub | Microsoft manages hub infrastructure |
| Cost shape | Cheaper for a single region and a handful of spokes | Hub unit and connection charges, better economics at scale |
| Branch connectivity | One gateway per hub, or Global Reach for site-to-site | Native site-to-site, point-to-site and ExpressRoute in one hub |
| Best fit | Single region, strict routing requirements, small to medium estate | Multi-region, many branches, rapid spoke onboarding |

```mermaid
flowchart LR
    subgraph hub["Hub VNet 10.0.0.0/16"]
        FW["Azure Firewall Premium"]
        ER["ExpressRoute gateway"]
        VPN["VPN gateway active active"]
        RES["Azure DNS Private Resolver"]
    end
    subgraph s1["Spoke one 10.1.0.0/16"]
        APP["Application subnet"]
    end
    subgraph s2["Spoke two 10.2.0.0/16"]
        DATA["Data subnet"]
    end
    ONPREM["On-premises 192.168.0.0/16"] --> ER
    ONPREM --> VPN
    ER --> FW
    VPN --> FW
    FW --> APP
    FW --> DATA
    APP --> PE["Private endpoint to PaaS"]
    DATA --> PE
    RES --> APP
    RES --> DATA
```

```mermaid
flowchart TD
    HUB["Virtual WAN hub 10.100.0.0/23"]
    HUB --> EXPR["ExpressRoute connection"]
    HUB --> S2S["Site to site VPN sites"]
    HUB --> P2S["Point to site VPN users"]
    HUB --> SEC["Secured hub with Azure Firewall"]
    SEC --> SPOKE["Spoke VNet connections"]
    ROUTE["Routing intent for internet and private traffic"] --> SEC
    HUB2["Hub in a second region"] --> HUB
```

```mermaid
quadrantChart
    title Connectivity option trade-offs
    x-axis Operational complexity low --> Operational complexity high
    y-axis Global reach low --> Global reach high
    quadrant-1 High complexity and high global reach
    quadrant-2 Low complexity and high global reach
    quadrant-3 Low complexity and low global reach
    quadrant-4 High complexity and low global reach
    "Single region hub and spoke": [0.3, 0.25]
    "Multi region hub and spoke": [0.75, 0.7]
    "Azure Virtual WAN": [0.45, 0.85]
    "ExpressRoute with VPN backup": [0.8, 0.5]
```

> [!IMPORTANT]
> Choose the topology once, early. Migrating from a customer-managed hub to Virtual WAN later means re-addressing, re-peering and re-testing every spoke.

## Azure Firewall, forced tunneling and inspection paths
Azure Firewall is stateful, policy-driven and centrally logged. Classic rules are retired for new deployments: use firewall policy, which supports hierarchical policies, rule collection groups and per-region child policies. Premium adds TLS inspection, intrusion detection and prevention (IDPS), URL filtering, web categories and a DNS proxy that lets the firewall resolve and log names for outbound traffic.

| Capability | Standard | Premium |
| --- | --- | --- |
| Layer 3 to 7 filtering | Yes | Yes |
| Threat intelligence filtering | Alert and deny modes | Alert and deny modes |
| TLS inspection | No | Yes, with Key Vault certificates |
| IDPS | No | Signature-based detection and prevention |
| URL filtering and web categories | FQDN filtering only | Full category-based filtering |
| DNS proxy and name logging | Basic | Full, with name resolution for outbound rules |

Forced tunneling sends workload internet-bound traffic to an inspection point, either the hub firewall or an on-premises appliance. In a hub-and-spoke design you implement it with user-defined routes `0.0.0.0/0` pointing to the firewall private IP on each spoke subnet, propagate gateway routes only where required, and keep `GatewaySubnet` and `AzureFirewallSubnet` on their intended routes.

```mermaid
flowchart TD
    A["Traffic leaves a spoke subnet"] --> B{"Destination?"}
    B -->|Internet| C["User defined route sends traffic to Azure Firewall"]
    B -->|Another spoke| D["Peering to hub then firewall policy evaluation"]
    B -->|On-premises| E["Gateway subnet towards ExpressRoute or VPN"]
    C --> F["Egress control, TLS inspection and name logging"]
    D --> G["Spoke to spoke rules with no direct peering bypass"]
    E --> H["Forced tunnel to on-premises inspection when required"]
    F --> I["Log Analytics workspace and traffic analytics"]
    G --> I
    H --> I
```

Sizing matters: the firewall subnet must be at least `/26` and cannot be shared, and the management subnet used for forced tunneling needs the same size. Gateway Load Balancer plus network virtual appliance (NVA) chains remain the right pattern when a third-party firewall, deep packet inspection appliance or a scale set of virtual appliances must sit inline, with the Gateway Load Balancer preserving flow symmetry.

## Private Link and private endpoints at scale
Private endpoints put a private IP address in your subnet and route service traffic over the Azure backbone. The hard part is not the endpoint, it is the name resolution and the approval workflow at scale.

- Publish every service into a centrally owned Private DNS zone (`privatelink.blob.core.windows.net`, `privatelink.vaultcore.azure.net` and so on) rather than letting each workload create its own.
- Link zones to the hub, and let spokes resolve through the hub's Azure DNS Private Resolver or through a DNS forwarder in the hub. Forgetting this is the single most common cause of "the private endpoint works from the hub but not from the spoke".
- Centralise endpoint creation in a network subscription so the platform team approves requests. Cross-subscription and cross-region private endpoints require explicit approval of the connection, and some services need a zone per region.
- Prefer private endpoints plus public network access disabled on the service. An endpoint that leaves public access enabled provides little protection.
- Plan DNS at scale with Azure DNS Private Resolver, fallback to on-premises DNS enabled, and monitor resolver query volume for capacity.

```mermaid
sequenceDiagram
    participant App as Workload in a spoke
    participant Res as Azure DNS Private Resolver
    participant Zone as Private DNS zone
    participant PE as Private endpoint
    participant PaaS as Azure platform service
    App->>Res: Resolve the service fully qualified name
    Res->>Zone: Query the linked privatelink zone
    Zone-->>Res: Return the private IP address
    Res-->>App: Return the private IP address
    App->>PE: Connect to the private IP on port 443
    PE->>PaaS: Forward over the Azure backbone
    PaaS-->>App: Response with no public exposure
```

## Hybrid DNS resolution
Name resolution must work in both directions, and it must survive a circuit outage. Azure-to-on-premises lookups use a forwarding rule set on the outbound endpoint of the Azure DNS Private Resolver; on-premises-to-Azure lookups use a conditional forwarder pointing at the resolver's inbound endpoint. Every architecture that skips one of these directions eventually breaks a migration or a monitoring tool.

```mermaid
flowchart LR
    ONP["On-premises DNS servers"] -->|conditional forwarder to Azure zones| IN["Resolver inbound endpoint"]
    IN --> HUB["Hub VNet 10.0.0.0/16"]
    HUB --> ZONES["Azure Private DNS zones"]
    OUT["Resolver outbound endpoint"] -->|forwarding rule set| ONP
    ZONES --> WL["Spoke workloads"]
    WL --> OUT
```

> [!TIP]
> Model DNS resolution as a diagram before deployment, showing each zone, each conditional forwarder and each link. Most hybrid outages that look like network failures are actually resolution failures.

## ExpressRoute and VPN coexistence
ExpressRoute provides private connectivity through a connectivity provider with private peering for VNet traffic and Microsoft peering for Microsoft public services; Microsoft 365 traffic over ExpressRoute needs careful justification and is often routed over the internet instead. FastPath bypasses the virtual network gateway data path for latency-sensitive flows, and Global Reach connects on-premises sites through Microsoft's backbone.

| Design choice | ExpressRoute | Site-to-site VPN |
| --- | --- | --- |
| Bandwidth and latency | High bandwidth, predictable latency | Variable, internet dependent |
| Encryption | Not encrypted by default, add IPsec over private peering if required | IPsec encrypted by default |
| Cost | Circuit plus gateway charges | Gateway plus egress |
| Redundancy | Dual circuits in different peering locations | Active-active tunnels across availability zones |
| Typical role | Primary path for production and data transfer | Backup path, fast onboarding, small sites |

```mermaid
stateDiagram-v2
    [*] --> PrimaryActive
    state "Primary ExpressRoute circuit active" as PrimaryActive
    state "Secondary circuit active" as SecondaryActive
    state "VPN fallback active" as VpnFallback
    PrimaryActive --> SecondaryActive: primary circuit outage detected
    SecondaryActive --> PrimaryActive: primary circuit restored
    SecondaryActive --> VpnFallback: secondary circuit outage
    VpnFallback --> PrimaryActive: primary circuit restored
```

Route preference between ExpressRoute and VPN is governed by BGP attributes: the VPN path is preferred by default, so make ExpressRoute primary with AS path prepending on the VPN connection or connection weight, and always test the failover path rather than assuming it works. Gateway SKUs must match the required throughput, and both `GatewaySubnet` sizing and gateway SKU upgrades require a maintenance window.

## Network security perimeter and DDoS protection
A network security perimeter creates a logical boundary around PaaS resources so that only approved resources inside the perimeter can communicate, regardless of public network settings. Combine it with Azure DDoS Network Protection or IP Protection on public IP addresses, DDoS rapid response support, and diagnostic logs on every public entry point. Also enable Azure Firewall or Web Application Firewall logging, and alert on denied traffic spikes rather than only on throughput.

## Hub sizing and IP address planning
Plan the address space as a product, not a side effect. Reserve whole `/16` blocks per environment class, keep subnets aligned to their minimum sizes, and never reuse address space across peered or VPN-connected networks.

| Purpose | Example range | Notes |
| --- | --- | --- |
| Hub VNet | 10.0.0.0/16 | One per region, unique per region |
| AzureFirewallSubnet | 10.0.0.0/26 | Minimum size, dedicated, no NSG-based bypass |
| AzureFirewallManagementSubnet | 10.0.1.0/26 | Required only for forced tunneling |
| GatewaySubnet | 10.0.2.0/26 | Larger for ExpressRoute and future SKU changes |
| AzureBastionSubnet | 10.0.3.0/26 | Dedicated, name is fixed |
| DNS resolver subnets | 10.0.4.0/28 | Inbound and outbound endpoints |
| Spoke VNets | 10.10.0.0/16 upward | One `/16` per workload, further subnets inside |

```bash
az network vnet create --name vnet-hub-weu --resource-group rg-contoso-network --address-prefixes 10.0.0.0/16
az network vnet subnet create --vnet-name vnet-hub-weu --resource-group rg-contoso-network \
  --name AzureFirewallSubnet --address-prefixes 10.0.0.0/26
az network vnet peering create --name spoke-one-to-hub --resource-group rg-contoso-spoke-one \
  --vnet-name vnet-spoke-one --remote-vnet "/subscriptions/<subscription-id>/resourceGroups/rg-contoso-network/providers/Microsoft.Network/virtualNetworks/vnet-hub-weu" \
  --allow-forwarded-traffic --allow-gateway-transit false
```

## Hands-on lab: a hub with inspection, private endpoints and hybrid DNS
Build a small but realistic transit network in a lab subscription and prove that inspection and private name resolution behave as designed.

**Phase 1 — Topology.** Create the hub VNet with the subnets from the addressing plan, then create two spokes and peer each spoke to the hub with `--allow-forwarded-traffic` and, where required, `--allow-gateway-transit` on the hub side. Expected outcome: `az network vnet peering list -o table` shows connected state on all peerings.

**Phase 2 — Inspection.** Deploy Azure Firewall Premium into the hub, attach a policy with a network rule allowing only required destinations, and add a route table on each spoke subnet with `0.0.0.0/0` next hop `VirtualAppliance` pointing at the firewall private IP.

```bash
az network firewall create --name afw-hub-weu --resource-group rg-contoso-network --sku AZFW_VNet --tier Premium --vnet-name vnet-hub-weu
az network firewall policy create --name afwp-hub --resource-group rg-contoso-network --sku Premium
az network route-table route create --route-table-name rt-spoke-one --resource-group rg-contoso-spoke-one \
  --name default-to-firewall --address-prefix 0.0.0.0/0 --next-hop-type VirtualAppliance --next-hop-ip-address 10.0.0.4
az network route-table route create --route-table-name rt-spoke-one --resource-group rg-contoso-spoke-one \
  --name firewall-to-firewall --address-prefix 10.0.0.4/32 --next-hop-type VirtualAppliance --next-hop-ip-address 10.0.0.4
```
Expected outcome: effective routes on a spoke VM show the default route via the firewall, and the second route prevents routing loops for the firewall subnet.

**Phase 3 — Private endpoint and DNS.** Create a storage account with public access disabled, create a private endpoint in the data subnet, and link `privatelink.blob.core.windows.net` to the hub. Then confirm resolution from a spoke VM. Expected outcome: `nslookup <account>.blob.core.windows.net` returns the private endpoint address, and `az network private-endpoint show` reports an approved connection.

**Phase 4 — Hybrid DNS simulation.** Deploy the Azure DNS Private Resolver with inbound and outbound endpoints, add a forwarding rule set for a simulated on-premises zone, and query the resolver from a VM. Expected outcome: the outbound endpoint forwards to the simulated DNS server and the response is logged.

**Phase 5 — Validation and teardown.** Verify denied traffic appears in firewall logs, confirm Network Watcher connection monitor reaches both spokes, then delete the lab resource groups with `az group delete --name rg-contoso-network --yes --no-wait` once evidence is captured.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Treat address space as a managed product | Re-addressing is the most expensive network change | Allocate per environment class, document in IPAM, never reuse across peered networks |
| Centralise shared networking in one subscription | Consistent policy, easier peering and audit | Hub VNet, firewall, gateways and resolver in a platform subscription |
| Keep spoke traffic symmetric | Asymmetric routing breaks stateful firewalls | Route both directions through the hub appliance, add the firewall subnet loop-prevention route |
| Automate private endpoint approval | Manual DNS and endpoint work breaks at scale | Central network subscription with request workflow and standard zone groups |
| Test the failover path, not just the design | Untested redundancy is not redundancy | Quarterly circuit and tunnel failover tests with measured RTO |
| Log everything on the perimeter | Denied traffic spikes are the useful signal | Firewall logs, flow logs and resolver queries into one Log Analytics workspace |
| Prefer Premium where TLS inspection or IDPS is required | Compliance and regulatory requirements rarely accept Standard | Decide tier during design, not after audit findings |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Private endpoint resolves publicly from a spoke | Private zone not linked to the spoke VNet | Link the privatelink zone to the spoke or resolve through the hub resolver |
| Spoke-to-spoke traffic bypasses the firewall | Peering allows direct connectivity with no user-defined route | Remove direct peering, or route spoke subnets through the hub appliance |
| Gateway subnet too small for a SKU upgrade | Original size chosen for a smaller SKU | Plan `/26` or larger and schedule gateway upgrades in maintenance windows |
| Internet traffic drops when forced tunneling is enabled | Missing platform or management routes | Add documented service exceptions and the management subnet route |
| ExpressRoute never becomes active path | VPN path preferred by BGP | Apply AS path prepending on VPN or connection weight, then verify with effective routes |
| Name resolution flaps during failover | Conditional forwarder points at a single DNS server | Forward to multiple resolvers or use a load balanced on-premises DNS pair |
| Firewall throughput becomes the bottleneck | Hub firewall sized on SKU alone | Right-size on flows and features such as TLS inspection, then test at peak |

## Knowledge check
1. **Q:** When does Azure Virtual WAN beat a customer-managed hub?  **A:** With many regions, many branches and a fast-growing spoke count, because the hub infrastructure, routing and branch connectivity are managed by Microsoft and scale beyond practical peering limits.
2. **Q:** Why must several subnet names in the hub be exact?  **A:** `GatewaySubnet`, `AzureFirewallSubnet`, `AzureFirewallManagementSubnet` and `AzureBastionSubnet` are reserved names that the platform requires in order to deploy and integrate the corresponding services.
3. **Q:** What is the most common cause of private endpoint failures from a spoke?  **A:** Name resolution: the `privatelink` Private DNS zone is not linked to the spoke VNet, so the client resolves the public address and traffic never reaches the endpoint.
4. **Q:** Which path does Azure prefer when ExpressRoute and site-to-site VPN are both present?  **A:** The VPN path by default because of BGP route preference, unless you apply AS path prepending on the VPN connection or use connection weight to make ExpressRoute primary.
5. **Q:** Why is forced tunneling implemented with two user-defined routes per subnet?  **A:** The default route sends traffic to the firewall, and the `/32` route for the firewall private IP prevents the firewall's own traffic from being routed back to itself.

## Further reading
- [Hub-and-spoke network topology](https://learn.microsoft.com/azure/architecture/networking/architecture/hub-spoke)
- [Azure Virtual WAN overview](https://learn.microsoft.com/azure/virtual-wan/virtual-wan-about)
- [Azure Firewall Premium features](https://learn.microsoft.com/azure/firewall/premium-features)
- [Azure Private Endpoint DNS configuration](https://learn.microsoft.com/azure/private-link/private-endpoint-dns)
- [Azure DNS Private Resolver](https://learn.microsoft.com/azure/dns/dns-private-resolver-overview)
- [ExpressRoute and site-to-site VPN coexistence](https://learn.microsoft.com/azure/expressroute/expressroute-howto-coexist-resource-manager)

## Next steps
- [Next: Kubernetes on Azure with AKS](./03-kubernetes-on-azure-aks.md)
