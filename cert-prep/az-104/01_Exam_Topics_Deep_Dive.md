# AZ-104 Exam Topics — Deep Dive

A thorough breakdown of every domain, including concepts you must know, hands-on skills tested, tricky areas, and sample questions with explained answers.

---

## Domain 1: Manage Azure Identities and Governance (20-25%)

This domain is about **who can do what, and where**. It covers identity management through Microsoft Entra ID (formerly Azure AD), role-based access control for Azure resources, and organizational governance through policies, locks, tags, and cost controls. Expect 10-13 questions on this domain. It is foundational — nearly every other domain depends on understanding identity and access.

### Key Concepts

#### Microsoft Entra Users

- **Cloud identities**: Created directly in your Entra tenant. You manage the full lifecycle.
- **Guest/External users**: Invited via B2B collaboration. They authenticate against their home tenant (or a social identity provider) and are granted access in your directory. Represented as `user#EXT#@yourtenant.onmicrosoft.com`.
- **Synced identities**: On-premises AD accounts synced via Entra Connect. Most properties are mastered on-premises — you cannot edit them in the portal.
- **Bulk operations**: Create, invite, or delete users in bulk using CSV upload in the portal. The CSV template is downloadable from the Entra admin center.
- **Deleted users**: Soft-deleted for 30 days, restorable during that window. After 30 days, permanently deleted.

Key properties candidates should know: `UserPrincipalName`, `DisplayName`, `UsageLocation` (required before assigning licenses), `JobTitle`, `Department`.

#### Microsoft Entra Groups

| Feature | Security Group | Microsoft 365 Group |
|---|---|---|
| Purpose | Manage access to resources | Collaboration (shared mailbox, SharePoint, Teams) |
| Membership types | Assigned, Dynamic User, Dynamic Device | Assigned, Dynamic User |
| Can contain | Users, groups, devices, service principals | Users only |
| Nesting | Yes | No (cannot nest M365 groups) |

- **Assigned membership**: Manually add/remove members.
- **Dynamic membership**: Members added/removed automatically based on attribute rules (e.g., `user.department -eq "Engineering"`). Requires Entra ID P1 or P2.
- **Dynamic device groups**: Only for Security groups. Rule example: `device.deviceOSType -eq "Windows"`.
- **Group-based license assignment**: Assign licenses to a group; all members inherit them. Requires `UsageLocation` set on users. Conflicts and errors are shown in the group's license status.

#### Self-Service Password Reset (SSPR)

- Controlled per-tenant: **None**, **Selected** (specific groups), or **All**.
- Authentication methods: mobile phone, email, security questions, Microsoft Authenticator, FIDO2 key.
- You configure the **number of methods required** (1 or 2).
- **Password writeback**: Requires Entra Connect. Syncs cloud password resets back to on-premises AD. Needs Entra ID P1 at minimum.
- SSPR and MFA registration can be combined via the **combined registration experience**.

#### Managing Access to Azure Resources (RBAC)

Azure RBAC is the authorization system for the Azure control plane (Azure Resource Manager).

**Core components:**

```
Security Principal + Role Definition + Scope = Role Assignment
```

- **Security principal**: User, group, service principal, or managed identity.
- **Role definition**: Collection of permissions (Actions, NotActions, DataActions, NotDataActions).
- **Scope**: The level at which access applies — Management Group > Subscription > Resource Group > Resource.

**Built-in roles to know cold:**

| Role | Description | Scope Level |
|---|---|---|
| Owner | Full access + can delegate | Any |
| Contributor | Full access, cannot delegate (no role assignments) | Any |
| Reader | View only | Any |
| User Access Administrator | Manage role assignments only | Any |
| Virtual Machine Contributor | Manage VMs, not the VNet or storage they connect to | Any |
| Storage Blob Data Reader/Contributor/Owner | Data-plane access to blob storage | Storage account/container |
| Network Contributor | Manage networking resources | Any |

**Critical distinctions:**
- **Owner vs Contributor**: Owner can assign roles to others; Contributor cannot. This is the most commonly tested difference.
- **User Access Administrator vs Owner**: UAA can only manage access; Owner can manage access AND resources.
- **Control plane vs Data plane**: `Contributor` on a storage account lets you manage the account, but does NOT give you access to read blobs. You need `Storage Blob Data Reader` for that.
- **Deny assignments**: Override allow assignments. Currently can only be created by Azure Blueprints and managed apps, not directly by admins.

**Inheritance**: Role assignments flow downward. A role assigned at a management group applies to all subscriptions, resource groups, and resources below it.

```
az role assignment create --assignee <user-or-group-id> \
  --role "Contributor" \
  --scope "/subscriptions/<sub-id>/resourceGroups/<rg-name>"

az role assignment list --assignee <user-or-group-id> --all --output table

az role definition list --name "Contributor" --output json
```

#### Azure Policy

Azure Policy enforces organizational standards and assesses compliance at scale.

- **Policy definition**: A JSON rule with a condition and an effect. Defines "what to evaluate" and "what action to take."
- **Policy initiative (policy set)**: A group of related policy definitions assigned together.
- **Policy assignment**: Binding a policy/initiative to a scope (management group, subscription, or resource group).
- **Effects** (order of evaluation): `Disabled` > `Append` > `Deny` > `Audit` > `AuditIfNotExists` > `DeployIfNotExists` > `Modify`.

Key effects to know:
- **Deny**: Blocks the resource operation. Used for hard enforcement.
- **Audit**: Allows the operation but flags it as non-compliant. Used for visibility.
- **DeployIfNotExists**: If a related resource doesn't exist, deploy it (e.g., auto-deploy diagnostics settings).
- **Modify**: Add, update, or remove properties on a resource during create or update (e.g., add a tag).
- **Append**: Adds fields to a resource during create/update (e.g., append allowed IP ranges to storage accounts).

**Exclusions**: You can exclude specific child scopes or resources from a policy assignment.

**Remediation tasks**: For `DeployIfNotExists` and `Modify` effects, existing non-compliant resources are not automatically fixed. You must create a **remediation task** which uses a managed identity to apply changes to existing resources.

```
az policy definition list --query "[?displayName=='Allowed locations']"
az policy assignment create --name "restrict-locations" \
  --policy "<policy-definition-id>" \
  --scope "/subscriptions/<sub-id>" \
  --params '{"listOfAllowedLocations": {"value": ["eastus", "westus2"]}}'
az policy state list --filter "complianceState eq 'NonCompliant'"
```

#### Resource Locks

- **ReadOnly (CanNotDelete + no modifications)**: Prevents modifications AND deletions.
- **Delete (CanNotDelete)**: Allows modifications but prevents deletion.
- Locks are **inherited** — a lock on a resource group applies to all resources in it.
- Even **Owners** cannot delete a locked resource without first removing the lock.
- Locks apply to **control-plane operations**, not data-plane. A ReadOnly lock on a storage account prevents changing its configuration but does not prevent uploading blobs.

#### Tags

- Key-value pairs for organizing resources. Maximum 50 tags per resource/resource group.
- Tags are **NOT inherited** from resource groups or subscriptions. Use Azure Policy (`Modify` or `Append` effect) to enforce tag inheritance.
- Useful for cost tracking, environment labeling (`env:prod`), ownership (`owner:team-a`).
- `az tag create`, `az tag update`, `az resource tag`.

#### Management Groups

- Container for subscriptions that provides a governance scope above subscriptions.
- Up to **6 levels of depth** (not counting the root management group).
- All subscriptions within a management group automatically inherit conditions applied to it (policy, RBAC).
- Root management group cannot be moved or deleted.
- By default, all new subscriptions are placed under the root management group.

#### Cost Management

- **Cost analysis**: View current and forecast costs by resource, resource group, tag, service, location.
- **Budgets**: Set spending thresholds with alerts at percentage points (e.g., alert at 50%, 80%, 100%). Can trigger action groups (email, webhook, automation).
- **Cost alerts**: Anomaly alerts (preview), budget alerts, credit alerts (EA/MCA).
- **Azure Advisor cost recommendations**: Right-size VMs, eliminate idle resources, use reserved instances.
- **Spending limits**: Apply to free trials and MSDN subscriptions; not available on pay-as-you-go or EA.

### Hands-On Focus Areas

- Create a user, set UsageLocation, assign a license via group membership
- Create a dynamic group with a membership rule
- Configure SSPR for a selected group
- Create a custom RBAC role definition (JSON) and assign it
- Create and assign a policy initiative; run a remediation task
- Apply resource locks and demonstrate that even Owners are blocked
- Set up a budget with an alert at 80% threshold

### Tricky Areas

- **Dynamic group processing time**: Changes can take minutes to hours. Exam questions may test that membership is not instant.
- **Tags are NOT inherited**: A resource group tag does not automatically appear on its resources. You need a policy to enforce this.
- **ReadOnly lock scope**: Blocks control-plane changes but NOT data-plane operations. A ReadOnly lock on a storage account still allows blob uploads.
- **Policy evaluation timing**: New policies take ~30 minutes to evaluate. Remediation tasks are separate from policy assignment.
- **Custom role definitions**: Can only be created at management group or subscription scope, then assigned at any scope below.
- **Contributor cannot manage RBAC**: This is the single most tested RBAC fact.

### Sample Questions

**Q1.1:** Your company requires that all resources in subscription X have a tag named `CostCenter`. Resources without this tag should not be deployable. What should you configure?

**Answer:** Create an Azure Policy with the **Deny** effect that checks for the existence of the `CostCenter` tag and assigns it to the subscription scope. Use the built-in policy "Require a tag on resources." Deny will block any create/update that lacks the tag. Audit would only flag it without blocking.

**Q1.2:** A user has the **Contributor** role on a resource group. They need to grant a colleague Reader access to a VM in that resource group. Can they do this?

**Answer:** No. The Contributor role does not include `Microsoft.Authorization/roleAssignments/write`. Only **Owner** or **User Access Administrator** can create role assignments. The user would need one of these roles to delegate access.

**Q1.3:** You assign a policy with the `DeployIfNotExists` effect to ensure all VMs have the Azure Monitor Agent extension. After assignment, existing VMs remain non-compliant. What must you do?

**Answer:** Create a **remediation task** for the policy assignment. `DeployIfNotExists` only evaluates automatically during resource create/update operations. For existing resources, you must explicitly trigger remediation, which uses a managed identity to deploy the missing extension.

---

## Domain 2: Implement and Manage Storage (15-20%)

This domain covers Azure Storage accounts — how to create and configure them, secure access to them, and manage blob and file data within them. Expect 8-10 questions. The exam heavily tests redundancy options, access tiers, lifecycle management, and authentication/authorization methods.

### Key Concepts

#### Storage Account Types and Redundancy

**Account types:**
- **Standard general-purpose v2**: Supports blobs, files, queues, tables. Recommended for most scenarios.
- **Premium block blobs**: Low-latency block blob storage. LRS and ZRS only.
- **Premium file shares**: Low-latency file shares (SMB/NFS). LRS and ZRS only.
- **Premium page blobs**: For unmanaged VM disks. LRS only.

**Redundancy — this table is critical:**

| Option | Copies | Regions | Durability (nines) | Read from secondary? |
|---|---|---|---|---|
| LRS | 3 copies, 1 datacenter | 1 | 11 nines | No |
| ZRS | 3 copies, 3 availability zones | 1 | 12 nines | No |
| GRS | 6 copies (3 LRS primary + 3 LRS secondary) | 2 | 16 nines | No (only after failover) |
| RA-GRS | Same as GRS | 2 | 16 nines | Yes (read-only) |
| GZRS | 6 copies (3 ZRS primary + 3 LRS secondary) | 2 | 16 nines | No (only after failover) |
| RA-GZRS | Same as GZRS | 2 | 16 nines | Yes (read-only) |

Key points:
- **LRS** is cheapest, protects against drive/rack failure. Not protected against datacenter-level disaster.
- **ZRS** protects against datacenter failure (3 zones in one region). No cross-region protection.
- **GRS/GZRS** replicate to a paired region ~hundreds of miles away. Secondary is **not readable** unless you choose RA- variants or initiate a failover.
- **RA-GRS/RA-GZRS**: The secondary endpoint is readable at `<accountname>-secondary.blob.core.windows.net`. Data may be slightly stale (RPO ~15 minutes).
- **Failover**: You can initiate account failover to make the secondary the new primary. The secondary region type becomes LRS after failover (GRS geo-replication is lost until you reconfigure).

#### Access Keys and Shared Access Signatures (SAS)

- **Access keys**: Two 512-bit keys per storage account. Full access to all data. Rotate regularly. Store in Key Vault.
- **Shared Access Signature (SAS)**: Delegated access with constrained permissions, services, resource types, IP ranges, time windows, and protocols.

**Three types of SAS:**

| SAS Type | Backed by | Scope | Revocation |
|---|---|---|---|
| Account SAS | Storage account key | Account-wide (services, resource types) | Rotate the key |
| Service SAS | Storage account key | Single service (blob, file, queue, table) | Rotate the key or use stored access policy |
| User Delegation SAS | Entra ID credentials | Blob and Data Lake only | Revoke the user delegation key |

- **User Delegation SAS** is the recommended option — it uses Entra ID instead of account keys, so it follows the principle of least privilege.
- **Stored Access Policy**: Defined on a container, queue, table, or file share. A service SAS can reference it, which lets you modify permissions or revoke access without regenerating the SAS. You can have up to 5 stored access policies per container.

```
# Generate a user delegation SAS (requires RBAC data-plane role)
az storage blob generate-sas --account-name <acct> \
  --container-name <container> --name <blob> \
  --permissions r --expiry 2026-04-01T00:00Z \
  --auth-mode login --as-user

# Generate an account SAS
az storage account generate-sas --account-name <acct> \
  --permissions rl --services b --resource-types co \
  --expiry 2026-04-01T00:00Z
```

#### Storage Account Networking

- **Public endpoint (default)**: Accessible from the internet with proper authentication.
- **Firewalls and virtual networks**: Restrict access to selected VNets/subnets (service endpoints) and/or IP ranges. Default action: Deny.
- **Private endpoints**: A private IP in your VNet that connects to the storage account over Azure Private Link. Traffic stays on the Microsoft backbone. Eliminates public exposure.
- **Service endpoints vs Private endpoints:**

| Feature | Service Endpoint | Private Endpoint |
|---|---|---|
| Traffic path | Optimized route over Azure backbone | Private IP in your VNet |
| Public IP | Still uses public IP of storage | No public IP needed |
| On-premises access | No (VNet-only) | Yes (via VPN/ExpressRoute to VNet) |
| DNS | No change | Requires private DNS zone |
| Cost | Free | Charged per hour + data processed |

#### Identity-Based Access for Azure Files

- Azure Files supports identity-based authentication for SMB access via:
  - **On-premises AD DS** (joined via Entra Connect)
  - **Microsoft Entra Domain Services** (managed domain service)
  - **Microsoft Entra Kerberos** (for hybrid identities, cloud-only)
- Share-level permissions set via RBAC (Storage File Data SMB Share Reader/Contributor/Elevated Contributor).
- Directory/file-level permissions set via Windows NTFS ACLs (using `icacls` or Windows Explorer).
- NFS shares (premium tier only) use Linux POSIX permissions, no identity-based auth.

#### Azure Blob Storage

**Container access levels:**
- **Private** (default): No anonymous access. All requests require authentication.
- **Blob**: Anonymous read access for blobs only (must know the exact URL).
- **Container**: Anonymous read access for blobs and container listing.
- Note: As of 2024, new storage accounts disable anonymous access by default (`AllowBlobPublicAccess = false`). The exam may still test this.

**Access tiers:**

| Tier | Use Case | Access Cost | Storage Cost | Min Duration |
|---|---|---|---|---|
| Hot | Frequently accessed | Lowest | Highest | None |
| Cool | Infrequently accessed (30+ days) | Moderate | Lower | 30 days |
| Cold | Rarely accessed (90+ days) | Higher | Even lower | 90 days |
| Archive | Long-term retention (180+ days) | Highest (rehydration required) | Lowest | 180 days |

- **Archive tier**: Blobs are offline. Must **rehydrate** to Hot or Cool before reading. Rehydration can take up to **15 hours** (Standard priority) or **1 hour** (High priority, more expensive).
- **Default account tier**: Set at account level (Hot or Cool). Individual blobs can override.
- **Early deletion charges**: Moving a blob out of Cool/Cold/Archive before the minimum duration incurs charges.

**Lifecycle management:**
- Rule-based policies to automatically transition blobs between tiers or delete them.
- Rules filter by blob type, prefix, and last modified/accessed/created date.
- Example: Move blobs to Cool after 30 days, to Archive after 180 days, delete after 365 days.
- Can apply to base blobs, snapshots, and versions independently.

**Blob versioning:**
- Automatically maintains previous versions when a blob is overwritten or deleted.
- Each version has a unique version ID. Previous versions are immutable.
- Can promote a previous version to be the current version.

**Soft delete:**
- **Blob soft delete**: Retains deleted blobs for a specified period (1-365 days). Recover with Undelete operation.
- **Container soft delete**: Retains deleted containers for 1-365 days.
- These are independent settings. Enabling one does not enable the other.

#### Azure Files

- Fully managed SMB (2.1, 3.0, 3.1.1) and NFS (4.1) file shares.
- **Standard tier**: HDD-backed, LRS/ZRS/GRS/GZRS. Billed on used capacity.
- **Premium tier**: SSD-backed, LRS/ZRS only. Billed on provisioned capacity.
- **Share snapshots**: Point-in-time read-only copies of the file share. Incremental. Maximum 200 snapshots per share. Taken at share level, not individual file level.
- **Soft delete for file shares**: Retains deleted shares for 1-365 days. Must be enabled at the storage account level.

#### AzCopy and Storage Explorer

- **AzCopy**: Command-line tool for high-performance data transfer to/from Azure Storage. Supports SAS tokens and Entra ID authentication. Key operations: `azcopy copy`, `azcopy sync`, `azcopy make` (create container).
- **Azure Storage Explorer**: GUI tool (desktop application) for managing storage. Uses AzCopy under the hood for transfers. Supports Entra ID, SAS, access keys, and connection strings.
- **Object replication**: Asynchronously copies block blobs between a source and destination storage account. Requires versioning and change feed enabled on both accounts. Does NOT copy snapshots, blob index tags, or blobs in Archive tier.

### Hands-On Focus Areas

- Create a storage account with ZRS redundancy
- Configure a firewall rule allowing only a specific VNet subnet
- Generate both an account SAS and a user delegation SAS
- Create a lifecycle management policy with tier transitions
- Enable blob soft delete and container soft delete with different retention periods
- Use AzCopy to copy data between containers with a SAS token
- Configure a private endpoint for a storage account and set up DNS resolution
- Enable blob versioning and restore a previous version

### Tricky Areas

- **GRS secondary is not readable by default**: You need **RA-GRS** or **RA-GZRS** for read access to the secondary without failover. This is the single most tested storage redundancy question.
- **Archive tier rehydration**: You cannot read an archived blob directly. You must change its tier first. Copy-based rehydration (copy to a new blob in Hot/Cool) is also an option.
- **Object replication prerequisites**: Both source and destination need blob versioning AND change feed enabled. Only block blobs. Destination can be a different tier.
- **Stored access policies give revocation control**: Without a stored access policy, the only way to revoke a service SAS is to rotate the storage account key (which invalidates ALL SAS tokens from that key).
- **Premium storage redundancy limits**: Premium file shares and premium block blobs only support LRS and ZRS — NOT GRS or GZRS.
- **Lifecycle management rules do not run instantly**: Rules are evaluated once per day. Changes may take up to 24 hours to apply.

### Sample Questions

**Q2.1:** Your company stores financial reports in blob storage. Reports older than 90 days are rarely accessed. Reports older than 1 year must be retained for compliance but are never accessed unless audited. What is the most cost-effective configuration?

**Answer:** Create a lifecycle management policy with two rules: (1) transition blobs to **Cool** tier after 90 days, and (2) transition blobs to **Archive** tier after 365 days. Archive provides the lowest storage cost for data that is retained but almost never read. Setting the account default tier to Hot ensures frequently accessed recent reports are served efficiently.

**Q2.2:** You have a storage account with GRS redundancy. An application needs to read data from the secondary region during normal operation (not just during failover). What should you change?

**Answer:** Change the redundancy from **GRS** to **RA-GRS** (Read-Access Geo-Redundant Storage). Standard GRS only allows reading from the secondary after a failover. RA-GRS provides a read-only secondary endpoint (`-secondary.blob.core.windows.net`) that is always available.

**Q2.3:** You generated a Service SAS token for a container and shared it with a partner. You now need to revoke their access immediately without affecting other applications that use SAS tokens from the same key. What should you do?

**Answer:** If the Service SAS is associated with a **stored access policy**, modify the policy to set the expiry to a past time or delete the policy. This instantly revokes the SAS. If there is no stored access policy, the only option is to rotate the storage account access key, which would revoke ALL SAS tokens generated with that key — affecting other applications. This is why stored access policies are recommended.

---

## Domain 3: Deploy and Manage Azure Compute Resources (20-25%)

This is the largest domain by breadth — it spans ARM templates, Bicep, virtual machines, containers, and App Service. Expect 10-13 questions across these subtopics. The exam tests both conceptual understanding and practical configuration.

### Key Concepts

#### ARM Templates and Bicep

**ARM Templates (JSON):**
- Declarative, idempotent infrastructure-as-code for Azure.
- Key sections: `$schema`, `contentVersion`, `parameters`, `variables`, `resources`, `outputs`.
- **Parameters**: Input values at deployment time. Support types, defaults, allowed values, constraints.
- **Variables**: Computed values derived from parameters or other values. Simplify templates.
- **Resources**: The actual Azure resources to deploy. Each has `type`, `apiVersion`, `name`, `location`, `properties`.
- **Outputs**: Values returned after deployment (e.g., a public IP address, a connection string).
- **Deployment modes**: `Incremental` (default, adds/updates resources) vs `Complete` (deletes resources not in the template from the resource group — dangerous).
- **Linked templates**: Reference other templates via URL. Used for modular deployments.
- **Template functions**: `resourceGroup()`, `subscription()`, `concat()`, `parameters()`, `variables()`, `reference()`, `resourceId()`.

**Bicep:**
- Domain-specific language that compiles to ARM JSON. Cleaner syntax.
- `param`, `var`, `resource`, `output`, `module` keywords.
- **Modules**: Bicep equivalent of linked templates — reference other `.bicep` files.
- **Convert**: `az bicep decompile --file template.json` (JSON to Bicep), `az bicep build --file template.bicep` (Bicep to JSON).
- **Export**: `az group export --name <rg>` exports existing resources as an ARM template.

```
# Deploy an ARM template
az deployment group create --resource-group <rg> \
  --template-file template.json --parameters @params.json

# Deploy a Bicep file
az deployment group create --resource-group <rg> \
  --template-file main.bicep --parameters location=eastus

# What-if analysis (preview changes without deploying)
az deployment group what-if --resource-group <rg> \
  --template-file main.bicep
```

#### Virtual Machines

**VM sizes and series:**
- **B-series**: Burstable, for variable workloads.
- **D-series**: General purpose.
- **E-series**: Memory optimized.
- **F-series**: Compute optimized.
- **N-series**: GPU-enabled.
- Resizing a VM may require a stop/deallocate if the new size is not available in the current hardware cluster.

**Managed Disks:**

| Disk Type | IOPS (max) | Use Case |
|---|---|---|
| Ultra | 160,000 | IO-intensive workloads |
| Premium SSD v2 | 80,000 | Production, latency-sensitive |
| Premium SSD | 20,000 | Production databases |
| Standard SSD | 6,000 | Web servers, dev/test |
| Standard HDD | 2,000 | Backup, archival |

- Disks can be resized up (never down).
- **OS disk**: Contains the operating system. Cannot be detached while VM is running.
- **Data disks**: Additional disks. Can be attached/detached without stopping the VM (hot attach).
- **Temporary disk**: Local SSD, ephemeral, data lost on stop/deallocate. Mounted at `/dev/sdb` (Linux) or `D:` (Windows). Do NOT store important data here.

**Azure Disk Encryption (ADE):**
- Uses BitLocker (Windows) or DM-Crypt (Linux) to encrypt OS and data disks.
- Keys stored in Azure Key Vault.
- Alternatively, **Server-Side Encryption (SSE)** with platform-managed or customer-managed keys encrypts data at rest at the storage service level (enabled by default).
- ADE encrypts within the VM guest OS; SSE encrypts at the storage infrastructure level. They can be used together.

**Availability:**

| Feature | Fault Domains | Update Domains | SLA |
|---|---|---|---|
| Availability Set | 2-3 | 5-20 | 99.95% |
| Availability Zone | Zone-level isolation | N/A | 99.99% |
| Single VM (Premium SSD) | N/A | N/A | 99.9% |

- **Availability Sets**: Distribute VMs across fault domains (separate racks) and update domains (separate maintenance windows) within a single datacenter.
- **Availability Zones**: Physically separate datacenters within a region. Provide the highest SLA. VMs in different zones are protected against datacenter-level failures.
- Availability Sets and Availability Zones are **mutually exclusive** — a VM cannot be in both.
- You must place a VM in an Availability Set at **creation time** — it cannot be added later.

**Virtual Machine Scale Sets (VMSS):**
- Auto-scale identical VMs based on metrics (CPU, memory, custom metrics) or schedules.
- **Orchestration modes**: Uniform (identical VMs, higher scale) vs Flexible (mix VM sizes, zone-spanning).
- Scaling policies: scale-out (add instances), scale-in (remove instances), with cooldown periods.
- **Upgrade policies**: Manual, Rolling, Automatic.
- **Reimaging**: Rebuilds a VM from the original image. Useful for patching in VMSS.

**Moving VMs:**
- Between resource groups: Use `az resource move`. Moves the resource ID, not the physical location.
- Between regions: Use **Azure Resource Mover** or redeploy. Not a simple "move" operation.
- Between subscriptions: Supported for most resources. Both subscriptions must be in the same Entra tenant.
- Between availability zones: Requires redeployment (cannot move a running VM between zones).

#### Containers

**Azure Container Registry (ACR):**
- Private Docker registry in Azure. Tiers: Basic, Standard, Premium.
- **Premium features**: Geo-replication, private endpoints, content trust (image signing), retention policies.
- Build images directly in ACR: `az acr build --registry <acr> --image <name>:<tag> .`
- Authentication: `az acr login`, admin account (not recommended for prod), service principal, managed identity.

```
az acr create --resource-group <rg> --name <acr> --sku Standard
az acr build --registry <acr> --image myapp:v1 .
az acr login --name <acr>
docker push <acr>.azurecr.io/myapp:v1
```

**Azure Container Instances (ACI):**
- Fastest way to run a container in Azure — no cluster management.
- Supports Linux and Windows containers.
- **Container groups**: Multiple containers on the same host, sharing network and storage (similar to Kubernetes pods).
- Networking: Public IP or deploy into a VNet (private).
- Restart policies: `Always`, `OnFailure`, `Never`.
- Mounting volumes: Azure File share, emptyDir, gitRepo, secret.
- Billing: Per-second based on vCPU and memory used.

```
az container create --resource-group <rg> --name <name> \
  --image <acr>.azurecr.io/myapp:v1 \
  --cpu 1 --memory 1.5 --ports 80 \
  --registry-login-server <acr>.azurecr.io \
  --registry-username <user> --registry-password <pass>
```

**Azure Container Apps:**
- Serverless container platform built on Kubernetes (but you don't manage the cluster).
- Supports scale-to-zero, KEDA-based autoscaling (HTTP, queue-driven, custom).
- **Revisions**: Immutable snapshots of a Container App version. Useful for blue/green deployments and traffic splitting.
- **Dapr integration**: Built-in support for microservices patterns (service discovery, pub/sub, state management).
- **Container Apps Environment**: Shared boundary for related container apps (shared VNet, logging).
- Ingress: Internal (within the environment) or external (public).

#### Azure App Service

**App Service Plans:**

| Tier | Features | Scaling |
|---|---|---|
| Free / Shared | Shared infrastructure, no SLA, no custom domains (Shared supports custom domains) | No scale-out |
| Basic | Dedicated VMs, custom domains, SSL | Manual scale up to 3 instances |
| Standard | Autoscale, deployment slots, daily backups | Up to 10 instances |
| Premium v3 | Enhanced performance, more instances, VNet integration | Up to 30 instances |
| Isolated (ASE) | Runs in your VNet, highest scale/isolation | Up to 100 instances |

- **Scale up**: Change the plan tier/size (more CPU/RAM per instance).
- **Scale out**: Add more instances (manual or autoscale). Rules based on metrics with cooldown periods.
- Multiple apps can share a single App Service Plan — they share the same VM instances and resources.

**Deployment Slots:**
- Available in **Standard tier and above**.
- Create non-production slots (staging, testing) that are fully functional App Service instances.
- **Swap**: Exchange the content and configuration of two slots. The swap targets the routing rules, NOT a redeployment.
- **Slot-specific settings**: Some settings (connection strings, app settings) can be marked "sticky" — they stay with the slot and are NOT swapped.
- **Traffic routing**: Gradually route a percentage of traffic to a slot for canary testing.
- **Auto-swap**: Automatically swap a slot to production after deployment.
- Swapping warms up the target slot first, reducing cold-start downtime.

**Custom Domains and TLS/SSL:**
- Map a custom domain via CNAME (subdomain) or A record (apex domain) + TXT verification record.
- **App Service Managed Certificate**: Free, auto-renewed SSL cert for custom domains. Standard tier and above. Does not support wildcard or apex domains (now supports apex on some tiers).
- **Bring your own certificate**: Upload a PFX certificate or import from Key Vault.
- **Enforce HTTPS**: "HTTPS Only" toggle redirects all HTTP traffic to HTTPS.
- **Minimum TLS version**: Configurable (1.0, 1.1, 1.2). Set to 1.2 for security.

**App Service Backup:**
- Available in **Standard tier and above**.
- Backs up app configuration, file content, and connected databases.
- Requires a linked Azure Storage account and container.
- Maximum **10 GB** total (app + database).
- **Scheduled or manual** backups. Retention up to 30 days.
- Partial backups supported (exclude certain files/folders).

**Networking:**
- **VNet integration**: Outbound connectivity from App Service to resources in a VNet. Requires a dedicated subnet.
- **Hybrid Connections**: Connect to on-premises resources via a relay agent, without VPN.
- **Access restrictions**: Allow/deny inbound traffic by IP, VNet/subnet, service tag, or HTTP header.
- **Private endpoint**: Inbound private connectivity — App Service gets a private IP in your VNet.

### Hands-On Focus Areas

- Deploy a VM with two data disks, place it in an Availability Zone
- Create a VMSS with autoscale rules based on CPU percentage
- Build and push a container image to ACR, then deploy to ACI
- Create an App Service with a staging deployment slot and perform a swap
- Deploy an ARM template with parameters; use `what-if` to preview
- Decompile an ARM template to Bicep
- Configure App Service VNet integration and access restrictions
- Enable Azure Disk Encryption on a VM with Key Vault

### Tricky Areas

- **ARM template deployment modes**: Complete mode deletes resources not in the template. This destroys resources. Incremental is the safe default. The exam may describe a scenario where resources disappear — the answer is Complete mode was used.
- **Availability Set timing**: A VM must be placed in an Availability Set at creation. You cannot add an existing VM to a set.
- **Deployment slots swap behavior**: Swap does NOT redeploy. It swaps routing. Slot-sticky settings (connection strings marked "Deployment slot setting") do NOT move during swap — they stay with the slot.
- **App Service Plan sharing**: If one app in a shared plan spikes, it affects ALL apps on that plan. The exam tests whether you know this and when to use separate plans.
- **Container Apps vs ACI**: Container Apps supports scale-to-zero and revision-based deployment. ACI is simpler but does not auto-scale. The exam may ask which to choose for event-driven workloads (answer: Container Apps).
- **ACR admin account**: Designed for dev/test only. For production, use service principal or managed identity. The exam expects you to know this.

### Sample Questions

**Q3.1:** You deploy an ARM template in Complete mode to a resource group that contains a VM, a storage account, and a VNet. The template only defines the VM and the storage account. What happens to the VNet?

**Answer:** The VNet is **deleted**. Complete mode removes any resource in the resource group that is not defined in the template. Incremental mode (the default) would leave the VNet untouched. This is why Complete mode should be used with extreme caution.

**Q3.2:** You have an App Service in the Standard tier with a production slot and a staging slot. A connection string named `DbConn` is marked as a "Deployment slot setting" in the staging slot. What happens to `DbConn` when you swap staging and production?

**Answer:** The `DbConn` value stays with the staging slot. When settings are marked as "Deployment slot setting" (slot-sticky), they do not move during a swap. The staging slot's `DbConn` remains pointed at the staging database, and the production slot retains its own `DbConn` value. This prevents accidentally pointing production at a staging database after a swap.

**Q3.3:** You need to run a containerized batch processing job that executes once per day and takes about 20 minutes to complete. You want to minimize cost. Which Azure service should you use?

**Answer:** **Azure Container Instances (ACI)** with restart policy set to `Never`. ACI bills per second, so you only pay for the 20 minutes of execution. There is no idle cost between runs. Azure Container Apps could also work (and would scale to zero), but ACI is simpler and more cost-effective for a simple batch job without complex scaling requirements. You would use Azure Logic Apps or Azure Automation to trigger the ACI container on a schedule.

---

## Domain 4: Implement and Manage Virtual Networking (15-20%)

This domain tests your ability to design and troubleshoot Azure networking. Expect 8-10 questions on VNets, peering, NSGs, load balancing, DNS, and connectivity troubleshooting. This is where many candidates struggle because the topics interact in complex ways.

### Key Concepts

#### Virtual Networks (VNets) and Subnets

- A VNet is an isolated network in Azure, scoped to a single region and single subscription.
- **Address space**: One or more CIDR blocks (e.g., `10.0.0.0/16`). RFC 1918 private ranges recommended.
- **Subnets**: Subdivisions of the VNet address space. Resources are deployed into subnets.
- **Reserved addresses per subnet**: 5 addresses (first 4 + last 1). A `/29` subnet gives only 3 usable IPs.
  - `.0` = Network address
  - `.1` = Default gateway
  - `.2`, `.3` = Azure DNS mapping
  - `.255` = Broadcast
- **System routes**: Azure automatically creates routes for VNet traffic, internet, and VNet peering.
- Subnets within the same VNet can communicate with each other by default (no NSG needed, unless you add one that blocks it).

#### VNet Peering

- Connects two VNets so resources communicate using private IPs.
- **Regional peering**: Between VNets in the same region. Free for data transfer.
- **Global peering**: Between VNets in different regions. Data transfer is charged.
- Peering is **non-transitive**: If VNet-A peers with VNet-B, and VNet-B peers with VNet-C, VNet-A cannot reach VNet-C through VNet-B unless you set up explicit peering or use a hub-spoke topology with a network appliance/Azure Firewall.
- Peering must be established from **both sides** — each VNet must create a peering link to the other.
- **Address space overlap**: VNets with overlapping address spaces **cannot** be peered. This is the most common peering configuration error.
- **Allow gateway transit**: A peered VNet can use the other VNet's VPN gateway to reach on-premises. Configured on the hub VNet.
- **Use remote gateways**: Configured on the spoke VNet to use the hub's gateway.

```
az network vnet peering create --name VNetA-to-VNetB \
  --resource-group <rg> --vnet-name VNetA \
  --remote-vnet /subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.Network/virtualNetworks/VNetB \
  --allow-vnet-access true --allow-forwarded-traffic true
```

#### Public IP Addresses

| Feature | Basic SKU | Standard SKU |
|---|---|---|
| Assignment | Static or Dynamic | Static only |
| Availability Zones | Not supported | Zone-redundant by default |
| Security | Open by default | Closed by default (needs NSG) |
| Load Balancer | Basic LB | Standard LB (required) |

- Basic SKU is being retired — Standard SKU is the recommended option.
- A Standard public IP assigned to a VM requires an NSG on the NIC or subnet — otherwise all traffic is blocked by default.

#### User-Defined Routes (UDRs)

- Override Azure's default system routes.
- Assigned to subnets via a **route table**.
- Each route specifies: address prefix, next hop type (`VirtualNetworkGateway`, `VNetPeering`, `VirtualAppliance`, `Internet`, `None`).
- **Common use case**: Force all internet-bound traffic through an Azure Firewall or NVA (forced tunneling). Set `0.0.0.0/0` next hop to the NVA's private IP.
- **`None` next hop**: Drops the traffic (black-hole route).
- **IP forwarding**: Must be enabled on the NVA's NIC for it to forward traffic.

#### Network Security Groups (NSGs)

- Stateful packet filter applied to **NICs** or **subnets** (or both).
- Rules have: priority (100-4096, lower = evaluated first), direction (inbound/outbound), source, destination, port, protocol, action (Allow/Deny).
- **Default rules** (cannot be deleted, lowest priority):
  - Allow VNet-to-VNet traffic
  - Allow Azure Load Balancer probes
  - Deny all other inbound
  - Allow outbound to VNet and Internet
  - Deny all other outbound
- When NSGs are applied at both NIC and subnet level, **both** are evaluated. Inbound: subnet NSG first, then NIC NSG. Outbound: NIC NSG first, then subnet NSG. Traffic must be allowed by both.
- **Effective security rules**: View the combined result of all NSGs applied to a NIC (`az network nic list-effective-nsg`).

#### Application Security Groups (ASGs)

- Logical grouping of VM NICs for use as source/destination in NSG rules.
- Lets you write rules like "Allow traffic from WebServers ASG to DbServers ASG on port 1433" instead of managing individual IP addresses.
- VMs in an ASG must be in the same VNet.
- A NIC can belong to multiple ASGs.

**NSG vs ASG:**

| Feature | NSG | ASG |
|---|---|---|
| Purpose | Filter traffic (allow/deny rules) | Group VMs for use in NSG rules |
| Applied to | NIC or subnet | Used as source/destination in NSG rules |
| Contains rules | Yes | No (not a filter itself) |
| Used independently | Yes | No (used within NSG rules) |

#### Azure Bastion

- Managed PaaS service for secure RDP/SSH access to VMs directly through the Azure portal, without exposing VMs to the public internet.
- Deployed into a dedicated subnet named exactly **AzureBastionSubnet** (minimum /26).
- No need for public IPs on the VMs, no NSGs for RDP/SSH, no jump boxes.
- SKUs: Basic (limited features) and Standard (IP-based connect, shareable links, upload/download).
- Uses port 443 (HTTPS) from your browser — firewalls typically allow this.

#### Service Endpoints vs Private Endpoints

| Feature | Service Endpoint | Private Endpoint |
|---|---|---|
| How it works | Extends VNet identity to Azure service | Creates a private IP (NIC) in your VNet |
| Traffic path | Stays on Azure backbone, but uses public IP | Uses private IP in your VNet |
| Service exposure | Service still has a public endpoint | Can disable public endpoint entirely |
| On-prem access | No (VNet only) | Yes (via VPN/ExpressRoute) |
| DNS requirements | None | Private DNS zone needed |
| Granularity | Per service (all storage accounts in a region) | Per resource (specific storage account) |
| Cost | Free | Per hour + data processed |

#### Azure DNS

- **Public DNS zones**: Host your domain's DNS records in Azure. Authoritative DNS.
- **Private DNS zones**: Name resolution within VNets. Not resolvable from the internet.
  - Link private zones to VNets (auto-registration for VMs optional).
  - Auto-registration: VMs in linked VNets get DNS records created automatically.
  - A private DNS zone can be linked to multiple VNets, but a VNet can only have one auto-registration zone.
- Record types: A, AAAA, CNAME, MX, NS, PTR, SOA, SRV, TXT.
- **Alias record sets**: Point directly to an Azure resource (public IP, Traffic Manager, CDN, or another DNS record in the same zone). Automatically update when the target resource's IP changes. Supported for A, AAAA, and CNAME records at the zone apex.

```
az network dns zone create --resource-group <rg> --name contoso.com
az network dns record-set a add-record --resource-group <rg> \
  --zone-name contoso.com --record-set-name www --ipv4-address 1.2.3.4

az network private-dns zone create --resource-group <rg> --name private.contoso.com
az network private-dns link vnet create --resource-group <rg> \
  --zone-name private.contoso.com --name mylink \
  --virtual-network <vnet-id> --registration-enabled true
```

#### Load Balancing

**Azure Load Balancer (Layer 4 — TCP/UDP):**

| Feature | Basic SKU | Standard SKU |
|---|---|---|
| Backend pool | NIC-based, single availability set | Any VMs in a single VNet |
| Health probes | TCP, HTTP | TCP, HTTP, HTTPS |
| Availability Zones | Not supported | Zone-redundant, zonal |
| SLA | No SLA | 99.99% |
| Security | Open by default | Closed by default (NSG required) |
| Outbound rules | No | Yes |

- **Frontend IP**: Public (public-facing load balancer) or Private (internal load balancer).
- **Backend pool**: Set of VMs or VMSS instances receiving traffic.
- **Health probes**: Determine which backend instances are healthy. Unhealthy instances stop receiving traffic.
- **Load-balancing rules**: Map frontend IP:port to backend pool:port. Distribution mode: 5-tuple hash (default), source IP affinity (2-tuple or 3-tuple).
- **Inbound NAT rules**: Forward traffic from a specific frontend port to a specific VM (e.g., port 50001 to VM1:3389, port 50002 to VM2:3389).
- **Outbound rules (Standard only)**: Control SNAT for outbound internet connectivity from backend pool VMs.
- **Internal load balancer**: Frontend has a private IP. Used for load balancing within a VNet (e.g., between web tier and app tier).

**Troubleshooting load balancing:**
- If VMs are not receiving traffic, check: health probe status, NSG rules (Standard LB requires NSG allowing traffic), backend pool membership, and load-balancing rule configuration.
- Use **Azure Monitor metrics** for Load Balancer: Health Probe Status, Data Path Availability, SNAT Connection Count.

### Hands-On Focus Areas

- Create a VNet with multiple subnets; establish peering between two VNets
- Configure an NSG with rules using ASGs as source/destination
- Create a UDR to force traffic through an NVA
- Deploy Azure Bastion and connect to a VM without a public IP
- Create a Standard public load balancer with health probes and backend pool
- Create an internal load balancer for a multi-tier application
- Configure a private DNS zone with auto-registration linked to a VNet
- Set up a private endpoint for a storage account with a private DNS zone
- Use Network Watcher to troubleshoot connectivity (IP flow verify, next hop, connection troubleshoot)

### Tricky Areas

- **Peering is not transitive**: This is the most commonly tested networking concept. VNet-A peered to VNet-B, and VNet-B peered to VNet-C, does NOT mean VNet-A can reach VNet-C.
- **Overlapping address spaces block peering**: If two VNets have any overlapping CIDR range, peering fails.
- **Standard public IP default deny**: Unlike Basic SKU, Standard public IPs are secure by default. If you attach one to a VM without an NSG allowing traffic, all inbound traffic is blocked.
- **NSG at subnet AND NIC**: Both are evaluated. Traffic must pass BOTH. A common exam question asks what happens when subnet NSG allows traffic but NIC NSG denies it — answer: traffic is denied.
- **5 reserved IPs per subnet**: A /28 subnet = 16 addresses - 5 reserved = 11 usable. This is tested in capacity planning questions.
- **Private DNS auto-registration limit**: A VNet can only link to ONE private DNS zone with auto-registration enabled. It can link (without auto-registration) to up to 1000 zones.
- **Service endpoints do not help on-premises**: Traffic from on-premises cannot use service endpoints. Only private endpoints work for on-premises access to Azure services.

### Sample Questions

**Q4.1:** VNet-A (10.1.0.0/16) is peered with VNet-B (10.2.0.0/16). VNet-B is peered with VNet-C (10.3.0.0/16). A VM in VNet-A tries to communicate with a VM in VNet-C but fails. What is the cause and how do you fix it?

**Answer:** VNet peering is **non-transitive**. VNet-A's peering with VNet-B does not extend to VNet-C. To fix this, you must create a direct peering between VNet-A and VNet-C, or deploy a network virtual appliance/Azure Firewall in VNet-B and configure UDRs to route traffic through it (hub-spoke topology).

**Q4.2:** You have a subnet with an NSG that allows inbound TCP port 443 from the internet. A VM in that subnet also has an NSG on its NIC that denies all inbound traffic except port 22. Can HTTPS traffic reach the VM?

**Answer:** **No**. When NSGs are applied at both subnet and NIC levels, traffic must be allowed by both. The subnet NSG allows port 443, but the NIC NSG only allows port 22 and denies everything else. The NIC NSG blocks the HTTPS traffic. You need to add a rule to the NIC NSG allowing port 443.

**Q4.3:** Your on-premises network connects to Azure via VPN. You need on-premises servers to access an Azure SQL Database using a private IP address, without the traffic going over the public internet. Should you use a service endpoint or a private endpoint?

**Answer:** **Private endpoint**. Service endpoints only work for traffic originating from within a VNet — they do not extend to on-premises networks. A private endpoint creates a private IP address in the VNet, and since on-premises is connected via VPN, the on-premises servers can reach the private IP through the VPN tunnel. You must also configure DNS (private DNS zone or on-premises DNS forwarder) to resolve the SQL Server's FQDN to the private IP.

---

## Domain 5: Monitor and Maintain Azure Resources (10-15%)

This is the smallest domain by weight (5-8 questions) but it covers two critical areas: monitoring with Azure Monitor and data protection with Azure Backup/Site Recovery. Do not underestimate it — these questions are often scenario-heavy and require understanding multiple interacting components.

### Key Concepts

#### Azure Monitor

Azure Monitor is the unified monitoring platform for all Azure resources.

**Core components:**

```
Data Sources --> Data Platform --> Consumption

Metrics (numeric, time-series)  --> Metrics Explorer, Alerts, Dashboards
Logs (structured, query-based)  --> Log Analytics Workspace, Alerts, Workbooks
```

**Metrics:**
- Numeric time-series data. Collected automatically for most Azure resources.
- Stored for **93 days** by default.
- Viewed in **Metrics Explorer**: Select resource, metric namespace, metric, aggregation (Avg, Min, Max, Sum, Count).
- Near real-time (1-minute granularity).
- Examples: VM CPU percentage, storage account transaction count, App Service response time.

**Logs (Log Analytics):**
- Rich, structured log data stored in a **Log Analytics workspace**.
- Queried using **Kusto Query Language (KQL)**.
- Sources: diagnostic settings, VM agents (Azure Monitor Agent), activity logs, application logs.
- Retention: 30 days free, configurable up to 730 days (charged).

**Diagnostic settings**: Configure where monitoring data is sent for each resource.
- Destinations: Log Analytics workspace, Storage account (for archival), Event Hub (for streaming to third-party tools).
- Each resource can have multiple diagnostic settings, but each destination can only be targeted once per setting.

**Essential KQL for the exam:**

```kusto
// Filter VM heartbeats in the last hour
Heartbeat
| where TimeGenerated > ago(1h)
| summarize count() by Computer

// Find failed requests in App Service
AppServiceHTTPLogs
| where ScStatus >= 400
| summarize count() by CsUriStem, ScStatus
| order by count_ desc

// Query activity log for delete operations
AzureActivity
| where OperationNameValue contains "delete"
| where ActivityStatusValue == "Success"
| project TimeGenerated, Caller, ResourceGroup, OperationNameValue
```

#### Alert Rules

**Alert types:**
- **Metric alerts**: Based on metric thresholds (e.g., CPU > 80% for 5 minutes). Near real-time.
- **Log search alerts**: Based on KQL query results exceeding a threshold. Evaluated at a defined frequency.
- **Activity log alerts**: Based on Azure control-plane events (e.g., VM deallocated, resource deleted). Includes Service Health alerts.

**Alert components:**
1. **Scope**: The target resource(s).
2. **Condition**: The signal and threshold logic.
3. **Action group**: What happens when the alert fires — email, SMS, webhook, Azure Function, Logic App, ITSM, Automation Runbook.
4. **Alert processing rules** (formerly action rules): Modify alert behavior without changing the alert rule itself. Use cases: suppress alerts during maintenance windows, add action groups to all alerts in a resource group.

**Alert states**: `New` (default) > `Acknowledged` > `Closed`. Only metric and log alerts have states. Activity log alerts are stateless.

**Severity levels**: 0 (Critical), 1 (Error), 2 (Warning), 3 (Informational), 4 (Verbose).

#### Azure Monitor Insights

- **VM Insights**: Performance and dependency monitoring for VMs. Requires Azure Monitor Agent. Shows CPU, memory, disk, network metrics and a dependency map (which processes connect to which endpoints).
- **Storage Insights**: Unified view of storage account performance, capacity, and availability.
- **Network Insights**: Topology view, connectivity monitoring, traffic analytics, diagnostic tools.
- These are pre-built monitoring experiences — you do not configure them from scratch; you enable them.

#### Azure Network Watcher

- Suite of networking diagnostic tools. Automatically enabled per region when you create a VNet.

**Key tools:**
- **IP Flow Verify**: Tests if a packet is allowed or denied to/from a VM. Shows which NSG rule is responsible.
- **Next Hop**: Shows the next hop for traffic from a VM. Identifies routing issues (UDR, system route, or no route).
- **Connection Troubleshoot**: End-to-end connectivity check between source and destination. Shows latency and whether the connection succeeds.
- **NSG Flow Logs**: Logs all IP traffic flowing through an NSG. Stored in a storage account. Analyzed with Traffic Analytics.
- **Connection Monitor**: Continuous monitoring of connectivity between endpoints (VMs, URLs, IP addresses). Alerts on reachability/latency degradation.
- **Packet Capture**: Capture network packets on a VM for analysis. Requires Network Watcher Agent extension.
- **Topology**: Visual diagram of the network resources in a resource group.

#### Azure Backup

**Key components:**

| Component | Purpose |
|---|---|
| Recovery Services vault | Container for backup data (VMs, SQL, Files, on-prem). Supports GRS/LRS/ZRS. |
| Backup vault | Newer vault type for Azure Blobs, Azure Disks, Azure Database for PostgreSQL. |
| Backup policy | Defines schedule (daily/weekly/monthly/yearly) and retention rules. |
| MARS agent | Microsoft Azure Recovery Services agent for file/folder backup from Windows machines. |
| MABS | Microsoft Azure Backup Server for more complex on-prem workloads. |

**What can be backed up:**

| Workload | Vault Type | Agent/Extension |
|---|---|---|
| Azure VM (full) | Recovery Services vault | VM snapshot extension (agentless) |
| Azure VM (files/folders) | Recovery Services vault | MARS agent |
| Azure File shares | Recovery Services vault | Share snapshots |
| SQL Server in Azure VM | Recovery Services vault | SQL backup extension |
| Azure Blobs | Backup vault | Operational/vaulted backup |
| Azure Managed Disks | Backup vault | Incremental snapshots |
| On-premises files | Recovery Services vault | MARS agent |

**Backup policies:**
- **Schedule**: Daily, weekly. Enhanced policy supports multiple backups per day (every 4, 6, 8, or 12 hours) for Azure VMs.
- **Retention**: Daily (7-9999 days), weekly, monthly, yearly backup points. Instant restore: 1-5 days (snapshot-based, fast recovery).
- **GRS vs LRS for the vault**: GRS replicates backup data to a paired region (default). LRS is cheaper but no cross-region protection. Choose BEFORE adding backup items — cannot be changed after items are protected.

**Backup operations:**
- **On-demand backup**: `az backup protection backup-now` — takes an immediate backup outside the scheduled policy.
- **Restore options for VMs**: Create new VM, Replace existing VM disk, Restore disks (then build VM manually), Cross-Region Restore (if GRS vault).
- **File-level recovery**: Mount the recovery point as a drive on a machine, browse and copy specific files.

```
# Enable backup for a VM
az backup protection enable-for-vm --resource-group <rg> \
  --vault-name <vault> --vm <vm-name> \
  --policy-name DefaultPolicy

# Trigger on-demand backup
az backup protection backup-now --resource-group <rg> \
  --vault-name <vault> --container-name <container> \
  --item-name <vm-name> --retain-until 2026-04-30

# List recovery points
az backup recoverypoint list --resource-group <rg> \
  --vault-name <vault> --container-name <container> \
  --item-name <vm-name> --output table
```

#### Azure Site Recovery (ASR)

- **Disaster recovery** service that replicates VMs from a primary region to a secondary region.
- **Not the same as Azure Backup**: Backup is for data recovery (accidental deletion, corruption). Site Recovery is for business continuity (regional outage).
- **Replication**: Continuous replication of VM disks to the secondary region. RPO typically < 15 minutes.
- **Recovery plans**: Orchestrate the failover of multiple VMs in a specific order with pre/post scripts. Define groups of VMs that fail over together.
- **Test failover**: Run a failover drill to the secondary region WITHOUT affecting production. Uses an isolated VNet. Critical for DR validation.
- **Failover**: Actual cutover to the secondary region. Can be planned (no data loss) or unplanned (potential data loss).
- **Failback**: After the primary region recovers, reprotect and fail back.

**Backup reports:**
- Configure diagnostic settings on the Recovery Services vault to send data to a Log Analytics workspace.
- Use the **Backup Reports** feature in the Backup center for cross-vault, cross-subscription reporting.
- **Backup alerts**: Configure alerts for backup failures, soft-delete operations, and security events via Azure Monitor.

### Hands-On Focus Areas

- Create a Log Analytics workspace and configure diagnostic settings for a VM and storage account
- Write KQL queries to analyze VM performance and identify failed operations
- Create a metric alert for VM CPU > 80% with an action group that sends email
- Create an alert processing rule to suppress alerts during a maintenance window
- Enable VM Insights and review the dependency map
- Use Network Watcher IP Flow Verify to test NSG rules; use Next Hop to diagnose routing
- Create a Recovery Services vault and configure a backup policy for Azure VMs
- Perform a backup and restore (both full VM and file-level recovery)
- Set up Azure Site Recovery replication between two regions and run a test failover

### Tricky Areas

- **Diagnostic settings are per-resource**: There is no single switch to enable diagnostics for all resources. You configure them individually (or use Azure Policy with `DeployIfNotExists` to automate).
- **Activity log vs Resource logs**: Activity log captures control-plane operations (who created/deleted what). Resource logs capture data-plane operations (who accessed which blob). Different tables in KQL.
- **Alert processing rules vs alert rules**: Alert rules define WHEN to fire. Alert processing rules modify WHAT happens when an alert fires (add action group, suppress notifications). The exam tests whether you know the difference.
- **Recovery Services vault redundancy is locked**: Once you start protecting items, you cannot change vault redundancy from GRS to LRS or vice versa. Set it BEFORE adding backups.
- **Site Recovery vs Backup**: An exam question about "business continuity during a regional outage" is asking for Site Recovery, not Backup. A question about "recovering accidentally deleted data" is asking for Backup.
- **Soft delete for backup**: Enabled by default on Recovery Services vaults. Deleted backup data is retained for 14 additional days. You cannot immediately free up storage — this is by design to protect against ransomware.
- **Cross-Region Restore**: Only available for GRS vaults. Lets you restore a VM in the paired region even without a failover event. Often tested as a way to deploy in a secondary region for testing.
- **Network Watcher IP Flow Verify**: Only tests NSG rules. It does NOT test UDRs, firewall rules, or DNS. Use Next Hop for routing issues and Connection Troubleshoot for end-to-end checks.

### Sample Questions

**Q5.1:** You need to be notified whenever someone deletes a resource in a specific resource group. The alert should send an email and trigger an Azure Automation runbook. What should you configure?

**Answer:** Create an **Activity Log alert** scoped to the resource group with the condition set to the operation `Microsoft.Resources/subscriptions/resourceGroups/delete` or more broadly any `Delete` operation. Attach an **action group** that includes both an email action and an Automation runbook action. Activity log alerts are the correct type for control-plane operations like resource deletion.

**Q5.2:** You have Azure VMs in East US. You need to ensure the VMs can be recovered in West US if the entire East US region goes down. The RPO must be less than 1 hour. What should you configure?

**Answer:** Configure **Azure Site Recovery** to replicate the VMs from East US to West US. ASR provides continuous replication with an RPO typically under 15 minutes, which satisfies the < 1 hour requirement. Azure Backup alone would not satisfy this because it does not provide continuous replication to a secondary region — it only stores backup snapshots. Also create a **recovery plan** to orchestrate the failover order and run a **test failover** to validate.

**Q5.3:** You need to suppress all alert notifications for resources in a resource group named `maintenance-rg` every Saturday from 2:00 AM to 6:00 AM for planned patching. How should you configure this?

**Answer:** Create an **alert processing rule** (not an alert rule) scoped to the `maintenance-rg` resource group. Configure the rule type as **suppression** with a recurring schedule: every Saturday from 02:00 to 06:00. Alert processing rules allow you to modify alert behavior without changing individual alert rules. This is more scalable than disabling/re-enabling each alert rule.

---

## Exam Strategy Summary

| Domain | Weight | Likely Questions | Focus On |
|---|---|---|---|
| 1. Identities & Governance | 20-25% | 10-13 | RBAC roles/scopes, Azure Policy effects, Entra user/group types |
| 2. Storage | 15-20% | 8-10 | Redundancy options, SAS types, access tiers, lifecycle mgmt |
| 3. Compute | 20-25% | 10-13 | ARM/Bicep deployment modes, VM availability, App Service slots |
| 4. Networking | 15-20% | 8-10 | Peering transitivity, NSG evaluation order, service vs private endpoints |
| 5. Monitor & Maintain | 10-15% | 5-8 | Alert types, Backup vs Site Recovery, Network Watcher tools |

**Total**: ~50-60 questions, 100 minutes, passing score approximately 700/1000.

**Exam format**: Multiple choice, multiple answer, drag-and-drop, case studies, and potentially active (lab-based) questions. The active questions require performing tasks in a live Azure environment.

**Key study tips:**
- The exam favors scenario-based reasoning over memorization. Understand WHY you would choose one option over another.
- Pay attention to tier requirements — many features are only available at Standard/Premium tiers.
- CLI commands appear in questions. You don't need to memorize every flag, but know the main commands (`az vm`, `az network`, `az storage`, `az backup`, `az policy`, `az role`).
- Read all answer choices carefully — the exam often includes plausible-sounding options that are wrong for a subtle reason (wrong scope, wrong effect, wrong SKU).
