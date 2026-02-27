# CKAD Study Resources

A curated collection of courses, labs, documentation, and community resources for CKAD preparation.

---

## Courses

### Paid Courses

| Course | Platform | Cost | Notes |
|--------|----------|------|-------|
| **Kubernetes for the Absolute Beginners** | KodeKloud/Udemy | ~$15 (sale) | Best for K8s beginners; covers fundamentals with hands-on labs |
| **CKAD with Tests** (Mumshad Mannambeth) | KodeKloud/Udemy | ~$15 (sale) | Gold standard for CKAD prep; includes built-in lab environment |
| **Kubernetes Certified Application Developer (CKAD)** | A Cloud Guru | Subscription | Good content, less interactive than KodeKloud |
| **CKAD Prep Course** | Linux Foundation (LFD259) | $299 (or bundled with exam) | Official course; comprehensive but expensive |
| **Kubernetes Deep Dive** | Pluralsight | Subscription | Good for conceptual understanding |

> **Top Pick:** Mumshad Mannambeth's **CKAD with Tests** on KodeKloud is the most recommended course across candidate reports. The built-in practice labs with auto-grading closely match the exam experience.

### Free Courses & Tutorials

| Resource | URL | Notes |
|----------|-----|-------|
| **Kubernetes Basics** (official) | kubernetes.io/docs/tutorials/kubernetes-basics/ | Interactive browser-based tutorial |
| **Introduction to Kubernetes** | edx.org (LinuxFoundation) | Free audit option available |
| **Kubernetes the Hard Way** (Kelsey Hightower) | github.com/kelseyhightower/kubernetes-the-hard-way | Deep understanding of K8s internals (overkill for CKAD, great for learning) |
| **TechWorld with Nana** | YouTube | Excellent free K8s overview videos |
| **KodeKloud Free Labs** | kodekloud.com | Some free labs available for basic topics |

---

## Hands-On Labs & Practice Environments

### Lab Platforms

| Platform | Cost | Description |
|----------|------|-------------|
| **Killer.sh** | Included with exam purchase (2 sessions) | Most exam-realistic simulator; harder than real exam; 36-hour access per session |
| **KodeKloud Labs** | Included with course (~$15) | Built-in labs for each topic; auto-graded; most popular for structured practice |
| **Killercoda** | Free | Browser-based K8s scenarios; maintained by Killer.sh creators |
| **Play with Kubernetes** | Free | Browser-based K8s cluster; limited session time |

### Local Cluster Setup

| Tool | Best For | Setup |
|------|----------|-------|
| **minikube** | Single-node local cluster | `brew install minikube && minikube start` |
| **kind** (Kubernetes in Docker) | Multi-node local testing | `brew install kind && kind create cluster` |
| **k3s** | Lightweight K8s | Rancher's lightweight K8s distribution |
| **Docker Desktop** | macOS/Windows users | Enable Kubernetes in Docker Desktop settings |

> **Recommendation:** Use **minikube** or **kind** for daily practice. Save your 2 **Killer.sh** sessions for the last 1-2 weeks before the exam — they're the closest thing to the real exam.

### Killer.sh Strategy

Your exam purchase includes 2 Killer.sh sessions. Each activates for 36 hours. Use them wisely:

1. **Session 1** (1-2 weeks before exam): Take it cold. Time yourself at 2 hours. Review all solutions afterward during the remaining 34 hours.
2. **Session 2** (2-3 days before exam): Final validation. Focus on speed and areas you struggled with in Session 1.

---

## Official Documentation

These are the only resources accessible during the exam:

| Resource | URL | What to Use It For |
|----------|-----|--------------------|
| **Kubernetes Docs** | kubernetes.io/docs | API references, concept explanations, YAML examples |
| **Kubernetes Blog** | kubernetes.io/blog | Release notes, feature announcements |
| **Kubernetes GitHub** | github.com/kubernetes | Source code, examples, issues |

### Key Documentation Pages to Bookmark

Pre-exam, familiarize yourself with the location of these pages (you can access them during the exam):

- **kubectl Cheat Sheet**: kubernetes.io/docs/reference/kubectl/cheatsheet/
- **Pod spec**: kubernetes.io/docs/concepts/workloads/pods/
- **Deployments**: kubernetes.io/docs/concepts/workloads/controllers/deployment/
- **Services**: kubernetes.io/docs/concepts/services-networking/service/
- **Ingress**: kubernetes.io/docs/concepts/services-networking/ingress/
- **NetworkPolicies**: kubernetes.io/docs/concepts/services-networking/network-policies/
- **ConfigMaps**: kubernetes.io/docs/concepts/configuration/configmap/
- **Secrets**: kubernetes.io/docs/concepts/configuration/secret/
- **Probes**: kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- **RBAC**: kubernetes.io/docs/reference/access-authn-authz/rbac/
- **Jobs**: kubernetes.io/docs/concepts/workloads/controllers/job/
- **CronJobs**: kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/
- **SecurityContext**: kubernetes.io/docs/tasks/configure-pod-container/security-context/
- **PersistentVolumes**: kubernetes.io/docs/concepts/storage/persistent-volumes/
- **Helm docs**: helm.sh/docs (NOT accessible during exam — learn Helm commands beforehand)

> **Important:** Helm documentation (helm.sh) is NOT accessible during the exam. Memorize key Helm commands before exam day.

---

## Community Resources

### Blogs & Articles

| Resource | URL | Value |
|----------|-----|-------|
| **DevOpsCube CKAD Guide** | devopscube.com/ckad-exam-study-guide/ | Comprehensive study guide with tips and resources |
| **CKAD Exercises (dgkanatsios)** | github.com/dgkanatsios/CKAD-exercises | Community-maintained practice exercises organized by domain |
| **Lucassha CKAD Resources** | github.com/lucassha/CKAD-resources | Curated list of study materials |
| **jamesbuckett CKAD Tips** | github.com/jamesbuckett/ckad-tips | kubectl shortcuts and exam tips |

### Reddit & Forums

| Forum | Subreddit/URL | Notes |
|-------|---------------|-------|
| **r/kubernetes** | reddit.com/r/kubernetes | General K8s discussion, exam experiences |
| **Kubernetes Slack** | kubernetes.slack.com | #ckad-prep channel for questions |
| **CNCF Slack** | cloud-native.slack.com | Certification-related channels |
| **KodeKloud Community** | community.kodekloud.com | Course-specific Q&A |

### Candidate Experience Reports

Reading other candidates' experiences is invaluable:

- Focus on posts from the last 6 months (exam content evolves)
- Search Reddit, Medium, and dev.to for "CKAD 2025" or "CKAD 2026"
- Pay attention to reported topic frequency and difficulty assessments
- Note PSI browser tips and exam environment gotchas

---

## Study Tools

### kubectl Productivity

| Tool | Purpose |
|------|---------|
| **kubectl aliases** | Speed up common commands (see `06_Tips_and_Tricks.md`) |
| **kubectl autocompletion** | Tab completion for resources, flags, names |
| **kubectx + kubens** | Fast context and namespace switching |
| **k9s** | Terminal-based K8s dashboard (not available in exam, but great for learning) |
| **stern** | Multi-pod/container log tailing (not in exam) |

### YAML Productivity

| Technique | Command |
|-----------|---------|
| Generate pod YAML | `kubectl run nginx --image=nginx --dry-run=client -o yaml` |
| Generate deployment YAML | `kubectl create deployment nginx --image=nginx --dry-run=client -o yaml` |
| Generate service YAML | `kubectl expose pod nginx --port=80 --dry-run=client -o yaml` |
| Generate job YAML | `kubectl create job test --image=busybox --dry-run=client -o yaml` |
| Generate cronjob YAML | `kubectl create cronjob test --image=busybox --schedule="*/5 * * * *" --dry-run=client -o yaml` |

---

## Recommended Study Order

```mermaid
flowchart TD
    Start{"Your K8s\nExperience?"} -->|New| N1["KodeKloud Beginners\n(1 week)"]
    Start -->|Some| E1["CKAD Course / Skim\n(1 week)"]
    Start -->|Expert| X1["Review Domains\n(1-2 days)"]

    N1 --> N2["CKAD Course + Labs\n(2-3 weeks)"]
    N2 --> N3["GitHub Exercises\n(1 week)"]
    N3 --> Common["Practice Questions\n(1 week)"]

    E1 --> E2["GitHub Exercises +\nPractice Questions\n(1 week)"]
    E2 --> Common

    X1 --> X2["Practice + Mock Exams\n(3-4 days)"]
    X2 --> Final

    Common --> Final["Mock Exams +\nKiller.sh\n(1 week)"]
    Final --> Exam(("EXAM"))

    style Start fill:#9b59b6,color:#fff
    style Exam fill:#2ecc71,color:#fff,stroke-width:3px
    style N1 fill:#3498db,color:#fff
    style E1 fill:#f39c12,color:#fff
    style X1 fill:#e74c3c,color:#fff
```

### If You're New to Kubernetes

1. KodeKloud "Kubernetes for Absolute Beginners" (1 week)
2. KodeKloud "CKAD with Tests" course + labs (2-3 weeks)
3. CKAD-exercises on GitHub (1 week)
4. Practice questions from this guide (1 week)
5. Mock exams (this guide) + Killer.sh (1 week)

### If You Have Kubernetes Experience

1. KodeKloud "CKAD with Tests" or skim Udemy course (1 week)
2. CKAD-exercises on GitHub + practice questions (1 week)
3. Mock exams (this guide) + Killer.sh (1 week)

### If You're Very Experienced

1. Review exam domains and identify gaps (1-2 days)
2. Practice questions + mock exams (3-4 days)
3. Killer.sh sessions (2-3 days)

---

## Free vs Paid Summary

| Need | Free Option | Paid Option |
|------|-------------|-------------|
| **Learning K8s** | Kubernetes.io tutorials, YouTube (Nana) | KodeKloud course (~$15) |
| **Practice labs** | Killercoda, Play with K8s, minikube | KodeKloud labs (with course), Killer.sh (with exam) |
| **Practice exams** | This study guide, GitHub exercises | Killer.sh (included with exam purchase) |
| **Exam simulator** | This guide's mock exams | Killer.sh (most realistic) |
| **Community support** | Reddit, K8s Slack | KodeKloud community |

> **Bottom Line:** The minimum investment for effective CKAD prep is the exam fee ($445, which includes Killer.sh) plus the KodeKloud/Udemy CKAD course (~$15 on sale). Total: ~$460.
