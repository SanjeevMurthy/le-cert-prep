# AZ-104: Microsoft Azure Administrator — Study Guide Overview

Comprehensive preparation guide for the **Microsoft Certified: Azure Administrator Associate** exam — the industry-standard certification validating your ability to implement, manage, and monitor an organization's Azure environment.

---

## Exam Quick Facts

| Detail | Value |
|--------|-------|
| **Full Name** | Microsoft Certified: Azure Administrator Associate |
| **Issuing Body** | Microsoft |
| **Exam Code** | AZ-104 |
| **Format** | Multiple choice, multiple select, drag-and-drop, case studies, and potentially lab/performance-based tasks |
| **Duration** | 120 minutes |
| **Number of Questions** | 40–60 (varies per exam) |
| **Passing Score** | 700 out of 1000 |
| **Cost** | $165 USD |
| **Validity** | 1 year (annual renewal required via free online assessment on Microsoft Learn) |
| **Skills Measured Version** | April 18, 2025 |
| **Languages** | English, Japanese, Chinese (Simplified), Chinese (Traditional), Korean, Spanish, French, German, Italian, Portuguese (Brazil), Indonesian, Arabic |
| **Proctoring** | Online via Pearson VUE or in-person at a testing center |

> **Renewal Policy:** Microsoft no longer requires retaking the full exam to renew. You complete a free online renewal assessment on Microsoft Learn every 12 months. The renewal assessment is open-book, untimed, and covers only what has changed since the last version.

---

## Exam Domains & Weights

```mermaid
pie title AZ-104 Exam Domain Weights
    "Identities & Governance (20-25%)" : 22.5
    "Storage (15-20%)" : 17.5
    "Compute Resources (20-25%)" : 22.5
    "Virtual Networking (15-20%)" : 17.5
    "Monitor & Maintain (10-15%)" : 12.5
```

| # | Domain | Weight | Key Focus Areas |
|---|--------|--------|-----------------|
| 1 | **Manage Azure identities and governance** | 20–25% | Microsoft Entra ID users/groups, RBAC, subscriptions, management groups, Azure Policy, resource locks |
| 2 | **Implement and manage storage** | 15–20% | Storage accounts, blob/file/table/queue, access tiers, lifecycle management, Azure Files, Azure File Sync, AzCopy, Storage Explorer |
| 3 | **Deploy and manage Azure compute resources** | 20–25% | VMs, availability sets/zones, VM Scale Sets, App Service plans, container instances, Azure Kubernetes Service (AKS), ARM templates, Bicep |
| 4 | **Implement and manage virtual networking** | 15–20% | VNets, subnets, NSGs, Azure DNS, VNet peering, VPN Gateway, ExpressRoute, Azure Load Balancer, Application Gateway, Network Watcher |
| 5 | **Monitor and maintain Azure resources** | 10–15% | Azure Monitor, Log Analytics, alerts, Azure Backup, Recovery Services vault, diagnostic settings |

---

## What Changed in the April 2025 Update

The AZ-104 skills measured were updated on **April 18, 2025**. If you studied AZ-104 before this date, review the following changes carefully.

### Key Changes

- **Microsoft Entra ID** — All references to "Azure Active Directory (Azure AD)" are now **Microsoft Entra ID**. The exam uses the new terminology exclusively. You must know both names, but answer using the current branding.
- **Bicep** — ARM template questions increasingly reference Bicep as the preferred IaC language. Expect Bicep syntax in deploy-and-manage-compute scenarios.
- **Azure Arc** — Managing hybrid and multi-cloud resources via Azure Arc is now within scope for governance and compute domains.
- **Enhanced Networking** — Expanded coverage of Azure Bastion, Private Link, Private Endpoints, and service endpoints.
- **Azure Monitor Agent (AMA)** — The legacy Log Analytics agent (MMA/OMS) is deprecated. AMA is the current standard and is what the exam tests.
- **Storage** — Increased emphasis on immutable storage (legal hold, time-based retention), blob versioning, and soft delete configuration.

---

## Prerequisites

### Official

Microsoft lists **no formal prerequisites**. However, they recommend:

- 6+ months of hands-on experience administering Azure
- Familiarity with core Azure services, workloads, security, and governance
- Experience using Azure PowerShell and Azure CLI

### Practical Prerequisites (What You Actually Need)

Before starting AZ-104 preparation, you should be comfortable with:

- **Operating systems** — Basic Windows Server and Linux administration (file systems, services, user management)
- **Networking fundamentals** — IP addressing, subnetting (CIDR notation), DNS, TCP/UDP, HTTP/HTTPS, firewalls, load balancing concepts
- **Virtualization** — Hypervisor concepts, VM lifecycle, snapshots, resource allocation
- **Identity concepts** — Authentication vs. authorization, directory services, SSO, MFA
- **PowerShell and Azure CLI** — Running commands, working with output objects, scripting basics
- **Azure portal navigation** — Creating resources, navigating blades, reading activity logs
- **ARM templates / Bicep** — Understanding JSON template structure; ability to read and modify parameters, variables, and resources
- **Microsoft Entra ID (formerly Azure AD)** — Tenant concepts, user and group management, app registrations, conditional access basics

> **Gap Check:** If you lack networking fundamentals, start with the [Azure Fundamentals (AZ-900)](https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/) learning path first. AZ-104 assumes you already understand cloud concepts and basic Azure navigation.

---

## Recommended Study Timelines

### 2-Week Intensive Plan (For Experienced Azure Admins)

**Profile:** You already manage Azure resources daily. You know the portal, CLI, and PowerShell. You need to fill gaps and practice exam-format questions.

**Daily commitment:** 3–4 hours/day

```mermaid
flowchart LR
    W1["Week 1\nDomains 1-3\n+ Deep Dive Review"] --> W2["Week 2\nDomains 4-5\n+ Mock Exams\n+ Exam Prep"]
    W2 --> Exam(("AZ-104\nExam"))

    style W1 fill:#0078d4,color:#fff
    style W2 fill:#f39c12,color:#fff
    style Exam fill:#2ecc71,color:#fff,stroke-width:3px
```

| Day | Focus | Activities |
|-----|-------|------------|
| 1 | Identity & Governance (Part 1) | Entra ID users, groups, administrative units, bulk operations, self-service password reset |
| 2 | Identity & Governance (Part 2) | RBAC roles (built-in vs custom), management groups, subscriptions, Azure Policy, resource locks |
| 3 | Storage (Part 1) | Storage account creation, redundancy options (LRS/ZRS/GRS/RA-GRS), access keys, SAS tokens, stored access policies |
| 4 | Storage (Part 2) | Blob access tiers, lifecycle management, Azure Files, File Sync, AzCopy, import/export |
| 5 | Compute (Part 1) | VM deployment, sizing, disk types, availability sets, availability zones, VM extensions |
| 6 | Compute (Part 2) | VM Scale Sets, App Service (plans, deployment slots, custom domains, TLS), container instances, AKS basics |
| 7 | Compute (Part 3) + ARM/Bicep | ARM template structure, Bicep basics, deployment modes (incremental vs complete), what-if |
| 8 | Networking (Part 1) | VNets, subnets, NSGs (rules, priority, effective rules), ASGs, Azure DNS, private DNS zones |
| 9 | Networking (Part 2) | VNet peering, VPN Gateway (site-to-site, point-to-site), ExpressRoute, Azure Bastion, service endpoints, Private Link |
| 10 | Networking (Part 3) | Azure Load Balancer (Basic vs Standard, SKU differences), Application Gateway, Traffic Manager, Network Watcher |
| 11 | Monitor & Maintain | Azure Monitor, Log Analytics workspace, KQL basics, alerts (metric, log, activity log), action groups, Azure Backup |
| 12 | Mock Exam 1 | Take full mock exam (timed 120 min), review every wrong answer, note weak domains |
| 13 | Weak Area Deep Dive | Revisit domains where you scored below 80%, practice hands-on labs |
| 14 | Mock Exam 2 + Final Review | Take second mock exam, review probable questions (File 08), read exam-day guide (File 09) |

### 4-Week Standard Plan (For Those With Some Azure Experience)

**Profile:** You have used Azure for projects or hold AZ-900. You understand cloud concepts but have not administered Azure environments full-time.

**Daily commitment:** 2–3 hours/day

```mermaid
flowchart LR
    W1["Week 1\nIdentity &\nGovernance"] --> W2["Week 2\nStorage &\nCompute"]
    W2 --> W3["Week 3\nNetworking &\nMonitoring"]
    W3 --> W4["Week 4\nPractice &\nMock Exams"]
    W4 --> Exam(("AZ-104\nExam"))

    style W1 fill:#0078d4,color:#fff
    style W2 fill:#5c2d91,color:#fff
    style W3 fill:#f39c12,color:#fff
    style W4 fill:#e74c3c,color:#fff
    style Exam fill:#2ecc71,color:#fff,stroke-width:3px
```

| Week | Domain Focus | Daily Breakdown |
|------|-------------|-----------------|
| 1 | **Identities & Governance** | Mon-Tue: Entra ID (users, groups, MFA, SSPR, administrative units). Wed-Thu: RBAC, custom roles, management groups, subscriptions. Fri-Sat: Azure Policy (built-in vs custom, initiatives, remediation), resource locks, tagging. Sun: Practice questions for Domain 1. |
| 2 | **Storage & Compute** | Mon-Tue: Storage accounts (types, redundancy, access tiers, lifecycle management). Wed: Azure Files, File Sync, AzCopy. Thu-Fri: VMs (deployment, sizing, disks, availability, extensions, Bastion access). Sat: VMSS, App Service, container instances. Sun: ARM/Bicep templates + Practice questions for Domains 2-3. |
| 3 | **Networking & Monitoring** | Mon-Tue: VNets, subnets, NSGs, ASGs, Azure DNS. Wed-Thu: VNet peering, VPN Gateway, ExpressRoute, Private Link. Fri: Load Balancer, Application Gateway, Network Watcher. Sat: Azure Monitor, Log Analytics, alerts, diagnostic settings. Sun: Azure Backup, Recovery Services vault + Practice questions for Domains 4-5. |
| 4 | **Review & Mock Exams** | Mon: Tips and Tricks (File 06), Common Mistakes (File 07). Tue: Mock Exam 1 (timed). Wed: Review Mock 1 results, deep dive weak areas. Thu: Probable Questions (File 08) + hands-on labs. Fri: Mock Exam 2 (timed). Sat: Review Mock 2 results, final weak-area drills. Sun: Exam Day prep (File 09), rest. |

### 8-Week Comprehensive Plan (For Newcomers to Azure)

**Profile:** You are new to Azure or cloud administration. You may have general IT experience but limited Azure hands-on time.

**Daily commitment:** 1.5–2 hours/day

```mermaid
flowchart LR
    W1["Weeks 1-2\nFoundations +\nIdentity"] --> W2["Weeks 3-4\nStorage +\nCompute"]
    W2 --> W3["Weeks 5-6\nNetworking +\nMonitoring"]
    W3 --> W4["Weeks 7-8\nReview +\nMock Exams"]
    W4 --> Exam(("AZ-104\nExam"))

    style W1 fill:#0078d4,color:#fff
    style W2 fill:#5c2d91,color:#fff
    style W3 fill:#f39c12,color:#fff
    style W4 fill:#e74c3c,color:#fff
    style Exam fill:#2ecc71,color:#fff,stroke-width:3px
```

| Week | Focus | Activities |
|------|-------|------------|
| 1 | **Azure Foundations** | Azure portal navigation, resource groups, regions, subscriptions, Azure Cloud Shell, basic CLI/PowerShell commands. Create a free Azure account and deploy a simple VM. |
| 2 | **Identity & Governance** | Entra ID fundamentals (tenants, users, groups, licenses). RBAC (Owner, Contributor, Reader, User Access Administrator). Management groups and subscription hierarchy. Azure Policy and resource locks. |
| 3 | **Storage (Part 1)** | Storage account types and redundancy. Blob storage (containers, access tiers, lifecycle rules). Hands-on: create storage accounts, upload blobs, configure access tiers. |
| 4 | **Storage (Part 2) + Compute Intro** | Azure Files, File Sync, AzCopy, Storage Explorer, SAS tokens. VM basics: sizes, families, disk types (Standard HDD, Standard SSD, Premium SSD, Ultra). Deploy VMs via portal and CLI. |
| 5 | **Compute Deep Dive** | Availability sets vs availability zones. VM Scale Sets (scaling rules, upgrade policies). App Service (plans, tiers, deployment slots, custom domains). Container instances and AKS overview. ARM templates and Bicep. |
| 6 | **Networking** | VNets and subnets (address spaces, CIDR). NSGs (inbound/outbound rules, priority, effective rules). Azure DNS and private DNS zones. VNet peering (global vs regional). VPN Gateway and ExpressRoute concepts. Load Balancer, Application Gateway, Network Watcher. |
| 7 | **Monitoring + Full Review** | Azure Monitor (metrics, logs, workbooks). Log Analytics workspace and KQL query basics. Alerts and action groups. Azure Backup and Recovery Services vault. Revisit all 5 domains — focus on areas that felt weakest. |
| 8 | **Practice & Mock Exams** | Mon: Practice Questions (File 03). Tue: Tips and Tricks (File 06) + Common Mistakes (File 07). Wed: Mock Exam 1 (timed). Thu: Review results, hands-on labs for weak areas. Fri: Probable Questions (File 08). Sat: Mock Exam 2 (timed). Sun: Exam Day guide (File 09), final rest. |

> **Free Azure Account:** If you do not have an employer-provided Azure subscription, sign up for the [Azure free account](https://azure.microsoft.com/en-us/free/). You get $200 credit for 30 days plus 12 months of popular free services. This is sufficient for all hands-on labs in this guide.

---

## How to Use This Study Guide

### Reading Order

```mermaid
flowchart TD
    Start["00 Study Guide\nOverview\n(you are here)"] --> Topics["01 Exam Topics\nDeep Dive"]
    Topics --> Resources["02 Study\nResources"]
    Resources --> Practice["03 Practice\nQuestions"]
    Practice --> Mock1["04 Mock\nExam 1"]
    Mock1 --> Mock2["05 Mock\nExam 2"]
    Mock2 --> Tips["06 Tips\n& Tricks"]
    Tips --> Mistakes["07 Common\nMistakes"]
    Mistakes --> Probable["08 Probable\nQuestions"]
    Probable --> ExamDay["09 Exam Day\n& Post-Exam"]

    style Start fill:#0078d4,color:#fff
    style Practice fill:#f39c12,color:#fff
    style Mock1 fill:#e74c3c,color:#fff
    style Mock2 fill:#e74c3c,color:#fff
    style ExamDay fill:#2ecc71,color:#fff
```

| File | Purpose |
|------|---------|
| `00_Study_Guide_Overview.md` | You are here — exam structure, domains, study timelines, and how to navigate these materials |
| `01_Exam_Topics_Deep_Dive.md` | Detailed breakdown of every topic within each domain, with explanations, gotchas, and what the exam actually tests |
| `02_Study_Resources.md` | Curated courses (free and paid), Microsoft Learn modules, hands-on labs, practice platforms, YouTube channels, and documentation links |
| `03_Practice_Questions.md` | 50+ practice questions organized by domain with detailed answer explanations |
| `04_Mock_Exam_1.md` | Full-length mock exam (40–60 questions, timed 120 minutes) at standard difficulty |
| `05_Mock_Exam_2.md` | Full-length mock exam at higher difficulty — targets areas where candidates commonly fail |
| `06_Tips_and_Tricks.md` | Azure CLI/PowerShell shortcuts, portal navigation tricks, time-saving patterns, question interpretation strategies |
| `07_Common_Mistakes.md` | Top 15+ mistakes AZ-104 candidates make — misunderstood concepts, tricky wording, and configuration pitfalls |
| `08_Probable_Questions.md` | 20–30 high-probability questions sourced from candidate reports and exam topic analysis |
| `09_Exam_Day_and_Post_Exam.md` | Check-in process, time management during the exam, how to handle case studies and labs, post-exam certification steps |

### Suggested Study Flow

1. **Start here (00)** — Understand the exam structure, choose your study timeline, and plan your schedule
2. **Deep dive (01)** — Read through each domain systematically; take notes on unfamiliar topics
3. **Resources (02)** — Set up your learning environment: enroll in a course, bookmark Microsoft Learn paths, provision a lab subscription
4. **Practice (03)** — Work through domain-specific questions after completing each domain in the deep dive
5. **Tips (06)** — Learn exam-specific strategies before attempting mock exams
6. **Mistakes (07)** — Review common pitfalls so you recognize traps in mock exam questions
7. **Mock Exam 1 (04)** — Take under timed conditions (120 minutes, no breaks, no notes beyond what you memorize)
8. **Probable questions (08)** — Study high-frequency question patterns reported by recent candidates
9. **Mock Exam 2 (05)** — Take the harder mock exam; aim for 80%+ before scheduling your real exam
10. **Exam day (09)** — Read the night before your exam for logistics, pacing strategy, and post-exam steps

---

## Question Types Deep Dive

The AZ-104 uses several question formats. Understanding each format prevents surprises on exam day.

### Multiple Choice (Single Select)

Standard format — one correct answer from four options. Roughly 60% of questions.

**Strategy:** Eliminate two obviously wrong answers first. The remaining two often differ by a single detail (e.g., correct CLI flag, correct SKU, correct role).

### Multiple Select (Choose N)

The question specifies how many answers to select (e.g., "Choose two"). You must select the exact number.

**Strategy:** The question tells you how many to pick. If it says "Choose two," exactly two are correct. Do not second-guess the count.

### Drag-and-Drop (Ordering)

Arrange steps in the correct order (e.g., "Order these steps to configure VNet peering"). Also used for matching concepts to definitions.

**Strategy:** Think about dependencies. Which step must happen before another? A resource must exist before you can configure it.

### Case Studies

A scenario describing a company's environment and requirements, followed by 4–6 questions. You can revisit the scenario while answering. Case study answers cannot be changed once you leave the case study section.

**Strategy:** Read the requirements carefully before the questions. Note constraints (region, SKU, cost, compliance). Questions often test whether a proposed solution meets ALL requirements — partial matches are wrong.

### Lab / Performance-Based Tasks

Some exam sessions include a lab section where you perform tasks in a live Azure portal. Not every exam session has labs; it depends on the exam form you receive.

**Strategy:** If you get a lab, it typically counts for 10–15% of your score. Work efficiently — the Azure portal is slower under exam conditions. Use Azure CLI or PowerShell via Cloud Shell if you are faster with the command line.

---

## Domain-Specific Command Reference

Commands you must know cold for the exam. The exam tests both Azure CLI (`az`) and PowerShell (`Az` module) — know at least one fluently.

### Domain 1: Identity & Governance

```bash
# Create a user in Entra ID
az ad user create --display-name "Jane Doe" --user-principal-name jane@contoso.com --password "P@ssw0rd!"

# Assign RBAC role
az role assignment create --assignee jane@contoso.com --role "Contributor" --scope /subscriptions/{sub-id}

# Create a policy assignment
az policy assignment create --name 'audit-vm-managed-disks' --policy '/providers/Microsoft.Authorization/policyDefinitions/{policy-id}' --scope /subscriptions/{sub-id}

# List management groups
az account management-group list
```

### Domain 2: Storage

```bash
# Create a storage account
az storage account create --name mystorageacct --resource-group myRG --location eastus --sku Standard_LRS --kind StorageV2

# Upload a blob
az storage blob upload --account-name mystorageacct --container-name mycontainer --file ./data.csv --name data.csv

# Generate a SAS token
az storage account generate-sas --account-name mystorageacct --permissions rwdlacup --resource-types sco --services b --expiry 2026-12-31

# Set blob access tier
az storage blob set-tier --account-name mystorageacct --container-name mycontainer --name data.csv --tier Cool
```

### Domain 3: Compute

```bash
# Create a VM
az vm create --resource-group myRG --name myVM --image Ubuntu2204 --admin-username azureuser --generate-ssh-keys --size Standard_B2s

# Create a VM Scale Set
az vmss create --resource-group myRG --name myVMSS --image Ubuntu2204 --upgrade-policy-mode automatic --admin-username azureuser --generate-ssh-keys --instance-count 2

# Create an App Service plan and web app
az appservice plan create --name myPlan --resource-group myRG --sku S1 --is-linux
az webapp create --resource-group myRG --plan myPlan --name myWebApp --runtime "PYTHON:3.11"

# Deploy an ARM template
az deployment group create --resource-group myRG --template-file main.bicep --parameters @params.json
```

### Domain 4: Networking

```bash
# Create a VNet with a subnet
az network vnet create --resource-group myRG --name myVNet --address-prefix 10.0.0.0/16 --subnet-name default --subnet-prefix 10.0.0.0/24

# Create an NSG and add a rule
az network nsg create --resource-group myRG --name myNSG
az network nsg rule create --resource-group myRG --nsg-name myNSG --name AllowHTTP --priority 100 --destination-port-ranges 80 --access Allow --protocol Tcp --direction Inbound

# Create VNet peering
az network vnet peering create --resource-group myRG --name VNet1toVNet2 --vnet-name VNet1 --remote-vnet VNet2 --allow-vnet-access

# Create a load balancer
az network lb create --resource-group myRG --name myLB --sku Standard --frontend-ip-name myFrontEnd --backend-pool-name myBackEnd
```

### Domain 5: Monitor & Maintain

```bash
# Create a Log Analytics workspace
az monitor log-analytics workspace create --resource-group myRG --workspace-name myWorkspace

# Create a metric alert
az monitor metrics alert create --resource-group myRG --name highCPU --scopes /subscriptions/{sub-id}/resourceGroups/myRG/providers/Microsoft.Compute/virtualMachines/myVM --condition "avg Percentage CPU > 80" --action /subscriptions/{sub-id}/resourceGroups/myRG/providers/Microsoft.Insights/actionGroups/myAG

# Configure diagnostic settings
az monitor diagnostic-settings create --resource /subscriptions/{sub-id}/resourceGroups/myRG/providers/Microsoft.Compute/virtualMachines/myVM --name myDiag --workspace myWorkspace --logs '[{"category":"Administrative","enabled":true}]' --metrics '[{"category":"AllMetrics","enabled":true}]'

# Create a Recovery Services vault
az backup vault create --resource-group myRG --name myVault --location eastus
```

---

## Registration & Logistics

### How to Register

1. Go to [Microsoft Learn: AZ-104 Certification Page](https://learn.microsoft.com/en-us/credentials/certifications/azure-administrator/)
2. Click **"Schedule exam"**
3. Sign in with your Microsoft account (or create one)
4. Choose between **Pearson VUE online proctoring** or **in-person testing center**
5. Select your date and time
6. Pay $165 USD (employer vouchers, Microsoft Imagine Academy discounts, and certification bundles may reduce cost)

### Free Resources from Microsoft

- **Free practice assessment** — Available directly on the [AZ-104 certification page](https://learn.microsoft.com/en-us/credentials/certifications/azure-administrator/). ~50 questions that mirror real exam format. Repeatable and free.
- **Exam sandbox** — Preview the Pearson VUE testing environment before exam day. Available from the certification page under "Exam sandbox."
- **Microsoft Learn learning paths** — Free, structured learning paths mapped to each exam domain. Includes hands-on exercises using the Azure sandbox (no Azure subscription required).

### Exam Day Logistics

**Online proctoring (Pearson VUE OnVUE):**
- Download and install the OnVUE software before exam day
- Government-issued photo ID required
- Clean workspace: no papers, no second monitors, no other people
- Webcam and microphone must remain on throughout
- Check in opens 30 minutes before your scheduled time

**Testing center:**
- Arrive 15 minutes early
- Government-issued photo ID required
- No personal belongings allowed in the testing room
- Locker provided for your items

### Certification Maintenance

After passing AZ-104, your certification is valid for 1 year. To renew:
- Complete the **free online renewal assessment** on Microsoft Learn
- Available starting 6 months before expiration
- Open-book, untimed, and can be retaken if failed
- Covers only content changes since the last exam version
- No exam fee for renewal

---

## AZ-104 in the Microsoft Certification Ecosystem

```mermaid
flowchart TD
    AZ900["AZ-900\nAzure Fundamentals\n(optional foundation)"] --> AZ104["AZ-104\nAzure Administrator\n(this exam)"]
    AZ104 --> AZ305["AZ-305\nAzure Solutions Architect"]
    AZ104 --> AZ500["AZ-500\nAzure Security Engineer"]
    AZ104 --> AZ700["AZ-700\nAzure Network Engineer"]
    AZ104 --> AZ400["AZ-400\nAzure DevOps Engineer"]

    style AZ900 fill:#737373,color:#fff
    style AZ104 fill:#0078d4,color:#fff,stroke-width:3px
    style AZ305 fill:#5c2d91,color:#fff
    style AZ500 fill:#e74c3c,color:#fff
    style AZ700 fill:#f39c12,color:#fff
    style AZ400 fill:#008272,color:#fff
```

| Certification | Relationship to AZ-104 |
|--------------|----------------------|
| **AZ-900** | Optional foundation. Covers cloud concepts and Azure basics. Not required but helpful if you are new to cloud. |
| **AZ-305** | Next step for architects. Requires AZ-104 as a prerequisite. Focuses on designing solutions rather than implementing them. |
| **AZ-500** | Security specialization. Builds on AZ-104 identity and networking knowledge. |
| **AZ-700** | Networking specialization. Deep dive into the networking topics from AZ-104. |
| **AZ-400** | DevOps engineering. Combines AZ-104 admin skills with CI/CD and development practices. |

---

## Key Concepts You Must Know Cold

These are the high-frequency topics that appear on nearly every AZ-104 exam. If you cannot explain these confidently, you are not ready.

1. **RBAC inheritance** — Role assignments flow down: Management Group > Subscription > Resource Group > Resource. Deny assignments override allow. The most permissive role wins at any given scope.
2. **Storage redundancy** — LRS (3 copies, 1 datacenter), ZRS (3 copies, 3 zones), GRS (6 copies, 2 regions), RA-GRS (GRS + read access to secondary), GZRS, RA-GZRS. Know when to use each.
3. **NSG rule evaluation** — Rules are processed by priority (lowest number = highest priority). First matching rule wins. Default rules (65000-65500) allow VNet traffic and deny everything else.
4. **VM availability** — Availability Sets (fault/update domains, same datacenter) vs Availability Zones (separate physical datacenters within a region). Know the SLA differences.
5. **App Service deployment slots** — Slots swap configurations. Some settings swap (app settings marked "slot setting" do NOT swap), some always swap. Know which.
6. **Azure Policy vs RBAC** — Policy controls WHAT resources can do (e.g., "VMs must use managed disks"). RBAC controls WHO can do things. They complement each other.
7. **VNet peering** — Non-transitive by default. VNet A peered with VNet B, VNet B peered with VNet C does NOT mean A can reach C. Overlapping address spaces prevent peering.
8. **Azure Backup** — Recovery Services vault stores backup data. Know the backup policies, retention ranges, and restore options for VMs, Azure Files, SQL, and blobs.
9. **Microsoft Entra ID** — Tenant = directory. Know the difference between cloud-only users, guest users, and synced users. Understand administrative units for delegated administration.
10. **Azure Monitor** — Metrics (numeric, near real-time, 93-day retention) vs Logs (rich data, sent to Log Analytics, queried with KQL). Diagnostic settings route data to destinations.

---

> **Bottom Line:** The AZ-104 is a breadth exam — it covers a wide range of Azure services at an operational depth. You do not need to be an expert in every service, but you must be able to configure, troubleshoot, and manage resources across all five domains. The exam rewards hands-on experience: if you have only read documentation but never created a VNet peering or configured an NSG, you will struggle with the scenario-based questions. Build things. Break things. Fix things. That is how you pass.
