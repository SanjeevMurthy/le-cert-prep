# AZ-104 Common Mistakes

The top 15 mistakes candidates make on the AZ-104 exam, sourced from candidate testimonials, exam experience reports, and Microsoft Learn forum discussions. Each includes the technical explanation, the correct approach, and a sample question where the mistake costs points.

---

## Mistake 1: Confusing Microsoft Entra Roles with Azure RBAC Roles

**What candidates do wrong:** They assign an Azure RBAC role (like Contributor) expecting it to grant permissions to manage Entra ID resources such as users, groups, or app registrations. Or they assign an Entra ID role (like User Administrator) expecting it to grant permissions over Azure resources like VMs and storage accounts.

**Why it's wrong:** These are two completely separate authorization systems operating on different planes:

- **Microsoft Entra ID roles** control the *identity plane* — they govern who can manage Entra ID objects (users, groups, enterprise applications, app registrations, conditional access policies). Examples: Global Administrator, User Administrator, Groups Administrator, Application Administrator.
- **Azure RBAC roles** control the *management plane* — they govern who can manage Azure resources (VMs, storage accounts, VNets, resource groups). Examples: Owner, Contributor, Reader, User Access Administrator.

The only role that spans both planes is **Global Administrator**, which can elevate itself to User Access Administrator at the root management group scope — but this requires an explicit opt-in action in the Entra ID properties blade.

```
Identity Plane (Entra ID)         Management Plane (Azure Resources)
┌───────────────────────┐         ┌──────────────────────────────┐
│ Entra ID Roles        │         │ Azure RBAC Roles             │
│                       │         │                              │
│ - Global Admin        │────────>│ (can elevate to manage       │
│ - User Admin          │  only   │  Azure RBAC — explicit       │
│ - Groups Admin        │  Global │  opt-in required)            │
│ - App Admin           │  Admin  │                              │
│                       │         │ - Owner                      │
│ Manages:              │         │ - Contributor                │
│  Users, Groups,       │         │ - Reader                     │
│  App registrations,   │         │ - User Access Administrator  │
│  Conditional Access   │         │                              │
│                       │         │ Manages:                     │
│                       │         │  VMs, Storage, VNets,        │
│                       │         │  Resource Groups, etc.       │
└───────────────────────┘         └──────────────────────────────┘
```

**What to do instead:** Identify which plane the resource lives on. If you need to manage users, groups, or app registrations, assign an Entra ID role. If you need to manage Azure resources, assign an RBAC role at the appropriate scope (management group, subscription, resource group, or resource).

**Example question:**
> Your organization has a help desk team that needs to reset user passwords and manage group memberships in Microsoft Entra ID. You assign the Contributor role at the subscription scope. Users report that the help desk cannot reset passwords. What should you do?
>
> A. Assign the Owner role at the subscription scope
> B. Assign the User Administrator role in Microsoft Entra ID
> C. Assign the User Access Administrator role at the subscription scope
> D. Create a custom RBAC role with Microsoft.Authorization/* permissions
>
> **Answer: B.** Contributor and Owner are Azure RBAC roles — they have no authority over Entra ID objects. User Administrator is the correct Entra ID role for password resets and group management.

---

## Mistake 2: Not Understanding RBAC Scope Inheritance

**What candidates do wrong:** They believe that assigning a more restrictive role at a lower scope will override a more permissive role inherited from a higher scope. For example, assigning Reader at the resource group level thinking it will restrict a user who has Contributor at the subscription level.

**Why it's wrong:** Azure RBAC is additive. Permissions flow downward and accumulate — they never subtract. If a user has Contributor at the subscription scope, they have Contributor permissions on every resource group and resource within that subscription. Assigning Reader at a resource group does not remove or restrict the inherited Contributor permissions; it simply adds Reader on top (which is redundant since Contributor already includes all Reader permissions).

```
Management Group (Contributor)
  └── Subscription (inherits Contributor)
       └── Resource Group (inherits Contributor)
            │   + Reader assigned here does NOT restrict
            │     the inherited Contributor
            └── Resource (inherits Contributor)
```

The only mechanism that can restrict inherited permissions is a **deny assignment**, and deny assignments can only be created by Azure Blueprints or certain Azure managed applications — they cannot be created directly by administrators through standard RBAC role assignment.

**What to do instead:** Follow the principle of least privilege from the top. Assign roles at the narrowest scope that meets the requirement. If a user needs Contributor on only one resource group, assign it at that resource group — not at the subscription. If you need to prevent specific actions despite inherited roles, use Azure Policy (to block resource configurations) rather than trying to override RBAC with a lower-scoped role.

**Example question:**
> A user is assigned the Contributor role at the subscription scope. You need to ensure the user can only view resources in the "Production" resource group but not modify them, while retaining Contributor access to all other resource groups. What should you do?
>
> A. Assign the Reader role to the user on the Production resource group
> B. Remove the Contributor role at the subscription scope and assign Contributor individually on each resource group except Production
> C. Create a deny assignment on the Production resource group
> D. Assign a custom role with no write permissions on the Production resource group
>
> **Answer: B.** Roles are additive — you cannot restrict an inherited Contributor by adding Reader at a lower scope. You must restructure: remove the broad assignment and assign narrowly. Option C is incorrect because deny assignments cannot be created manually by administrators.

---

## Mistake 3: Confusing Resource Locks Behavior

**What candidates do wrong:** They apply a **ReadOnly** lock expecting it to work like a "prevent deletion" lock, or they believe that having an Owner role exempts them from lock restrictions.

**Why it's wrong:** Azure resource locks have very specific behavior that is frequently misunderstood:

| Lock Type | What It Prevents | What It Allows |
|-----------|-----------------|----------------|
| **Delete** | Deletion of the resource | All modifications (read, write, update) |
| **ReadOnly** | ALL modifications AND deletion | Only read operations |

Critical details the exam tests:

- **ReadOnly is far more restrictive than its name suggests.** It prevents any operation that requires a POST, PUT, PATCH, or DELETE request. This means a ReadOnly lock on a storage account prevents listing storage keys (because listing keys is a POST operation), prevents adding blobs, and prevents modifying any settings.
- **Locks apply to ALL users regardless of their RBAC role**, including Owner and even the person who created the lock. The only way to modify a locked resource is to first remove the lock.
- **Locks are inherited** — a lock on a resource group applies to every resource within that resource group.
- **To modify or delete a lock**, you need `Microsoft.Authorization/locks/*` permissions (included in Owner and User Access Administrator, but NOT in Contributor).

**What to do instead:** Use Delete locks when you want to protect resources from accidental deletion while still allowing configuration changes. Use ReadOnly locks only when you want to completely freeze a resource's configuration. Remember that even an Owner must remove the lock before making changes.

**Example question:**
> You have a storage account in a resource group that has a ReadOnly lock applied. A developer with the Contributor role needs to list the storage account access keys using the Azure portal. The developer reports that the operation fails. What should you do?
>
> A. Assign the Owner role to the developer
> B. Assign the Storage Account Key Operator Service Role to the developer
> C. Remove the ReadOnly lock from the resource group
> D. Change the lock type from ReadOnly to Delete
>
> **Answer: C (or D, depending on the requirement).** A ReadOnly lock prevents listing keys because that is a POST operation. RBAC role changes (A and B) do not override locks. If the requirement is to allow key listing while still protecting against deletion, change to a Delete lock (D). If the requirement is to allow full access, remove the lock (C). The key insight: locks override RBAC.

---

## Mistake 4: Mixing Up Storage Redundancy Options

**What candidates do wrong:** They confuse which redundancy options replicate across availability zones, which replicate to a paired region, and whether the secondary region is readable.

**Why it's wrong:** There are six redundancy options and the exam tests precise differences:

| Option | Copies | Zones | Regions | Secondary Readable | Durability (nines) |
|--------|--------|-------|---------|-------------------|-------------------|
| **LRS** | 3 | 1 zone / 1 datacenter | 1 | N/A | 11 nines |
| **ZRS** | 3 | 3 zones | 1 | N/A | 12 nines |
| **GRS** | 6 | 1 zone primary + 1 zone secondary | 2 | No (failover only) | 16 nines |
| **GZRS** | 6 | 3 zones primary + 1 zone secondary | 2 | No (failover only) | 16 nines |
| **RA-GRS** | 6 | 1 zone primary + 1 zone secondary | 2 | **Yes** | 16 nines |
| **RA-GZRS** | 6 | 3 zones primary + 1 zone secondary | 2 | **Yes** | 16 nines |

Common confusions the exam exploits:

- **GRS replicates to a paired region but you CANNOT read from the secondary until you initiate a failover.** If the question asks about reading data from the secondary region during normal operations, GRS is wrong — you need RA-GRS or RA-GZRS.
- **ZRS protects against zone failure but NOT region failure.** If a question asks about disaster recovery for an entire region, ZRS alone is insufficient.
- **GZRS = ZRS in the primary region + LRS in the secondary region.** It combines the best of both: zone protection locally and geo-replication for DR.

**What to do instead:** Map requirements to the correct option: (1) single datacenter and lowest cost = LRS, (2) zone protection within one region = ZRS, (3) region protection = GRS or GZRS, (4) readable secondary during normal operations = RA-GRS or RA-GZRS.

**Example question:**
> Your company requires that Azure Blob storage remains readable even if the primary Azure region experiences a complete outage. You must minimize costs. Which redundancy option should you select?
>
> A. ZRS
> B. GRS
> C. RA-GRS
> D. RA-GZRS
>
> **Answer: C.** ZRS does not replicate to another region. GRS replicates to another region but the secondary is NOT readable until failover. RA-GRS allows read access to the secondary during normal operations and costs less than RA-GZRS. The question specifies "remains readable" (not just recoverable) so RA-GRS is required, and it minimizes cost compared to RA-GZRS.

---

## Mistake 5: Not Knowing SAS Token Types and Their Use Cases

**What candidates do wrong:** They use account-level SAS tokens for everything, or they do not understand the security differences between the three SAS types.

**Why it's wrong:** Azure supports three types of Shared Access Signatures, each with different scopes and security properties:

| SAS Type | Signed With | Scope | Revocation |
|----------|------------|-------|------------|
| **Account SAS** | Storage account key | Entire account (any service, resource type) | Rotate the account key or delete the stored access policy |
| **Service SAS** | Storage account key | Single service (blob, queue, table, or file) | Rotate the account key or delete the stored access policy |
| **User Delegation SAS** | Entra ID credentials (via user delegation key) | Blob and Data Lake Storage Gen2 only | Revoke the user delegation key or the Entra identity's RBAC |

Key facts the exam tests:

- **User Delegation SAS is the most secure** because it does not require storing or transmitting the storage account key. Microsoft recommends it as the preferred type wherever possible.
- **User Delegation SAS only works with Blob storage and ADLS Gen2** — not with Files, Tables, or Queues.
- **Stored Access Policies** can be associated with Service SAS to enable revocation without rotating account keys. A container can have up to 5 stored access policies.
- **Account SAS tokens cannot be associated with a stored access policy.** The only way to revoke an account SAS is to rotate the account key it was signed with, which invalidates ALL SAS tokens signed with that key.

**What to do instead:** Use User Delegation SAS for blob access when possible. Use Service SAS with a stored access policy when you need revocability for non-blob services. Avoid account SAS unless you genuinely need cross-service access.

**Example question:**
> You need to grant a third-party application read access to blobs in a specific container for the next 7 days. You must be able to revoke access immediately if the third party is compromised, without affecting other applications. Which approach should you use?
>
> A. Generate an account SAS token
> B. Generate a service SAS token with a stored access policy
> C. Generate a user delegation SAS token
> D. Share the storage account key
>
> **Answer: C.** User delegation SAS is the most secure option — it uses Entra ID credentials and can be revoked by revoking the user delegation key without affecting other access. A service SAS with a stored access policy (B) would also allow revocation, but user delegation SAS is more secure because it avoids account key exposure. Account SAS (A) cannot be associated with a stored access policy, so revocation would require rotating the key (affecting all clients). Sharing the account key (D) is never recommended.

---

## Mistake 6: Confusing Storage Tiers Cost Model

**What candidates do wrong:** They assume that moving data to a cooler tier always saves money, without considering access costs and rehydration delays.

**Why it's wrong:** Azure storage tiers have an inverse cost relationship between storage and access:

| Tier | Storage Cost | Access Cost | Retrieval Latency | Minimum Retention |
|------|-------------|-------------|-------------------|-------------------|
| **Hot** | Highest | Lowest | Milliseconds | None |
| **Cool** | ~50% less than Hot | Higher than Hot | Milliseconds | 30 days (early deletion fee) |
| **Cold** | ~68% less than Hot | Higher than Cool | Milliseconds | 90 days (early deletion fee) |
| **Archive** | Lowest (~90% less than Hot) | Highest | **Hours** (up to 15 hours for standard rehydration) | 180 days (early deletion fee) |

Critical details the exam exploits:

- **Archive tier data is OFFLINE.** You cannot read archive blobs directly. You must first rehydrate them by changing the tier to Hot, Cool, or Cold. Standard rehydration can take up to 15 hours. High-priority rehydration takes under 1 hour for objects under 10 GB but costs more.
- **Early deletion penalties** apply if you delete or change the tier of a blob before the minimum retention period. A Cool blob deleted after 10 days is charged for the remaining 20 days.
- **Lifecycle management policies** automate tier transitions. Example: move blobs to Cool after 30 days, to Archive after 90 days, delete after 365 days.
- **The access tier is set per blob (for block blobs), not per storage account.** The account has a default tier (Hot or Cool), but individual blobs can be set to any tier.

**What to do instead:** Match the tier to the data access pattern. Frequently accessed data stays Hot. Infrequently accessed (less than once per 30 days) goes Cool. Rarely accessed (less than once per 90 days) goes Cold. Data retained for compliance that is almost never read goes Archive. Always factor in access costs and early deletion penalties when evaluating total cost.

**Example question:**
> You store compliance documents that must be retained for 7 years. The documents are accessed approximately twice per year for audit purposes. You need to minimize storage costs. When an auditor requests documents, they must be available within 1 hour. Which access tier should you use?
>
> A. Hot
> B. Cool
> C. Cold
> D. Archive
>
> **Answer: C.** Archive is cheapest for storage but standard rehydration takes up to 15 hours, violating the 1-hour requirement. High-priority archive rehydration can meet 1 hour for small objects but is not guaranteed for large files and incurs significant cost. Cold tier has very low storage costs (much lower than Cool), provides millisecond access latency, and has a 90-day minimum retention (which is fine for 7-year data). Cold is the best balance of cost and accessibility here.

---

## Mistake 7: Misunderstanding Availability Sets vs Availability Zones

**What candidates do wrong:** They use these terms interchangeably, or they do not know which protection each provides, or they try to combine them incorrectly.

**Why it's wrong:** These are fundamentally different high-availability strategies:

**Availability Sets:**
- Distribute VMs across **fault domains** (separate racks with independent power and networking) and **update domains** (groups of VMs that reboot together during maintenance)
- Operate within a **single datacenter** — do NOT protect against datacenter-level failures
- Up to 3 fault domains and up to 20 update domains per availability set
- VMs in an availability set must be in the same region and resource group
- SLA: 99.95% for 2+ VMs

**Availability Zones:**
- Physically separate **datacenters** within an Azure region, each with independent power, cooling, and networking
- Protect against **entire datacenter failure**
- Each region that supports zones has a minimum of 3 zones
- SLA: 99.99% for 2+ VMs across 2+ zones

```
Region: East US
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  Availability Zone 1       Zone 2             Zone 3         │
│  ┌────────────────┐   ┌────────────────┐  ┌───────────────┐ │
│  │  Datacenter A   │   │  Datacenter B   │  │ Datacenter C  │ │
│  │                │   │                │  │               │ │
│  │  ┌──────────┐  │   │    VM-2         │  │   VM-3        │ │
│  │  │Avail Set │  │   │                │  │               │ │
│  │  │ FD0  FD1 │  │   │                │  │               │ │
│  │  │ VM-a VM-b│  │   │                │  │               │ │
│  │  └──────────┘  │   │                │  │               │ │
│  └────────────────┘   └────────────────┘  └───────────────┘ │
└──────────────────────────────────────────────────────────────┘

Availability Sets: protect against rack failures WITHIN a datacenter
Availability Zones: protect against ENTIRE datacenter failures
```

**Key exam trap:** You cannot place a VM in both an availability set AND an availability zone. It is one or the other. If the question requires protection against datacenter failure, the answer is availability zones, not availability sets.

**What to do instead:** Use availability zones when the region supports them and you need the highest SLA (99.99%). Use availability sets only when the region does not support zones or when your application architecture requires it. For new deployments, Microsoft recommends availability zones over availability sets.

**Example question:**
> You need to deploy a two-tier application in a region that supports availability zones. The application requires 99.99% uptime SLA for the web tier. What should you do?
>
> A. Deploy web tier VMs in an availability set with 3 fault domains
> B. Deploy web tier VMs across 2 or more availability zones
> C. Deploy web tier VMs in an availability set within an availability zone
> D. Deploy a single web tier VM with Premium SSD
>
> **Answer: B.** Availability sets provide 99.95% SLA — not 99.99%. Availability zones provide 99.99% SLA when VMs are deployed across 2 or more zones. Option C is a trap — you cannot place an availability set inside a single zone and get the zone-level SLA. A single VM with Premium SSD gets 99.9% SLA (D is wrong).

---

## Mistake 8: Not Knowing VNet Peering Is Non-Transitive

**What candidates do wrong:** They create a hub-spoke network topology by peering VNet A to VNet B and VNet B to VNet C, then expect VNet A to communicate with VNet C through VNet B without any additional configuration.

**Why it's wrong:** VNet peering is explicitly **non-transitive**. If VNet A is peered with VNet B, and VNet B is peered with VNet C:

- VNet A can reach VNet B (direct peering)
- VNet B can reach VNet C (direct peering)
- VNet A **CANNOT** reach VNet C (no direct peering, and traffic does not transit through VNet B)

```
VNet A ←──peering──→ VNet B ←──peering──→ VNet C

A → B: YES (direct peering)
B → C: YES (direct peering)
A → C: NO  (peering is non-transitive)
```

Additional peering facts the exam tests:

- **Peering must be created in both directions** — you create a peering from VNet A to VNet B AND from VNet B to VNet A. Both must be in "Connected" state for traffic to flow.
- **Address spaces cannot overlap.** If VNet A uses 10.0.0.0/16 and VNet B also uses 10.0.0.0/16, peering cannot be established.
- **Peering is not free for cross-region (global) peering.** Data transfer between globally peered VNets incurs egress charges in both directions.
- **Gateway transit** allows a peered VNet to use the other VNet's VPN/ExpressRoute gateway, but this must be explicitly configured.

**What to do instead:** To enable A-to-C communication in a hub-spoke topology, you have these options:
1. Create a **direct peering** between A and C (simple but does not scale for many spokes)
2. Deploy an **NVA (Network Virtual Appliance) or Azure Firewall** in the hub VNet (B) with User Defined Routes (UDRs) to route traffic through it
3. Use **Azure Virtual WAN** which provides transitive connectivity by design

**Example question:**
> You have three VNets: Hub (10.0.0.0/16), Spoke1 (10.1.0.0/16), and Spoke2 (10.2.0.0/16). Hub is peered with Spoke1 and Hub is peered with Spoke2. A VM in Spoke1 cannot communicate with a VM in Spoke2. What should you do? (Choose two)
>
> A. Create a direct peering between Spoke1 and Spoke2
> B. Enable "Allow forwarded traffic" on all peering connections
> C. Deploy an Azure Firewall in the Hub VNet
> D. Create UDRs in Spoke1 and Spoke2 to route traffic through the Azure Firewall in Hub
> E. Enable "Allow gateway transit" on the Hub peering
>
> **Answer: C and D.** In a hub-spoke topology, the standard approach is to deploy a firewall/NVA in the hub (C) and configure UDRs on the spoke subnets to send inter-spoke traffic through the firewall (D). Option A works but bypasses the hub (bad for security and governance). Option B alone does not enable transit routing without an NVA/firewall. Option E is for VPN/ExpressRoute gateway sharing, not inter-spoke routing.

---

## Mistake 9: Confusing NSG Evaluation Order

**What candidates do wrong:** They create an NSG rule with priority 200 to deny HTTP traffic but forget that an existing rule with priority 100 already allows HTTP — so the deny rule never takes effect. Or they assume higher priority numbers mean higher priority.

**Why it's wrong:** NSG rules are evaluated by **priority number in ascending order** (lowest number = highest priority = processed first). Once a matching rule is found, processing stops. No further rules are evaluated for that traffic flow.

| Priority | Name | Direction | Action | Source | Dest Port |
|----------|------|-----------|--------|--------|-----------|
| 100 | AllowHTTP | Inbound | **Allow** | Any | 80 |
| 200 | DenyHTTP | Inbound | **Deny** | Any | 80 |
| 65000 | AllowVnetInBound | Inbound | Allow | VirtualNetwork | Any |
| 65001 | AllowAzureLBInBound | Inbound | Allow | AzureLoadBalancer | Any |
| 65500 | DenyAllInBound | Inbound | Deny | Any | Any |

In this example, inbound HTTP traffic matches rule 100 (Allow) and is **permitted**. Rule 200 (Deny) is never evaluated because processing stopped at rule 100.

Additional NSG details:

- **Default rules** (65000-65500) cannot be deleted but can be overridden by creating rules with lower priority numbers.
- **NSGs are evaluated independently at both the subnet and NIC level.** Inbound traffic is evaluated at the subnet NSG first, then the NIC NSG. Outbound traffic is evaluated at the NIC NSG first, then the subnet NSG. Traffic must be allowed by BOTH NSGs to flow.
- **An empty NSG** (no custom rules) blocks all inbound traffic from outside the VNet due to the default `DenyAllInBound` rule (65500), but allows inbound traffic from within the VNet due to `AllowVnetInBound` (65000).

**What to do instead:** When creating deny rules, always assign them a **lower priority number** (higher priority) than any conflicting allow rules. Plan your NSG rule numbering scheme with gaps (e.g., 100, 200, 300) to allow room for inserting rules later.

**Example question:**
> You have an NSG with the following custom rules:
> - Priority 100: Allow TCP 443 from Any to Any
> - Priority 200: Deny TCP 443 from 10.0.0.0/8 to Any
> - Priority 300: Allow TCP 80 from Any to Any
>
> A VM in the 10.0.0.0/8 range sends HTTPS traffic (port 443) to a protected VM. What happens?
>
> A. Traffic is denied by rule 200
> B. Traffic is allowed by rule 100
> C. Traffic is denied by the default DenyAllInBound rule
> D. Rules 100 and 200 conflict, so the traffic is dropped
>
> **Answer: B.** Rule 100 (Allow 443 from Any) matches first because it has the lowest priority number. Once matched, processing stops — rule 200 is never evaluated. The correct fix would be to give the deny rule a lower priority number than the allow rule (e.g., priority 90).

---

## Mistake 10: Mixing Up Service Endpoints and Private Endpoints

**What candidates do wrong:** They assume service endpoints and private endpoints provide the same level of security, or they use service endpoints when the requirement calls for private IP access.

**Why it's wrong:** These are fundamentally different networking features with different security properties:

| Feature | Service Endpoint | Private Endpoint |
|---------|-----------------|-----------------|
| **How it works** | Optimizes routing from VNet to PaaS over Azure backbone | Creates a private NIC with an IP from your VNet for the PaaS resource |
| **PaaS public IP** | Still exists and is used (traffic routes via backbone, not internet) | Can be disabled entirely |
| **Source IP seen by PaaS** | VNet private IP of the VM | Private endpoint IP from your VNet |
| **Access from on-premises** | No — only works from within the VNet | Yes — accessible from on-prem via VPN/ExpressRoute |
| **DNS** | No DNS changes needed | Requires private DNS zone for name resolution |
| **Cost** | Free | Charges for the private endpoint resource + data processing |

```
Service Endpoint:
  VM (10.0.1.4) ──backbone──> Storage (public IP still used)
  Traffic stays on Azure backbone but PaaS retains public IP.
  On-prem ──VPN──> VNet ──X──> Storage (service endpoint does NOT work from on-prem)

Private Endpoint:
  VM (10.0.1.4) ──> PE NIC (10.0.1.5) ──> Storage (private IP, public can be disabled)
  On-prem ──VPN──> VNet ──> PE NIC (10.0.1.5) ──> Storage (WORKS from on-prem)
```

**What to do instead:** Use **service endpoints** when you need to secure PaaS access from within a VNet, do not need on-premises access, and want a free, simple solution. Use **private endpoints** when you need the PaaS resource to have a private IP in your VNet, need access from on-premises via VPN/ExpressRoute, or need to completely disable public access to the PaaS resource.

**Example question:**
> Your company has a hybrid environment with on-premises servers connected to Azure via a site-to-site VPN. You need to ensure that an Azure SQL Database is accessible from both Azure VMs and on-premises servers, and that the SQL Database is NOT accessible from the public internet. What should you configure?
>
> A. A service endpoint for Microsoft.Sql on the VNet subnet
> B. A private endpoint for the SQL Database in the VNet
> C. A service endpoint with a VNet rule on the SQL Server firewall
> D. An NSG rule to block internet traffic to the SQL Database
>
> **Answer: B.** Service endpoints (A, C) do not work from on-premises. A private endpoint gives the SQL Database a private IP in the VNet, which is reachable from on-premises via the VPN tunnel. The public endpoint on the SQL Database can then be disabled. NSG rules (D) do not apply to PaaS services directly.

---

## Mistake 11: Confusing Load Balancer Basic vs Standard SKU

**What candidates do wrong:** They deploy a Basic SKU Load Balancer and expect it to support availability zones, or they forget that Standard Load Balancer requires an NSG and is closed to inbound traffic by default.

**Why it's wrong:** Basic and Standard are fundamentally different products with incompatible behaviors:

| Feature | Basic SKU | Standard SKU |
|---------|----------|-------------|
| **Availability zones** | No | Yes (zone-redundant and zonal) |
| **Backend pool size** | Up to 300 instances | Up to 1000 instances |
| **NSG required** | No (optional) | **Yes** (must associate NSG to allow traffic) |
| **Default behavior** | Open to inbound | **Closed** to inbound (must create NSG allow rules) |
| **Health probes** | TCP, HTTP | TCP, HTTP, **HTTPS** |
| **SLA** | No SLA | 99.99% |
| **Diagnostics** | Not supported | Azure Monitor logs and metrics |
| **Multiple front-ends** | No | Yes |
| **Cost** | Free | Charged |
| **Mixing SKUs** | Cannot mix Basic LB with Standard Public IP or vice versa | Must match: Standard LB + Standard Public IP |

The most common exam trap: A candidate deploys a Standard Load Balancer and configures everything correctly but forgets to create NSG rules allowing traffic. Traffic flows to the load balancer's front-end IP but never reaches the backend VMs because the Standard LB is closed by default.

**What to do instead:** For production workloads, always use Standard SKU (Microsoft recommends it and has begun retiring Basic). Remember that Standard Load Balancer requires: (1) an NSG on the backend subnet or NIC to allow inbound traffic, (2) Standard SKU public IPs (cannot mix with Basic), and (3) backend VMs must be in the same VNet.

**Example question:**
> You deploy a Standard Load Balancer with a health probe and load balancing rule for port 80. The backend pool contains two VMs that are running a web server on port 80. Users report that the website is unreachable. You verify the VMs are healthy and the web server is listening on port 80. What is the most likely cause?
>
> A. The health probe interval is too long
> B. No NSG rule exists to allow inbound traffic on port 80
> C. The backend VMs are in different VNets
> D. The VMs are using Basic SKU public IPs
>
> **Answer: B.** Standard Load Balancer is closed by default. Without an NSG rule explicitly allowing inbound traffic on port 80, no traffic reaches the backend VMs. This is the most common deployment mistake with Standard Load Balancer.

---

## Mistake 12: Not Understanding Azure Policy vs RBAC

**What candidates do wrong:** They try to use Azure Policy to prevent a specific user from creating resources, or they try to use RBAC to enforce that all VMs must use managed disks.

**Why it's wrong:** Azure Policy and RBAC solve fundamentally different problems:

| Aspect | Azure Policy | Azure RBAC |
|--------|-------------|-----------|
| **Purpose** | Enforces rules about resource **configuration** | Controls **who** can perform actions on resources |
| **Question it answers** | "What CAN be created and how must it be configured?" | "Who CAN create, modify, or delete resources?" |
| **Scope** | Management group, subscription, resource group | Management group, subscription, resource group, resource |
| **Effect** | Deny, Audit, Append, Modify, DeployIfNotExists, AuditIfNotExists | Allow, Deny (limited) |
| **Targets** | Resource properties and configurations | User/group/service principal actions |
| **Example** | "All VMs must use managed disks" | "Jane can create VMs in this resource group" |
| **Exemptions** | Policy exemptions | Not applicable (role assignments) |
| **Evaluation** | At resource creation and during compliance scans | At every API request |

Key details:

- **Policy Deny overrides RBAC Allow.** Even if a user has Owner role, if a Policy denies VM creation without managed disks, the user cannot create a VM with unmanaged disks.
- **Policy initiatives** (also called policy sets) group multiple policies for assignment as a unit. Microsoft provides built-in initiatives (e.g., "CIS Microsoft Azure Foundations Benchmark").
- **Policy effects** are evaluated in this order: Disabled > Append > Deny > Audit. For modify and deployIfNotExists, the order varies.
- **Remediation tasks** can be created for existing non-compliant resources when using Modify or DeployIfNotExists effects.

**What to do instead:** Use Azure Policy when you need to enforce organizational standards (naming conventions, allowed regions, required tags, allowed VM sizes). Use RBAC when you need to control who can access and manage resources. Use both together for proper governance.

**Example question:**
> Your organization requires that all Azure resources must have a "CostCenter" tag. A developer with the Contributor role creates a VM without the "CostCenter" tag and the creation succeeds. What should you do to prevent this?
>
> A. Remove the Contributor role from the developer and assign a custom role without tag write permissions
> B. Create an Azure Policy with the "Require a tag and its value" built-in definition with a Deny effect
> C. Create a resource lock on the resource group
> D. Create an alert rule that triggers when a resource is created without tags
>
> **Answer: B.** RBAC controls who can create resources, not how they must be configured. A Policy with Deny effect prevents resource creation that does not comply with the tag requirement. Option A would prevent the developer from creating any resources, not just untagged ones. Option D is reactive (alerts after the fact), not preventive.

---

## Mistake 13: Forgetting Azure Backup Limitations and Vault Types

**What candidates do wrong:** They assume all Azure backup scenarios use the same vault type, the same backup frequency, or the same retention policies.

**Why it's wrong:** Azure has two vault types, and different workloads have different capabilities:

| Vault Type | Workloads Supported |
|------------|-------------------|
| **Recovery Services vault** | Azure VMs, SQL Server in Azure VMs, Azure Files, SAP HANA in Azure VMs, on-premises (via MARS/MABS/DPM) |
| **Backup vault** | Azure Disks, Azure Blobs, Azure Database for PostgreSQL, Azure Kubernetes Service |

Common misconceptions:

| Misconception | Reality |
|--------------|---------|
| "I can back up a VM to a Backup vault" | No — Azure VMs require a Recovery Services vault |
| "Azure Blob backup uses a Recovery Services vault" | No — Blob backup uses a Backup vault |
| "I can back up a VM every 5 minutes" | No — minimum backup frequency for Azure VMs is every 4 hours (Enhanced policy) or once per day (Standard policy) |
| "Backup data is always in the same region as the source" | No — GRS vaults replicate data to the paired region. You choose LRS or GRS at vault creation |
| "I can change vault redundancy after the first backup" | No — redundancy must be set before the first backup is configured |
| "Soft delete can be disabled" | With Enhanced soft delete (multi-user authorization), soft delete is always on and cannot be disabled by a single admin |

**What to do instead:** Identify the workload first, then determine the correct vault type. Configure vault redundancy (LRS vs GRS) before configuring backups. Understand the backup frequency and retention limits for your specific workload. For the exam, know which services use which vault.

**Example question:**
> You need to configure backup for the following resources: an Azure VM, an Azure managed disk, and Azure Blob Storage. What is the minimum number of vaults you need?
>
> A. 1 Recovery Services vault
> B. 1 Backup vault
> C. 1 Recovery Services vault and 1 Backup vault
> D. 2 Recovery Services vaults and 1 Backup vault
>
> **Answer: C.** The Azure VM requires a Recovery Services vault. The managed disk and Azure Blob both use a Backup vault. One Recovery Services vault for the VM and one Backup vault for the disk and blobs = 2 vaults minimum.

---

## Mistake 14: Misunderstanding App Service Deployment Slots

**What candidates do wrong:** They assume that swapping deployment slots moves the code from one slot to another, or they do not know which settings swap and which stay with the slot.

**Why it's wrong:** A swap operation does NOT move code or files. It **swaps the routing rules** — the VIPs (Virtual IPs) and hostnames are redirected. The underlying worker instances stay in place.

What this means in practice:

| What SWAPS (moves with the code) | What STAYS with the slot (does not swap) |
|----------------------------------|----------------------------------------|
| App settings (unless marked "slot setting") | App settings marked as "deployment slot setting" |
| Connection strings (unless marked "slot setting") | Connection strings marked as "deployment slot setting" |
| Handler mappings | Custom domain names |
| Public certificates | TLS/SSL certificate bindings (for SNI) |
| WebJobs content | Scale settings |
| Hybrid connections | Diagnostic log settings |
| Virtual network integration | CORS settings |
| | WebJobs schedulers |
| | IP restrictions |
| | Always On |
| | Managed identity |

The critical concept: **Settings marked as "slot setting" (also called "sticky settings") stay with the slot and do NOT swap.** This is essential for scenarios like pointing a staging slot to a test database and a production slot to a production database — the connection strings must stay with their respective slots.

**What to do instead:** Mark environment-specific settings (database connection strings, API endpoints, feature flags for testing) as "deployment slot settings" so they remain with the slot after a swap. Verify this by performing a test swap and confirming the production slot still points to the production database.

**Example question:**
> You have an App Service with a production slot and a staging slot. The staging slot has a connection string pointing to a test database. The production slot has a connection string pointing to the production database. You perform a swap. After the swap, the production slot's application is connecting to the test database. What should you have done?
>
> A. Configured the connection string as "deployment slot setting" on both slots
> B. Manually updated the connection string after the swap
> C. Used a different App Service Plan for the staging slot
> D. Deployed the application to production directly instead of using slots
>
> **Answer: A.** By marking connection strings as "deployment slot settings," they become sticky to the slot and do not swap. Without this setting, connection strings swap with the code — meaning the production slot inherits the staging slot's test database connection string.

---

## Mistake 15: Ignoring Azure Monitor Alert Components

**What candidates do wrong:** They create a metric alert but forget to configure an action group, so nobody gets notified. Or they confuse the different alert types and when to use each.

**Why it's wrong:** A functional Azure Monitor alert requires three components, and all three must be correctly configured:

```
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│    SCOPE      │      │  CONDITION    │      │ ACTION GROUP  │
│               │      │               │      │               │
│ What resource │─────>│ When to fire  │─────>│ Who to notify │
│ to monitor    │      │               │      │ and how       │
│               │      │               │      │               │
│ - VM          │      │ - Metric >    │      │ - Email       │
│ - Storage     │      │   threshold   │      │ - SMS         │
│ - Subscription│      │ - Log query   │      │ - Webhook     │
│ - Resource    │      │   result count│      │ - Azure Func  │
│   Group       │      │ - Activity log│      │ - Logic App   │
│               │      │   event       │      │ - ITSM        │
│               │      │               │      │ - Runbook     │
└──────────────┘      └──────────────┘      └──────────────┘
```

There are four alert types, and the exam tests when to use each:

| Alert Type | Data Source | Use Case | Example |
|-----------|------------|----------|---------|
| **Metric alert** | Azure Monitor Metrics | Numeric thresholds, near real-time | CPU > 80% for 5 minutes |
| **Log search alert** | Log Analytics workspace (KQL) | Complex queries on log data | Error count > 100 in last hour |
| **Activity log alert** | Azure Activity Log | Azure control plane events | VM deallocated, resource deleted |
| **Service Health alert** | Azure Service Health | Azure platform issues | Region outage, planned maintenance |

Additional concepts the exam tests:

- **Alert processing rules** (formerly action rules) can suppress notifications during maintenance windows or route alerts to different action groups based on conditions.
- **Smart groups** use machine learning to group related alerts and reduce alert fatigue.
- **Alert states** — New, Acknowledged, Closed. Only the user state is changed; the monitor state (Fired/Resolved) is managed by the system.

**What to do instead:** When setting up monitoring, always configure all three components: scope, condition, and action group. Use metric alerts for real-time numeric monitoring, log alerts for complex queries, and activity log alerts for management plane events.

**Example question:**
> You need to be notified by email whenever a virtual machine in the "Production" resource group is deallocated by any user. What type of alert should you create?
>
> A. A metric alert on the VM's CPU utilization
> B. A log search alert querying the AzureActivity table
> C. An activity log alert for the "Deallocate Virtual Machine" operation
> D. A service health alert for the East US region
>
> **Answer: C.** Deallocating a VM is a control plane operation recorded in the Activity Log, not a metric. An activity log alert with scope set to the resource group and condition set to "Deallocate Virtual Machine" (Microsoft.Compute/virtualMachines/deallocate/action) is the correct approach. A log search alert (B) could also query the Activity Log data in Log Analytics, but an activity log alert is the purpose-built and more direct solution.

---

## Knowledge Gaps: Topics Candidates Consistently Underestimate

These are the areas where candidates most frequently report being underprepared. If you skip these during study, expect to lose points.

### 1. Azure DNS and Private DNS Zones

Candidates focus on VNets and NSGs but neglect DNS. The exam tests:
- Difference between **Azure DNS zones** (public, hosting your domain's DNS records) and **Private DNS zones** (name resolution within VNets)
- **Virtual network links** — how a private DNS zone is linked to a VNet and whether auto-registration is enabled
- **Auto-registration** — VMs in linked VNets automatically get DNS A records in the private zone
- Record types: A, AAAA, CNAME, MX, TXT, SRV, SOA, NS, CAA — know when each is used

### 2. Azure AD Connect / Entra Connect (Hybrid Identity)

Candidates study cloud-only Entra ID but underestimate hybrid identity scenarios:
- **Password hash sync** vs **pass-through authentication** vs **federation (AD FS)** — know the architecture and trade-offs of each
- **Seamless SSO** — how it works with password hash sync and pass-through authentication
- **Writeback** capabilities — password writeback, device writeback, group writeback
- **Filtering** — domain-based, OU-based, and attribute-based filtering for choosing which objects sync

### 3. Azure Kubernetes Service (AKS) Basics

AKS appears in the Compute domain and candidates often skip it:
- **Node pools** — system vs user node pools, scaling (manual and autoscaler)
- **Networking** — kubenet vs Azure CNI, when to use each
- **Integration** — Azure Container Registry (ACR) integration, Entra ID integration for RBAC
- **Upgrades** — node image upgrades vs Kubernetes version upgrades
- You do NOT need deep Kubernetes knowledge, but you must know how to deploy and manage AKS clusters via the Azure CLI

### 4. ARM Templates and Bicep

Candidates rely entirely on the portal but the exam tests Infrastructure as Code:
- **ARM template structure** — `$schema`, `contentVersion`, `parameters`, `variables`, `resources`, `outputs`
- **Bicep** — simplified syntax, `param`, `var`, `resource`, `output`, `module`
- **Deployment modes** — `Incremental` (default, adds/updates resources but does NOT delete) vs `Complete` (deletes resources not in the template). This is a high-frequency exam question.
- **What-if** operations — `az deployment group what-if` to preview changes before deployment
- **Linked/nested templates** and Bicep modules

### 5. KQL (Kusto Query Language) Basics

Log Analytics queries appear in the monitoring domain:
- Basic operators: `where`, `project`, `summarize`, `count`, `extend`, `order by`, `take`, `render`
- Time filtering: `ago(1h)`, `between(datetime(...) .. datetime(...))`
- Table names: `Heartbeat`, `Perf`, `Event`, `Syslog`, `AzureActivity`, `AzureDiagnostics`
- You do not need to be a KQL expert, but you must read and interpret basic queries, and you must know which table to query for different scenarios

### 6. Azure File Sync

Often overlooked but still testable:
- **Components** — Storage Sync Service, sync group, cloud endpoint (Azure file share), server endpoint (on-prem path)
- **Cloud tiering** — replaces least-recently-used files on the server with pointers (stubs); files are transparently recalled from Azure when accessed
- **Use cases** — centralizing file shares, multi-site file synchronization, disaster recovery for on-prem file servers
- **Topology limits** — one cloud endpoint per sync group, multiple server endpoints per sync group

---

## Trap Questions: How the Exam Catches Shallow Knowledge

The AZ-104 exam is designed to distinguish candidates who have genuine understanding from those who have memorized surface-level facts. Here are the patterns to watch for.

### Pattern 1: The "Almost Right" Answer

Two answer choices are nearly identical but differ in one critical detail.

**Example:** "Which RBAC role allows a user to manage access to Azure resources?"
- **Contributor** — manages Azure resources (create, update, delete) but CANNOT manage access (role assignments)
- **Owner** — manages Azure resources AND can manage access
- **User Access Administrator** — can ONLY manage access (role assignments) but NOT manage resources

The trap: candidates who know "Owner can do everything" pick Owner, but User Access Administrator is more precise when the question only asks about managing access. Read whether the question asks for "manage resources AND access" or just "manage access."

### Pattern 2: The Scope Mismatch

The question specifies a scope that subtly changes the answer.

**Example:** "You need to apply a policy to all subscriptions under Management Group X. Where do you assign the policy?"
- If you assign at the subscription level, you miss future subscriptions
- If you assign at the management group level, it automatically applies to all current and future child subscriptions

The trap: candidates who do not read the scope carefully assign at the wrong level.

### Pattern 3: The "Minimum Permissions" Qualifier

The question asks for the "least privileged" or "minimum required" role/permission.

**Example:** "A user needs to view resources in a resource group but NOT modify them. Which role should you assign?"
- Owner (too much)
- Contributor (too much — includes write)
- **Reader** (correct — read-only)
- User Access Administrator (wrong type — manages access, not resource visibility)

The trap: all four technically allow viewing resources, but only Reader satisfies "minimum permissions."

### Pattern 4: The Requirement That Rules Out the "Default" Answer

A requirement in the question eliminates the most commonly taught solution.

**Example:** "You need to back up an Azure VM with backup frequency of every 4 hours..."
- The Standard backup policy only supports once-per-day backup
- The **Enhanced** backup policy supports multiple backups per day (every 4, 6, 8, or 12 hours)
- Candidates who only studied Standard policy pick the wrong option

The trap: the question has a single requirement that invalidates the default answer, and candidates who do not read carefully miss it.

### Pattern 5: The Multi-Step Process

The question describes a scenario that requires multiple configuration steps, but only lists some of them in the answer choices.

**Example:** "You configure VNet peering between VNet A and VNet B but traffic does not flow. VNet A has address space 10.0.0.0/16 and VNet B has address space 10.1.0.0/16. What is the most likely cause?"
- Address spaces do not overlap, so that is not the issue
- Peering must be configured in **both** directions — the candidate may have only created peering from A to B but not from B to A
- The correct answer identifies the missing second peering connection

The trap: candidates who know peering must be created in both directions immediately identify this, while others waste time evaluating irrelevant options about address spaces or NSGs.

### Pattern 6: The "Cannot Be Changed After Creation" Constraint

Some Azure resource properties are immutable after creation. The exam tests whether you know which ones.

**Examples of immutable properties:**
- **Storage account name** — cannot be changed; must create a new account
- **Storage account kind** — cannot be downgraded (e.g., StorageV2 to StorageV1)
- **Recovery Services vault redundancy** — must be set before the first backup
- **VM availability zone** — cannot be changed after deployment; must redeploy
- **VNet address space** — CAN be modified (this is a trap — candidates assume it cannot)

The trap: the question proposes a "solution" that involves changing an immutable property, making that answer choice invalid regardless of how logical it otherwise sounds.

### Pattern 7: The "Both Are Needed" Scenario

The question requires two technologies that work together, but each answer choice lists only one.

**Example:** "You need to ensure that only VMs running approved OS images can be deployed, AND that a specific user can only deploy VMs in the West US region."
- Azure Policy handles the approved OS images (WHAT can be created)
- RBAC with a custom role scoped to the West US region handles user permissions (WHO can create WHERE)
- The answer is "configure both Policy AND RBAC" — not either one alone

The trap: candidates pick only Policy or only RBAC, not realizing both are required.

### How to Spot Traps

1. **Read every word** of the question, especially qualifiers: "minimum," "least privileged," "without affecting other resources," "immediately," "at no additional cost"
2. **Identify the constraint** — the one requirement that eliminates the obvious answer
3. **Eliminate backward** — start by removing answers that violate any stated requirement, then pick from what remains
4. **Watch for absolute language** — "always," "never," "all," "none" in answer choices are often wrong
5. **Check the scope** — management group vs subscription vs resource group vs resource matters in almost every governance question

---

## Summary Table

| # | Mistake | Impact | Fix |
|---|---------|--------|-----|
| 1 | Confusing Entra roles with RBAC roles | Permissions don't work | Identity plane = Entra; management plane = RBAC |
| 2 | Expecting RBAC restriction at lower scope | Inherited permissions persist | RBAC is additive — assign at narrowest scope needed |
| 3 | Misunderstanding resource locks | ReadOnly blocks ALL writes, not just delete | ReadOnly = freeze everything; Delete = allow changes, block delete |
| 4 | Wrong storage redundancy | Data unavailable or overspending | Map requirement (zone, region, readable secondary) to correct option |
| 5 | Wrong SAS token type | Security vulnerability or limited access | User Delegation SAS for blobs; Service SAS with stored access policy for revocability |
| 6 | Storage tier cost model confusion | Unexpected costs or access delays | Hot = cheap access; Archive = cheap storage but hours to retrieve |
| 7 | Availability sets vs zones | Wrong SLA, wrong protection level | Sets = rack protection (99.95%); Zones = datacenter protection (99.99%) |
| 8 | Assuming VNet peering is transitive | Network traffic fails | Peering is non-transitive — use NVA/Firewall + UDRs for hub-spoke |
| 9 | NSG priority order confusion | Rules don't take effect | Lower number = higher priority = evaluated first |
| 10 | Service endpoints vs private endpoints | On-prem access fails or public IP exposed | Service endpoint = backbone routing; Private endpoint = private IP in VNet |
| 11 | Basic vs Standard LB behavior | Traffic blocked or no zone support | Standard LB is closed by default — NSG required to allow traffic |
| 12 | Policy vs RBAC confusion | Wrong governance tool applied | Policy = what resources can do; RBAC = who can do things |
| 13 | Backup vault type confusion | Backup configuration fails | VMs = Recovery Services vault; Blobs/Disks = Backup vault |
| 14 | Deployment slot swap misunderstanding | Production uses test database | Mark environment-specific settings as "deployment slot setting" |
| 15 | Incomplete alert configuration | No notifications received | Always configure all three: scope + condition + action group |
