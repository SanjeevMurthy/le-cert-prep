# KCSA Study Guide Overview

Comprehensive preparation guide for the **Kubernetes and Cloud Native Security Associate (KCSA)** exam — a foundational certification that validates knowledge of security concepts across the Kubernetes and cloud native ecosystem.

---

## Exam Quick Facts

| Detail | Value |
|--------|-------|
| **Full Name** | Kubernetes and Cloud Native Security Associate (KCSA) |
| **Issuing Body** | Cloud Native Computing Foundation (CNCF) / Linux Foundation |
| **Format** | Multiple-choice questions (MCQ) — no hands-on CLI tasks |
| **Number of Questions** | ~60 |
| **Duration** | 90 minutes |
| **Passing Score** | 75% |
| **Cost** | $250 USD (includes 1 free retake) |
| **Prerequisites** | None (officially), but basic Kubernetes knowledge strongly recommended |
| **Validity** | 2 years |
| **Proctoring** | Online via PSI Secure Browser |
| **Kubernetes Version** | Current stable (as of exam date) |

> **Key Distinction:** The KCSA is a knowledge-based exam (multiple choice), not a performance-based exam (hands-on CLI). You do NOT need to execute commands or write YAML. You need to understand security concepts, know which tools solve which problems, and recognize correct architectural decisions.

---

## Exam Domains & Weights

```mermaid
pie title KCSA Exam Domain Weights
    "Cloud Native Security (14%)" : 14
    "Cluster Component Security (22%)" : 22
    "Security Fundamentals (22%)" : 22
    "Threat Model (16%)" : 16
    "Platform Security (16%)" : 16
    "Compliance & Frameworks (10%)" : 10
```

| # | Domain | Weight | Key Focus Areas |
|---|--------|--------|-----------------|
| 1 | **Overview of Cloud Native Security** | 14% | 4Cs model, supply chain security, image scanning, signing, SBOMs, cloud native principles |
| 2 | **Kubernetes Cluster Component Security** | 22% | API server auth/authz, etcd encryption, kubelet security, container runtime, control plane hardening |
| 3 | **Kubernetes Security Fundamentals** | 22% | RBAC, Pod Security Standards/Admission, Network Policies, Secrets management, SecurityContext, Service Accounts |
| 4 | **Kubernetes Threat Model** | 16% | STRIDE, MITRE ATT&CK for containers, attack vectors, persistence techniques, lateral movement |
| 5 | **Platform Security** | 16% | Service mesh, admission controllers (OPA/Gatekeeper, Kyverno), image signing (Cosign/Notary), runtime security (Falco), vulnerability scanning (Trivy) |
| 6 | **Compliance and Security Frameworks** | 10% | CIS Benchmarks, NIST frameworks, SOC 2, PCI DSS, GDPR implications |

> **Study Priority:** Domains 2 and 3 carry the most weight (22% each = 44% combined). Invest the most time there. Domains 4 and 5 (16% each = 32% combined) are the next tier. Domain 1 and 6 (14% + 10% = 24% combined) have the lightest weight, but Domain 6 (Compliance) can be tricky because it tests frameworks most engineers rarely encounter.

---

## Prerequisites — What You Actually Need

### Official Prerequisites
None. The KCSA has no official prerequisites. Anyone can register and take the exam.

### Practical Prerequisites (Strongly Recommended)

You will struggle with this exam if you go in cold. Before starting KCSA study, you should be comfortable with:

| Area | Minimum Knowledge |
|------|-------------------|
| **Kubernetes Basics** | Pods, Deployments, Services, Namespaces, ConfigMaps, Secrets — what they are and how they relate |
| **Kubernetes Architecture** | Control plane components (API server, etcd, scheduler, controller manager), kubelet, kube-proxy |
| **Networking Basics** | How pod-to-pod communication works, Services, Ingress, DNS in Kubernetes |
| **Linux Fundamentals** | File permissions, processes, basic networking, what a container runtime is |
| **Security Basics** | Authentication vs authorization, TLS, encryption at rest vs in transit |

### Recommended Prior Certification
The **KCNA (Kubernetes and Cloud Native Associate)** is the ideal stepping stone. If you have passed KCNA, you already have the Kubernetes architectural knowledge the KCSA assumes. If you have passed CKA or CKAD, you are more than prepared for the prerequisite knowledge.

---

## Study Timelines

### 2-Week Plan (Experienced — passed KCNA/CKA or solid K8s background)

```mermaid
flowchart LR
    W1["Week 1\nDomains 1-4\n+ Concept Review"] --> W2["Week 2\nDomains 5-6\n+ Mock Exams\n+ Final Review"]
    W2 --> Exam(("KCSA\nExam"))

    style W1 fill:#3498db,color:#fff
    style W2 fill:#f39c12,color:#fff
    style Exam fill:#2ecc71,color:#fff,stroke-width:3px
```

| Day | Focus |
|-----|-------|
| 1 | Overview of Cloud Native Security: 4Cs model, supply chain concepts, image scanning principles |
| 2 | Cluster Component Security Part 1: API server authentication, authorization mechanisms |
| 3 | Cluster Component Security Part 2: etcd encryption, kubelet security, container runtime security |
| 4 | Security Fundamentals Part 1: RBAC deep dive, Service Accounts, Secrets management |
| 5 | Security Fundamentals Part 2: Pod Security Standards/Admission, Network Policies, SecurityContext |
| 6 | Kubernetes Threat Model: STRIDE, MITRE ATT&CK for containers, common attack vectors |
| 7 | Platform Security: Admission controllers, OPA/Gatekeeper, Kyverno, service mesh concepts |
| 8 | Platform Security continued + Compliance: CIS Benchmarks, NIST, SOC 2 |
| 9 | Practice Questions (03) — all 40 questions with review |
| 10 | Mock Exam 1 (04) — timed 90-minute simulation |
| 11 | Review Mock 1 weak areas + read Probable Questions (08) |
| 12 | Mock Exam 2 (05) — timed 90-minute simulation |
| 13 | Tips & Tricks (06) + Common Mistakes (07) |
| 14 | Final review of weak domains + quick pass through all key frameworks |

### 4-Week Plan (Moderate — basic K8s knowledge, limited security experience)

| Week | Focus |
|------|-------|
| 1 | **Foundations:** Cloud Native Security overview (4Cs), Kubernetes architecture refresher, API server internals, etcd security |
| 2 | **Core Security:** RBAC, Pod Security Standards, Network Policies, Secrets management, SecurityContext, Service Accounts |
| 3 | **Advanced Topics:** Threat modeling (STRIDE, MITRE ATT&CK), Platform Security (OPA, Falco, Trivy, service mesh), Compliance frameworks |
| 4 | **Practice & Review:** All practice questions, both mock exams (timed), Tips & Tricks, Common Mistakes, Probable Questions, weak area review |

### 8-Week Plan (New to Security — minimal K8s and security experience)

| Week | Focus |
|------|-------|
| 1 | **Kubernetes Refresher:** Architecture, core objects, how the control plane works, basic networking |
| 2 | **Security Foundations:** Authentication vs authorization, TLS basics, encryption concepts, Linux security model |
| 3 | **Cloud Native Security (Domain 1):** 4Cs model, supply chain security, image scanning, SBOMs, image signing concepts |
| 4 | **Cluster Component Security (Domain 2):** API server deep dive, etcd, kubelet, container runtimes, control plane hardening |
| 5 | **Security Fundamentals (Domain 3):** RBAC, PSS/PSA, Network Policies, Secrets, SecurityContext, Service Accounts |
| 6 | **Threat Model + Platform Security (Domains 4-5):** STRIDE, MITRE ATT&CK, admission controllers, Falco, Trivy, service mesh |
| 7 | **Compliance (Domain 6) + Practice:** CIS Benchmarks, NIST, SOC 2, PCI DSS, GDPR + practice questions |
| 8 | **Exam Prep:** Both mock exams (timed), Tips & Tricks, Common Mistakes, Probable Questions, final review |

---

## How to Use This Study Guide

### Reading Order

```mermaid
flowchart TD
    Start["00 Study Guide\nOverview\n(you are here)"] --> Topics["01 Exam Topics\nDeep Dive"]
    Topics --> Resources["02 Study\nResources"]
    Resources --> Practice["03 Practice\nQuestions\n(40 MCQs)"]
    Practice --> Mock1["04 Mock\nExam 1\n(60 MCQs)"]
    Mock1 --> Mock2["05 Mock\nExam 2\n(60 MCQs)"]
    Mock2 --> Tips["06 Tips\n& Tricks"]
    Tips --> Mistakes["07 Common\nMistakes"]
    Mistakes --> Probable["08 Probable\nQuestions"]
    Probable --> ExamDay["09 Exam Day\n& Post-Exam"]

    style Start fill:#3498db,color:#fff
    style Practice fill:#f39c12,color:#fff
    style Mock1 fill:#e74c3c,color:#fff
    style Mock2 fill:#e74c3c,color:#fff
    style ExamDay fill:#2ecc71,color:#fff
```

1. **Start here** (00) — understand the exam structure and plan your timeline
2. **Deep dive** (01) — study each domain in detail with key concepts and sample questions
3. **Resources** (02) — choose your courses, practice platforms, and study materials
4. **Practice** (03) — work through 40 domain-weighted MCQs with full explanations
5. **Mock exams** (04-05) — simulate the real exam under timed conditions (60 questions, 90 minutes)
6. **Tips** (06) — learn MCQ-specific strategies and security concept memory aids
7. **Mistakes** (07) — avoid the top 15 candidate pitfalls
8. **Probable questions** (08) — study questions reported by recent candidates
9. **Exam day** (09) — prepare for check-in, execution, and post-exam steps

---

## Registration & Logistics

### How to Register
1. Go to [training.linuxfoundation.org/certification/kubernetes-and-cloud-native-security-associate-kcsa](https://training.linuxfoundation.org/certification/kubernetes-and-cloud-native-security-associate-kcsa/)
2. Create or log in to your Linux Foundation account
3. Purchase the exam ($250 USD)
4. Schedule your exam through PSI
5. Download and test the PSI Secure Browser before exam day

### What's Included
- 1 exam attempt
- 1 free retake (within 1 year of purchase)

### Bundle Options
- **KCSA + KCNA bundle** may be available at a discount
- **KCSA + Security Training (LFS260)** bundle sometimes offered
- Check the Linux Foundation training site for current promotions

### Exam Environment
- PSI Secure Browser locks down your computer
- Webcam and microphone required throughout
- No access to external resources during the exam
- No terminal, no CLI, no kubernetes.io — this is a closed-book MCQ exam
- Government photo ID required (name must match registration exactly)

---

## KCSA in the CNCF Certification Path

```mermaid
flowchart LR
    KCNA["KCNA\n(Cloud Native\nAssociate)"] --> KCSA["KCSA\n(Security\nAssociate)"]
    KCSA --> CKS["CKS\n(Security\nSpecialist)"]

    KCNA -.->|"recommended\nbut not required"| KCSA
    KCSA -.->|"knowledge builds\ntoward CKS"| CKS
    CKA["CKA\n(Administrator)"] -->|"required\nprerequisite"| CKS

    style KCNA fill:#3498db,color:#fff
    style KCSA fill:#f39c12,color:#fff
    style CKS fill:#e74c3c,color:#fff
    style CKA fill:#9b59b6,color:#fff
```

### The Security Track

| Certification | Level | Format | Prerequisite | Focus |
|--------------|-------|--------|--------------|-------|
| **KCNA** | Associate | MCQ (60 Qs, 90 min) | None | Kubernetes and cloud native fundamentals |
| **KCSA** | Associate | MCQ (60 Qs, 90 min) | None (KCNA recommended) | Kubernetes and cloud native security concepts |
| **CKS** | Specialist | Hands-on CLI (15-20 tasks, 2 hrs) | CKA required | Kubernetes security implementation and operations |

### Path to Kubestronaut

The **Kubestronaut** title requires passing all five CNCF Kubernetes certifications:

```mermaid
flowchart TD
    K["Kubestronaut\nTitle"]
    KCNA2["KCNA"] --> K
    KCSA2["KCSA"] --> K
    CKA2["CKA"] --> K
    CKAD2["CKAD"] --> K
    CKS2["CKS"] --> K

    style K fill:#2ecc71,color:#fff,stroke-width:3px
```

All five must be active simultaneously: KCNA, KCSA, CKA, CKAD, CKS.

### KCSA vs CKS

| Aspect | KCSA | CKS |
|--------|------|-----|
| **Level** | Associate (knowledge-based) | Specialist (hands-on) |
| **Format** | ~60 MCQ | 15-20 CLI tasks |
| **Duration** | 90 minutes | 2 hours |
| **Passing** | 75% | 67% |
| **Cost** | $250 | $445 |
| **Tests** | Understanding of security concepts | Ability to implement security configurations |
| **Prerequisite** | None | CKA |
| **Open Book** | No | Yes (kubernetes.io) |
| **Difficulty** | Moderate | Hard |

> **Strategic Note:** If your goal is CKS, studying for KCSA first gives you a solid conceptual foundation. The KCSA covers the "what and why" of Kubernetes security; the CKS tests the "how." Many concepts overlap — RBAC, Pod Security Standards, Network Policies, Falco, Trivy — but CKS requires you to implement them via CLI under time pressure.

---

> **Bottom Line:** The KCSA is a knowledge-based security certification that validates your understanding of Kubernetes and cloud native security concepts. At 75% passing with 60 MCQs, you need to get at least 45 questions correct. The exam rewards breadth across all 6 domains and conceptual depth in the top-weighted areas (Cluster Component Security and Security Fundamentals). If you understand the security "why" behind Kubernetes design decisions, you will pass.
