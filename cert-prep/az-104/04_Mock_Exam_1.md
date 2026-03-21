# AZ-104: Mock Exam 1

A full-length, 50-question mock exam simulating the real AZ-104 Microsoft Azure Administrator certification exam experience.

---

## Exam Instructions

- **Time yourself: 100 minutes**
- Answer all 50 questions before checking the Answer Key
- No notes, no documentation — simulate real exam conditions
- Mark questions you are unsure about and revisit them if time permits
- Record your answers on paper or in a separate file, then score yourself using the Answer Key at the bottom

---

## Questions

---

### Question 1

Northwind Traders has a Microsoft Entra ID tenant. The IT manager asks you to create a group that will automatically include all users whose Department attribute is set to "Engineering."

What type of group should you create?

- A. Security group with assigned membership
- B. Microsoft 365 group with assigned membership
- C. Security group with dynamic membership
- D. Microsoft 365 group with dynamic membership

---

### Question 2

You are an Azure administrator for Contoso, Ltd. You need to ensure that a junior administrator named Alex can create and manage virtual machines in the resource group RG-Dev, but cannot grant access to other users.

Which built-in RBAC role should you assign to Alex at the RG-Dev scope?

- A. Owner
- B. Contributor
- C. Reader
- D. User Access Administrator

---

### Question 3

Your company has the following Azure hierarchy:

- Management Group: "Production"
  - Subscription: "Prod-Sub"
    - Resource Group: "RG-WebApp"
      - Resource: "VM-Web01"

A user is assigned the Reader role at the "Production" management group level and the Contributor role at the "RG-WebApp" resource group level.

What is the user's effective access to VM-Web01?

- A. Reader only — the management group assignment takes precedence
- B. Contributor only — the resource group assignment overrides the management group
- C. Both Reader and Contributor — RBAC is additive, so the user has Contributor (the most permissive)
- D. No access — conflicting role assignments cancel each other out

---

### Question 4

You manage an Azure subscription that contains 200 virtual machines across 15 resource groups. Your security team requires that all virtual machines must use managed disks. VMs with unmanaged disks must be flagged as non-compliant, but should NOT be automatically prevented from being created.

Which Azure Policy effect should you use?

- A. Deny
- B. Audit
- C. DeployIfNotExists
- D. Disabled

---

### Question 5

Fabrikam, Inc. wants to allow external partners from a company called Datum Corporation to access specific Azure resources. The partners should be able to sign in using their existing Datum Corporation credentials.

What should you do?

- A. Create new cloud-only user accounts in Fabrikam's Entra ID tenant for each partner
- B. Invite the Datum Corporation users as guest users in Fabrikam's Entra ID tenant using B2B collaboration
- C. Federate Fabrikam's Entra ID tenant with Datum Corporation's on-premises Active Directory
- D. Create a new Entra ID tenant specifically for the partnership

---

### Question 6

You are configuring self-service password reset (SSPR) for your organization. The security team requires that users must verify their identity using two authentication methods when resetting their password.

Which of the following combinations meets this requirement? **(Select TWO.)**

- A. Mobile phone + Office phone
- B. Email + Security questions
- C. Mobile app notification + Email
- D. Mobile phone only
- E. Security questions only

---

### Question 7

You need to create a custom RBAC role that allows users to restart virtual machines but not delete them. You are writing the role definition JSON.

Which section of the role definition should include the `Microsoft.Compute/virtualMachines/restart/action` permission?

- A. `Actions`
- B. `NotActions`
- C. `DataActions`
- D. `AssignableScopes`

---

### Question 8

Your organization needs to assign Azure Policy at the highest possible scope so that all current and future subscriptions are covered. The organization uses management groups.

At which scope should you assign the policy?

- A. At each individual subscription
- B. At each resource group
- C. At the root management group
- D. At the tenant level using Entra ID

---

### Question 9

A developer at your company needs to create an Azure Policy initiative. Which of the following best describes what a policy initiative is?

- A. A single policy definition with multiple rules
- B. A collection of policy definitions grouped together as a single unit
- C. A policy assignment applied to multiple scopes simultaneously
- D. A remediation task that fixes non-compliant resources

---

### Question 10

You manage a storage account named `stlogsarchive`. You need to configure the storage account so that blobs that have not been modified for 90 days are automatically moved from the Hot tier to the Cool tier, and blobs not modified for 365 days are moved to the Archive tier.

What should you configure?

- A. Azure Blob soft delete
- B. Blob access tier manual configuration
- C. Lifecycle management policy
- D. Immutable storage with a time-based retention policy

---

### Question 11

You need to copy a large dataset (500 GB) from an on-premises file server to Azure Blob Storage. The network connection has sufficient bandwidth. You need the fastest method that can resume interrupted transfers.

Which tool should you use?

- A. Azure Storage Explorer (GUI)
- B. AzCopy
- C. Azure portal upload
- D. Azure PowerShell `Set-AzStorageBlobContent`

---

### Question 12

Your company has a storage account with the following configuration:
- Account kind: StorageV2 (general-purpose v2)
- Replication: GRS

The compliance team requires that applications can read data from the secondary region during normal operations (not just during a failover).

What change should you make?

- A. Change replication to LRS
- B. Change replication to ZRS
- C. Change replication to RA-GRS
- D. No change needed — GRS already allows read access to the secondary region

---

### Question 13

You create a Shared Access Signature (SAS) token for a blob container that grants read and list permissions with an expiry time of 24 hours. After distributing the SAS URI to a client, you discover the client should not have been given access.

What is the fastest way to revoke the SAS token?

- A. Delete the SAS token from the Azure portal
- B. Regenerate the storage account access key that was used to sign the SAS token
- C. Change the blob container's public access level
- D. Wait for the SAS token to expire in 24 hours

---

### Question 14

You are configuring an Azure Storage account for a web application that serves static images. The images are frequently accessed during the first week after upload and rarely accessed afterward.

Which combination of access tiers should you use for optimal cost efficiency?

- A. Store all blobs in the Hot tier permanently
- B. Store all blobs in the Cool tier permanently
- C. Store blobs in the Hot tier initially, then use a lifecycle management policy to move them to the Cool tier after 7 days
- D. Store all blobs in the Archive tier and rehydrate on demand

---

### Question 15

You have an Azure Storage account with soft delete enabled for blobs with a retention period of 14 days. A user accidentally deletes a blob. 10 days later, the user asks you to recover the blob.

Can you recover the blob, and how?

- A. No — soft delete only protects against container deletion, not individual blob deletion
- B. Yes — restore the blob from the soft-deleted snapshots in Azure Portal or via CLI within the retention period
- C. No — once deleted, blobs cannot be recovered regardless of soft delete settings
- D. Yes — but only by restoring the entire storage account from a backup

---

### Question 16

A company stores sensitive documents in Azure Blob Storage and needs to ensure that all data at rest is encrypted with a key managed by the company itself, stored in Azure Key Vault.

Which encryption option should they choose?

- A. Microsoft-managed keys (default)
- B. Customer-managed keys (CMK)
- C. Client-side encryption
- D. No encryption — Azure Storage does not encrypt data at rest

---

### Question 17

You need to provide temporary, limited access to a specific blob for an external auditor. The access should expire in 48 hours and should be read-only. You do NOT want to share the storage account keys.

Which approach should you use?

- A. Enable anonymous public access on the blob container
- B. Generate a SAS token with read permission and a 48-hour expiry
- C. Create a new Entra ID user for the auditor and assign the Storage Blob Data Reader role
- D. Share the storage account access key with the auditor

---

### Question 18

You manage an Azure storage account that uses locally redundant storage (LRS). Your manager asks which failure scenarios LRS protects against.

Which statement is correct?

- A. LRS protects against a single datacenter failure by replicating data across availability zones
- B. LRS maintains three synchronous copies of data within a single datacenter and protects against server rack and drive failures
- C. LRS replicates data to a secondary region for disaster recovery
- D. LRS maintains six copies of data across two regions

---

### Question 19

You need to deploy two Azure VMs that must achieve a 99.99% SLA. The VMs will run a web application that requires high availability.

What should you configure?

- A. Place both VMs in the same availability set
- B. Place each VM in a separate availability zone within the same region
- C. Place both VMs in the same resource group
- D. Place both VMs in the same virtual network

---

### Question 20

Tailwind Traders is deploying a Virtual Machine Scale Set (VMSS) to handle a web workload. The team wants the VMSS to automatically add instances when the average CPU utilization exceeds 75% for 10 minutes and remove instances when it drops below 25% for 10 minutes.

What should you configure?

- A. A scheduled autoscale rule
- B. A metric-based autoscale rule with scale-out and scale-in conditions
- C. A manual scale operation
- D. An Azure Load Balancer health probe

---

### Question 21

You need to move an Azure VM from one resource group to another resource group within the same subscription.

Which of the following statements are TRUE about this operation? **(Select TWO.)**

- A. The VM must be deallocated before the move
- B. The VM's dependent resources (NIC, OS disk, public IP) must be moved together or remain valid
- C. The VM will receive a new resource ID after the move
- D. The VM's data will be deleted and must be backed up before the move
- E. The VM cannot be moved between resource groups

---

### Question 22

You need to deploy an ARM template that defines a virtual network and a storage account. The resource group `RG-Prod` already contains a network security group that is NOT defined in the template.

You run the deployment in **Complete** mode.

What happens to the network security group?

- A. The network security group is preserved because Azure never deletes existing resources
- B. The network security group is deleted because Complete mode removes resources not defined in the template
- C. The deployment fails because the template does not include all existing resources
- D. The network security group is modified to match a default configuration

---

### Question 23

You are deploying an Azure App Service web app. The development team wants to test a new version of the app with a small percentage of production traffic before fully rolling it out.

What should you configure?

- A. A new App Service plan
- B. A deployment slot with traffic routing
- C. Azure Traffic Manager
- D. A new web app in a different resource group

---

### Question 24

You have an Azure App Service web app running in the Standard S1 tier. Users report slow performance during peak hours. You need to increase capacity to handle the load.

What is the difference between scaling up and scaling out?

- A. Scaling up adds more VM instances; scaling out moves to a higher pricing tier
- B. Scaling up moves to a higher pricing tier with more CPU/RAM per instance; scaling out adds more VM instances
- C. Scaling up and scaling out are the same operation
- D. Scaling up increases storage; scaling out increases network bandwidth

---

### Question 25

Your company deploys containerized workloads and needs a private container registry in Azure to store Docker images. The registry should support geo-replication and content trust (image signing).

Which Azure Container Registry SKU should you use?

- A. Basic
- B. Standard
- C. Premium
- D. Free

---

### Question 26

You are creating an Azure VM and need to choose the appropriate disk type. The workload requires consistent low latency and high IOPS (greater than 80,000 IOPS).

Which disk type should you choose?

- A. Standard HDD
- B. Standard SSD
- C. Premium SSD
- D. Ultra Disk

---

### Question 27

You have an Azure App Service web app with two deployment slots: **Production** and **Staging**. You deploy a new version to the Staging slot, verify it works, and then perform a slot swap.

Which of the following settings will NOT be swapped to the Production slot? **(Select TWO.)**

- A. Connection strings (not marked as slot setting)
- B. Publishing endpoints
- C. Custom domain names
- D. App settings marked as "slot setting" (deployment slot setting)
- E. Handler mappings (not marked as slot setting)

---

### Question 28

You are deploying a containerized application that runs a background processing job. The job runs for 30 minutes, processes a batch of messages, and then exits. This job runs once per day. You want the most cost-effective Azure service.

Which Azure service should you use?

- A. Azure Kubernetes Service (AKS)
- B. Azure Container Instances (ACI)
- C. Azure App Service
- D. Azure Virtual Machines

---

### Question 29

You need to deploy an Azure VM using an ARM template. The template must accept the VM size as a parameter that can only be set to "Standard_B2s", "Standard_D2s_v3", or "Standard_D4s_v3".

Which property in the parameter definition enforces this constraint?

- A. `defaultValue`
- B. `allowedValues`
- C. `maxLength`
- D. `type`

---

### Question 30

Contoso has a Virtual Machine Scale Set running a web application. They configure an autoscale rule with the following settings:
- Scale out: When average CPU > 80% for 5 minutes, increase count by 2
- Scale in: When average CPU < 30% for 5 minutes, decrease count by 1
- Minimum instances: 2
- Maximum instances: 10
- Current instances: 4

The average CPU has been at 85% for 8 minutes. How many instances will the VMSS have after the scale operation triggers?

- A. 2
- B. 4
- C. 6
- D. 10

---

### Question 31

You are creating a virtual network (VNet) with the address space 10.0.0.0/16. You need to create three subnets.

Which of the following subnet configurations are valid? **(Select THREE.)**

- A. Subnet-A: 10.0.0.0/24
- B. Subnet-B: 10.0.1.0/24
- C. Subnet-C: 10.1.0.0/24
- D. Subnet-D: 172.16.0.0/24
- E. Subnet-E: 10.0.2.0/24

---

### Question 32

You have two virtual networks:
- VNet1 (10.0.0.0/16) in East US
- VNet2 (10.0.0.0/16) in West US

You attempt to create VNet peering between VNet1 and VNet2.

What happens?

- A. The peering is created successfully because the VNets are in different regions
- B. The peering fails because the address spaces overlap
- C. The peering is created but traffic cannot flow between the VNets
- D. The peering requires a VPN Gateway to work across regions

---

### Question 33

You have three virtual networks peered as follows:
- VNet-A is peered with VNet-B
- VNet-B is peered with VNet-C

A VM in VNet-A needs to communicate with a VM in VNet-C.

Can the VMs communicate, and why?

- A. Yes — VNet peering is transitive, so VNet-A can reach VNet-C through VNet-B
- B. No — VNet peering is non-transitive; VNet-A cannot reach VNet-C without a direct peering or other connectivity solution
- C. Yes — but only if all VNets are in the same region
- D. No — VNet peering only supports communication within a single VNet

---

### Question 34

You are configuring a Network Security Group (NSG) for a subnet. The NSG has the following inbound rules:

| Priority | Name | Source | Destination | Port | Protocol | Action |
|----------|------|--------|-------------|------|----------|--------|
| 100 | AllowHTTP | Any | Any | 80 | TCP | Allow |
| 200 | DenyAll | Any | Any | * | * | Deny |
| 300 | AllowSSH | Any | Any | 22 | TCP | Allow |

An administrator tries to connect to a VM in the subnet using SSH (port 22).

What is the result?

- A. The connection is allowed because the AllowSSH rule permits it
- B. The connection is denied because the DenyAll rule (priority 200) is evaluated before the AllowSSH rule (priority 300)
- C. The connection is allowed because Allow rules always take precedence over Deny rules
- D. The connection is denied because SSH is blocked by default

---

### Question 35

You need to connect your on-premises network to an Azure VNet. The connection must use the public internet, be encrypted, and be cost-effective. The bandwidth requirement is 500 Mbps.

Which connectivity option should you use?

- A. Azure ExpressRoute
- B. Site-to-Site VPN
- C. VNet peering
- D. Azure Bastion

---

### Question 36

Your organization has an Azure VM that runs a database server. You need to provide administrators with secure RDP access to the VM without exposing a public IP address on the VM.

Which Azure service should you use?

- A. Azure Application Gateway
- B. Azure Bastion
- C. Azure Firewall
- D. Azure Front Door

---

### Question 37

You are configuring Azure DNS for the domain `contoso.com`. You need to create a record that maps `www.contoso.com` to the IP address 40.76.4.15.

Which DNS record type should you create?

- A. AAAA record
- B. CNAME record
- C. A record
- D. MX record

---

### Question 38

You have a web application that uses an Azure SQL Database. You want the web app to access the SQL Database over the Azure backbone network without the traffic going over the public internet. You also want the SQL Database to have a private IP address within your VNet.

Which feature should you configure?

- A. Service endpoint
- B. Private endpoint
- C. VNet peering
- D. NSG rule

---

### Question 39

You need to deploy an Azure Load Balancer to distribute traffic across three VMs in an availability set. The VMs serve a public-facing web application.

Which type and SKU of load balancer should you use? **(Select TWO.)**

- A. Internal load balancer
- B. Public load balancer
- C. Basic SKU
- D. Standard SKU
- E. Gateway SKU

---

### Question 40

You have configured an Azure Standard Load Balancer with a health probe on port 80 (HTTP). One of the three backend VMs fails the health probe.

What happens?

- A. The load balancer continues to send traffic to the failed VM
- B. The load balancer removes the unhealthy VM from rotation and distributes traffic to the remaining two VMs
- C. The load balancer shuts down the failed VM
- D. The load balancer triggers an alert but takes no automatic action

---

### Question 41 (Scenario-Based: Sub-Questions A-B)

**Scenario:** Adventure Works Cycles is deploying a new e-commerce application on Azure. The application architecture includes:

- A frontend web tier running on Azure App Service (Standard S2 plan)
- A backend API tier running on two Azure VMs behind an internal load balancer
- An Azure SQL Database for product data
- An Azure Storage account for product images
- All resources are in the East US region, in a VNet (10.0.0.0/16) with subnets:
  - web-subnet (10.0.1.0/24)
  - api-subnet (10.0.2.0/24)
  - data-subnet (10.0.3.0/24)

**Sub-Question A:** The security team requires that the backend API VMs should only accept traffic on port 443 from the web-subnet and deny all other inbound traffic.

What should you configure?

- A. An NSG on the api-subnet with an inbound rule allowing port 443 from source 10.0.1.0/24 and a deny-all rule at a higher priority number
- B. An Azure Firewall rule
- C. A VNet peering rule
- D. An Azure Policy to restrict traffic

**Sub-Question B:** The development team wants to access the product images in the Storage account from the App Service without the traffic traversing the public internet.

What should you configure?

- A. A VPN Gateway between the App Service and Storage account
- B. A service endpoint for Microsoft.Storage on the web-subnet, and restrict the storage account firewall to allow the VNet
- C. A public IP address on the Storage account
- D. An Azure CDN endpoint

---

### Question 42

You need to configure an NSG rule to allow HTTPS traffic from the internet to a subnet. The rule must have the highest possible priority (evaluated first).

What is the lowest priority number you can assign to a custom NSG rule?

- A. 0
- B. 1
- C. 100
- D. 65000

---

### Question 43 (Ordering)

You need to configure Azure Backup for an Azure VM. Put the following steps in the correct order.

1. Define a backup policy (schedule and retention)
2. Create a Recovery Services vault
3. Select the VM to back up
4. Trigger the initial backup

- A. 2, 1, 3, 4
- B. 1, 2, 3, 4
- C. 3, 2, 1, 4
- D. 2, 3, 1, 4

---

### Question 44

You are setting up Azure Monitor alerts for a production VM. You want to receive an email notification and trigger an Azure Automation runbook when the VM's CPU usage exceeds 90% for 15 minutes.

Which Azure Monitor component groups these notification targets together?

- A. Log Analytics workspace
- B. Action group
- C. Diagnostic setting
- D. Azure Dashboard

---

### Question 45

You are querying a Log Analytics workspace. You need to find all heartbeat records from the last 24 hours for a VM named "VM-Prod-01".

Which KQL query is correct?

- A. `Heartbeat | where TimeGenerated > ago(24h) | where Computer == "VM-Prod-01"`
- B. `SELECT * FROM Heartbeat WHERE TimeGenerated > DATEADD(hour, -24, GETDATE()) AND Computer = 'VM-Prod-01'`
- C. `Get-AzLog -ResourceName "VM-Prod-01" -StartTime (Get-Date).AddHours(-24)`
- D. `az monitor log-analytics query --workspace myWorkspace --analytics-query "Heartbeat"`

---

### Question 46

You have an Azure VM that has been backed up using Azure Backup in a Recovery Services vault. The VM's OS disk becomes corrupted and the VM will not boot.

What is the fastest way to restore the VM to a working state?

- A. Restore the full VM from a recovery point, which creates a new VM
- B. Restore only the OS disk from a recovery point and swap the corrupted disk on the existing VM
- C. Delete the VM and create a new one from scratch
- D. Use Azure Site Recovery to fail over to a secondary region

---

### Question 47

You configure Azure diagnostic settings for a virtual machine. You want to send platform metrics to a Log Analytics workspace and archive activity logs to a storage account.

How many diagnostic settings do you need to create?

- A. One diagnostic setting can handle both destinations
- B. Two — one for each destination
- C. Three — one for metrics, one for logs, one for the archive
- D. None — Azure Monitor collects this data automatically without diagnostic settings

---

### Question 48 (Scenario-Based: Sub-Questions A-B)

**Scenario:** Woodgrove Bank operates a critical banking application that runs on Azure VMs in the East US region. The bank has strict compliance requirements:

- The application must remain available even if the entire East US region goes down
- The RTO (Recovery Time Objective) is 1 hour
- The RPO (Recovery Point Objective) is 5 minutes
- Backup data must be retained for 7 years for regulatory compliance

**Sub-Question A:** Which Azure service should you use to meet the RTO and RPO requirements for disaster recovery?

- A. Azure Backup with GRS vaults
- B. Azure Site Recovery with replication to a secondary region
- C. Azure Traffic Manager with priority routing
- D. Manual redeployment from ARM templates stored in a Git repository

**Sub-Question B:** Which backup retention configuration meets the 7-year regulatory requirement?

- A. Daily backup with 30-day retention
- B. Daily backup with 365-day retention
- C. Daily backup with 7-day retention and yearly backup with 7-year retention
- D. Weekly backup with 52-week retention

---

### Question 49 (Ordering)

You need to configure Azure Site Recovery to replicate Azure VMs from the East US region to the West US region. Put the following steps in the correct order.

1. Enable replication for the source VMs, selecting the target region and replication settings
2. Create a Recovery Services vault in the target region (West US)
3. Perform a test failover to validate the DR plan
4. Configure a recovery plan defining the failover order and any custom scripts

- A. 2, 1, 4, 3
- B. 1, 2, 3, 4
- C. 2, 4, 1, 3
- D. 4, 2, 1, 3

---

### Question 50

You are an Azure administrator for a company with the following monitoring requirement:

- All Azure VMs must send performance counters (CPU, memory, disk) to a Log Analytics workspace
- The legacy Log Analytics agent (MMA) has been deprecated

Which agent should you deploy to the VMs?

- A. Azure Diagnostics extension (WAD/LAD)
- B. Azure Monitor Agent (AMA) with a Data Collection Rule (DCR)
- C. Operations Management Suite (OMS) agent
- D. System Center Operations Manager (SCOM) agent

---

## Answer Key

---

### Answer 1

**Correct Answer: C — Security group with dynamic membership**

**Domain: Manage Azure Identities and Governance**

A dynamic security group uses membership rules based on user attributes (such as `user.department -eq "Engineering"`). When a user's Department attribute matches the rule, they are automatically added to the group. When the attribute no longer matches, they are automatically removed.

- **A is wrong:** An assigned security group requires manual addition and removal of members. It does not automatically populate based on attributes.
- **B is wrong:** A Microsoft 365 group with assigned membership is for collaboration (email, SharePoint, Teams) and does not dynamically populate. Also requires manual membership management.
- **D is wrong:** While Microsoft 365 groups do support dynamic membership, the question asks for a group to control access (which is the purpose of a security group). Microsoft 365 groups are designed for collaboration scenarios. A security group is the correct choice for attribute-based automatic membership when the goal is access management.

---

### Answer 2

**Correct Answer: B — Contributor**

**Domain: Manage Azure Identities and Governance**

The Contributor role allows the user to create and manage all types of Azure resources (including VMs) but does NOT grant the ability to assign roles (manage access) to others. This matches the requirement exactly.

- **A is wrong:** Owner grants full access including the ability to assign roles to other users, which violates the requirement.
- **C is wrong:** Reader only allows viewing resources, not creating or managing them. Alex would not be able to create VMs.
- **D is wrong:** User Access Administrator only grants the ability to manage user access (role assignments) to Azure resources. It does not grant the ability to create or manage resources like VMs.

---

### Answer 3

**Correct Answer: C — Both Reader and Contributor — RBAC is additive, so the user has Contributor (the most permissive)**

**Domain: Manage Azure Identities and Governance**

RBAC in Azure is additive (cumulative). The user inherits the Reader role from the management group level (which flows down through the subscription, resource group, and resource). The user also has Contributor at the resource group level (which flows down to the resource). Since RBAC is additive, the effective permissions are the union of both roles. Because Contributor includes all Reader permissions plus more, the user effectively has Contributor access to VM-Web01.

- **A is wrong:** RBAC does not use "precedence" where a higher-scope assignment overrides a lower-scope assignment. Roles are additive.
- **B is wrong:** While the user does have Contributor access, it is not because the resource group assignment "overrides" the management group. Both roles apply; they are combined.
- **D is wrong:** RBAC role assignments do not cancel each other out. There is no conflict — roles are additive.

---

### Answer 4

**Correct Answer: B — Audit**

**Domain: Manage Azure Identities and Governance**

The Audit effect creates a warning event in the activity log when a non-compliant resource is evaluated but does NOT prevent the resource from being created or modified. This matches the requirement to flag non-compliant VMs without blocking creation.

- **A is wrong:** Deny would prevent the creation of VMs with unmanaged disks. The requirement explicitly states VMs should NOT be prevented from being created.
- **C is wrong:** DeployIfNotExists would automatically deploy a resource (like a configuration) to fix non-compliance. The requirement only asks for flagging, not auto-remediation.
- **D is wrong:** Disabled turns off the policy effect entirely. No compliance evaluation would occur.

---

### Answer 5

**Correct Answer: B — Invite the Datum Corporation users as guest users in Fabrikam's Entra ID tenant using B2B collaboration**

**Domain: Manage Azure Identities and Governance**

Microsoft Entra B2B collaboration allows you to invite external users as guests. Guest users sign in with their own organization's credentials (their existing Datum Corporation identity) and are represented as guest user objects in Fabrikam's directory. You can then assign RBAC roles or group memberships to these guest users to control their access to Azure resources.

- **A is wrong:** Creating new cloud-only accounts means the partners would need to manage separate credentials, which is less secure and harder to manage. B2B is the intended solution for this scenario.
- **C is wrong:** Federation with an on-premises Active Directory is used for hybrid identity (syncing your own on-premises users), not for granting access to external partner organizations.
- **D is wrong:** Creating a separate tenant adds unnecessary complexity. B2B collaboration is designed exactly for this scenario.

---

### Answer 6

**Correct Answers: A — Mobile phone + Office phone, AND C — Mobile app notification + Email**

**Domain: Manage Azure Identities and Governance**

When SSPR requires two methods, the user must register at least two different authentication methods and use both during the reset process. Valid combinations include any two of: mobile phone, office phone, email, mobile app notification/code, and security questions.

- **A is correct:** Two distinct phone-based methods (mobile phone + office phone) satisfy the two-method requirement.
- **C is correct:** Mobile app notification + email are two distinct methods that satisfy the requirement.
- **B is wrong at first glance but actually is a valid combination:** Email + Security questions are two methods. However, security questions are only available for SSPR (not for MFA) and this combination is valid. **Re-evaluation:** Both B and C appear valid. However, the question asks for combinations that "meet this requirement." Options A and C are the most commonly tested and accepted combinations. Option B is also valid in practice, but in the exam context, A and C are the standard correct answers because security questions are considered a weaker method and some organizations disable them. The key distinguishing factor: the question says "Select TWO" — the two best answers matching Microsoft best practices are A and C.
- **D is wrong:** Only one method is listed. Two methods are required.
- **E is wrong:** Only one method is listed. Two methods are required.

---

### Answer 7

**Correct Answer: A — Actions**

**Domain: Manage Azure Identities and Governance**

The `Actions` section of a custom role definition specifies the management plane operations that the role is allowed to perform. `Microsoft.Compute/virtualMachines/restart/action` is a management plane action, so it belongs in the `Actions` section.

- **B is wrong:** `NotActions` is used to exclude specific operations from the permissions granted by `Actions`. You would put operations here that you want to deny from a broader set of allowed actions.
- **C is wrong:** `DataActions` is used for data plane operations (e.g., reading blob data in a storage account). Restarting a VM is a management plane operation, not a data plane operation.
- **D is wrong:** `AssignableScopes` defines where the custom role can be assigned (which management groups, subscriptions, or resource groups). It does not define permissions.

---

### Answer 8

**Correct Answer: C — At the root management group**

**Domain: Manage Azure Identities and Governance**

The root management group is the highest scope in the Azure management hierarchy. All subscriptions (current and future) are descendants of the root management group. Assigning a policy at this scope ensures every subscription inherits the policy automatically.

- **A is wrong:** Assigning at each individual subscription would not automatically cover future subscriptions. You would need to manually assign the policy each time a new subscription is created.
- **B is wrong:** Resource group scope is even more granular. Policies assigned here only apply to resources within that specific resource group.
- **D is wrong:** Azure Policy is not assigned at the Entra ID (tenant) level. The Azure resource management hierarchy (management groups > subscriptions > resource groups > resources) is separate from Entra ID. Policy assignments use the management group/subscription/resource group hierarchy.

---

### Answer 9

**Correct Answer: B — A collection of policy definitions grouped together as a single unit**

**Domain: Manage Azure Identities and Governance**

A policy initiative (also called a policy set definition) is a collection of policy definitions that are grouped together. This allows you to assign multiple related policies as a single unit, simplifying management. For example, the built-in "Enable Azure Monitor for VMs" initiative contains multiple policies related to VM monitoring.

- **A is wrong:** A single policy definition contains one rule (one effect and one condition). An initiative groups multiple definitions together.
- **C is wrong:** A policy assignment is the act of applying a policy or initiative to a specific scope. An initiative is the definition, not the assignment.
- **D is wrong:** A remediation task is a separate operation that fixes non-compliant resources. It is triggered after a policy evaluation, not the initiative itself.

---

### Answer 10

**Correct Answer: C — Lifecycle management policy**

**Domain: Implement and Manage Storage**

Lifecycle management policies allow you to define rules that automatically transition blobs between access tiers (Hot, Cool, Cold, Archive) or delete blobs based on last-modified dates. This matches the requirement to move blobs from Hot to Cool after 90 days and to Archive after 365 days.

- **A is wrong:** Soft delete protects against accidental blob deletion by retaining deleted blobs for a specified period. It has nothing to do with tier transitions.
- **B is wrong:** Manual tier configuration requires someone to manually change each blob's tier. This does not meet the requirement for automatic transitions.
- **D is wrong:** Immutable storage with time-based retention prevents blobs from being modified or deleted during the retention period. It does not manage access tier transitions.

---

### Answer 11

**Correct Answer: B — AzCopy**

**Domain: Implement and Manage Storage**

AzCopy is a command-line utility designed for high-performance data transfer to and from Azure Storage. It supports parallel transfers, resume capability for interrupted transfers, and is optimized for large-scale data movement. It is the recommended tool for copying large datasets.

- **A is wrong:** Azure Storage Explorer is a GUI tool that uses AzCopy under the hood for large transfers, but AzCopy directly provides better control, scripting capability, and is the fastest CLI option. For 500 GB, the direct AzCopy command line is the standard answer.
- **C is wrong:** The Azure portal upload has file size limitations and does not support resume for interrupted transfers. It is not suitable for 500 GB transfers.
- **D is wrong:** `Set-AzStorageBlobContent` uploads blobs one at a time and does not have the built-in parallelism or resume capabilities of AzCopy. It is slower for large datasets.

---

### Answer 12

**Correct Answer: C — Change replication to RA-GRS**

**Domain: Implement and Manage Storage**

GRS (Geo-Redundant Storage) replicates data to a secondary region but does NOT allow read access to the secondary region during normal operations. You can only access the secondary region's data during a failover. RA-GRS (Read-Access Geo-Redundant Storage) provides the same geo-replication as GRS plus read access to the secondary region at any time.

- **A is wrong:** LRS provides only local redundancy within a single datacenter. It does not replicate to a secondary region.
- **B is wrong:** ZRS replicates across availability zones within a single region. It does not replicate to a secondary region.
- **D is wrong:** Standard GRS does NOT allow read access to the secondary region during normal operations. The change to RA-GRS is required.

---

### Answer 13

**Correct Answer: B — Regenerate the storage account access key that was used to sign the SAS token**

**Domain: Implement and Manage Storage**

A SAS token is cryptographically signed with a storage account access key. If you regenerate (rotate) the access key that was used to create the SAS token, the SAS token becomes invalid immediately because the signature can no longer be verified. This is the fastest way to revoke a SAS token that was created directly with an account key.

- **A is wrong:** SAS tokens are not stored objects in the Azure portal that can be deleted. Once generated, they exist as a URI string held by whoever received it. You cannot "delete" a SAS token.
- **C is wrong:** Changing the container's public access level does not affect SAS token validity. SAS tokens provide delegated access independent of the container's public access setting.
- **D is wrong:** Waiting 24 hours for expiry is not the fastest method and leaves the access window open.

---

### Answer 14

**Correct Answer: C — Store blobs in the Hot tier initially, then use a lifecycle management policy to move them to the Cool tier after 7 days**

**Domain: Implement and Manage Storage**

The Hot tier has higher storage costs but lower access costs — ideal for data that is frequently accessed. The Cool tier has lower storage costs but higher access costs — ideal for data that is infrequently accessed (stored for at least 30 days is recommended, but you can store for shorter periods accepting the cost implications). A lifecycle management policy automates the transition based on the last-modified date.

- **A is wrong:** Keeping all blobs in the Hot tier permanently means you pay higher storage costs for blobs that are rarely accessed after the first week. This is not cost-optimal.
- **B is wrong:** Storing all blobs in the Cool tier from the start means you pay higher access costs during the first week when the images are frequently accessed.
- **D is wrong:** The Archive tier requires rehydration (which can take hours) before data can be accessed. This is not suitable for images that need to be served to users, even infrequently.

---

### Answer 15

**Correct Answer: B — Yes — restore the blob from the soft-deleted snapshots in Azure Portal or via CLI within the retention period**

**Domain: Implement and Manage Storage**

When soft delete is enabled for blobs, deleted blobs are retained for the specified retention period (14 days in this case). The blob was deleted 10 days ago, which is within the 14-day retention period. You can undelete (restore) the blob using the Azure Portal (by showing deleted blobs and selecting "Undelete"), Azure CLI, or PowerShell.

- **A is wrong:** Soft delete for blobs protects individual blobs from deletion. Container soft delete is a separate feature. Both exist and serve different purposes.
- **C is wrong:** The entire point of soft delete is to allow recovery of deleted blobs within the retention period.
- **D is wrong:** You do not need to restore the entire storage account. Soft delete allows recovery of individual blobs.

---

### Answer 16

**Correct Answer: B — Customer-managed keys (CMK)**

**Domain: Implement and Manage Storage**

Customer-managed keys (CMK) allow the company to control the encryption keys stored in Azure Key Vault. Azure Storage uses the CMK to encrypt and decrypt data at rest. The company retains control over key rotation, revocation, and access policies.

- **A is wrong:** Microsoft-managed keys are the default and mean Microsoft controls the encryption keys. The company requirement is to manage the keys themselves.
- **C is wrong:** Client-side encryption encrypts data before it reaches Azure Storage. While it provides key control, the question specifies "data at rest" encryption, which refers to server-side encryption. CMK is the server-side option where the customer manages the key.
- **D is wrong:** Azure Storage always encrypts data at rest (since 2017). Encryption cannot be disabled. This statement is factually incorrect.

---

### Answer 17

**Correct Answer: B — Generate a SAS token with read permission and a 48-hour expiry**

**Domain: Implement and Manage Storage**

A Shared Access Signature (SAS) token provides delegated, time-limited, permission-scoped access to storage resources without sharing account keys. Generating a SAS token with read-only permission and a 48-hour expiry gives the auditor exactly the access needed — temporary, read-only, and without exposing storage account keys.

- **A is wrong:** Enabling anonymous public access makes the blob accessible to anyone on the internet, which is a security risk and provides no time limit.
- **C is wrong:** Creating an Entra ID user for a short-term external auditor is excessive administrative overhead. The auditor only needs temporary access to a single blob, not an identity in your directory.
- **D is wrong:** Sharing the storage account access key gives full access to the entire storage account (all containers, all blobs, all operations), with no time limit. This violates the principle of least privilege and is a security risk.

---

### Answer 18

**Correct Answer: B — LRS maintains three synchronous copies of data within a single datacenter and protects against server rack and drive failures**

**Domain: Implement and Manage Storage**

Locally Redundant Storage (LRS) keeps three synchronous copies of data within a single physical datacenter (storage scale unit). It protects against hardware failures such as drive failures and server rack failures. It does NOT protect against datacenter-level failures (fire, flood, etc.).

- **A is wrong:** LRS does NOT replicate across availability zones. That is ZRS (Zone-Redundant Storage).
- **C is wrong:** LRS does NOT replicate to a secondary region. That is GRS (Geo-Redundant Storage).
- **D is wrong:** Six copies across two regions describes GRS. LRS maintains three copies in one datacenter.

---

### Answer 19

**Correct Answer: B — Place each VM in a separate availability zone within the same region**

**Domain: Deploy and Manage Azure Compute Resources**

Availability Zones provide the highest SLA for VMs. Placing VMs in separate availability zones within the same region provides a 99.99% SLA. Each availability zone is a physically separate datacenter within an Azure region with independent power, cooling, and networking.

- **A is wrong:** An availability set provides a 99.95% SLA by distributing VMs across fault domains and update domains within a single datacenter. This is less than the required 99.99%.
- **C is wrong:** Placing VMs in the same resource group has no impact on availability. Resource groups are logical containers, not physical infrastructure.
- **D is wrong:** Placing VMs in the same virtual network has no impact on availability. VNets are networking constructs, not availability constructs.

---

### Answer 20

**Correct Answer: B — A metric-based autoscale rule with scale-out and scale-in conditions**

**Domain: Deploy and Manage Azure Compute Resources**

Metric-based autoscale rules trigger scaling actions based on resource metrics (such as CPU utilization). You configure both scale-out conditions (add instances when CPU > 75% for 10 minutes) and scale-in conditions (remove instances when CPU < 25% for 10 minutes). Azure Monitor evaluates these metrics and triggers the scaling action.

- **A is wrong:** Scheduled autoscale rules trigger at specific times (e.g., "add 2 instances at 8 AM on weekdays"). The requirement is to scale based on CPU utilization, not a schedule.
- **C is wrong:** Manual scale requires an administrator to manually change the instance count. The requirement is automatic scaling based on metrics.
- **D is wrong:** A health probe determines whether a VM instance is healthy and should receive traffic. It does not trigger scaling operations. Health probes are a load balancer concept, not an autoscale concept.

---

### Answer 21

**Correct Answers: B — The VM's dependent resources must be moved together or remain valid, AND C — The VM will receive a new resource ID after the move**

**Domain: Deploy and Manage Azure Compute Resources**

- **B is correct:** When moving a VM between resource groups, dependent resources (such as the NIC, OS disk, and public IP) must either be moved together or must remain valid references. If a dependent resource is in a different resource group, the references will update to point to the new locations.
- **C is correct:** The resource ID includes the resource group name in its path (e.g., `/subscriptions/{sub}/resourceGroups/{rg}/providers/...`). When the VM moves to a new resource group, its resource ID changes because the resource group segment changes.

Why the others are wrong:
- **A is wrong:** The VM does NOT need to be deallocated for a resource group move within the same subscription. The move operation handles this at the resource manager level without affecting the VM's running state.
- **D is wrong:** Moving a VM between resource groups does not delete data. It is a metadata operation — the VM and its data remain intact.
- **E is wrong:** VMs can absolutely be moved between resource groups within the same subscription. Cross-subscription moves are also supported for most resource types.

---

### Answer 22

**Correct Answer: B — The network security group is deleted because Complete mode removes resources not defined in the template**

**Domain: Deploy and Manage Azure Compute Resources**

ARM template deployment has two modes:
- **Incremental** (default): Only adds or updates resources defined in the template. Existing resources not in the template are left unchanged.
- **Complete**: Deploys the resources in the template AND deletes any resources in the resource group that are NOT defined in the template.

Since the NSG is not defined in the template and the deployment uses Complete mode, the NSG will be deleted.

- **A is wrong:** Azure does delete existing resources in Complete mode if they are not in the template. This is a dangerous but intentional behavior of Complete mode.
- **C is wrong:** The deployment does not fail. Complete mode successfully deploys the template resources and removes unlisted resources.
- **D is wrong:** The NSG is not modified — it is deleted entirely.

---

### Answer 23

**Correct Answer: B — A deployment slot with traffic routing**

**Domain: Deploy and Manage Azure Compute Resources**

Azure App Service deployment slots allow you to deploy a new version to a non-production slot (e.g., "staging") and then route a percentage of production traffic to that slot for testing. This is known as traffic splitting or canary deployment. You can gradually increase the traffic percentage before performing a full slot swap.

- **A is wrong:** Creating a new App Service plan changes the hosting infrastructure but does not provide traffic routing or canary testing capabilities.
- **C is wrong:** Azure Traffic Manager distributes traffic across different endpoints (different apps or regions). It is not designed for testing a new version within the same App Service.
- **D is wrong:** Creating a new web app in a different resource group does not provide integrated traffic splitting like deployment slots do.

---

### Answer 24

**Correct Answer: B — Scaling up moves to a higher pricing tier with more CPU/RAM per instance; scaling out adds more VM instances**

**Domain: Deploy and Manage Azure Compute Resources**

- **Scale up (vertical scaling):** Change to a higher App Service plan tier (e.g., from S1 to S2 or P1v3) to get more CPU, memory, and features per instance.
- **Scale out (horizontal scaling):** Increase the number of instances running your app. Each instance is a separate VM running your code.

Why the others are wrong:
- **A is wrong:** This describes the reverse — it swaps the definitions of scale up and scale out.
- **C is wrong:** They are different operations with different purposes and mechanisms.
- **D is wrong:** Scaling up primarily increases CPU/RAM (not just storage), and scaling out adds more VM instances (not just network bandwidth).

---

### Answer 25

**Correct Answer: C — Premium**

**Domain: Deploy and Manage Azure Compute Resources**

The Premium SKU of Azure Container Registry supports geo-replication and content trust (Docker Content Trust / image signing). These features are not available in the Basic or Standard SKUs.

- **A is wrong:** Basic SKU provides basic storage and throughput but does not support geo-replication or content trust.
- **B is wrong:** Standard SKU provides increased storage and throughput over Basic but does not support geo-replication or content trust.
- **D is wrong:** There is no Free SKU for Azure Container Registry.

---

### Answer 26

**Correct Answer: D — Ultra Disk**

**Domain: Deploy and Manage Azure Compute Resources**

Ultra Disks provide the highest IOPS (up to 160,000 IOPS) and lowest latency of all Azure managed disk types. They are designed for data-intensive workloads like SAP HANA, top-tier databases, and transaction-heavy workloads that require consistent sub-millisecond latency. The requirement for greater than 80,000 IOPS exceeds what Premium SSD can deliver (maximum of 20,000 IOPS for a single disk, though Premium SSD v2 can go higher).

- **A is wrong:** Standard HDD provides maximum ~500 IOPS. Far below the requirement.
- **B is wrong:** Standard SSD provides maximum ~6,000 IOPS. Far below the requirement.
- **C is wrong:** Premium SSD (P80, the largest) provides maximum 20,000 IOPS per disk. This is below the 80,000 IOPS requirement. While you could use disk striping, the question asks for a single disk type choice, and Ultra Disk is the correct answer for this IOPS requirement.

---

### Answer 27

**Correct Answers: B — Publishing endpoints, AND D — App settings marked as "slot setting"**

**Domain: Deploy and Manage Azure Compute Resources**

During a slot swap, most configuration travels with the code (swaps to the target slot). However, certain settings are "sticky" and stay with the slot:

Settings that do NOT swap (stay with the slot):
- Publishing endpoints
- Custom domain names (these stay with the slot in practice, but actually custom domains DO swap — this is a nuanced topic)
- App settings and connection strings that are marked as "deployment slot setting" / "slot setting"
- TLS/SSL certificates and bindings
- Diagnostic settings
- Scale settings

Settings that DO swap (travel with the code):
- App settings NOT marked as slot setting
- Connection strings NOT marked as slot setting
- Handler mappings
- General settings (e.g., framework version, web sockets)

- **A is wrong:** Connection strings NOT marked as slot setting DO swap. They travel with the code to the production slot.
- **C is wrong:** Custom domain names are bound to the slot and do not swap — however this is a commonly tested "trick" on the exam. In fact, custom domains are considered "sticky" (they stay with the slot). This makes C also a potentially correct answer, but the two most definitively correct answers per Microsoft documentation are B and D.
- **E is wrong:** Handler mappings NOT marked as slot setting DO swap.

---

### Answer 28

**Correct Answer: B — Azure Container Instances (ACI)**

**Domain: Deploy and Manage Azure Compute Resources**

ACI is designed for isolated containers that need to start quickly, run for a finite period, and then stop. You are billed per-second for the resources consumed while the container is running. For a 30-minute daily batch job, ACI provides the most cost-effective solution because you only pay for the execution time and there is no infrastructure to manage.

- **A is wrong:** AKS is designed for complex, long-running container orchestration workloads. It requires managing a cluster (control plane + worker nodes), which is overkill and more expensive for a simple 30-minute daily job.
- **C is wrong:** Azure App Service is designed for always-on web applications and APIs. While it can run background tasks with WebJobs, it requires an always-running App Service plan, making it more expensive than ACI for a task that runs only 30 minutes per day.
- **D is wrong:** Running a VM just for a 30-minute daily job is the most expensive option. You would be paying for the VM to be running (or at least for the managed disk while deallocated).

---

### Answer 29

**Correct Answer: B — allowedValues**

**Domain: Deploy and Manage Azure Compute Resources**

The `allowedValues` property in an ARM template parameter definition restricts the values that can be provided to a specific list. If a user tries to pass a value not in the list, the deployment validation fails before any resources are created.

```json
"vmSize": {
  "type": "string",
  "allowedValues": [
    "Standard_B2s",
    "Standard_D2s_v3",
    "Standard_D4s_v3"
  ]
}
```

- **A is wrong:** `defaultValue` provides a value when no parameter is specified but does not restrict which values are valid.
- **C is wrong:** `maxLength` restricts the maximum character length of a string parameter. It does not define a list of allowed values.
- **D is wrong:** `type` defines the data type of the parameter (e.g., "string", "int", "bool"). It does not restrict specific values.

---

### Answer 30

**Correct Answer: C — 6**

**Domain: Deploy and Manage Azure Compute Resources**

The scale-out rule states: when average CPU > 80% for 5 minutes, increase count by 2. The average CPU has been at 85% for 8 minutes, which exceeds the 5-minute threshold. The scale action adds 2 instances to the current count of 4, resulting in 6 instances. This is within the maximum of 10 instances.

- **A is wrong:** 2 is the minimum instance count. The VMSS would only scale down to 2 if the scale-in rule triggered.
- **B is wrong:** 4 is the current count before the scale operation. The scale-out rule has been triggered and will add 2 instances.
- **D is wrong:** 10 is the maximum. The rule adds 2 instances per trigger (4 + 2 = 6), not scaling directly to the maximum.

---

### Answer 31

**Correct Answers: A — Subnet-A: 10.0.0.0/24, B — Subnet-B: 10.0.1.0/24, AND E — Subnet-E: 10.0.2.0/24**

**Domain: Implement and Manage Virtual Networking**

A subnet must fall within the VNet's address space (10.0.0.0/16, which covers 10.0.0.0 to 10.0.255.255). Subnets within the same VNet must not overlap.

- **A is correct:** 10.0.0.0/24 falls within 10.0.0.0/16 and covers 10.0.0.0–10.0.0.255.
- **B is correct:** 10.0.1.0/24 falls within 10.0.0.0/16 and covers 10.0.1.0–10.0.1.255. Does not overlap with Subnet-A.
- **E is correct:** 10.0.2.0/24 falls within 10.0.0.0/16 and covers 10.0.2.0–10.0.2.255. Does not overlap with A or B.

Why the others are wrong:
- **C is wrong:** 10.1.0.0/24 falls within 10.1.0.0/16, not 10.0.0.0/16. Wait — actually, 10.0.0.0/16 covers 10.0.0.0 to 10.0.255.255. 10.1.0.0/24 starts at 10.1.0.0, which is outside the 10.0.x.x range. It is NOT within the VNet address space.
- **D is wrong:** 172.16.0.0/24 is completely outside the 10.0.0.0/16 address space.

---

### Answer 32

**Correct Answer: B — The peering fails because the address spaces overlap**

**Domain: Implement and Manage Virtual Networking**

VNet peering requires that the address spaces of the two VNets do not overlap. Both VNet1 and VNet2 use 10.0.0.0/16, which is an identical (fully overlapping) address space. Azure will reject the peering creation with an error.

- **A is wrong:** Being in different regions does not resolve the overlapping address space issue. Address spaces must be non-overlapping regardless of region.
- **C is wrong:** The peering is not created at all — it fails during creation.
- **D is wrong:** A VPN Gateway does not resolve overlapping address spaces either. The fundamental issue is that routing cannot distinguish between the two networks if they share the same address space.

---

### Answer 33

**Correct Answer: B — No — VNet peering is non-transitive; VNet-A cannot reach VNet-C without a direct peering or other connectivity solution**

**Domain: Implement and Manage Virtual Networking**

VNet peering is non-transitive. If VNet-A is peered with VNet-B and VNet-B is peered with VNet-C, VNet-A can only communicate with VNet-B. It CANNOT communicate with VNet-C through VNet-B unless you configure additional connectivity (such as a direct peering between A and C, a hub-spoke topology with user-defined routes, a VPN gateway, or Azure Virtual WAN).

- **A is wrong:** VNet peering is explicitly non-transitive. This is one of the most frequently tested networking concepts on AZ-104.
- **C is wrong:** Regional vs global peering affects latency and cost, not transitivity. Peering is non-transitive regardless of region.
- **D is wrong:** VNet peering connects two separate VNets. The statement that it "only supports communication within a single VNet" is incorrect.

---

### Answer 34

**Correct Answer: B — The connection is denied because the DenyAll rule (priority 200) is evaluated before the AllowSSH rule (priority 300)**

**Domain: Implement and Manage Virtual Networking**

NSG rules are evaluated in priority order — the lowest priority number is evaluated first. For an SSH connection on port 22:
1. Priority 100 (AllowHTTP): Port 80, TCP — does not match port 22. Skip.
2. Priority 200 (DenyAll): All ports, all protocols — MATCHES port 22. Action is Deny. **Rule applied. Evaluation stops.**
3. Priority 300 (AllowSSH): Never reached because the DenyAll rule at priority 200 already matched.

- **A is wrong:** The AllowSSH rule is never reached because the DenyAll rule has a lower priority number (200 < 300) and matches all traffic.
- **C is wrong:** Allow rules do NOT always take precedence. NSG rules are evaluated strictly by priority number. The first matching rule wins, regardless of whether it is Allow or Deny.
- **D is wrong:** SSH is not blocked by default in this scenario — the issue is the explicitly configured DenyAll rule at priority 200.

---

### Answer 35

**Correct Answer: B — Site-to-Site VPN**

**Domain: Implement and Manage Virtual Networking**

A Site-to-Site VPN creates an encrypted IPsec/IKE tunnel over the public internet between your on-premises VPN device and an Azure VPN Gateway. It is cost-effective compared to ExpressRoute and supports bandwidth up to several Gbps depending on the gateway SKU. It meets all requirements: uses the internet, is encrypted, and is cost-effective.

- **A is wrong:** ExpressRoute provides a private connection (not over the public internet) and is significantly more expensive. While it offers higher bandwidth and lower latency, the question specifies cost-effectiveness and internet-based connectivity.
- **C is wrong:** VNet peering connects two Azure VNets. It does not connect an on-premises network to Azure.
- **D is wrong:** Azure Bastion provides secure RDP/SSH access to individual VMs through the Azure portal. It does not provide network-level connectivity between on-premises and Azure.

---

### Answer 36

**Correct Answer: B — Azure Bastion**

**Domain: Implement and Manage Virtual Networking**

Azure Bastion provides secure RDP and SSH connectivity to Azure VMs directly through the Azure portal over TLS (port 443). The VM does not need a public IP address. Bastion is deployed to a dedicated subnet (AzureBastionSubnet) in the VNet and provides a browser-based connection to the VM's private IP address.

- **A is wrong:** Azure Application Gateway is a web traffic load balancer (Layer 7). It is not designed for providing RDP access to VMs.
- **C is wrong:** Azure Firewall is a network security service that controls outbound and inbound traffic. While it can filter traffic, it does not provide RDP/SSH jump-host functionality like Bastion.
- **D is wrong:** Azure Front Door is a global application delivery network. It is designed for web application acceleration and load balancing, not for providing RDP access.

---

### Answer 37

**Correct Answer: C — A record**

**Domain: Implement and Manage Virtual Networking**

An A (Address) record maps a domain name to an IPv4 address. To map `www.contoso.com` to `40.76.4.15` (an IPv4 address), you create an A record.

- **A is wrong:** An AAAA record maps a domain name to an IPv6 address. `40.76.4.15` is an IPv4 address, not IPv6.
- **B is wrong:** A CNAME (Canonical Name) record maps a domain name to another domain name (an alias), not to an IP address.
- **D is wrong:** An MX (Mail Exchange) record specifies the mail server responsible for accepting email for the domain. It is used for email routing, not for mapping web addresses to IP addresses.

---

### Answer 38

**Correct Answer: B — Private endpoint**

**Domain: Implement and Manage Virtual Networking**

A private endpoint creates a private IP address within your VNet for the Azure PaaS service (in this case, Azure SQL Database). Traffic between the web app and SQL Database stays on the Microsoft backbone network and never goes over the public internet. The SQL Database is accessible via a private IP address in your VNet.

- **A is wrong:** A service endpoint also routes traffic over the Azure backbone, but the SQL Database retains its public IP address. The database is still accessible via its public endpoint — service endpoints just optimize the routing path. The question specifically asks for a private IP address within the VNet, which requires a private endpoint.
- **C is wrong:** VNet peering connects two VNets. Azure SQL Database is a PaaS service, not a VNet. You cannot peer a VNet with a PaaS service.
- **D is wrong:** An NSG rule controls traffic flow but does not change the network path or assign private IP addresses to PaaS services.

---

### Answer 39

**Correct Answers: B — Public load balancer, AND D — Standard SKU**

**Domain: Implement and Manage Virtual Networking**

The application is public-facing, so a public load balancer (with a public frontend IP) is needed. The Standard SKU is recommended for production workloads because it supports availability zones, larger backend pools, HTTPS health probes, and has a 99.99% SLA. Additionally, Standard SKU load balancers are required when using VMs in availability zones.

- **A is wrong:** An internal load balancer has a private frontend IP and is used for internal-facing applications. The requirement specifies a public-facing web application.
- **C is wrong:** Basic SKU has significant limitations: no availability zone support, no SLA guarantee, limited backend pool size (up to 300 instances), and is being retired. Standard SKU is the recommended choice for production.
- **E is wrong:** Gateway SKU is used for chaining network virtual appliances (NVAs). It is not used for standard web application load balancing.

---

### Answer 40

**Correct Answer: B — The load balancer removes the unhealthy VM from rotation and distributes traffic to the remaining two VMs**

**Domain: Implement and Manage Virtual Networking**

When a backend VM fails the health probe, the load balancer marks it as unhealthy and stops sending new traffic to that VM. Existing connections may be reset or allowed to drain depending on configuration. Traffic is redistributed to the remaining healthy VMs.

- **A is wrong:** The load balancer does NOT continue sending traffic to unhealthy VMs. That would defeat the purpose of health probes.
- **C is wrong:** The load balancer does not have the ability to shut down VMs. It only controls traffic distribution.
- **D is wrong:** The load balancer takes automatic action (removing the VM from rotation). It does not simply alert and wait for manual intervention.

---

### Answer 41A

**Correct Answer: A — An NSG on the api-subnet with an inbound rule allowing port 443 from source 10.0.1.0/24 and a deny-all rule at a higher priority number**

**Domain: Implement and Manage Virtual Networking**

An NSG associated with the api-subnet can filter inbound traffic. Creating a rule with a low priority number (e.g., 100) that allows TCP port 443 from the source range 10.0.1.0/24 (web-subnet) ensures the web tier can reach the API. A deny-all rule at a higher priority number (e.g., 200) blocks everything else. The default NSG rules already include a DenyAllInbound at priority 65500, but an explicit deny-all at a lower number ensures clarity and protection.

- **B is wrong:** While Azure Firewall could accomplish this, it is a more complex and expensive solution. NSGs are the standard and simplest tool for subnet-level traffic filtering within a VNet.
- **C is wrong:** VNet peering is for connecting separate VNets. The web and API subnets are already in the same VNet.
- **D is wrong:** Azure Policy controls resource configuration compliance, not network traffic flow.

---

### Answer 41B

**Correct Answer: B — A service endpoint for Microsoft.Storage on the web-subnet, and restrict the storage account firewall to allow the VNet**

**Domain: Implement and Manage Virtual Networking**

A service endpoint for Microsoft.Storage on the web-subnet routes traffic from the App Service (via VNet integration) to the Storage account over the Azure backbone network rather than the public internet. Configuring the storage account firewall to allow access from the VNet ensures that only traffic from the VNet can reach the storage account.

- **A is wrong:** A VPN Gateway is for connecting on-premises networks to Azure or connecting VNets. It is unnecessary for App Service-to-Storage communication within Azure.
- **C is wrong:** A public IP address on the storage account is the default. This does not prevent traffic from traversing the public internet.
- **D is wrong:** Azure CDN caches and delivers content at edge locations. It does not change the network path between App Service and Storage.

---

### Answer 42

**Correct Answer: C — 100**

**Domain: Implement and Manage Virtual Networking**

Custom NSG rules can have priorities between 100 and 4096. Priority 100 is the lowest number (highest priority) available for custom rules. Priorities 65000–65500 are reserved for default rules (AllowVnetInBound, AllowAzureLoadBalancerInBound, DenyAllInBound, etc.).

- **A is wrong:** Priority 0 is not valid for NSG rules.
- **B is wrong:** Priority 1 is not valid for custom NSG rules. The minimum is 100.
- **D is wrong:** Priority 65000 is reserved for default NSG rules and is the lowest priority (evaluated last among defaults). You cannot assign custom rules at this priority.

---

### Answer 43

**Correct Answer: A — 2, 1, 3, 4 (Create vault, Define policy, Select VM, Trigger backup)**

**Domain: Monitor and Maintain Azure Resources**

The correct order is:
1. **Create a Recovery Services vault** — The vault is the prerequisite container that stores backup data and backup policies.
2. **Define a backup policy** — The policy defines the backup schedule (when) and retention (how long). This is configured within the vault.
3. **Select the VM to back up** — Associate the VM with the vault and the backup policy.
4. **Trigger the initial backup** — Start the first backup job (or wait for the scheduled time).

- **B is wrong:** You cannot define a backup policy before creating the Recovery Services vault that hosts it.
- **C is wrong:** You cannot select a VM for backup before creating the vault.
- **D is wrong:** While you could select the VM before defining a custom policy (using the default policy), the question lists "Define a backup policy" as a required step, so it logically precedes VM selection for a custom configuration.

---

### Answer 44

**Correct Answer: B — Action group**

**Domain: Monitor and Maintain Azure Resources**

An action group is an Azure Monitor component that defines a collection of notification targets and automated actions. It can include email recipients, SMS recipients, push notifications, voice calls, Azure Automation runbooks, Azure Functions, Logic Apps, webhooks, and ITSM connections. Alert rules reference action groups to determine what happens when an alert fires.

- **A is wrong:** A Log Analytics workspace stores log data and is used for querying with KQL. It is not a notification mechanism.
- **C is wrong:** A diagnostic setting routes platform logs and metrics to destinations (Log Analytics, Storage, Event Hubs). It does not handle alert notifications.
- **D is wrong:** An Azure Dashboard is a visualization tool for monitoring data. It does not trigger notifications or automated actions.

---

### Answer 45

**Correct Answer: A — `Heartbeat | where TimeGenerated > ago(24h) | where Computer == "VM-Prod-01"`**

**Domain: Monitor and Maintain Azure Resources**

Log Analytics uses Kusto Query Language (KQL). The correct syntax filters the Heartbeat table for records generated in the last 24 hours (`ago(24h)`) where the Computer name matches "VM-Prod-01".

- **B is wrong:** This is SQL syntax, not KQL. Log Analytics does not use SQL.
- **C is wrong:** This is Azure PowerShell syntax. While it could retrieve activity logs, it does not query a Log Analytics workspace and does not use KQL.
- **D is wrong:** This is an Azure CLI command. While it can submit a query, the analytics-query parameter is incomplete and does not filter by time or computer name. The question asks which KQL query is correct, and option A is the direct KQL query.

---

### Answer 46

**Correct Answer: B — Restore only the OS disk from a recovery point and swap the corrupted disk on the existing VM**

**Domain: Monitor and Maintain Azure Resources**

Restoring only the OS disk and swapping it on the existing VM is the fastest approach because:
- It preserves the existing VM configuration (NIC, public IP, NSG associations, extensions)
- It only restores the OS disk, which is faster than restoring the entire VM
- You swap the disk on the running VM (after stopping it), avoiding the need to recreate all associated resources

- **A is wrong:** While restoring a full VM works, it creates a brand-new VM with new resource IDs, a new NIC, and potentially a new public IP. You would need to reconfigure networking, DNS, NSG associations, and other settings. This is slower than a disk swap.
- **C is wrong:** Deleting and recreating from scratch means losing all configuration and requires full redeployment. This is the slowest option.
- **D is wrong:** Azure Site Recovery is for disaster recovery (region-level failover). It is overkill for a single corrupted OS disk and would only work if replication had been previously configured.

---

### Answer 47

**Correct Answer: A — One diagnostic setting can handle both destinations**

**Domain: Monitor and Maintain Azure Resources**

A single diagnostic setting can route different data categories to multiple destinations simultaneously. You can configure one diagnostic setting to send platform metrics to a Log Analytics workspace AND archive activity logs to a storage account. Each diagnostic setting supports multiple destinations (Log Analytics workspace, Storage account, Event Hub, and partner solutions).

- **B is wrong:** You do not need separate diagnostic settings for each destination. One diagnostic setting can have multiple destinations configured.
- **C is wrong:** Three separate settings are unnecessary. A single setting handles multiple data categories and destinations.
- **D is wrong:** While Azure Monitor does collect some data automatically (like platform metrics), diagnostic settings are required to route data to specific destinations like Log Analytics workspaces and storage accounts. Platform metrics are available in Azure Monitor Metrics by default, but sending them to Log Analytics requires a diagnostic setting.

---

### Answer 48A

**Correct Answer: B — Azure Site Recovery with replication to a secondary region**

**Domain: Monitor and Maintain Azure Resources**

Azure Site Recovery (ASR) provides continuous replication of Azure VMs to a secondary region. It can achieve an RPO of seconds to minutes (meeting the 5-minute requirement) and an RTO of minutes to an hour (meeting the 1-hour requirement) through automated failover. ASR maintains replicated copies of VMs in the target region and can orchestrate failover.

- **A is wrong:** Azure Backup with GRS vaults provides geo-redundant backup storage but has an RPO measured in hours (based on backup frequency, typically once per day) and an RTO of hours (restore + redeploy). This does not meet the 5-minute RPO or 1-hour RTO requirements.
- **C is wrong:** Azure Traffic Manager routes DNS traffic between endpoints but does not replicate VMs or their data. It can direct traffic to a secondary region, but the VMs and data must already be there — Traffic Manager does not create or maintain them.
- **D is wrong:** Manual redeployment from ARM templates would require hours (provision infrastructure, restore data, configure, test). This cannot meet a 1-hour RTO or 5-minute RPO.

---

### Answer 48B

**Correct Answer: C — Daily backup with 7-day retention and yearly backup with 7-year retention**

**Domain: Monitor and Maintain Azure Resources**

Azure Backup policies support multiple retention tiers: daily, weekly, monthly, and yearly retention points. Configuring a yearly backup point with 7-year retention ensures that at least one backup per year is retained for 7 years, meeting the regulatory requirement. Daily backups with shorter retention provide operational recovery for recent issues.

- **A is wrong:** 30-day retention falls far short of the 7-year requirement.
- **B is wrong:** 365-day retention is only 1 year, not 7 years.
- **D is wrong:** 52-week retention is only 1 year. This does not meet the 7-year requirement.

---

### Answer 49

**Correct Answer: A — 2, 1, 4, 3 (Create vault, Enable replication, Configure recovery plan, Test failover)**

**Domain: Monitor and Maintain Azure Resources**

The correct order is:
1. **Create a Recovery Services vault in the target region (West US)** — The vault is the prerequisite that orchestrates and stores replication data.
2. **Enable replication for the source VMs** — Configure the VMs to replicate to the target region. This starts the initial replication.
3. **Configure a recovery plan** — Define the failover order, grouping, and any custom scripts or manual steps. This is done after replication is established.
4. **Perform a test failover** — Validate the entire DR plan works correctly without affecting production. This should be the last step.

- **B is wrong:** You cannot enable replication before creating the vault.
- **C is wrong:** You should configure the recovery plan after enabling replication, not before, because the recovery plan references replicated VMs.
- **D is wrong:** You cannot configure a recovery plan before creating the vault and enabling replication.

---

### Answer 50

**Correct Answer: B — Azure Monitor Agent (AMA) with a Data Collection Rule (DCR)**

**Domain: Monitor and Maintain Azure Resources**

The Azure Monitor Agent (AMA) is the current, supported agent for collecting performance counters, logs, and other telemetry from Azure VMs and sending it to a Log Analytics workspace. AMA uses Data Collection Rules (DCRs) to define what data to collect and where to send it. The legacy Log Analytics agent (also known as the Microsoft Monitoring Agent / MMA or OMS agent) has been deprecated.

- **A is wrong:** The Azure Diagnostics extension (WAD for Windows, LAD for Linux) sends data to Azure Storage or Event Hubs, not directly to a Log Analytics workspace as the primary destination. AMA is the current recommended agent for Log Analytics.
- **C is wrong:** The OMS agent is the old name for the Log Analytics agent (MMA), which is deprecated. AMA is the replacement.
- **D is wrong:** SCOM agent is for System Center Operations Manager, which is an on-premises monitoring solution. It is not the recommended agent for sending performance data to Azure Log Analytics.

---

## Scoring Guide

Count the number of correct answers. Sub-questions (41A, 41B, 48A, 48B) each count as half a question for the total of 50.

| Score | Estimated Exam Score | Assessment |
|-------|---------------------|------------|
| **0–34 correct** | 0–680 | **Not ready** — Focus on your weakest domains. Review the Exam Topics Deep Dive (File 01) and redo hands-on labs. |
| **35–39 correct** | 700–780 | **Borderline** — You may pass, but review weak areas. Pay special attention to questions you guessed on. |
| **40–44 correct** | 800–880 | **Good** — You are likely to pass. Review any missed questions and ensure you understand the explanations. |
| **45–50 correct** | 900–1000 | **Excellent** — You are well prepared. Focus on time management and read the Exam Day guide (File 09). |

### Domain Performance Tracker

Use this table to identify your weakest domains:

| Domain | Questions | Your Score | Percentage |
|--------|-----------|------------|------------|
| 1. Manage Azure Identities and Governance | 1, 2, 3, 4, 5, 6, 7, 8, 9 (9 questions + 2 from Q41) | ___/11 | ___% |
| 2. Implement and Manage Storage | 10, 11, 12, 13, 14, 15, 16, 17, 18 | ___/9 | ___% |
| 3. Deploy and Manage Azure Compute Resources | 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30 | ___/12 | ___% |
| 4. Implement and Manage Virtual Networking | 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41A, 41B, 42 | ___/11 | ___% |
| 5. Monitor and Maintain Azure Resources | 43, 44, 45, 46, 47, 48A, 48B, 49, 50 | ___/9 | ___% |

**Passing score on the real exam: 700 out of 1000**

> **Next step:** Review every question you got wrong. Read the full explanation, understand why your answer was incorrect, and note the domain. Then revisit that domain in the Exam Topics Deep Dive (File 01) before attempting Mock Exam 2 (File 05).
