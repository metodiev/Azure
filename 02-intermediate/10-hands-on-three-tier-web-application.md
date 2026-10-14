# Hands-On: Three-Tier Web Application

> Build, secure, monitor and tear down a three-tier application end to end with private networking and managed identity.

This capstone assembles the constructs from the whole intermediate track into one deployment: a segmented virtual network, a web tier, an app tier with VNet integration, a private database, private platform services, centralised monitoring, autoscale, backup and a documented path to a second region. Every step shows the commands, the expected result and what changed in the environment.

## Learning objectives

- Build a segmented VNet with web, app and data subnets plus least-privilege NSG rules.
- Wire App Service to a VNet and a private key store using managed identity instead of secrets.
- Privatise Azure SQL Database and storage access with private endpoints and private DNS.
- Centralise telemetry in Log Analytics with Application Insights, autoscale and alerting.
- Add backup and a second-region recovery path with explicit recovery objectives.
- Review cost drivers and remove every resource when the lab is finished.

## Prerequisites

- Azure CLI 2.60 or later, signed in with `az login` and able to create role assignments.
- Completion of [Azure networking in depth](./04-azure-networking-in-depth.md) and [Identity, RBAC and governance](./07-identity-rbac-and-governance.md), after [the first deployment lab](../01-beginner/10-hands-on-first-azure-deployment.md).

## Request flow

```mermaid
flowchart LR
    U["Browser"] --> FD["Azure Front Door with WAF"]
    FD --> WEB["Web tier: App Service"]
    WEB -->|"Private VNet integration"| API["App tier: API app"]
    API -->|"Private endpoint"| SQL["Azure SQL Database"]
    API -->|"Private endpoint"| SA["Storage account"]
    API -->|"Managed identity"| KV["Azure Key Vault"]
    API --> AI["Application Insights"]
```

Every hop uses a private path or an identity, never a shared secret. Front Door terminates client TLS and applies a web application firewall, while the app tier exposes no public inbound endpoint at all.

## Hands-on lab: Build and operate a three-tier web application

```bash
export RG=rg-3tier-lab LOC=swedencentral VNET=vnet-3tier PLAN=plan-3tier
export WEB=app-web-<uniquename> API=app-api-<uniquename> LAW=law-3tier-<uniquename>
export SQLSRV=sql-3tier-<uniquename> KV=kv-3tier-<uniquename> SA=st3tier<uniquename>
export SID=<subscription-id>
```

### Step 1: Network foundation and segmentation

```bash
az group create --name $RG --location $LOC
az network vnet create -g $RG -n $VNET --address-prefixes 10.0.0.0/16 --subnet-name snet-web --subnet-prefixes 10.0.0.0/24
az network vnet subnet create -g $RG --vnet-name $VNET -n snet-app --address-prefixes 10.0.1.0/24 --delegations Microsoft.Web/serverFarms
az network vnet subnet create -g $RG --vnet-name $VNET -n snet-data --address-prefixes 10.0.2.0/24
az network nsg create -g $RG -n nsg-data --location $LOC
az network nsg rule create -g $RG --nsg-name nsg-data -n allow-app-sql --priority 100 --direction Inbound --access Allow --protocol Tcp --source-address-prefixes 10.0.1.0/24 --destination-port-ranges 1433
az network vnet subnet update -g $RG --vnet-name $VNET -n snet-data --network-security-group nsg-data
```

**What just happened:** three subnets exist and only `snet-app` is delegated to App Service, which VNet integration requires. The data subnet accepts SQL traffic from the app subnet only. Expect `delegations` on `snet-app` to list `Microsoft.Web/serverFarms`.

### Step 2: Identity and secrets

```bash
az keyvault create -g $RG -n $KV --location $LOC --enable-rbac-authorization true --enable-purge-protection true
az identity create -g $RG -n id-app-tier
export MIP=$(az identity show -g $RG -n id-app-tier --query principalId -o tsv)
az role assignment create --assignee-object-id $MIP --assignee-principal-type ServicePrincipal --role "Key Vault Secrets User" --scope $(az keyvault show -n $KV --query id -o tsv)
az keyvault secret set --vault-name $KV -n SqlConnectionString --value "Server=tcp:$SQLSRV.database.windows.net;Database=appdb;Authentication=Active Directory Default;"
```

**What just happened:** the application identity can read secrets and nothing else. The stored connection string uses Entra ID authentication and contains no password. `az role assignment list --assignee $MIP --all -o table` should show exactly one assignment.

```mermaid
sequenceDiagram
    participant API as API app
    participant MI as Managed identity
    participant KV as Azure Key Vault
    participant SQL as Azure SQL Database
    API->>MI: Request token for Key Vault
    MI-->>API: Token with managed identity claims
    API->>KV: Read SqlConnectionString secret
    KV-->>API: Secret value
    API->>MI: Request token for database scope
    MI-->>API: Token for Azure SQL
    API->>SQL: Connect with token and no password
    Note over API,SQL: No credential is stored in application configuration
```

### Step 3: Storage with a private endpoint

```bash
az storage account create -g $RG -n $SA --sku Standard_ZRS --min-tls-version TLS1_2 --allow-shared-key-access false --allow-blob-public-access false
az storage container create --account-name $SA -n appdata --auth-mode login
az network private-endpoint create -g $RG -n pe-blob --vnet-name $VNET --subnet snet-data --private-connection-resource-id $(az storage account show -n $SA --query id -o tsv) --group-id blob --connection-name conn-blob
az network private-dns zone create -g $RG -n privatelink.blob.core.windows.net
az network private-dns link vnet create -g $RG -z privatelink.blob.core.windows.net -n link-blob --virtual-network $VNET --registration-enabled false
```

**What just happened:** shared key access is disabled, so only Entra ID authorises data access, and the endpoint is reachable on a private address inside `snet-data`. The linked zone is what makes the storage name resolve privately.

### Step 4: Azure SQL Database with a private endpoint

```bash
az sql server create -g $RG -n $SQLSRV --location $LOC --enable-public-network false --admin-user sqladmin --admin-password '<password-from-key-vault>'
az sql db create -g $RG --server $SQLSRV -n appdb --service-objective GP_S_Gen5_2 --compute-model Serverless --backup-storage-redundancy Zone
az sql server ad-admin create -g $RG --server $SQLSRV --display-name sql-entra-admin --object-id <entra-group-object-id>
az network private-endpoint create -g $RG -n pe-sql --vnet-name $VNET --subnet snet-data --private-connection-resource-id $(az sql server show -g $RG -n $SQLSRV --query id -o tsv) --group-id sqlServer --connection-name conn-sql
az network private-dns link vnet create -g $RG -z privatelink.database.windows.net -n link-sql --virtual-network $VNET --registration-enabled false
```

**What just happened:** the server has no public endpoint, an Entra ID group administers it, and the private endpoint wrote an A record so the server name resolves to `10.0.2.x` from inside the VNet.

### Step 5: Web and app tiers with VNet integration

```bash
az appservice plan create -g $RG -n $PLAN --sku P0v3 --is-linux --number-of-workers 2
az webapp create -g $RG --plan $PLAN -n $WEB --runtime "NODE|20-lts"
az webapp create -g $RG --plan $PLAN -n $API --runtime "NODE|20-lts"
az webapp vnet-integration add -g $RG -n $API --vnet $VNET --subnet snet-app
az webapp identity assign -g $RG -n $API --identities $(az identity show -g $RG -n id-app-tier --query id -o tsv)
```

**What just happened:** the API app now reaches the private SQL and storage endpoints through the delegated subnet, and it authenticates to Key Vault with the user-assigned identity. `az webapp vnet-integration list -g $RG -n $API` should list `snet-app`.

> [!IMPORTANT]
> VNet integration covers outbound traffic only. Keep the API behind Front Door and access restrictions for inbound control; VNet integration alone does not make an app private.

### Step 6: Observability, autoscale and alerts

```bash
az monitor log-analytics workspace create -g $RG -n $LAW
az monitor app-insights component create -g $RG -a $API --location $LOC --workspace $LAW --application-type web
az webapp config appsettings set -g $RG -n $API --settings ApplicationInsightsConnectionString="$(az monitor app-insights component show -g $RG -a $API --query connectionString -o tsv)"
az monitor autoscale create -g $RG --resource $PLAN --resource-type Microsoft.Web/serverfarms -n autoscale-3tier --min-count 2 --max-count 8 --count 2
az monitor autoscale rule create -g $RG --autoscale-name autoscale-3tier --condition "CpuPercentage > 70 avg 10m" --scale out 1
az monitor app-insights web-test create -g $RG -n probe-api --location $LOC --web-test-kind standard --defined-web-test-name probe-api --url "https://$API.azurewebsites.net/healthz" --frequency 300
```

**What just happened:** application telemetry flows into the same workspace as platform logs, the plan scales out when average CPU exceeds 70 percent, and a synthetic test probes the health endpoint every five minutes from multiple locations.

### Step 7: Backup and a second-region recovery path

```bash
az backup vault create -g $RG -n rsv-3tier --location $LOC
az sql db str-policy set -g $RG --server $SQLSRV -n appdb --retention-days 35 --diffbackup-hours 12
az sql db ltr-policy set -g $RG --server $SQLSRV -n appdb --weekly-retention P4W --monthly-retention P12M --yearly-retention P3Y --week-of-year 1
az sql failover-group create -g $RG --server $SQLSRV -n fog-3tier --partner-server sql-3tier-dr --failover-policy Automatic --grace-period 1
```

**What just happened:** the database now keeps 35 days of point-in-time restore plus weekly, monthly and yearly recovery points, and a secondary server in the partner region receives continuous replication. Applications must connect to the failover group listener, never to either server name.

```mermaid
flowchart LR
    subgraph PRIM["Primary region swedencentral"]
        WEB1["Web and API apps"]
        SQL1["Azure SQL primary"]
    end
    subgraph SEC["Partner region westeurope"]
        WEB2["Standby plan and apps"]
        SQL2["Azure SQL secondary"]
    end
    FD["Front Door health probe"] --> WEB1
    FD -.->|"Failover priority"| WEB2
    WEB1 --> SQL1
    SQL1 -->|"Asynchronous replication"| SQL2
    LSN["Failover group listener"] --> SQL1
    LSN -.->|"Automatic failover"| SQL2
```

Record the observable replication lag as the RPO and the measured failover duration as the RTO. Until a test failover has been run, both numbers are assumptions rather than objectives.

### Step 8: Cost review and full teardown

The dominant costs are the App Service plan, which bills for every running worker, the Azure SQL database and the private endpoints, which bill hourly each. Front Door, Log Analytics ingestion and the Backup vault add smaller recurring amounts.

```mermaid
pie showData
    title Illustrative cost split for the lab
    "App Service plan workers" : 42
    "Azure SQL Database" : 28
    "Private endpoints" : 12
    "Log Analytics and Application Insights" : 10
    "Front Door with WAF" : 5
    "Backup vault and storage" : 3
```

> [!WARNING]
> Plan capacity and private endpoints keep billing even when nothing is deployed to them. Scale the plan to its minimum, let serverless databases auto-pause, and delete the lab when the exercise ends. Always confirm current figures on the Microsoft pricing pages for your region and currency.

```bash
az sql failover-group delete -g $RG --server $SQLSRV -n fog-3tier
az group delete --name $RG --yes --no-wait
az group list --query "[?starts_with(name, 'rg-3tier')].name" -o table
```

**What just happened:** the failover group was deleted first because the partner server would otherwise block removal, and group deletion is asynchronous. The final query should return an empty list within a few minutes.

### What was built

```mermaid
flowchart TD
    subgraph VNET["VNet vnet-3tier 10.0.0.0/16"]
        subgraph SNW["snet-web 10.0.0.0/24"]
            FE["App Service web tier"]
        end
        subgraph SNA["snet-app 10.0.1.0/24 delegated"]
            APIT["App Service API tier"]
        end
        subgraph SND["snet-data 10.0.2.0/24 with NSG"]
            PESQL["Private endpoint to Azure SQL"]
            PEBL["Private endpoint to storage"]
        end
    end
    FD["Front Door plus WAF"] --> FE
    FE --> APIT
    APIT --> PESQL
    APIT --> PEBL
    APIT -.->|"Managed identity"| KV["Azure Key Vault"]
    APIT --> LAW["Log Analytics and Application Insights"]
    LAW --> ALERTS["Alerts and action group"]
```

### Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| API returns 500 when reading the database | Private DNS zone not linked, so the public name resolves | Link `privatelink.database.windows.net` and flush client DNS |
| VNet integration fails to add | Subnet already delegated, or too small for integration | Use a dedicated `/24` delegated to `Microsoft.Web/serverFarms` |
| Key Vault access denied from the API | Role assigned to the wrong principal or scope | Assign `Key Vault Secrets User` on the vault to the user-assigned identity |
| Storage calls fail with `AuthorizationFailure` | Shared key disabled and the identity has no data role | Grant `Storage Blob Data Contributor` at container scope |
| Private endpoint stays in `Pending` | Wrong resource ID or group ID | Inspect with `az network private-endpoint show` and recreate |
| Alerts never fire during a test | Wrong signal or scope, or a long evaluation window | Simulate the metric and shorten the window |
| Failover group deletion fails | Partner server lives in another resource group | Delete the failover group before the partner server |
| Cost continues after teardown | Plan or endpoints left in another resource group or region | Inventory with `az resource list` and check every region |

## Best practices

| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Keep the data subnet private and narrow | Limits lateral movement if a tier is compromised | Private endpoints plus NSG rules that allow only the app subnet |
| Use managed identity end to end | Removes secrets from configuration and pipelines | User-assigned identity with scoped data-plane roles |
| Centralise telemetry in one workspace | Cross-tier investigation needs a single store | Point platform diagnostics and app telemetry at the same workspace |
| Scale on impact signals | CPU alone may not reflect user-visible pain | Combine CPU with error rate and request latency |
| Prove recovery with drills | Untested objectives are assumptions | Restore the database and fail over on a schedule |
| Delete labs completely | Forgotten resources are the most common wasted spend | Track one resource group per lab and verify with a query |

## Common pitfalls

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Works from a jumpbox but not from App Service | Outbound traffic needs VNet integration on the app | Add integration to the app, not only to the subnet |
| Private endpoint works by IP but not by name | Missing private DNS zone or A record | Create the zone, the record and the VNet link |
| Test failover disrupts production | Failover used the production network | Fail over into an isolated test VNet with no peering |
| Alerts are muted a week after rollout | Host-level alerts without tuning | Alert on symptoms and suppress during windows |
| Restore exceeds the documented RTO | RTO was assumed rather than measured | Time a real restore drill and update the objective |

## Knowledge check

1. **Q:** Why must the app subnet be delegated? **A:** Regional VNet integration requires a subnet delegated to `Microsoft.Web/serverFarms` to host the integration.
2. **Q:** Why is the Key Vault connection string safe to store? **A:** It uses Entra ID authentication with no password, so the value itself grants no access without the identity token.
3. **Q:** Which records make a private endpoint resolve correctly? **A:** An A record in the service `privatelink` zone plus a VNet link to every VNet that resolves it.
4. **Q:** What should applications connect to after a failover group is created? **A:** The failover group listener endpoint, never either individual server name.
5. **Q:** Which resources keep billing after the application is idle? **A:** App Service plan workers and private endpoints, plus any provisioned database capacity.

## Further reading

- [App Service VNet integration](https://learn.microsoft.com/azure/app-service/overview-vnet-integration)
- [Azure Private Link and private endpoints](https://learn.microsoft.com/azure/private-link/private-endpoint-overview)
- [Configure Azure SQL Database failover groups](https://learn.microsoft.com/azure/azure-sql/database/failover-group-simple)
- [Use Key Vault references in App Service](https://learn.microsoft.com/azure/app-service/app-service-key-vault-references)
- [Application Insights availability tests](https://learn.microsoft.com/azure/azure-monitor/app/availability-overview)
- [Well-Architected cost optimisation](https://learn.microsoft.com/azure/well-architected/cost-optimization/)

## Next steps

- [Next: Infrastructure as code on Azure](../03-advanced/01-infrastructure-as-code-on-azure.md)
