# Hands-On: Your First Azure Deployment

> Deploy a real web application, storage account and monitoring resource from the command line, then remove every trace and verify nothing is left behind.

This module turns the previous nine modules into one continuous exercise. You will sign in, create a resource group, deploy a web app on App Service, store a file in blob storage with a time-limited read-only link, restrict who can reach the app, enable monitoring, inspect the cost, and finally delete the whole resource group and confirm it is gone. Every step shows the command, what you should see, and what actually happened inside Azure.

## Learning objectives
- Verify and use the Azure CLI end to end for a complete workload.
- Create a resource group and deploy an App Service plan and web app.
- Upload a blob and generate a time-limited, read-only shared access signature.
- Apply an access restriction to a web app and explain how it relates to network security groups.
- Enable monitoring and read cost data for the resources you created.
- Delete a resource group and prove that no billable resources remain.

## Prerequisites
- [Module 3: Azure Resource Hierarchy and Governance](./03-azure-resource-hierarchy-and-governance.md) for resource groups, tags and scopes.
- [Module 4: Azure Portal, CLI, PowerShell and Cloud Shell](./04-azure-portal-cli-powershell-cloud-shell.md) for signing in and CLI basics.
- [Module 5: Azure Compute Fundamentals](./05-azure-compute-fundamentals.md), [Module 6: Azure Storage Fundamentals](./06-azure-storage-fundamentals.md) and [Module 7: Azure Networking Fundamentals](./07-azure-networking-fundamentals.md) for the services you will deploy.
- [Module 9: Cost Management and Service Level Agreements](./09-cost-management-and-slas.md) for the cost and support habits used here.
- An Azure subscription where you can create and delete resources, and Azure CLI 2.60 or later.

## What you will build
You will create one resource group containing an App Service plan, a Linux web app, a general-purpose v2 storage account with a private container, an Application Insights component, and one access restriction rule on the web app. Everything sits in a single region so that the lab is cheap and easy to remove.

| Resource | Purpose | Billable |
| --- | --- | --- |
| Resource group `rg-demo-lab` | Lifecycle container for the whole lab | No |
| App Service plan `plan-demo-lab` | Compute behind the web app, B1 Linux | Yes, hourly |
| Web app `app-demo-lab-<unique>` | Hosts the web application | Included in the plan |
| Storage account `stdemolab<unique>` | Holds a blob you will share with a SAS | Yes, small |
| Application Insights `appi-demo-lab` | Request and dependency telemetry | Yes, per gigabyte ingested |

```mermaid
flowchart LR
    U["Your browser"] --> AR["App Service access restriction"]
    AR --> WEB["Web app on a Linux App Service plan"]
    WEB --> ST["Storage account with a private container"]
    WEB --> AI["Application Insights"]
    ST --> SAS["Read-only SAS URL for one blob"]
```

```mermaid
flowchart TD
    S1["Step 1: verify CLI and sign in"] --> G1{"Is a subscription selected?"}
    G1 -->|no| S1
    G1 -->|yes| S2["Steps 2 and 3: create the group, plan and web app"]
    S2 --> G2{"Does the app hostname respond?"}
    G2 -->|no| S3["Check access restrictions and deployment logs"]
    S3 --> G2
    G2 -->|yes| S4["Steps 4 to 8: blob, restriction, monitoring, cost, cleanup"]
```

> [!WARNING]
> This lab creates billable resources. A B1 Linux App Service plan costs roughly a few dollars per month if left running, storage and telemetry add small amounts, and every hour the plan exists you pay for it. Check the [Azure pricing page](https://azure.microsoft.com/en-us/pricing/) for current rates in your region, and complete the cleanup step in the same session.

> [!IMPORTANT]
> Choose a region close to you, note the exact name, and use it consistently. Names must be globally unique for web apps and storage accounts, so append a short random suffix to every name in this lab.

## Hands-on lab: deploy, monitor and remove your first workload
### Step 1: Verify the CLI and sign in
```bash
az version
az login
az account show --query "{name:name, id:id, tenant:tenantId}" -o table
az account set --subscription "<subscription-id-or-name>"
```

Expected output: `az version` prints a version map and confirms 2.60 or later, and `az account show` prints one row with your subscription name, ID and tenant ID. If several subscriptions exist, the `set` command changes which one receives your deployments.

What just happened: the CLI authenticated against Microsoft Entra ID, cached tokens locally, and now sends every subsequent request to Azure Resource Manager with that token.

### Step 2: Create the resource group
```bash
az group create --name rg-demo-lab --location westeurope \
  --tags owner=you@example.com environment=lab costCenter=CC-1001
az group show --name rg-demo-lab --query "{name:name, location:location, tags:tags}"
```

Expected output: the create command returns provisioning state `Succeeded`, and the show command returns the group with your three tags.

What just happened: the resource group became a scope with a home region for metadata, and the tags attached cost allocation metadata that Microsoft Cost Management can group by later.

### Step 3: Deploy the web app
```bash
az appservice plan create --name plan-demo-lab --resource-group rg-demo-lab \
  --is-linux --sku B1 --location westeurope
az webapp create --resource-group rg-demo-lab --plan plan-demo-lab \
  --name app-demo-lab-001 --runtime "PYTHON:3.12"
az webapp show --resource-group rg-demo-lab --name app-demo-lab-001 \
  --query "{host:defaultHostName, state:state}" -o table
```

Expected output: the plan reports provisioning state `Succeeded`, the web app is created with state `Running`, and the hostname looks like `app-demo-lab-001.azurewebsites.net`. Open that hostname in a browser; before you deploy code you will see a platform landing page or a not-found response, which is expected.

What just happened: Azure allocated App Service compute in the chosen region, created the site configuration and gave the app a public hostname with a managed TLS certificate, all without exposing an operating system for you to patch.

> [!TIP]
> To serve your own page, create a folder with an `index.html` file and run `az webapp up --name app-demo-lab-001 --resource-group rg-demo-lab --html` from that folder.

### Step 4: Create a storage account, upload a blob and share it read-only
```bash
az storage account create --name stdemolab001 --resource-group rg-demo-lab \
  --location westeurope --sku Standard_LRS --kind StorageV2 \
  --min-tls-version TLS1_2 --allow-blob-public-access false

echo "Hello from Azure Storage" > demo.txt
az storage container create --name labfiles --account-name stdemolab001 --auth-mode login
az storage blob upload --account-name stdemolab001 --container-name labfiles \
  --name demo.txt --file demo.txt --auth-mode login --overwrite

az storage blob generate-sas --account-name stdemolab001 --container-name labfiles \
  --name demo.txt --permissions r --expiry 2026-12-31T23:59Z \
  --auth-mode login --as-user --full-uri --output tsv
```

Expected output: the upload reports the blob name and an `eTag`, and the final command prints a full URL containing a `sig` parameter. Open that URL in a private browser window to download the file, then generate a second SAS with `--permissions rw` and confirm that a plain `curl` upload works while a read-only SAS is rejected.

What just happened: the CLI authenticated with your Microsoft Entra ID identity instead of a storage account key, the container stayed private, and the user delegation SAS produced a signed, self-contained grant that expires on its own. Anyone with the URL can read that one blob until the expiry time, which is why SAS links should be treated as secrets.

### Step 5: Restrict who can reach the web app
```bash
# Allow only your own address, then review the rules
MYIP=$(curl -s https://api.ipify.org)
az webapp config access-restriction add --resource-group rg-demo-lab \
  --name app-demo-lab-001 --rule-name allow-my-ip --priority 100 \
  --action Allow --ip-address "$MYIP/32"

az webapp config access-restriction show --resource-group rg-demo-lab \
  --name app-demo-lab-001 --query "ipSecurityRestrictions[].{name:name, action:action, priority:priority}" -o table
```

Expected output: the rule list shows `allow-my-ip` at priority 100, and App Service then returns HTTP 403 for any other public address while still allowing your own.

What just happened: App Service evaluated inbound requests against an ordered allow list at the platform edge, using first-match-wins priorities. This is the same mental model as a network security group, applied to a PaaS service that has no visible subnet, and because App Service already has a load balancer in front, its rules are evaluated after that front door.

> [!NOTE]
> Adding an allow list for your address only stops you from seeing the platform behaviour; if your address changes you will be locked out. Remove the rule at the end of the lab, or add a rule for your next address before it changes.

### Step 6: Enable monitoring
```bash
# Create an Application Insights component
az monitor app-insights component create --app appi-demo-lab \
  --location westeurope --resource-group rg-demo-lab --application-type web

# Read its connection string and hand it to the web app
CONN=$(az monitor app-insights component show --app appi-demo-lab \
  --resource-group rg-demo-lab --query connectionString -o tsv)
az webapp config appsettings set --resource-group rg-demo-lab --name app-demo-lab-001 \
  --settings APPLICATIONINSIGHTS_CONNECTION_STRING="$CONN"

# Restart so the setting takes effect, then browse the site a few times
az webapp restart --resource-group rg-demo-lab --name app-demo-lab-001
```

Expected output: the component is created, the app setting exists after a restart, and after you browse the site a few times Application Insights shows request counts, response times and failures.

What just happened: the connection string pointed the application at the telemetry backend, and the platform began recording requests, dependencies and exceptions. Monitoring is part of the workload, not an optional extra, because without it a 403 or a slow response is invisible.

### Step 7: Check what this lab is costing
```bash
az consumption usage list --top 10 -o table
az costmanagement query --type ActualCost --timeframe MonthToDate \
  --scope "/subscriptions/<subscription-id>" \
  --dataset-aggregation '{"totalCost":{"name":"PreTaxCost","function":"Sum"}}' -o table
```

Expected output: usage rows mention App Service and storage meters, and the cost query returns a small total that may take several hours to reflect the newest resources. Run `az advisor recommendation list --category Cost -o table` to see cost recommendations.

What just happened: each resource emitted usage records against its meters, and Cost Management converted them into cost records that you can group by resource, tag or service.

### Step 8: Delete everything and verify
```bash
az group delete --name rg-demo-lab --yes
az group exists --name rg-demo-lab
az resource list --resource-group rg-demo-lab -o table
```

Expected output: `az group exists` returns `false`, the resource list command returns an error or an empty result because the group no longer exists, and usage records stop appearing after the current period closes.

What just happened: deleting the resource group removed the plan, the web app, the storage account, the monitoring component and every other resource inside it, which is why the resource group is the natural cleanup boundary. Final usage records can still appear briefly because billing data is aggregated, but no new charges accrue once the resources are gone.

```mermaid
stateDiagram-v2
    [*] --> Provisioning
    Provisioning --> Running : Deployment succeeds
    Running --> Failed : Deployment or platform failure
    Failed --> Running : Retry or redeploy
    Running --> Deleted : Resource group deleted
    Deleted --> [*]
```

```mermaid
sequenceDiagram
    participant Y as You
    participant CLI as Azure CLI
    participant ARM as Azure Resource Manager
    Y->>CLI: az group create and az webapp create
    CLI->>ARM: Submit deployment requests
    ARM-->>CLI: Resource IDs and hostnames
    CLI-->>Y: Hostname to browse
    Y->>CLI: az group delete
    CLI->>ARM: Delete the resource group
    ARM-->>Y: Provisioning state Succeeded
```

```mermaid
mindmap
  root((Cost in this lab))
    App Service plan
      Billed per hour
    Storage
      Per gigabyte and transactions
    Application Insights
      Per gigabyte ingested
    Free
      Resource group and access rules
```

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Use one resource group per lifecycle | Cleanup becomes a single operation | Group the lab resources and delete the group at the end |
| Tag as you create | Backfilling tags later is tedious and incomplete | Pass `--tags` on the first command in every deployment |
| Authenticate with identities, not keys | Removes secrets from scripts and history | Use `--auth-mode login` and user delegation SAS |
| Give SAS links the shortest useful life | A leaked link is live until it expires | Use small permission sets and short expiries |
| Name resources for uniqueness and meaning | Deployments fail confusingly on duplicate names | Append a random suffix to web app and storage names |
| Delete at the end of every exercise | Forgotten labs are the most common surprise bill | Run the cleanup step and verify with `az group exists` |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Web app returns HTTP 403 for you | Access restriction allow list does not include your current address | Update the rule with your new address or remove the rule |
| Web app returns a not-found page | No application code deployed yet | Deploy content with `az webapp up --html` or your own package |
| Storage or web app name rejected as unavailable | Names must be globally unique | Choose a new name with a random suffix |
| Blob upload fails with an authorization error | Account key expected where identity authorization is required | Add `--auth-mode login` and ensure you hold a data-plane role |
| SAS URL returns a signature error | Start time, expiry or clock skew | Regenerate the SAS and check the expiry value |
| Cost data looks empty | Usage and cost records are aggregated with a delay | Check again after several hours or use the portal cost analysis view |
| Resource group deletion seems stuck | Deletion runs asynchronously across providers | Wait, then re-run `az group exists` to confirm |

## Knowledge check
1. **Q:** Why is the resource group the natural cleanup boundary? **A:** Because deleting it deletes every resource inside it in one operation.
2. **Q:** What does `--auth-mode login` do in storage commands? **A:** It authorizes the request with your Microsoft Entra ID identity instead of a storage account key.
3. **Q:** How does an App Service access restriction relate to a network security group? **A:** Both evaluate ordered allow and deny rules with first-match-wins priorities, but access restrictions apply to a PaaS service instead of a subnet or network interface.
4. **Q:** Which command proves the resource group was deleted? **A:** `az group exists --name rg-demo-lab`, which returns `false`.
5. **Q:** Why can cost data lag behind a deployment? **A:** Usage records are aggregated over time, so the newest resources may not appear in cost reports immediately, even though they are already billing.

## Further reading
- [Quickstart: create an App Service app with the Azure CLI](https://learn.microsoft.com/en-us/azure/app-service/quickstart-python)
- [Quickstart: upload, download and list blobs with the Azure CLI](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-cli)
- [Grant limited access with shared access signatures](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview)
- [Set up Azure App Service access restrictions](https://learn.microsoft.com/en-us/azure/app-service/overview-access-restrictions)
- [Application Insights overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)

## Next steps
You have completed the beginner track. You can describe cloud concepts, navigate Azure's hierarchy, deploy and monitor a small workload, and remove it cleanly.

The intermediate track goes deeper: [Next: Virtual Machines in Depth](../02-intermediate/01-virtual-machines-in-depth.md) covers sizing, storage options, image lifecycle, networking details and operational practices for virtual machine workloads.
