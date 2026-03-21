# KCSA Study Resources

A curated collection of courses, labs, documentation, books, and community resources for KCSA preparation. Each resource includes coverage details, quality assessment, and estimated time commitment.

---

## Courses

### Paid Courses

| Course | Platform | Cost | Coverage | Quality | Time Estimate |
|--------|----------|------|----------|---------|---------------|
| **KCSA with Practice Tests** (Mumshad Mannambeth) | KodeKloud/Udemy | ~$15 (sale) | All 6 domains, hands-on labs, practice exams | Excellent — most recommended KCSA course | 15-20 hours |
| **Kubernetes and Cloud Native Security Associate (KCSA)** | KodeKloud | ~$20/mo subscription | Full KCSA curriculum with browser-based labs | Excellent — interactive labs for every topic | 15-20 hours |
| **KCSA Certification Prep** | Udemy | ~$15 (sale) | All domains with focus on conceptual understanding | Good — solid for exam-focused study | 10-15 hours |
| **Kubernetes Security Essentials (LFS260)** | Linux Foundation | $299 (or bundled with exam) | Comprehensive security coverage, goes beyond KCSA scope | Good — official but may be overkill for KCSA alone | 30-40 hours |
| **Kubernetes Security** | A Cloud Guru | Subscription (~$35/mo) | Security concepts, some hands-on | Good — strong conceptual coverage, fewer KCSA-specific labs | 10-15 hours |
| **Cloud Native Security** | Pluralsight | Subscription (~$30/mo) | Cloud native security fundamentals | Decent — good for Domain 1 and Domain 6 specifically | 8-12 hours |

> **Top Pick:** Mumshad Mannambeth's **KCSA** course on KodeKloud/Udemy is the most recommended for KCSA preparation. The built-in labs and practice exams closely align with the exam objectives. Wait for a Udemy sale to get it for ~$15.

### Free Resources

| Resource | URL | Coverage | Quality | Time Estimate |
|----------|-----|----------|---------|---------------|
| **Kubernetes Security Documentation** | kubernetes.io/docs/concepts/security/ | RBAC, PSA/PSS, Network Policies, Secrets, SecurityContext | Essential — official reference | 5-8 hours reading |
| **Kubernetes Hardening Guide** | kubernetes.io/docs/tasks/administer-cluster/securing-a-cluster/ | Cluster hardening best practices | Essential — covers Domain 2 thoroughly | 2-3 hours |
| **CNCF KCSA Exam Curriculum** | github.com/cncf/curriculum | Official exam domain breakdown and topic list | Essential — the source of truth for what's tested | 1 hour |
| **DevOpsCube KCSA Study Guide** | devopscube.com/kcsa-exam-study-guide/ | All 6 domains with concept explanations | Good — free, comprehensive overview | 4-6 hours |
| **Falco Documentation** | falco.org/docs | Runtime security, rule writing, architecture | Good — essential for Platform Security domain | 2-3 hours |
| **Trivy Documentation** | aquasecurity.github.io/trivy | Vulnerability scanning, SBOM generation | Good — covers key Platform Security tool | 2-3 hours |
| **OPA/Gatekeeper Documentation** | open-policy-agent.github.io/gatekeeper/ | Policy engine, ConstraintTemplates | Good — covers admission controller concepts | 2-3 hours |
| **Kyverno Documentation** | kyverno.io/docs | Kubernetes-native policy engine | Good — alternative to OPA/Gatekeeper | 2-3 hours |
| **Killercoda KCSA Scenarios** | killercoda.com | Browser-based security scenarios | Good — free hands-on practice | 5-10 hours |
| **Sigstore/Cosign Documentation** | docs.sigstore.dev | Image signing, keyless signing, verification | Good — covers supply chain security tools | 1-2 hours |

---

## Practice Exam Platforms

| Platform | Cost | Description | Recommendation |
|----------|------|-------------|----------------|
| **KodeKloud KCSA Practice Exams** | Included with course (~$15) | Multiple mock exams with explanations | Best value — closest to real exam format |
| **Official KCSA Practice Exam** | Included with registration | Linux Foundation's sample questions | Must-do — understand official question style |
| **Killercoda** | Free | Browser-based security scenarios with guided exercises | Good for conceptual reinforcement |
| **VMExam KCSA Practice Questions** | Free (limited) | Sample MCQs for KCSA | Decent for quick knowledge checks |

> **Recommendation:** Complete the official practice exam (included with registration) first to calibrate your baseline. Then use KodeKloud's practice exams for structured drilling. Supplement with Killercoda scenarios for conceptual understanding.

---

## Books

| Book | Author(s) | Publisher | Cost | Coverage | KCSA Relevance |
|------|-----------|----------|------|----------|----------------|
| **Kubernetes Security and Observability** | Brendan Creane, Amit Gupta | O'Reilly | ~$50 (or O'Reilly subscription) | Network security, runtime security, observability, compliance | High — covers Domains 2, 3, 5, and 6 |
| **Hacking Kubernetes** | Andrew Martin, Michael Hausenblas | O'Reilly | ~$50 (or O'Reilly subscription) | Threat modeling, attack vectors, defense strategies | High — excellent for Domain 4 (Threat Model) |
| **Container Security** | Liz Rice | O'Reilly | ~$45 (or O'Reilly subscription) | Container fundamentals, Linux security, image security, runtime security | High — foundational for Domains 1 and 5 |
| **Kubernetes Up and Running** (3rd ed.) | Brendan Burns et al. | O'Reilly | ~$50 (or O'Reilly subscription) | Kubernetes fundamentals with security chapter | Medium — useful if you need K8s background |
| **Cloud Native Security** | Chris Binnie, Rory McCune | Wiley | ~$45 | Cloud native security architecture, compliance | Medium — good for Domains 1 and 6 |

> **Top Picks for KCSA:** If you buy one book, get **Hacking Kubernetes** — it covers the threat modeling domain that most courses rush through. If you buy two, add **Kubernetes Security and Observability** for the cluster security and compliance domains. An O'Reilly subscription gives access to all of these.

---

## Official Documentation to Study

These are the most important official documentation pages for KCSA preparation:

### Kubernetes.io (kubernetes.io/docs)

| Page | Domain Coverage |
|------|----------------|
| Concepts > Security > Overview | Domains 1, 3 |
| Concepts > Security > Pod Security Standards | Domain 3 |
| Concepts > Security > RBAC | Domain 3 |
| Concepts > Security > Service Accounts | Domain 3 |
| Concepts > Security > Secrets | Domain 3 |
| Concepts > Services, Load Balancing > Network Policies | Domain 3 |
| Tasks > Administer a Cluster > Securing a Cluster | Domain 2 |
| Tasks > Administer a Cluster > Encrypting Confidential Data at Rest | Domain 2 |
| Reference > API Access Control > Authentication | Domain 2 |
| Reference > API Access Control > Authorization | Domain 2 |
| Reference > API Access Control > Admission Controllers | Domain 2 |
| Concepts > Cluster Administration > Audit | Domain 6 |

### CNCF Project Documentation

| Project | Documentation URL | Domain Coverage |
|---------|------------------|----------------|
| **Falco** | falco.org/docs | Domain 5 (Runtime Security) |
| **Trivy** | aquasecurity.github.io/trivy | Domain 5 (Vulnerability Scanning), Domain 1 (SBOMs) |
| **OPA/Gatekeeper** | open-policy-agent.github.io/gatekeeper | Domain 5 (Admission Controllers) |
| **Kyverno** | kyverno.io/docs | Domain 5 (Admission Controllers) |
| **Cosign/Sigstore** | docs.sigstore.dev | Domain 1 (Image Signing), Domain 5 |
| **Istio** | istio.io/docs | Domain 5 (Service Mesh) |
| **Linkerd** | linkerd.io/docs | Domain 5 (Service Mesh) |

---

## Community Resources

### Online Communities

| Community | Platform | URL | Value |
|-----------|----------|-----|-------|
| **r/kubernetes** | Reddit | reddit.com/r/kubernetes | Candidate experience reports, study tips, resource recommendations |
| **CNCF Slack #security** | Slack | slack.cncf.io → #security | Security discussions, tool announcements, expert Q&A |
| **CNCF Slack #kcsa-exam** | Slack | slack.cncf.io → #kcsa-exam | Exam-specific discussions, candidate experiences |
| **Kubernetes Discourse** | Discourse | discuss.kubernetes.io | Official forum for Kubernetes community discussions |
| **KodeKloud Community** | Forum | community.kodekloud.com | Course-specific Q&A, lab troubleshooting |

### Blogs and Articles

| Resource | URL | Value |
|----------|-----|-------|
| **DevOpsCube KCSA Guide** | devopscube.com/kcsa-exam-study-guide/ | Comprehensive free study guide covering all domains |
| **Paul Yu KCSA Study Guide** | paulyu.dev/article/kcsa-study-guide/ | Well-structured personal study notes |
| **InfraSec KCSA Guide** | infrasec.sh/kcsa/ | Security-focused guide with practical examples |
| **Callista Enterprise Blog** | callistaenterprise.se/blogg/ | Cloud native security articles with Kubernetes focus |
| **CNCF Blog** | cncf.io/blog | Official announcements, exam updates, best practices |

### YouTube Channels

| Channel | Content | Value |
|---------|---------|-------|
| **KodeKloud** | KCSA-specific walkthroughs and concept videos | High — directly aligned with exam topics |
| **TechWorld with Nana** | Kubernetes security concepts | Good — clear explanations of security fundamentals |
| **That DevOps Guy** | Cloud native security tutorials | Good — practical security tool demonstrations |
| **CNCF** | KubeCon security talks, project deep dives | Good — advanced topics and real-world case studies |

---

## Study Plan — Resource Mapping

### Which Resources for Which Domain

| Domain | Primary Resource | Secondary Resource | Practice |
|--------|-----------------|-------------------|----------|
| **1. Cloud Native Security (14%)** | KodeKloud course + Container Security book | Sigstore docs, CNCF blog | KodeKloud practice exams |
| **2. Cluster Component Security (22%)** | KodeKloud course + kubernetes.io security docs | Kubernetes Hardening Guide | KodeKloud practice exams |
| **3. Security Fundamentals (22%)** | KodeKloud course + kubernetes.io docs | Kubernetes Security and Observability book | KodeKloud practice exams + Killercoda |
| **4. Threat Model (16%)** | Hacking Kubernetes book | MITRE ATT&CK matrix for containers | Practice questions in this guide |
| **5. Platform Security (16%)** | KodeKloud course + tool documentation | Falco docs, Trivy docs, Kyverno docs | Killercoda scenarios |
| **6. Compliance (10%)** | Cloud Native Security book + CIS Benchmark docs | NIST CSF documentation | Practice questions in this guide |

### Minimum Viable Study Plan (Budget-Friendly)

If you want to spend as little as possible:

| Resource | Cost | Covers |
|----------|------|--------|
| KodeKloud KCSA course (Udemy sale) | ~$15 | All 6 domains + labs + practice exams |
| Kubernetes.io documentation | Free | Domains 2 and 3 deep dive |
| Killercoda scenarios | Free | Hands-on concept reinforcement |
| This study guide | Free | Practice questions, mock exams, tips |
| **Total** | **~$15** | |

### Premium Study Plan

If you want the best preparation:

| Resource | Cost | Covers |
|----------|------|--------|
| KodeKloud subscription (1 month) | ~$20 | All domains + labs + practice exams + community |
| Hacking Kubernetes (book) | ~$50 | Domain 4 deep dive |
| O'Reilly subscription (1 month) | ~$50 | Access to all recommended books |
| KCSA exam | $250 | Exam + 1 retake |
| **Total** | **~$370** | |

---

> **Bottom Line:** The KCSA is a knowledge-based exam. Your primary resource should be a structured course (KodeKloud is the top recommendation at ~$15 on Udemy sale) supplemented by official Kubernetes documentation. For the Threat Model domain (Domain 4), the Hacking Kubernetes book provides depth that courses often lack. Practice exams are essential — complete at least 2-3 full mock exams before the real exam to calibrate your pacing and identify weak areas.
