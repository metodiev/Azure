# Azure Identity and Security Fundamentals

> Understand who can do what in Azure, and how identity, platform protection and posture management fit together.

Identity is the control plane of every cloud. Almost every serious incident starts with a credential that was too powerful, too long-lived or insufficiently protected, so identity deserves more attention than any other security topic. This module covers Microsoft Entra ID, the difference between authentication and authorization, the three kinds of identity you will use, and the tools that measure and improve your security posture.

## Learning objectives
- Distinguish Microsoft Entra ID from Active Directory Domain Services and explain when each applies.
- Describe tenants, users, groups and administrative units and how they are used.
- Explain authentication, authorization and the role of multifactor authentication and Conditional Access.
- Compare app registrations, service principals and managed identities.
- Summarise how Azure RBAC grants access, with the deep dive left to the intermediate track.
- Describe Zero Trust, the shared responsibility model and what Microsoft Defender for Cloud measures.

## Prerequisites
- [Module 3: Azure Resource Hierarchy and Governance](./03-azure-resource-hierarchy-and-governance.md) for scopes, RBAC and inheritance.
- [Module 4: Azure Portal, CLI, PowerShell and Cloud Shell](./04-azure-portal-cli-powershell-cloud-shell.md) for signing in and service principals.

## Microsoft Entra ID compared with Active Directory Domain Services
These are different products with confusingly similar names. Microsoft Entra ID is the cloud identity provider that Azure and Microsoft 365 use. Active Directory Domain Services (AD DS) is the on-premises Windows Server role that organizations have run for decades.

| Aspect | Microsoft Entra ID | Active Directory Domain Services |
| --- | --- | --- |
| Location | Cloud service, no servers to patch | On-premises domain controllers |
| Protocols | OIDC, OAuth 2.0, SAML, WS-Federation, Microsoft Graph | Kerberos, NTLM, LDAP, Group Policy |
| Structure | Flat directory with tenants and groups | Forests, domains, organizational units |
| Device management | Intune and Microsoft Entra join | Group Policy and domain join |
| Best fit | Cloud applications and Azure subscriptions | Legacy applications that require Kerberos or LDAP |

Many organizations run both and synchronize them. Microsoft Entra Connect or cloud sync replicates on-premises users into Entra ID so that one identity works in both worlds, and Microsoft Entra Domain Services provides managed LDAP and Kerberos in Azure for legacy workloads that cannot be modernized. Use the term Microsoft Entra ID for the cloud service and reserve "Active Directory" for the on-premises role.

## The directory objects you will use
A tenant is a dedicated instance of Microsoft Entra ID with its own users, groups, applications and policies. Every Azure subscription trusts exactly one tenant for authentication, and a tenant has a default domain such as `contoso.onmicrosoft.com` plus any verified custom domains.

- **Users.** Member accounts belong to the organization; guest accounts are invited through business-to-business collaboration and can use their existing credentials.
- **Groups.** Security groups are used for access control, including dynamic membership rules based on attributes such as department. Microsoft 365 groups add a collaboration workload.
- **Administrative units.** Containers that restrict an administrator's scope, for example a helpdesk administrator responsible only for users in one country.
- **Applications.** Registrations that describe an application and the permissions it needs.

```mermaid
flowchart TD
    T["Microsoft Entra tenant"] --> U["Users: members and guests"]
    T --> G["Groups: security and Microsoft 365"]
    T --> A["App registrations"]
    T --> AU["Administrative units"]
    T --> D["Verified domain names"]
    G --> DY["Dynamic membership rules"]
    A --> P["API permissions and consent"]
    U --> AU
```

## Authentication compared with authorization
Authentication proves who you are. Authorization decides what you may do. They are separate steps, and weak authorization is as dangerous as weak authentication.

- **Authentication** happens when a user signs in or an application presents a certificate. The result is a token that describes the identity.
- **Authorization** happens when that token is evaluated against policies and role assignments for a specific resource.

Multifactor authentication (MFA) strengthens the first step by requiring something beyond a password, such as an authenticator app, a passkey, Windows Hello for Business or a FIDO2 security key. Phishing-resistant methods such as passkeys and certificate-based authentication are the strongest. Self-service password reset (SSPR) lets users recover access without calling the helpdesk, and with password writeback it can update an on-premises directory.

Conditional Access is Microsoft's policy engine for sign-in: if-then rules combine signals such as user, group, location, device compliance, application and sign-in risk, and then apply controls such as requiring MFA, requiring a compliant device or blocking access. Conditional Access requires Microsoft Entra ID P1 or P2; tenants without it can still use security defaults, which enable a baseline such as requiring MFA registration for all users.

```mermaid
stateDiagram-v2
    [*] --> SignInReceived
    SignInReceived --> EvaluatePolicies : Collect signals
    EvaluatePolicies --> Allowed : No policy applies and credentials valid
    EvaluatePolicies --> ChallengeMFA : Policy requires multifactor authentication
    ChallengeMFA --> Allowed : Second factor satisfied
    ChallengeMFA --> Blocked : Second factor failed
    EvaluatePolicies --> Blocked : Policy blocks the sign-in
    Allowed --> [*]
    Blocked --> [*]
```

```mermaid
sequenceDiagram
    participant U as User
    participant A as Application
    participant E as Microsoft Entra ID
    participant API as Protected API
    U->>A: Sign in to the application
    A->>E: Authorization request with scopes
    E-->>U: Prompt for credentials and multifactor authentication
    U->>E: Complete authentication
    E-->>A: Authorization code
    A->>E: Exchange code for tokens
    E-->>A: Access token and ID token
    A->>API: Call API with the bearer token
    API->>API: Validate token and evaluate authorization
    API-->>A: Response
```

## The three kinds of identity
Azure workloads need identities too, and there are three options. Choosing the right one removes secrets from your code.

- **App registration.** The definition of an application in your tenant, including its redirect URIs and the API permissions it requests. It is a template, not a credential.
- **Service principal.** The local instance of an application in a tenant, which is what role assignments attach to. Creating a service principal through the CLI also creates the app registration behind it, and secrets or federated credentials are how it proves its identity.
- **Managed identity.** An identity created and managed by Azure and attached to a resource such as a virtual machine, App Service or container app. There are no credentials to rotate. System-assigned identities live and die with the resource; user-assigned identities can be shared across resources.

```mermaid
flowchart LR
    subgraph idents["Identity kinds"]
        USER["User account"]
        SP["Service principal<br/>with app registration"]
        MI["Managed identity<br/>system or user assigned"]
    end
    subgraph targets["Protected resources"]
        KV["Azure Key Vault"]
        ST["Storage account"]
        SQL["Azure SQL Database"]
    end
    USER -->|interactive sign-in| KV
    SP -->|secret or certificate| KV
    SP --> ST
    MI -->|token from Entra ID| KV
    MI --> ST
    MI --> SQL
```

```mermaid
flowchart TD
    START["A workload needs an identity"] --> Q1{"Does it run inside Azure?"}
    Q1 -->|yes| Q2{"Does it need to share an identity with other resources?"}
    Q2 -->|yes| UAI["User-assigned managed identity"]
    Q2 -->|no| SAI["System-assigned managed identity"]
    Q1 -->|no| Q3{"Is it running in another cloud or on-premises?"}
    Q3 -->|yes| FED["Service principal with workload identity federation"]
    Q3 -->|no| Q4{"Must it run without any interactive user?"}
    Q4 -->|yes| FED
    Q4 -->|no| USER2["User account with a role assignment"]
```

> [!IMPORTANT]
> Prefer managed identities for anything running in Azure, then workload identity federation for everything else. Client secrets are the least preferred option because they must be stored, rotated and can be leaked.

## Azure RBAC in one paragraph
Azure role-based access control grants permissions through role assignments, and each assignment combines three things: a security principal such as a user, group, service principal or managed identity; a role definition that lists allowed actions, such as Reader or Storage Blob Data Contributor; and a scope at which the assignment applies, from management group down to a single resource. Because assignments inherit down the hierarchy and permissions are additive, effective access is the union of all assignments on all parent scopes. The model is allow-only, so the correct fix for excessive access is to remove an assignment rather than to add a deny. The intermediate track covers custom roles, deny assignments, privileged identity management and access reviews in detail.

## Posture management with Microsoft Defender for Cloud
Microsoft Defender for Cloud is the platform for security posture management and workload protection. The posture half is free and continuous:

- **Secure score.** A percentage that summarises how well your resources follow recommended practices, with recommendations ranked by impact.
- **Recommendations.** Actionable fixes such as enabling MFA, restricting public network access, enabling encryption or applying disk encryption.
- **Regulatory compliance.** Built-in dashboards that map your environment to standards such as ISO 27001, PCI DSS and the Microsoft cloud security benchmark.
- **Attack path analysis and cloud security explorer.** Graph-based views that show how a chain of misconfigurations could lead to a critical asset.

The workload protection half adds paid plans for servers, containers, storage, databases, key vaults, app service and more, which bring threat detection and just-in-time access. Defender for Cloud can also assess AWS and Google Cloud resources, which makes it a multicloud posture tool rather than an Azure-only one.

## Zero Trust and shared responsibility
Zero Trust is a strategy built on three principles: verify explicitly, use least privilege access, and assume breach. In practice it means every request is authenticated and authorized, access is granted just in time and just enough, and the design assumes an attacker may already be inside.

```mermaid
mindmap
  root((Zero Trust))
    Verify explicitly
      Strong authentication
      Device health
      Contextual signals
    Least privilege
      Just-in-time access
      Narrow roles
    Assume breach
      Segment networks
      Encrypt data
      Detect and respond
```

The shared responsibility model decides who secures which layer. Microsoft always secures the physical hosts, network and data centre footprint; you always own your data, identities and access configuration. In IaaS you also own the operating system and everything above it, in PaaS you own the application and its configuration, and in SaaS you own configuration and data.

```mermaid
flowchart TD
    subgraph always["Always yours"]
        D["Data and access decisions"]
        I["Identities and their permissions"]
    end
    subgraph varies["Depends on the model"]
        OS["Operating system: yours in IaaS only"]
        APP["Application and configuration"]
    end
    subgraph ms["Always Microsoft"]
        PHY["Physical hosts and datacentre"]
        NETC["Cloud network and hypervisor"]
    end
    always --> varies
    varies --> ms
```

## Hands-on lab: inspect identity and access in your tenant
This lab is read-only except for one managed identity that you delete afterwards.

```bash
# See who you are and which tenant you are working in
az ad signed-in-user show --query "{name:displayName, upn:userPrincipalName}" -o table
az account show --query "{tenant:tenantId, subscription:name}" -o table

# List the principals and role assignments that can reach your resource group
az ad group list --query "[].{name:displayName, id:id}" -o table
az role assignment list --resource-group rg-identity-demo \
  --query "[].{principal:principalName, role:roleDefinitionName, scope:scope}" -o table

# List built-in roles that grant read access, then a more privileged role
az role definition list --name "Reader" --query "[].{name:roleName, type:roleType}" -o table
az role definition list --name "Contributor" --query "[].{name:roleName, type:roleType}" -o table

# Create a user-assigned managed identity and see it appear in the tenant
az identity create --resource-group rg-identity-demo --name id-demo-app
az identity show --resource-group rg-identity-demo --name id-demo-app \
  --query "{name:name, clientId:clientId, principalId:principalId}" -o table

# Grant the identity read access to a storage account, not to the whole subscription
az role assignment create --assignee "<principal-id-from-previous-step>" \
  --role "Storage Blob Data Reader" \
  --scope "/subscriptions/<subscription-id>/resourceGroups/rg-identity-demo/providers/Microsoft.Storage/storageAccounts/stcontosodemo001"
```

Expected outcome: `az ad signed-in-user show` prints your account, the role assignment list shows who can touch the resource group, and the managed identity appears with a client ID and a principal ID. What just happened: the identity was created in the tenant and given a data-plane role at a single resource scope, which is least privilege in practice because it can read blobs in one account and nothing else.

Cleanup: `az identity delete --resource-group rg-identity-demo --name id-demo-app` and `az group delete --name rg-identity-demo --yes`.

## Best practices
| Practice | Why it matters | How to apply |
| --- | --- | --- |
| Require phishing-resistant MFA for administrators | Credential theft is the most common initial access | Enable Conditional Access policies or security defaults |
| Use managed identities instead of secrets | Removes the need to store and rotate credentials | Attach an identity to the resource and grant a role to it |
| Grant roles at the narrowest scope | Blast radius grows with scope | Assign at resource or resource group level rather than subscription |
| Assign to groups, not users | Individual assignments drift and are hard to audit | Create role-specific groups and manage membership |
| Review privileged access regularly | Standing access accumulates over time | Use access reviews and just-in-time activation |
| Watch your secure score | Recommendations are ranked by real risk | Fix the highest-impact recommendations first |

## Common pitfalls
| Symptom | Likely cause | Fix |
| --- | --- | --- |
| User can read blobs in the portal but not with code | Azure control-plane role granted instead of a data-plane role | Assign the matching data-plane role, such as Storage Blob Data Reader |
| Automation breaks after a secret expires | Client secret used instead of a managed identity or federation | Move to a managed identity or federated credential |
| Nobody can administer the tenant | Only one Global Administrator, whose account was lost | Maintain at least two break-glass accounts with strong protection |
| MFA prompts bypassed for one application | Exclusion in a Conditional Access policy or a legacy protocol | Review policy exclusions and block legacy authentication |
| Secure score stuck below target | Many low-impact recommendations unresolved and risk accepted silently | Prioritise high severity items and document accepted risks |
| Guest user has more access than intended | Guest invited with a broad role assignment | Scope assignments to the resources the guest needs |

## Knowledge check
1. **Q:** What is the difference between authentication and authorization? **A:** Authentication proves an identity; authorization decides what that identity may do on a resource.
2. **Q:** When should you choose a managed identity over a service principal with a secret? **A:** Whenever the workload runs in Azure, because managed identities need no stored credentials and are rotated automatically.
3. **Q:** What does a role assignment combine? **A:** A security principal, a role definition and a scope.
4. **Q:** Which Zero Trust principle says that a design should assume an attacker is already inside? **A:** Assume breach.
5. **Q:** What does the secure score in Microsoft Defender for Cloud measure? **A:** How well your resources conform to security recommendations, weighted by impact.

## Further reading
- [What is Microsoft Entra ID?](https://learn.microsoft.com/en-us/entra/fundamentals/whatis)
- [Compare Active Directory to Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/compare)
- [What are managed identities for Azure resources?](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
- [What is Conditional Access?](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
- [Microsoft Defender for Cloud introduction](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction)
- [Zero Trust guidance](https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-overview)
- [Shared responsibility in the cloud](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)

## Next steps
- [Next: Cost Management and SLAs](./09-cost-management-and-slas.md)
