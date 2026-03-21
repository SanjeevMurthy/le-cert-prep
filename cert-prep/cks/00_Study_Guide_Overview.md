# CKS Study Guide Overview

Comprehensive preparation guide for the **Certified Kubernetes Security Specialist (CKS)** exam — the most advanced Kubernetes certification, focused on securing containerized workloads and Kubernetes platforms.

---

## Exam Quick Facts

| Detail | Value |
|--------|-------|
| **Full Name** | Certified Kubernetes Security Specialist (CKS) |
| **Issuing Body** | Cloud Native Computing Foundation (CNCF) / Linux Foundation |
| **Format** | Performance-based (hands-on CLI — no multiple choice) |
| **Duration** | 2 hours |
| **Number of Tasks** | 15–20 |
| **Passing Score** | 67% |
| **Kubernetes Version** | v1.34 (as of 2026) |
| **Cost** | $445 USD (includes 1 free retake + 2 Killer.sh sessions) |
| **Prerequisite** | Must have passed CKA (does NOT need to be active — achieved at any point). CKA is required to obtain CKS, but maintaining an active CKA is no longer required for CKS renewal (as of 2025). |
| **Validity** | 2 years |
| **Last Major Overhaul** | October 15, 2024 |
| **Proctoring** | Online via PSI Secure Browser |

> **Important Change (2025):** Your CKA certification no longer needs to be active to take the CKS. As long as you have achieved CKA at any point (Achieved, Renewed, or Expired), you qualify. Additionally, maintaining an active CKA is no longer required for CKS renewal — your CKS renews independently.

---

## Exam Domains & Weights

```mermaid
pie title CKS Exam Domain Weights
    "Cluster Setup (15%)" : 15
    "Cluster Hardening (15%)" : 15
    "System Hardening (10%)" : 10
    "Minimize Microservice Vulnerabilities (20%)" : 20
    "Supply Chain Security (20%)" : 20
    "Monitoring, Logging & Runtime Security (20%)" : 20
```

| # | Domain | Weight | Key 2026 Focus Areas |
|---|--------|--------|---------------------|
| 1 | **Cluster Setup** | 15% | Ingress TLS, protecting node metadata, network policies, verifying binary integrity |
| 2 | **Cluster Hardening** | 15% | RBAC best practices, secure service accounts, CIS benchmarks, API server hardening |
| 3 | **System Hardening** | 10% | Minimize host OS footprint, kernel hardening (AppArmor, seccomp), limit node access |
| 4 | **Minimize Microservice Vulnerabilities** | 20% | Pod Security Admission (PSA/PSS), secrets management, Cilium pod-to-pod encryption, container isolation |
| 5 | **Supply Chain Security** | 20% | Image scanning (Trivy), SBOMs, image signing (cosign), static analysis (kube-linter, Kubesec, kubescape), minimize base images |
| 6 | **Monitoring, Logging & Runtime Security** | 20% | Falco runtime detection, audit logging, behavioral analytics, incident response |

---

## What Changed in the 2024/2025 Overhaul

The CKS exam received a **major curriculum overhaul on October 15, 2024** and continued evolving through 2025. If you studied CKS before this date, significant content has changed.

### Removed
- **PodSecurityPolicy (PSP)** — removed from Kubernetes in v1.25, no longer tested

### Added / Expanded
- **Pod Security Admission (PSA)** — namespace-level labels with `enforce`, `audit`, `warn` modes
- **Pod Security Standards (PSS)** — `privileged`, `baseline`, `restricted` levels
- **Supply Chain Security** — SBOMs (CycloneDX/SPDX), VEX data, image signing with cosign
- **Static Analysis Tools** — kube-linter, Kubesec, kubescape, kube-score for YAML/image scanning
- **Cilium** — pod-to-pod encryption via WireGuard, network policies
- **Falco** — runtime threat detection, custom rule writing
- **TLS at Ingress** — explicit configuration and certificate management
- **Workload Identity Hardening** — projected service-account tokens

### Unchanged
- 6 domain structure (same domains, deeper content)
- 2-hour performance-based format with 15-20 tasks
- PSI Secure Browser proctoring
- Access to kubernetes.io/docs during exam

---

## Key Tools You Must Know

| Tool | Purpose | Domain |
|------|---------|--------|
| **kube-bench** | CIS Kubernetes benchmark checks | Cluster Hardening |
| **Trivy** | Image vulnerability scanning, SBOM generation | Supply Chain |
| **Falco** | Runtime threat detection via syscall monitoring | Runtime Security |
| **AppArmor** | Kernel-level mandatory access control profiles | System Hardening |
| **seccomp** | Syscall filtering for containers | System Hardening |
| **Cilium** | CNI with pod-to-pod encryption (WireGuard) | Microservice Vulns |
| **cosign** | Container image signing and verification | Supply Chain |
| **kube-linter** | Static analysis for Kubernetes YAML | Supply Chain |
| **Kubesec** | Risk scoring for Kubernetes resource definitions | Supply Chain |
| **kubescape** | Kubernetes security posture scanning | Supply Chain |
| **kube-score** | YAML best-practice analysis | Supply Chain |
| **OPA/Gatekeeper** | Policy enforcement via admission controllers | Cluster Hardening |
| **kubectl** | Core Kubernetes CLI | All domains |

---

## Study Timelines

### 2-Week Plan (Experienced — strong CKA + K8s security background)

```mermaid
flowchart LR
    W1["Week 1\nDomains 1-3\n+ Tools Setup"] --> W2["Week 2\nDomains 4-6\n+ Mock Exams\n+ Killer.sh"]
    W2 --> Exam(("CKS\nExam"))

    style W1 fill:#3498db,color:#fff
    style W2 fill:#f39c12,color:#fff
    style Exam fill:#2ecc71,color:#fff,stroke-width:3px
```

| Day | Focus |
|-----|-------|
| 1-2 | Cluster Setup & Hardening: network policies, RBAC, CIS benchmarks |
| 3-4 | System Hardening: AppArmor, seccomp, host OS minimization |
| 5-6 | Microservice Vulnerabilities: PSA/PSS, Cilium, secrets management |
| 7-8 | Supply Chain: Trivy, SBOMs, cosign, kube-linter |
| 9-10 | Runtime Security: Falco, audit logging, behavioral analytics |
| 11 | Mock Exam 1 + review weak areas |
| 12 | Killer.sh Session 1 (timed) |
| 13 | Review Killer.sh solutions + practice weak areas |
| 14 | Killer.sh Session 2 + final review |

### 4-Week Plan (Moderate — passed CKA, limited security experience)

| Week | Focus |
|------|-------|
| 1 | Cluster Setup + Cluster Hardening (RBAC, network policies, CIS benchmarks, API server security) |
| 2 | System Hardening + Minimize Microservice Vulnerabilities (AppArmor, seccomp, PSA/PSS, Cilium, secrets) |
| 3 | Supply Chain Security + Runtime Security (Trivy, SBOMs, cosign, Falco, audit logging) |
| 4 | Practice questions, Mock Exams 1 & 2, Killer.sh sessions, weak area review |

### 8-Week Plan (New to Security — recently passed CKA, minimal security experience)

| Week | Focus |
|------|-------|
| 1 | Linux security fundamentals: file permissions, users/groups, namespaces, cgroups |
| 2 | Kubernetes security concepts: RBAC deep dive, service accounts, admission controllers |
| 3 | Cluster Setup & Hardening: network policies, CIS benchmarks, kube-bench, API server flags |
| 4 | System Hardening: AppArmor profiles, seccomp profiles, host OS minimization |
| 5 | Microservice Vulnerabilities: PSA/PSS hands-on, Cilium setup, secrets encryption at rest |
| 6 | Supply Chain: Trivy scanning, SBOM generation, image signing, static analysis tools |
| 7 | Runtime Security: Falco installation, custom rules, audit logging, incident response |
| 8 | Mock Exams, Killer.sh sessions, practice questions, final review |

---

## How to Use This Study Guide

### Reading Order

```mermaid
flowchart TD
    Start["00 Study Guide\nOverview\n(you are here)"] --> Topics["01 Exam Topics\nDeep Dive"]
    Topics --> Resources["02 Study\nResources"]
    Resources --> Practice["03 Practice\nQuestions\n(40-50 tasks)"]
    Practice --> Mock1["04 Mock\nExam 1"]
    Mock1 --> Mock2["05 Mock\nExam 2"]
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
2. **Deep dive** (01) — study each domain in detail
3. **Resources** (02) — choose your courses, labs, and practice environments
4. **Practice** (03) — work through 40-50 scenario-based tasks
5. **Mock exams** (04-05) — simulate the real exam under timed conditions
6. **Tips** (06) — learn exam shortcuts and tool-specific fast patterns
7. **Mistakes** (07) — avoid the top 15 candidate pitfalls
8. **Probable questions** (08) — study questions reported by recent candidates
9. **Exam day** (09) — prepare for check-in, execution, and post-exam

---

## Registration & Logistics

### How to Register
1. Go to [training.linuxfoundation.org/certification/certified-kubernetes-security-specialist](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/)
2. Create or log in to your Linux Foundation account
3. Purchase the exam ($445 USD)
4. Verify your CKA achievement is on record (does not need to be active)
5. Schedule your exam through PSI
6. Download and test the PSI Secure Browser

### What's Included
- 1 exam attempt
- 1 free retake (within 1 year)
- 2 Killer.sh simulator sessions (36 hours each)

### Bundle Option
- **CKA + CKS bundle** often available at a discount
- If you need CKA first, the bundle is the most cost-effective path

### Exam Environment
- Linux-based terminal (Ubuntu)
- `kubectl`, `helm`, `vim`, `nano`, standard Linux tools pre-installed
- One browser tab for kubernetes.io/docs
- Falco, Trivy, and other security tools available as specified per task
- No internet access except kubernetes.io

---

## CKS vs CKA vs CKAD

| Aspect | CKAD | CKA | CKS |
|--------|------|-----|-----|
| **Focus** | App development | Cluster administration | Kubernetes security |
| **Prerequisite** | None | None | CKA (any status) |
| **Difficulty** | Moderate | Hard | Hardest |
| **Duration** | 2 hours | 2 hours | 2 hours |
| **Passing Score** | 66% | 66% | 67% |
| **Key Topics** | Pods, deployments, services, networking | etcd, kubeadm, networking, storage, troubleshooting | RBAC, PSA/PSS, Falco, Trivy, AppArmor, Cilium |

```mermaid
flowchart LR
    CKAD["CKAD\n(App Developer)"] --> CKA["CKA\n(Administrator)"]
    CKA --> CKS["CKS\n(Security Specialist)"]
    CKA -->|"required\nprerequisite"| CKS

    style CKAD fill:#3498db,color:#fff
    style CKA fill:#f39c12,color:#fff
    style CKS fill:#e74c3c,color:#fff
```

---

> **Bottom Line:** The CKS is the hardest Kubernetes certification. It tests real-world security skills with hands-on CLI tasks — no multiple choice. The 2024 overhaul removed PSP and added modern tools (PSA/PSS, Cilium, Falco, SBOMs, cosign). If you approach it with structured preparation and tool fluency, the 67% passing bar is very achievable.
