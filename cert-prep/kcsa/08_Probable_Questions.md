# KCSA Probable Exam Questions

> **Disclaimer:** These questions are compiled from candidate experience reports, community forums, practice exam platforms, study guides, and exam objective analysis. They are **not** guaranteed to appear on the actual exam. Use them as study aids to identify knowledge gaps and reinforce key concepts. Never rely solely on question banks — understand the underlying concepts.

> **Sources include:** VMExam sample questions, Exams4Sure practice sets, DevOpsCube study guide, CNCF blog, Paul Yu study guide, InfraSec study guide, Callista Enterprise blog, GitHub KCSA mock exam (290+ questions), and multiple candidate experience reports.

---

## Table of Contents

1. [Domain 1: Overview of Cloud Native Security (14%)](#domain-1-overview-of-cloud-native-security-14)
2. [Domain 2: Kubernetes Cluster Component Security (22%)](#domain-2-kubernetes-cluster-component-security-22)
3. [Domain 3: Kubernetes Security Fundamentals (22%)](#domain-3-kubernetes-security-fundamentals-22)
4. [Domain 4: Kubernetes Threat Model (16%)](#domain-4-kubernetes-threat-model-16)
5. [Domain 5: Platform Security (16%)](#domain-5-platform-security-16)
6. [Domain 6: Compliance and Security Frameworks (10%)](#domain-6-compliance-and-security-frameworks-10)
7. [Question Patterns and Recurring Themes](#question-patterns-and-recurring-themes)
8. [Heat Map: Question Distribution by Domain](#heat-map-question-distribution-by-domain)

---

## Domain 1: Overview of Cloud Native Security (14%)

### Question 1: The 4Cs of Cloud Native Security
**Domain:** Overview of Cloud Native Security
**Confidence:** paraphrased
**Source:** https://www.exams4sure.com/KCSA-practice-questions.html / https://devopscube.com/kcsa-exam-study-guide/

Which standard approach to security is augmented by the 4C's of Cloud Native security (Cloud, Cluster, Container, Code)?

A) Zero Trust
B) Least Privilege
C) Defense-in-Depth
D) Secure-by-Design

<details>
<summary>Answer</summary>

**Correct Answer: C)**

The 4Cs of Cloud Native security — Cloud, Cluster, Container, Code — represent layered security boundaries, which is the essence of the Defense-in-Depth approach. Each layer provides its own security controls, and a vulnerability in one layer does not automatically compromise the others. Zero Trust (A) is about never trusting any entity by default. Least Privilege (B) is about granting minimum necessary permissions. Secure-by-Design (D) is about building security into the development process from the start. While all are valid security principles, the 4Cs model specifically implements Defense-in-Depth by stacking protective layers.
</details>

---

### Question 2: Artifact Repository Security
**Domain:** Overview of Cloud Native Security
**Confidence:** verbatim
**Source:** https://www.vmexam.com/linux-foundation/linux-foundation-kcsa-certification-exam-sample-questions

In Cloud Native Security, what is the significance of securing the Artifact Repository?

A) It protects against unauthorized code changes
B) It ensures efficient cloud resource usage
C) It aids in faster application deployment
D) It manages user identities and access

<details>
<summary>Answer</summary>

**Correct Answer: A)**

The artifact repository stores container images, Helm charts, and other deployment artifacts. Securing it protects against unauthorized code changes by ensuring that only verified, scanned, and signed artifacts are stored and deployed. Efficient resource usage (B) is an operational concern, not a security one. Faster deployment (C) is a DevOps goal unrelated to security. Identity/access management (D) is handled by IAM solutions and RBAC, not the artifact repository itself.
</details>

---

### Question 3: Multitenancy Models
**Domain:** Overview of Cloud Native Security
**Confidence:** paraphrased
**Source:** https://www.exams4sure.com/KCSA-practice-questions.html

When should soft multitenancy be used over hard multitenancy in a Kubernetes environment?

A) When the priority is resource sharing and efficiency between tenants
B) When the priority is complete isolation between tenants
C) When the priority is fine-grained control over tenant resources
D) When the priority is strict security boundaries between tenants

<details>
<summary>Answer</summary>

**Correct Answer: A)**

Soft multitenancy is appropriate when tenants trust each other (e.g., teams within the same organization) and the priority is resource sharing and efficiency. It uses namespaces, RBAC, and resource quotas for logical separation but does not provide strict isolation. Hard multitenancy (B, D) provides stronger isolation using separate clusters or virtualized control planes, suitable for untrusted tenants. Fine-grained control (C) can be achieved with either model but is not the distinguishing factor.
</details>

---

### Question 4: Isolation Techniques
**Domain:** Overview of Cloud Native Security
**Confidence:** inferred from pattern
**Source:** https://devopscube.com/kcsa-exam-study-guide/ / https://paulyu.dev/article/kcsa-study-guide/

Which combination of Kubernetes features provides workload isolation within a shared cluster?

A) ConfigMaps, Deployments, and Services
B) Namespaces, RBAC, and Network Policies
C) Persistent Volumes, StatefulSets, and Ingress
D) DaemonSets, Jobs, and CronJobs

<details>
<summary>Answer</summary>

**Correct Answer: B)**

Namespaces provide logical separation of resources, RBAC controls who can access what within those namespaces, and Network Policies restrict network traffic between pods. Together, these three mechanisms form the primary isolation strategy in multi-tenant Kubernetes clusters. ConfigMaps/Deployments/Services (A) are workload management tools without isolation properties. Persistent Volumes/StatefulSets/Ingress (C) handle storage and networking. DaemonSets/Jobs/CronJobs (D) are workload scheduling patterns.
</details>

---

### Question 5: Container Image Security
**Domain:** Overview of Cloud Native Security
**Confidence:** inferred from pattern
**Source:** https://paulyu.dev/article/kcsa-study-guide/ / https://infrasec.sh/post/cncf-kcsa/

What is the recommended practice for referencing container images in production Kubernetes deployments?

A) Use the `latest` tag for automatic updates
B) Use semantic version tags (e.g., `v1.2.3`)
C) Use SHA256 image digests
D) Use branch-based tags (e.g., `main`)

<details>
<summary>Answer</summary>

**Correct Answer: C)**

SHA256 image digests are immutable and guarantee that the exact same image binary is deployed every time. This prevents supply chain attacks where a tag could be overwritten with a malicious image. The `latest` tag (A) is mutable and can change without notice. Semantic version tags (B) are better than `latest` but can still be overwritten in a registry. Branch-based tags (D) change with every commit and provide no stability guarantee.
</details>

---

### Question 6: OWASP Kubernetes Top 10
**Domain:** Overview of Cloud Native Security
**Confidence:** inferred from pattern
**Source:** https://infrasec.sh/post/cncf-kcsa/ / https://github.com/iamaliyousefi/kcsa

What is the purpose of the OWASP Kubernetes Top 10?

A) To rank the most popular Kubernetes distributions
B) To identify and prioritize the most critical security risks in Kubernetes environments
C) To list the top 10 Kubernetes features for high availability
D) To provide a benchmark for Kubernetes performance testing

<details>
<summary>Answer</summary>

**Correct Answer: B)**

The OWASP Kubernetes Top 10 is a community-driven project that identifies and prioritizes the most critical security risks specific to Kubernetes environments. It helps organizations understand common attack vectors and misconfigurations. It does not rank distributions (A), list HA features (C), or provide performance benchmarks (D).
</details>

---

## Domain 2: Kubernetes Cluster Component Security (22%)

### Question 7: API Server Function
**Domain:** Kubernetes Cluster Component Security
**Confidence:** verbatim
**Source:** https://www.vmexam.com/linux-foundation/linux-foundation-kcsa-certification-exam-sample-questions

What is the primary function of the Kubernetes API Server?

A) To schedule pods to nodes
B) To manage the state of the cluster
C) To execute containerized applications
D) To handle networking between pods

<details>
<summary>Answer</summary>

**Correct Answer: B)**

The API Server is the central management component of the Kubernetes control plane. It exposes the Kubernetes API, serves as the front end, and manages the state of the cluster by processing RESTful requests and storing state in etcd. Scheduling pods (A) is the Scheduler's role. Executing containers (C) is the container runtime's job. Handling networking (D) is managed by kube-proxy and CNI plugins.
</details>

---

### Question 8: Kubernetes Scheduler Role
**Domain:** Kubernetes Cluster Component Security
**Confidence:** verbatim
**Source:** https://www.vmexam.com/linux-foundation/linux-foundation-kcsa-certification-exam-sample-questions

What is the primary role of the Kubernetes Scheduler?

A) To assign pods to nodes in the cluster
B) To manage the network within the cluster
C) To monitor the health of pods
D) To orchestrate container storage

<details>
<summary>Answer</summary>

**Correct Answer: A)**

The Kubernetes Scheduler watches for newly created pods that have no node assigned and selects an appropriate node for them to run on, based on resource requirements, affinity/anti-affinity rules, and other constraints. Network management (B) is handled by kube-proxy and CNI. Health monitoring (C) is done by the kubelet and liveness/readiness probes. Storage orchestration (D) is managed by CSI drivers and the volume controller.
</details>

---

### Question 9: Kubelet Security Configuration
**Domain:** Kubernetes Cluster Component Security
**Confidence:** paraphrased
**Source:** https://paulyu.dev/article/kcsa-study-guide/ / https://infrasec.sh/post/cncf-kcsa/

Which kubelet configuration is critical for preventing unauthorized access to node-level operations?

A) `--enable-debugging-handlers=true`
B) `--anonymous-auth=false`
C) `--read-only-port=10255`
D) `--allow-privileged=true`

<details>
<summary>Answer</summary>

**Correct Answer: B)**

Setting `--anonymous-auth=false` disables anonymous requests to the kubelet API, requiring all requests to be authenticated. This prevents unauthorized actors from querying pod information or executing commands on the node. Enabling debugging handlers (A) actually increases the attack surface. A read-only port (C) on 10255 exposes information without authentication. Allowing privileged containers (D) is a pod security concern, not a kubelet authentication issue.
</details>

---

### Question 10: etcd Security
**Domain:** Kubernetes Cluster Component Security
**Confidence:** paraphrased
**Source:** https://devopscube.com/kcsa-exam-study-guide/ / https://paulyu.dev/article/kcsa-study-guide/

Why is etcd considered the most critical component to protect in a Kubernetes cluster?

A) It runs all containerized workloads
B) It stores all cluster state and secrets data
C) It handles all network routing between pods
D) It schedules pods across the cluster nodes

<details>
<summary>Answer</summary>

**Correct Answer: B)**

etcd is the distributed key-value store that holds the entire state of the Kubernetes cluster, including secrets, configurations, RBAC policies, and all resource definitions. Compromising etcd gives an attacker access to every piece of data in the cluster. It does not run workloads (A), handle network routing (C), or schedule pods (D) — those are responsibilities of the kubelet/container runtime, kube-proxy/CNI, and the scheduler respectively.
</details>

---

### Question 11: Container Runtime Specification
**Domain:** Kubernetes Cluster Component Security
**Confidence:** paraphrased
**Source:** https://www.exams4sure.com/KCSA-practice-questions.html

In a cluster with multiple container runtimes installed, how can a Pod be configured to use a specific runtime?

A) By using a command-line flag when creating the Pod
B) By modifying the Docker daemon configuration
C) By setting the container runtime as an environment variable
D) By specifying the RuntimeClass in the Pod's YAML specification

<details>
<summary>Answer</summary>

**Correct Answer: D)**

Kubernetes uses the RuntimeClass resource to select a specific container runtime for a Pod. The Pod spec references a RuntimeClass by name via `runtimeClassName`, and the RuntimeClass maps to a handler configured on the node. Command-line flags (A) do not support runtime selection at pod creation. Docker daemon config (B) is deprecated and applies cluster-wide. Environment variables (C) do not influence runtime selection.
</details>

---

### Question 12: API Server Access Control
**Domain:** Kubernetes Cluster Component Security
**Confidence:** inferred from pattern
**Source:** https://infrasec.sh/post/cncf-kcsa/ / https://devopscube.com/kcsa-exam-study-guide/

What is the correct order of request processing stages in the Kubernetes API Server?

A) Authorization → Authentication → Admission Control
B) Authentication → Admission Control → Authorization
C) Authentication → Authorization → Admission Control
D) Admission Control → Authentication → Authorization

<details>
<summary>Answer</summary>

**Correct Answer: C)**

The Kubernetes API Server processes requests in three sequential stages: first Authentication (who are you?), then Authorization (are you allowed to do this?), and finally Admission Control (should this request be modified or rejected based on policies?). This order ensures that only authenticated and authorized requests reach the admission control stage where policy enforcement happens.
</details>

---

### Question 13: Kubeconfig File Security
**Domain:** Kubernetes Cluster Component Security
**Confidence:** inferred from pattern
**Source:** https://infrasec.sh/post/cncf-kcsa/ / https://paulyu.dev/article/kcsa-study-guide/

What security risk does an exposed kubeconfig file present?

A) It allows attackers to view container logs only
B) It may contain credentials granting full cluster access
C) It exposes only the cluster's network topology
D) It reveals the container image registry URLs

<details>
<summary>Answer</summary>

**Correct Answer: B)**

A kubeconfig file typically contains cluster endpoints, authentication credentials (certificates, tokens, or basic auth), and context configurations. An exposed kubeconfig can grant an attacker the same level of access as the user or service account it is configured for — potentially full cluster-admin access. It does far more than just view logs (A), expose topology (C), or reveal registry URLs (D).
</details>

---

## Domain 3: Kubernetes Security Fundamentals (22%)

### Question 14: Pod Security Standards
**Domain:** Kubernetes Security Fundamentals
**Confidence:** paraphrased
**Source:** https://www.exams4sure.com/KCSA-practice-questions.html / https://paulyu.dev/article/kcsa-study-guide/

What was the precursor to Pod Security Standards in Kubernetes?

A) Container Runtime Security
B) Kubernetes Security Context
C) Container Security Standards
D) Pod Security Policy

<details>
<summary>Answer</summary>

**Correct Answer: D)**

Pod Security Policy (PSP) was the original mechanism for enforcing security constraints on pods. It was deprecated in Kubernetes v1.21 and removed in v1.25, replaced by Pod Security Standards enforced through the PodSecurity admission controller. Container Runtime Security (A) and Container Security Standards (C) are not specific Kubernetes features. Security Context (B) is a pod/container-level specification, not a cluster-wide enforcement mechanism.
</details>

---

### Question 15: Pod Security Standards Enforcement
**Domain:** Kubernetes Security Fundamentals
**Confidence:** paraphrased
**Source:** https://www.exams4sure.com/KCSA-practice-questions.html

How can a user enforce Pod Security Standards without using third-party tools?

A) Through Kyverno or OPA Policies
B) Using the built-in PodSecurity admission controller
C) Only possible with additional cloud native tools
D) No additional measures are required; Kubernetes enforces them by default

<details>
<summary>Answer</summary>

**Correct Answer: B)**

The built-in PodSecurity admission controller is a native Kubernetes feature (GA since v1.25) that enforces Pod Security Standards at the namespace level using labels. Kyverno and OPA (A) are third-party tools, which the question explicitly excludes. The answer "only possible with additional tools" (C) is incorrect because the built-in controller exists. Kubernetes does not enforce Pod Security Standards by default (D) — they must be explicitly configured via namespace labels.
</details>

---

### Question 16: Pod Security Admission Modes
**Domain:** Kubernetes Security Fundamentals
**Confidence:** paraphrased
**Source:** https://paulyu.dev/article/kcsa-study-guide/ / https://infrasec.sh/post/cncf-kcsa/

What are the three enforcement modes available in the PodSecurity admission controller?

A) allow, deny, log
B) enforce, audit, warn
C) permit, reject, monitor
D) accept, block, alert

<details>
<summary>Answer</summary>

**Correct Answer: B)**

The PodSecurity admission controller supports three modes: `enforce` (rejects pods that violate the policy), `audit` (records violations in the audit log but allows the pod), and `warn` (sends a warning to the user but allows the pod). These modes can be applied independently per namespace using labels like `pod-security.kubernetes.io/enforce: restricted`.
</details>

---

### Question 17: Pod Security Standard Tiers
**Domain:** Kubernetes Security Fundamentals
**Confidence:** inferred from pattern
**Source:** https://devopscube.com/kcsa-exam-study-guide/ / https://paulyu.dev/article/kcsa-study-guide/

Which Pod Security Standard profile provides the most restrictive security posture?

A) Privileged
B) Baseline
C) Restricted
D) Default

<details>
<summary>Answer</summary>

**Correct Answer: C)**

The three Pod Security Standard profiles are: Privileged (unrestricted, allows all capabilities), Baseline (prevents known privilege escalations, minimally restrictive), and Restricted (heavily restricted, follows current pod hardening best practices). There is no "Default" profile (D). The Restricted profile disallows privilege escalation, requires non-root users, drops all capabilities, and enforces read-only root filesystem among other controls.
</details>

---

### Question 18: Kubernetes Secrets
**Domain:** Kubernetes Security Fundamentals
**Confidence:** paraphrased
**Source:** https://paulyu.dev/article/kcsa-study-guide/ / https://infrasec.sh/post/cncf-kcsa/

Which statement about Kubernetes Secrets is correct?

A) Secrets are encrypted by default at rest in etcd
B) Secrets are base64-encoded but not encrypted by default
C) Secrets are automatically encrypted using the cluster's TLS certificates
D) Secrets are stored in plaintext and cannot be encrypted

<details>
<summary>Answer</summary>

**Correct Answer: B)**

By default, Kubernetes Secrets are stored as base64-encoded data in etcd, which is an encoding (not encryption) that can be trivially decoded. To actually encrypt secrets at rest, you must configure an EncryptionConfiguration on the API server. Secrets are not encrypted by default (A). They are not automatically encrypted by TLS certificates (C) — TLS protects data in transit, not at rest. They can be encrypted with proper configuration (D is wrong).
</details>

---

### Question 19: RBAC Authorization
**Domain:** Kubernetes Security Fundamentals
**Confidence:** inferred from pattern
**Source:** https://devopscube.com/kcsa-exam-study-guide/ / https://paulyu.dev/article/kcsa-study-guide/

What is the difference between a Role and a ClusterRole in Kubernetes RBAC?

A) A Role applies to all namespaces; a ClusterRole applies to a single namespace
B) A Role applies to a single namespace; a ClusterRole applies cluster-wide
C) A Role is for users; a ClusterRole is for service accounts
D) A Role grants read access; a ClusterRole grants write access

<details>
<summary>Answer</summary>

**Correct Answer: B)**

A Role defines permissions within a specific namespace, while a ClusterRole defines permissions across the entire cluster or for cluster-scoped resources (like nodes, persistent volumes, or namespaces themselves). Both can be bound to users, groups, or service accounts — the distinction is not about the subject type (C). Neither is limited to read or write operations (D). Answer (A) reverses the correct definitions.
</details>

---

### Question 20: Network Policy
**Domain:** Kubernetes Security Fundamentals
**Confidence:** inferred from pattern
**Source:** https://devopscube.com/kcsa-exam-study-guide/ / https://paulyu.dev/article/kcsa-study-guide/

What is the default network behavior between pods in a Kubernetes cluster when no Network Policies are defined?

A) All traffic between pods is denied by default
B) Only traffic within the same namespace is allowed
C) All traffic between all pods is allowed
D) Traffic is only allowed between pods with matching labels

<details>
<summary>Answer</summary>

**Correct Answer: C)**

By default, Kubernetes does not restrict network traffic between pods — all pods can communicate with all other pods across all namespaces. Network Policies must be explicitly created to restrict traffic. Once a Network Policy selects a pod, that pod's traffic is restricted according to the policy rules. A CNI plugin that supports Network Policies (e.g., Calico, Cilium) must be installed for enforcement.
</details>

---

### Question 21: Audit Logging
**Domain:** Kubernetes Security Fundamentals
**Confidence:** inferred from pattern
**Source:** https://paulyu.dev/article/kcsa-study-guide/ / https://infrasec.sh/post/cncf-kcsa/

What are the four audit logging levels in Kubernetes, from least to most verbose?

A) Debug, Info, Warning, Error
B) None, Metadata, Request, RequestResponse
C) Off, Basic, Standard, Verbose
D) Minimal, Normal, Detailed, Full

<details>
<summary>Answer</summary>

**Correct Answer: B)**

Kubernetes audit policy defines four levels: `None` (do not log), `Metadata` (log request metadata only — user, timestamp, resource, verb), `Request` (log metadata and request body), and `RequestResponse` (log metadata, request body, and response body). These are configured in an audit policy file and applied to the API server. The other options use generic logging terminology not specific to Kubernetes.
</details>

---

### Question 22: Service Account Security
**Domain:** Kubernetes Security Fundamentals
**Confidence:** inferred from pattern
**Source:** https://infrasec.sh/post/cncf-kcsa/ / https://paulyu.dev/article/kcsa-study-guide/

What is a security best practice for service accounts in Kubernetes?

A) Use the default service account for all workloads to simplify management
B) Mount service account tokens in all pods for easy API access
C) Create dedicated service accounts with minimal RBAC permissions per workload
D) Share service accounts across namespaces for consistency

<details>
<summary>Answer</summary>

**Correct Answer: C)**

The principle of least privilege requires creating dedicated service accounts for each workload with only the RBAC permissions that workload needs. Using the default service account (A) grants unnecessary access. Auto-mounting tokens in all pods (B) increases the attack surface — it should be disabled with `automountServiceAccountToken: false` when API access is not needed. Sharing service accounts across namespaces (D) violates isolation boundaries.
</details>

---

## Domain 4: Kubernetes Threat Model (16%)

### Question 23: Persistence in Threat Models
**Domain:** Kubernetes Threat Model
**Confidence:** verbatim
**Source:** https://www.vmexam.com/linux-foundation/linux-foundation-kcsa-certification-exam-sample-questions

In the context of Kubernetes, what does 'Persistence' primarily refer to in a threat model?

A) Continuous monitoring of network traffic
B) Ability of an attacker to maintain access to a resource
C) Data storage and backup mechanisms
D) Ongoing application performance management

<details>
<summary>Answer</summary>

**Correct Answer: B)**

In threat modeling, persistence refers to techniques an attacker uses to maintain their foothold in a compromised system across restarts, redeployments, or detection attempts. In Kubernetes, this could include creating backdoor containers, modifying controller objects, planting CronJobs, or compromising service accounts. It is not about monitoring (A), data storage (C), or performance management (D).
</details>

---

### Question 24: Denial of Service in Kubernetes
**Domain:** Kubernetes Threat Model
**Confidence:** verbatim
**Source:** https://www.vmexam.com/linux-foundation/linux-foundation-kcsa-certification-exam-sample-questions

Which of the following is a potential threat in the Kubernetes environment?

A) High resource utilization
B) Inconsistent coding practices
C) Denial of Service attacks
D) Frequent updates to applications

<details>
<summary>Answer</summary>

**Correct Answer: C)**

Denial of Service (DoS) attacks are a recognized threat in Kubernetes environments. An attacker could overwhelm the API server, exhaust node resources through resource-intensive pods, or abuse the scheduler. High resource utilization (A) may be a symptom but is not itself a threat. Inconsistent coding (B) is a development practice issue. Frequent updates (D) are a normal operational pattern.
</details>

---

### Question 25: Malicious Code Execution
**Domain:** Kubernetes Threat Model
**Confidence:** verbatim
**Source:** https://www.vmexam.com/linux-foundation/linux-foundation-kcsa-certification-exam-sample-questions

Which of these is a risk associated with Malicious Code Execution in Kubernetes?

A) Decreased application loading times
B) Unauthorized modification of running applications
C) Increased costs for cloud resources
D) Overutilization of storage resources

<details>
<summary>Answer</summary>

**Correct Answer: B)**

Malicious code execution in Kubernetes refers to an attacker running unauthorized code within the cluster, which can lead to unauthorized modification of running applications, data exfiltration, lateral movement, or privilege escalation. Decreased loading times (A) is not a security risk. Increased costs (C) could be a side effect (cryptomining) but is not the primary risk. Storage overutilization (D) is an operational concern.
</details>

---

### Question 26: Attack Persistence Techniques
**Domain:** Kubernetes Threat Model
**Confidence:** paraphrased
**Source:** https://www.exams4sure.com/KCSA-practice-questions.html

An attacker has gained initial access to a Kubernetes cluster. Which action gives them a foothold but does NOT provide long-term persistence?

A) Modifying Kubernetes objects in etcd directly
B) Modifying files on the host filesystem
C) Starting a process in a running container
D) Creating a restarting container on the host using the container runtime

<details>
<summary>Answer</summary>

**Correct Answer: C)**

Starting a process in a running container provides only temporary access — when the container is restarted, redeployed, or the pod is rescheduled, the process is lost. Modifying etcd objects (A) persists because etcd is the source of truth for the cluster. Modifying host filesystem files (B) survives container restarts. Creating a restarting container via the runtime (D) persists across container lifecycle events because it runs at the host level outside Kubernetes management.
</details>

---

### Question 27: Container Breakout
**Domain:** Kubernetes Threat Model
**Confidence:** paraphrased
**Source:** https://www.exams4sure.com/KCSA-practice-questions.html

Which statement correctly describes a container breakout?

A) A container escaping to access the Pod's network traffic
B) A container crashing when it reaches resource limits
C) A container escaping to access the cloud provider's infrastructure
D) A container escaping to access the host operating system

<details>
<summary>Answer</summary>

**Correct Answer: D)**

A container breakout occurs when a process inside a container exploits a vulnerability to escape the container's isolation boundary and gain access to the underlying host operating system. From the host, the attacker can access other containers, the kubelet, or even the cluster's control plane. Accessing pod network traffic (A) is a different attack vector. Crashing at resource limits (B) is not a breakout. While cloud infrastructure access (C) could be a goal, the breakout itself is specifically about escaping to the host OS.
</details>

---

### Question 28: Privilege Escalation
**Domain:** Kubernetes Threat Model
**Confidence:** paraphrased
**Source:** https://www.exams4sure.com/KCSA-practice-questions.html / https://paulyu.dev/article/kcsa-study-guide/

A Kubernetes cluster tenant is able to launch privileged Pods despite a restricted Pod Security Standard being enforced by the PodSecurity admission controller. The tenant has full CRUD permissions on namespace objects. How could the tenant bypass the restriction?

A) Privilege escalation is impossible because the role is scoped to the namespace
B) By tampering with namespace labels that control Pod Security Admission
C) By deleting the PodSecurity admission controller deployment
D) By using higher-level access credentials from other namespace secrets

<details>
<summary>Answer</summary>

**Correct Answer: B)**

Pod Security Standards are enforced via namespace labels (e.g., `pod-security.kubernetes.io/enforce: restricted`). If a tenant has full CRUD permissions on namespace objects — which includes the namespace resource itself — they can modify these labels to change or remove the security policy. This is a known privilege escalation vector. The tenant cannot delete the admission controller (C) as it runs in the kube-system namespace. Cross-namespace secret access (D) is prevented by RBAC namespace scoping. Answer (A) is incorrect because the namespace labels themselves are a namespace-scoped resource.
</details>

---

### Question 29: Trust Boundaries
**Domain:** Kubernetes Threat Model
**Confidence:** inferred from pattern
**Source:** https://devopscube.com/kcsa-exam-study-guide/ / https://infrasec.sh/post/cncf-kcsa/

In Kubernetes threat modeling, what is a trust boundary?

A) A physical firewall separating the cluster from the internet
B) A logical separation where the level of trust or privilege changes
C) The cluster's network perimeter defined by load balancers
D) An encryption layer between the API server and etcd

<details>
<summary>Answer</summary>

**Correct Answer: B)**

A trust boundary is a conceptual line where the level of trust, privilege, or security context changes. In Kubernetes, trust boundaries exist between: the internet and the cluster, namespaces, the control plane and worker nodes, pods and the host, and between containers within a pod. Understanding these boundaries helps identify where threats are most likely to materialize. A firewall (A) is one implementation of a boundary, not the concept itself. Load balancers (C) and encryption (D) are specific security controls, not boundary definitions.
</details>

---

### Question 30: STRIDE Threat Model
**Domain:** Kubernetes Threat Model
**Confidence:** inferred from pattern
**Source:** https://github.com/iamaliyousefi/kcsa / https://infrasec.sh/post/cncf-kcsa/

What does STRIDE stand for in the context of threat modeling?

A) Security, Trust, Risk, Identity, Data, Encryption
B) Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege
C) Scanning, Testing, Remediation, Isolation, Detection, Enforcement
D) Standards, Threats, Responses, Incidents, Defenses, Evaluations

<details>
<summary>Answer</summary>

**Correct Answer: B)**

STRIDE is a threat modeling framework developed by Microsoft that categorizes threats into six types: Spoofing (impersonating a user or system), Tampering (unauthorized data modification), Repudiation (denying actions without accountability), Information Disclosure (data leaks), Denial of Service (disrupting availability), and Elevation of Privilege (gaining unauthorized access levels). It is commonly referenced in the KCSA exam as a key methodology for identifying Kubernetes threats.
</details>

---

## Domain 5: Platform Security (16%)

### Question 31: Service Mesh Purpose
**Domain:** Platform Security
**Confidence:** verbatim
**Source:** https://www.vmexam.com/linux-foundation/linux-foundation-kcsa-certification-exam-sample-questions

In a Kubernetes environment, what role does a Service Mesh primarily play?

A) Managing storage and database connections
B) Automating the deployment of containers
C) Monitoring resource utilization
D) Handling inter-service communications and security

<details>
<summary>Answer</summary>

**Correct Answer: D)**

A service mesh (e.g., Istio, Linkerd) primarily handles inter-service communications by providing features like mutual TLS (mTLS) for encrypted communication, traffic management, load balancing, circuit breaking, and observability — all without requiring changes to application code. It does not manage storage (A), automate deployment (B), or primarily monitor resources (C), although some service meshes include observability features.
</details>

---

### Question 32: Supply Chain Security
**Domain:** Platform Security
**Confidence:** inferred from pattern
**Source:** https://devopscube.com/kcsa-exam-study-guide/ / https://infrasec.sh/post/cncf-kcsa/

Which tool is used for signing container images to ensure supply chain integrity?

A) Trivy
B) Falco
C) Cosign (Sigstore)
D) kube-bench

<details>
<summary>Answer</summary>

**Correct Answer: C)**

Cosign, part of the Sigstore project, is used for signing and verifying container images. It supports keyless signing using OIDC providers and records signatures in a public transparency log (Rekor). Trivy (A) is for vulnerability scanning. Falco (B) is for runtime threat detection. kube-bench (D) audits CIS Kubernetes benchmarks. Image signing is a critical supply chain security control that ensures images have not been tampered with.
</details>

---

### Question 33: Image Vulnerability Scanning
**Domain:** Platform Security
**Confidence:** inferred from pattern
**Source:** https://devopscube.com/kcsa-exam-study-guide/ / https://paulyu.dev/article/kcsa-study-guide/

Which open-source tool is commonly used for scanning container images for known vulnerabilities?

A) Prometheus
B) Trivy
C) Grafana
D) Helm

<details>
<summary>Answer</summary>

**Correct Answer: B)**

Trivy is an all-in-one open-source security scanner that detects vulnerabilities in container images, filesystems, Git repositories, and Kubernetes clusters. It scans for OS package vulnerabilities, language-specific library vulnerabilities, misconfigurations, and exposed secrets. Prometheus (A) is a monitoring/metrics tool. Grafana (C) is for visualization dashboards. Helm (D) is a Kubernetes package manager.
</details>

---

### Question 34: Admission Controllers
**Domain:** Platform Security
**Confidence:** inferred from pattern
**Source:** https://devopscube.com/kcsa-exam-study-guide/ / https://infrasec.sh/post/cncf-kcsa/

What is the difference between a mutating admission controller and a validating admission controller?

A) Mutating controllers reject requests; validating controllers modify requests
B) Mutating controllers modify requests before persistence; validating controllers accept or reject requests
C) Mutating controllers work on pods; validating controllers work on services
D) There is no difference; they are interchangeable terms

<details>
<summary>Answer</summary>

**Correct Answer: B)**

Mutating admission controllers can modify (mutate) incoming requests before they are persisted — for example, injecting sidecar containers or adding default labels. Validating admission controllers evaluate requests and either allow or deny them without modification. Mutating webhooks run before validating webhooks in the admission chain. Answer (A) reverses the definitions. They are not resource-specific (C) or interchangeable (D).
</details>

---

### Question 35: OPA Gatekeeper / Kyverno
**Domain:** Platform Security
**Confidence:** inferred from pattern
**Source:** https://devopscube.com/kcsa-exam-study-guide/ / https://infrasec.sh/post/cncf-kcsa/

What is OPA Gatekeeper's role in a Kubernetes cluster?

A) It replaces the built-in Kubernetes RBAC system
B) It provides a policy engine for enforcing custom admission control policies
C) It manages the cluster's certificate authority
D) It handles DNS resolution for services

<details>
<summary>Answer</summary>

**Correct Answer: B)**

OPA (Open Policy Agent) Gatekeeper is a customizable admission webhook that enforces policies written in Rego. It acts as a validating admission controller, allowing administrators to define and enforce constraints like requiring resource limits, blocking privileged containers, or mandating specific labels. It does not replace RBAC (A), manage certificates (C), or handle DNS (D). Kyverno is an alternative that uses YAML-based policies instead of Rego.
</details>

---

### Question 36: Runtime Security
**Domain:** Platform Security
**Confidence:** inferred from pattern
**Source:** https://infrasec.sh/post/cncf-kcsa/ / https://devopscube.com/kcsa-exam-study-guide/

Which open-source tool provides runtime threat detection for Kubernetes by monitoring system calls?

A) kube-bench
B) Kubescape
C) Falco
D) Trivy

<details>
<summary>Answer</summary>

**Correct Answer: C)**

Falco is the CNCF's open-source runtime security project that detects threats by monitoring system calls (syscalls) in real time using eBPF or a kernel module. It can detect unexpected process execution, file access, network connections, and privilege escalations within containers. kube-bench (A) audits CIS benchmarks. Kubescape (B) scans for misconfigurations and vulnerabilities. Trivy (D) scans images for known vulnerabilities — it does not monitor runtime behavior.
</details>

---

### Question 37: PKI and Certificates
**Domain:** Platform Security
**Confidence:** inferred from pattern
**Source:** https://infrasec.sh/post/cncf-kcsa/ / https://paulyu.dev/article/kcsa-study-guide/

What is the role of PKI (Public Key Infrastructure) in a Kubernetes cluster?

A) To manage container image registries
B) To provide mutual authentication and encrypted communication between components
C) To schedule pods across worker nodes
D) To store application configuration data

<details>
<summary>Answer</summary>

**Correct Answer: B)**

PKI in Kubernetes provides the certificate authority (CA) and certificates used for mutual TLS authentication between cluster components (API server, kubelet, etcd, controller manager, scheduler). It ensures that communication between these components is encrypted and that each component can verify the identity of the others. It does not manage registries (A), schedule pods (C), or store configuration (D).
</details>

---

### Question 38: Distroless Images
**Domain:** Platform Security
**Confidence:** inferred from pattern
**Source:** https://infrasec.sh/post/cncf-kcsa/

Why are distroless container images recommended for production workloads?

A) They are larger and contain more debugging tools
B) They reduce the attack surface by containing only the application and its runtime dependencies
C) They automatically update their base OS packages
D) They include a built-in vulnerability scanner

<details>
<summary>Answer</summary>

**Correct Answer: B)**

Distroless images contain only the application binary and its runtime dependencies — no shell, package manager, or unnecessary OS utilities. This drastically reduces the attack surface because an attacker who compromises a container cannot use common tools (bash, curl, wget) for lateral movement or data exfiltration. They are smaller (not larger, A), do not auto-update (C), and do not include scanners (D).
</details>

---

## Domain 6: Compliance and Security Frameworks (10%)

### Question 39: COBIT Framework
**Domain:** Compliance and Security Frameworks
**Confidence:** verbatim
**Source:** https://www.vmexam.com/linux-foundation/linux-foundation-kcsa-certification-exam-sample-questions

For a company looking to align IT goals with business goals, which framework would be most suitable?

A) COBIT
B) NIST
C) ISO 27001
D) HIPAA

<details>
<summary>Answer</summary>

**Correct Answer: A)**

COBIT (Control Objectives for Information and Related Technologies) is specifically designed to align IT governance with business objectives. NIST (B) provides cybersecurity guidelines but is not focused on IT-business alignment. ISO 27001 (C) is an information security management system (ISMS) standard. HIPAA (D) is a US regulation specific to healthcare data privacy.
</details>

---

### Question 40: GDPR
**Domain:** Compliance and Security Frameworks
**Confidence:** verbatim
**Source:** https://www.vmexam.com/linux-foundation/linux-foundation-kcsa-certification-exam-sample-questions

What does GDPR primarily focus on?

A) Data protection and privacy for individuals within the EU
B) Information security management
C) Payment card security
D) Healthcare information privacy

<details>
<summary>Answer</summary>

**Correct Answer: A)**

GDPR (General Data Protection Regulation) is an EU regulation that governs the collection, processing, and storage of personal data of EU citizens and residents. It grants individuals rights over their data and imposes strict penalties for non-compliance. Information security management (B) is ISO 27001's domain. Payment card security (C) is PCI DSS. Healthcare privacy (D) is HIPAA.
</details>

---

### Question 41: CIS Kubernetes Benchmark
**Domain:** Compliance and Security Frameworks
**Confidence:** inferred from pattern
**Source:** https://devopscube.com/kcsa-exam-study-guide/ / https://infrasec.sh/post/cncf-kcsa/

Which tool is used to audit a Kubernetes cluster against CIS Kubernetes Benchmark recommendations?

A) Trivy
B) kube-bench
C) Falco
D) Cosign

<details>
<summary>Answer</summary>

**Correct Answer: B)**

kube-bench is an open-source tool by Aqua Security that runs CIS Kubernetes Benchmark checks against a cluster's configuration. It evaluates control plane components, worker nodes, policies, and other security-relevant settings against the CIS best practices. Trivy (A) scans for vulnerabilities. Falco (C) monitors runtime behavior. Cosign (D) signs images. Other alternatives include Kubescape, which also checks CIS benchmarks among other frameworks.
</details>

---

### Question 42: MITRE ATT&CK for Kubernetes
**Domain:** Compliance and Security Frameworks
**Confidence:** inferred from pattern
**Source:** https://infrasec.sh/post/cncf-kcsa/ / https://paulyu.dev/article/kcsa-study-guide/

What is the MITRE ATT&CK framework used for in the context of Kubernetes security?

A) To provide a checklist for Kubernetes cluster installation
B) To map adversary tactics, techniques, and procedures specific to Kubernetes environments
C) To manage Kubernetes cluster upgrades and patches
D) To automate Kubernetes deployment pipelines

<details>
<summary>Answer</summary>

**Correct Answer: B)**

The MITRE ATT&CK framework (and Microsoft's Threat Matrix for Kubernetes, which is based on it) maps known adversary tactics, techniques, and procedures (TTPs) specific to Kubernetes environments. It helps security teams understand how attackers operate, identify gaps in detection, and prioritize defenses. It is not an installation checklist (A), upgrade manager (C), or deployment tool (D).
</details>

---

### Question 43: NIST 800-53 Supply Chain Controls
**Domain:** Compliance and Security Frameworks
**Confidence:** paraphrased
**Source:** https://www.exams4sure.com/KCSA-practice-questions.html

What is the purpose of the Supplier Assessments and Reviews control in NIST 800-53 Rev. 5?

A) To evaluate and monitor existing suppliers for security adherence
B) To conduct regular audits of suppliers' financial performance
C) To establish contractual agreements with suppliers
D) To identify potential suppliers for the organization

<details>
<summary>Answer</summary>

**Correct Answer: A)**

The Supplier Assessments and Reviews control in NIST 800-53 Rev. 5 (part of the Supply Chain Risk Management family, SR-6) focuses on evaluating and monitoring existing suppliers and their security practices to ensure they adhere to organizational security requirements. It is about ongoing security assessment, not financial audits (B), contract establishment (C), or supplier discovery (D).
</details>

---

### Question 44: PCI DSS
**Domain:** Compliance and Security Frameworks
**Confidence:** inferred from pattern
**Source:** https://devopscube.com/kcsa-exam-study-guide/ / https://paulyu.dev/article/kcsa-study-guide/

Which compliance framework is specifically designed for organizations that handle credit card transactions?

A) HIPAA
B) SOC 2
C) PCI DSS
D) GDPR

<details>
<summary>Answer</summary>

**Correct Answer: C)**

PCI DSS (Payment Card Industry Data Security Standard) is specifically designed for organizations that store, process, or transmit credit card data. It defines requirements for network security, access control, encryption, monitoring, and regular testing. HIPAA (A) covers healthcare data. SOC 2 (B) is a broader trust services criteria framework. GDPR (D) focuses on EU personal data protection.
</details>

---

### Question 45: Privileged Container and Secrets Access
**Domain:** Kubernetes Security Fundamentals
**Confidence:** paraphrased
**Source:** https://www.exams4sure.com/KCSA-practice-questions.html

Which statement regarding containers run with `privileged: true` in the security context is correct?

A) They can access all Secrets within the entire cluster
B) They can access all Secrets within the Namespace
C) They can access all Secrets mounted on that node
D) They have no additional Secret access compared to containers with `privileged: false`

<details>
<summary>Answer</summary>

**Correct Answer: C)**

A privileged container has full access to the host's devices and filesystems. Since kubelet mounts secrets as volumes on the node filesystem for pods that request them, a privileged container can access the host filesystem and read secret volumes mounted by other pods on the same node. It cannot directly access all cluster secrets (A) or all namespace secrets (B) through this mechanism alone. It definitely has more access than non-privileged containers (D) because it can read the host filesystem.
</details>

---

### Question 46: Encryption at Rest Configuration
**Domain:** Kubernetes Cluster Component Security
**Confidence:** inferred from pattern
**Source:** https://paulyu.dev/article/kcsa-study-guide/ / https://devopscube.com/kcsa-exam-study-guide/

Which Kubernetes component must be configured to enable encryption at rest for secrets stored in etcd?

A) The kubelet
B) The kube-scheduler
C) The kube-apiserver
D) The kube-proxy

<details>
<summary>Answer</summary>

**Correct Answer: C)**

Encryption at rest is configured on the kube-apiserver using the `--encryption-provider-config` flag, which points to an EncryptionConfiguration file specifying which resources to encrypt and which encryption providers to use (e.g., aescbc, aesgcm, secretbox). The API server encrypts data before writing to etcd and decrypts it when reading. The kubelet (A), scheduler (B), and kube-proxy (D) do not interact directly with etcd storage.
</details>

---

### Question 47: Network Policy Egress
**Domain:** Kubernetes Security Fundamentals
**Confidence:** inferred from pattern
**Source:** https://devopscube.com/kcsa-exam-study-guide/ / https://paulyu.dev/article/kcsa-study-guide/

A security team wants to prevent pods in the `production` namespace from making any outbound connections except to a specific external database IP. Which Network Policy type should they configure?

A) Ingress policy with podSelector
B) Egress policy with ipBlock CIDR
C) Ingress policy with namespaceSelector
D) Egress policy with podSelector only

<details>
<summary>Answer</summary>

**Correct Answer: B)**

An egress Network Policy with an ipBlock CIDR rule restricts outbound traffic from selected pods to only the specified IP range. This is the correct approach for limiting external connections. Ingress policies (A, C) control incoming traffic, not outbound. An egress policy with only podSelector (D) would limit traffic to other pods but would not specify the allowed external IP.
</details>

---

### Question 48: Kubernetes Pod Definition
**Domain:** Kubernetes Cluster Component Security
**Confidence:** verbatim
**Source:** https://www.vmexam.com/linux-foundation/linux-foundation-kcsa-certification-exam-sample-questions

What is the main purpose of the 'Pod' in Kubernetes?

A) To store data persistently
B) To act as a basic unit of deployment
C) To manage user access
D) To run the control plane components

<details>
<summary>Answer</summary>

**Correct Answer: B)**

A Pod is the smallest deployable unit in Kubernetes, representing one or more containers that share networking, storage, and lifecycle. All containers in a pod share the same IP address and can communicate via localhost. Persistent storage (A) is handled by PersistentVolumes. User access management (C) is handled by RBAC. Control plane components (D) may run in pods (static pods) but that is not the pod's primary purpose.
</details>

---

### Question 49: Observability Tools
**Domain:** Platform Security
**Confidence:** inferred from pattern
**Source:** https://devopscube.com/kcsa-exam-study-guide/ / https://infrasec.sh/post/cncf-kcsa/

Which combination of tools provides a comprehensive observability stack for monitoring, logging, and tracing in a Kubernetes environment?

A) Trivy, Cosign, and kube-bench
B) Prometheus, Loki, and Jaeger
C) Falco, OPA, and Kyverno
D) Harbor, Notary, and Cosign

<details>
<summary>Answer</summary>

**Correct Answer: B)**

Prometheus handles metrics collection and alerting, Loki handles log aggregation, and Jaeger provides distributed tracing — together forming a comprehensive observability stack. Trivy/Cosign/kube-bench (A) are security scanning and compliance tools. Falco/OPA/Kyverno (C) are security enforcement tools. Harbor/Notary/Cosign (D) are container registry and image signing tools.
</details>

---

### Question 50: NSA/CISA Kubernetes Hardening Guide
**Domain:** Compliance and Security Frameworks
**Confidence:** inferred from pattern
**Source:** https://github.com/iamaliyousefi/kcsa / https://infrasec.sh/post/cncf-kcsa/

What is the NSA/CISA Kubernetes Hardening Guide?

A) A commercial Kubernetes distribution with built-in security features
B) A government-published guide providing security recommendations for Kubernetes deployments
C) An automated tool for patching Kubernetes vulnerabilities
D) A Kubernetes certification exam study guide

<details>
<summary>Answer</summary>

**Correct Answer: B)**

The NSA/CISA Kubernetes Hardening Guide is a publicly available technical report published by the U.S. National Security Agency and the Cybersecurity and Infrastructure Security Agency. It provides detailed recommendations for securing Kubernetes clusters, covering topics like pod security, network separation, authentication, audit logging, and threat detection. It is not a distribution (A), automated tool (C), or study guide (D).
</details>

---

## Question Patterns and Recurring Themes

Based on analysis of multiple sources, candidate reports, and practice exam platforms, the following patterns emerge as the most frequently tested topics:

### High-Frequency Topics (Appear in 4+ Sources)

| Topic | Frequency | Domains |
|-------|-----------|---------|
| Pod Security Standards / Pod Security Admission | Very High | Domain 3, Domain 1 |
| RBAC (Roles, ClusterRoles, Bindings) | Very High | Domain 3 |
| Network Policies (ingress/egress) | Very High | Domain 3 |
| The 4Cs of Cloud Native Security | Very High | Domain 1 |
| Secrets management and encryption at rest | Very High | Domain 3, Domain 2 |
| etcd security and encryption | High | Domain 2 |
| API Server request flow (AuthN/AuthZ/Admission) | High | Domain 2, Domain 5 |
| Admission controllers (mutating vs validating) | High | Domain 5 |
| Container image security (scanning, signing, digests) | High | Domain 1, Domain 5 |
| CIS Kubernetes Benchmark / kube-bench | High | Domain 6 |

### Medium-Frequency Topics (Appear in 2-3 Sources)

| Topic | Frequency | Domains |
|-------|-----------|---------|
| STRIDE threat model | Medium | Domain 4 |
| MITRE ATT&CK for Kubernetes | Medium | Domain 4, Domain 6 |
| Service mesh and mTLS | Medium | Domain 5 |
| Supply chain security (Cosign, Sigstore, SBOM) | Medium | Domain 5 |
| Runtime security (Falco) | Medium | Domain 5 |
| Kubelet security configuration | Medium | Domain 2 |
| Compliance frameworks (GDPR, PCI DSS, HIPAA) | Medium | Domain 6 |
| Container breakout and privilege escalation | Medium | Domain 4 |
| Audit logging levels | Medium | Domain 3 |
| OPA Gatekeeper / Kyverno | Medium | Domain 5 |

### Recurring Question Patterns

1. **"What is the purpose of X?"** — Straightforward definitional questions testing whether you know what each component, tool, or concept does. Common for: API server, scheduler, service mesh, RBAC, etcd.

2. **"Which tool is used for Y?"** — Tool identification questions mapping tools to their functions. You must know: Trivy (scanning), Cosign (signing), Falco (runtime detection), kube-bench (CIS audit), Kubescape (comprehensive audit), OPA/Kyverno (policy enforcement).

3. **"What is the security risk of Z?"** — Scenario-based questions presenting a configuration or behavior and asking you to identify the security implication. Common for: privileged containers, exposed kubeconfig, default network policies, base64-encoded secrets.

4. **"Which is the BEST approach to secure W?"** — Best-practice questions requiring you to evaluate multiple valid security controls and select the most appropriate one for the scenario.

5. **"What does the acronym/framework X stand for / do?"** — Framework identification questions. Must know: STRIDE, MITRE ATT&CK, CIS Benchmark, NIST, COBIT, PCI DSS, GDPR, HIPAA, OWASP.

---

## Heat Map: Question Distribution by Domain

Based on the official exam blueprint weights and the distribution observed across 290+ practice questions from the GitHub mock exam and other sources:

```
Domain                                    | Weight | Est. Questions (of 60) | Observed Focus
------------------------------------------|--------|------------------------|---------------
1. Overview of Cloud Native Security      |  14%   |  ~8-9 questions        | ████░░░░░░
2. Kubernetes Cluster Component Security  |  22%   |  ~13 questions         | ███████░░░
3. Kubernetes Security Fundamentals       |  22%   |  ~13 questions         | ███████░░░
4. Kubernetes Threat Model                |  16%   |  ~10 questions         | █████░░░░░
5. Platform Security                      |  16%   |  ~10 questions         | █████░░░░░
6. Compliance and Security Frameworks     |  10%   |  ~6 questions          | ███░░░░░░░
```

### Domain-Level Focus Areas

**Domain 1 (14%):** Expect 8-9 questions on the 4Cs model, isolation techniques (namespaces, Network Policies, RBAC), artifact/image security, and multitenancy models.

**Domain 2 (22%):** Expect ~13 questions on API server operations and security, etcd protection, kubelet configuration, container runtime selection, and the authentication-authorization-admission pipeline.

**Domain 3 (22%):** Expect ~13 questions heavily weighted toward Pod Security Standards (PSS/PSA), RBAC configuration, secrets management, Network Policies, audit logging, and service account security. This is the most granular domain with the most specific technical questions.

**Domain 4 (16%):** Expect ~10 questions on threat modeling methodologies (STRIDE), persistence techniques, privilege escalation, container breakout, DoS vectors, and trust boundaries.

**Domain 5 (16%):** Expect ~10 questions on supply chain security tools (Trivy, Cosign, Falco), admission controllers (OPA, Kyverno), service mesh, PKI, and observability tools.

**Domain 6 (10%):** Expect ~6 questions on compliance frameworks (NIST, PCI DSS, HIPAA, GDPR, COBIT), CIS Benchmarks, MITRE ATT&CK, and security automation tools (kube-bench, Kubescape).

### Study Priority Recommendation

1. **Must master (44%):** Domains 2 + 3 — Cluster Component Security and Security Fundamentals account for nearly half the exam. Focus heavily on RBAC, PSS/PSA, Network Policies, secrets, etcd, and API server security.
2. **Strong understanding (32%):** Domains 4 + 5 — Threat Model and Platform Security. Know STRIDE, MITRE ATT&CK, the security tool ecosystem, and admission control.
3. **Solid familiarity (24%):** Domains 1 + 6 — Cloud Native Security Overview and Compliance. Know the 4Cs, isolation concepts, and major compliance frameworks.

---

> **Last Updated:** March 2026
> **Total Questions:** 50
> **Sources:** VMExam, Exams4Sure, DevOpsCube, CNCF Blog, Paul Yu Study Guide, InfraSec Study Guide, Callista Enterprise, GitHub KCSA Mock Exam, Kubernetes Official Documentation, multiple candidate experience reports
