# AZ-104 Tips and Tricks

Exam strategy and pattern recognition win the AZ-104. You have ~2 minutes per question across 40-60 questions in 120 minutes. These tips — sourced from candidate reports and exam analysis — can recover 15-20 points you would otherwise lose.

---

## 1. Time Management

### The 3-Pass Strategy

```mermaid
flowchart TD
    Start["Exam Starts\n(120 min)"] --> Pass1["Pass 1: All Questions\n(~90 min)"]
    Pass1 --> Quick{{"Know the\nAnswer?"}}

    Quick -->|"Yes\n< 1 min"| Answer["Answer &\nMove On"]
    Quick -->|"Probably\n1-2 min"| Work["Work Through\nElimination"]
    Quick -->|"No Idea\nor > 2 min"| Flag["Flag &\nSkip"]

    Answer --> Next{{"More\nQuestions?"}}
    Work --> Next
    Flag --> Next

    Next -->|"Yes"| Pass1
    Next -->|"No"| Pass2["Pass 2: Flagged Questions\n(~20 min)"]
    Pass2 --> Pass3["Pass 3: Final Review\n(~10 min)"]
    Pass3 --> Submit(("Submit"))

    style Start fill:#0078d4,color:#fff
    style Flag fill:#f39c12,color:#fff
    style Answer fill:#2ecc71,color:#fff
    style Submit fill:#2ecc71,color:#fff,stroke-width:3px
```

**Pass 1 (~90 minutes):** Work through every question sequentially. Answer anything you know immediately. For questions requiring thought, spend no more than 2 minutes. If you are stuck after 2 minutes, make your best guess, flag the question, and move on.

**Pass 2 (~20 minutes):** Return to flagged questions. You now have context from the full exam — sometimes later questions hint at earlier answers. Spend up to 3 minutes on each flagged question.

**Pass 3 (~10 minutes):** Skim through all answers. Look for careless mistakes: did you misread "minimum cost" as "maximum availability"? Did you select 2 answers when it asked for 3? Do not change answers unless you have a clear reason.

### Pacing Checkpoints

| After Question # | Time Remaining Should Be |
|------------------|--------------------------|
| 10 | ~100 minutes |
| 20 | ~80 minutes |
| 30 | ~60 minutes |
| 40 | ~40 minutes |
| 50 | ~20 minutes |

If you fall behind by more than 10 minutes at any checkpoint, start flagging and skipping anything that takes more than 60 seconds of deliberation.

### Case Study Pacing

Case studies appear as a separate section with 4-6 questions about a company scenario. **You cannot go back to case study questions after leaving the section.**

1. Read the questions FIRST — not the scenario
2. Scan the scenario for details that answer each question
3. Budget 15-20 minutes total per case study section
4. Focus on constraints: region requirements, SKU restrictions, cost limits, compliance needs

---

## 2. Question Reading Strategy

### Key Phrases That Change the Answer

These qualifier phrases appear constantly on the AZ-104. Each one shifts the correct answer in a specific direction.

| Phrase | What It Means | Impact on Answer |
|--------|---------------|------------------|
| **"Minimum administrative effort"** | Fewest steps, simplest solution, least manual work | Choose the managed service, the portal wizard, the single-command solution — avoid multi-step custom setups |
| **"Least privilege"** | Narrowest permissions possible | Choose Reader over Contributor, Contributor over Owner; choose resource-group scope over subscription scope |
| **"Minimize costs"** | Cheapest option that meets requirements | Choose Basic over Standard SKUs, smaller VM sizes, LRS over GRS, consumption-based over dedicated |
| **"Ensure high availability"** | Must survive failures | Choose availability zones over availability sets, Standard LB over Basic LB, ZRS/GRS over LRS, multi-region deployments |
| **"As quickly as possible"** | Speed of deployment is priority | Choose portal/CLI quick-create, pre-built images, PaaS over IaaS |
| **"Meet the compliance requirement"** | A specific regulatory need must be satisfied | Look for Azure Policy, resource locks, Private Endpoints, encryption at rest, audit logging |
| **"Without modifying the application"** | Infrastructure-only change | Choose load balancing, DNS changes, swap slots, scale out — avoid any option that changes app code or config |
| **"From the internet"** | Public access scenario | Involves public IPs, NSG inbound rules, Application Gateway, Azure Front Door |
| **"Existing resources should not be affected"** | Non-disruptive change | ARM incremental mode (not complete), add-only NSG rules, non-overlapping address spaces |

### How to Eliminate Wrong Answers

Apply these filters in order:

1. **Wrong service entirely** — The option mentions a service that cannot do the task (e.g., using Azure Traffic Manager for internal load balancing, or using Blob storage for relational data)
2. **Wrong SKU or tier** — The feature requires Standard tier but the option uses Basic (e.g., availability zones require Standard Load Balancer, not Basic)
3. **Outdated terminology** — The option uses deprecated names: "Azure AD" instead of "Microsoft Entra ID," "MMA agent" instead of "Azure Monitor Agent," "classic deployment" for new resources
4. **Absolute language** — Options containing "always," "never," "all," or "only" are frequently wrong (though not universally)
5. **Over-engineered** — If a question asks for "minimum effort" but an option involves creating custom scripts, ARM templates, or multiple dependent resources, it is probably wrong

### Multi-Select Question Technique

When a question says "Choose two" or "Choose three":
- Evaluate each option independently — does it satisfy part of the requirement?
- The correct options usually address different aspects of the requirement (e.g., one creates the resource, another configures it)
- If two options seem to do the same thing, one of them is wrong — look for the subtle difference

### Drag-and-Drop Technique

For ordering questions:
- Identify dependencies: resource creation must come before resource configuration
- Parent resources before child resources (VNet before subnet, App Service Plan before Web App)
- Configuration before validation/testing
- Write the logical order mentally before you start dragging

---

## 3. Domain-Specific Strategies

### Domain 1: Manage Azure Identities and Governance (20-25%)

#### Critical Distinctions

```mermaid
flowchart TD
    Q{{"Who does what\nwhere?"}} --> Who["WHO = RBAC\n(Role-Based Access Control)"]
    Q --> What["WHAT = Azure Policy\n(Resource Compliance)"]
    Q --> Where["WHERE = Scope Hierarchy\n(Inheritance)"]

    Who --> Roles["Built-in Roles:\nOwner > Contributor > Reader\n+ User Access Administrator"]
    What --> Policy["Policy Effects:\nDeny, Audit, Append,\nDeployIfNotExists, Modify"]
    Where --> Scope["Management Group\n↓ Subscription\n↓ Resource Group\n↓ Resource"]

    style Q fill:#0078d4,color:#fff
    style Who fill:#5c2d91,color:#fff
    style What fill:#f39c12,color:#fff
    style Where fill:#2ecc71,color:#fff
```

**RBAC vs Azure Policy — the exam's favorite comparison:**
- **RBAC** controls WHO can perform actions (users, groups, service principals)
- **Policy** controls WHAT resources can be created or configured (enforce tagging, restrict VM sizes, require encryption)
- They are complementary, not interchangeable — if a question asks "how to prevent users from creating VMs in region X," the answer is Azure Policy (not RBAC)

**Scope hierarchy — memorize this cold:**
- Assignments at a higher scope are INHERITED by all child scopes
- A Deny assignment at the management group level overrides a role assignment at the subscription level
- RBAC: most permissive role wins (if you have both Reader and Contributor at the same scope, Contributor applies)
- Policy: most restrictive policy wins (if two policies conflict, deny wins)

**Resource locks:**
- **Delete lock**: allows read and modify, prevents deletion
- **ReadOnly lock**: allows read only, prevents modify AND delete
- Locks are inherited down the scope hierarchy
- Exam trap: a ReadOnly lock on a resource group prevents adding NEW resources to it (because adding is a modify operation)

**Microsoft Entra ID roles vs Azure RBAC roles:**
- Entra roles manage the directory (users, groups, app registrations) — e.g., Global Administrator, User Administrator
- Azure RBAC roles manage Azure resources (VMs, storage, networks) — e.g., Owner, Contributor, Reader
- They are separate systems — Global Administrator does NOT automatically have access to Azure resources (unless they elevate access)

#### Quick Decision Table

| Scenario | Answer |
|----------|--------|
| Prevent resource deletion | Resource Lock (Delete) |
| Enforce naming convention on resources | Azure Policy |
| Restrict who can create VMs | RBAC (remove Contributor, assign custom role without VM create) |
| Enforce tag on all resource groups | Azure Policy with "Deny" effect |
| Delegate user management in one department | Administrative Units + scoped Entra role |
| Organize subscriptions for billing | Management Groups |
| Allow users to reset their own passwords | Self-Service Password Reset (SSPR) |

---

### Domain 2: Implement and Manage Storage (15-20%)

#### Storage Redundancy Decision Matrix

```mermaid
flowchart TD
    Start{{"Redundancy\nRequirement?"}} --> Single["Single Region\nOnly"]
    Start --> Multi["Cross-Region\nProtection"]

    Single --> LRS["LRS\n3 copies, 1 datacenter\nCheapest"]
    Single --> ZRS["ZRS\n3 copies, 3 zones\nZone resilience"]

    Multi --> GRS["GRS\n6 copies, 2 regions\nFailover only"]
    Multi --> RAGRS["RA-GRS\n6 copies, 2 regions\nRead access to secondary"]
    Multi --> GZRS["GZRS\nZRS locally + GRS\nBest of both"]
    Multi --> RAGZRS["RA-GZRS\nGZRS + read secondary\nHighest availability"]

    style Start fill:#0078d4,color:#fff
    style LRS fill:#2ecc71,color:#fff
    style ZRS fill:#27ae60,color:#fff
    style GRS fill:#f39c12,color:#fff
    style RAGRS fill:#e67e22,color:#fff
    style GZRS fill:#e74c3c,color:#fff
    style RAGZRS fill:#c0392b,color:#fff
```

| Redundancy | Copies | Regions | Read Secondary? | Use When |
|------------|--------|---------|-----------------|----------|
| **LRS** | 3 | 1 (1 datacenter) | No | Dev/test, data that can be reconstructed, lowest cost |
| **ZRS** | 3 | 1 (3 zones) | No | Production workloads needing zone resilience |
| **GRS** | 6 | 2 | No (failover only) | Disaster recovery without read access to secondary |
| **RA-GRS** | 6 | 2 | Yes | Read-heavy workloads with DR requirement |
| **GZRS** | 6 | 2 (ZRS local) | No (failover only) | Maximum durability with zone + region protection |
| **RA-GZRS** | 6 | 2 (ZRS local) | Yes | Highest availability + durability |

**Exam trap:** "Minimize costs while ensuring data survives a datacenter failure" = ZRS (not GRS). GRS protects against region failure, which is more expensive and not what was asked.

#### SAS Token Decision

| SAS Type | Scope | When to Use |
|----------|-------|-------------|
| **Account SAS** | Entire storage account (all services) | Broad access to storage account services |
| **Service SAS** | One service (blob, file, queue, or table) | Access to a specific service only |
| **User Delegation SAS** | Blob and Data Lake only | Most secure — uses Entra credentials, no account key exposure |

**Exam answer:** If the question says "most secure" or "recommended," the answer is User Delegation SAS.

#### Access Tiers and Lifecycle

| Tier | Storage Cost | Access Cost | Min Retention | Use Case |
|------|-------------|-------------|---------------|----------|
| **Hot** | Highest | Lowest | None | Frequently accessed data |
| **Cool** | Lower | Higher | 30 days | Infrequent access, short-term backup |
| **Cold** | Even lower | Even higher | 90 days | Rarely accessed, retained > 90 days |
| **Archive** | Lowest | Highest (+ rehydration delay) | 180 days | Long-term retention, compliance, rarely read |

**Lifecycle management key rules:**
- Actions: tierToCool, tierToCold, tierToArchive, delete
- Conditions: based on daysAfterModificationGreaterThan, daysAfterCreationGreaterThan, daysAfterLastAccessTimeGreaterThan
- You can chain actions: hot -> cool after 30 days -> archive after 90 days -> delete after 365 days

#### Data Transfer Tool Selection

| Scenario | Tool |
|----------|------|
| Upload/download files via GUI | Azure Storage Explorer |
| Script large transfers, sync directories | AzCopy |
| Small one-off uploads | Azure portal |
| Transfer data offline (terabytes+) | Azure Data Box |
| Sync on-premises file server with Azure Files | Azure File Sync |

---

### Domain 3: Deploy and Manage Azure Compute Resources (20-25%)

#### VM Availability Decision

```mermaid
flowchart TD
    Q{{"Availability\nRequirement?"}} --> AS["Availability Set\n• Fault Domains (hardware racks)\n• Update Domains (rolling updates)\n• Same datacenter\n• 99.95% SLA"]
    Q --> AZ["Availability Zone\n• Separate datacenters\n  within one region\n• Zone 1, Zone 2, Zone 3\n• 99.99% SLA"]
    Q --> Single["Single VM\n(Premium SSD)\n• 99.9% SLA"]

    AS --> ASWhen["Use when:\n• Region has no zones\n• Legacy configurations"]
    AZ --> AZWhen["Use when:\n• Need highest SLA\n• Protection against\n  datacenter failure"]
    Single --> SWhen["Use when:\n• Non-critical workloads\n• Dev/test"]

    style Q fill:#0078d4,color:#fff
    style AS fill:#f39c12,color:#fff
    style AZ fill:#2ecc71,color:#fff
    style Single fill:#95a5a6,color:#fff
```

**Exam trap:** Availability Sets and Availability Zones cannot be combined for the same VM. A VM is in one or the other (or neither). VMSS can span zones.

**Fault domains vs update domains:**
- Fault domain = separate power and network switch (protects against hardware failure)
- Update domain = separate update group (protects against planned maintenance reboots)
- Default: 2 fault domains, 5 update domains (varies by region)

#### App Service Plan Decision Table

| Feature | Free (F1) | Basic (B1-B3) | Standard (S1-S3) | Premium (P1v3-P3v3) |
|---------|-----------|---------------|-------------------|---------------------|
| Custom domains | No | Yes | Yes | Yes |
| SSL certificates | No | Yes | Yes | Yes |
| Manual scale | 1 instance | Up to 3 | Up to 10 | Up to 30 |
| Autoscale | No | No | Yes | Yes |
| Deployment slots | No | No | 5 (S1), up to 20 | 20 |
| VNet integration | No | No | Regional | Regional + Gateway |
| Always On | No | Yes | Yes | Yes |
| Hybrid Connections | No | No | 25 | 200 |

**Key exam patterns:**
- "Deployment slots" → Standard tier minimum
- "Autoscale" → Standard tier minimum
- "VNet integration" → Standard tier minimum (Regional)
- "Blue-green deployment" → Deployment slots → Standard tier minimum

#### Container Service Decision

| Scenario | Service |
|----------|---------|
| Run a single container, short-lived, burst workload | Azure Container Instances (ACI) |
| Microservices with auto-scaling, no cluster management | Azure Container Apps |
| Full orchestration control, complex networking, helm charts | Azure Kubernetes Service (AKS) |
| Web app in a container, no orchestration needed | App Service (Web App for Containers) |

#### ARM Template / Bicep Essentials

**ARM template structure (memorize the 4 sections):**
```
{
  "$schema": "...",
  "contentVersion": "1.0.0.0",
  "parameters": { },      ← Input values
  "variables": { },        ← Computed values
  "resources": [ ],        ← What to deploy
  "outputs": { }           ← Return values
}
```

**Deployment modes — critical exam topic:**
- **Incremental** (default): adds/updates resources; does NOT delete existing resources not in the template
- **Complete**: adds/updates resources AND **deletes** resources in the resource group that are not in the template

**Exam trap:** "Deploy a template without affecting existing resources" = Incremental mode. "Ensure the resource group matches the template exactly" = Complete mode.

---

### Domain 4: Implement and Manage Virtual Networking (15-20%)

#### NSG Rule Evaluation

```mermaid
flowchart TD
    Traffic["Incoming\nTraffic"] --> NSG["NSG Rule\nEvaluation"]
    NSG --> Priority["Process rules by\npriority number\n(lowest first)"]
    Priority --> Match{{"First\nmatch?"}}
    Match -->|"Allow rule"| Allow["Traffic\nAllowed"]
    Match -->|"Deny rule"| Deny["Traffic\nDenied"]
    Match -->|"No match"| Default["Default Rules\n(65000-65500)"]
    Default --> DenyAll["Deny all\n(unless VNet or LB)"]

    style Traffic fill:#0078d4,color:#fff
    style Allow fill:#2ecc71,color:#fff
    style Deny fill:#e74c3c,color:#fff
    style DenyAll fill:#e74c3c,color:#fff
```

**Rules to memorize:**
- Lower priority number = higher precedence (100 beats 200)
- First matching rule wins — evaluation stops
- Inbound and outbound rules are evaluated separately
- Default rules (cannot be deleted, priority 65000-65500):
  - Allow VNet-to-VNet inbound/outbound
  - Allow Azure Load Balancer inbound
  - Deny all other inbound
  - Allow all outbound to internet
  - Deny all other outbound

**Exam trap:** "Allow HTTP from the internet but deny all other traffic" — you need to add an Allow rule with lower priority number than the DenyAllInbound default rule. The default DenyAllInbound (65500) already blocks everything else, so you only need one rule.

#### VNet Peering Rules

| Rule | Detail |
|------|--------|
| Non-transitive | A-B peered, B-C peered does NOT mean A can reach C |
| Two-way setup | Must create peering on BOTH VNets (A->B and B->A) |
| No overlapping CIDR | Address spaces must not overlap |
| Cross-region (global peering) | Supported but some features are limited |
| Gateway transit | Enable on hub VNet to share VPN/ExpressRoute gateway with spokes |

#### Service Endpoints vs Private Endpoints

| Feature | Service Endpoint | Private Endpoint |
|---------|-----------------|------------------|
| Traffic path | Stays on Azure backbone, public IP of service | Private IP in your VNet, fully private |
| DNS | No change | Requires private DNS zone or custom DNS |
| Access from on-premises | No (only from VNet) | Yes (via VPN/ExpressRoute) |
| Cost | Free | Per-hour charge + data processing charge |
| Granularity | Service level (all storage accounts in region) | Resource level (specific storage account) |
| Use when | Simple, VNet-only access to PaaS | Full private access, on-prem access, most secure |

**Exam answer:** If the question says "prevent any traffic over the public internet" or "access from on-premises through VPN," the answer is Private Endpoint.

#### Load Balancer Comparison

| Feature | Basic LB | Standard LB |
|---------|----------|-------------|
| Backend pool members | VMs in single availability set or VMSS | Any VMs in a single VNet |
| Health probes | TCP, HTTP | TCP, HTTP, HTTPS |
| Availability zones | Not supported | Zone-redundant and zonal |
| SLA | No SLA | 99.99% |
| NSG required on backend | Optional | Required |
| Secure by default | No (open by default) | Yes (closed by default) |
| Outbound rules | Not supported | Supported |
| Multiple frontends | No | Yes |

**Exam pattern:** Any question involving availability zones + load balancing = Standard Load Balancer. Basic does not support zones.

#### Azure Bastion

- Provides RDP/SSH access to VMs over TLS (port 443)
- No public IP needed on the VM
- No NSG rules needed for RDP/SSH from the internet
- Deployed to a dedicated subnet named **AzureBastionSubnet** (minimum /26)
- Accessible via the Azure portal — no client software needed

---

### Domain 5: Monitor and Maintain Azure Resources (10-15%)

#### Azure Monitor Data Types

| Data Type | What It Is | Where It Goes | Query Language | Retention |
|-----------|-----------|---------------|----------------|-----------|
| **Metrics** | Numeric values, near real-time | Metrics Explorer (built-in) | N/A (visual) | 93 days |
| **Logs** | Text records, detailed telemetry | Log Analytics workspace | KQL (Kusto) | Configurable (31 days - 2 years) |

**Diagnostic settings** route metrics and logs from Azure resources to destinations:
- Log Analytics workspace (for querying)
- Storage account (for archival)
- Event Hub (for streaming to external systems)

#### Alert Components (3 Parts)

1. **Scope** — which resource(s) to monitor
2. **Condition** — when to trigger (metric threshold, log query result, activity log event)
3. **Action Group** — what to do (email, SMS, webhook, Azure Function, Logic App, ITSM)

#### Backup — Vault Types

| Vault Type | What It Backs Up |
|------------|-----------------|
| **Recovery Services vault** | Azure VMs, on-premises machines, Azure Files, SQL in Azure VMs, SAP HANA |
| **Backup vault** | Azure Disks, Azure Blobs, Azure Database for PostgreSQL |

**Exam trap:** Azure VM backup uses Recovery Services vault (not Backup vault). Azure Disk backup uses Backup vault (not Recovery Services vault). The name is counterintuitive.

#### RPO vs RTO

| Concept | Definition | Example |
|---------|-----------|---------|
| **RPO** (Recovery Point Objective) | Maximum acceptable data loss measured in time | RPO of 1 hour = you can lose up to 1 hour of data |
| **RTO** (Recovery Time Objective) | Maximum acceptable downtime | RTO of 4 hours = system must be back online within 4 hours |

---

## 4. CLI and PowerShell Patterns

The exam tests both Azure CLI and PowerShell. You do not need to memorize every flag, but you must recognize which command accomplishes a given task.

### Pattern Recognition — CLI vs PowerShell

| Azure CLI Pattern | PowerShell Pattern |
|-------------------|--------------------|
| `az <service> <action>` | `<Verb>-Az<Service>` |
| `az vm create` | `New-AzVM` |
| `az vm list` | `Get-AzVM` |
| `az vm delete` | `Remove-AzVM` |
| `az vm update` | `Update-AzVM` |
| `az storage account create` | `New-AzStorageAccount` |
| `az network vnet create` | `New-AzVirtualNetwork` |
| `az role assignment create` | `New-AzRoleAssignment` |
| `az policy assignment create` | `New-AzPolicyAssignment` |

**Exam tip:** You rarely need to write commands from scratch. You need to identify which command correctly performs the required task from 4 options. Focus on recognizing:
- The correct verb/action (create vs update vs set)
- The correct resource type
- The critical flags (e.g., `--sku Standard` vs `--sku Basic`)

### Commands That Appear Frequently

```bash
# === Identity ===
az ad user create --display-name "Name" --user-principal-name user@domain.com --password "P@ss"
az role assignment create --assignee user@domain.com --role "Contributor" --scope /subscriptions/{id}
az role assignment list --assignee user@domain.com --output table

# === Storage ===
azcopy copy "source" "destination?SAS" --recursive
az storage blob set-tier --tier Cool --account-name acct --container-name c --name blob.dat

# === Compute ===
az vm create --resource-group rg --name vm --image Ubuntu2204 --size Standard_B2s
az vmss scale --resource-group rg --name vmss --new-capacity 5
az webapp deployment slot swap --resource-group rg --name app --slot staging --target-slot production

# === Networking ===
az network nsg rule create --nsg-name nsg --name AllowHTTP --priority 100 --destination-port-ranges 80 --access Allow --protocol Tcp --direction Inbound
az network vnet peering create --vnet-name VNet1 --remote-vnet VNet2 --name peer1to2 --allow-vnet-access

# === Monitoring ===
az monitor metrics alert create --name alert --scopes {resource-id} --condition "avg Percentage CPU > 80"
az backup protection enable-for-vm --vault-name vault --resource-group rg --vm vm --policy-name DefaultPolicy
```

---

## 5. Exam Platform Tips

### Navigation

- You CAN flag questions and return to them — except in case study sections
- Case study questions CANNOT be revisited after you leave the case study section
- The review screen shows all questions, flagged status, and answered/unanswered status
- You CAN change answers on regular questions during review (not case study)

### Lab/Performance-Based Questions

Some exam forms include a lab where you perform tasks in a simulated Azure portal:

- Labs typically count for 10-15% of the total score
- The simulated portal is slower than the real Azure portal — be patient
- Use Azure Cloud Shell (CLI/PowerShell) if you are faster with commands than the GUI
- Partial credit may be awarded — complete as many steps as possible even if you cannot finish
- Labs have their own time limit within the overall exam time

### Calculator and Other Tools

- An on-screen calculator is available (rarely needed)
- You can highlight text in questions for your own reference
- Right-clicking is disabled in the exam environment
- Keyboard shortcuts work normally within the exam browser

---

## 6. Study Strategies That Work

### The 60/25/15 Rule

Allocate your study time proportionally:

| Activity | % of Study Time | Why |
|----------|-----------------|-----|
| **Hands-on labs** | 60% | The exam is scenario-based; you must have done the thing, not just read about it |
| **Video courses / reading** | 25% | Build conceptual understanding and fill knowledge gaps |
| **Practice exams** | 15% | Calibrate your readiness and get comfortable with question format |

### Domain Priority by Weight and Difficulty

Focus your study time on the highest-weighted AND most frequently failed domains:

| Priority | Domain | Weight | Failure Rate | Study Focus |
|----------|--------|--------|-------------|-------------|
| 1 | Networking (Domain 4) | 15-20% | Highest | NSGs, peering, service/private endpoints, load balancing — most candidates underestimate this domain |
| 2 | Identity & Governance (Domain 1) | 20-25% | High | RBAC scope hierarchy, Policy vs RBAC, resource locks, Entra ID — many tricky edge-case questions |
| 3 | Compute (Domain 3) | 20-25% | Medium | VM availability, App Service tiers, ARM/Bicep deployment modes — broad but predictable |
| 4 | Storage (Domain 2) | 15-20% | Medium | Redundancy options, SAS types, lifecycle management — straightforward once memorized |
| 5 | Monitoring (Domain 5) | 10-15% | Lowest | Azure Monitor, alerts, backup vaults — smallest domain, least exam weight |

### Practice Exam Strategy

1. **Take the Microsoft Official Practice Assessment first** (free) — this establishes your baseline
2. Score below 70% on any domain? Study that domain before taking another practice exam
3. Take at least 3 full-length practice exams under timed conditions (120 minutes, no breaks, no notes)
4. **Review every wrong answer** — understand not just WHAT the right answer is, but WHY each wrong answer is wrong
5. Track your scores by domain — stop studying domains where you consistently score 85%+, double down on domains below 75%

### Hands-On Lab Priorities

If you have limited lab time, prioritize these tasks — they are tested heavily:

1. Create and configure NSG rules, then verify with Network Watcher effective security rules
2. Set up VNet peering between two VNets and test connectivity
3. Create a storage account, generate SAS tokens, configure lifecycle management
4. Deploy a VM with availability zones, configure backup, add a data disk
5. Assign RBAC roles at different scopes and verify with `az role assignment list`
6. Create and assign an Azure Policy (e.g., deny VMs without tags)
7. Deploy a web app with deployment slots and perform a slot swap
8. Create a Log Analytics workspace, configure diagnostic settings, write a basic KQL query
9. Set up Azure Bastion and connect to a VM without a public IP
10. Deploy an ARM template in both incremental and complete modes — observe the difference

---

## 7. Last-Minute Cramming Guide

### The Night Before — What to Review (2 Hours Max)

Do NOT study new topics. Reinforce what you know using these quick-reference items:

#### Comparison Tables to Memorize

- Storage redundancy: LRS vs ZRS vs GRS vs RA-GRS vs GZRS vs RA-GZRS
- Load Balancer: Basic vs Standard
- App Service Plan tiers: what features each tier unlocks
- Service Endpoints vs Private Endpoints
- Availability Sets vs Availability Zones (SLAs: 99.95% vs 99.99%)
- Recovery Services vault vs Backup vault (which services use which)
- ARM deployment modes: Incremental vs Complete

#### Key Numbers to Memorize

| Item | Number |
|------|--------|
| NSG default deny rule priority | 65500 |
| NSG custom rule priority range | 100 - 4096 |
| Max NSGs per subnet | 1 |
| Max NSGs per NIC | 1 |
| Max rules per NSG | 1000 |
| Max VNet peerings per VNet | 500 |
| AzureBastionSubnet minimum size | /26 |
| App Service deployment slots (Standard) | 5 |
| App Service deployment slots (Premium) | 20 |
| Availability Set max fault domains | 3 (varies by region) |
| Availability Set max update domains | 20 |
| RBAC custom roles per tenant | 5000 |
| Management group depth | 6 levels (not counting root) |
| Max subscriptions per management group | No specific limit (10,000 per tenant) |
| Storage account name length | 3-24 characters, lowercase + numbers only |
| Resource group name max length | 90 characters |
| Blob archive rehydration time | Up to 15 hours (Standard), 1 hour (High priority) |
| Cool tier minimum retention | 30 days |
| Cold tier minimum retention | 90 days |
| Archive tier minimum retention | 180 days |

#### RBAC Scope Hierarchy (Say It Out Loud)

```
Management Group
  └─ Subscription
       └─ Resource Group
            └─ Resource
```
Assignments flow DOWN. The most permissive effective role applies.

#### Default Port Numbers

| Service | Port |
|---------|------|
| SSH | 22 |
| RDP | 3389 |
| HTTP | 80 |
| HTTPS | 443 |
| Azure Bastion | 443 (TLS) |
| SMB (Azure Files) | 445 |
| WinRM HTTPS | 5986 |
| DNS | 53 |

### Morning of the Exam

- Do NOT cram — your brain needs to be sharp, not overloaded
- Review your weakest domain's comparison table ONE more time (5 minutes max)
- Eat, hydrate, arrive early (or check in 30 minutes before for online proctoring)
- Trust your preparation

---

## 8. Quick Decision Flowcharts

### "How Should I Move Data?"

```mermaid
flowchart TD
    Q{{"Data Transfer\nScenario?"}} --> Small["Small files\n(< 1 GB)"]
    Q --> Med["Medium transfers\n(1 GB - 10 TB)"]
    Q --> Large["Large transfers\n(10 TB+)"]
    Q --> Sync["Ongoing sync\nwith on-prem"]

    Small --> Portal["Azure Portal\nupload"]
    Med --> AzCopy["AzCopy\n(CLI, scriptable)"]
    Large --> DataBox["Azure Data Box\n(physical device)"]
    Sync --> FileSync["Azure File Sync"]

    style Q fill:#0078d4,color:#fff
    style Portal fill:#95a5a6,color:#fff
    style AzCopy fill:#2ecc71,color:#fff
    style DataBox fill:#f39c12,color:#fff
    style FileSync fill:#5c2d91,color:#fff
```

### "Which Load Balancing Service?"

```mermaid
flowchart TD
    Q{{"Load Balancing\nNeed?"}} --> Layer["Layer 4\n(TCP/UDP)"]
    Q --> Web["Layer 7\n(HTTP/HTTPS)"]
    Q --> DNS["DNS-based\n(global)"]

    Layer --> LB["Azure Load Balancer\n(regional, internal or public)"]
    Web --> AppGW["Application Gateway\n(regional, WAF, path-based)"]
    DNS --> TM["Traffic Manager\n(DNS-level, global)"]
    DNS --> FD["Azure Front Door\n(global, CDN, WAF)"]

    style Q fill:#0078d4,color:#fff
    style LB fill:#2ecc71,color:#fff
    style AppGW fill:#f39c12,color:#fff
    style TM fill:#5c2d91,color:#fff
    style FD fill:#e74c3c,color:#fff
```

### "How Do I Secure Access to a PaaS Service?"

```mermaid
flowchart TD
    Q{{"Security\nRequirement?"}} --> Quick["Quick setup,\nVNet-only access"]
    Q --> Full["Fully private,\non-prem access too"]
    Q --> IP["IP-based\nrestrictions"]

    Quick --> SE["Service Endpoint\n(free, VNet only)"]
    Full --> PE["Private Endpoint\n(private IP, DNS config)"]
    IP --> FW["Storage Firewall /\nService Firewall rules"]

    style Q fill:#0078d4,color:#fff
    style SE fill:#2ecc71,color:#fff
    style PE fill:#f39c12,color:#fff
    style FW fill:#95a5a6,color:#fff
```

---

## 9. Common Exam Traps — Quick Avoidance Guide

| Trap | Why It's Wrong | Correct Answer |
|------|---------------|----------------|
| Using Azure AD (old name) in an answer option | Microsoft rebranded to Entra ID — but some old options may still appear | Choose the option with "Microsoft Entra ID" |
| Choosing Basic Load Balancer when availability zones are involved | Basic LB does not support zones | Standard Load Balancer |
| ARM template Complete mode for "safe" deployments | Complete mode deletes resources not in the template | Incremental mode (default) |
| Choosing GRS when question says "survive datacenter failure" | Datacenter failure = zone failure, not region failure | ZRS (zone-redundant, cheaper) |
| Granting Owner role when "manage resources" is the requirement | Owner includes RBAC management, which is more than needed | Contributor role |
| Creating a public IP for a VM accessed via Bastion | Bastion eliminates the need for public IPs | No public IP needed |
| Using Log Analytics agent (MMA) instead of Azure Monitor Agent | MMA is deprecated | Azure Monitor Agent (AMA) |
| Choosing Account SAS when the question asks for "most secure" | Account SAS uses storage keys | User Delegation SAS |
| Configuring VNet peering in one direction only | Peering requires configuration on BOTH VNets | Create peering on both sides |
| Selecting ReadOnly lock to "prevent deletion only" | ReadOnly prevents modify AND delete | Delete lock |

---

## 10. Day-of Mental Checklist

Before clicking "Start Exam":

```
□ Remember: ~2 minutes per question — flag and move if stuck
□ Read EVERY answer option before selecting
□ Watch for qualifier phrases: "minimum effort," "least privilege," "minimize cost"
□ Case studies: read questions first, then scan the scenario
□ Do not change answers unless you have a specific reason
□ Partial credit exists on multi-part questions — answer everything
□ You need 700/1000 to pass — you can miss ~30% and still pass
□ Take a deep breath — you have prepared for this
```
