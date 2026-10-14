# Azure Portal, CLI, PowerShell and Cloud Shell

> Learn the four everyday ways to operate Azure, when to use each, and how to sign in and configure them safely.

Everything you do in Azure travels through the same control plane, whether you click in a browser, type a command or commit a template. This module introduces the portal, the Azure CLI, Azure PowerShell, Azure Cloud Shell, the deployment scopes you can target and the automation tooling that eventually replaces manual clicking.

## Learning objectives
- Navigate the Azure portal and locate the panes you will use most often.
- Compare Azure CLI and Azure PowerShell and choose one for a given task.
- Sign in, select a subscription and set defaults for repeatable command-line work.
- Use Azure Cloud Shell knowing exactly what persists and what is discarded.
- Register resource providers, target the correct deployment scope and recognise the role of ARM templates, Bicep, REST APIs, SDKs and service principals.

## Prerequisites
- [Module 3: Azure Resource Hierarchy and Governance](./03-azure-resource-hierarchy-and-governance.md) for tenants, subscriptions, management groups and resource groups.
- An Azure subscription, or a personal account for read-only exploration in Cloud Shell.

## The Azure portal
The portal at `https://portal.azure.com` is a web console for every subscription your account can reach. It excels at exploring a service for the first time and at visualising relationships between resources.

- **Global search bar.** Finds resources, services, documentation and marketplace entries. Typing a service name and pressing Enter is the fastest route to a blade.
- **Portal menu.** The collapsible left navigation with Create a resource, All services and favourites.
- **Notifications.** The bell icon shows deployment progress and failures, so read it before assuming a command failed silently.
- **Settings and Directories.** Switches between the Microsoft Entra tenants your account can access.
- **Resource pane tabs.** Every resource has Overview, Activity log, Access control (IAM), Tags and Diagnose and solve problems.

> [!TIP]
> Use the portal to learn a command. Many blades show the equivalent CLI or PowerShell snippet, and the deployment page reveals the ARM template behind a deployment, which turns clicking into repeatable code.

## Azure CLI compared with Azure PowerShell
Both tools call the same Azure Resource Manager APIs. Choose the one that matches the surrounding ecosystem, and do not maintain two parallel sets of scripts for the same job.

| Aspect | Azure CLI | Azure PowerShell |
| --- | --- | --- |
| Command style | `az group create --name --location` | `New-AzResourceGroup -Name -Location` |
| Shell support | Bash, zsh, PowerShell, cmd, Cloud Shell | PowerShell and PowerShell in Cloud Shell |
| Best fit | Cross-platform scripts, Linux teams, pipelines | Windows administrators and PowerShell-centric teams |
| Output handling | JSON by default, `--query` with JMESPath | Objects passed through the pipeline |
| Packaging | Single `az` executable built on Python | `Az` module with many submodules |

```mermaid
flowchart LR
    P["Azure portal"] --> CP["Azure Resource Manager control plane"]
    C["Azure CLI"] --> CP
    W["Azure PowerShell"] --> CP
    R["REST API and SDKs"] --> CP
    I["Bicep and ARM templates"] --> CP
    CP --> RP["Registered resource providers"]
    RP --> RES["Resources in your subscription"]
```

```mermaid
flowchart TD
    START["I need to change something in Azure"] --> Q1{"Is it one-off exploration?"}
    Q1 -->|yes| PORTAL["Use the Azure portal"]
    Q1 -->|no| Q2{"Must it be repeatable?"}
    Q2 -->|yes| Q3{"Is the team PowerShell-centric?"}
    Q3 -->|yes| PS["Azure PowerShell scripts"]
    Q3 -->|no| Q4{"Is the change infrastructure-shaped?"}
    Q4 -->|yes| BICEP["Bicep or ARM template"]
    Q4 -->|no| CLI["Azure CLI script"]
    Q2 -->|no| CLI
```

## Azure Cloud Shell
Azure Cloud Shell is a browser-based shell hosted by Microsoft. It arrives with the Azure CLI, Azure PowerShell, `git` and `kubectl` preinstalled, so you can start without installing anything. Launch it from the portal toolbar or from `https://shell.azure.com`.

- **Two shells.** Choose Bash or PowerShell when the session starts and switch later from the session menu.
- **Persistent storage.** The first launch creates a storage account and an Azure Files share. Files under `$HOME` in Bash, or in `clouddrive` in PowerShell, survive between sessions; a temporary session with no storage is also offered.
- **Ephemeral session.** Everything outside your home directory, including installed packages and environment changes, is lost when the session ends.
- **Idle timeout.** A session with no input is recycled after about 20 minutes, so write scripts into your home directory as you work. The file share is the only charge for using Cloud Shell.

```mermaid
stateDiagram-v2
    [*] --> Stopped
    Stopped --> Ready : Session started and share mounted
    Ready --> Idle : No keyboard input
    Idle --> Ready : Input before the timeout
    Idle --> Recycled : Idle for about twenty minutes
    Recycled --> Stopped : Home directory saved to the share
```

```mermaid
mindmap
  root((Cloud Shell))
    Persists
      Home directory
    Discarded
      Installed packages
    Preinstalled
      Azure CLI and PowerShell
```

## Installing and signing in
Install the CLI locally when you need your own editor, a private network path or a long-running script. The install page lists packages for Windows, macOS and Linux, and Cloud Shell already includes the latest version.

```bash
brew install azure-cli && az version
az login
az account list --output table
az account set --subscription "<subscription-id-or-name>"
az account show --query "{name:name, tenant:tenantId, user:user.name}" -o table
```

Expected outcome: `az login` opens a browser or prints a device code, then reports the subscriptions available to your account. `az account show` prints the active subscription, and after `az account set` it reflects the new one. On a headless machine use `az login --use-device-code`. In Azure PowerShell the equivalents are `Connect-AzAccount`, `Get-AzContext`, `Set-AzContext` and `Get-AzResourceGroup`.

```mermaid
sequenceDiagram
    participant U as User
    participant C as Azure CLI
    participant E as Microsoft Entra ID
    participant ARM as Azure Resource Manager
    U->>C: az login
    C->>E: Start interactive or device-code authentication
    E-->>U: Prompt for credentials and multifactor authentication
    U->>E: Approve sign-in
    E-->>C: Access and refresh tokens for the tenant
    C->>ARM: Query reachable subscriptions
    ARM-->>C: Subscription list
    C-->>U: Default subscription cached locally
```

## Defaults, interactive mode and resource providers
The interactive shell offers completion and inline documentation, while the defaults mechanism removes repeated parameters.

```bash
az interactive
az configure --defaults group=rg-cli-demo location=westeurope
az configure --list-defaults
az config set core.output=table
az provider show --namespace Microsoft.Storage --query registrationState
az provider register --namespace Microsoft.Storage --wait
```

Expected outcome: commands accept fewer parameters while defaults are set, and `az provider show` reports `Registered`. Defaults are convenient in demos but dangerous when copied between environments, so clear them with `az configure --defaults group= location=` when you finish.

## Deployment scopes
A deployment can target four scopes, and each scope allows a different set of resources.

| Scope | Command | Typical content |
| --- | --- | --- |
| Tenant | `az deployment tenant create` | Management groups, tenant-level policy |
| Management group | `az deployment mg create` | Policies, role assignments, subscriptions |
| Subscription | `az deployment sub create` | Resource groups and policies |
| Resource group | `az deployment group create` | Virtual machines, storage, web apps |

```mermaid
flowchart TD
    TEN["Tenant scope"] --> MG["Management group scope"]
    MG --> SUB["Subscription scope"]
    SUB --> RG["Resource group scope"]
    TEN -->|deploys| T1["Management groups, tenant policy"]
    MG -->|deploys| T2["Policies, role assignments, resource groups"]
    SUB -->|deploys| T3["Resource groups and policies"]
    RG -->|deploys| T4["Workload resources"]
```

## ARM JSON compared with Bicep
ARM templates are JSON documents that describe resources declaratively. Bicep is a domain-specific language that compiles to the same JSON with less punctuation and better tooling. Both are idempotent: deploying the same template twice converges on the same result.

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": { "storageName": { "type": "string", "maxLength": 24 } },
  "resources": [
    { "type": "Microsoft.Storage/storageAccounts", "apiVersion": "2023-05-01",
      "name": "[parameters('storageName')]", "location": "[resourceGroup().location]",
      "sku": { "name": "Standard_LRS" }, "kind": "StorageV2" }
  ]
}
```

```bicep
param storageName string
param location string = resourceGroup().location

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: { name: 'Standard_LRS' }
  kind: 'StorageV2'
}
```

```bash
az bicep install
az deployment group create --resource-group rg-bicep-demo \
  --template-file main.bicep --parameters storageName=stbicepdemo001
```

## REST APIs, SDKs and service principals
The REST API is the foundation every other tool uses, and each request carries an API version such as `api-version=2021-04-01`, which is why behaviour can change between versions. Language SDKs for .NET, Java, Python, JavaScript and Go wrap the same APIs with typed objects.

```bash
az rest --method get \
  --url "https://management.azure.com/subscriptions/<subscription-id>/resourcegroups?api-version=2021-04-01"
```

Automation that runs without a human, such as a pipeline, authenticates with a service principal, which is an application identity in Microsoft Entra ID. Prefer workload identity federation or managed identities over client secrets, and grant only the roles the principal needs.

```bash
az ad sp create-for-rbac --name sp-demo-automation --skip-assignment
az role assignment create --assignee "<app-id>" --role "Website Contributor" \
  --scope "/subscriptions/<subscription-id>/resourceGroups/rg-web-prod"
```

## Hands-on lab: run your first commands in Cloud Shell
This lab uses Cloud Shell so that nothing is installed on your machine.

1. Open `https://shell.azure.com` and choose Bash. Accept the storage prompt if you want persistence.
2. Run `az version` and confirm the CLI version is 2.60 or later.
3. Run `az account list -o table`, then switch with `az account set --subscription "<subscription-id-or-name>"` and confirm with `az account show -o table`.
4. Run `az provider show --namespace Microsoft.Storage --query registrationState` and register the namespace if the state is not `Registered`.
5. Create a resource group named `rg-shell-demo`, then list your groups with `az group list -o table`.
6. Write a small text file into your home directory, close the session, reopen it and confirm the file is still there.

Expected outcome: the resource group appears in the list, `az account show` reflects the subscription you selected, and the file written in your home directory survives a restart while anything installed with a package manager does not. Cleanup afterwards with `az group delete --name rg-shell-demo --yes`.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Prefer declarative templates over click-by-click changes | Repeatable deployments remove configuration drift | Capture portal work as Bicep or CLI scripts in source control |
| Set the subscription explicitly in scripts | Prevents deploying into the wrong place | Call `az account set` or pass `--subscription` on every command |
| Use Cloud Shell for quick access, install locally for extended work | Ephemeral sessions discard tooling | Keep long scripts and custom tools on your own machine |
| Keep defaults temporary | Stored defaults cause misdirected commands | Clear defaults with `az configure --defaults group= location=` |
| Authenticate automation without secrets | Long-lived secrets leak | Use managed identities or workload identity federation |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Command succeeds but the resource appears in the wrong subscription | Active subscription differs from expectation | Run `az account show` and set the correct subscription |
| Cloud Shell lost installed tooling | Session is ephemeral by design | Reinstall per session or install locally |
| Deployment fails with a provider error | Resource provider not registered | Run `az provider register --namespace <namespace> --wait` |
| Portal shows a resource that the CLI cannot find | Different directory or subscription selected | Compare `az account show` with the portal directory switcher |
| Template deployment fails validation | Wrong scope or parameter type | Run `az deployment group validate` and read the schema error |

## Knowledge check
1. **Q:** Which Azure service is the single control plane that the portal, CLI and PowerShell all call? **A:** Azure Resource Manager.
2. **Q:** What persists between Cloud Shell sessions? **A:** Files in the home directory, backed by an Azure Files share; installed packages and environment changes do not persist.
3. **Q:** Which command switches the active subscription in the Azure CLI? **A:** `az account set --subscription <id-or-name>`.
4. **Q:** What is a resource provider? **A:** The service endpoint that implements the resource types of a namespace such as `Microsoft.Storage`, and which must be registered in a subscription.
5. **Q:** Why is Bicep often preferred over ARM JSON? **A:** It compiles to the same ARM JSON but is shorter, easier to read and better supported by tooling.

## Further reading
- [Install the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
- [Get started with the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/get-started-with-azure-cli)
- [Azure Cloud Shell overview](https://learn.microsoft.com/en-us/azure/cloud-shell/overview)
- [Azure PowerShell documentation](https://learn.microsoft.com/en-us/powershell/azure/)
- [Bicep overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview)

## Next steps
- [Next: Azure Compute Fundamentals](./05-azure-compute-fundamentals.md)
