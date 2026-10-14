# Data Platform and Analytics

> Choose the right Azure analytics platform, structure storage for cost and performance, and govern the data end to end.

Data platforms fail for organisational reasons more often than technical ones: duplicated ingestion, unclear ownership, unbounded storage growth and security that depends on people remembering rules. This module covers the architecture patterns that shape modern Azure analytics, the medallion layering that most teams converge on, where Microsoft Fabric, Azure Synapse Analytics and Azure Databricks each fit, and the governance, security and cost controls that keep a lakehouse affordable and auditable.

## Learning objectives
- Select between lakehouse, warehouse, data mesh and the lambda or kappa streaming patterns for a given analytical requirement.
- Place Microsoft Fabric, Azure Synapse Analytics and Azure Databricks correctly, and know when each is the pragmatic choice.
- Implement a medallion architecture with reliable bronze ingestion, conformed silver models and gold marts for consumption.
- Build parameterised, promotable pipelines with Azure Data Factory or Fabric data pipelines, and design the right integration runtime topology.
- Engineer Delta Lake and ADLS Gen2 layouts for performance and cost, including file sizing, partitioning, compaction and retention.
- Apply governance and security controls with Microsoft Purview, dynamic data masking, row-level security and column encryption.

## Prerequisites
- [Module 6: Azure databases and data services](../02-intermediate/06-azure-databases-and-data-services.md) for the transactional database choices that feed an analytical platform.
- [Module 5: Azure DevOps and CI/CD at scale](./05-devops-and-cicd-at-scale.md) for promoting pipelines and notebooks through environments with reviewable diffs.
- [Module 6: Advanced security architecture](./06-advanced-security-architecture.md) for classification, key management and private networking around data stores.
- [Module 4: Serverless and event-driven architecture](./04-serverless-and-event-driven-architecture.md) for Event Hubs concepts used by the streaming path.
- Familiarity with SQL, one data programming language such as Python, and the economics of cloud storage and compute separate billing.

## Choosing a data architecture pattern
The pattern determines who owns data, how it is transformed, and how many copies exist. Most enterprises end up with a lakehouse as the substrate, a mesh-style operating model for ownership, and a mix of batch and streaming ingestion.

```mermaid
flowchart TD
    A["Analytical requirement"] --> B{"Structured BI with strict governance on curated data?"}
    B -->|Yes| C["Warehouse or lakehouse with a semantic layer"]
    B -->|No| D{"Unstructured or semi-structured data at scale?"}
    D -->|Yes| E["Lakehouse with open table formats"]
    D -->|No| F{"Do domain teams own their pipelines from ingestion to serving?"}
    F -->|Yes| G["Data mesh with federated governance and data products"]
    F -->|No| H["Central platform team with a lakehouse and shared standards"]
    C --> I["Batch or micro-batch transformation"]
    E --> J{"Sub-second latency required?"}
    J -->|Yes| K["Kappa: streaming only with replayable log"]
    J -->|No| L["Lambda: streaming path plus batch reconciliation"]
```

| Pattern | Strength | Cost of getting it wrong |
| --- | --- | --- |
| Data warehouse | Strong consistency, mature SQL tooling, easy BI | Expensive at petabyte scale, rigid for semi-structured data |
| Lakehouse | One copy for BI and machine learning, open formats | Requires discipline in table maintenance and catalogue hygiene |
| Data mesh | Scales ownership with domains | Without standards it becomes many incompatible silos |
| Lambda | Streaming speed plus batch correctness | Two code paths drift and produce different numbers |
| Kappa | One streaming path for everything | Requires reliable retention and replay, harder for complex batch joins |

## Medallion layering
The medallion pattern separates raw ingestion from conformed and consumption-ready data, which creates a place for both engineers and analysts to work without corrupting each other's inputs.

```mermaid
flowchart LR
    SRC1["Operational databases"] --> B["Bronze: raw immutable landing zone"]
    SRC2["Event Hubs streams"] --> B
    SRC3["Files and partner extracts"] --> B
    B --> S["Silver: cleaned, conformed and deduplicated"]
    S --> G1["Gold: dimensional marts for BI"]
    S --> G2["Gold: feature tables for machine learning"]
    G1 --> SEM["Semantic model with Direct Lake or import"]
    G2 --> ML["Training and scoring pipelines"]
    SEM --> RPT["Reports and dashboards"]
    B --> GOV["Microsoft Purview catalog and lineage"]
    S --> GOV
    G1 --> GOV
```

Bronze tables should be append-only and schema-tolerant, retaining the source payload for replay. Silver applies typing, deduplication, conformance and slowly changing dimensions. Gold holds purpose-built marts, and nothing downstream reads bronze directly. Publish data contracts per source so schema changes are detected in the pipeline rather than discovered in a broken report.

## Fabric, Synapse and Databricks
Microsoft Fabric is a software-as-a-service analytics platform built on OneLake, with lakehouses, warehouses, KQL databases, data pipelines, notebooks, semantic models and Direct Lake reporting in one capacity-based model. Azure Synapse Analytics remains appropriate for existing estates with dedicated SQL pools, serverless SQL and Spark, particularly where investments and skills already exist. Azure Databricks remains the strongest option for advanced Spark engineering, large-scale machine learning and Unity Catalog governance across clouds.

| Dimension | Microsoft Fabric | Azure Synapse Analytics | Azure Databricks |
| --- | --- | --- | --- |
| Model | SaaS on OneLake with capacity units | PaaS workspace with pools and pipelines | Managed Spark platform with workspaces |
| Storage | OneLake with shortcuts to ADLS Gen2 and external sources | ADLS Gen2 with dedicated and serverless engines | ADLS Gen2 or external locations via Unity Catalog |
| Best fit | BI-centric lakehouse, short time to value, Power BI integration | Existing Synapse estates, mixed SQL and Spark workloads | Heavy data engineering, machine learning, multi-cloud |
| Governance | Purview and OneLake security built in | Purview plus workspace-level controls | Unity Catalog with fine-grained grants |
| Cost driver | Capacity units, with smoothing and bursting | DWU or cDWU per pool and Spark vCore hours | DBUs by cluster size and runtime |

```mermaid
flowchart TD
    OL["OneLake with shortcuts and mirrored databases"]
    OL --> LH["Lakehouse with Delta tables and notebooks"]
    OL --> WH["Warehouse with T-SQL and cross-database queries"]
    OL --> KQL["KQL database for time series and logs"]
    LH --> PIPE["Data pipelines orchestrating copy and notebooks"]
    WH --> SM["Semantic models with Direct Lake mode"]
    PIPE --> SM
    KQL --> RT["Real time dashboards"]
    SM --> RPT["Power BI reports and apps"]
    EXT["Azure Databricks workspace"] --> OL
    SYN["Synapse dedicated SQL and Spark pools"] --> OL
```

```mermaid
quadrantChart
    title Analytics platform fit
    x-axis Time to first production insight low --> Time to first production insight high
    y-axis Engineering control low --> Engineering control high
    quadrant-1 High control and slower start
    quadrant-2 High control and fast start
    quadrant-3 Lower control and fast start
    quadrant-4 Lower control and slower start
    "Microsoft Fabric": [0.3, 0.45]
    "Azure Databricks": [0.7, 0.9]
    "Azure Synapse Analytics": [0.8, 0.6]
    "Fabric KQL database": [0.25, 0.35]
```

## Pipelines and integration runtimes
Azure Data Factory and Fabric data pipelines share a lineage; both provide copy activities, orchestration, parameterisation and mapping data flows that run on managed Spark. Choose the integration runtime deliberately, because it determines network path, cost and throughput.

| Runtime | Use case | Considerations |
| --- | --- | --- |
| Azure integration runtime | Cloud-to-cloud movement with managed virtual network | Autoscale, private endpoints through managed virtual network |
| Self-hosted integration runtime | On-premises sources or destinations | Installed on a VM you patch, needs high availability nodes |
| SSIS integration runtime | Lifting existing SSIS packages | Cluster startup time and cost |
| Airflow and notebook orchestration | Complex dependency graphs with code | Fabric supports Apache Airflow jobs, Databricks uses Workflows |

Parameterise everything: connection names, file paths, watermarks and schedule windows come from parameters or global parameters, never from hardcoded literals. Promote pipelines by deploying ARM templates for Data Factory or by using Git integration and deployment pipelines for Fabric, and keep environment configuration in the deployment, not in the pipeline definition.

```mermaid
flowchart LR
    DEV["Development workspace"] -->|commit and pull request| REPO["Git repository with pipeline artefacts"]
    REPO -->|build with npm or ARM export| ART["Versioned artefact"]
    ART --> TEST["Test workspace deployment"]
    TEST --> GATE["Approval and data quality checks"]
    GATE --> PROD["Production workspace or factory"]
    PROD --> MON["Pipeline runs, alerts and lineage in Purview"]
    MON -->|failure| ONCALL["On-call notification and rerun playbook"]
```

## Streaming with Event Hubs, Stream Analytics and Spark
The streaming path exists to reduce time to insight and to feed operational systems. Whatever engine you choose, keep the event contract versioned and the processing logic testable.

```mermaid
sequenceDiagram
    participant Prod as Producer applications
    participant EH as Event Hubs with partitions
    participant SA as Stream Analytics job
    participant ADLS as Bronze Delta table
    participant Silver as Silver enrichment job
    participant Sink as Serving layer
    Prod->>EH: Publish CloudEvents payload with partition key
    EH-->>SA: Deliver ordered events per partition
    SA->>ADLS: Write micro-batches with watermarks
    SA->>Sink: Emit aggregates for real time dashboards
    ADLS->>Silver: Structured streaming deduplication and conformance
    Silver->>Sink: Publish gold metrics and anomaly signals
    Note over EH,Sink: Late arriving events are handled with watermark tolerance
```

Design notes that matter in production: choose partition keys that spread load and match the natural ordering unit, size streaming units or capacity from throughput measurements rather than default settings, tolerate late events explicitly with watermark windows, and use Delta Lake so the bronze landing zone is queryable and replayable.

## Storage layout, performance and cost
- **Layout.** Organise ADLS Gen2 with one container per zone, then domain, entity and date partitions. Keep the hierarchy shallow, and never encode high-cardinality values such as a full timestamp in the path.
- **File sizing.** Target files between a few hundred megabytes and one gigabyte for analytical reads. Small files cost more than the data they hold because of per-file overhead.
- **Compaction and retention.** Run `OPTIMIZE` (or equivalent compaction) on Delta tables on a schedule, use `VACUUM` with a retention window that satisfies both compliance and reader concurrency, and never set retention below the default without understanding time travel dependencies.
- **Partitioning.** Partition on columns used in filters with moderate cardinality, not on every column. Over-partitioning creates small files and slow metadata operations.
- **Cost.** Fabric capacity units smooth and burst, Synapse charges per DWU-hour whether or not queries run unless you pause, and Databricks charges DBUs for cluster uptime including idle time. Set autostop aggressively and review idle capacity weekly.

```sql
-- Row-level security predicate for a regional analyst role
CREATE FUNCTION security.fn_region_filter(@region AS sysname)
RETURNS TABLE
WITH SCHEMABINDING
AS
RETURN SELECT 1 AS allowed
WHERE @region = CAST(SESSION_CONTEXT(N'region') AS sysname)
   OR IS_MEMBER('contoso-data-admins') = 1;

CREATE SECURITY POLICY security.region_policy
ADD FILTER PREDICATE security.fn_region_filter(region) ON dbo.fact_sales
WITH (STATE = ON);

-- Mask the customer identifier for anyone outside the data admins group
ALTER TABLE dbo.dim_customer
ALTER COLUMN national_id ADD MASKED WITH (FUNCTION = 'partial(0,"XXX-XX-",4)');
```

```kusto
// Detect ingestion gaps in the eventhouse before reporting is affected
EventHubRaw
| where ingestion_time() > ago(6h)
| summarize Events = count(), LastEvent = max(TimeGenerated) by bin(TimeGenerated, 15m)
| where Events == 0
| order by TimeGenerated desc
```

## Governance, quality and security
- **Catalogue and lineage.** Register sources in Microsoft Purview to get classification, lineage and impact analysis; without lineage, an upstream schema change becomes an unplanned outage.
- **Classification.** Apply sensitivity labels and automatic classification so that protection follows the data rather than the storage location.
- **Access control.** Grant at the narrowest level the platform supports: Unity Catalog grants for Databricks, workspace and item permissions plus OneLake security in Fabric, and database roles with RLS predicates in the warehouse.
- **Data quality.** Implement expectations in pipelines, quarantine failing rows rather than dropping them, and publish quality metrics as a monitored signal with an owner.
- **Privacy.** Separate direct identifiers from behavioural data, apply masking and encryption, and keep deletion workflows that satisfy data subject requests across every copy.
- **Secrets.** Reach storage and databases with managed identities from Fabric, Synapse and Databricks; keep credentials in Key Vault and avoid connection strings with embedded keys.

```mermaid
erDiagram
    DIM_CUSTOMER ||--o{ FACT_SALES : places
    DIM_PRODUCT ||--o{ FACT_SALES : contains
    DIM_DATE ||--o{ FACT_SALES : covers
    DIM_CUSTOMER {
        string customer_key PK
        string segment
        string region
    }
    DIM_PRODUCT {
        string product_key PK
        string category
    }
    DIM_DATE {
        date date_key PK
        int fiscal_period
    }
    FACT_SALES {
        string sales_key PK
        string customer_key FK
        string product_key FK
        date date_key FK
        decimal net_amount
        int quantity
    }
```

## Hands-on lab: a medallion lakehouse with governed access
Build a small end-to-end path from a source system to a governed gold mart.

**Phase 1 — Provision and land.** Create a Fabric capacity or Databricks workspace plus an ADLS Gen2 account with hierarchical namespace, create bronze, silver and gold containers, and copy a sample CSV into bronze with a Data Factory or Fabric pipeline using a parameterised dataset. Expected outcome: files land in `bronze/domain=orders/ingest_date=<date>/` and the pipeline run is recorded.

**Phase 2 — Conform in silver with a notebook.** Read bronze with Spark, enforce an explicit schema, deduplicate on the business key, type the columns, and write a Delta table partitioned by order month. Expected outcome: the silver table has one row per business key and a Delta log with a version history.

**Phase 3 — Publish gold and a semantic model.** Aggregate silver into a dimensional model, then expose it through a semantic model in Direct Lake mode. Expected outcome: a report refreshes without importing the data.

**Phase 4 — Govern.**
```bash
az purview account create --name purview-contoso --resource-group rg-contoso-data --location westeurope
az role assignment create --assignee-object-id "<managed-identity-principal-id>" --assignee-principal-type ServicePrincipal \
  --role "Storage Blob Data Contributor" --scope "/subscriptions/<subscription-id>/resourceGroups/rg-contoso-data/providers/Microsoft.Storage/storageAccounts/stcontosodata"
```
Register the ADLS account and the workspace in Purview, trigger a scan, and confirm lineage from bronze to the semantic model. Expected outcome: assets are classified and lineage shows the transformation chain.

**Phase 5 — Apply least privilege.** Grant an analyst group read access to the gold layer only, add an RLS predicate restricting rows by region, and mask an identifier column. Expected outcome: the analyst sees only permitted regions and the masked value.

**Phase 6 — Optimise and review cost.** Run table maintenance, compare file sizes before and after, review capacity or cluster utilisation, and set aggressive autostop. Expected outcome: average file size increases and idle compute time falls.

**Phase 7 — Teardown.** Delete the lab resource groups and pause or delete the Fabric capacity to stop billing.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Land raw data immutably | Replay is the recovery path for bad logic | Append-only bronze with the original payload retained |
| Keep one copy of the data | Copies double cost and diverge | Lakehouse tables with shortcuts or virtualisation instead of duplicate exports |
| Publish data contracts | Schema change is the top cause of broken reports | Contract tests in the pipeline that fail the run on drift |
| Right-size files and partitions | Small files dominate query cost | Target hundreds of megabytes per file and partition on filter columns only |
| Automate maintenance | Unmaintained Delta tables degrade silently | Scheduled compaction, vacuum with compliant retention, statistics refresh |
| Govern from day one | Retrofitting lineage and classification is expensive | Purview registration and labels as part of the deployment template |
| Review capacity weekly | Idle analytics capacity is the largest avoidable line item | Autostop, pause schedules, and usage reports per workspace |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Reports disagree between batch and streaming | Two code paths with different logic | Share transformation code, or reconcile in silver with a single conformance layer |
| Query performance degrades over time | Small files and stale statistics | Run compaction, repartition, refresh statistics |
| Unknown data exposure risk | No classification or lineage | Scan sources with Purview and label at ingestion |
| Pipeline fails on schema change | Fragile schema assumptions | Explicit schemas with tolerant bronze ingestion and quarantine tables |
| Capacity throttling at month end | Bursting beyond purchased capacity | Monitor capacity metrics, smooth workloads, or add capacity deliberately |
| Long-running notebook blocks delivery | Monolithic transformation code | Break into layered jobs with idempotent writes and checkpoints |
| Deletion request cannot be honoured | Data copied into multiple unmanaged stores | Maintain a data map from Purview and automate deletion workflows |

## Knowledge check
1. **Q:** Why is bronze append-only?  **A:** It preserves the source payload so transformations can be replayed after a logic fix, which is the cheapest recovery path when a transformation defect is discovered.
2. **Q:** When is a dedicated warehouse still preferable to a lakehouse?  **A:** When workloads are structured, BI-centric, and need strong consistency and mature SQL semantics with predictable performance, and data volume does not punish the storage model.
3. **Q:** What makes Direct Lake different from import mode?  **A:** Direct Lake reads Delta tables in OneLake directly at query time, giving near-import performance without a scheduled refresh that copies the data.
4. **Q:** Why does over-partitioning hurt performance?  **A:** High-cardinality partitioning creates many small files, so query planning and file enumeration overhead outweigh the pruning benefit.
5. **Q:** What is the relationship between a metric in the gold layer and lineage in Purview?  **A:** Lineage traces the metric back through transformations to source assets, which is what makes impact analysis and incident triage possible.

## Further reading
- [Microsoft Fabric documentation](https://learn.microsoft.com/fabric/get-started/microsoft-fabric-overview)
- [Medallion lakehouse architecture](https://learn.microsoft.com/azure/databricks/lakehouse/medallion)
- [Azure Data Factory integration runtimes](https://learn.microsoft.com/azure/data-factory/concepts-integration-runtime)
- [Delta Lake on Azure Databricks](https://learn.microsoft.com/azure/databricks/delta/)
- [Microsoft Purview data governance](https://learn.microsoft.com/purview/purview)
- [Direct Lake mode in Power BI](https://learn.microsoft.com/fabric/get-started/direct-lake-overview)

## Next steps
- [Next: API management and integration](./08-api-management-and-integration.md)
- [Later: AI and machine learning solution architecture](../04-expert/04-ai-and-ml-solution-architecture.md)
