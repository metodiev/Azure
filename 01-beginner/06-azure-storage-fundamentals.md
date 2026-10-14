# Azure Storage Fundamentals

> Learn how Azure stores data durably and affordably, and how redundancy, access tiers and authorization decisions shape your bill and your risk.

Storage is the part of a cloud solution that outlives the compute. Data decisions are difficult to reverse, so choosing the right redundancy, tier and authorization model early saves both money and rework. This module covers the storage account, the five data services inside it, redundancy options, access tiers, security basics and the tools you use day to day.

## Learning objectives
- Describe what a storage account is and the services it contains.
- Distinguish block, append and page blobs, and choose between Blob, Files, Queue and Table storage.
- Compare LRS, ZRS, GRS, GZRS and the read-access variants for durability and cost.
- Select Hot, Cool, Cold or Archive access tiers and automate movement with lifecycle rules.
- Explain how account keys, shared access signatures and Microsoft Entra ID authorization differ.
- Upload, list and secure data with the portal, Storage Explorer and AzCopy.

## Prerequisites
- [Module 2: Azure Global Infrastructure](./02-azure-global-infrastructure.md) for regions and availability zones, which underlie the redundancy options.
- [Module 3: Azure Resource Hierarchy and Governance](./03-azure-resource-hierarchy-and-governance.md) for resource groups and naming.
- [Module 5: Azure Compute Fundamentals](./05-azure-compute-fundamentals.md) for the compute that reads and writes the data.

## The storage account and its services
A storage account is a container for storage services that share a namespace, a set of settings and a bill. The account name must be globally unique, between 3 and 24 characters, and lowercase letters and numbers only, for example `stcontosoapp001`. The endpoint names derive from it, such as `https://stcontosoapp001.blob.core.windows.net`.

One account can host several services:

- **Blob storage** stores unstructured objects such as images, video, documents, backups and logs, and is the service most workloads use.
- **Azure Files** provides managed SMB and NFS file shares that virtual machines and on-premises clients can mount like a network drive.
- **Queue storage** holds small messages for asynchronous decoupling between components.
- **Table storage** is a schemaless key and attribute store for simple structured data.
- **Managed disks** are virtual hard disks for virtual machines, billed with the account that backs them but managed through the disk resource.

Account types matter less than they once did: use a **general-purpose v2** account for almost everything, and premium account types only for specific latency or throughput needs.

```mermaid
flowchart TD
    SA["Storage account: stcontosoapp001"] --> B["Blob storage"]
    SA --> F["Azure Files"]
    SA --> Q["Queue storage"]
    SA --> T["Table storage"]
    B --> B1["Block blobs: documents and media"]
    B --> B2["Append blobs: log files"]
    B --> B3["Page blobs: virtual hard disks"]
    F --> F1["SMB share for Windows"]
    F --> F2["NFS share for Linux"]
```

Use block blobs for almost all content. Append blobs are optimized for append-only log writing, and page blobs back virtual hard disks. Azure Files is the right choice when something expects a mounted file share, and Queue storage when you need simple, durable messaging between components.

```mermaid
flowchart TD
    S["Where should this data live?"] --> Q1{"Does something need to mount it as a drive?"}
    Q1 -->|yes| F["Azure Files"]
    Q1 -->|no| Q2{"Is it an unstructured object or media file?"}
    Q2 -->|yes| B["Blob storage"]
    Q2 -->|no| Q3{"Is it a small message between components?"}
    Q3 -->|yes| Q["Queue storage"]
    Q3 -->|no| Q4{"Is it simple structured key and attribute data?"}
    Q4 -->|yes| T["Table storage"]
    Q4 -->|no| D["Managed disk for a virtual machine"]
```

## Redundancy options
Redundancy decides how many copies of your data exist and how far apart they are. More copies mean higher durability and higher cost.

- **Locally redundant storage (LRS).** Three copies within a single data centre in one region. Cheapest, protects against disk and server failure only.
- **Zone-redundant storage (ZRS).** Copies spread across three availability zones in one region. Protects against a data centre failure while keeping data in the region.
- **Geo-redundant storage (GRS).** LRS in the primary region plus asynchronous copies in the paired region. Protects against a full regional outage.
- **Geo-zone-redundant storage (GZRS).** ZRS in the primary region plus copies in the paired region, the strongest standard option.
- **Read-access variants.** RA-GRS and RA-GZRS allow read-only access to the secondary region at any time, which helps read-heavy applications.

```mermaid
flowchart LR
    subgraph primary["Primary region"]
        LRS["LRS: three copies in one data centre"]
        ZRS["ZRS: copies across three zones"]
    end
    subgraph paired["Paired region"]
        SEC["Secondary copies"]
    end
    LRS -->|GRS adds| SEC
    ZRS -->|GZRS adds| SEC
    LRS -->|RA-GRS adds readable| SEC
```

| Option | Copies | Scope | Durability design target | Relative latency | Relative cost |
| --- | --- | --- | --- | --- | --- |
| LRS | Three | One data centre | 11 nines | Lowest | Lowest |
| ZRS | Three or more | Three zones in one region | 12 nines | Low | Low to medium |
| GRS | Six | Two regions | 16 nines | Medium for writes | Medium |
| GZRS | Six or more | Zones plus a second region | 16 nines | Medium for writes | Higher |
| RA-GRS, RA-GZRS | Same as GRS and GZRS | Two regions, secondary readable | 16 nines | Low for reads from secondary | Higher |

> [!NOTE]
> Durability figures describe the probability of losing data, not how quickly you recover. Cross-region replication is asynchronous, so a regional failover can lose the most recent writes unless you validate the recovery point with your own testing.

## Access tiers and lifecycle management
Access tiers trade storage cost against access cost and retrieval latency. Choose a tier per blob or set a default tier for the account, then let lifecycle rules move data as it ages.

- **Hot.** Highest storage cost, lowest access cost, immediate availability. Use for data read frequently.
- **Cool.** Lower storage cost, higher access cost, minimum storage duration of 30 days. Use for short-term backups and infrequently read data.
- **Cold.** Cheaper still, minimum duration of 90 days, for rarely accessed data that must remain online.
- **Archive.** Lowest storage cost, offline, minimum duration of 180 days, and rehydration takes hours. Use for long-term retention and compliance copies.

```mermaid
quadrantChart
    title Access tiers: storage cost against access cost
    x-axis Low access cost --> High access cost
    y-axis Low storage cost --> High storage cost
    quadrant-1 Expensive to store and expensive to read
    quadrant-2 Cheap to store and expensive to read
    quadrant-3 Cheap to store and cheap to read
    quadrant-4 Expensive to store and cheap to read
    Hot: [0.1, 0.9]
    Cool: [0.4, 0.55]
    Cold: [0.6, 0.35]
    Archive: [0.9, 0.1]
```

```mermaid
stateDiagram-v2
    [*] --> Hot
    Hot --> Cool : Not accessed for 30 days
    Cool --> Cold : Not accessed for 90 days
    Cold --> Archive : Not accessed for 180 days
    Archive --> Hot : Rehydrate request, hours to complete
    Hot --> Archive : Direct tier setting
```

```mermaid
flowchart LR
    U["Blob uploaded"] --> P{"Is it read often?"}
    P -->|yes| H["Hot tier"]
    P -->|no| Q{"Must it be readable immediately?"}
    Q -->|yes| C["Cool or Cold tier"]
    Q -->|no| A["Archive tier with rehydration on demand"]
    H --> L["Lifecycle policy moves it later"]
    C --> L
```

Early deletion from Cool, Cold or Archive incurs a charge for the remaining minimum period, so lifecycle rules should move data only after you are confident it will not be read. A typical rule set moves blobs to Cool after 30 days, to Cold after 90 days, to Archive after 365 days and deletes them after seven years, with an exception for anything tagged as a legal hold.

## Performance tiers
Performance tiers describe the hardware behind the storage.

- **Standard** uses magnetic or solid-state media shared across tenants and suits general purpose workloads at the lowest cost per gigabyte.
- **Premium** uses solid-state storage and offers lower and more consistent latency for block blobs, file shares and managed disks.

Premium storage accounts are purpose-built: a premium block blob account, a premium file share account and a premium page blob account each support only their own service type. For virtual machine disks, choose between Standard HDD, Standard SSD, Premium SSD, Premium SSD v2 and Ultra Disk based on the input and output operations per second you require.

## Security basics
Storage security has four layers beginners should know.

- **Account keys.** Each storage account has two 512-bit keys that grant full access. They are convenient and dangerous, so rotate them and prefer a key vault to store them. You can disable shared key access entirely.
- **Shared access signatures (SAS).** A signed URL that grants limited permissions for a limited time. A user delegation SAS is signed with a Microsoft Entra ID credential and is the recommended form; a service or account SAS is signed with an account key.
- **Microsoft Entra ID authorization.** Grant the identity a data-plane role such as Storage Blob Data Reader, Storage Blob Data Contributor or Storage Blob Data Owner, and let code authenticate with a token. This avoids secrets entirely.
- **Encryption and network controls.** All data is encrypted at rest with a Microsoft-managed or customer-managed key in Azure Key Vault, and in transit over HTTPS. Use firewall rules, private endpoints and `MinimumTlsVersion` to restrict access.

```mermaid
sequenceDiagram
    participant A as Application
    participant E as Microsoft Entra ID
    participant S as Storage account
    A->>E: Request a token for the storage resource
    E-->>A: Access token for the managed identity
    A->>S: Read blob with the bearer token
    S->>S: Evaluate the role assignment on the container
    S-->>A: Blob content
    Note over A,S: No account key and no secret stored
```

## Everyday tools
| Tool | Strength | When to use it |
| --- | --- | --- |
| Azure portal | Visual browsing, small uploads, SAS generation | Exploring containers and generating a quick link |
| Azure Storage Explorer | Desktop GUI with drag and drop, multiple accounts | Managing files interactively across accounts |
| AzCopy | High-throughput command-line copy, resumable | Large or bulk transfers and scheduled sync |
| Azure CLI | Scriptable management with `--auth-mode login` | Automation and repeatable pipelines |
| Azure Storage Mover | Managed migration from on-premises file servers | Migrating large file estates |

```bash
# Create a general-purpose v2 account with zone redundancy
az storage account create --name stcontosodemo001 --resource-group rg-storage-demo \
  --location westeurope --sku Standard_ZRS --kind StorageV2 \
  --min-tls-version TLS1_2 --allow-blob-public-access false

# Create a container and upload a file using your identity, not a key
az storage container create --name documents --account-name stcontosodemo001 --auth-mode login
az storage blob upload --account-name stcontosodemo001 --container-name documents \
  --name report.txt --file ./report.txt --auth-mode login --overwrite

# Generate a read-only link valid for one hour
az storage blob generate-sas --account-name stcontosodemo001 --container-name documents \
  --name report.txt --permissions r --expiry 2026-12-31T23:59Z --auth-mode login --as-user --full-uri
```

Expected outcome: the account is created with zone redundancy and no anonymous blob access, the upload succeeds using your signed-in identity, and the SAS command prints a URL containing a `sig` parameter that grants read permission until the expiry time. What just happened: the CLI obtained a token from Microsoft Entra ID, the data-plane role assignment authorized the write, and the SAS is a signed, self-contained grant that requires no further authentication.

## Hands-on lab: secure a blob with a read-only SAS
1. Create a storage account and a container as shown above, then upload a small text file.
2. Change the default access tier of the account to Cool with `az storage account update --name stcontosodemo001 --resource-group rg-storage-demo --access-tier Cool`.
3. Generate a read-only user delegation SAS with a one-hour expiry and open the URL in a private browser window to confirm the file loads.
4. Generate a second SAS with read and write permissions, upload a new file with `curl --upload-file`, and confirm the file appears in `az storage blob list`.
5. Wait for the first SAS to expire, refresh the private window, and confirm access is refused with an authentication error.
6. Add a lifecycle rule that moves blobs to Cool after 30 days and deletes them after 365 days.
7. Inspect the account redundancy with `az storage account show --name stcontosodemo001 --query "sku.name" -o tsv` and confirm it matches the design decision you made.

Expected outcome: the read-only SAS cannot write, the expired SAS is rejected, and the lifecycle policy appears in the account's management policy. Cost warning: storing a few kilobytes costs fractions of a cent, but a ZRS or GZRS account in a region with premium disks or large transfers can cost noticeably more, so check the pricing page before scaling the lab up.

Cleanup: `az group delete --name rg-storage-demo --yes`.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Use Microsoft Entra ID authorization over account keys | Removes secrets from code and configuration | Assign data-plane roles and use `--auth-mode login` or managed identities |
| Prefer user delegation SAS over account SAS | Can be revoked and is tied to an identity | Generate SAS with `--as-user` and short expiries |
| Disable public blob access unless required | Prevents accidental data exposure | Set `--allow-blob-public-access false` and use private endpoints |
| Choose redundancy from the recovery objective | Over-replicating wastes money, under-replicating risks loss | Use ZRS for zone resilience and GZRS for regional resilience |
| Automate tier movement with lifecycle rules | Manual tiering is forgotten | Define age-based rules and exclude legal holds |
| Enable soft delete and versioning for important data | Accidental deletion is the most common data loss | Turn on blob soft delete and versioning for critical containers |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Upload fails with an authorization error | Using a storage account key where Entra ID roles are expected, or a missing data-plane role | Assign the correct data-plane role or switch `--auth-mode` |
| Bill higher after moving data to Archive | Early deletion penalty and rehydration costs | Review minimum storage durations before tiering down |
| Cannot read data in the paired region | GRS rather than RA-GRS was chosen | Switch to a read-access redundancy option |
| SAS URL stopped working unexpectedly | Start time, expiry or clock skew | Regenerate the SAS and check start and expiry times |
| Application slow on premium file share | Throughput provisioned rather than latency-based sizing | Increase provisioned throughput or reconsider the account type |
| Account name rejected during creation | Uppercase, hyphens or a length outside 3 to 24 characters | Use lowercase letters and digits only |

## Knowledge check
1. **Q:** Which storage service should you use for a mounted network file share? **A:** Azure Files.
2. **Q:** What does ZRS protect against that LRS does not? **A:** The loss of an entire data centre in the region, because zone-redundant storage keeps copies in three availability zones.
3. **Q:** Which blob type is optimized for append-only log writes? **A:** Append blobs.
4. **Q:** What is the advantage of a user delegation SAS over an account SAS? **A:** It is signed with a Microsoft Entra ID credential, can be revoked, and does not require the storage account key.
5. **Q:** Why can moving a blob to the Archive tier cost more than expected? **A:** Archive has a minimum storage duration and rehydration costs time and money, so early deletion and frequent restores are charged.

## Further reading
- [Azure storage account overview](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview)
- [Azure Blob Storage introduction](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction)
- [Azure Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)
- [Blob access tiers](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview)
- [Grant limited access with shared access signatures](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview)
- [Azure pricing page](https://azure.microsoft.com/en-us/pricing/)

## Next steps
- [Next: Azure Networking Fundamentals](./07-azure-networking-fundamentals.md)
