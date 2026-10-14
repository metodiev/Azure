# Monitoring, Observability and Backup

> Know what your platform is doing, get told when it stops, and be able to recover data and workloads on a measured schedule.

Monitoring and protection answer two different questions: is the system healthy right now, and can I get it back after it is not. This module builds the observability pipeline, then covers Azure Backup and Azure Site Recovery with the recovery objectives that justify their cost.

## Learning objectives

- Describe the Azure Monitor data pipeline from sources to destinations, and query it with KQL.
- Decide between metrics and logs for a given signal, and route platform telemetry with diagnostic settings.
- Instrument applications with Application Insights and enable VM and container insights.
- Choose the right alert type and build action groups that actually resolve incidents.
- Select a Recovery Services vault or Backup vault, and design policies with soft delete and immutability.

## Prerequisites

- [Virtual machines in depth](./01-virtual-machines-in-depth.md) and [cloud computing fundamentals](../01-beginner/01-cloud-computing-fundamentals.md)
- Azure CLI 2.60 or later with the `log-analytics` and `monitor` extensions.

## The Azure Monitor pipeline

```mermaid
flowchart TD
    subgraph SRC["Data sources"]
        VM["VM guest metrics and logs"]
        APP["Application telemetry"]
        PLAT["Platform resource logs"]
        ACT["Activity log and Entra sign-ins"]
    end
    subgraph MON["Azure Monitor"]
        MET["Metrics store"]
        LOG["Log Analytics workspace"]
    end
    subgraph DST["Consumers"]
        ALERT["Alerts and action groups"]
        DASH["Workbooks and dashboards"]
        EXPORT["Continuous export or Event Hubs"]
        ARCH["Archive and long term retention"]
    end
    VM --> MET
    VM --> LOG
    APP --> MET
    APP --> LOG
    PLAT --> LOG
    ACT --> LOG
    MET --> ALERT
    LOG --> ALERT
    MET --> DASH
    LOG --> DASH
    LOG --> EXPORT
    LOG --> ARCH
```

Metrics are numeric, near real time, cheap to store and ideal for alerting and autoscale. Logs are structured records, richer and slower, ideal for investigation and compliance. Choosing wrong is expensive: putting metrics into logs adds ingestion cost and latency, and trying to query logs from the metrics store is impossible.

| Question | Metrics | Logs |
| --- | --- | --- |
| Alert on a threshold fast | Best fit | Possible but slower |
| Correlate across resources | Limited dimensions | Best fit with KQL joins |
| Retention | Short by default | Configurable per table, plus archive tier |
| Cost driver | Time series retained | Data ingested, plus retention |
| Example use | CPU above 80 percent | Which operations failed and for whom |

## Log Analytics and KQL

A Log Analytics workspace is the store and query engine. Design workspace topology deliberately: one central workspace simplifies querying and access control, while per-team workspaces reduce blast radius and cost visibility concerns. Table-level retention and the archive tier let you keep security data for years without paying interactive-retention prices.

```kusto
// Platform failures per resource in the last 24 hours
AzureActivity
| where TimeGenerated > ago(24h)
| where ActivityStatusValue != "Success"
| summarize Failures = count() by ResourceGroup, OperationNameValue, ActivityStatusValue
| take 10
```

```kusto
// Virtual machines that have not reported a heartbeat
Heartbeat
| summarize LastSeen = max(TimeGenerated) by Computer
| where LastSeen < ago(15m)
```

```kusto
// Slowest requests with failure rate, from Application Insights
requests
| where timestamp > ago(6h)
| summarize Total = count(), Failed = countif(success == false), P95 = percentile(duration, 95)
    by name, bin(timestamp, 15m)
| where P95 > 2000
| order by P95 desc
```

```kusto
// Container restarts and out of memory kills by pod
KubePodInventory
| where TimeGenerated > ago(24h)
| summarize Restarts = max(PodRestartCount) by PodName = Name, Namespace
| where Restarts > 3
```

> [!TIP]
> Build alert rules on a saved query, not on an ad hoc one. A saved query with a stable schema is the difference between an alert you trust and one everyone mutes.

## Instrumentation

**Application Insights** is the application performance monitoring component of Azure Monitor. Auto-instrumentation attaches without code changes for supported runtimes, and the SDK adds custom events, dependency tracking and distributed tracing through the W3C trace context. **VM insights** and **Container insights** extend the same pipeline to guest and Kubernetes telemetry through data collection rules. Availability tests issue synthetic requests from multiple locations to detect regional reachability problems that internal telemetry cannot see.

```mermaid
sequenceDiagram
    participant BR as Browser
    participant API as API service
    participant WRK as Worker service
    participant DB as Database
    participant AI as Application Insights
    BR->>API: Request with traceparent header
    API->>WRK: Downstream call with same trace id
    WRK->>DB: Query with dependency tracking
    API-->>BR: Response recorded with duration
    API->>AI: Traces and dependencies
    WRK->>AI: Traces and dependencies
    Note over AI,WRK: One transaction view across all services
```

## Alerts, actions and visualisation

| Alert type | Signal source | Typical use |
| --- | --- | --- |
| Metric alert | Platform or guest metrics | CPU, memory, queue length thresholds |
| Log search alert | Log Analytics query | Composite conditions across resources |
| Activity log alert | Control-plane events | Service health, resource deletion, policy changes |
| Smart detection | Application Insights anomalies | Abnormal failure-rate or latency patterns |

Action groups are reusable notification and automation endpoints: email, SMS, voice, push, webhook, Logic Apps, Functions, Automation runbooks and ITSM connectors. Suppress noise with action rules, and set alert processing rules to route during maintenance windows rather than disabling alerts permanently. **Workbooks** combine text, queries, metrics and parameters into interactive reports, and Azure dashboards pin those visualisations for operations rooms.

## Azure Backup

```mermaid
flowchart TD
    A["What must be protected"] --> B{"Azure native resource"}
    B -->|"VM, SQL, files, disks"| C["Recovery Services vault"]
    B -->|"Blobs, disks, PostgreSQL"| D["Backup vault"]
    B -->|No, on premises| F["MARS, DPM or MABS agent"]
    C --> H["Backup policy: schedule plus retention"]
    F --> H
    H --> I["Soft delete and immutability"]
```

| Aspect | Recovery Services vault | Backup vault |
| --- | --- | --- |
| Primary targets | Azure VMs, SQL in VM, Azure Files, SAP HANA, on-premises agents | Blobs, managed disks, PostgreSQL Flexible Server, AKS, Elastic SAN |
| Policy granularity | Hourly to yearly, long retention | Similar schedule and retention options |
| Operational notes | The general purpose vault | Newer datastore for blob and disk protection |

Policy design matters more than vault choice: define the backup schedule, the retention for daily, weekly, monthly and yearly points, and the instant-restore snapshot retention. **Soft delete** keeps deleted backup data recoverable for a period, and **immutability** prevents any user, including an administrator, from deleting or altering recovery points before their expiry. Immutability is the control that makes a backup estate ransomware resistant; without it, an attacker with sufficient rights can destroy both the data and its backups.

> [!IMPORTANT]
> Test restore, not just backup. A successful job is evidence that data was written, not that it can be recovered. Schedule periodic restore drills and record the measured time to restore.

## Azure Site Recovery

Azure Site Recovery (ASR) replicates workloads to a secondary region or to Azure and orchestrates failover. Replication is continuous and asynchronous, with a recovery point objective measured in seconds to minutes depending on the change rate; the RTO depends on how long the failover and application start-up take. Always run **test failover** into an isolated network: it validates the recovery plan without affecting production or replication.

```mermaid
stateDiagram-v2
    [*] --> Enabled
    Enabled --> InitialReplication : Replication policy applied
    InitialReplication --> Protected : Initial sync complete
    Protected --> TestFailover : Test failover into isolated VNet
    TestFailover --> Protected : Cleanup test failover
    Protected --> FailingOver : Unplanned or planned failover
    FailingOver --> FailedOver : Workload started in target region
    FailedOver --> Reprotecting : Reprotect for failback
    Reprotecting --> Protected : Reverse replication established
```

## HA, backup and DR

```mermaid
flowchart TD
    Q["What failure are you covering"] --> A{"Component failure with no data loss"}
    A -->|Yes| HA["High availability: zones, replicas, autoscale"]
    A -->|No| B{"Accidental deletion or corruption"}
    B -->|Yes| BK["Backup: point in time recovery of data"]
    B -->|No| C{"Whole region or site unavailable"}
    C -->|Yes| DR["Disaster recovery: replicated workload in another region"]
```

```mermaid
quadrantChart
    title Protection options by recovery objectives
    x-axis Longer RTO --> Shorter RTO
    y-axis More data loss --> Less data loss
    quadrant-1 Active active
    quadrant-2 Hot standby
    quadrant-3 Backup and restore
    quadrant-4 Pilot light
    Backup and restore: [0.15, 0.15]
    Site Recovery failover: [0.70, 0.75]
    Active active: [0.92, 0.95]
```

## Hands-on lab: Workspace, alert and a protected VM

```bash
export RG=rg-monitor-lab
export LAW=law-lab-<uniquename>
az group create --name $RG --location swedencentral
az monitor log-analytics workspace create --resource-group $RG --workspace-name $LAW \
  --retention-time 30 --sku PerGB2018
```

**What just happened:** a workspace exists with 30 days of interactive retention. The `customerId` is the workspace identifier used by agents and SDKs; it is not a secret, but the shared key is.

```bash
VM_ID=$(az vm show --resource-group rg-vm-in-depth --name vm-web --query id -o tsv)
az monitor diagnostic-settings create --name send-to-law \
  --resource $VM_ID \
  --workspace $LAW \
  --metrics '[{"category":"AllMetrics","enabled":true}]' \
  --logs '[{"category":"Administrative","enabled":true}]'
az monitor metrics alert create --resource-group $RG --name alert-cpu-high \
  --scopes $VM_ID --condition "avg Percentage CPU > 85" --window-size 5m \
  --evaluation-frequency 1m --severity 2 \
  --action-group /subscriptions/<subscription-id>/resourceGroups/$RG/providers/microsoft.insights/actionGroups/ag-ops
```

**What just happened:** platform metrics and the administrative log now flow to the workspace, and a metric alert fires when average CPU exceeds 85 percent over five minutes. With an action group attached, the alert notifies or automates.

```bash
az backup vault create --resource-group $RG --name rsv-lab --location swedencentral
az backup policy create --resource-group $RG --vault-name rsv-lab \
  --name policy-daily --policy @backup-policy.json
az backup protection enable-for-vm --resource-group $RG --vault-name rsv-lab \
  --vm $VM_ID --policy-name policy-daily
az backup protection backup-now --resource-group $RG --vault-name rsv-lab \
  --container-name iaasvmcontainerv2 --item-name vm-web --retain-until 30-12-2026
```

**What just happened:** a Recovery Services vault with a daily policy is protecting the VM, and an on-demand recovery point was created with an explicit expiry. Verify with `az backup job list --resource-group $RG --vault-name rsv-lab -o table`, then tear down with `az group delete --name $RG --yes --no-wait`.

## Best practices

| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Send platform logs through diagnostic settings | Without them, investigations have no evidence | Create settings per resource to the central workspace |
| Alert on symptoms users feel | Host CPU alerts do not reflect impact | Alert on latency, error rate and availability |
| Use action groups with escalation | A single email is not an incident process | Route severity 1 to on-call, add an automation hook |
| Enable soft delete and immutability | Ransomware targets backups first | Enable both on every vault and policy |

## Common pitfalls

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| No data in the workspace from a resource | Diagnostic setting missing, or wrong workspace | Create the setting and verify with a KQL count |
| Metrics exist but no logs | Only metrics were enabled | Add the log categories you need |
| Alert storms during maintenance | No alert processing rule | Add a suppression rule for the window |
| Duplicate log rows | Multiple agents or double collection rules | Consolidate collection rules and remove legacy agents |
| Recovery points deleted unexpectedly | Soft delete disabled or immutability not enabled | Enable soft delete and lock the policy |
| Application Insights shows gaps | Sampling configured aggressively | Raise sampling or add adaptive sampling review |

## Knowledge check

1. **Q:** When should a signal be a metric rather than a log? **A:** When you need fast threshold comparison or autoscale, because metrics are numeric, near real time and cheaper to retain.
2. **Q:** What does a diagnostic setting do that agent-based collection does not? **A:** It routes platform-level resource logs and metrics without any in-guest agent.
3. **Q:** Which vault protects blobs and managed disks? **A:** A Backup vault. Recovery Services vaults cover VMs, SQL in VM, Azure Files and on-premises agents.
4. **Q:** Why is immutability essential for ransomware resilience? **A:** It prevents deletion or alteration of recovery points even by privileged users, so backups cannot be destroyed before expiry.
5. **Q:** What is the purpose of test failover in Site Recovery? **A:** To validate the recovery plan and start-up in an isolated network without affecting production or replication.
6. **Q:** Which failure does high availability not cover? **A:** Data loss or corruption, and region-wide outages. Those require backup and disaster recovery respectively.

## Further reading

- [Azure Monitor overview](https://learn.microsoft.com/azure/azure-monitor/overview)
- [Azure Monitor alerts overview](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-overview)
- [Azure Backup overview](https://learn.microsoft.com/azure/backup/backup-overview)

## Next steps

- [Next: Resilience, scalability and reliability patterns](./09-resilience-scalability-and-reliability-patterns.md)
