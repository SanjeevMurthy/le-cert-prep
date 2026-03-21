# CKS Study Resources

A curated collection of courses, labs, documentation, and community resources for CKS preparation.

---

## Courses

### Paid Courses

| Course | Platform | Cost | Notes |
|--------|----------|------|-------|
| **CKS with Practice Tests** (Mumshad Mannambeth) | KodeKloud/Udemy | ~$15 (sale) | Most recommended CKS course; built-in labs with auto-grading |
| **Kubernetes CKS** (Kim Wuestkamp) | Udemy | ~$15 (sale) | Created by Killer.sh founder; exam-focused approach |
| **Certified Kubernetes Security Specialist 2026** | Udemy | ~$15 (sale) | Updated for 2026; covers latest CKS curriculum changes |
| **CKS 2026 Mock Exams** | Udemy | ~$15 (sale) | Dedicated mock exam course; good for timed practice |
| **CKS Prep Course** (LFS260) | Linux Foundation | $299 (or bundled with exam) | Official course; comprehensive but expensive |
| **Kubernetes Security** | A Cloud Guru | Subscription | Good conceptual coverage, fewer hands-on labs |
| **Kubernetes Security (CKS)** | Pluralsight | Subscription | Solid for conceptual understanding of security topics |

> **Top Pick:** Mumshad Mannambeth's **CKS with Practice Tests** on KodeKloud/Udemy is the most recommended course. The built-in labs closely match exam scenarios, especially for Falco, Trivy, AppArmor, and RBAC tasks.

### Free Resources

| Resource | URL | Notes |
|----------|-----|-------|
| **Kubernetes Security Docs** | kubernetes.io/docs/concepts/security/ | Official security concepts documentation |
| **Kubernetes Security Best Practices** | kubernetes.io/docs/tasks/administer-cluster/securing-a-cluster/ | Official hardening guide |
| **Falco Documentation** | falco.org/docs | Complete Falco reference for rule writing |
| **Trivy Documentation** | aquasecurity.github.io/trivy | Trivy usage, SBOM generation, scanning options |
| **Kubesec Documentation** | kubesec.io | Security risk analysis for Kubernetes resources |
| **Cilium Documentation** | docs.cilium.io | Network policies and encryption |
| **Killercoda CKS Scenarios** | killercoda.com | Free browser-based CKS practice scenarios; hands-on lab platform |
| **CKS Exercises (walidshaari)** | github.com/walidshaari/Certified-Kubernetes-Security-Specialist | Community-maintained CKS exercise collection |

---

## Hands-On Labs & Practice Environments

### Lab Platforms

| Platform | Cost | Description |
|----------|------|-------------|
| **Killer.sh** | Included with exam purchase (2 sessions) | Most realistic CKS simulator; harder than real exam; 36-hour access per session |
| **KodeKloud Labs** | Included with course (~$15) | Auto-graded labs for each CKS topic; most popular for structured practice |
| **Killercoda** | Free | Browser-based scenarios from Killer.sh creators; CKS-specific tracks |
| **Play with Kubernetes** | Free | Browser-based K8s cluster; limited session time |

### Local Cluster Setup

For CKS practice, you need a cluster with security tools installed:

| Tool | Setup | Notes |
|------|-------|-------|
| **kubeadm cluster** | 2+ VMs (Vagrant, VirtualBox, or cloud VMs) | Best for CKS — matches exam environment with static pod manifests |
| **kind** | `brew install kind && kind create cluster` | Good for NetworkPolicy/RBAC practice; limited for system-level tasks |
| **minikube** | `brew install minikube && minikube start` | Single-node; limited for multi-node security scenarios |

> **Recommendation:** For CKS, a **kubeadm-based cluster** (2+ VMs) is ideal because it gives you access to API server manifests, etcd, and node-level configurations — just like the exam. Save your 2 **Killer.sh** sessions for the last 1-2 weeks.

### Killer.sh Strategy

Your exam purchase includes 2 Killer.sh sessions. Each activates for 36 hours:

1. **Session 1** (1-2 weeks before exam): Take it cold. Time yourself at 2 hours. Review all solutions during the remaining 34 hours. Note which domains need more work.
2. **Session 2** (2-3 days before exam): Final validation. Focus on speed and weak areas from Session 1. Killer.sh is intentionally harder than the real exam — if you score 60%+ on Killer.sh, you're well-prepared.

---

## Official Documentation (Accessible During Exam)

These are the **only** resources accessible during the exam:

| Resource | URL | What to Use It For |
|----------|-----|-----------------------|
| **Kubernetes Docs** | kubernetes.io/docs | API references, YAML examples, security concepts |
| **Kubernetes Blog** | kubernetes.io/blog | Release notes, feature announcements |
| **Kubernetes GitHub** | github.com/kubernetes | Source code, examples |

### Key Documentation Pages to Bookmark in Your Mind

Pre-exam, familiarize yourself with the location of these pages:

| Topic | Documentation Page |
|-------|-------------------|
| **Network Policies** | kubernetes.io/docs/concepts/services-networking/network-policies/ |
| **Pod Security Standards** | kubernetes.io/docs/concepts/security/pod-security-standards/ |
| **Pod Security Admission** | kubernetes.io/docs/concepts/security/pod-security-admission/ |
| **RBAC** | kubernetes.io/docs/reference/access-authn-authz/rbac/ |
| **Admission Controllers** | kubernetes.io/docs/reference/access-authn-authz/admission-controllers/ |
| **Audit Logging** | kubernetes.io/docs/tasks/debug/debug-cluster/audit/ |
| **Encryption at Rest** | kubernetes.io/docs/tasks/administer-cluster/encrypt-data/ |
| **SecurityContext** | kubernetes.io/docs/tasks/configure-pod-container/security-context/ |
| **AppArmor** | kubernetes.io/docs/tutorials/security/apparmor/ |
| **Seccomp** | kubernetes.io/docs/tutorials/security/seccomp/ |
| **Secrets** | kubernetes.io/docs/concepts/configuration/secret/ |
| **Ingress TLS** | kubernetes.io/docs/concepts/services-networking/ingress/#tls |

> **Important:** Falco docs (falco.org) and Trivy docs (aquasecurity.github.io) are **NOT accessible** during the exam. Memorize key Falco rule syntax and Trivy commands before exam day.

---

## Security-Specific Tools Documentation

Study these **before** the exam (not accessible during exam):

| Tool | Docs URL | What to Memorize |
|------|----------|-----------------|
| **Falco** | falco.org/docs | Rule syntax (condition, output, priority), default rules file location, reload method |
| **Trivy** | aquasecurity.github.io/trivy | `trivy image`, severity flags, SBOM output formats |
| **Cilium** | docs.cilium.io | Network policy syntax, encryption status commands |
| **cosign** | docs.sigstore.dev/cosign | Sign/verify commands, key generation |
| **kube-bench** | github.com/aquasecurity/kube-bench | Run commands, target selection |
| **Kubesec** | kubesec.io | Risk scoring for K8s resource YAMLs, key security checks |
| **kube-linter** | github.com/stackrox/kube-linter | Lint commands, common checks |
| **AppArmor** | ubuntu.com/security/apparmor | Profile loading, aa-status, enforcement modes |
| **OPA/Gatekeeper** | open-policy-agent.github.io/gatekeeper | ConstraintTemplate, Constraint resources |

---

## Community Resources

### Blogs & Articles

| Resource | Value |
|----------|-------|
| **DevOpsDynamo CKS Guide** (Medium) | Detailed exam prep with time management patterns, CIS fix workflows, Falco/Trivy fast patterns |
| **DevOpsDynamo "New CKS Exam: What's Changed"** (Medium) | Comprehensive breakdown of the 2024/2025 overhaul: PSA/PSS, SBOMs, Cilium, Falco |
| **DevOpsCube CKS Guide** (devopscube.com) | Study guide with tips, resources, and tool walkthroughs |
| **Master Kubernetes Security with CKS Sample Questions (2026)** (Certimaan) | CKS sample questions updated for 2026 |
| **walidshaari CKS Exercises** (GitHub) | Community-maintained exercises organized by domain |
| **Candidate Experience Reports** (Reddit/Medium) | Search "CKS 2026" for recent experiences |

### Reddit & Forums

| Forum | Notes |
|-------|-------|
| **r/kubernetes** | General K8s discussion, CKS exam experiences |
| **Kubernetes Slack** (#cks-exam-prep) | Questions and study group discussions |
| **CNCF Slack** | Certification-related channels |
| **KodeKloud Community** | Course-specific Q&A |

### Candidate Experience Reports

Reading recent candidate experiences is invaluable:
- Focus on posts from the last 6 months (exam content evolves with each K8s version update)
- Search Reddit, Medium, and dev.to for "CKS 2026"
- Pay attention to: reported topic frequency, tool-specific gotchas, time pressure experiences
- Note differences between Killer.sh and the real exam (Killer.sh is harder)

---

## Recommended Study Order

```mermaid
flowchart TD
    Start{{"Your Security\nExperience?"}} -->|"New to K8s\nSecurity"| N1["CKS Course +\nAll Labs\n(3-4 weeks)"]
    Start -->|"Some Security\nExperience"| E1["CKS Course / Skim\n+ Focused Labs\n(1-2 weeks)"]
    Start -->|"Strong Security\nBackground"| X1["Review Domains\n+ Tool Practice\n(3-5 days)"]

    N1 --> N2["GitHub Exercises\n(1 week)"]
    N2 --> Common["Practice Questions\n+ Tool Drills\n(1 week)"]

    E1 --> E2["GitHub Exercises +\nPractice Questions\n(1 week)"]
    E2 --> Common

    X1 --> X2["Mock Exams +\nTool Speed Drills\n(3-4 days)"]
    X2 --> Final

    Common --> Final["Mock Exams +\nKiller.sh\n(1 week)"]
    Final --> Exam(("CKS\nEXAM"))

    style Start fill:#9b59b6,color:#fff
    style Exam fill:#2ecc71,color:#fff,stroke-width:3px
    style N1 fill:#3498db,color:#fff
    style E1 fill:#f39c12,color:#fff
    style X1 fill:#e74c3c,color:#fff
```

### If You're New to Kubernetes Security

1. KodeKloud CKS course + all labs (3-4 weeks)
2. CKS exercises from GitHub repos (1 week)
3. Practice questions from this guide (1 week)
4. Mock exams + Killer.sh sessions (1 week)

### If You Have Some Security Experience

1. KodeKloud CKS course or skim Udemy (1-2 weeks)
2. GitHub exercises + practice questions (1 week)
3. Mock exams + Killer.sh sessions (1 week)

### If You Have Strong Security Background

1. Review all 6 exam domains and identify gaps (3-5 days)
2. Practice with exam-specific tools: Falco, Trivy, kube-bench (2-3 days)
3. Mock exams + Killer.sh sessions (3-4 days)

---

## Free vs Paid Summary

| Need | Free Option | Paid Option |
|------|-------------|-------------|
| **Learning CKS** | Kubernetes.io docs, Killercoda scenarios | KodeKloud course (~$15) |
| **Practice labs** | Killercoda, kubeadm cluster on VMs | KodeKloud labs (with course), Killer.sh (with exam) |
| **Practice exams** | This study guide, GitHub exercises | Killer.sh (included with exam purchase) |
| **Exam simulator** | This guide's mock exams | Killer.sh (most realistic) |
| **Community support** | Reddit, K8s Slack | KodeKloud community |

> **Bottom Line:** The minimum investment for CKS prep is the exam fee ($445, which includes Killer.sh) plus the KodeKloud CKS course (~$15 on sale). Total: ~$460. A kubeadm cluster on free-tier cloud VMs or local VMs adds practice value at no cost.
