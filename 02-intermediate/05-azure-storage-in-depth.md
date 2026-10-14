# Azure Storage in Depth

> Protect, tier, encrypt and share data in Azure Storage without leaving the durability guarantees on the table.

Azure Storage is a family of services behind one account: Blob, Files, Queue, Table and Data Lake Storage Gen2. Beginners create an account and upload a file; this module covers the decisions that matter afterwards — which blob type, which redundancy and tier, how to protect against deletion and ransomware, how clients authenticate without a key, and how to move data at scale.

## Learning objectives

- Choose between block, append and page blobs, and use access tiers and lifecycle rules deliberately.
- Protect data with soft delete, versioning, snapshots, point-in-time restore, immutability and legal hold.
- Configure Azure Files with identity-based authentication and design an Azure File Sync topology.
- Select a SAS type, or eliminate shared keys entirely with Microsoft Entra ID and managed identities.
- Tune performance, network access and encryption, including customer-managed keys and double encryption.
- Move data with AzCopy, Storage Explorer and Azure Data Box.

## Prerequisites

- [Cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md)
- [Azure networking in depth](./04-azure-networking-in-depth.md)
- Azure CLI 2.60 or later, and a storage account you can configure.

## Blob types and tiers

A blob type is chosen at write time and determines the API surface and the write pattern.

| Blob type | Write pattern | Typical content | Notes |
| --- | --- | --- | --- |
| Block blob | Blocks uploaded then committed | Documents, media, backups, disk-style data | Default type, supports all access tiers |
| Append blob | Append-only writes | Log files, telemetry streams | No tiering, optimised for sequential append |
| Page blob | Random 512-byte aligned writes | VHD backing and legacy random access | No tiering, maximum size limits apply |
| Tier | Access pattern | Minimum storage duration | Notes |
| --- | --- | --- | --- |
| Hot | Frequent | None | Highest storage cost, lowest access cost |
| Cool | Infrequent | 30 days | Early deletion charge applies |
| Cold | Rare | 90 days | Lower storage cost than cool |
| Archive | Almost never | 180 days | Offline, rehydration takes hours |

```mermaid
quadrantChart
    title Blob access tiers by cost and access latency
    x-axis Lower storage cost --> Higher storage cost
    y-axis Slower access --> Faster access
    quadrant-1 Hot tier
    quadrant-2 Frequent access
    quadrant-3 Archival
    quadrant-4 Infrequent access
    Archive: [0.08, 0.05]
    Cold: [0.25, 0.28]
    Cool: [0.45, 0.45]
    Hot: [0.75, 0.80]
```

**NFS 3.0** support on blob storage allows Linux clients to mount a container directly, which suits large-scale read-heavy analytics over an existing POSIX workload. **SFTP support** exposes a blob container over SSH File Transfer Protocol for partners who can only speak SFTP, and requires a local user with an SSH key pair plus hierarchical namespace enabled.

## Lifecycle management, tags and protection

A lifecycle management policy moves or deletes blobs based on age, last access time, prefixes or blob index tags. Rules are evaluated daily and are scoped per container prefix.

```json
{
  "rules": [
    {
      "enabled": true,
      "name": "tier-then-delete",
      "type": "Lifecycle",
      "definition": {
        "filters": {
          "blobTypes": ["blockBlob"],
          "prefixMatch": ["logs/"],
          "blobIndexMatch": [{"name": "retention", "op": "==", "value": "short"}]
        },
        "actions": {
          "baseBlob": {
            "tierToCool": {"daysAfterModificationGreaterThan": 30},
            "tierToArchive": {"daysAfterModificationGreaterThan": 180},
            "delete": {"daysAfterModificationGreaterThan": 1095}
          },
          "snapshot": {"delete": {"daysAfterCreationGreaterThan": 90}}
        }
      }
    },
    {
      "enabled": true,
      "name": "purge-old-versions",
      "type": "Lifecycle",
      "definition": {
        "filters": {"blobTypes": ["blockBlob"]},
        "actions": {"version": {"delete": {"daysAfterCreationGreaterThan": 30}}}
      }
    }
  ]
}
```

**Blob index tags** are key-value pairs on individual blobs that make it possible to find data by attribute rather than by path, for example `az storage blob list --container-name data --query "[?tags.project=='atlas']"` compared with `--tag-filter` server-side filtering. Tags also drive lifecycle rules, which is how you apply a retention policy to a subset of blobs.

```mermaid
stateDiagram-v2
    [*] --> Live
    Live --> SoftDeleted : Delete or overwrite
    SoftDeleted --> Live : Undelete inside retention window
    SoftDeleted --> Purged : Retention window expires
    Live --> Versioned : Versioning captures previous content
    Versioned --> Live : Promote or copy a version
    Live --> Immutable : Immutability policy applied
    Immutable --> Immutable : Locked policy cannot be revoked
```

Protection layers are additive, and each answers a different question. **Soft delete** answers "I deleted it by mistake" for blobs, containers and file shares. **Versioning** answers "something overwrote my content". **Snapshots** answer "I need a point-in-time read of a single blob". **Point-in-time restore** answers "many blobs were deleted or corrupted at once" by restoring a container to an earlier moment, and it requires versioning, change feed and soft delete. **Immutability policies and legal hold** answer "nobody may modify this, including an administrator", which is the requirement for regulatory retention and the practical defence against ransomware.

> [!IMPORTANT]
> An unlocked immutability policy can be removed by anyone with sufficient rights. Only a **locked** policy is irreversible, and a legal hold cannot be removed until it is cleared. Test the retention period before locking.

## Azure Files

Azure Files exposes SMB and NFS shares. SMB shares support identity-based authentication so that share permissions can be granted to Microsoft Entra ID identities, either directly through Microsoft Entra Domain Services or Microsoft Entra Kerberos, or through Active Directory Domain Services when the storage account is domain joined. NFS shares authenticate by network and IP rather than by identity.

| Identity source | Clients | Typical scenario | Notes |
| --- | --- | --- | --- |
| On-premises AD DS | Domain joined Windows | Existing domain, hybrid access | Requires domain joining the storage account |
| Microsoft Entra Domain Services | Domain joined Windows | Cloud-only identities needing Kerberos | Managed domain with its own domain controllers |
| Microsoft Entra Kerberos | Entra joined Windows | Cloud-only without domain controllers | No AD DS infrastructure required |

**Azure File Sync** turns a Windows Server into a cache in front of an Azure file share, with cloud tiering keeping only recently used data on the local volume. This is the standard pattern for branch offices and for migrating file servers without a big-bang cutover.

```mermaid
flowchart LR
    subgraph AZ["Azure"]
        FS["Azure file share"]
        SA["Storage Sync Service"]
    end
    SRV1["Windows Server agent in datacenter"]
    SRV2["Windows Server agent in branch office"]
    SA --> FS
    SA <-->|"Sync group"| SRV1
    SA <-->|"Sync group"| SRV2
    FS -->|"Cloud tiering"| SRV1
```

Azure File Sync has hard requirements: the server must be a supported Windows Server version, only one sync endpoint per server can exist per volume, and the cloud tiering policy determines what remains local. Plan the cache size from the working set, not from the total share size.

## Encryption

```mermaid
mindmap
  root((Storage encryption))
    n1["Server side: always on SSE"]
    n2["Platform or customer managed keys"]
    n3["Infrastructure double encryption"]
    n4["Client side: encrypt before upload"]
    n5["Transport: minimum TLS version"]
```

Server-side encryption is always enabled and cannot be turned off. Premium performance tiers and some older configurations support **infrastructure encryption**, which adds a second encryption layer with platform-managed or customer-managed keys; it must be set at account creation or by recreating the account. **Customer-managed keys** place the key in Azure Key Vault or Managed HSM and give you revocation control, at the cost of an operational dependency: if the key becomes unusable, data becomes inaccessible.

## Sharing data: SAS versus identity

```mermaid
sequenceDiagram
    participant APP as Application with managed identity
    participant ENTRA as Microsoft Entra ID
    participant ST as Azure Storage
    participant CL as Client
    APP->>ENTRA: Request token for storage scope
    ENTRA-->>APP: Access token
    APP->>ST: Request user delegation key
    ST-->>APP: Delegation key valid up to seven days
    APP->>CL: Hand out short lived SAS URL
    CL->>ST: Upload or download using SAS
    Note over CL,ST: Revocable by expiry or role removal
```

| SAS type | Secured by | Scope | Revocation | Risk |
| --- | --- | --- | --- | --- |
| Account SAS | Account key | Any service in the account | Rotate the account key | Broad; a leak affects multiple services |
| Service SAS with account key | Account key | One service | Rotate the account key | Medium; still tied to a shared key |
| Service SAS with stored access policy | Account key plus policy | One service | Delete or edit the policy | Medium, but revocable without rotation |
| User delegation SAS | Microsoft Entra ID credentials | One service | Token expiry, key rotation, role removal | Lowest; no account key involved |

> [!CAUTION]
> A SAS is a bearer credential. Anyone holding the URL has the permissions it encodes until it expires. Always set the shortest practical expiry, scope to a single blob or prefix where possible, and prefer user delegation SAS so no account key is involved.

## Networking and performance

```mermaid
flowchart TD
    A["Who must reach the account"] --> B{"Only Azure workloads in your VNet"}
    B -->|Yes| C["Private endpoint plus private DNS zone"]
    B -->|No| D{"Only specific public ranges"}
    D -->|Yes| E["Selected networks with firewall rules"]
    D -->|No| F{"Trusted Microsoft services only"}
    F -->|Yes| G["Allow trusted services and default to deny"]
    F -->|No| H["Public access with identity based authorization"]
```

Storage accounts can be reached from all networks, from selected VNets and public ranges, or only through private endpoints; public access can also be disabled entirely. Authentication and network access are independent controls: disabling shared key access forces every client to use Microsoft Entra ID, which is the recommended end state. Managed disks burst above their baseline IOPS for short periods on smaller Premium SSD, Standard SSD and Standard HDD sizes, which absorbs boot storms and backup scans but not sustained demand. Performance guidance: scale to the account limits rather than fighting them, use Premium block blob or Premium file shares for low latency, keep clients in the same region as the account to avoid egress charges, batch small uploads, use parallelism in AzCopy, and remember that Archive tier rehydration is measured in hours and is not suitable for interactive restore.

| Tool | Best for | Notes |
| --- | --- | --- |
| AzCopy | Scripted bulk transfer and sync | Parallel, resumable, supports SAS and identity |
| Azure Storage Explorer | Interactive browsing and one-off operations | Desktop tool, useful for ad hoc investigation |
| Azure Data Box | Terabytes to petabytes with limited bandwidth | Physical shipping, encrypted at rest in transit |

## Hands-on lab: Protect, tier and privatise a storage account

```bash
export RG=rg-storage-lab
export SA=stcontoso<uniquename>
az group create --name $RG --location swedencentral
az storage account create --resource-group $RG --name $SA --sku Standard_ZRS \
  --kind StorageV2 --min-tls-version TLS1_2 --allow-blob-public-access false \
  --allow-shared-key-access false
```

**What just happened:** a zone-redundant general-purpose v2 account exists with public blob access disabled and shared key access disabled, so every client must use Microsoft Entra ID. Expect `"allowSharedKeyAccess": false` from `az storage account show`.

```bash
az storage container create --account-name $SA --name data --auth-mode login
az storage blob upload --account-name $SA --name report.csv \
  --container-name data --file ./report.csv --auth-mode login --tier Cool
az storage blob tag set --account-name $SA --container-name data --name report.csv \
  --tags project=atlas retention=short --auth-mode login
```

**What just happened:** the container and blob were created using your Entra ID identity with no key or connection string, the blob starts in the Cool tier, and index tags were attached so lifecycle rules and tag filters can find it.

```bash
az storage account blob-service-properties update --resource-group $RG \
  --account-name $SA --enable-versioning true --enable-delete-retention true \
  --delete-retention-days 14 --enable-container-delete-retention true \
  --container-delete-retention-days 14
az storage account update --resource-group $RG --name $SA \
  --default-action Deny --bypass AzureServices
az storage account lifecycle-management-policy create --resource-group $RG \
  --account-name $SA --policy @lifecycle.json
```

**What just happened:** versioning and soft delete now protect content for 14 days, the firewall default is deny with trusted services allowed, and the lifecycle policy from `lifecycle.json` governs tiering. Confirm with `az storage account blob-service-properties show`, then remove everything with `az group delete --name $RG --yes --no-wait`.

## Best practices

| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Disable shared key access | Removes a static credential that grants full account access | Set `--allow-shared-key-access false` and use Entra ID |
| Enable soft delete and versioning together | Recovers from deletion and overwrite | Enable both with a retention period matching policy |
| Use user delegation SAS | Avoids distributing an account key | Request the delegation key with a managed identity |
| Prefer private endpoints for PaaS access | Removes the public data path | Create the endpoint and link private DNS |
| Tier data with lifecycle policies | Manual tiering is forgotten and expensive | Automate with JSON policies and index tags |
| Lock immutability only after testing | A locked policy cannot be undone | Validate the retention window, then lock |
| Monitor capacity and transactions | Storage cost is throughput plus capacity | Enable Azure Monitor metrics and alert on growth |

## Common pitfalls

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `AuthorizationPermissionMismatch` on upload | Identity lacks a data-plane role | Assign Storage Blob Data Contributor at the right scope |
| Restore from archive takes many hours | Archive rehydration is background | Use Cool for anything needing fast restore |
| Share cannot be accessed after domain change | Kerberos keytab or identity configuration stale | Reconfigure identity-based authentication |
| File Sync server stops syncing | Agent version or sync endpoint limit reached | Update the agent and review sync group health |
| Private endpoint configured but traffic still public | DNS still resolves the public name | Link the private DNS zone to the VNet |
| Unexpected early deletion charges | Blob tiered out before the minimum duration | Align lifecycle rules with minimum storage durations |

## Knowledge check

1. **Q:** Which blob type supports random writes within the object? **A:** Page blob. Block blobs are written in blocks and append blobs are append-only.
2. **Q:** What is required for point-in-time restore on blob storage? **A:** Versioning, change feed and soft delete enabled on the account.
3. **Q:** Why is user delegation SAS the safest option? **A:** It is backed by Microsoft Entra ID credentials rather than an account key, and it can be scoped and time-limited from a delegation key.
4. **Q:** What does Azure File Sync add to an Azure file share? **A:** A Windows Server cache with cloud tiering, giving local performance and low-latency access with centralised storage.
5. **Q:** How does infrastructure encryption differ from default encryption? **A:** It applies a second encryption layer at the infrastructure level, which must be enabled when the account is created.

## Further reading

- [Azure Storage documentation](https://learn.microsoft.com/azure/storage/)
- [Blob access tiers](https://learn.microsoft.com/azure/storage/blobs/access-tiers-overview)
- [Optimise costs with lifecycle management](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview)
- [Azure Files identity-based authentication](https://learn.microsoft.com/azure/storage/files/storage-files-active-directory-overview)

## Next steps

- [Next: Azure databases and data services](./06-azure-databases-and-data-services.md)
