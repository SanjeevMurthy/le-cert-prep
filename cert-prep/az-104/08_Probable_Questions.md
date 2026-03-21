# AZ-104: Probable Real Exam Questions

> **Disclaimer:** These questions are compiled from candidate experience reports, community discussions, practice exam sites, and online forums. They represent questions that candidates have reported encountering or that closely resemble real exam content. There is no guarantee these exact questions will appear on your exam. Use them to identify topic patterns and areas of emphasis.

---

## Question Sourcing Summary

| Source Type | Count | Examples |
|------------|-------|---------|
| Candidate blog posts | 3 | Medium articles, tech blogs |
| Practice exam sites | 4 | ExamCert, OpenExamPrep, ExamTopics references |
| GitHub repos | 3 | Ditectrev, Iamrushabhshahh, timothywarner |
| Community forums | 2 | Microsoft Q&A, Reddit references |
| Exam prep sites | 3 | Whizlabs, CertEmpire, SkillCertPro |

**Total sources consulted:** 15+
**Pages fetched and analyzed:** 8
**Questions extracted/compiled:** 40+

---

## Domain 1: Manage Azure Identities and Governance (20–25%)

### Q1 — Microsoft Entra B2B Collaboration
**Source:** ExamCert (2026 practice test)
**Confidence:** Paraphrased from practice exam aligned with real exam reports

You need to ensure that users from a partner organization can access resources in your Azure subscription without creating accounts in your Microsoft Entra tenant. What should you configure?

- A. Create guest accounts for each user manually
- B. Configure Microsoft Entra B2B collaboration
- C. Set up Azure AD Domain Services
- D. Create a VPN connection to the partner's network

**Correct Answer:** B

**Explanation:** Microsoft Entra B2B collaboration allows you to invite external users as guests who authenticate with their own organization's credentials. You don't need to create and manage accounts for them in your tenant. Option A works but doesn't scale and requires manual management. Option C provides domain services for legacy apps, not cross-org collaboration. Option D provides network connectivity, not identity access.

---

### Q2 — Service Principal vs User Account
**Source:** OpenExamPrep (2026 free practice test)
**Confidence:** Verbatim from practice exam site

An administrator needs to create a new identity in Microsoft Entra ID that can be used for automated scripts and applications. What type of identity should be created?

- A. Member user
- B. Guest user
- C. Service principal
- D. External user

**Correct Answer:** C

**Explanation:** Service principals represent application identities that can authenticate and access Azure resources programmatically. They support certificate and secret-based authentication with granular RBAC permissions. Member users and guest users are human identities. Service principals provide better security through credential separation and fine-grained permissions suitable for automation.

---

### Q3 — Self-Service Password Reset (SSPR)
**Source:** OpenExamPrep (2026 free practice test)
**Confidence:** Paraphrased from practice exam

Where can an administrator configure self-service password reset (SSPR) settings in Microsoft Entra ID?

- A. Microsoft Entra admin center > Password reset
- B. Azure portal > Active Directory > Security
- C. Microsoft 365 admin center > Users
- D. Azure Security Center > Identity

**Correct Answer:** A

**Explanation:** SSPR configuration is managed through the Microsoft Entra admin center under the dedicated "Password reset" blade. This is where you enable SSPR, choose which users it applies to (None, Selected, All), configure authentication methods (email, phone, security questions), and set up notifications. The other locations don't provide SSPR configuration capabilities.

---

### Q4 — Dynamic Group Membership
**Source:** OpenExamPrep (2026 free practice test)
**Confidence:** Paraphrased from practice exam

A company needs to create a group where membership is automatically updated based on user attributes like department or job title. What type of group should be created?

- A. Assigned security group
- B. Dynamic membership group
- C. Microsoft 365 group with assigned membership
- D. Mail-enabled security group

**Correct Answer:** B

**Explanation:** Dynamic groups use membership rules based on user/device attributes to automatically add and remove members. When a user's department attribute changes, their group memberships update automatically. This requires Microsoft Entra ID P1 or P2 licensing. Assigned groups require manual member management. Microsoft 365 groups and mail-enabled security groups describe the group type, not the membership mechanism.

---

### Q5 — RBAC Role Assignment for VM Management
**Source:** ExamCert (2026 practice test)
**Confidence:** Paraphrased from practice exam

You need to assign a user the ability to manage virtual machines but not other resources in a resource group. Which RBAC role should you assign?

- A. Contributor
- B. Virtual Machine Contributor
- C. Owner
- D. Reader

**Correct Answer:** B

**Explanation:** Virtual Machine Contributor provides permissions to manage VMs without granting access to other resource types or the virtual network/storage account they're connected to. Contributor would grant management access to ALL resources in the scope. Owner adds role assignment capability on top of Contributor. Reader only provides read access. The principle of least privilege dictates using the most specific role possible.

---

### Q6 — Azure Policy for Location Restriction
**Source:** ExamCert (2026 practice test), multiple candidate reports
**Confidence:** High — frequently reported topic

Your organization requires that all Azure resources must be deployed to specific regions only. How should you enforce this?

- A. Configure RBAC role assignments to limit user access
- B. Apply an Azure Policy with the "Allowed locations" built-in definition
- C. Set up Azure Blueprints only
- D. Create a management group hierarchy

**Correct Answer:** B

**Explanation:** The "Allowed locations" built-in policy definition is specifically designed to restrict which Azure regions resources can be deployed to. When applied, it denies resource creation in non-allowed regions. RBAC controls WHO can do things, not WHERE. Blueprints can include policies but are not the direct enforcement mechanism. Management groups provide organizational hierarchy but don't enforce location rules by themselves.

---

### Q7 — Management Group and Policy Inheritance
**Source:** Candidate reports and community discussions
**Confidence:** Inferred from multiple source patterns

You have a management group hierarchy: Root > IT Department > Development subscription. You assign a policy at the IT Department management group that denies creation of public IP addresses. A user with Owner role on the Development subscription tries to create a public IP. What happens?

- A. The public IP is created because the user has Owner role
- B. The public IP creation is denied by the inherited policy
- C. The user is prompted to request an exemption
- D. The policy only applies to the IT Department management group, not child subscriptions

**Correct Answer:** B

**Explanation:** Azure Policy assignments are inherited down the management group hierarchy. Policies assigned at a management group apply to all child management groups, subscriptions, and resource groups. RBAC roles (including Owner) do NOT override Azure Policy — policy enforcement is separate from access control. The Owner role grants full access permissions, but if a policy denies the action, it is still blocked.

---

## Domain 2: Implement and Manage Storage (15–20%)

### Q8 — Storage Account Encryption with Customer-Managed Keys
**Source:** ExamCert (2026 practice test)
**Confidence:** Paraphrased from practice exam

You have an Azure Storage account and need to ensure that data is encrypted with keys that your organization manages. What should you configure?

- A. Azure Information Protection
- B. Storage Service Encryption with Microsoft-managed keys
- C. Customer-managed keys in Azure Key Vault
- D. Azure Disk Encryption

**Correct Answer:** C

**Explanation:** Customer-managed keys (CMK) stored in Azure Key Vault allow your organization to control the encryption keys for storage account data. Storage Service Encryption with Microsoft-managed keys is the default — Microsoft manages the keys, not you. Azure Information Protection is for document classification. Azure Disk Encryption is for VM disks, not storage accounts.

---

### Q9 — Storage Redundancy and Archive Tier
**Source:** ExamTopics discussion threads (Topic 3), community reports
**Confidence:** Inferred from pattern — storage redundancy + lifecycle is heavily tested

You need to configure a lifecycle management policy that moves blobs to the archive tier after 90 days. Your storage account uses ZRS redundancy. Will this work?

- A. Yes, ZRS supports archive tier in lifecycle management
- B. No, only LRS, GRS, and RA-GRS support moving blobs to the archive tier
- C. Yes, but only for block blobs
- D. No, lifecycle management doesn't support archive tier transitions

**Correct Answer:** B

**Explanation:** The archive tier in lifecycle management is only supported for storage accounts configured with LRS, GRS, or RA-GRS redundancy. ZRS, GZRS, and RA-GZRS do NOT support moving blobs to the archive tier via lifecycle management. This is a commonly tested gotcha. If you need archive tier with zone redundancy, you would need to use a separate LRS/GRS account for archival storage.

---

### Q10 — SAS Token for Blob Access
**Source:** ExamTopics discussion (Topic 3, Q5), candidate reports
**Confidence:** High — SAS tokens are consistently reported as heavily tested

You need to provide temporary read access to a specific blob in Azure Storage for an external application. The access should expire after 24 hours. What is the MOST secure approach?

- A. Generate an account SAS token with read permission
- B. Share the storage account access key
- C. Generate a user delegation SAS token scoped to the specific blob
- D. Create a stored access policy and generate a service SAS token

**Correct Answer:** C

**Explanation:** User delegation SAS tokens are the most secure because they are signed with Microsoft Entra credentials (not storage account keys) and can be scoped to a specific blob. Account SAS tokens work but are signed with the account key and provide broader access. Sharing the account key gives full access to the entire storage account — extremely insecure. Stored access policies with service SAS are good but still use account keys for signing.

---

### Q11 — AzCopy Authentication
**Source:** Community reports, GitHub study repos
**Confidence:** Paraphrased from multiple candidate experience reports

You need to copy a large amount of data from an on-premises file server to Azure Blob Storage. You want to use AzCopy and authenticate using Microsoft Entra credentials. Which command flag should you use?

- A. `azcopy login`
- B. `azcopy copy --auth-mode=key`
- C. `azcopy copy --sas-token`
- D. `azcopy sync --credential=managed-identity`

**Correct Answer:** A

**Explanation:** `azcopy login` authenticates AzCopy using Microsoft Entra ID (interactive browser login or service principal). Once logged in, subsequent `azcopy copy` commands use the Entra credentials automatically. The `--auth-mode=key` flag would use storage account keys. SAS tokens are passed as part of the URL, not as a flag. AzCopy doesn't have a `--credential=managed-identity` flag (though it does support managed identity via `azcopy login --identity`).

---

### Q12 — Soft Delete for Blob Containers
**Source:** Microsoft study guide (April 2025 update — this was a NEW addition)
**Confidence:** High — newly added to exam objectives

Your team accidentally deleted a blob container. You need to recover it. What must have been configured BEFORE the deletion?

- A. Blob versioning
- B. Container soft delete
- C. Blob soft delete
- D. Azure Backup for Blob Storage

**Correct Answer:** B

**Explanation:** Container soft delete (added to the AZ-104 objectives in April 2025) allows you to recover deleted containers within a specified retention period. Blob soft delete protects individual blobs, not containers. Blob versioning maintains previous versions of blobs but doesn't protect against container deletion. Azure Backup for Blob Storage provides point-in-time restore but is a separate service. The exam specifically added "Configure soft delete for blobs and containers" as a new objective.

---

### Q13 — Storage Access Tiers Cost Model
**Source:** Multiple candidate reports, community discussions
**Confidence:** High — consistently reported as tested

You have data that is written once and accessed approximately twice per year. Which storage tier minimizes total cost?

- A. Hot
- B. Cool
- C. Cold
- D. Archive

**Correct Answer:** D

**Explanation:** For data accessed very infrequently (less than once per quarter), Archive tier has the lowest total cost because storage costs are minimal. The tradeoff is that access costs are highest and data must be rehydrated before reading (which can take hours). Hot tier has lowest access cost but highest storage cost. Cool tier is for data accessed monthly. Cold tier is for data accessed quarterly. With only 2 accesses per year, the archive rehydration cost is far less than the storage cost savings.

---

## Domain 3: Deploy and Manage Azure Compute Resources (20–25%)

### Q14 — Availability Zones vs Availability Sets
**Source:** Multiple candidate reports, community discussions
**Confidence:** High — one of the most frequently reported topics

You need to deploy virtual machines that are protected against a complete datacenter failure in an Azure region. What should you use?

- A. Availability set with 3 fault domains
- B. Availability zones
- C. Virtual Machine Scale Set with single placement group
- D. Proximity placement group

**Correct Answer:** B

**Explanation:** Availability zones are physically separate datacenters within an Azure region. Deploying VMs across zones protects against entire datacenter failures. Availability sets protect against hardware rack failures WITHIN a single datacenter using fault and update domains, but don't protect against datacenter-level failures. VMSS can use zones but the question asks about the deployment strategy, not VMSS specifically. Proximity placement groups optimize latency, not availability.

---

### Q15 — VM Move Between Resource Groups
**Source:** Candidate blog posts, ExamTopics discussions
**Confidence:** Paraphrased from candidate reports

You need to move a virtual machine from ResourceGroup1 to ResourceGroup2 within the same subscription. Which of the following statements is TRUE? (Select TWO)

- A. The VM must be deallocated before moving
- B. The VM can be moved while running
- C. All dependent resources (NIC, disk, NSG) must be moved together
- D. The VM's resource ID will change after the move
- E. The VM's public IP address will change after the move

**Correct Answers:** B, D

**Explanation:** VMs can be moved between resource groups while running — deallocation is not required. The resource ID changes because it includes the resource group name in the path (e.g., `/subscriptions/{sub}/resourceGroups/{rg}/providers/...`). Dependent resources can be moved together but don't HAVE to be — you can move them separately. The public IP address does not change during a resource group move (it would change if moving to a different region).

---

### Q16 — ARM Template Structure
**Source:** Community reports, GitHub study repos
**Confidence:** High — ARM/Bicep questions consistently reported

You are reviewing an ARM template and need to reference a value that was provided at deployment time. Which section of the ARM template should you look in?

- A. variables
- B. parameters
- C. resources
- D. outputs

**Correct Answer:** B

**Explanation:** Parameters are values provided at deployment time by the user. Variables are values computed within the template (often derived from parameters). Resources define the Azure resources to create. Outputs return values after deployment. The exam frequently tests whether candidates understand the distinction between parameters (user input) and variables (template-computed values).

---

### Q17 — App Service Deployment Slots
**Source:** Multiple candidate reports, heavily tested topic
**Confidence:** High — deployment slots is a frequently tested topic

You have an App Service with a production slot and a staging slot. You perform a slot swap. Which of the following settings will move to production? (Select TWO)

- A. Connection strings marked as "slot setting"
- B. Application code and content
- C. Custom domain names
- D. Scale settings (instance count)
- E. General settings (framework version, web sockets)

**Correct Answers:** B, E

**Explanation:** During a slot swap, the application content, general settings, and most configuration moves with the code. However, settings marked as "slot setting" (sticky) remain with the slot — they do NOT swap. Custom domain names and TLS/SSL bindings are also slot-specific and don't swap. Scale settings (the number of instances) stay with the slot. The exam specifically tests which settings are "swapped" vs "slot-specific."

**Key concept — settings that DON'T swap (stay with the slot):**
- Connection strings/app settings marked as "slot setting"
- Custom domain names
- TLS/SSL certificates and bindings
- Scale settings
- Diagnostic settings
- Publishing endpoints

---

### Q18 — VMSS Autoscale Configuration
**Source:** Community discussions, practice exam patterns
**Confidence:** Paraphrased from multiple sources

You have a Virtual Machine Scale Set (VMSS) that needs to automatically add instances when average CPU exceeds 75% for 10 minutes. What should you configure?

- A. A metric alert in Azure Monitor
- B. An autoscale setting with a scale-out rule based on CPU percentage
- C. Azure Automation runbook triggered by a webhook
- D. A custom script extension on each VM instance

**Correct Answer:** B

**Explanation:** VMSS autoscale settings allow you to define rules based on metrics like CPU percentage. You configure a scale-out rule with the metric (CPU), threshold (75%), time grain, and cool-down period. Metric alerts notify but don't take scaling actions. Automation runbooks can scale but are not the native/recommended approach. Custom script extensions run scripts inside VMs but don't control instance count.

---

### Q19 — Container Instances vs Container Apps
**Source:** Community discussions, study notes patterns
**Confidence:** Inferred from pattern — container comparison is a newer emphasis

You need to run a containerized web API that scales automatically based on HTTP traffic, supports multiple revisions, and integrates with Dapr. Which Azure service should you use?

- A. Azure Container Instances (ACI)
- B. Azure Container Apps
- C. Azure Kubernetes Service (AKS)
- D. Azure App Service (Linux container)

**Correct Answer:** B

**Explanation:** Azure Container Apps is designed for microservices and web APIs with built-in autoscaling (including scale-to-zero), revision management, and Dapr integration. ACI is for simple, short-lived container workloads without built-in autoscaling or revision management. AKS provides full Kubernetes orchestration but is more complex than needed. App Service can run containers but doesn't natively support Dapr or the same level of revision management.

---

## Domain 4: Implement and Manage Virtual Networking (15–20%)

### Q20 — NSG Rule for HTTPS Traffic
**Source:** ExamCert (2026 practice test)
**Confidence:** Paraphrased from practice exam

You need to configure a Network Security Group (NSG) rule to allow HTTPS traffic from the internet to a subnet. Which port and source should you specify?

- A. Port 80, Source: Internet
- B. Port 443, Source: Internet
- C. Port 443, Source: VirtualNetwork
- D. Port 8443, Source: Any

**Correct Answer:** B

**Explanation:** HTTPS uses port 443 (not 80, which is HTTP). The source should be "Internet" service tag to allow traffic from the public internet. VirtualNetwork source tag would only allow traffic from within the virtual network. Port 8443 is a non-standard alternative HTTPS port, not the default. The exam tests knowledge of standard port numbers and NSG service tags.

---

### Q21 — VNet Peering Non-Transitivity
**Source:** Multiple candidate reports — one of the most frequently cited topics
**Confidence:** High — VNet peering questions are consistently reported

You have three virtual networks: VNet1 is peered with VNet2, and VNet2 is peered with VNet3. A VM in VNet1 tries to communicate with a VM in VNet3. What happens?

- A. Communication succeeds because VNet2 acts as a transit network
- B. Communication fails because VNet peering is non-transitive
- C. Communication succeeds if "Allow forwarded traffic" is enabled on all peerings
- D. Communication succeeds only if all three VNets are in the same region

**Correct Answer:** B

**Explanation:** VNet peering is non-transitive by default. Even though VNet1 can reach VNet2, and VNet2 can reach VNet3, VNet1 CANNOT reach VNet3 through VNet2 unless you deploy a hub-spoke topology with an NVA (Network Virtual Appliance) or Azure Firewall in VNet2 and configure UDRs. Simply enabling "Allow forwarded traffic" is not sufficient — you also need the NVA/Firewall and UDRs. This is one of the most frequently tested networking concepts.

---

### Q22 — Subnets Communication Within a VNet
**Source:** ExamCert (2026 practice test)
**Confidence:** Paraphrased from practice exam

You have a virtual network with two subnets (SubnetA and SubnetB). VMs in SubnetA cannot communicate with VMs in SubnetB. What is the most likely cause?

- A. Subnets in the same VNet cannot communicate by default
- B. An NSG rule is blocking traffic between the subnets
- C. You need to create VNet peering between subnets
- D. A route table is required for inter-subnet communication

**Correct Answer:** B

**Explanation:** By default, all subnets within the same VNet CAN communicate with each other — Azure provides system routes for this. If communication is failing, the most likely cause is an NSG rule blocking the traffic. VNet peering is between different VNets, not subnets within the same VNet. No custom route table is needed for basic inter-subnet communication within a VNet. Option A is a common misconception.

---

### Q23 — Service Endpoints vs Private Endpoints
**Source:** Community discussions, candidate reports
**Confidence:** High — frequently reported comparison question

You need to access Azure SQL Database from a VM in your virtual network. You want the traffic to stay on the Microsoft backbone network AND the SQL Database to have a private IP address in your VNet. What should you configure?

- A. Service endpoint for Microsoft.Sql on the VM's subnet
- B. Private endpoint for the Azure SQL Database
- C. VNet peering with the Azure SQL service
- D. Azure ExpressRoute connection

**Correct Answer:** B

**Explanation:** Private endpoints assign a private IP address from your VNet to the PaaS service (Azure SQL Database), making it accessible via private IP. Service endpoints also route traffic over the Microsoft backbone but the PaaS service retains its public IP — it just gets a firewall rule allowing your subnet. You cannot peer with a PaaS service. ExpressRoute connects on-premises to Azure, not VNet to PaaS. The exam specifically tests this distinction: service endpoints = optimal routing with public IP; private endpoints = private IP in your VNet.

---

### Q24 — Azure Bastion
**Source:** Candidate reports, community discussions
**Confidence:** High — Azure Bastion is consistently reported as tested

You need to connect to a virtual machine that has no public IP address using RDP from the Azure portal. What should you deploy?

- A. Azure VPN Gateway
- B. Azure Bastion
- C. Azure Application Gateway
- D. Network Security Group rule allowing RDP from Internet

**Correct Answer:** B

**Explanation:** Azure Bastion provides secure RDP/SSH connectivity to VMs directly from the Azure portal over TLS (port 443), without needing a public IP on the VM. VPN Gateway provides site-to-site or point-to-site VPN connectivity, not portal-based RDP. Application Gateway is a web traffic load balancer. Adding an NSG rule for RDP from Internet would require a public IP on the VM and is a security risk.

---

### Q25 — Load Balancer Basic vs Standard
**Source:** ExamTopics discussions, candidate reports
**Confidence:** High — Load Balancer SKU differences are frequently tested

You deploy an Azure Standard Load Balancer with backend VMs. Users report they cannot connect to the application. The VMs are running and the application is healthy. What is the most likely cause?

- A. The health probe is misconfigured
- B. No NSG rule allows inbound traffic to the backend VMs
- C. The VMs are not in an availability set
- D. The load balancer needs a public IP address

**Correct Answer:** B

**Explanation:** Standard Load Balancer is closed to inbound traffic by default — an NSG is REQUIRED to explicitly allow traffic. This is different from Basic Load Balancer, which allows traffic without NSG rules. This is a very commonly tested gotcha. The health probe could be an issue, but the question says the application is healthy. VMs don't need to be in an availability set (Standard LB supports standalone VMs). The question implies connectivity from users, suggesting a public IP is already configured.

---

### Q26 — VNet Peering Across Subscriptions
**Source:** Community discussions, advanced networking scenarios
**Confidence:** Inferred from pattern — cross-subscription peering appears in harder questions

You need to create VNet peering between VNet1 in Subscription A and VNet2 in Subscription B. What is required?

- A. Both VNets must be in the same Azure region
- B. The user must have Network Contributor role on both VNets
- C. A VPN Gateway must be deployed in one of the VNets
- D. Both subscriptions must be in the same Microsoft Entra tenant

**Correct Answer:** B

**Explanation:** Cross-subscription VNet peering requires the user (or service principal) to have appropriate permissions (Network Contributor or equivalent) on both VNets. VNets can be in different regions (global peering). No VPN Gateway is needed for peering. Subscriptions can be in different Entra tenants (though the user needs to be granted access in both). The address spaces must not overlap.

---

### Q27 — User-Defined Routes (UDR) with NVA
**Source:** Candidate reports on networking scenarios
**Confidence:** Paraphrased from community discussions

You want all traffic from SubnetA to the internet to be inspected by a Network Virtual Appliance (NVA) in SubnetB. What should you configure?

- A. Create a UDR on SubnetA with next hop type "Virtual appliance" pointing to the NVA's private IP
- B. Create an NSG rule on SubnetA to redirect traffic to the NVA
- C. Enable IP forwarding on SubnetA's NIC
- D. Create a VNet peering between SubnetA and SubnetB

**Correct Answer:** A

**Explanation:** User-defined routes (UDRs) override Azure's default system routes. To force traffic through an NVA, create a route table associated with SubnetA with a route for 0.0.0.0/0 (internet) with next hop type "Virtual appliance" and the NVA's private IP as the next hop address. You also need to enable IP forwarding on the NVA's NIC (not SubnetA's NIC). NSGs filter traffic but don't redirect it. VNet peering is between VNets, not subnets.

---

## Domain 5: Monitor and Maintain Azure Resources (10–15%)

### Q28 — Azure Monitor Alert Configuration
**Source:** ExamCert (2026 practice test)
**Confidence:** Paraphrased from practice exam

You configure Azure Monitor alerts for a web app. You want to be notified when CPU usage exceeds 90% for 5 minutes. What type of alert rule should you create?

- A. Activity log alert
- B. Metric alert with static threshold
- C. Service health alert
- D. Log search alert

**Correct Answer:** B

**Explanation:** Metric alerts with static thresholds fire when a metric (like CPU percentage) crosses a defined threshold for a specified period. Activity log alerts fire on control plane operations (create/delete/update resources), not performance metrics. Service health alerts notify about Azure service incidents. Log search alerts query Log Analytics data, which is more complex than needed for simple metric monitoring.

---

### Q29 — Recovery Services Vault vs Backup Vault
**Source:** Community discussions, study guide patterns
**Confidence:** Inferred from pattern — vault type selection is tested

You need to back up Azure virtual machines and Azure file shares. Which vault type should you use?

- A. Azure Backup vault for both
- B. Recovery Services vault for both
- C. Recovery Services vault for VMs, Backup vault for file shares
- D. Backup vault for VMs, Recovery Services vault for file shares

**Correct Answer:** B

**Explanation:** Recovery Services vault supports backup of Azure VMs, Azure file shares, SQL Server in VMs, and SAP HANA. Azure Backup vault is used for newer workloads like Azure Database for PostgreSQL, Azure Blobs, and Azure Disks. For VMs and file shares specifically, Recovery Services vault is the correct choice. This distinction is important because the exam tests which vault type supports which workloads.

---

### Q30 — Azure Site Recovery Failover
**Source:** Candidate reports, community discussions
**Confidence:** Paraphrased from multiple sources

You have Azure Site Recovery configured to replicate VMs from East US (primary) to West US (secondary). A disaster occurs in East US. What should you do to bring the application online in West US?

- A. Create new VMs in West US from the latest backup
- B. Initiate a failover in Azure Site Recovery
- C. Reconfigure DNS to point to West US
- D. Move the VMs from East US to West US

**Correct Answer:** B

**Explanation:** Azure Site Recovery provides automated failover. When you initiate a failover, Site Recovery creates VMs in the secondary region from the replicated data and brings the application online. This is different from backup/restore — Site Recovery provides near-real-time replication with low RPO. You don't need to manually create VMs. DNS changes may be needed but are not the primary action. You can't move VMs from a failed region.

---

### Q31 — Log Analytics Workspace
**Source:** ExamTopics discussions, candidate reports
**Confidence:** High — Log Analytics queries are reported as tested

You need to query Azure Monitor logs to find all failed login attempts in the last 24 hours. Where do you run this query?

- A. Azure Monitor Metrics Explorer
- B. Log Analytics workspace
- C. Azure Activity Log
- D. Azure Advisor

**Correct Answer:** B

**Explanation:** Log Analytics workspace is where you query log data using KQL (Kusto Query Language). Azure Monitor Metrics Explorer is for metric data (numeric time-series), not log queries. Activity Log records control plane operations, not sign-in activity. Azure Advisor provides recommendations, not log queries. Sign-in logs are stored in Log Analytics when diagnostic settings are configured to send them there.

---

### Q32 — Azure Network Watcher
**Source:** Community discussions, study guide patterns
**Confidence:** Paraphrased from community sources

A VM in your virtual network cannot reach an external endpoint. You need to diagnose the issue. Which Azure Network Watcher tool should you use FIRST?

- A. IP flow verify
- B. Connection troubleshoot
- C. NSG diagnostics
- D. Packet capture

**Correct Answer:** A

**Explanation:** IP flow verify checks whether a packet is allowed or denied to/from a VM based on NSG rules. It's the quickest first diagnostic step — it tells you immediately if an NSG is blocking the traffic. Connection troubleshoot performs a more comprehensive end-to-end connectivity check. NSG diagnostics provides detailed NSG rule evaluation. Packet capture is for deep analysis of actual network traffic. Start with IP flow verify to quickly identify if the issue is NSG-related.

---

### Q33 — Backup Policy Configuration
**Source:** Community discussions, exam prep patterns
**Confidence:** Inferred from pattern

You need to configure Azure Backup for virtual machines with the following requirements: daily backups at 2:00 AM, retain daily backups for 30 days, retain weekly backups for 12 weeks. What should you configure?

- A. Two separate backup policies
- B. A single backup policy with daily and weekly retention rules
- C. Azure Automation to trigger backups on a schedule
- D. A Recovery Services vault with default settings

**Correct Answer:** B

**Explanation:** Azure Backup policies support multiple retention tiers within a single policy — daily, weekly, monthly, and yearly. You configure one policy with a 2:00 AM daily schedule, 30-day daily retention, and 12-week weekly retention. You don't need separate policies. Azure Automation is unnecessary when native backup scheduling exists. Default vault settings may not match the specific retention requirements.

---

## Domain Cross-Cutting: Scenario-Based Questions

### Q34 — Complete Scenario: Web Application Deployment
**Source:** Compiled from multiple candidate experience reports
**Confidence:** Inferred from pattern — scenario-based questions are heavily reported

**Scenario:** Contoso Ltd. is deploying a web application in Azure. The application must:
- Be accessible from the internet via HTTPS
- Scale automatically based on demand
- Use a staging environment for testing before production deployment
- Store application data in Blob Storage with customer-managed encryption keys

**Q34a:** Which compute service should you use?
- A. Azure Virtual Machines with a load balancer
- B. Azure App Service
- C. Azure Container Instances
- D. Azure Functions

**Correct Answer:** B — App Service provides built-in autoscaling, deployment slots for staging, and HTTPS support.

**Q34b:** How should you configure the staging environment?
- A. Create a separate App Service in a different resource group
- B. Configure a deployment slot in the same App Service
- C. Deploy a second App Service plan
- D. Use Azure DevOps for staging only

**Correct Answer:** B — Deployment slots allow testing in staging and swapping to production with zero downtime.

**Q34c:** How should you secure the Blob Storage data?
- A. Enable Storage Service Encryption (default)
- B. Configure customer-managed keys in Azure Key Vault
- C. Use Azure Information Protection
- D. Enable HTTPS-only transfer

**Correct Answer:** B — Customer-managed keys in Key Vault meet the requirement for customer-managed encryption.

---

### Q35 — Complete Scenario: Hybrid Networking
**Source:** Compiled from candidate reports on networking scenarios
**Confidence:** Inferred from pattern

**Scenario:** Fabrikam Inc. has an on-premises datacenter and an Azure environment. They need to:
- Connect on-premises to Azure securely
- Allow Azure VMs to access an Azure SQL Database using private IPs
- Monitor network connectivity between on-premises and Azure

**Q35a:** What should you deploy for the on-premises to Azure connection?
- A. Azure VPN Gateway with site-to-site VPN
- B. VNet peering
- C. Azure Bastion
- D. Service endpoint

**Correct Answer:** A — Site-to-site VPN provides encrypted connectivity between on-premises and Azure.

**Q35b:** How should you configure access to Azure SQL Database?
- A. Service endpoint for Microsoft.Sql
- B. Private endpoint for the SQL Database
- C. Azure SQL firewall rule for the VNet
- D. Public endpoint with IP whitelist

**Correct Answer:** B — Private endpoint provides a private IP address in the VNet for the SQL Database.

**Q35c:** What should you use to monitor the connectivity?
- A. Azure Monitor Metrics
- B. Network Watcher Connection Monitor
- C. Azure Security Center
- D. Activity Log

**Correct Answer:** B — Connection Monitor continuously monitors connectivity between sources and destinations.

---

### Q36 — VM Auto-Shutdown for Cost Reduction
**Source:** ExamCert (2026 practice test)
**Confidence:** Paraphrased from practice exam

A virtual machine in Azure is running but you need to reduce costs during off-hours. Which feature should you implement?

- A. Azure Reserved Instances
- B. Auto-shutdown schedule
- C. Spot VM pricing
- D. Azure Hybrid Benefit

**Correct Answer:** B

**Explanation:** Auto-shutdown schedules automatically stop (deallocate) VMs at specified times, eliminating compute charges during off-hours. Reserved Instances provide discount pricing but require upfront commitment and don't stop VMs. Spot VMs can be evicted by Azure and are for fault-tolerant workloads. Azure Hybrid Benefit reduces licensing costs but doesn't address off-hours usage.

---

### Q37 — Azure DNS Record Type
**Source:** ExamCert (2026 practice test)
**Confidence:** Paraphrased from practice exam

You need to create a DNS record so that users can access your web app at `www.contoso.com`. The web app has a hostname of `contoso.azurewebsites.net`. Which DNS record type should you create?

- A. A record pointing to the web app's IP address
- B. CNAME record pointing to contoso.azurewebsites.net
- C. MX record pointing to contoso.azurewebsites.net
- D. TXT record with the web app URL

**Correct Answer:** B

**Explanation:** A CNAME record maps an alias (`www.contoso.com`) to another domain name (`contoso.azurewebsites.net`). An A record maps to an IP address directly — while this works, it's less flexible since the IP can change. MX records are for mail routing. TXT records are for verification or SPF, not hostname mapping. CNAME is the recommended approach for mapping custom domains to App Service hostnames.

---

### Q38 — Azure Monitor Insights
**Source:** Community discussions, study guide emphasis
**Confidence:** Inferred from exam objective emphasis

You need to monitor the performance of VMs including CPU, memory, disk, and network metrics with dependency mapping. Which feature should you enable?

- A. Azure Monitor Metrics
- B. Azure Monitor VM Insights
- C. Azure Advisor
- D. Log Analytics diagnostic settings

**Correct Answer:** B

**Explanation:** VM Insights provides comprehensive VM monitoring including performance metrics (CPU, memory, disk, network) and a dependency map showing connections between VMs and external services. Basic Azure Monitor Metrics shows CPU and disk but not memory (requires the agent) and doesn't show dependencies. Azure Advisor provides recommendations, not monitoring. Diagnostic settings send logs to Log Analytics but don't provide the insights dashboard.

---

### Q39 — Resource Lock Behavior
**Source:** Multiple candidate reports — locks are a frequently tested gotcha
**Confidence:** High — consistently reported

You have a ReadOnly lock on a storage account. Which of the following operations will succeed? (Select TWO)

- A. Reading data from a blob container
- B. Uploading a new blob to a container
- C. Listing the storage account's access keys
- D. Deleting the storage account
- E. Viewing the storage account properties in the portal

**Correct Answers:** A, E

**Explanation:** A ReadOnly lock prevents ALL modifications to the resource and its properties. Reading blob data (A) and viewing properties (E) are read operations that succeed. Uploading a blob (B) is a data plane write operation. Listing access keys (C) is classified as a POST action (not a GET) and is blocked by ReadOnly locks — this is a well-known gotcha. Deleting (D) is obviously blocked. The key insight: ReadOnly locks can block more operations than expected, including listing access keys.

---

### Q40 — Azure Policy Remediation
**Source:** Community discussions, advanced governance scenarios
**Confidence:** Paraphrased from community sources

You assign an Azure Policy that requires all storage accounts to use HTTPS-only transfer. Existing storage accounts that don't comply are flagged as non-compliant. How do you bring them into compliance?

- A. The policy automatically remediates existing resources
- B. Create a remediation task for the policy assignment
- C. Delete and recreate the non-compliant storage accounts
- D. Manually update each storage account and wait for the next compliance scan

**Correct Answer:** B

**Explanation:** Azure Policy's "Deny" effect prevents new non-compliant resources but doesn't fix existing ones. For policies with "DeployIfNotExists" or "Modify" effects, you can create a remediation task that automatically fixes existing non-compliant resources. Simply assigning the policy doesn't auto-remediate. Deleting resources is unnecessarily destructive. While manual updates work (D), the exam expects you to know about the remediation task feature, which is the Azure-native approach.

---

## Patterns and Heat Map

### Most Frequently Reported Topics (by domain)

| Domain | Hot Topics | Frequency |
|--------|-----------|-----------|
| **Identity & Governance** | RBAC scope hierarchy, Entra roles vs Azure roles, Policy vs RBAC, resource locks | Very High |
| **Storage** | Redundancy options, SAS token types, storage tiers, soft delete, lifecycle management | Very High |
| **Compute** | Availability zones vs sets, deployment slots (what swaps), VMSS autoscale, ARM templates | High |
| **Networking** | VNet peering (non-transitive), NSG evaluation, service vs private endpoints, Load Balancer SKUs | Very High |
| **Monitoring** | Azure Monitor (metrics vs logs), backup vault types, Site Recovery failover | Medium-High |

### Recurring Question Patterns

1. **"What should you use to..."** — Tests whether you pick the right Azure service for a scenario
2. **"What is the minimum..."** — Tests least-privilege and cost-efficiency thinking
3. **"Which of the following is TRUE?"** — Tests precise understanding of service behavior
4. **"Select TWO/THREE"** — Tests comprehensive knowledge, not just recognition of one right answer
5. **"What happens when..."** — Tests understanding of Azure behavior in specific scenarios

### Key Insight from Candidate Reports

> **Networking is disproportionately important.** Multiple candidates report that networking questions (Domain 4) felt like more than the official 15-20% weight. Candidates who scored well on networking consistently passed. Those who struggled with networking frequently failed even with strong scores in other domains.

> **Storage has many "gotcha" questions.** The difference between SAS token types, the soft delete behavior for blobs vs containers, and the archive tier limitations are commonly tested with questions designed to catch candidates who only have surface-level knowledge.

> **Case studies are the hardest part.** They present a complex scenario with 5-6 questions that cannot be reviewed after moving on. Candidates recommend reading the questions FIRST, then scanning the case study for relevant details.

---

## Study Recommendations Based on Probable Questions

1. **Master the comparison tables:** Service endpoints vs Private endpoints, Availability zones vs sets, Basic vs Standard Load Balancer, Recovery Services vault vs Backup vault
2. **Understand policy inheritance:** How policies flow through management group hierarchy
3. **Know the "what doesn't swap" list:** For App Service deployment slots
4. **Practice NSG rule evaluation:** Understand priority numbers, default rules, and stateful behavior
5. **Memorize storage redundancy:** LRS/ZRS/GRS/RA-GRS/GZRS/RA-GZRS and their implications for lifecycle management (archive tier)
6. **Hands-on with AzCopy and ARM templates:** Both appear in practical/scenario questions
