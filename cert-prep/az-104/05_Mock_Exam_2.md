# AZ-104: Mock Exam 2 (Advanced Difficulty)

## 50 Questions — 100 Minutes — Harder Than the Real Exam

---

## Exam Instructions

- This mock exam contains **50 questions** across all five AZ-104 domains.
- **Time yourself: 100 minutes** (2 minutes per question on average — tighter than the real exam's 120 minutes for 40-60 questions).
- Answer ALL questions before checking the answer key.
- Do NOT look at the answers while taking the exam — simulate real conditions.
- Use the answer sheet at the end of the questions section to record your answers.
- Scoring guide is at the bottom.

```
Total Questions:   50
Time Limit:        100 minutes
Passing Score:     70% (35/50)
Difficulty:        Advanced (harder than the real AZ-104)
```

```mermaid
pie title Question Distribution by Domain
    "Identities & Governance (11)" : 11
    "Storage (9)" : 9
    "Compute Resources (11)" : 11
    "Virtual Networking (10)" : 10
    "Monitor & Maintain (9)" : 9
```

### Question Types

| Type | Count |
|------|-------|
| Standard MCQ (1 correct answer) | ~30 |
| Multi-select (2-3 correct answers) | ~10 |
| Ordering/Sequencing | ~5 |
| Scenario-based (complex setup) | ~5 |

---

## Questions

---

### Question 1

Your company has the following management group hierarchy:

```
Tenant Root Group
├── MG-Corp
│   ├── MG-Production
│   │   ├── Sub-ProdA
│   │   └── Sub-ProdB
│   └── MG-Development
│       └── Sub-DevA
└── MG-Sandbox
    └── Sub-Sandbox1
```

You assign an Azure Policy at the **MG-Corp** level that denies creation of public IP addresses. A developer in **Sub-Sandbox1** reports they also cannot create public IPs and asks you to fix it.

What should you tell the developer?

- A. Create an exemption for Sub-Sandbox1 at the MG-Corp level.
- B. The policy does not apply to Sub-Sandbox1 because it is under MG-Sandbox, not MG-Corp. Investigate another cause.
- C. Move Sub-Sandbox1 under MG-Development to inherit different policies.
- D. Assign an override policy at the MG-Sandbox level to negate the MG-Corp policy.

---

### Question 2

You are creating a custom RBAC role for a team of database administrators who need to manage Azure SQL databases but must NOT be able to delete them. The role should also allow reading all resources in the subscription.

Which combination of properties should you use in the custom role definition? (Select TWO.)

- A. `"Actions": ["Microsoft.Sql/servers/databases/*", "*/read"]` with `"NotActions": ["Microsoft.Sql/servers/databases/delete"]`
- B. `"Actions": ["Microsoft.Sql/servers/databases/write", "Microsoft.Sql/servers/databases/read", "*/read"]`
- C. `"Actions": ["Microsoft.Sql/*", "*/read"]` with `"NotActions": ["Microsoft.Sql/servers/databases/delete"]`
- D. `"AssignableScopes": ["/subscriptions/<sub-id>"]`
- E. `"AssignableScopes": ["/"]`

---

### Question 3

A colleague assigns the **Owner** role to a service principal at the subscription scope. They then assign a **Deny assignment** that blocks `Microsoft.Authorization/roleAssignments/write` for that same service principal.

What happens when the service principal tries to create a new role assignment?

- A. The operation succeeds because Owner has full permissions including Microsoft.Authorization/*.
- B. The operation fails because deny assignments always take precedence over role assignments.
- C. The operation fails only if the deny assignment was created by Azure Blueprints; user-created deny assignments are ignored.
- D. The operation succeeds because deny assignments cannot be applied to service principals.

---

### Question 4

Your organization has three Azure subscriptions. You need to ensure that all virtual machines across all three subscriptions are tagged with a `CostCenter` tag before they can be created. If a VM is created without the tag, the deployment must fail.

What is the MOST efficient way to implement this?

- A. Assign the built-in policy "Require a tag and its value on resources" to each of the three subscriptions individually.
- B. Create a management group containing all three subscriptions and assign the built-in policy "Require a tag on resources" with the tag name parameter set to `CostCenter` at the management group level.
- C. Create an Azure Automation runbook that checks for tags every 5 minutes and deletes non-compliant VMs.
- D. Configure a subscription-level resource lock on each subscription that prevents untagged resource creation.

---

### Question 5

You are reviewing Conditional Access policies in your Microsoft Entra ID tenant. You have the following policies:

- **Policy A**: Requires MFA for all users accessing Azure portal. State: **On**.
- **Policy B**: Excludes the "Break-Glass" group from all Conditional Access. State: **On**.
- **Policy C**: Blocks access from all countries except the US and UK. State: **Report-only**.

A user in the Break-Glass group attempts to sign in from Germany to the Azure portal. What happens?

- A. Access is blocked because Policy C blocks non-US/UK countries.
- B. Access is granted without MFA because Policy B excludes them from all policies.
- C. Access is granted but MFA is required because Policy A still applies; Policy B only excludes from its own scope.
- D. Access is blocked because Conditional Access policies are cumulative and the most restrictive applies.

---

### Question 6

You need to configure Microsoft Entra Privileged Identity Management (PIM) for the **Contributor** role on a production subscription. The requirements are:

- Eligible assignments only (no permanent active assignments)
- Maximum activation duration of 2 hours
- Require justification and ticket number on activation
- Require approval from the Security team for activation

Place the following steps in the correct order to configure this:

1. Configure the role settings to require justification and ticket information
2. Navigate to PIM and select Azure Resources
3. Select the production subscription
4. Configure approval settings and add the Security team as approvers
5. Set maximum activation duration to 2 hours
6. Add members as "Eligible" for the Contributor role
7. Navigate to the Contributor role settings

- A. 2, 3, 7, 5, 1, 4, 6
- B. 2, 3, 6, 7, 5, 1, 4
- C. 2, 7, 3, 5, 1, 4, 6
- D. 2, 3, 7, 1, 5, 6, 4

---

### Question 7

You manage an Entra ID tenant with 500 users. You need to perform a quarterly access review of all users who have the **Global Administrator** role. The review must:

- Run automatically every 90 days
- Remove access if reviewers do not respond within 14 days
- Require the users' managers to perform the review

You discover that 3 of the 8 Global Administrators do not have a manager assigned in Entra ID.

What happens to those 3 users when the review period ends without a response?

- A. Their access is automatically removed because the "if reviewer doesn't respond" action is set to remove access.
- B. Their access remains unchanged because they have no assigned reviewer (no manager), so the review item is skipped.
- C. The access review fails entirely because not all users have reviewers assigned.
- D. A fallback reviewer must be configured; without one, the review cannot be created.

---

### Question 8

You are managing licenses in your Entra ID tenant. You have a dynamic group called `SalesTeam` with the membership rule:

```
user.department -eq "Sales" -and user.accountEnabled -eq true
```

You assign a Microsoft 365 E5 license to this group. A user named `Alex` is in the Sales department but their account is currently disabled.

What happens when you enable Alex's account?

- A. Alex is immediately added to the group and receives the E5 license within seconds.
- B. Alex is added to the group after the dynamic membership rule is re-evaluated (which can take minutes to hours), then the license is assigned.
- C. Alex must be manually added to the group even though it is dynamic because license-assigned groups require manual membership.
- D. Alex receives the license but is not added to the group because license assignment and group membership are independent.

---

### Question 9

Your company's Azure Policy team has created the following policy definition:

```json
{
  "if": {
    "allOf": [
      {
        "field": "type",
        "equals": "Microsoft.Compute/virtualMachines"
      },
      {
        "field": "Microsoft.Compute/virtualMachines/storageProfile.osDisk.managedDisk.storageAccountType",
        "notIn": ["Standard_LRS", "StandardSSD_LRS"]
      }
    ]
  },
  "then": {
    "effect": "deny"
  }
}
```

A developer tries to deploy a VM with a **Premium_LRS** OS disk. What is the result?

- A. The deployment succeeds because Premium_LRS is a valid managed disk type.
- B. The deployment is denied because Premium_LRS is not in the allowed list.
- C. The deployment succeeds but a non-compliance event is logged.
- D. The deployment is denied only if the policy is assigned with the "DoNotEnforce" enforcement mode disabled.

---

### Question 10

You need to delegate the ability to manage Azure Policy assignments to a team but prevent them from creating or modifying policy definitions. They also need to be able to read all resources.

Which built-in role satisfies this requirement with the LEAST privilege?

- A. Resource Policy Contributor
- B. Contributor
- C. Security Admin
- D. There is no single built-in role; you must create a custom role.

---

### Question 11

You have a subscription with the following resource hierarchy:

```
Subscription (Tag: Environment=Production)
└── Resource Group: RG-App (Tag: Environment=Staging)
    └── Virtual Machine: VM1 (No tags)
```

You assign a policy with the `modify` effect to automatically append the `Environment` tag from the resource group to resources that don't have it.

After remediation runs, what is the `Environment` tag value on VM1?

- A. Production (inherited from the subscription)
- B. Staging (appended from the resource group via the modify policy)
- C. VM1 will have no Environment tag because tags are not inherited in Azure.
- D. Both Production and Staging will be applied as a multi-value tag.

---

### Question 12

You create a storage account with the following configuration:

- **Redundancy**: RA-GRS (Read-Access Geo-Redundant Storage)
- **Region**: East US (paired region: West US)
- **Account kind**: StorageV2

During normal operations (no failover), you attempt to read a blob from the secondary endpoint using the URL `https://mystorageaccount-secondary.blob.core.windows.net/mycontainer/myblob`.

The blob was written 2 minutes ago. What is the expected behavior?

- A. The read succeeds and returns the latest version of the blob because RA-GRS provides synchronous replication.
- B. The read may fail or return stale data because RA-GRS replication is asynchronous with a typical lag of up to 15 minutes.
- C. The read fails because the secondary endpoint is only accessible during a failover event.
- D. The read succeeds with the latest data because the SLA guarantees a maximum replication lag of 60 seconds.

---

### Question 13

You have a storage account using **GRS** (not RA-GRS). A regional outage occurs in the primary region. You need to access your data.

Put the following steps in the correct order to perform an account failover:

1. Wait for Microsoft to declare the primary region as unrecoverable, OR initiate a customer-managed failover
2. Update your application connection strings to use the new primary endpoint
3. Acknowledge that data written after the last sync time may be lost
4. After failover completes, the secondary becomes the new primary (now LRS)
5. Consider reconfiguring redundancy back to GRS after failover

- A. 3, 1, 4, 2, 5
- B. 1, 3, 4, 2, 5
- C. 1, 4, 3, 2, 5
- D. 3, 1, 2, 4, 5

---

### Question 14

You are using AzCopy to transfer files from an on-premises Linux server to Azure Blob Storage. The storage account has a hierarchical namespace enabled (Azure Data Lake Storage Gen2). You need to preserve POSIX ACLs during the transfer.

Which authentication method MUST you use?

- A. SAS token
- B. Storage account access key
- C. Microsoft Entra ID (OAuth)
- D. Any of the above; ACL preservation is independent of authentication method.

---

### Question 15

You configure a blob storage lifecycle management rule with the following JSON:

```json
{
  "rules": [
    {
      "name": "archiveOldBlobs",
      "enabled": true,
      "type": "Lifecycle",
      "definition": {
        "filters": {
          "blobTypes": ["blockBlob"],
          "prefixMatch": ["logs/"]
        },
        "actions": {
          "baseBlob": {
            "tierToArchive": {
              "daysAfterModificationGreaterThan": 90
            },
            "delete": {
              "daysAfterModificationGreaterThan": 365
            }
          }
        }
      }
    }
  ]
}
```

A blob at path `logs/2024/january/app.log` was last modified 100 days ago. A user tries to download this blob. What happens?

- A. The download succeeds immediately because the blob is still in the Hot tier.
- B. The download fails with a 409 error because the blob has been moved to Archive tier and must be rehydrated first.
- C. The download succeeds but is slower because Azure automatically rehydrates on demand.
- D. The download fails because archived blobs are deleted after 90 days.

---

### Question 16

You have an Azure File share mounted on three Azure VMs using SMB 3.0. The storage account is configured with a private endpoint in VNet-A. A fourth VM in VNet-B (no peering with VNet-A) needs to access the same file share.

What is the SIMPLEST solution that maintains private connectivity? (Select TWO that together form the solution.)

- A. Create a VNet peering between VNet-A and VNet-B.
- B. Create a second private endpoint for the storage account in VNet-B.
- C. Configure the private DNS zone to resolve the storage account name to the new private endpoint IP for VNet-B.
- D. Enable the storage account's public endpoint with "Allow access from selected virtual networks" and add VNet-B.
- E. Use Azure ExpressRoute to connect VNet-B to VNet-A.

---

### Question 17

You need to configure soft delete for an Azure Storage account that stores critical blobs. You enable blob soft delete with a 14-day retention period. You also enable container soft delete with a 7-day retention period.

A user accidentally deletes an entire container on Day 1. On Day 10, you attempt to recover the container and all its blobs.

What is the outcome?

- A. Both the container and all blobs are recovered because blob soft delete retention (14 days) has not expired.
- B. Neither the container nor the blobs can be recovered because container soft delete (7 days) has expired, and blobs inside a soft-deleted container follow the container's retention.
- C. The container cannot be recovered (7-day retention expired), but individual blobs can be recovered since blob soft delete has 14 days.
- D. The container is recovered because deleting a container automatically extends the retention to the longer of the two periods.

---

### Question 18

You are configuring Azure File Sync for a branch office. The file server has 2 TB of data. You set up cloud tiering with a volume free space policy of 20%. The server has a 500 GB drive.

After initial sync completes, approximately how much data is stored locally on the server?

- A. All 2 TB because cloud tiering only affects files not accessed after the initial sync.
- B. Approximately 400 GB (80% of the 500 GB drive, with 20% kept free).
- C. Exactly 500 GB — the drive will be completely full.
- D. Approximately 100 GB — only the most recently accessed files, keeping 80% free.

---

### Question 19

You create a shared access signature (SAS) for a blob container with the following parameters:

- Permissions: Read, List
- Start time: 2026-03-15T00:00Z
- Expiry time: 2026-03-20T00:00Z
- Allowed IP: 10.0.0.0/24
- Protocol: HTTPS only

On March 17, a user at IP address 10.0.0.50 tries to upload a blob using this SAS token over HTTPS. What happens?

- A. The upload succeeds because the IP is within the allowed range and the SAS is valid.
- B. The upload fails because the SAS only grants Read and List permissions, not Write.
- C. The upload fails because SAS tokens cannot restrict by IP address.
- D. The upload fails because the SAS has expired.

---

### Question 20

You need to copy 50 TB of data from an on-premises NAS to Azure Blob Storage. Your internet connection is 1 Gbps. You need the data migrated within 3 days.

Which approach should you use?

- A. Use AzCopy over the 1 Gbps connection. At theoretical maximum throughput, 50 TB would take approximately 4.6 days, so request a temporary bandwidth increase.
- B. Use Azure Data Box. Order it, load the data, ship it to Azure, and the data will be available within 3 days.
- C. Use Azure Import/Export service with your own hard drives.
- D. Use Azure Data Box, but note that the entire process (ordering, shipping, loading, return shipping, data upload) typically takes 7-10 business days, so you cannot meet the 3-day requirement with any single solution.

---

### Question 21

You need to deploy a VM using an ARM template. The template includes a custom script extension that must run AFTER the VM is fully provisioned. You examine the following template snippet:

```json
{
  "type": "Microsoft.Compute/virtualMachines/extensions",
  "apiVersion": "2023-03-01",
  "name": "[concat(variables('vmName'), '/CustomScript')]",
  "location": "[parameters('location')]",
  "dependsOn": [
    "[resourceId('Microsoft.Compute/virtualMachines', variables('vmName'))]"
  ],
  "properties": {
    "publisher": "Microsoft.Azure.Extensions",
    "type": "CustomScript",
    "typeHandlerVersion": "2.1",
    "settings": {
      "fileUris": ["https://raw.githubusercontent.com/company/scripts/main/setup.sh"],
      "commandToExecute": "sh setup.sh"
    }
  }
}
```

The deployment fails with an error that the script cannot be downloaded. The VM has no public IP and is in a subnet with an NSG that blocks all outbound internet traffic. What is the BEST fix that maintains security?

- A. Add an outbound NSG rule allowing HTTPS traffic to the Internet.
- B. Store the script in an Azure Storage account with a private endpoint in the same VNet, and update the `fileUris` to use the private endpoint URL with a SAS token.
- C. Add a public IP to the VM temporarily, run the script, then remove the public IP.
- D. Use the `protectedSettings` property to embed the script inline instead of downloading it.

---

### Question 22

You need to deploy 500 identical VMs across three Azure regions for a batch processing workload. Each region should have at least 150 VMs. The VMs need to be deployed and removed daily.

Which compute solution is MOST cost-effective and operationally efficient?

- A. Deploy three VM Scale Sets (one per region) using Spot instances with a max price set to -1, using Azure Resource Manager templates with a single deployment.
- B. Deploy 500 individual VMs using a for-each loop in Bicep across three regions.
- C. Deploy three VM Scale Sets with regular pay-as-you-go VMs and use auto-scaling to reduce to 0 at night.
- D. Use Azure Batch with Spot VM pools across three regions.

---

### Question 23

You manage a Virtual Machine Scale Set (VMSS) with 10 instances running a web application. The VMSS uses a **rolling upgrade policy** with the following settings:

- Max batch percentage: 20%
- Max unhealthy instance percentage: 20%
- Max unhealthy upgraded instance percentage: 20%
- Pause time between batches: 10 seconds

You update the VMSS model with a new VM image. During the rolling upgrade, 1 instance in the first batch fails to come up healthy.

What happens?

- A. The rolling upgrade continues because 1 failed instance out of 10 (10%) is below the 20% max unhealthy threshold.
- B. The rolling upgrade is paused and eventually rolled back because the max unhealthy upgraded instance percentage (20%) is calculated per batch, and 1 out of 2 (50%) in the batch exceeds 20%.
- C. The rolling upgrade continues but skips the failed instance, upgrading the remaining instances.
- D. The entire VMSS is rolled back to the previous image version.

---

### Question 24

You are deploying an application using Azure Container Apps. The application needs:

- External HTTPS ingress on port 443
- Minimum of 2 replicas always running
- Scale up to 10 replicas based on HTTP request volume
- Zero-downtime deployments using traffic splitting

You deploy revision 1 and later deploy revision 2. You want to send 20% of traffic to revision 2 for canary testing.

Which Container Apps configuration is correct?

- A. Set the ingress to "external" with target port 443, enable revision mode "multiple", configure traffic splitting with 80% to revision 1 and 20% to revision 2, and set min replicas to 2 and max replicas to 10 on each revision.
- B. Set the ingress to "external" with target port 443, enable revision mode "single", and use deployment slots similar to App Service for canary testing.
- C. Set the ingress to "internal" with target port 443, enable revision mode "multiple", and use Azure Front Door for traffic splitting.
- D. Set the ingress to "external" with target port 8443, enable revision mode "multiple", and Azure automatically handles port translation to 443.

---

### Question 25

You deploy an Azure App Service Web App in the **Standard S1** tier. You configure VNet Integration with a subnet in VNet-A. The web app needs to communicate with a SQL Server VM in VNet-B, which is peered with VNet-A.

The web app cannot connect to the SQL Server VM. Which of the following could be the cause? (Select TWO.)

- A. VNet Integration in the Standard tier only supports regional VNet integration, and VNet-B is in a different region than the App Service.
- B. The subnet delegated to the App Service does not have a large enough address space (it needs at least a /26).
- C. The VNet peering between VNet-A and VNet-B does not have "Allow forwarded traffic" enabled, and VNet Integration uses forwarded traffic.
- D. The NSG on VNet-B's subnet is blocking inbound traffic from the App Service subnet.
- E. The App Service needs a Hybrid Connection instead of VNet Integration to reach resources in a peered VNet.

---

### Question 26

You have a Bicep template with the following snippet:

```bicep
@minValue(1)
@maxValue(10)
param instanceCount int

@allowed([
  'Standard_B2s'
  'Standard_D2s_v3'
  'Standard_D4s_v3'
])
param vmSize string

resource vmss 'Microsoft.Compute/virtualMachineScaleSets@2023-03-01' = {
  name: 'myVmss'
  location: resourceGroup().location
  sku: {
    name: vmSize
    capacity: instanceCount
  }
  properties: {
    upgradePolicy: {
      mode: 'Automatic'
    }
    // ... other properties
  }
}

output vmssId string = vmss.id
output capacityDeployed int = vmss.sku.capacity
```

You deploy with `instanceCount = 5` and `vmSize = 'Standard_D2s_v3'`. After deployment, you manually scale the VMSS to 8 instances in the portal. You then re-deploy the same Bicep template with the same parameters.

What happens to the VMSS instance count?

- A. It stays at 8 because Bicep detects no change in the template parameters.
- B. It is reset to 5 because the template declares `capacity: instanceCount` and instanceCount is 5.
- C. The deployment fails because of a conflict between the desired state and the actual state.
- D. It stays at 8 because Bicep only manages properties that have changed since the last template deployment.

---

### Question 27

You need to deploy an Azure Kubernetes Service (AKS) cluster with the following requirements:

- Nodes must not have public IP addresses
- The cluster API server must only be accessible from your corporate network (10.0.0.0/8)
- Pods must be able to reach Azure PaaS services without going through the public internet

Which combination of features should you configure? (Select THREE.)

- A. Private AKS cluster (private API server endpoint)
- B. Azure CNI networking with network policy enabled
- C. Authorized IP ranges on the API server set to 10.0.0.0/8
- D. VNet service endpoints or private endpoints for Azure PaaS services
- E. Kubenet networking with a UDR to force tunnel all traffic
- F. HTTP application routing add-on

---

### Question 28

You create an Azure VM with the following configuration:

- Size: Standard_D4s_v3 (4 vCPUs, 16 GB RAM)
- OS disk: Premium SSD P30 (5000 IOPS, 200 MB/s throughput)
- Data disk 1: Premium SSD P20 (2300 IOPS, 150 MB/s throughput)
- Data disk 2: Premium SSD P20 (2300 IOPS, 150 MB/s throughput)
- No host caching on data disks

The Standard_D4s_v3 VM size has a maximum uncached disk throughput of **3200 IOPS / 48 MB/s**.

If both data disks are simultaneously performing I/O at maximum capacity, what is the TOTAL realized IOPS from the two data disks combined?

- A. 4600 IOPS (2300 + 2300) — each disk achieves its maximum.
- B. 3200 IOPS — the VM size limit throttles the combined disk IOPS.
- C. 2300 IOPS — Azure load-balances I/O, effectively using only one disk at a time.
- D. 5000 IOPS — the OS disk limit applies as the overall cap.

---

### Question 29

You have a VM running in the West US region. You need to configure Azure Site Recovery (ASR) for disaster recovery to the East US region. The VM has:

- 2 managed data disks (one Premium SSD, one Standard SSD)
- Accelerated networking enabled
- A custom script extension installed

After enabling replication, which of the following statements is TRUE?

- A. Both data disks are replicated regardless of disk type, accelerated networking is preserved in the target VM configuration, and the custom script extension is automatically reinstalled on failover.
- B. Both data disks are replicated, accelerated networking is preserved, but the custom script extension must be reapplied manually or via a recovery plan script.
- C. Only the Premium SSD disk is replicated by default; Standard SSD requires explicit inclusion. Accelerated networking and the extension are both preserved.
- D. All disks are replicated, but accelerated networking is not supported on the target side if the target VM size does not support it; and extensions are not replicated.

---

### Question 30

You are deploying VMs using cloud-init on Azure. Your cloud-init configuration includes:

```yaml
#cloud-config
package_upgrade: true
packages:
  - nginx
  - docker.io
runcmd:
  - systemctl enable nginx
  - systemctl start nginx
write_files:
  - path: /etc/nginx/sites-available/default
    content: |
      server {
        listen 80;
        location / {
          proxy_pass http://localhost:8080;
        }
      }
```

You deploy the VM and notice nginx is running but serving the default page, not your custom configuration. What is the MOST LIKELY cause?

- A. The `write_files` module runs before the `packages` module. When nginx is installed, it overwrites the custom configuration file with its default.
- B. The `runcmd` module runs before `write_files`, so nginx starts with the default config.
- C. cloud-init cannot write to files owned by packages that haven't been installed yet.
- D. The YAML indentation is incorrect, causing the `write_files` directive to be ignored.

---

### Question 31

You manage an App Service running on a **Premium v3 P1v3** plan. The app needs to connect to an on-premises SQL Server through a Site-to-Site VPN. The VPN gateway is in VNet-Hub. The App Service has regional VNet Integration with a subnet in VNet-Spoke, which is peered with VNet-Hub.

The app cannot reach the on-premises SQL Server. You verify that VMs in VNet-Spoke CAN reach the on-premises server. What is the MOST LIKELY cause?

- A. App Service VNet Integration does not support gateway transit through VNet peering. You need to integrate directly with VNet-Hub or use a Hybrid Connection.
- B. The app setting `WEBSITE_VNET_ROUTE_ALL` (or the equivalent "Route All" configuration) is not enabled, so only RFC 1918 traffic is routed through the VNet, but the on-prem route requires gateway transit which needs this setting.
- C. Premium v3 does not support VNet Integration.
- D. The App Service needs a dedicated public IP to communicate through the VPN gateway.

---

### Question 32

You have two VNets that need to be peered:

- **VNet-A**: Address space 10.1.0.0/16, in Subscription A, East US
- **VNet-B**: Address space 10.1.0.0/16, in Subscription B, West US

You attempt to create a global VNet peering between them. What happens?

- A. The peering is created successfully because cross-subscription and cross-region peering is fully supported.
- B. The peering creation fails because the address spaces overlap (both use 10.1.0.0/16).
- C. The peering is created but only non-overlapping subnets can communicate.
- D. The peering creation fails because cross-subscription peering requires the VNets to be in the same region.

---

### Question 33

You configure the following network architecture:

```
Internet → Azure Load Balancer (Standard, Public) → Backend Pool (2 VMs)
            VM1: NIC in Subnet-A (NSG-A attached to subnet)
            VM2: NIC in Subnet-A (NSG-A attached to subnet)
```

NSG-A has the following inbound rules:

| Priority | Name | Source | Destination | Port | Action |
|----------|------|--------|-------------|------|--------|
| 100 | AllowHTTP | Internet | Any | 80 | Allow |
| 200 | AllowHealthProbe | AzureLoadBalancer | Any | 80 | Allow |
| 300 | DenyAll | Any | Any | Any | Deny |

The load balancer has an HTTP health probe on port 80 checking path `/health`. VM1 responds to the health probe; VM2 does not.

What happens to traffic destined for port 80?

- A. All traffic is sent to VM1 only; VM2 is marked as unhealthy and receives no traffic.
- B. Traffic is split 50/50 between VM1 and VM2 because the NSG allows port 80 from the Internet.
- C. No traffic reaches either VM because the DenyAll rule at priority 300 blocks the health probes.
- D. Traffic reaches both VMs, but VM2 returns errors to clients.

---

### Question 34

You configure forced tunneling on a subnet by creating a UDR (User-Defined Route) with:

- Address prefix: 0.0.0.0/0
- Next hop type: Virtual network gateway

The virtual network gateway has a Site-to-Site VPN connection to your on-premises network. You deploy a VM in this subnet that needs to reach an Azure Storage account.

What happens when the VM tries to access the storage account's public endpoint?

- A. Traffic goes directly to the storage account because Azure platform traffic is always excluded from UDRs.
- B. Traffic is forced through the VPN gateway to on-premises, then routes back through the on-premises internet connection to reach the storage account's public endpoint.
- C. Traffic fails completely because the UDR creates a routing loop.
- D. Traffic goes directly to the storage account because Azure has implicit system routes for Azure services that take precedence over UDRs.

---

### Question 35

You configure the following:

- VNet-A (10.0.0.0/16) with a subnet (10.0.1.0/24)
- A Network Virtual Appliance (NVA) VM at 10.0.1.4 in the subnet
- IP forwarding enabled on the NVA's NIC in Azure portal
- A UDR attached to another subnet routing 10.2.0.0/16 → Virtual Appliance → 10.0.1.4

Traffic from VMs in the UDR-attached subnet destined for 10.2.0.0/16 is being dropped at the NVA. The NVA is a Linux VM. What is the MOST LIKELY cause?

- A. The NVA's NSG is blocking the forwarded traffic.
- B. IP forwarding is enabled in Azure, but `net.ipv4.ip_forward` is not set to `1` inside the Linux OS.
- C. The UDR is incorrect; you should use next hop type "VirtualNetwork" instead of "Virtual Appliance."
- D. The NVA needs a public IP address to forward traffic between subnets.

---

### Question 36

You configure Azure DNS Private Zones with the following setup:

- Private DNS Zone: `contoso.internal`
- Linked to VNet-A with **auto-registration enabled**
- Linked to VNet-B with **auto-registration disabled**

You deploy VM1 in VNet-A and VM2 in VNet-B. Which of the following statements is TRUE?

- A. VM1 gets an A record automatically; VM2 does not. Both VM1 and VM2 can resolve names in the `contoso.internal` zone.
- B. VM1 gets an A record automatically; VM2 does not. Only VM1 can resolve names in the `contoso.internal` zone.
- C. Both VM1 and VM2 get A records automatically because auto-registration applies to all linked VNets.
- D. Neither VM gets an A record because auto-registration only works with public DNS zones.

---

### Question 37

You have the following network setup:

```
VNet-Hub (10.0.0.0/16)
├── Peered with VNet-Spoke1 (10.1.0.0/16) — Hub: Allow Gateway Transit ✓, Spoke1: Use Remote Gateway ✓
├── Peered with VNet-Spoke2 (10.2.0.0/16) — Hub: Allow Gateway Transit ✓, Spoke2: Use Remote Gateway ✓
└── VPN Gateway in GatewaySubnet

VNet-Spoke1 and VNet-Spoke2 are NOT peered with each other.
```

Can VM-A in VNet-Spoke1 communicate with VM-B in VNet-Spoke2?

- A. Yes, because both spokes use the hub's gateway, and the hub acts as a transit network.
- B. No, because VNet peering is non-transitive. Even with gateway transit, spoke-to-spoke communication requires explicit peering or an NVA/Azure Firewall in the hub.
- C. Yes, but only if both VMs are in the same subnet address range.
- D. Yes, because "Allow Gateway Transit" automatically enables transitive routing between all peered VNets.

---

### Question 38

You deploy an Azure Application Gateway v2 with a WAF (Web Application Firewall) policy. The Application Gateway has:

- A public frontend IP
- A listener on port 443 with an SSL certificate
- A backend pool of 3 VMs on port 8080
- A health probe checking `/api/health` on port 8080 over HTTP

The health probe is failing for all 3 backend VMs, but you can successfully curl `http://<VM-IP>:8080/api/health` from another VM in the same VNet.

What is the MOST LIKELY cause? (Select TWO.)

- A. The Application Gateway's subnet does not have an NSG rule allowing inbound traffic from the GatewayManager service tag on ports 65503-65534 (v1) or 65200-65535 (v2).
- B. The VMs' NSG does not allow inbound traffic from the Application Gateway's subnet on port 8080.
- C. The health probe is configured to use HTTPS but the backend VMs are serving HTTP on port 8080.
- D. The Application Gateway requires a minimum subnet size of /24 and the current subnet is too small.
- E. The WAF policy is blocking the health probe requests because they don't include required headers.

---

### Question 39

You configure an Azure Standard Load Balancer with the following:

- Frontend: Public IP
- Backend pool: VM1, VM2, VM3
- Load balancing rule: Port 443, backend port 443, session persistence = None
- Health probe: TCP port 443, interval 5 seconds, unhealthy threshold 2

VM3 becomes unhealthy. While VM3 is unhealthy, you have an existing TCP connection from Client-X that was established with VM3 before it became unhealthy.

What happens to Client-X's existing connection?

- A. The connection is immediately reset and Client-X is redirected to VM1 or VM2.
- B. The existing connection continues until it naturally closes or times out, but no NEW connections are sent to VM3.
- C. The connection is immediately migrated to VM1 or VM2 transparently without the client knowing.
- D. The connection continues indefinitely because health probes only affect new connections, not existing flows.

---

### Question 40

You need to configure a VPN Gateway for a hybrid connection with the following requirements:

- Support both Point-to-Site and Site-to-Site VPN simultaneously
- Support IKEv2 and OpenVPN protocols for P2S
- Throughput of at least 1 Gbps
- Support active-active mode for high availability

Which VPN Gateway SKU is the MINIMUM that meets ALL these requirements?

- A. VpnGw1
- B. VpnGw2
- C. VpnGw2AZ
- D. VpnGw3

---

### Question 41

You have the following VNet peering configuration:

```
VNet-A (East US) ←→ VNet-B (East US): Regional peering
VNet-B (East US) ←→ VNet-C (West Europe): Global peering
```

VNet-A has no direct peering with VNet-C. You add a private endpoint for a storage account in VNet-C.

Can a VM in VNet-A resolve and access the storage account's private endpoint in VNet-C?

- A. Yes, because private endpoints are accessible across all peered VNets regardless of peering transitivity.
- B. No, because VNet peering is non-transitive and VNet-A has no peering with VNet-C. The VM cannot reach the private endpoint's IP.
- C. Yes, but only if you configure a private DNS zone linked to VNet-A.
- D. No, because private endpoints do not work with global VNet peering.

---

### Question 42

You configure Azure Monitor diagnostic settings for multiple resources. You send platform metrics and logs to the following destinations:

- A Log Analytics workspace (for querying and alerting)
- An Azure Storage account (for long-term archival)
- An Event Hub (for streaming to a third-party SIEM)

You notice that some resource logs are appearing in the Log Analytics workspace but NOT in the storage account. The storage account has no access issues.

What is the MOST LIKELY cause?

- A. You must create separate diagnostic settings for each destination; a single diagnostic setting cannot send to all three simultaneously.
- B. The specific log categories selected for the storage account destination are different from those selected for the Log Analytics workspace.
- C. Storage account archival has a delay of up to 24 hours.
- D. Platform logs cannot be sent to storage accounts; only metrics can be archived.

---

### Question 43

You write the following KQL query in Log Analytics:

```kql
Heartbeat
| where TimeGenerated > ago(1h)
| summarize LastHeartbeat = max(TimeGenerated) by Computer
| where LastHeartbeat < ago(5m)
| project Computer, LastHeartbeat, TimeSinceLastHeartbeat = now() - LastHeartbeat
| order by TimeSinceLastHeartbeat desc
```

What does this query return?

- A. All computers that have sent at least one heartbeat in the last hour but have NOT sent one in the last 5 minutes, sorted by how long ago their last heartbeat was, with the longest gap first.
- B. All computers that sent a heartbeat exactly 5 minutes ago.
- C. All computers that are currently healthy and sending heartbeats every 5 minutes.
- D. All computers sorted by their most recent heartbeat time, regardless of whether they are still active.

---

### Question 44

You configure an Azure Monitor alert rule with the following settings:

- **Signal**: Percentage CPU (metric)
- **Condition**: Average Percentage CPU > 90 for the last 5 minutes
- **Evaluation frequency**: 1 minute
- **Action group**: Send email to ops-team@company.com

The VM's CPU spikes to 95% for 3 minutes, drops to 60% for 1 minute, then spikes to 95% again for 2 minutes.

Does the alert fire?

- A. Yes, because the CPU was above 90% for a total of 5 minutes during the evaluation window.
- B. No, because the CPU was not CONTINUOUSLY above 90% for 5 minutes; the 1-minute dip resets the evaluation.
- C. It depends on the aggregation granularity. With 1-minute evaluation frequency and a 5-minute window, the average over any 5-minute sliding window must exceed 90%.
- D. Yes, because the alert fires as soon as CPU exceeds 90% for even 1 minute.

---

### Question 45

You configure Azure Backup for a VM with the following policy:

- Daily backup at 2:00 AM
- Instant restore snapshots retained for 5 days
- Daily recovery points retained for 30 days
- Weekly recovery points retained for 12 weeks
- Monthly recovery points retained for 12 months
- Yearly recovery points retained for 3 years

The VM is backed up for 6 months, then you delete the VM. You also want to delete all backup data. You attempt to delete the Recovery Services vault.

What must you do FIRST? (Put the steps in the correct order.)

1. Delete the backup data (which triggers a soft-delete period)
2. Stop backup for the VM with "Delete backup data"
3. Wait for the soft-delete period to expire (14 days) OR disable soft-delete and purge immediately
4. Unregister any remaining infrastructure servers
5. Delete the Recovery Services vault

- A. 2, 1, 3, 4, 5
- B. 2, 3, 4, 5
- C. 1, 3, 4, 5
- D. 4, 2, 3, 5

---

### Question 46

You are configuring Azure Site Recovery (ASR) for disaster recovery. You set up a replication policy with:

- RPO threshold: 60 minutes
- Recovery point retention: 24 hours
- App-consistent snapshot frequency: 4 hours

During a test failover, you need to recover to a specific point in time from 6 hours ago. You notice that the available recovery points are:

- Crash-consistent points every ~5-10 minutes
- App-consistent points every 4 hours
- Latest processed point (most recent)

Which recovery point should you select to MINIMIZE data loss while ensuring application databases are in a consistent state?

- A. The latest processed recovery point, because it is the most recent.
- B. The app-consistent point from 4 hours ago, because it guarantees database consistency even though it means more data loss than the latest point.
- C. The crash-consistent point closest to 6 hours ago, because crash-consistent points are generated more frequently.
- D. The app-consistent point from 8 hours ago, because you should always use the oldest app-consistent point for safety.

---

### Question 47

You are configuring Azure Monitor workbooks and need to create a visualization that shows the correlation between VM CPU usage and the number of failed requests in an App Service over the same time period.

Which approach is correct?

- A. Create a single workbook with two query steps — one querying the VM metrics from the Perf table and one querying App Service requests from the AppRequests table — and use a shared time range parameter to correlate them.
- B. You cannot visualize data from two different resource types in the same workbook; create two separate workbooks.
- C. Use Azure Dashboard instead; workbooks do not support cross-resource queries.
- D. Create a single KQL query that joins the Perf and AppRequests tables, but this only works if both resources report to the same Log Analytics workspace.

---

### Question 48

**Scenario**: Contoso Ltd. has the following environment:

- **Recovery Services vault** `RSV-Prod` in East US
- **VM1** in East US backed up to RSV-Prod with a daily backup policy
- **VM2** in West US backed up to RSV-Prod

A colleague tells you that they need to restore VM2 to a different subscription in the West US region using the latest recovery point.

Which statement is TRUE about this restore operation?

- A. You can restore VM2 to a different subscription directly from RSV-Prod because cross-subscription restore is supported.
- B. You cannot restore VM2 because the vault is in East US but the VM is in West US; the vault and VM must be in the same region.
- C. You can restore VM2 to a different subscription, but the target subscription must be in the same Entra ID tenant as the source.
- D. You must first move the recovery point to a vault in the target subscription before restoring.

---

### Question 49

You configure a Log Analytics workspace and need to set up data collection for the following:

- Windows Event Logs (System and Application)
- Linux Syslog (auth and daemon facilities)
- Performance counters (CPU, Memory, Disk)
- Custom text logs from `/var/log/myapp/*.log`

You deploy the **Azure Monitor Agent (AMA)** on both Windows and Linux VMs. You create **Data Collection Rules (DCRs)**.

Which statement about DCRs is correct?

- A. A single DCR can target both Windows and Linux VMs, and you can define Windows-specific and Linux-specific data sources within the same DCR.
- B. You must create separate DCRs for Windows and Linux VMs because a DCR can only target one OS type.
- C. DCRs can only collect performance counters and event logs; custom text logs require the legacy Log Analytics agent.
- D. Each VM can only be associated with one DCR at a time.

---

### Question 50

**Complex Scenario**: Fabrikam Inc. has the following setup:

- A VNet (10.0.0.0/16) with three subnets:
  - Subnet-Web (10.0.1.0/24) — hosts web servers
  - Subnet-App (10.0.2.0/24) — hosts application servers
  - Subnet-DB (10.0.3.0/24) — hosts database servers
- An NSG on each subnet
- A UDR on Subnet-Web routing all traffic to 10.0.2.0/24 through an NVA at 10.0.1.4
- A service endpoint for Microsoft.Sql on Subnet-App
- A private endpoint for Azure Key Vault in Subnet-App

A web server in Subnet-Web needs to reach an application server on port 8443 in Subnet-App. The NSG on Subnet-Web allows outbound to 10.0.2.0/24 on port 8443. The NSG on Subnet-App allows inbound from 10.0.1.0/24 on port 8443.

The connection fails. Which of the following is the MOST LIKELY cause? (Select TWO.)

- A. The NVA at 10.0.1.4 does not have IP forwarding enabled (either in Azure or in the OS).
- B. The UDR routes traffic through the NVA, but the NSG on Subnet-App expects traffic from 10.0.1.0/24 (Subnet-Web), not from 10.0.1.4 (the NVA IP). Since the NVA is also in 10.0.1.0/24, the source IP check actually passes.
- C. The NVA at 10.0.1.4 does not have an NSG rule allowing the forwarded traffic on port 8443.
- D. The service endpoint on Subnet-App interferes with traffic from the NVA.
- E. The private endpoint for Key Vault creates a network policy that blocks all other traffic in Subnet-App.

---

## Answer Sheet

Record your answers here before checking the answer key:

| Q# | Answer | Q# | Answer | Q# | Answer | Q# | Answer | Q# | Answer |
|----|--------|----|--------|----|--------|----|--------|----|--------|
| 1  |        | 11 |        | 21 |        | 31 |        | 41 |        |
| 2  |        | 12 |        | 22 |        | 32 |        | 42 |        |
| 3  |        | 13 |        | 23 |        | 33 |        | 43 |        |
| 4  |        | 14 |        | 24 |        | 34 |        | 44 |        |
| 5  |        | 15 |        | 25 |        | 35 |        | 45 |        |
| 6  |        | 16 |        | 26 |        | 36 |        | 46 |        |
| 7  |        | 17 |        | 27 |        | 37 |        | 47 |        |
| 8  |        | 18 |        | 28 |        | 38 |        | 48 |        |
| 9  |        | 19 |        | 29 |        | 39 |        | 49 |        |
| 10 |        | 20 |        | 30 |        | 40 |        | 50 |        |

---

# Answer Key

---

## Domain 1: Manage Azure Identities and Governance (Questions 1-11)

---

### Question 1 — Answer: B

**The policy does not apply to Sub-Sandbox1 because it is under MG-Sandbox, not MG-Corp. Investigate another cause.**

**Explanation:**

Azure Policy inheritance follows the management group hierarchy. A policy assigned at MG-Corp only applies to subscriptions and resources UNDER MG-Corp (MG-Production, MG-Development, and their subscriptions). Sub-Sandbox1 is under MG-Sandbox, which is a sibling of MG-Corp under the Tenant Root Group — not a descendant. Therefore, the MG-Corp policy does not affect Sub-Sandbox1.

- **Why A is wrong:** You cannot create an exemption for a resource that is not in scope of the policy assignment.
- **Why C is wrong:** Moving the subscription would change its policy scope but is the wrong approach — the policy doesn't apply to Sandbox in the first place.
- **Why D is wrong:** There is no concept of an "override policy" that negates another policy. Also, the MG-Corp policy doesn't reach MG-Sandbox.

**Domain:** Manage Azure Identities and Governance
**Key takeaway:** Azure Policy inheritance flows DOWNWARD through the management group hierarchy — sibling branches do not inherit each other's policies.

---

### Question 2 — Answer: A, D

**Use Actions/NotActions to grant SQL management minus delete, scoped to a subscription.**

**Explanation:**

- **Option A** provides the correct Actions/NotActions combination: `Microsoft.Sql/servers/databases/*` grants all database operations, `*/read` grants read access to all resources, and `NotActions` removes the delete permission. NotActions is a subtraction from Actions — it removes the `delete` action from the wildcard.
- **Option D** correctly scopes the role to a specific subscription, which is required for custom RBAC role definitions (AssignableScopes must be defined).

- **Why B is wrong:** While this lists specific actions without delete, it's less maintainable and misses operations like `pause`, `resume`, `export`, `import`, etc. that fall under the wildcard. However, the key issue is that B alone is incomplete without AssignableScopes — but as a partial answer, A is more correct because it uses the wildcard pattern with NotActions.
- **Why C is wrong:** `Microsoft.Sql/*` is too broad — it includes server-level operations like deleting the entire SQL server, not just databases.
- **Why E is wrong:** `AssignableScopes: ["/"]` sets the scope to the root management group, which requires Global Administrator elevation and is overly permissive.

**Domain:** Manage Azure Identities and Governance
**Key takeaway:** Custom RBAC roles use NotActions to subtract specific operations from a broader Actions wildcard, and must always define AssignableScopes.

---

### Question 3 — Answer: B

**The operation fails because deny assignments always take precedence over role assignments.**

**Explanation:**

Deny assignments in Azure RBAC take precedence over all role assignments, including Owner. The RBAC evaluation order is: 1) Deny assignments are checked first, 2) If a deny matches, access is blocked regardless of role assignments. This is by design to provide a security boundary that cannot be overridden.

- **Why A is wrong:** Owner does have `*` permissions, but deny assignments explicitly override all role assignments.
- **Why C is wrong:** While Azure Blueprints is the primary mechanism for creating deny assignments (and users cannot create them directly through the portal or CLI), once a deny assignment exists — regardless of how it was created — it always takes precedence. The question states a deny assignment was created; its enforcement is not conditional on its source.
- **Why D is wrong:** Deny assignments apply to all security principals including service principals, users, and groups.

**Domain:** Manage Azure Identities and Governance
**Key takeaway:** Deny assignments override ALL role assignments (including Owner) and are evaluated first in the RBAC access check pipeline.

---

### Question 4 — Answer: B

**Create a management group and assign the policy at that level.**

**Explanation:**

The most efficient approach is to create a management group containing all three subscriptions and assign the built-in "Require a tag on resources" policy once at the management group level. This ensures consistent enforcement across all subscriptions with a single policy assignment.

- **Why A is wrong:** While this works, assigning the policy three times (once per subscription) is not the MOST efficient method. Management groups exist precisely to avoid this repetition.
- **Why C is wrong:** Reactive deletion is not the same as prevention. It allows non-compliant resources to exist temporarily, creates operational risk, and is not a preventive control.
- **Why D is wrong:** Resource locks (CanNotDelete and ReadOnly) do not evaluate tag compliance. They prevent deletion or modification of resources but cannot enforce tagging requirements.

**Domain:** Manage Azure Identities and Governance
**Key takeaway:** Management groups enable single-point policy assignment across multiple subscriptions, which is always more efficient than per-subscription assignment.

---

### Question 5 — Answer: C

**Access is granted but MFA is required because Policy A still applies; Policy B only excludes from its own scope.**

**Explanation:**

This is a common gotcha. Each Conditional Access policy has its own scope of users, apps, and conditions. "Policy B excludes the Break-Glass group from all Conditional Access" is misleading in the question text — a single Conditional Access policy can only exclude users from ITSELF, not from all other policies. There is no "master exclude" policy. Policy A still applies to all users (including Break-Glass members) unless Policy A specifically excludes that group.

Policy C is in Report-only mode, so it logs but does not enforce. The Germany location is logged as non-compliant but access is not blocked.

- **Why A is wrong:** Policy C is in Report-only mode, so it does not enforce blocking. It only logs what would happen.
- **Why B is wrong:** A Conditional Access policy cannot exclude users from OTHER policies. Each policy is independently evaluated. The user is excluded from Policy B's effects, but Policy B itself doesn't do anything restrictive in this scenario.
- **Why D is wrong:** While CA policies are cumulative when they enforce, Policy C is report-only and does not enforce. Policy A requires MFA but doesn't block access.

**Domain:** Manage Azure Identities and Governance
**Key takeaway:** Conditional Access policies are independently scoped — one policy's exclusions do NOT affect other policies. Report-only mode logs but does not enforce.

---

### Question 6 — Answer: A

**2, 3, 7, 5, 1, 4, 6**

**Explanation:**

The correct sequence is:
1. Navigate to PIM and select Azure Resources (2)
2. Select the production subscription (3)
3. Navigate to the Contributor role settings (7)
4. Set maximum activation duration to 2 hours (5)
5. Configure the role settings to require justification and ticket information (1)
6. Configure approval settings and add the Security team as approvers (4)
7. Add members as "Eligible" for the Contributor role (6)

You must first navigate to PIM, then to the resource, then to the role settings before configuring any settings. Role settings (duration, justification, approval) are configured before making assignments so that the settings are in effect when assignments are created.

- **Why B is wrong:** Adding members (step 6) before configuring settings (steps 5, 1, 4) means the initial assignments would use default settings.
- **Why C is wrong:** You must select the subscription (3) before navigating to the role settings (7), not the other way around.
- **Why D is wrong:** Adding members before configuring approvals would mean the initial eligible assignment might not have the correct approval flow.

**Domain:** Manage Azure Identities and Governance
**Key takeaway:** In PIM, always configure role settings (activation rules, approval, justification) BEFORE making eligible assignments.

---

### Question 7 — Answer: D

**A fallback reviewer must be configured; without one, the review cannot be created.**

**Explanation:**

When creating an access review with "Manager" as the reviewer type, Azure Entra requires a fallback reviewer for users who do not have a manager assigned. If you attempt to create the review without specifying fallback reviewers, and some target users lack managers, the review creation will either require you to specify fallback reviewers or will use default behavior depending on the configuration.

In practice, Entra ID access reviews mandate a fallback reviewer when the primary reviewer is "Manager" — this ensures every review item has an assigned reviewer. The review will not leave items unreviewed without any reviewer assigned.

- **Why A is wrong:** The auto-removal applies when a reviewer is assigned but doesn't respond, not when no reviewer exists at all.
- **Why B is wrong:** Review items are not simply skipped; the system requires coverage for all users.
- **Why C is wrong:** The review doesn't fail entirely — the system handles this by requiring fallback reviewers at creation time.

**Domain:** Manage Azure Identities and Governance
**Key takeaway:** Entra ID access reviews with "Manager" as reviewer require fallback reviewers for users without an assigned manager — configure this during review creation.

---

### Question 8 — Answer: B

**Alex is added after dynamic membership re-evaluation, then the license is assigned.**

**Explanation:**

Dynamic group membership in Entra ID is not instantaneous. When a user's attributes change (in this case, `accountEnabled` changing from `false` to `true`), the dynamic membership rule must be re-evaluated. This re-evaluation can take minutes to hours depending on tenant size and processing load. After Alex is added to the group, the license assignment is triggered automatically but also takes additional time to process.

- **Why A is wrong:** Dynamic group evaluation is not immediate — the "within seconds" claim is incorrect. While it can sometimes be fast, the re-evaluation cycle is not guaranteed to be instant.
- **Why C is wrong:** Dynamic groups do not require manual membership management, even when used for license assignment.
- **Why D is wrong:** License assignment IS tied to group membership for group-based licensing — they are not independent.

**Domain:** Manage Azure Identities and Governance
**Key takeaway:** Dynamic group membership changes are asynchronous and can take minutes to hours to process; license assignments through group-based licensing follow the same timeline.

---

### Question 9 — Answer: B

**The deployment is denied because Premium_LRS is not in the allowed list.**

**Explanation:**

The policy uses a `deny` effect and checks if the OS disk's storage account type is `notIn` the list `["Standard_LRS", "StandardSSD_LRS"]`. Since `Premium_LRS` is NOT in that list, the `notIn` condition evaluates to `true`, the `allOf` condition is satisfied (it IS a VM and the disk type IS not in the list), and the deny effect blocks the deployment.

- **Why A is wrong:** The policy explicitly denies any managed disk type not in the allowed list, regardless of whether it's a valid Azure disk type.
- **Why C is wrong:** The effect is `deny`, not `audit`. A deny effect blocks the deployment; an audit effect would log non-compliance without blocking.
- **Why D is wrong:** The `deny` effect works regardless of enforcement mode configuration. When `enforcementMode` is set to `DoNotEnforce`, the policy evaluates compliance but does not block deployments — but the default enforcement mode IS enforced unless explicitly changed. The question doesn't mention DoNotEnforce mode.

**Domain:** Manage Azure Identities and Governance
**Key takeaway:** The `notIn` operator in Azure Policy checks if a value is absent from a specified list — combined with `deny`, it creates an effective allowlist by blocking anything not on the list.

---

### Question 10 — Answer: A

**Resource Policy Contributor**

**Explanation:**

The **Resource Policy Contributor** built-in role grants permissions to create and manage policy assignments, read policy definitions, and read resources — but it does NOT grant the ability to create or modify policy definitions. This matches the requirement exactly.

The role includes:
- `Microsoft.Authorization/policyassignments/*` (manage assignments)
- `Microsoft.Authorization/policydefinitions/read` (read definitions only)
- `Microsoft.Authorization/policysetdefinitions/read` (read initiative definitions only)
- `*/read` (read all resources)

- **Why B is wrong:** Contributor has broader permissions than needed, including the ability to manage most resources (not just policy), violating the principle of least privilege.
- **Why C is wrong:** Security Admin focuses on Security Center and security policies, not Azure Policy assignments in general.
- **Why D is wrong:** The Resource Policy Contributor built-in role exists and meets the requirements.

**Domain:** Manage Azure Identities and Governance
**Key takeaway:** Resource Policy Contributor is the least-privilege built-in role for managing policy assignments without the ability to create or modify policy definitions.

---

### Question 11 — Answer: B

**Staging (appended from the resource group via the modify policy)**

**Explanation:**

In Azure, tags are NOT inherited. Resources do not automatically receive tags from their resource group or subscription. The `modify` policy effect with an `append` operation will add the tag specified in the policy rule. If the policy is configured to append the `Environment` tag from the resource group, it will apply "Staging" to VM1 during remediation because VM1 is directly within RG-App (which has `Environment=Staging`).

- **Why A is wrong:** Tags are not inherited from subscriptions. The modify policy would apply the resource group's tag, not the subscription's tag.
- **Why C is wrong:** While it's true that tags are not natively inherited, the question specifically states a `modify` policy is in effect that appends the tag — so the tag IS applied by the policy mechanism.
- **Why D is wrong:** Azure tags are single-value. There is no concept of multi-value tags in Azure.

**Domain:** Manage Azure Identities and Governance
**Key takeaway:** Azure does NOT inherit tags — but Azure Policy with the `modify` effect can programmatically apply tags from parent scopes to child resources.

---

## Domain 2: Implement and Manage Storage (Questions 12-20)

---

### Question 12 — Answer: B

**The read may fail or return stale data because RA-GRS replication is asynchronous.**

**Explanation:**

RA-GRS (Read-Access Geo-Redundant Storage) provides read access to the secondary endpoint during normal operations, but replication from primary to secondary is **asynchronous**. Azure does not provide an SLA on the replication lag, though it is typically under 15 minutes. A blob written 2 minutes ago may not yet be available at the secondary endpoint.

- **Why A is wrong:** RA-GRS does NOT use synchronous replication. Only ZRS and GZRS synchronously replicate within a region (across availability zones), but geo-replication (GRS/RA-GRS) is always asynchronous.
- **Why C is wrong:** The secondary endpoint in RA-GRS is accessible during normal operations — that's what the "RA" (Read Access) prefix means. Plain GRS only makes the secondary accessible during failover.
- **Why D is wrong:** There is no SLA guaranteeing a maximum replication lag for geo-replication.

**Domain:** Implement and Manage Storage
**Key takeaway:** RA-GRS geo-replication is asynchronous with no guaranteed lag SLA — reads from the secondary endpoint may return stale data or fail for recently written blobs.

---

### Question 13 — Answer: A

**3, 1, 4, 2, 5**

**Explanation:**

The correct order for a storage account failover is:

1. **Acknowledge potential data loss** (3): Before initiating failover, you must understand that data written after the last sync time may be permanently lost because geo-replication is asynchronous.
2. **Initiate failover** (1): Either wait for Microsoft to declare the region as unrecoverable, or initiate a customer-managed failover (available for GRS/RA-GRS accounts).
3. **Secondary becomes new primary** (4): After failover completes, the former secondary endpoint becomes the new primary. The account is now LRS (no longer geo-redundant).
4. **Update connection strings** (2): Update your application to use the new primary endpoint (the URL changes from the secondary region's endpoint).
5. **Reconfigure redundancy** (5): Optionally reconfigure the storage account back to GRS/RA-GRS to restore geo-redundancy.

- **Why B is wrong:** You should acknowledge data loss BEFORE initiating failover, not after.
- **Why C is wrong:** You must acknowledge potential data loss before the failover, and connection strings should be updated after the secondary becomes primary.
- **Why D is wrong:** You must update connection strings AFTER the failover completes (after step 4), not before.

**Domain:** Implement and Manage Storage
**Key takeaway:** Storage account failover converts the secondary to a new LRS primary — always acknowledge potential data loss before initiating, then update connection strings and re-enable geo-redundancy.

---

### Question 14 — Answer: C

**Microsoft Entra ID (OAuth)**

**Explanation:**

When copying data to Azure Data Lake Storage Gen2 (storage accounts with hierarchical namespace enabled) and you need to preserve POSIX ACLs, you **must** use Microsoft Entra ID (Azure AD / OAuth) authentication. SAS tokens and account keys do not support POSIX ACL operations — they authenticate at the storage account level but do not carry the identity information needed to set ACL entries that reference specific users or groups.

- **Why A is wrong:** SAS tokens do not carry identity context and cannot set POSIX ACLs on ADLS Gen2.
- **Why B is wrong:** Account keys provide full access but do not support POSIX ACL preservation because they don't have an associated identity.
- **Why D is wrong:** ACL preservation is dependent on the authentication method — only Entra ID supports it.

**Domain:** Implement and Manage Storage
**Key takeaway:** POSIX ACL preservation in ADLS Gen2 requires Microsoft Entra ID (OAuth) authentication — SAS tokens and account keys do not support ACL operations.

---

### Question 15 — Answer: B

**The download fails with a 409 error because the blob has been moved to Archive tier and must be rehydrated first.**

**Explanation:**

The lifecycle management rule specifies `tierToArchive` after 90 days since last modification. Since the blob was last modified 100 days ago (> 90 days), it has been moved to the Archive access tier. Blobs in the Archive tier are offline — they cannot be read directly. Attempting to read an archived blob returns a **409 Conflict** error. The blob must first be rehydrated to Hot or Cool tier (via `Set Blob Tier` or by copying it), which can take up to 15 hours (Standard priority) or up to 1 hour (High priority).

- **Why A is wrong:** The blob has been in Archive for ~10 days (moved at day 90, currently day 100).
- **Why C is wrong:** Azure does NOT automatically rehydrate archived blobs on read. Rehydration must be explicitly initiated.
- **Why D is wrong:** The delete action is at 365 days, not 90 days. The blob is archived, not deleted.

**Domain:** Implement and Manage Storage
**Key takeaway:** Archive tier blobs are offline and cannot be read directly — accessing them returns a 409 error until they are explicitly rehydrated to Hot or Cool tier.

---

### Question 16 — Answer: B, C

**Create a second private endpoint in VNet-B and configure DNS resolution.**

**Explanation:**

- **Option B:** Creating a second private endpoint for the same storage account in VNet-B provides private connectivity from VNet-B without requiring VNet peering.
- **Option C:** The private DNS zone must be configured to resolve the storage account name to the private endpoint's IP address for VNet-B. This can be done by linking the existing private DNS zone to VNet-B or creating the DNS records appropriately.

Together, B and C provide the simplest solution that maintains fully private connectivity.

- **Why A is wrong:** While VNet peering would work, it's not the SIMPLEST approach for this specific scenario. Also, it introduces broader network connectivity between the two VNets, which may not be desired.
- **Why D is wrong:** This uses the public endpoint (even if restricted by network rules), which does not maintain "private connectivity" as required.
- **Why E is wrong:** ExpressRoute is a complex and expensive solution for this simple connectivity requirement.

**Domain:** Implement and Manage Storage
**Key takeaway:** A storage account can have multiple private endpoints in different VNets — each VNet gets its own private IP endpoint with corresponding DNS configuration.

---

### Question 17 — Answer: B

**Neither the container nor the blobs can be recovered because container soft delete has expired.**

**Explanation:**

When an entire container is soft-deleted, the container and ALL its contents are subject to the **container soft delete** retention period — not the individual blob soft delete period. Since the container soft delete retention is 7 days and you're attempting recovery on Day 10, the container and all blobs within it are permanently deleted.

The blob soft delete feature protects individual blobs from deletion, but when a container itself is soft-deleted, the recovery of blobs depends on recovering the container first. If the container cannot be recovered (retention expired), the blobs inside cannot be recovered either.

- **Why A is wrong:** Blob soft delete retention does NOT apply to blobs inside a soft-deleted container. The container's retention period governs the entire container and its contents.
- **Why C is wrong:** You cannot independently recover blobs from a soft-deleted container whose retention has expired.
- **Why D is wrong:** There is no automatic extension of retention periods.

**Domain:** Implement and Manage Storage
**Key takeaway:** Container soft delete governs the recovery of an entire container and all its blobs — when the container soft delete retention expires, neither the container nor its blobs can be recovered, regardless of the blob soft delete retention setting.

---

### Question 18 — Answer: B

**Approximately 400 GB (80% of the 500 GB drive, with 20% kept free).**

**Explanation:**

Azure File Sync's cloud tiering with a "volume free space" policy of 20% means the system will maintain at least 20% free space on the drive. On a 500 GB drive, 20% = 100 GB must remain free, so up to 400 GB of data can be stored locally. The remaining data (2 TB - 400 GB = 1.6 TB) is tiered to the cloud, with only metadata stubs remaining on the server for tiered files.

Cloud tiering replaces the least-recently-accessed files with stubs (pointers), keeping the most frequently/recently accessed files local up to the free space threshold.

- **Why A is wrong:** Cloud tiering works immediately after initial sync based on the free space policy. It does not wait for files to become "not accessed."
- **Why C is wrong:** The drive won't be completely full because the policy specifies 20% free space must be maintained.
- **Why D is wrong:** 20% refers to the MINIMUM free space, not the amount of data stored. 80% of the drive can contain data.

**Domain:** Implement and Manage Storage
**Key takeaway:** Azure File Sync's volume free space policy maintains a minimum percentage of free space — on a 500 GB drive with 20% free space policy, up to 400 GB of data is stored locally.

---

### Question 19 — Answer: B

**The upload fails because the SAS only grants Read and List permissions, not Write.**

**Explanation:**

The SAS token was created with only Read and List permissions. Uploading a blob requires Write permission. Even though the IP address is within the allowed range (10.0.0.50 is in 10.0.0.0/24), the protocol is correct (HTTPS), and the current date (March 17) is within the validity period, the operation fails because the required permission (Write) is not included in the SAS token.

- **Why A is wrong:** The upload does NOT succeed because the SAS lacks Write permission.
- **Why C is wrong:** SAS tokens CAN restrict by IP address — this is a supported feature.
- **Why D is wrong:** March 17 is within the start (March 15) and expiry (March 20) window.

**Domain:** Implement and Manage Storage
**Key takeaway:** SAS tokens enforce ALL constraints simultaneously — permissions, time window, IP range, and protocol must ALL be satisfied. A missing permission (like Write for uploads) blocks the operation.

---

### Question 20 — Answer: D

**The Data Box process takes 7-10 business days total, so the 3-day requirement cannot be met with any single solution.**

**Explanation:**

Let's do the math:
- **AzCopy at 1 Gbps**: 50 TB = 50,000 GB = 400,000 Gb. At 1 Gbps: 400,000 seconds = ~4.6 days (theoretical maximum, real-world would be slower).
- **Azure Data Box**: The end-to-end process includes ordering (1-2 days), shipping to you (1-3 days), loading data (depends on volume), shipping back (1-3 days), and data upload to Azure (1-2 days). Total: ~7-10 business days minimum.
- **Azure Import/Export with your own drives**: Even slower due to drive preparation and shipping logistics.

None of these options can reliably deliver 50 TB within 3 days. The question is designed to test whether you understand the realistic timelines.

- **Why A is wrong:** Even at theoretical maximum, AzCopy would take 4.6 days, and real-world throughput with overhead would be even longer. Also, temporarily increasing bandwidth is not a simple request.
- **Why B is wrong:** The Data Box end-to-end process takes 7-10 business days; it cannot be completed in 3 days.
- **Why C is wrong:** Azure Import/Export is even slower than Data Box for this volume.

**Domain:** Implement and Manage Storage
**Key takeaway:** Know the realistic timelines for data transfer options — 50 TB over 1 Gbps takes ~4.6 days minimum; Azure Data Box end-to-end is 7-10 business days. Sometimes no single solution meets an aggressive deadline.

---

## Domain 3: Deploy and Manage Azure Compute Resources (Questions 21-31)

---

### Question 21 — Answer: B

**Store the script in Azure Storage with a private endpoint and use a SAS token.**

**Explanation:**

The VM has no public IP and outbound internet is blocked by the NSG. The custom script extension needs to download the script, which is hosted on a public GitHub URL. The best fix that maintains security is to store the script in an Azure Storage account, create a private endpoint for that storage account in the same VNet, and reference the script using the private endpoint URL with a SAS token in `protectedSettings`. This keeps all traffic private.

- **Why A is wrong:** Opening outbound internet access violates the security requirement. The NSG blocks internet traffic for a reason.
- **Why C is wrong:** Adding a temporary public IP is a security risk and is operationally messy. It also requires manual steps.
- **Why D is wrong:** While you can embed small scripts inline using `commandToExecute` in `protectedSettings`, the `fileUris` approach with private storage is the proper solution for scripts that may have dependencies or be too large for inline embedding. Additionally, `protectedSettings` with inline commands doesn't address the file download issue — it avoids it, but `fileUris` would still fail.

**Domain:** Deploy and Manage Azure Compute Resources
**Key takeaway:** When VMs lack internet access, use Azure Storage with private endpoints to host scripts for custom script extensions — this maintains security while enabling automated provisioning.

---

### Question 22 — Answer: A

**Three VMSS with Spot instances using ARM templates.**

**Explanation:**

For 500 daily ephemeral VMs for batch processing:
- **VMSS** provides efficient deployment and management of identical VMs.
- **Spot instances** (with max price -1, meaning up to the on-demand price) provide significant cost savings (up to 90% discount) for interruptible batch workloads.
- **ARM templates** enable single-deployment automation across regions.
- Deploying/removing daily aligns with Spot instances' cost model since you only pay when running.

- **Why B is wrong:** Individual VMs are operationally inefficient at this scale. A for-each loop deploying 500 VMs is slower and harder to manage than VMSS.
- **Why C is wrong:** Regular pay-as-you-go VMs are more expensive than Spot instances for batch workloads that tolerate interruption.
- **Why D is wrong:** Azure Batch is a valid option but adds complexity for a simple "deploy 500 identical VMs" scenario. VMSS with Spot is simpler and equally cost-effective. Azure Batch shines when you need job scheduling, task management, and automatic pool management — which isn't specified here.

**Domain:** Deploy and Manage Azure Compute Resources
**Key takeaway:** VMSS with Spot instances is the most cost-effective option for large-scale, ephemeral, interruptible compute workloads — combine with ARM/Bicep for multi-region deployment.

---

### Question 23 — Answer: B

**The rolling upgrade is paused/rolled back because the per-batch unhealthy percentage exceeds the threshold.**

**Explanation:**

With a max batch percentage of 20% and 10 instances, each batch contains 2 instances (20% of 10). The `maxUnhealthyUpgradedInstancePercent` of 20% is evaluated against the total upgraded instances. After the first batch, 2 instances have been upgraded and 1 failed — that's 50% unhealthy upgraded instances, which exceeds the 20% threshold.

The rolling upgrade policy checks the overall health after each batch. When the percentage of unhealthy upgraded instances exceeds the threshold, the upgrade is paused and may require manual intervention.

- **Why A is wrong:** The `maxUnhealthyUpgradedInstancePercent` is calculated across all upgraded instances, not all instances. 1 out of 2 upgraded instances = 50%, which exceeds 20%.
- **Why C is wrong:** Rolling upgrades do not skip failed instances — they halt when thresholds are breached.
- **Why D is wrong:** A full rollback is not automatic; the upgrade is paused, and the operator must decide how to proceed.

**Domain:** Deploy and Manage Azure Compute Resources
**Key takeaway:** VMSS rolling upgrade health thresholds are evaluated against UPGRADED instances — a small batch size amplifies the impact of individual failures.

---

### Question 24 — Answer: A

**External ingress on port 443, multiple revision mode, traffic splitting, min/max replicas.**

**Explanation:**

For Container Apps:
- **External ingress** with **target port 443** makes the app accessible from the internet (note: the target port is the port your container listens on, and Container Apps handles HTTPS termination — but if you specify port 443, that's what your container must listen on).
- **Revision mode "multiple"** is required for traffic splitting between revisions. In "single" mode, all traffic goes to the latest revision.
- **Traffic splitting** configuration (80/20) enables canary deployments.
- **Min replicas = 2, max replicas = 10** ensures availability and scalability.

- **Why B is wrong:** Container Apps does not have "deployment slots" like App Service. Traffic splitting between revisions is the equivalent mechanism, which requires "multiple" revision mode.
- **Why C is wrong:** Internal ingress would make the app only accessible within the Container Apps environment, not from the internet.
- **Why D is wrong:** The target port in Container Apps is the port your container listens on. Azure Container Apps handles HTTPS on port 443 at the ingress level and forwards to your target port. Using 8443 as target port means your container must listen on 8443.

**Domain:** Deploy and Manage Azure Compute Resources
**Key takeaway:** Container Apps requires "multiple" revision mode for traffic splitting (canary deployments) — "single" mode always routes 100% to the latest revision.

---

### Question 25 — Answer: A, D

**VNet-B is in a different region, and the NSG blocks traffic from the App Service subnet.**

**Explanation:**

- **Option A:** App Service regional VNet Integration connects the App Service to a subnet in the SAME region. If VNet-B is in a different region, the App Service's traffic through VNet-A will go via the peering, but VNet-B being in a different region means the peering is global — and regional VNet Integration supports communication through global peering, BUT there is a critical nuance: if VNet-B is in a different region, this is the most likely cause of connectivity issues.
- **Option D:** Even with VNet Integration and peering, NSGs are still enforced. If the NSG on VNet-B's subnet doesn't allow inbound traffic from the App Service subnet's address range, traffic is blocked.

- **Why B is wrong:** The minimum recommended subnet size for VNet Integration is /28, and /26 is recommended but not required. A small subnet might limit scalability but wouldn't cause immediate connectivity failure.
- **Why C is wrong:** VNet Integration traffic through VNet peering does NOT require "Allow forwarded traffic." VNet Integration traffic appears as originating from the delegated subnet, which is within the peered VNet — it is regular VNet traffic, not forwarded traffic.
- **Why E is wrong:** VNet Integration supports peered VNet connectivity. Hybrid Connections are for reaching on-premises resources without VNet Integration, not for peered VNets.

**Domain:** Deploy and Manage Azure Compute Resources
**Key takeaway:** App Service VNet Integration routes traffic through the delegated subnet — ensure both the VNet peering topology and NSG rules accommodate traffic from the App Service's subnet range.

---

### Question 26 — Answer: B

**The instance count is reset to 5 because the template declares capacity: instanceCount.**

**Explanation:**

ARM/Bicep deployments are **declarative and idempotent**. When you re-deploy the Bicep template with `instanceCount = 5`, the template declares the desired state as `capacity: 5`. Azure Resource Manager sees that the current state (8) differs from the desired state (5) and reconciles by scaling the VMSS back to 5 instances.

Bicep and ARM do not track "what changed since the last deployment" — they compare the entire declared state against the current state and enforce the template's declaration.

- **Why A is wrong:** Bicep compares the template's desired state against the ACTUAL resource state, not the last deployment. The desired state says 5, the actual is 8, so it changes to 5.
- **Why C is wrong:** There is no conflict error — ARM simply reconciles the state to match the template.
- **Why D is wrong:** Bicep manages ALL declared properties, not just those that changed. If a property is in the template, it is enforced on every deployment.

**Domain:** Deploy and Manage Azure Compute Resources
**Key takeaway:** ARM/Bicep deployments are declarative — any manual changes to resource properties that are defined in the template will be reverted on redeployment to match the template's declared state.

---

### Question 27 — Answer: A, C, D

**Private cluster, authorized IP ranges, and service endpoints/private endpoints for PaaS.**

**Explanation:**

- **Option A (Private AKS cluster):** A private cluster makes the API server only accessible via a private endpoint in the VNet, ensuring nodes and the API server communicate privately. This satisfies "nodes must not have public IP addresses" (private clusters also default to no public IPs on nodes).
- **Option C (Authorized IP ranges):** Setting authorized IP ranges to 10.0.0.0/8 restricts API server access to only the corporate network. Note: For a private cluster, authorized IP ranges apply to the private endpoint access path.
- **Option D (Service endpoints or private endpoints for PaaS):** This enables pods to reach Azure PaaS services without traversing the public internet, as required.

- **Why B is wrong:** While Azure CNI is a valid networking choice, network policy alone doesn't address the requirements. It's about pod-to-pod network policy, not API server access or PaaS connectivity.
- **Why E is wrong:** Kubenet with forced tunneling would route ALL traffic through on-premises, which is unnecessarily complex and doesn't address the PaaS connectivity requirement without public internet.
- **Why F is wrong:** HTTP application routing is a basic ingress feature and has nothing to do with the stated security requirements. It's also deprecated.

**Domain:** Deploy and Manage Azure Compute Resources
**Key takeaway:** For secure AKS, combine private clusters (no public API server), authorized IP ranges (restrict who can call the API), and private endpoints/service endpoints (private PaaS connectivity).

---

### Question 28 — Answer: B

**3200 IOPS — the VM size limit throttles the combined disk IOPS.**

**Explanation:**

Even though each P20 disk can deliver up to 2300 IOPS (total potential: 4600 IOPS), the **VM size** imposes a maximum uncached disk throughput limit. The Standard_D4s_v3 has a maximum uncached disk IOPS of **3200**. When both disks are performing I/O simultaneously, the combined throughput is capped at the VM level.

This is a critical Azure concept: disk performance is limited by BOTH the disk SKU and the VM size. The lower of the two limits applies.

- **Why A is wrong:** The individual disk limits are correct, but the VM size bottleneck prevents achieving the combined total.
- **Why C is wrong:** Azure does not serialize I/O to one disk at a time. Both disks can perform I/O concurrently, but the total is capped by the VM.
- **Why D is wrong:** The OS disk limit has no bearing on data disk throughput caps. The VM size limit applies separately to cached and uncached I/O.

**Domain:** Deploy and Manage Azure Compute Resources
**Key takeaway:** VM disk performance is limited by BOTH the disk SKU limits and the VM size limits — always check the VM's maximum uncached disk IOPS/throughput when planning storage performance.

---

### Question 29 — Answer: B

**All disks replicated, accelerated networking preserved, but extensions must be reapplied.**

**Explanation:**

Azure Site Recovery replicates:
- **All managed disks** regardless of type (Premium SSD, Standard SSD, Standard HDD). Both data disks are replicated.
- **Accelerated networking** settings are preserved in the replicated VM configuration and will be applied at failover (provided the target VM size supports it).
- **VM extensions** are NOT automatically replicated or reinstalled during failover. Extensions must be manually configured or applied via recovery plan custom scripts (pre/post steps).

- **Why A is wrong:** Extensions are not automatically reinstalled on failover.
- **Why C is wrong:** All managed disk types are replicated by default, not just Premium.
- **Why D is wrong:** While it's true that accelerated networking requires VM size support, the question doesn't indicate the target size doesn't support it. And the key distinction is that extensions are not replicated — they must be reapplied.

**Domain:** Deploy and Manage Azure Compute Resources
**Key takeaway:** ASR replicates all managed disks and preserves VM configuration (including accelerated networking), but VM extensions must be reapplied post-failover using recovery plan scripts.

---

### Question 30 — Answer: A

**The write_files module runs before the packages module, so nginx installation overwrites the custom config.**

**Explanation:**

cloud-init processes modules in a specific order defined by its configuration stages:
1. **init** stage (early boot)
2. **config** stage (`write_files` runs here)
3. **final** stage (`packages` / `package_upgrade` and `runcmd` run here)

The `write_files` module runs during the **config** stage, BEFORE the `packages` module (which runs in the **final** stage). So the custom nginx configuration file is written first, but then when the `nginx` package is installed, the package manager overwrites `/etc/nginx/sites-available/default` with the package's default configuration file.

The fix would be to write the custom configuration in `runcmd` after the packages are installed, or use a different file path that isn't overwritten by the package installation.

- **Why B is wrong:** `write_files` runs BEFORE `runcmd` and before `packages`, not after.
- **Why C is wrong:** cloud-init can write to any path regardless of whether the owning package is installed. The issue is the ORDER of operations.
- **Why D is wrong:** The YAML is correctly indented in the example.

**Domain:** Deploy and Manage Azure Compute Resources
**Key takeaway:** cloud-init's `write_files` runs BEFORE `packages` — files written to paths managed by packages will be overwritten during package installation.

---

### Question 31 — Answer: B

**The "Route All" setting is not enabled, so traffic doesn't use the VNet route to reach on-premises via gateway transit.**

**Explanation:**

App Service VNet Integration by default only routes RFC 1918 traffic (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) through the VNet. For traffic to reach on-premises through a VPN gateway via VNet peering (gateway transit), you typically need the `WEBSITE_VNET_ROUTE_ALL` application setting set to `1` (or the equivalent networking configuration "Route All" enabled). This ensures ALL traffic (including on-premises routes learned via BGP through the VPN gateway) flows through the VNet.

Without Route All, the App Service may not use the VNet path for reaching the on-premises network, especially if the on-premises address space is within RFC 1918 but routes need gateway transit through the peered VNet.

- **Why A is wrong:** App Service VNet Integration DOES support gateway transit through VNet peering when properly configured.
- **Why C is wrong:** Premium v3 fully supports VNet Integration.
- **Why D is wrong:** The App Service does not need a public IP. VNet Integration provides outbound connectivity through the VNet.

**Domain:** Deploy and Manage Azure Compute Resources
**Key takeaway:** App Service VNet Integration requires "Route All" to be enabled for traffic to flow through peered VNets to on-premises via gateway transit — without it, only direct RFC 1918 routes in the integrated VNet are used.

---

## Domain 4: Implement and Manage Virtual Networking (Questions 32-41)

---

### Question 32 — Answer: B

**The peering creation fails because the address spaces overlap.**

**Explanation:**

VNet peering (both regional and global) requires that the VNets have **non-overlapping address spaces**. Both VNet-A and VNet-B use 10.1.0.0/16, which is an identical address space. Azure will reject the peering creation with an error indicating overlapping address spaces.

This applies regardless of whether the VNets are in the same or different subscriptions, and regardless of whether they are in the same or different regions.

- **Why A is wrong:** Cross-subscription and cross-region peering is supported, but address space overlap is still prohibited.
- **Why C is wrong:** Azure does not support "partial" peering for non-overlapping subnets within overlapping address spaces.
- **Why D is wrong:** Cross-subscription peering works across regions. The failure is due to address space overlap, not subscription or region differences.

**Domain:** Implement and Manage Virtual Networking
**Key takeaway:** VNet peering requires non-overlapping address spaces — this is enforced regardless of subscription, region, or peering type (regional vs. global).

---

### Question 33 — Answer: A

**All traffic is sent to VM1 only; VM2 is marked as unhealthy.**

**Explanation:**

The Standard Load Balancer uses health probes to determine backend pool member health. VM2 does not respond to the health probe on port 80 at path `/health`, so it is marked as unhealthy. The load balancer stops sending NEW traffic to unhealthy instances and distributes all traffic to healthy instances (VM1 only).

Note: The NSG allows the health probe traffic (Priority 200 allows AzureLoadBalancer service tag), and the DenyAll rule at Priority 300 is lower priority than both Allow rules. NSG rules are evaluated in priority order — lower numbers = higher priority.

- **Why B is wrong:** Traffic is not split 50/50 because VM2 is unhealthy and removed from the rotation.
- **Why C is wrong:** The health probes ARE allowed by the NSG (Priority 200 rule). The DenyAll at 300 has lower priority.
- **Why D is wrong:** The load balancer does not send traffic to unhealthy instances.

**Domain:** Implement and Manage Virtual Networking
**Key takeaway:** Azure Load Balancer health probes remove unhealthy instances from rotation — NSG rules for the AzureLoadBalancer service tag must exist with higher priority (lower number) than deny rules.

---

### Question 34 — Answer: B

**Traffic is forced through the VPN gateway to on-premises, then routes back through the on-premises internet.**

**Explanation:**

A UDR with address prefix 0.0.0.0/0 (default route) and next hop type "Virtual network gateway" creates **forced tunneling**. ALL traffic, including traffic destined for Azure public endpoints (like storage accounts), is routed through the VPN gateway to on-premises. The on-premises network then routes the traffic out its own internet connection to reach the storage account's public endpoint.

There are no implicit Azure system routes that override a UDR for the 0.0.0.0/0 prefix. Azure system routes for Azure services exist, but a UDR for 0.0.0.0/0 takes precedence.

- **Why A is wrong:** Azure platform traffic is NOT automatically excluded from UDRs. The 0.0.0.0/0 UDR catches all traffic not matched by a more specific route.
- **Why C is wrong:** There is no routing loop. The traffic goes to the VPN gateway and then on-premises.
- **Why D is wrong:** UDRs override system routes for the same prefix. The 0.0.0.0/0 UDR takes precedence over the default system route for internet traffic.

**Domain:** Implement and Manage Virtual Networking
**Key takeaway:** Forced tunneling (0.0.0.0/0 UDR to VPN gateway) routes ALL traffic to on-premises, including traffic to Azure public services — use service endpoints or private endpoints to keep Azure service traffic on the Azure backbone.

---

### Question 35 — Answer: B

**IP forwarding is enabled in Azure but not inside the Linux OS.**

**Explanation:**

For a Linux-based NVA to forward IP packets, IP forwarding must be enabled in TWO places:
1. **Azure portal/API**: Enable IP forwarding on the NIC resource (this was done per the question).
2. **Inside the Linux OS**: Set `net.ipv4.ip_forward = 1` in `/etc/sysctl.conf` or via `sysctl -w net.ipv4.ip_forward=1` (this is the most likely missing step).

If either setting is missing, forwarded packets are dropped.

- **Why A is wrong:** While an NSG blocking traffic is possible, the question states the MOST LIKELY cause, and the classic NVA gotcha is forgetting to enable OS-level IP forwarding.
- **Why C is wrong:** "Virtual Appliance" is the correct next hop type for routing through an NVA. "VirtualNetwork" means use the VNet's default routing.
- **Why D is wrong:** NVAs do not need public IPs to forward traffic between subnets within the same VNet or between peered VNets.

**Domain:** Implement and Manage Virtual Networking
**Key takeaway:** NVA IP forwarding requires enablement in BOTH Azure (NIC property) and the OS (kernel parameter) — forgetting the OS-level setting is the most common NVA deployment mistake.

---

### Question 36 — Answer: A

**VM1 gets an A record automatically; VM2 does not. Both can resolve names in the zone.**

**Explanation:**

Azure Private DNS Zone behavior:
- **Auto-registration enabled** (VNet-A): VMs in this VNet automatically get A records registered in the private DNS zone. VM1 gets a record.
- **Auto-registration disabled** (VNet-B): VMs in this VNet do NOT get automatic A records. VM2 does not get a record. However, the VNet IS linked to the zone, so VMs in VNet-B CAN still resolve names in the zone.

The key distinction: linking a VNet to a private DNS zone enables **resolution** from that VNet. Auto-registration controls whether VMs in that VNet automatically get **records created** in the zone.

- **Why B is wrong:** Both VNets are linked to the zone, so both can resolve names. Auto-registration only affects record creation, not resolution.
- **Why C is wrong:** Auto-registration only applies to VNets where it is explicitly enabled.
- **Why D is wrong:** Auto-registration works with private DNS zones, not public DNS zones.

**Domain:** Implement and Manage Virtual Networking
**Key takeaway:** Private DNS zone VNet links enable name resolution; auto-registration (a separate setting per link) controls automatic DNS record creation for VMs in that VNet.

---

### Question 37 — Answer: B

**No, because VNet peering is non-transitive.**

**Explanation:**

VNet peering is **non-transitive**. Even though VNet-Spoke1 and VNet-Spoke2 both peer with VNet-Hub and use the hub's VPN gateway (gateway transit), they cannot communicate with each other through the hub. Peering only enables direct communication between the two VNets in the peering relationship.

For spoke-to-spoke communication, you need one of:
- Direct peering between the spokes
- An NVA or Azure Firewall in the hub with UDRs to route spoke-to-spoke traffic
- Azure Virtual WAN (which provides transitive routing)

- **Why A is wrong:** The hub does NOT act as a transit network for peered spoke-to-spoke traffic. Gateway transit is for on-premises connectivity, not spoke-to-spoke routing.
- **Why C is wrong:** Subnet addressing is irrelevant to peering transitivity.
- **Why D is wrong:** "Allow Gateway Transit" shares the VPN gateway with peered VNets for on-premises connectivity — it does not enable transitive routing between spokes.

**Domain:** Implement and Manage Virtual Networking
**Key takeaway:** VNet peering is non-transitive — spoke-to-spoke communication through a hub requires an NVA/firewall with UDRs or Azure Virtual WAN, not just gateway transit peering.

---

### Question 38 — Answer: A, B

**Missing NSG rules for Application Gateway infrastructure ports and/or backend VM port access.**

**Explanation:**

- **Option A:** Application Gateway v2 requires the subnet NSG to allow inbound traffic on ports **65200-65535** from the **GatewayManager** service tag. These ports are used for Azure infrastructure communication with the Application Gateway. Without this rule, the Application Gateway cannot function properly, including its health probes.
- **Option B:** The Application Gateway's health probes originate from the Application Gateway's subnet IP addresses. If the VMs' NSG does not allow inbound traffic from the Application Gateway's subnet range on port 8080, the health probes (and actual traffic) will be blocked. The fact that curl works from another VM in the same VNet confirms the app is running, but the App Gateway subnet may be blocked.

- **Why C is wrong:** The question states the health probe is configured over HTTP and the backend serves HTTP on 8080. There is no protocol mismatch.
- **Why D is wrong:** Application Gateway v2 requires a minimum subnet size of /24 (recommended) but actually supports subnets as small as /26. A small subnet would limit scalability but wouldn't cause health probe failures.
- **Why E is wrong:** WAF policies do not inspect or block health probe traffic originating from the Application Gateway itself.

**Domain:** Implement and Manage Virtual Networking
**Key takeaway:** Application Gateway v2 requires NSG rules allowing GatewayManager on ports 65200-65535, and backend VMs' NSGs must allow traffic from the Application Gateway subnet.

---

### Question 39 — Answer: B

**Existing connections continue; no new connections are sent to VM3.**

**Explanation:**

Azure Standard Load Balancer health probes affect only the distribution of **new** connections. When a backend instance is marked unhealthy:
- **New connections** are no longer distributed to the unhealthy instance.
- **Existing TCP connections** (flows) that were established before the instance became unhealthy **continue to be forwarded** to that instance until they naturally close or time out.

The load balancer does not reset or migrate existing connections — this would cause application disruption. The existing flows continue because they are tracked in the load balancer's flow table.

- **Why A is wrong:** Existing connections are not immediately reset.
- **Why C is wrong:** TCP connections cannot be transparently migrated between backend instances — this would break the TCP session.
- **Why D is wrong:** While the statement is partially correct (health probes affect new connections), existing connections do NOT continue "indefinitely" — they continue until the TCP session naturally ends, times out, or the backend VM is removed from the pool.

**Domain:** Implement and Manage Virtual Networking
**Key takeaway:** Azure Load Balancer health probes only affect new connection distribution — existing TCP flows to an unhealthy backend continue until they naturally close or time out.

---

### Question 40 — Answer: B

**VpnGw2**

**Explanation:**

Let's evaluate the requirements against VPN Gateway SKUs:

| Requirement | VpnGw1 | VpnGw2 | VpnGw2AZ | VpnGw3 |
|---|---|---|---|---|
| P2S + S2S simultaneously | Yes | Yes | Yes | Yes |
| IKEv2 + OpenVPN for P2S | Yes | Yes | Yes | Yes |
| >= 1 Gbps throughput | 650 Mbps | 1 Gbps | 1 Gbps | 1.25 Gbps |
| Active-active mode | Yes | Yes | Yes | Yes |

- **VpnGw1** supports all features except it only provides 650 Mbps throughput, which is below the 1 Gbps requirement.
- **VpnGw2** meets ALL requirements with exactly 1 Gbps throughput.
- **VpnGw2AZ** also meets all requirements but is a higher (more expensive) SKU with availability zone support — not the MINIMUM.
- **VpnGw3** exceeds requirements.

- **Why A is wrong:** VpnGw1 only provides 650 Mbps aggregate throughput, below the 1 Gbps requirement.
- **Why C is wrong:** VpnGw2AZ meets all requirements but is not the minimum — VpnGw2 (without AZ) suffices.
- **Why D is wrong:** VpnGw3 exceeds requirements and is more expensive than necessary.

**Domain:** Implement and Manage Virtual Networking
**Key takeaway:** VPN Gateway SKU selection depends on throughput requirements — VpnGw1 caps at 650 Mbps, VpnGw2 at 1 Gbps, VpnGw3 at 1.25 Gbps. All Generation 2 SKUs support active-active and P2S protocols.

---

### Question 41 — Answer: B

**No, because VNet peering is non-transitive and VNet-A has no peering with VNet-C.**

**Explanation:**

VNet peering is non-transitive. VNet-A peers with VNet-B, and VNet-B peers with VNet-C, but VNet-A has NO direct peering with VNet-C. This means VMs in VNet-A cannot reach ANY resources in VNet-C, including private endpoints.

Private endpoints create a network interface with a private IP in the VNet where they are deployed (VNet-C). To reach this IP, VNet-A would need network connectivity to VNet-C (via direct peering, VPN, or other connectivity mechanism).

- **Why A is wrong:** Private endpoints are just NICs with private IPs — they are subject to the same networking rules as any other resource. Peering transitivity is not bypassed.
- **Why C is wrong:** DNS resolution is a separate concern from network reachability. Even with proper DNS, VNet-A cannot reach VNet-C's IP space without direct connectivity.
- **Why D is wrong:** Private endpoints DO work with global VNet peering — the limitation here is the lack of direct peering between VNet-A and VNet-C.

**Domain:** Implement and Manage Virtual Networking
**Key takeaway:** Private endpoints are subject to standard VNet routing — they cannot be accessed across non-transitive peering chains without direct network connectivity.

---

## Domain 5: Monitor and Maintain Azure Resources (Questions 42-50)

---

### Question 42 — Answer: B

**Different log categories are selected for each destination.**

**Explanation:**

Azure Monitor diagnostic settings support sending to multiple destinations (Log Analytics, Storage, Event Hub, and partner solutions) in a single diagnostic setting. However, you can configure **different log categories** for each destination within the same setting or across multiple settings.

If the storage account destination has fewer log categories selected than the Log Analytics workspace destination, some logs will appear in Log Analytics but not in storage.

- **Why A is wrong:** A single diagnostic setting CAN send to multiple destinations simultaneously. You do not need separate settings per destination (though you can create multiple settings if you want different configurations).
- **Why C is wrong:** While there can be some delay for storage account delivery, it is typically minutes, not 24 hours. The question describes logs that are NOT appearing at all, not delayed.
- **Why D is wrong:** Both platform logs and metrics can be sent to storage accounts. This is a supported archival destination.

**Domain:** Monitor and Maintain Azure Resources
**Key takeaway:** Diagnostic settings can send different log categories to different destinations — always verify that the same categories are selected for each destination if you expect identical data.

---

### Question 43 — Answer: A

**Computers that sent a heartbeat in the last hour but NOT in the last 5 minutes, sorted by longest gap first.**

**Explanation:**

Let's trace the KQL query step by step:

1. `Heartbeat | where TimeGenerated > ago(1h)` — Filter to heartbeat records from the last hour.
2. `| summarize LastHeartbeat = max(TimeGenerated) by Computer` — For each computer, find the most recent heartbeat within the last hour.
3. `| where LastHeartbeat < ago(5m)` — Keep only computers whose LAST heartbeat is older than 5 minutes ago. These are potentially unhealthy/offline machines.
4. `| project Computer, LastHeartbeat, TimeSinceLastHeartbeat = now() - LastHeartbeat` — Show the computer name, last heartbeat time, and calculated time gap.
5. `| order by TimeSinceLastHeartbeat desc` — Sort by largest gap first (longest missing heartbeat at top).

This is a classic "find stale/offline agents" query.

- **Why B is wrong:** The query finds computers with last heartbeat OLDER than 5 minutes, not exactly 5 minutes.
- **Why C is wrong:** The query identifies potentially UNHEALTHY computers (missing recent heartbeats), not healthy ones.
- **Why D is wrong:** The query filters to only computers that stopped sending heartbeats (last heartbeat > 5 minutes ago), not all computers.

**Domain:** Monitor and Maintain Azure Resources
**Key takeaway:** This KQL pattern (summarize max heartbeat, filter where last heartbeat is older than threshold) is the standard way to detect stale or offline monitored agents.

---

### Question 44 — Answer: C

**It depends on the aggregation — the average over any 5-minute sliding window must exceed 90%.**

**Explanation:**

Azure Monitor metric alert rules with a 5-minute window and 1-minute evaluation frequency work as follows: every 1 minute, the alert engine evaluates the **average** CPU over the **last 5 minutes**. The alert fires only if this 5-minute average exceeds 90%.

In the scenario: CPU is 95% for 3 minutes, 60% for 1 minute, then 95% for 2 minutes. Let's calculate averages at each evaluation:
- At any 5-minute window containing the 1-minute dip, the average would be approximately: (95+95+95+60+95)/5 = 88%, which is BELOW 90%.
- The 1-minute dip to 60% brings the 5-minute average below 90%.

So the alert may NOT fire, depending on exactly when the windows align.

- **Why A is wrong:** The alert evaluates a rolling 5-minute average, not cumulative time above the threshold.
- **Why B is wrong:** It's not about continuous time above 90% — it's about the average over the evaluation window.
- **Why D is wrong:** A 5-minute window with "average" aggregation does not fire on a single 1-minute spike.

**Domain:** Monitor and Maintain Azure Resources
**Key takeaway:** Azure Monitor metric alerts with "Average" aggregation evaluate the mean value over the entire window period — brief dips in a window can bring the average below the threshold and prevent the alert from firing.

---

### Question 45 — Answer: B

**2, 3, 4, 5**

**Explanation:**

The correct order to delete a Recovery Services vault:

1. **Stop backup with "Delete backup data"** (Step 2): This stops the backup job and initiates deletion of backup data. This triggers a soft-delete period.
2. **Wait for soft-delete or disable and purge** (Step 3): Soft-deleted backup data is retained for 14 days by default. You must either wait for it to expire or disable the soft-delete feature and manually purge the items.
3. **Unregister infrastructure servers** (Step 4): Remove any registered infrastructure servers, MARS agents, MABS, or DPM servers from the vault.
4. **Delete the vault** (Step 5): Only after all backup items are removed and servers unregistered can the vault be deleted.

Note: Step 2 combines the "stop backup" and "delete backup data" actions into one operation. Step 1 in the question list is redundant with step 2.

- **Why A is wrong:** Step 1 (delete backup data) is effectively part of step 2 (stop backup with delete). Listing them separately introduces a redundant step.
- **Why C is wrong:** You must stop backup first (step 2), not just delete data.
- **Why D is wrong:** You must stop backup and delete data before unregistering servers.

**Domain:** Monitor and Maintain Azure Resources
**Key takeaway:** Deleting a Recovery Services vault requires: stop backups + delete data, wait for/disable soft-delete, unregister servers, then delete vault — order matters because dependencies must be cleared first.

---

### Question 46 — Answer: B

**The app-consistent point from 4 hours ago for database consistency.**

**Explanation:**

The question asks for a recovery point that MINIMIZES data loss while ensuring application databases are in a **consistent state**.

- **App-consistent snapshots** use VSS (Windows) or pre/post scripts (Linux) to ensure databases are in a transactionally consistent state. These are generated every 4 hours per the replication policy.
- **Crash-consistent points** capture disk state at a moment in time — equivalent to pulling the power cord. Databases may need crash recovery, and some data in memory/caches may be lost. Databases are NOT guaranteed to be in a consistent state.
- The **latest processed point** is the most recent crash-consistent point, which does not guarantee database consistency.

Since the requirement specifies database consistency, the app-consistent point from 4 hours ago is the correct choice, even though it means up to 4 hours of additional data loss compared to the latest crash-consistent point.

- **Why A is wrong:** The latest processed point is crash-consistent, not app-consistent. Databases may be inconsistent.
- **Why C is wrong:** Crash-consistent points do not guarantee database consistency. The question explicitly requires database consistency.
- **Why D is wrong:** The oldest point gives the MOST data loss. You should use the NEWEST app-consistent point that meets the consistency requirement.

**Domain:** Monitor and Maintain Azure Resources
**Key takeaway:** App-consistent recovery points guarantee database consistency via VSS/scripts — choose these when database integrity is required, even if crash-consistent points are more recent.

---

### Question 47 — Answer: A

**Create a workbook with two query steps and a shared time range parameter.**

**Explanation:**

Azure Monitor workbooks support **cross-resource queries** and can visualize data from multiple resource types in a single workbook. You create separate query steps — one for VM CPU metrics (from the `Perf` table or Azure Metrics) and one for App Service requests (from `AppRequests` or `requests` in Application Insights). Using a shared time range parameter ensures both visualizations show the same time period for correlation.

Workbooks can query multiple Log Analytics workspaces and Application Insights resources within the same workbook, making them ideal for cross-resource correlation.

- **Why B is wrong:** Workbooks absolutely support data from multiple resource types in the same workbook.
- **Why C is wrong:** Workbooks DO support cross-resource queries — this is one of their primary advantages over dashboards.
- **Why D is wrong:** While a single KQL cross-workspace join query works, it requires both resources to be in the same workspace. Option A is more correct because it works regardless of workspace topology — separate query steps can target different workspaces.

**Domain:** Monitor and Maintain Azure Resources
**Key takeaway:** Azure Monitor workbooks support cross-resource visualization through multiple query steps with shared parameters — ideal for correlating metrics and logs from different Azure services.

---

### Question 48 — Answer: C

**You can restore VM2 to a different subscription, but the target must be in the same Entra ID tenant.**

**Explanation:**

Azure Backup supports cross-subscription restore: you can restore a VM from a Recovery Services vault to a different subscription. However, the target subscription must be within the **same Entra ID tenant** as the source subscription.

Regarding the vault location: a Recovery Services vault CAN back up VMs in different regions using specific backup policies (for Azure VM backup, the vault and VM typically need to be in the same region for standard backup, but the question implies this is working). However, cross-region restore IS a feature that can be enabled on the vault.

Key points:
- Cross-subscription restore: Supported (same tenant required)
- Cross-region restore: Supported if enabled on the vault (uses GRS vaults with CRR enabled)

- **Why A is wrong:** Cross-subscription restore is supported, but A doesn't mention the tenant requirement, making it incomplete. C is more precisely correct.
- **Why B is wrong:** While standard Azure VM backup requires the vault and VM in the same region, cross-region restore (CRR) feature allows backing up and restoring VMs across regions using GRS vaults. The question implies the backup is already configured and working.
- **Why D is wrong:** You do not need to move recovery points between vaults. Cross-subscription restore works directly from the source vault.

**Domain:** Monitor and Maintain Azure Resources
**Key takeaway:** Azure Backup supports cross-subscription restore within the same Entra ID tenant — no need to move recovery points between vaults.

---

### Question 49 — Answer: A

**A single DCR can target both Windows and Linux VMs with OS-specific data sources defined within it.**

**Explanation:**

Data Collection Rules (DCRs) used with the Azure Monitor Agent (AMA) support defining multiple data sources within a single DCR. You can include both Windows-specific data sources (like Windows Event Logs, Windows Performance Counters) and Linux-specific data sources (like Syslog, Linux Performance Counters) in the same DCR. When the DCR is associated with a VM, the AMA only collects data from the sources applicable to that VM's operating system.

- **Why B is wrong:** A single DCR can contain both Windows and Linux data source definitions. The AMA on each VM ignores irrelevant data sources.
- **Why C is wrong:** The Azure Monitor Agent (AMA) with DCRs supports custom text log collection. This was a limitation of the legacy agent that has been addressed in AMA.
- **Why D is wrong:** A VM can be associated with MULTIPLE DCRs. This enables modular data collection configurations.

**Domain:** Monitor and Maintain Azure Resources
**Key takeaway:** Data Collection Rules support mixed OS data sources in a single rule, and VMs can be associated with multiple DCRs — the Azure Monitor Agent applies only the relevant sources for each OS.

---

### Question 50 — Answer: A, C

**The NVA lacks IP forwarding (A), and the NVA's own NSG blocks the forwarded traffic (C).**

**Explanation:**

Let's trace the traffic flow:

1. Web server (10.0.1.x) sends traffic to app server (10.0.2.x) on port 8443.
2. **UDR on Subnet-Web** routes traffic for 10.0.2.0/24 through the NVA at 10.0.1.4.
3. Traffic arrives at the NVA (10.0.1.4).
4. The NVA must forward the traffic to the destination (10.0.2.x).

Two common failure points:

- **Option A:** If the NVA does not have IP forwarding enabled (either in Azure or in the OS), it drops packets not addressed to itself. This is the most common NVA issue.
- **Option C:** The NVA itself is in Subnet-Web (10.0.1.0/24) and has its own NSG. If the NVA's NSG (on its NIC or subnet) does not have rules allowing inbound and outbound traffic on port 8443 for forwarded traffic, the traffic is dropped at the NVA.

- **Why B is wrong (but instructive):** Option B notes that the NVA is at 10.0.1.4, which IS in the 10.0.1.0/24 range, so the NSG on Subnet-App that allows inbound from 10.0.1.0/24 WOULD match the NVA's source IP. This means B correctly identifies that the Subnet-App NSG is NOT the problem — the source IP check passes. This is a tricky distractor that actually explains why Subnet-App's NSG is fine.
- **Why D is wrong:** Service endpoints on Subnet-App affect traffic FROM Subnet-App to Azure PaaS services. They do not interfere with traffic arriving at Subnet-App from other subnets/NVAs.
- **Why E is wrong:** Private endpoints for Key Vault create a network interface in the subnet but do not create network policies that block other traffic. Private endpoint network policies can be enabled/disabled, but they don't block unrelated traffic by default.

**Domain:** Implement and Manage Virtual Networking
**Key takeaway:** When troubleshooting NVA routing, check three things: Azure IP forwarding on the NIC, OS-level IP forwarding, and NSG rules on the NVA itself — the NVA's own NSG is often overlooked.

---

## Scoring Guide

Count your correct answers (for multi-select questions, you must get ALL correct choices to earn the point):

| Score | Rating | Recommendation |
|-------|--------|----------------|
| **0-34** | Needs more study | Review all domains thoroughly. Focus on fundamentals before attempting advanced topics. |
| **35-39** | Almost ready | Review your weak areas. Pay special attention to networking and storage gotchas. |
| **40-44** | Ready to take the exam | You have strong knowledge. Do a final review of edge cases and limits. |
| **45-50** | Excellent | You will likely score very high on the real exam. |

### Domain Score Tracker

| Domain | Questions | Your Score | Percentage |
|--------|-----------|------------|------------|
| 1. Identities & Governance | 1-11 (11 questions) | __ /11 | __% |
| 2. Storage | 12-20 (9 questions) | __ /9 | __% |
| 3. Compute Resources | 21-31 (11 questions) | __ /11 | __% |
| 4. Virtual Networking | 32-41 (10 questions) | __ /10 | __% |
| 5. Monitor & Maintain | 42-50 (9 questions) | __ /9 | __% |
| **Total** | **50 questions** | **__ /50** | **__% ** |

### Areas to Review Based on Score

- **Domain 1 < 70%**: Review management group hierarchy, custom RBAC, PIM, Conditional Access policy interaction, and Azure Policy effects.
- **Domain 2 < 70%**: Review storage redundancy options (especially failover behavior), lifecycle management tiers, soft delete scope, and AzCopy authentication requirements.
- **Domain 3 < 70%**: Review VM disk throughput limits, VMSS upgrade policies, ARM/Bicep declarative behavior, Container Apps revision management, and App Service VNet Integration.
- **Domain 4 < 70%**: Review VNet peering transitivity, NVA configuration requirements, private DNS zone behavior, forced tunneling effects, and Application Gateway NSG requirements.
- **Domain 5 < 70%**: Review diagnostic settings destinations, KQL query patterns, metric alert aggregation behavior, Recovery Services vault deletion process, and ASR recovery point types.
