# CKAD Study Guide Overview

## Certified Kubernetes Application Developer (CKAD)

The CKAD certification demonstrates your ability to design, build, configure, and expose cloud-native applications for Kubernetes. It is a **performance-based exam** — you solve real tasks on a live Kubernetes cluster using only the command line. There are no multiple-choice questions.

---

## Exam Quick Facts

| Detail | Value |
|--------|-------|
| **Certification Body** | Cloud Native Computing Foundation (CNCF) / Linux Foundation |
| **Format** | Performance-based, 15-20 hands-on tasks |
| **Duration** | 2 hours |
| **Passing Score** | 66% |
| **Kubernetes Version** | v1.35 |
| **Cost** | $445 USD (includes 1 free retake + 2 Killer.sh simulator sessions) |
| **Validity** | 2 years from date of passing |
| **Proctoring** | Online via PSI Secure Browser |
| **Allowed Resources** | kubernetes.io/docs, kubernetes.io/blog, github.com/kubernetes during exam |
| **Prerequisites** | None (but hands-on K8s experience strongly recommended) |

---

## Exam Domains & Weights

```mermaid
pie title CKAD Exam Domain Weights
    "Config & Security" : 25
    "Design & Build" : 20
    "Deployment" : 20
    "Networking" : 20
    "Observability" : 15
```

| # | Domain | Weight | Key Topics |
|---|--------|--------|------------|
| 1 | **Application Environment, Configuration and Security** | 25% | ConfigMaps, Secrets, ServiceAccounts, SecurityContexts, ResourceRequirements, RBAC |
| 2 | **Application Design and Build** | 20% | Pod design, multi-container patterns, Jobs/CronJobs, init containers, volumes, building images |
| 3 | **Application Deployment** | 20% | Deployments, rolling updates/rollbacks, scaling, Helm basics, blue-green/canary strategies |
| 4 | **Services and Networking** | 20% | Services (ClusterIP, NodePort, LoadBalancer), Ingress, NetworkPolicies, DNS |
| 5 | **Application Observability and Maintenance** | 15% | Probes (liveness, readiness, startup), logging, debugging, monitoring, resource usage |

---

## Study Timelines

### 8-Week Plan (Relaxed — 1-2 hrs/day)

| Week | Focus | Activities |
|------|-------|------------|
| 1 | Foundations | K8s architecture review, kubectl basics, set up local cluster (minikube/kind) |
| 2 | Domain 1 (Config & Security) | ConfigMaps, Secrets, ServiceAccounts, SecurityContexts |
| 3 | Domain 1 continued + Domain 2 (Design & Build) | RBAC, ResourceRequirements, Pod design, multi-container pods |
| 4 | Domain 2 continued | Jobs, CronJobs, init containers, volumes, Dockerfile basics |
| 5 | Domain 3 (Deployment) | Deployments, rolling updates, rollbacks, scaling, Helm |
| 6 | Domain 4 (Networking) | Services, Ingress, NetworkPolicies, CoreDNS |
| 7 | Domain 5 (Observability) | Probes, logging, debugging, `kubectl top` |
| 8 | Review & Mock Exams | Killer.sh sessions, mock exams, weak-area drills, exam-day prep |

### 4-Week Plan (Focused — 2-3 hrs/day)

| Week | Focus | Activities |
|------|-------|------------|
| 1 | Domains 1 & 2 | Config, Security, Pod design, Jobs, multi-container patterns |
| 2 | Domains 3 & 4 | Deployments, scaling, Helm, Services, Ingress, NetworkPolicies |
| 3 | Domain 5 + Full Review | Observability, probes, debugging, revisit all domains |
| 4 | Mock Exams & Drill | Killer.sh x2, practice questions, alias setup, exam-day prep |

### 2-Week Plan (Intensive — 4-6 hrs/day)

| Week | Focus | Activities |
|------|-------|------------|
| 1 | All 5 Domains | Rapid coverage of all topics, hands-on labs for each domain daily |
| 2 | Practice & Polish | Mock exams daily, Killer.sh sessions, weak-area deep dives, speed drills |

> **Recommendation:** The 4-week plan works for most people with prior Kubernetes experience. If you're new to K8s, use the 8-week plan and supplement with a structured course (see `02_Study_Resources.md`).

---

## Registration & Logistics

### How to Register

1. Go to [training.linuxfoundation.org/certification/certified-kubernetes-application-developer-ckad](https://training.linuxfoundation.org/certification/certified-kubernetes-application-developer-ckad/)
2. Create a Linux Foundation account (or log in)
3. Purchase the CKAD exam ($445)
4. Schedule your exam through the PSI portal (link provided after purchase)
5. You have **1 year from purchase** to schedule and take the exam

### What's Included

- 1 exam attempt
- 1 free retake (if you fail the first attempt)
- 2 Killer.sh simulator sessions (each valid for 36 hours once activated)

### Exam Environment

- **Browser**: PSI Secure Browser (must be installed beforehand)
- **OS**: Linux terminal environment provided
- **Allowed**: One additional browser tab for kubernetes.io docs
- **Not Allowed**: Notes, second monitors, other applications, other people in room
- **Clipboard**: Copy/paste works between docs tab and terminal
- **Webcam + Mic**: Required throughout the exam
- **ID**: Government-issued photo ID required

### Exam Interface

- Terminal with access to one or more Kubernetes clusters
- Tasks specify which cluster/context to use (always switch context first!)
- Built-in notepad available (but most candidates find it unnecessary)
- Flag questions to revisit later
- No partial scoring — each task is scored independently

---

## How to Use These Study Materials

| File | Purpose |
|------|---------|
| `00_Study_Guide_Overview.md` | You are here — start here for orientation |
| `01_Exam_Topics_Deep_Dive.md` | Deep dive into each domain's topics, tricky areas, and sample scenarios |
| `02_Study_Resources.md` | Courses, labs, documentation, and community resources |
| `03_Practice_Questions.md` | 40-50 scenario-based practice tasks with full solutions |
| `04_Mock_Exam_1.md` | 16-task timed mock exam (standard difficulty) |
| `05_Mock_Exam_2.md` | 16-task timed mock exam (harder difficulty) |
| `06_Tips_and_Tricks.md` | Time-saving techniques, aliases, imperative commands |
| `07_Common_Mistakes.md` | Top 15 mistakes candidates make and how to avoid them |
| `08_Probable_Questions.md` | 20-30 likely exam questions sourced from candidate reports |
| `09_Exam_Day_and_Post_Exam.md` | Check-in process, during-exam strategy, post-exam steps |

### Suggested Study Flow

```mermaid
flowchart TD
    A["1. Read Overview (00)"] --> B["2. Exam Topics Deep Dive (01)"]
    B --> C["3. Set Up Study Resources (02)"]
    C --> D["4. Practice Questions by Domain (03)"]
    D --> E["5. Tips & Tricks (06)"]
    E --> F["6. Common Mistakes (07)"]
    F --> G["7. Mock Exam 1 (04) — 2hr timed"]
    G --> H["8. Probable Questions (08)"]
    H --> I["9. Mock Exam 2 (05) — aim 80%+"]
    I --> J["10. Exam Day Guide (09)"]
    J --> K(("EXAM DAY"))

    style A fill:#4a9eff,color:#fff
    style K fill:#2ecc71,color:#fff,stroke-width:3px
```

---

## Key Competencies Tested

The CKAD tests your ability to:

- **Create and configure Pods** with specific requirements (resource limits, security contexts, volumes)
- **Use imperative commands** efficiently (`kubectl run`, `kubectl create`, `kubectl expose`)
- **Edit existing resources** with `kubectl edit` or `kubectl patch`
- **Debug failing applications** by reading logs, events, and describe output
- **Configure networking** with Services, Ingress controllers, and NetworkPolicies
- **Manage application lifecycle** through Deployments, rolling updates, and rollbacks
- **Work with configuration data** via ConfigMaps and Secrets
- **Set up observability** with liveness/readiness probes and logging

> **Critical Insight:** Speed matters. You have roughly 6-8 minutes per task. Master imperative `kubectl` commands — they're 3-5x faster than writing YAML from scratch.
