# AZ-104: Study Resources

A curated collection of courses, labs, practice exams, books, and community resources for AZ-104 Microsoft Azure Administrator certification preparation.

---

## Official Microsoft Resources

### Microsoft Learn Free Learning Paths

Microsoft Learn provides free, structured learning paths that map directly to the AZ-104 exam domains. These are the single best starting point.

| Learning Path | Domain Coverage | Estimated Time |
|---------------|----------------|----------------|
| **Prerequisites for Azure administrators** | Foundational Azure concepts, ARM, Azure portal, CLI, PowerShell | 4 hours |
| **Manage identities and governance in Azure** | Entra ID, RBAC, subscriptions, Azure Policy | 6 hours |
| **Configure and manage virtual networks** | VNets, NSGs, DNS, peering, VPN Gateway, ExpressRoute, load balancing | 8 hours |
| **Implement and manage storage in Azure** | Storage accounts, blob storage, Azure Files, storage security, redundancy | 5 hours |
| **Deploy and manage Azure compute resources** | VMs, App Service, containers, ACI, AKS | 8 hours |
| **Monitor and back up Azure resources** | Azure Monitor, Log Analytics, alerts, Azure Backup, Recovery Services | 5 hours |

> **All free.** Complete these paths in order — they follow the exam blueprint and include interactive sandbox exercises.

### Other Official Resources

| Resource | Cost | Notes |
|----------|------|-------|
| **Official Practice Assessment** | [FREE] | Available on the AZ-104 exam page; unlimited attempts; shows domain-level scoring |
| **Exam Sandbox** | [FREE] | Simulates the exam interface so you know what to expect on exam day (question types, navigation, review screen) |
| **Microsoft Documentation** | [FREE] | docs.microsoft.com — the canonical reference for all Azure services; searchable and constantly updated |
| **AZ-104T00: Microsoft Azure Administrator (Instructor-Led)** | [PAID ~$1,500-2,500] | 4-day official Microsoft course delivered by MCTs; available through Microsoft Learning Partners; best if employer-funded |

---

## Top Online Courses (Ranked by Quality)

### Tier 1: Excellent — Strongly Recommended

| # | Course | Platform | Instructor | Cost | Time | Quality |
|---|--------|----------|------------|------|------|---------|
| 1 | **AZ-104 Microsoft Azure Administrator Certification Study Cram / Master Class** | YouTube | John Savill | [FREE] | ~15 hours (playlist) | **Excellent** |
| 2 | **AZ-104 Microsoft Azure Administrator** | Udemy | Scott Duffy | [PAID ~$15 on sale] | ~11 hours | **Excellent** |

**John Savill's AZ-104 Playlist** — The best free resource available. Savill is a Microsoft veteran and former Azure engineer who explains concepts with hand-drawn whiteboard diagrams that make complex topics intuitive. His "Master Class" is a condensed study cram; the full playlist covers each domain in depth. Pair this with hands-on labs and you have a complete free study plan.

**Scott Duffy's AZ-104** — The most popular paid AZ-104 course. Well-structured, concise, regularly updated to match exam changes. Duffy has been teaching Azure certs since the AZ-100 era. Great for working professionals who want efficient, no-fluff coverage. Includes practice tests.

### Tier 2: Good — Solid Options

| # | Course | Platform | Instructor | Cost | Time | Quality |
|---|--------|----------|------------|------|------|---------|
| 3 | **AZ-104 Microsoft Azure Administrator** | Pluralsight | Multiple instructors | [PAID ~$30/month subscription] | ~30 hours (full path) | **Good** |
| 4 | **AZ-104 Microsoft Azure Administrator Certification** | Udemy | Alan Rodrigues | [PAID ~$15 on sale] | ~25 hours | **Good** |
| 5 | **AZ-104 Azure Administrator Learning Path** | Cloud Academy | Multiple instructors | [PAID ~$39/month subscription] | ~35 hours (with labs) | **Good** |
| 6 | **AZ-104 Microsoft Azure Administrator** | A Cloud Guru | Multiple instructors | [PAID ~$35/month subscription] | ~25 hours | **Good** |

**Pluralsight AZ-104 Path** — Multiple instructors cover different domains. Consistent quality across the path. Good for those already subscribed to Pluralsight. Includes skill assessments to identify weak areas.

**Alan Rodrigues (Udemy)** — Very thorough, with extensive hands-on demos in the Azure portal. Longer than Scott Duffy's course because every demo is shown step-by-step. Best for visual learners who want to see every click. Can feel slow for experienced practitioners.

**Cloud Academy** — Strong integration of courses with hands-on labs. The labs are the differentiator here: they provide guided Azure environments where you complete tasks. Good for people who learn by doing.

**A Cloud Guru** — Solid conceptual coverage. The sandbox (cloud playground) lets you provision real Azure resources for practice. Course content is good but sometimes lags behind exam updates.

### Tier 3: Supplementary

| # | Course | Platform | Cost | Time | Quality |
|---|--------|----------|------|------|---------|
| 7 | **AZ-104 Azure Administrator** | KodeKloud | [PAID ~$15/month subscription] | ~15 hours | **Good** (newer offering) |
| 8 | **AZ-104 Microsoft Azure Administrator** | Whizlabs | [PAID ~$20-30] | ~15 hours | **Adequate** |

**KodeKloud** — Known primarily for Kubernetes certs, KodeKloud has expanded into Azure. Their AZ-104 offering includes hands-on labs with their integrated lab environment. Solid for structured learners, but the Azure content is less mature than their K8s courses.

**Whizlabs** — Covers the exam topics but is more useful for its practice tests than its video courses. The course videos are serviceable but not as engaging as the Tier 1/2 options.

---

## Hands-On Lab Platforms

Hands-on experience is critical for AZ-104. The exam includes case studies and scenario-based questions that require practical understanding.

### Free Lab Options

| Platform | Cost | Best For |
|----------|------|----------|
| **Microsoft Learn Sandbox** | [FREE] | Integrated directly into Learn modules; no Azure subscription needed; provisions temporary Azure resources automatically |
| **Azure Free Account** | [FREE] $200 credit for 30 days + 12 months of select free services | Full Azure environment for self-directed practice; the $200 credit is generous for lab work |
| **Azure for Students** | [FREE] $100 credit, no credit card required | Students with a .edu email; renewable annually; includes popular free services |
| **Azure Free Tier (always free services)** | [FREE] | 750 hours B1S VM/month, 5 GB blob storage, 250 GB SQL, and more — available beyond the initial 30 days |

### Paid Lab Platforms

| Platform | Cost | Best For |
|----------|------|----------|
| **Cloud Academy Labs** | [PAID ~$39/month] | Guided, scenario-based labs with step-by-step instructions; labs spin up real Azure resources in their accounts |
| **Whizlabs Hands-On Labs** | [PAID ~$20-30] | Task-based labs covering AZ-104 topics; cheaper alternative to Cloud Academy |
| **A Cloud Guru Cloud Sandbox** | [PAID ~$35/month] | Cloud Playground gives you a temporary Azure subscription to practice freely; great for unstructured exploration |

### Setting Up Your Own Lab Environment

For the most realistic practice, use your own Azure subscription. Here is what to create and approximate costs:

| What to Practice | Resources to Create | Estimated Cost |
|-----------------|---------------------|----------------|
| **Identity & Governance** | Entra ID users/groups, custom RBAC roles, Azure Policy assignments, Management Groups | Free (Entra ID P1 trial available) |
| **Networking** | 2-3 VNets with peering, NSGs, Azure DNS zone, Application Gateway or Load Balancer | ~$30-50/month if left running |
| **Storage** | Storage accounts (LRS, GRS), blob containers, file shares, lifecycle policies | ~$1-5/month |
| **Compute** | 2-3 B1s/B2s VMs (Linux + Windows), VM Scale Set, App Service plan | ~$20-40/month (deallocate when not using) |
| **Monitoring** | Log Analytics workspace, Azure Monitor alerts, diagnostic settings | ~$5-10/month |

> **Cost Control Tips:**
> - Always **deallocate VMs** when not practicing (stopped VMs still incur disk costs, but not compute)
> - Use **B1s or B2s VM sizes** (cheapest)
> - Set up **Azure Cost Management alerts** to avoid surprises
> - **Delete resource groups** after each practice session
> - Use **Azure Pricing Calculator** to estimate costs before creating resources
> - Total realistic cost for a month of active study: **$30-80** if you are disciplined about cleanup

---

## Practice Exams and Question Banks

Practice exams are essential for AZ-104. The exam uses multiple question types (multiple choice, drag-and-drop, case studies, hotspot, drop-down) and time pressure is real.

| Resource | Cost | Question Count | Quality |
|----------|------|---------------|---------|
| **Microsoft Official Practice Assessment** | [FREE] | ~50 questions per attempt (randomized pool) | **Excellent** — This is the single best free practice resource. Written by the same team that writes the real exam. Unlimited retries. Shows explanations for every answer. Use this repeatedly until you consistently score 85%+. |
| **MeasureUp AZ-104 Practice Test** | [PAID ~$99, often bundled/discounted] | 200+ questions | **Excellent** — Official Microsoft practice test partner. Closest to real exam question style and difficulty. Includes detailed explanations with documentation links. Supports practice mode and exam mode. Worth the price if you want high-fidelity practice. |
| **Whizlabs AZ-104 Practice Tests** | [PAID ~$20-30] | 400+ questions across multiple tests | **Good** — Large question bank at a reasonable price. Questions are generally well-written. Some questions are easier than the real exam. Good for building breadth of knowledge. |
| **Tutorials Dojo AZ-104 Practice Exams** | [PAID ~$15] | 300+ questions | **Good** — Tutorials Dojo is well-known for AWS practice tests and has expanded to Azure. Questions are scenario-based and well-explained. Solid value for the price. |
| **Scott Duffy Udemy Practice Tests** | [PAID ~$15 on sale, often bundled with course] | 200+ questions | **Good** — Aligned with his course content. Good for validating what you learned from his course. |
| **ExamTopics AZ-104** | [FREE / PAID for full access] | 500+ questions | **Use with caution** — Large community-contributed question bank. Some answers are incorrect or outdated. Always verify answers against official documentation. The free tier shows limited questions; full access requires a subscription. Useful for exposure to question variety, but do not rely on it as your sole practice source. |

> **Practice Exam Strategy:**
> 1. Start with the **Microsoft Official Practice Assessment** (free) to establish your baseline
> 2. Use **MeasureUp** or **Whizlabs** for deep practice across all domains
> 3. Return to the **Microsoft Official Practice Assessment** in the final week to validate readiness
> 4. Target: consistently score **85%+** on practice exams before scheduling the real exam (passing score is 700/1000, but practice tests are calibrated differently)

---

## Books

| Book | Author(s) | Edition / Year | Cost | Notes |
|------|-----------|---------------|------|-------|
| **Exam Ref AZ-104 Microsoft Azure Administrator** | Harshul Patel | 2nd Edition, 2024 | [PAID ~$35-45] | Official Microsoft Press exam reference. Covers all objectives. Dense and reference-style — better as a supplement to a course than a standalone study guide. Make sure you get the 2nd edition or later. |
| **Learn Azure Administration** | Kamil Mrzyglod | 2nd Edition, 2024 (Packt) | [PAID ~$35-40] | Practical, task-oriented guide. Good hands-on exercises. Covers Azure administration broadly, well-aligned with AZ-104. |
| **Microsoft Azure Administrator Exam Guide (AZ-104)** | Viktor Holik | 2023 (Packt) | [PAID ~$30-40] | Covers all exam domains with practice questions at the end of each chapter. Good conceptual explanations. |

> **Note on books:** Azure changes frequently. Any book older than 18 months may have outdated screenshots, service names, or feature descriptions. Always cross-reference with current Microsoft documentation. Books are best used as a structured reading companion to video courses and hands-on labs — not as a primary study resource.

---

## Community Resources

### YouTube Channels

| Channel | Content | Quality |
|---------|---------|---------|
| **John Savill's Technical Training** | Deep-dive Azure whiteboard sessions, AZ-104 study cram, Azure Master Class | **Excellent** — The best Azure YouTube channel, period. His whiteboard explanations are uniquely effective. |
| **Adam Marczak - Azure for Everyone** | Animated Azure explainer videos, AZ-104 topic coverage | **Excellent** — Short, clear animated videos that break down Azure concepts. Great for visual learners. |
| **Travis Roberts** | Azure administration tutorials, AZ-104 prep | **Good** — Practical, demo-heavy content focused on daily Azure admin tasks. |
| **Thomas Maurer** | Azure hybrid cloud, Azure Stack, AZ-104 tips | **Good** — Former Microsoft Cloud Advocate. Strong on hybrid and infrastructure topics. |
| **CloudSkills.io (Tim Warner)** | Azure certification prep, study tips | **Good** — Experienced MCT with practical certification advice. |

### Reddit & Forums

| Community | What You Will Find |
|-----------|--------------------|
| **r/AzureCertification** | Exam experiences, study plans, resource recommendations, pass/fail reports. The most active community for Azure cert prep. Search for "AZ-104" to find recent posts. |
| **r/Azure** | General Azure discussion, architecture questions, troubleshooting. Broader than cert-specific, but useful for deepening understanding. |
| **Microsoft Tech Community** | Official Microsoft community with Azure product team participation. Azure Blog posts, Q&A forums, product announcements. |
| **Microsoft Q&A (learn.microsoft.com/answers)** | Official Q&A platform. Ask technical Azure questions and get answers from Microsoft engineers and MVPs. |

### Discord Servers & Study Groups

| Community | Notes |
|-----------|-------|
| **Cloud Study Network Discord** | Active Discord for cloud certification study groups. AZ-104 channels with study partners and Q&A. |
| **John Savill's Discord** | Community around his YouTube content. Active Azure discussion and exam prep channels. |
| **Azure Study Groups (Microsoft Learn)** | Microsoft occasionally organizes virtual study groups for popular certifications. Check the Microsoft Learn blog and Events page. |

### GitHub Repositories

| Repository | Description |
|------------|-------------|
| **MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator** | Official Microsoft lab exercises for the AZ-104T00 course. Step-by-step lab instructions you can follow with your own Azure subscription. **Highly recommended.** |
| **rithinch/AZ-104-Study-Guide** | Community study notes organized by exam domain. |
| **AzureMentor/AZ-104-Microsoft-Azure-Administrator** | Study notes and resource links organized by objective. |

---

## Recommended Study Approach

### How to Combine These Resources Effectively

```mermaid
flowchart TD
    Start{{"Your Azure\nExperience?"}} -->|"New to\nAzure"| N1["Microsoft Learn\nPrerequisites Path\n(1 week)"]
    Start -->|"Some Azure\nExperience"| E1["Skim Learn Paths\n+ Video Course\n(1-2 weeks)"]
    Start -->|"Daily Azure\nAdministrator"| X1["Review Exam Domains\n+ Practice Assessment\n(2-3 days)"]

    N1 --> N2["Video Course +\nAll Learn Paths\n(3-4 weeks)"]
    N2 --> N3["Hands-On Labs\n(GitHub + Own Sub)\n(1-2 weeks)"]
    N3 --> Common["Practice Exams +\nWeak Area Review\n(1-2 weeks)"]

    E1 --> E2["Hands-On Labs +\nTargeted Practice\n(1-2 weeks)"]
    E2 --> Common

    X1 --> X2["Practice Exams +\nFill Gaps\n(1 week)"]
    X2 --> Final

    Common --> Final["Final Review +\nMS Practice Assessment\n(3-5 days)"]
    Final --> Exam(("AZ-104\nEXAM"))

    style Start fill:#9b59b6,color:#fff
    style Exam fill:#2ecc71,color:#fff,stroke-width:3px
    style N1 fill:#3498db,color:#fff
    style E1 fill:#f39c12,color:#fff
    style X1 fill:#e74c3c,color:#fff
```

### By Learning Style

| If You Learn Best By... | Prioritize These Resources |
|------------------------|---------------------------|
| **Watching & listening** | John Savill (YouTube), Scott Duffy (Udemy), Adam Marczak (YouTube) |
| **Reading** | Microsoft Learn paths, Microsoft Docs, Exam Ref book |
| **Doing (hands-on)** | Microsoft Learn Sandbox, Azure free account labs, MicrosoftLearning GitHub labs |
| **Testing yourself** | Microsoft Practice Assessment, MeasureUp, Whizlabs practice tests |
| **Discussing with others** | r/AzureCertification, Discord study groups, Microsoft Tech Community |

### If You Are Short on Time (2-3 Weeks)

1. **Week 1:** Watch John Savill's AZ-104 Study Cram [FREE] while taking notes. Complete the Microsoft Official Practice Assessment [FREE] to identify weak domains.
2. **Week 2:** Focus hands-on labs on your weakest 2-3 domains using Microsoft Learn Sandbox [FREE] and the MicrosoftLearning GitHub labs [FREE]. Take 1-2 full practice exams (MeasureUp or Whizlabs).
3. **Week 3 (or final days):** Review missed practice exam questions. Re-take the Microsoft Practice Assessment. Study any remaining weak areas using Microsoft Docs.

### If You Have More Time (6-8 Weeks)

1. **Weeks 1-2:** Complete all Microsoft Learn paths for AZ-104 [FREE]
2. **Weeks 3-4:** Work through a video course (John Savill or Scott Duffy) + hands-on labs in your own Azure subscription
3. **Weeks 5-6:** Complete MicrosoftLearning GitHub labs. Start practice exams.
4. **Weeks 7-8:** Intensive practice exam rotation. Review weak areas. Final pass through Microsoft Practice Assessment.

---

## Free vs Paid Summary

| Need | Free Option | Paid Option |
|------|-------------|-------------|
| **Learning Azure** | Microsoft Learn paths, John Savill (YouTube) | Scott Duffy (Udemy ~$15), Pluralsight/ACG (subscription) |
| **Hands-on practice** | Microsoft Learn Sandbox, Azure Free Account ($200 credit) | Cloud Academy labs (~$39/mo), A Cloud Guru sandbox (~$35/mo) |
| **Practice exams** | Microsoft Official Practice Assessment | MeasureUp (~$99), Whizlabs (~$25), Tutorials Dojo (~$15) |
| **Reference material** | Microsoft Docs (docs.microsoft.com) | Exam Ref book (~$40) |
| **Community support** | r/AzureCertification, Discord, Microsoft Q&A | N/A |

> **Bottom Line:** You can prepare for AZ-104 entirely for free using Microsoft Learn paths + John Savill's YouTube playlist + Microsoft Practice Assessment + Azure Free Account. If you add one paid resource, make it **Scott Duffy's Udemy course (~$15 on sale)** or **MeasureUp practice tests (~$99)**. Total minimum investment: **$0 (free path)** or **$15-115 (optimal paid supplements)** plus the **exam fee ($165 USD)**.
