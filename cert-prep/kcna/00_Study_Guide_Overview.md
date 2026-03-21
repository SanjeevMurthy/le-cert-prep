# KCNA Study Guide Overview

## Certification Details

| Field | Detail |
|---|---|
| **Full Name** | Kubernetes and Cloud Native Associate (KCNA) |
| **Issuing Body** | Cloud Native Computing Foundation (CNCF) / The Linux Foundation |
| **Exam Code** | KCNA |
| **Current Version** | As of 2025 curriculum |
| **Cost** | $250 USD (includes one free retake) |
| **Validity** | 2 years from date of passing |
| **Prerequisites** | None (entry-level certification) |

---

## Exam Format

| Aspect | Detail |
|---|---|
| **Number of Questions** | ~60 multiple-choice questions |
| **Duration** | 90 minutes |
| **Passing Score** | 75% (approximately 45 out of 60 correct) |
| **Delivery** | Online proctored via PSI Secure Browser |
| **Question Type** | Multiple-choice only (single correct answer) |
| **Open Book?** | No — no external resources allowed during the exam |
| **Language** | English (other languages may be available) |
| **Retake Policy** | One free retake included with purchase |

---

## Domain Weights

| # | Domain | Weight | Approx. Questions |
|---|---|---|---|
| 1 | Kubernetes Fundamentals | 44% | ~26 questions |
| 2 | Container Orchestration | 28% | ~17 questions |
| 3 | Cloud Native Application Delivery | 16% | ~10 questions |
| 4 | Cloud Native Architecture | 12% | ~7 questions |

**Key Insight:** Kubernetes Fundamentals alone accounts for nearly half the exam. If you master Domain 1, you are already close to passing. However, you cannot safely ignore any domain — a weak showing in Domains 3 and 4 can still sink you if your Domain 1 score is borderline.

---

## Prerequisites — Practical Recommendations

While the KCNA has **no official prerequisites**, you will struggle without baseline knowledge. Here is what you should realistically have before studying:

### Minimum Recommended Background
- **Linux CLI basics:** navigating directories, reading files, understanding processes, basic shell commands (`ls`, `cd`, `cat`, `grep`, `ps`)
- **Networking fundamentals:** IP addresses, ports, DNS resolution, HTTP/HTTPS, TCP/UDP — you do not need to be a network engineer, but you must understand what a port is and how DNS works
- **Containers at a conceptual level:** understanding what a container is (process isolation, not a VM), basic awareness of Docker
- **YAML syntax:** the exam does not require you to write YAML, but you must be able to read it fluently since many questions reference manifests

### Nice to Have (Not Required)
- Experience deploying an application on Kubernetes (even a local minikube cluster)
- Familiarity with at least one cloud provider (AWS, GCP, Azure)
- Understanding of CI/CD concepts

### If You Have Zero Background
If you are completely new to containers and Kubernetes, add 2 weeks of foundational learning before starting this guide. Recommended starting points:
- Docker Getting Started tutorial (free, 2-3 hours)
- "Kubernetes Explained" video by TechWorld with Nana (free, 1 hour)
- Linux command-line basics on any free platform (2-4 hours)

---

## Study Timelines

### 2-Week Intensive Plan (For Experienced Practitioners)
**Who this is for:** You already work with Kubernetes regularly and need to fill knowledge gaps and practice exam format.

| Week | Focus | Hours/Day |
|---|---|---|
| Week 1 | Read 01_Exam_Topics_Deep_Dive.md thoroughly. Take Mock Exam 1 as a diagnostic. Study 07_Common_Mistakes.md. | 2-3 hours |
| Week 2 | Work through 03_Practice_Questions.md. Take Mock Exam 2. Review weak domains. Read 06_Tips_and_Tricks.md. | 2-3 hours |

**Total time:** ~30-40 hours

### 4-Week Standard Plan (Recommended for Most Candidates)
**Who this is for:** You have some container/cloud experience but have not worked deeply with Kubernetes.

| Week | Focus | Hours/Day |
|---|---|---|
| Week 1 | Kubernetes Fundamentals deep dive (Domain 1). Set up a local cluster with minikube or kind. Deploy pods, services, deployments. | 1.5-2 hours |
| Week 2 | Container Orchestration (Domain 2). Study container runtimes, scheduling, scaling. Practice with 03_Practice_Questions.md (Domains 1-2). | 1.5-2 hours |
| Week 3 | Cloud Native App Delivery and Architecture (Domains 3-4). Helm, GitOps, microservices, serverless. Take Mock Exam 1. | 1.5-2 hours |
| Week 4 | Review weak areas. Take Mock Exam 2. Read 06_Tips_and_Tricks.md and 07_Common_Mistakes.md. Final review. | 1.5-2 hours |

**Total time:** ~50-60 hours

### 8-Week Comfortable Plan (For Complete Beginners)
**Who this is for:** You are new to cloud native technologies and want a thorough, low-pressure preparation.

| Week | Focus | Hours/Day |
|---|---|---|
| Week 1 | Linux basics, networking fundamentals, what containers are. Install Docker and run your first container. | 1 hour |
| Week 2 | Docker deep dive: images, containers, Dockerfiles, registries. Understand container runtimes. | 1 hour |
| Week 3 | Kubernetes concepts: pods, nodes, clusters, control plane, kubelet. Set up minikube. | 1 hour |
| Week 4 | Kubernetes workloads: Deployments, ReplicaSets, Services, Namespaces. Hands-on with kubectl. | 1 hour |
| Week 5 | Kubernetes networking, storage, RBAC, ConfigMaps, Secrets. Complete Domain 1 study. | 1 hour |
| Week 6 | Container Orchestration (Domain 2) and Cloud Native App Delivery (Domain 3). Take practice questions. | 1 hour |
| Week 7 | Cloud Native Architecture (Domain 4). Take Mock Exam 1. Study mistakes and weak areas. | 1.5 hours |
| Week 8 | Take Mock Exam 2. Review 06_Tips_and_Tricks.md and 07_Common_Mistakes.md. Final review of all domains. | 1.5 hours |

**Total time:** ~60-75 hours

---

## How to Use This Study Guide

### Recommended Reading Order

1. **Start here** — `00_Study_Guide_Overview.md` (this file). Understand the exam structure and plan your timeline.
2. **Core study** — `01_Exam_Topics_Deep_Dive.md`. This is the meat of your preparation. Read it domain by domain, not all at once.
3. **Gather resources** — `02_Study_Resources.md`. Pick one primary course and one lab environment. Do not try to consume everything listed.
4. **Practice questions** — `03_Practice_Questions.md`. Work through these after completing each domain in the deep dive. Do not look at answers before attempting.
5. **Mock Exam 1** — `04_Mock_Exam_1.md`. Take this as a timed, closed-book simulation. Score yourself honestly.
6. **Review mistakes** — `07_Common_Mistakes.md`. Read this after your first mock exam to identify patterns in your errors.
7. **Mock Exam 2** — `05_Mock_Exam_2.md`. Take this 3-5 days before your real exam. This one is harder — if you score 75%+, you are ready.
8. **Final prep** — `06_Tips_and_Tricks.md`. Read the day before your exam for test-taking strategies.
9. **Exam day** — `09_Exam_Day_and_Post_Exam.md`. Review the morning of your exam for logistics and mindset.

### Important Principles
- **Do not skip the explanations.** The explanations for wrong answers teach you more than the correct answers do.
- **Track your weak domains.** After every practice set, note which domain your mistakes cluster in. Spend extra time there.
- **Active recall beats passive reading.** After reading a section, close the file and try to list the key concepts from memory. If you cannot, re-read.
- **Hands-on is optional but powerful.** The KCNA is conceptual (no performance-based labs), but candidates who have deployed even one application on Kubernetes score significantly higher.

---

## Registration

1. **Create a Linux Foundation account:** [https://trainingportal.linuxfoundation.org/](https://trainingportal.linuxfoundation.org/)
2. **Purchase the KCNA exam:** [https://training.linuxfoundation.org/certification/kubernetes-cloud-native-associate/](https://training.linuxfoundation.org/certification/kubernetes-cloud-native-associate/)
3. **Schedule your exam:** After purchase, you can schedule through the PSI portal. You have 12 months from purchase to take the exam.
4. **Check system requirements:** PSI Secure Browser requires a webcam, microphone, and stable internet. See `09_Exam_Day_and_Post_Exam.md` for full details.

**Discount tip:** The Linux Foundation frequently offers bundle deals (KCNA + training course) and seasonal discounts (Black Friday, CyberMonday, KubeCon promotions) that can reduce cost by 30-50%. Check before paying full price.

---

## What This Certification Proves

The KCNA validates that you understand:
- How Kubernetes works at a conceptual and architectural level
- The cloud native ecosystem and CNCF landscape
- Container orchestration principles
- Cloud native application delivery practices (CI/CD, GitOps, Helm)
- Cloud native architecture patterns (microservices, serverless)

**What it does NOT prove:** That you can administer a production Kubernetes cluster. For that, pursue CKA (Certified Kubernetes Administrator) after passing KCNA.

**Career value:** The KCNA is an entry-level certification but carries weight because it is issued by the CNCF — the governing body of the Kubernetes project itself. It signals foundational competence and is a stepping stone to CKA, CKAD, and CKS.
