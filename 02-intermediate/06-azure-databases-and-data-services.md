# Azure Databases and Data Services

> Choose a data engine from requirements rather than habit, then run it with the right high-availability and backup posture.

Azure offers managed relational engines, a multi-model NoSQL service, a managed cache and an analytics platform. The decision is driven by data shape, access pattern, consistency requirements and the operational effort you are willing to own. This module builds the selection framework first and then goes deep on the engines you will actually operate.

## Learning objectives

- Select between relational, NoSQL, cache and analytics platforms using a decision framework.
- Compare Azure SQL Database purchasing models and choose serverless, elastic pools or Hyperscale.
- Explain the high-availability architecture behind Azure SQL and design business continuity with failover groups.
- Position SQL Managed Instance and SQL Server on Azure VM against Azure SQL Database.
- Design Cosmos DB partition keys, request units and consistency levels, and use Azure Managed Redis appropriately.
- Describe backup, restore and HA posture for each engine, and place Microsoft Fabric and OneLake in the landscape.

## Prerequisites

- [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md)
- [Azure storage in depth](./05-azure-storage-in-depth.md)
- [Azure networking in depth](./04-azure-networking-in-depth.md), especially private endpoints.

## Choosing a data platform

```mermaid
flowchart TD
    A["Data workload"] --> B{"Rigid schema and transactions"}
    B -->|Yes| C{"SQL Server compatibility required"}
    C -->|Yes| D{"Instance level features needed"}
    D -->|Yes| MI["SQL Managed Instance"]
    D -->|No| E["Azure SQL Database"]
    C -->|No| F{"Open source engine"}
    F -->|PostgreSQL| PG["Azure Database for PostgreSQL Flexible Server"]
    F -->|MySQL| MY["Azure Database for MySQL Flexible Server"]
    B -->|No| G{"Sub-millisecond reads of hot data"}
    G -->|Yes| R["Azure Managed Redis"]
    G -->|No| H{"Global distribution and flexible schema"}
    H -->|Yes| CO["Azure Cosmos DB"]
    H -->|No| I{"Analytics over many sources"}
    I -->|Yes| FA["Microsoft Fabric with OneLake"]
```

| Consideration | Relational | NoSQL document | Cache | Analytics |
| --- | --- | --- | --- | --- |
| Schema | Fixed, migrated | Flexible per document | Key-value | Columnar at rest |
| Scaling | Vertical, then read replicas | Horizontal by partition | Vertical and clustered | Distributed compute |
| Consistency | Strong | Tunable | Not a system of record | Eventually consistent |
| Typical Azure service | Azure SQL, PostgreSQL, MySQL | Azure Cosmos DB | Azure Managed Redis | Microsoft Fabric |

## Azure SQL Database

Azure SQL Database is a PaaS engine that tracks the SQL Server engine but adds platform features such as automatic backups, built-in HA and Hyperscale storage. Two purchasing models exist: **DTU** bundles compute, storage and IOPS into one number, and **vCore** lets you choose hardware generation, compute and storage separately, which also unlocks Azure Hybrid Benefit.

| Model or tier | Best for | Notes |
| --- | --- | --- |
| DTU, Basic to Premium | Simple, predictable small workloads | No Azure Hybrid Benefit, limited Hyperscale |
| vCore provisioned, General Purpose | Standard production workloads | Remote storage, zone redundancy by default in supported regions |
| vCore provisioned, Business Critical | Low-latency IO and local SSD | Local SSD, built-in read replica, higher cost |
| Hyperscale | Very large databases with fast growth | Rapid scale, fast backup and restore regardless of size |
| Serverless | Intermittent or unpredictable use | Auto-pauses, per-second billing, cold start after pause |
| Elastic pool | Many databases with varying load | Shares a pool of eDTUs or vCores, cost smoothing |

```mermaid
flowchart LR
    APP["Application"] --> GW["Regional gateway"]
    GW --> PRIMARY["Primary replica"]
    PRIMARY -->|"Synchronous commit"| SEC["Secondary replica in another zone"]
    PRIMARY -->|"Continuous copy"| BK["Geo redundant backups"]
    SEC -->|"Automatic failover on failure"| GW
    PRIMARY -.->|"Read only routing"| RO["Read scale out replica"]
    BK -.->|"Point in time restore"| NEW["Restored database"]
```

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Degraded : Zone or replica failure detected
    Degraded --> Failover : Automatic failover triggers
    Failover --> Healthy : New primary accepts connections
    Healthy --> Restoring : Point in time restore requested
    Restoring --> Healthy : Restored database online
    Healthy --> GeoFailover : Forced failover group failover
    GeoFailover --> Healthy : Secondary promoted to primary
```

Business continuity spans three mechanisms: **automatic backups** give point-in-time restore within the retention window, **zone-redundant** or **geo-redundant** configuration protects against zone and region loss, and **failover groups** provide a readable secondary in another region with a listener endpoint you can fail over to. Application connection strings should point at the failover group listener, never at a server name.

> [!IMPORTANT]
> Zone redundancy is a choice at creation for some tiers and cannot always be added later. Confirm the region supports zone redundancy and select it at deployment time for production.

### SQL Managed Instance and SQL Server on Azure VM

**SQL Managed Instance** is a deployment of the SQL Server engine inside your VNet with near-complete surface-area compatibility: cross-database queries, SQL Agent, Service Broker, CLR and server-level roles. It is the target for lift-and-shift migrations that Azure SQL Database cannot accept, and it requires a dedicated subnet and management operations you do not control.

**SQL Server on Azure VM** is IaaS: you install and patch SQL Server, design the storage layout, configure Always On availability groups and own the operating system. Choose it for version-specific requirements, third-party products that demand a full instance, or when a licence already exists. The cost of control is that every HA and backup mechanism is your responsibility.

```mermaid
flowchart TD
    A["SQL Server workload"] --> B{"Needs OS level access or unsupported extension"}
    B -->|Yes| IaaS["SQL Server on Azure VM"]
    B -->|No| C{"Needs instance level features"}
    C -->|Yes| MI["SQL Managed Instance"]
    C -->|No| D{"Multi tenant SaaS with many databases"}
    D -->|Yes| POOL["Azure SQL Database elastic pool"]
    D -->|No| E{"Erratic usage"}
    E -->|Yes| SRV["Azure SQL Database serverless"]
    E -->|No| PRV["Azure SQL Database vCore provisioned"]
```

## Open source engines

Azure Database for **PostgreSQL Flexible Server** and **MySQL Flexible Server** are the current deployment model; the single server model is legacy. Both support **zone-redundant high availability** with a standby in another zone and automatic failover, and both support **read replicas** to scale reads.

| Capability | Single server (legacy) | Flexible server |
| --- | --- | --- |
| HA | Limited | Zone-redundant standby with failover |
| Read replicas | Limited | Supported, up to the engine limit |
| Maintenance windows | Platform chosen | Customer selected window |
| Networking | Firewall based | VNet integration plus private access |
| Cost control | Fixed tiers | Burstable tiers and stop and start |

## Azure Cosmos DB

Cosmos DB is a globally distributed, multi-model database with single-digit-millisecond reads and tunable consistency. The API you pick fixes the data model: NoSQL (document), MongoDB, Cassandra, Gremlin (graph), Table and PostgreSQL-compatible APIs.

### Partition key design

The partition key decides both scale ceiling and query efficiency. A good key has high cardinality, even distribution of writes and appears in most queries so that queries stay single-partition. A logical partition is limited to 20 GB in the NoSQL API, so a monotonically increasing key such as a timestamp or a sequential identifier creates a hot partition and later a hard ceiling.

```mermaid
flowchart TD
    A["Choose a partition key"] --> B{"High cardinality"}
    B -->|No| BAD["Hot partition and throughput ceiling"]
    B -->|Yes| C{"Even write distribution"}
    C -->|No| BAD
    C -->|Yes| D{"Present in most queries"}
    D -->|No| X["Cross partition queries use more RU"]
    D -->|Yes| E{"Logical partition stays under size limit"}
    E -->|Yes| GOOD["Single partition reads and horizontal scale"]
    E -->|No| F["Add a synthetic key such as tenant plus shard"]
```

**Request units (RU/s)** are the currency of throughput: one RU is the cost of a point read of a small item. Provisioned throughput can be manual or autoscale, and serverless suits bursty, low-volume workloads. Always measure the RU charge of your real queries; index policy changes the cost more than most teams expect.

```mermaid
flowchart LR
    S["Strong"] --> BS["Bounded staleness"]
    BS --> SE["Session"]
    SE --> CP["Consistent prefix"]
    CP --> EV["Eventual"]
    EV -.->|"Higher throughput and lower latency"| S
```

| Consistency level | Guarantee | Typical use |
| --- | --- | --- |
| Strong | Linearisability, reads see the latest committed write | Financial ledgers, strict invariants |
| Bounded staleness | Reads lag by a bounded time or version count | Region-local correctness with predictable lag |
| Session | Monotonic reads within a client session | Most applications, the default recommendation |
| Consistent prefix | Reads never see out-of-order writes | Append-oriented feeds |
| Eventual | No ordering guarantee, highest throughput | Telemetry and counters where staleness is fine |

Global distribution is configured by adding regions; writes go to a single write region unless multi-region writes are enabled, in which case conflict resolution policy matters. **Autoscale** adjusts provisioned RU/s between a minimum and maximum based on utilisation, which removes the need to guess for spiky workloads.

## Azure Managed Redis and Azure Cache for Redis

**Azure Managed Redis** is the current managed Redis offering, with cluster topologies, high availability and tiers that differ in memory, persistence and network isolation. Redis is a cache, not a system of record: design for the cache to disappear and for the application to recover from the source of truth.

```mermaid
mindmap
  root((Managed Redis decisions))
    n1["Tier: memory and network isolation"]
    n2["Clustering: shards data across nodes"]
    n3["Eviction: allkeys lru or volatile lru"]
    n4["Persistence: useful, but not a backup"]
    n5["Session state: always set a TTL"]
```

Eviction policy must be chosen deliberately. `noeviction` turns memory pressure into write errors, `allkeys-lru` is correct for a pure cache, and `volatile-lru` protects keys that have no TTL. Clustering shards data across nodes; use it when the dataset exceeds a single node, not to fix a hot key.

## Analytics and Microsoft Fabric

Microsoft Fabric is an integrated analytics platform exposed through experiences such as Data Engineering, Data Factory, Data Warehouse, Real-Time Intelligence and Power BI. **OneLake** is its single logical data lake: every Fabric item stores data in OneLake in Delta Parquet format, so warehouses, lakehouses and reports can read the same copy without duplication. Treat Fabric as the destination for curated analytical data, and keep operational databases in the engines above.

## Hands-on lab: Azure SQL with a private endpoint, PITR and a failover group

```bash
export RG=rg-data-lab
export SRV=sql-contoso-<uniquename>
export DB=appdb
az group create --name $RG --location swedencentral
az sql server create --resource-group $RG --name $SRV \
  --admin-user sqladmin --admin-password '<strong-password-from-keyvault>' \
  --enable-public-network false
az sql db create --resource-group $RG --server $SRV --name $DB \
  --service-objective GP_S_Gen5_2 --compute-model Serverless \
  --auto-pause-delay 60 --backup-storage-redundancy Zone
```

**What just happened:** a logical server exists with public network access disabled and a serverless database that pauses after 60 minutes of inactivity. Expect `"status": "Online"` from `az sql db show`.

```bash
az network private-endpoint create --resource-group $RG --name pe-sql \
  --vnet-name vnet-lab --subnet snet-data \
  --private-connection-resource-id "/subscriptions/<subscription-id>/resourceGroups/$RG/providers/Microsoft.Sql/servers/$SRV" \
  --group-id sqlServer --connection-name conn-sql
az network private-dns zone create --resource-group $RG --name privatelink.database.windows.net
az network private-dns link vnet create --resource-group $RG --zone-name privatelink.database.windows.net \
  --name link-data --virtual-network vnet-lab --registration-enabled false
```

**What just happened:** the database is reachable only through a private address inside the VNet. With the zone linked, the server name resolves privately and no firewall rule is required.

```bash
az sql db show --resource-group $RG --server $SRV --name $DB \
  --query "{earliest:earliestRestoreDate, status:status}" -o json
az sql failover-group create --resource-group $RG --server $SRV \
  --name fog-app --partner-server sql-contoso-dr --failover-policy Automatic
az sql failover-group show --resource-group $RG --server $SRV --name fog-app -o json
```

**What just happened:** `earliestRestoreDate` proves point-in-time restore is available, and the failover group created a listener endpoint plus a secondary server in the partner region. Connect applications to the listener, not to either server. Tear down both resource groups with `az group delete --name $RG --yes --no-wait`.

## Best practices

| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Choose the engine from access pattern, not familiarity | Wrong engine creates permanent rework | Start with the decision tree, then prototype with real queries |
| Point applications at the failover group listener | Server names break during failover | Use the listener endpoint in connection strings |
| Design partition keys before loading data | A partition key cannot be changed without migration | Validate cardinality and distribution with a load test |
| Use serverless or autoscale for spiky load | Provisioned capacity for peaks is wasted spend | Serverless for databases, autoscale RU/s for Cosmos DB |
| Measure RU charges for real queries | Index policy changes cost dramatically | Capture RU charges and tune indexing policy |
| Treat caches as disposable | Cache loss must not mean data loss | Always keep the source of truth in a durable engine |
| Enable zone redundancy for production | Zone loss otherwise means downtime | Select zone redundancy at creation in supported regions |

## Common pitfalls

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Connection fails from an app after private endpoint creation | DNS still resolves publicly | Link the private DNS zone and flush client DNS |
| Cosmos DB writes throttled at 429 | Provisioned RU/s below demand or hot partition | Raise RU/s, enable autoscale, or repartition |
| Serverless database feels slow after idle | Cold start after auto-pause | Increase the auto-pause delay or use provisioned compute |
| Read replica lag grows under load | Replicas are asynchronous by design | Route read-only traffic and tolerate staleness, or scale up |
| Failover group failover leaves app pointed at the old server | Connection string uses the server name | Switch to the listener endpoint |
| Cache memory exhausted and writes fail | `noeviction` policy with a full dataset | Use `allkeys-lru` and set TTLs |
| Hyperscale database cannot be moved between tiers freely | Tier migration restrictions | Plan the tier before growth, or migrate with export and import |

## Knowledge check

1. **Q:** When does serverless beat provisioned compute? **A:** When usage is intermittent or unpredictable, because it bills per second and auto-pauses when idle.
2. **Q:** Why is a timestamp a poor Cosmos DB partition key? **A:** Writes concentrate in the newest partition, creating a hot partition and eventually hitting the logical partition size limit.
3. **Q:** What does a failover group add beyond geo-redundant backups? **A:** A secondary server in another region plus a listener endpoint, giving fast automated failover with a stable connection name.
4. **Q:** Which engine requires you to patch and back up manually? **A:** SQL Server on Azure VM. Instance-level control means you own the OS, patching, HA and backup design.
5. **Q:** What is the purpose of OneLake? **A:** It is the single logical data lake behind Microsoft Fabric, so all Fabric experiences read one copy of Delta Parquet data.
6. **Q:** Which Redis eviction policy protects keys without a TTL? **A:** `volatile-lru`, because it only evicts keys that have an expiry set.

## Further reading

- [Azure SQL Database documentation](https://learn.microsoft.com/azure/azure-sql/database/)
- [Purchasing models for Azure SQL Database](https://learn.microsoft.com/azure/azure-sql/database/purchasing-models)
- [Business continuity in Azure SQL Database](https://learn.microsoft.com/azure/azure-sql/database/business-continuity-high-availability-disaster-recovery-hadr-overview)
- [Azure Cosmos DB partitioning](https://learn.microsoft.com/azure/cosmos-db/partitioning-overview)
- [Consistency levels in Azure Cosmos DB](https://learn.microsoft.com/azure/cosmos-db/consistency-levels)
- [Azure Managed Redis overview](https://learn.microsoft.com/azure/redis/overview)
- [Microsoft Fabric and OneLake](https://learn.microsoft.com/fabric/get-started/microsoft-fabric-overview)

## Next steps

- [Next: Identity, RBAC and governance](./07-identity-rbac-and-governance.md)
