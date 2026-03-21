# KCSA Practice Questions

40 practice questions organized by exam domain. Each question includes 4 options, the correct answer, and a detailed explanation covering why the correct answer is right AND why each wrong answer is wrong.

**Domain distribution mirrors exam weights:**
- Overview of Cloud Native Security (14%) — 6 questions
- Kubernetes Cluster Component Security (22%) — 9 questions
- Kubernetes Security Fundamentals (22%) — 9 questions
- Kubernetes Threat Model (16%) — 6 questions
- Platform Security (16%) — 6 questions
- Compliance and Security Frameworks (10%) — 4 questions

**Difficulty mix:** 30% Easy | 50% Medium | 20% Hard

---

## Domain 1: Overview of Cloud Native Security (14%)

### Question 1 — 4Cs Model (Easy)

**Domain:** Cloud Native Security

Which of the following correctly lists the 4Cs of Cloud Native Security from outermost to innermost layer?

A) Code, Container, Cluster, Cloud
B) Cloud, Cluster, Container, Code
C) Cloud, Container, Cluster, Code
D) Cluster, Cloud, Code, Container

<details>
<summary>Answer</summary>

**Correct: B) Cloud, Cluster, Container, Code**

The 4Cs model represents defense-in-depth with Cloud as the outermost layer (infrastructure), followed by Cluster (Kubernetes), Container (images and runtime), and Code (application) as the innermost layer. Each inner layer depends on the security of the layers beneath it. Answer A reverses the order. Answer C swaps Container and Cluster. Answer D has no logical ordering.
</details>

---

### Question 2 — SBOM Purpose (Easy)

**Domain:** Cloud Native Security

What is the primary purpose of a Software Bill of Materials (SBOM)?

A) To encrypt container images before pushing to a registry
B) To provide a structured inventory of all components, packages, and dependencies in software
C) To sign container images with a cryptographic key
D) To scan running containers for runtime threats

<details>
<summary>Answer</summary>

**Correct: B) To provide a structured inventory of all components, packages, and dependencies in software**

An SBOM is a machine-readable list of everything inside a software artifact — OS packages, application libraries, dependencies, and their versions. It enables rapid vulnerability response by allowing you to search for affected components across all your software. Encryption (A) is handled by TLS and encryption providers. Image signing (C) is done by tools like Cosign. Runtime threat scanning (D) is done by tools like Falco.
</details>

---

### Question 3 — Supply Chain Attack Vector (Medium)

**Domain:** Cloud Native Security

A CI/CD pipeline builds container images and pushes them to a registry. An attacker compromises the build server and modifies the Dockerfile to include a cryptominer. Which supply chain security measure would MOST effectively detect this attack?

A) Enabling Kubernetes audit logging
B) Running Falco on the production cluster
C) Verifying image signatures with an admission controller before deployment
D) Applying the Restricted Pod Security Standard

<details>
<summary>Answer</summary>

**Correct: C) Verifying image signatures with an admission controller before deployment**

If the build server is compromised and produces a tampered image, that image would not have a valid signature from the trusted signing key (assuming the signing key is stored separately from the build server). An admission controller verifying signatures (e.g., Kyverno verifyImages or Connaisseur) would reject the image at deployment time. Audit logging (A) records API server events but would not detect a tampered image. Falco (B) detects runtime anomalies but the cryptominer might only be detectable after it starts running. PSS (D) restricts pod capabilities but does not verify image integrity.
</details>

---

### Question 4 — Image Scanning Limitations (Medium)

**Domain:** Cloud Native Security

A team scans all container images with Trivy before deploying them. Which threat does image scanning NOT protect against?

A) Known CVEs in the base operating system packages
B) Vulnerable third-party application libraries
C) Zero-day vulnerabilities not yet in any CVE database
D) Outdated packages with published security advisories

<details>
<summary>Answer</summary>

**Correct: C) Zero-day vulnerabilities not yet in any CVE database**

Image scanners like Trivy compare installed packages and libraries against databases of known vulnerabilities (NVD, vendor advisories). A zero-day vulnerability, by definition, has not been publicly disclosed and is not in any vulnerability database — scanners cannot detect what they do not know about. Trivy can detect known OS CVEs (A), vulnerable application libraries (B), and outdated packages with published advisories (D).
</details>

---

### Question 5 — SLSA Framework (Hard)

**Domain:** Cloud Native Security

In the SLSA (Supply-chain Levels for Software Artifacts) framework, what distinguishes SLSA Level 3 from SLSA Level 2?

A) SLSA Level 3 requires the build process to be documented
B) SLSA Level 3 requires the build platform to be hardened and provenance to be non-forgeable
C) SLSA Level 3 requires two-person review of all code changes
D) SLSA Level 3 requires vulnerability scanning of all build artifacts

<details>
<summary>Answer</summary>

**Correct: B) SLSA Level 3 requires the build platform to be hardened and provenance to be non-forgeable**

SLSA Level 2 requires a build service that generates provenance (build metadata). SLSA Level 3 goes further — the build platform itself must be hardened against tampering, and the provenance metadata must be non-forgeable (cannot be created or modified outside the build platform). Documented build process (A) is SLSA Level 1. Two-person review (C) is SLSA Level 4. Vulnerability scanning (D) is not a specific SLSA level requirement.
</details>

---

### Question 6 — Cosign vs Notary (Medium)

**Domain:** Cloud Native Security

How does Cosign store container image signatures?

A) In a separate centralized signature database
B) As OCI artifacts alongside images in the same container registry
C) As annotations on Kubernetes Deployment objects
D) In etcd alongside Kubernetes Secrets

<details>
<summary>Answer</summary>

**Correct: B) As OCI artifacts alongside images in the same container registry**

Cosign stores signatures as OCI (Open Container Initiative) artifacts in the same registry where the image is stored. This means signatures travel with the image — no separate infrastructure is needed. There is no centralized signature database (A). Signatures are not Kubernetes annotations (C) or stored in etcd (D). This OCI-based approach makes Cosign compatible with any OCI-compliant registry.
</details>

---

## Domain 2: Kubernetes Cluster Component Security (22%)

### Question 7 — API Server Authentication (Easy)

**Domain:** Cluster Component Security

Which statement about Kubernetes authentication is TRUE?

A) Kubernetes has a built-in user database for managing human users
B) Service accounts are Kubernetes-native objects, but user accounts are managed externally
C) All authentication in Kubernetes uses X.509 client certificates
D) The API server supports only one authentication method at a time

<details>
<summary>Answer</summary>

**Correct: B) Service accounts are Kubernetes-native objects, but user accounts are managed externally**

Kubernetes does not have a built-in user management system (A is wrong). Users are authenticated through external mechanisms: certificates, OIDC tokens, webhook token authentication, etc. Service accounts, however, are first-class Kubernetes objects created via the API. Multiple authentication methods can be configured simultaneously (D is wrong) — the first authenticator that succeeds is used. Not all authentication uses X.509 certificates (C is wrong) — OIDC, bearer tokens, and webhooks are also supported.
</details>

---

### Question 8 — etcd Encryption (Easy)

**Domain:** Cluster Component Security

By default, how are Kubernetes Secrets stored in etcd?

A) Encrypted with AES-256
B) Encrypted with the cluster's TLS certificates
C) Base64-encoded (not encrypted)
D) Stored as plaintext without any encoding

<details>
<summary>Answer</summary>

**Correct: C) Base64-encoded (not encrypted)**

By default, Kubernetes Secrets are stored in etcd as base64-encoded data. Base64 is an encoding scheme, not encryption — anyone with access to the encoded data can decode it trivially. AES-256 encryption (A) requires explicitly configuring an EncryptionConfiguration. TLS certificates (B) protect data in transit between the API server and etcd, but do not encrypt data at rest. The data is not completely plaintext (D) — it is base64-encoded, which provides no security but is technically different from raw plaintext.
</details>

---

### Question 9 — Authorization Modes (Medium)

**Domain:** Cluster Component Security

A Kubernetes cluster has `--authorization-mode=Node,RBAC` configured on the API server. A kubelet on worker node `node-1` attempts to read a Secret that is not used by any pod running on `node-1`. What happens?

A) The Node authorizer allows the request because kubelets have full cluster access
B) The Node authorizer denies the request because the Secret is not bound to a pod on `node-1`
C) RBAC allows the request because kubelets are cluster-admin by default
D) The request is allowed because authorization modes are evaluated independently

<details>
<summary>Answer</summary>

**Correct: B) The Node authorizer denies the request because the Secret is not bound to a pod on `node-1`**

The Node authorizer restricts kubelets to only access resources (Secrets, ConfigMaps, PVs) that are bound to pods scheduled on their node. A Secret not used by any pod on `node-1` is outside the kubelet's authorized scope. The Node authorizer does NOT give kubelets full access (A). Kubelets are NOT cluster-admin by default (C). Authorization modes are evaluated in order (D) — Node is checked first; if it denies, the request may still be passed to RBAC, but RBAC would also not grant a kubelet access to arbitrary Secrets unless explicitly configured.
</details>

---

### Question 10 — Admission Controller Purpose (Medium)

**Domain:** Cluster Component Security

What is the purpose of the `AlwaysPullImages` admission controller?

A) It ensures all images are scanned for vulnerabilities before deployment
B) It forces every container to pull its image from the registry on every pod start, preventing use of cached images
C) It requires all images to be signed with a trusted key
D) It blocks pods that use the `latest` image tag

<details>
<summary>Answer</summary>

**Correct: B) It forces every container to pull its image from the registry on every pod start, preventing use of cached images**

`AlwaysPullImages` mutates pod specs to set `imagePullPolicy: Always` on all containers. This prevents a scenario where a malicious user could deploy a pod using an image that happens to be cached on the node — without this admission controller, a user without registry credentials could use any cached image. It does not scan images (A), verify signatures (C), or block the `latest` tag (D).
</details>

---

### Question 11 — Kubelet Security (Medium)

**Domain:** Cluster Component Security

Which kubelet configuration setting exposes pod and node information without requiring authentication?

A) `--anonymous-auth=true`
B) `--read-only-port=10255`
C) `--authorization-mode=AlwaysAllow`
D) `--rotate-certificates=false`

<details>
<summary>Answer</summary>

**Correct: B) `--read-only-port=10255`**

The kubelet's read-only port (10255) serves pod lists, node stats, and spec information over HTTP without any authentication or authorization. Any network client that can reach port 10255 can query this information. `--anonymous-auth=true` (A) allows unauthenticated access to the kubelet's authenticated port (10250), but requests still go through authorization. `--authorization-mode=AlwaysAllow` (C) bypasses authorization checks on the authenticated port but still requires network access to port 10250. `--rotate-certificates=false` (D) disables certificate rotation but does not expose information.
</details>

---

### Question 12 — Container Runtime Security (Medium)

**Domain:** Cluster Component Security

An organization wants stronger container isolation than standard Linux namespaces and cgroups provide. Which approach provides the strongest isolation?

A) Using seccomp profiles to filter system calls
B) Running containers with `readOnlyRootFilesystem: true`
C) Using Kata Containers to run each pod in a lightweight virtual machine
D) Enabling AppArmor profiles for containers

<details>
<summary>Answer</summary>

**Correct: C) Using Kata Containers to run each pod in a lightweight virtual machine**

Kata Containers provides VM-level isolation by running each pod in its own lightweight virtual machine with a dedicated kernel. This provides a stronger security boundary than Linux namespaces/cgroups (shared kernel) because a kernel exploit in a Kata container does not compromise the host. seccomp (A) and AppArmor (D) add additional restrictions but still share the host kernel. Read-only root filesystem (B) prevents file modification but does not provide isolation.
</details>

---

### Question 13 — Control Plane Communication (Hard)

**Domain:** Cluster Component Security

In a properly configured Kubernetes cluster, which component communicates directly with etcd?

A) The kubelet
B) The kube-scheduler
C) The kube-apiserver
D) The kube-proxy

<details>
<summary>Answer</summary>

**Correct: C) The kube-apiserver**

The API server is the ONLY component that communicates directly with etcd. All other components (kubelet, scheduler, controller manager, kube-proxy) interact with cluster state exclusively through the API server. This is a fundamental security design — it creates a single point of access control for all cluster state. The kubelet (A) communicates with the API server, not etcd. The scheduler (B) watches the API server for unscheduled pods. kube-proxy (D) watches the API server for Service and Endpoint changes.
</details>

---

### Question 14 — API Server Hardening (Hard)

**Domain:** Cluster Component Security

An organization's security audit finds that the Kubernetes API server accepts anonymous requests. Which flag must be set to remediate this?

A) `--enable-admission-plugins=AlwaysDeny`
B) `--anonymous-auth=false`
C) `--authorization-mode=RBAC`
D) `--insecure-port=0`

<details>
<summary>Answer</summary>

**Correct: B) `--anonymous-auth=false`**

Setting `--anonymous-auth=false` disables anonymous authentication, requiring all API server requests to present valid credentials. `AlwaysDeny` admission plugin (A) would deny ALL requests, not just anonymous ones — it would make the cluster unusable. `--authorization-mode=RBAC` (C) controls what authenticated identities can do but does not prevent anonymous authentication. `--insecure-port=0` (D) disables the unauthenticated HTTP port (deprecated and disabled by default in modern versions), but does not affect anonymous access to the authenticated HTTPS port.
</details>

---

### Question 15 — Encryption Provider Configuration (Hard)

**Domain:** Cluster Component Security

An `EncryptionConfiguration` file lists providers in this order: `aescbc`, `identity`. When reading an existing Secret that was stored before encryption was enabled, which provider handles the read?

A) `aescbc` — because it is listed first
B) `identity` — because the Secret was stored without encryption
C) The read fails because the Secret was not encrypted with `aescbc`
D) Both providers attempt decryption in parallel

<details>
<summary>Answer</summary>

**Correct: B) `identity` — because the Secret was stored without encryption**

When reading data, Kubernetes tries each provider in order until one successfully decrypts the data. The first provider (`aescbc`) attempts to decrypt but fails because the data was not encrypted with AES-CBC. The second provider (`identity`) succeeds because `identity` is a passthrough — it reads data as-is without decryption, which works for data that was stored unencrypted. The read does NOT fail (C). Providers are tried sequentially, not in parallel (D). The first provider is used for WRITING new data; for reading, all providers are tried in order until one succeeds (A is wrong for reads).
</details>

---

## Domain 3: Kubernetes Security Fundamentals (22%)

### Question 16 — RBAC Scope (Easy)

**Domain:** Security Fundamentals

What is the difference between a Role and a ClusterRole in Kubernetes RBAC?

A) A Role can only be used with RoleBindings; a ClusterRole can only be used with ClusterRoleBindings
B) A Role defines permissions within a single namespace; a ClusterRole defines permissions cluster-wide or for cluster-scoped resources
C) A Role applies to pods; a ClusterRole applies to nodes
D) There is no difference — they are interchangeable

<details>
<summary>Answer</summary>

**Correct: B) A Role defines permissions within a single namespace; a ClusterRole defines permissions cluster-wide or for cluster-scoped resources**

A Role is namespace-scoped — it can only grant access to resources within the namespace where it is created. A ClusterRole is cluster-scoped — it can grant access to resources in all namespaces or to cluster-scoped resources (nodes, namespaces, PersistentVolumes). Answer A is wrong because a RoleBinding CAN reference a ClusterRole (scoping it to the RoleBinding's namespace). Roles and ClusterRoles are NOT resource-type-specific (C). They are NOT interchangeable (D) — they have fundamentally different scopes.
</details>

---

### Question 17 — Pod Security Standards (Easy)

**Domain:** Security Fundamentals

Which Pod Security Standard level allows a pod to run with `hostNetwork: true`?

A) Restricted
B) Baseline
C) Privileged
D) Both Baseline and Restricted

<details>
<summary>Answer</summary>

**Correct: C) Privileged**

Only the Privileged level allows `hostNetwork: true`. The Baseline level blocks `hostNetwork`, `hostPID`, and `hostIPC` because these allow containers to share the host's namespace, which is a significant security risk. The Restricted level is even more restrictive than Baseline. Therefore, neither Baseline (B), Restricted (A), nor both together (D) allow `hostNetwork`.
</details>

---

### Question 18 — Network Policy Behavior (Medium)

**Domain:** Security Fundamentals

A namespace has no NetworkPolicies. What is the default network behavior for pods in that namespace?

A) All ingress is denied; all egress is allowed
B) All ingress is allowed; all egress is denied
C) All ingress and egress traffic is allowed
D) All ingress and egress traffic is denied

<details>
<summary>Answer</summary>

**Correct: C) All ingress and egress traffic is allowed**

By default, Kubernetes does not restrict network traffic. Without any NetworkPolicy in a namespace, all pods can send and receive traffic from any source. This is the "default allow all" behavior. NetworkPolicies are additive — you create them to restrict traffic. The implicit deny only takes effect for the policy types specified in a NetworkPolicy that selects a pod. None of the deny options (A, B, D) are the default behavior.
</details>

---

### Question 19 — RoleBinding with ClusterRole (Medium)

**Domain:** Security Fundamentals

A RoleBinding in namespace `production` references a ClusterRole named `secret-reader` that grants `get`, `list`, `watch` on Secrets. User `alice` is a subject in this RoleBinding. What can Alice do?

A) Read Secrets in all namespaces
B) Read Secrets only in the `production` namespace
C) Read Secrets in `production` and `default` namespaces
D) Nothing — RoleBindings cannot reference ClusterRoles

<details>
<summary>Answer</summary>

**Correct: B) Read Secrets only in the `production` namespace**

A RoleBinding scopes any referenced Role or ClusterRole to the RoleBinding's namespace. Even though `secret-reader` is a ClusterRole, the RoleBinding in `production` limits Alice's access to Secrets in only the `production` namespace. This is a valid and common pattern (D is wrong) — it allows reusing a single ClusterRole across multiple namespaces via RoleBindings. Alice cannot read Secrets in all namespaces (A) or in other specific namespaces (C) unless additional RoleBindings exist.
</details>

---

### Question 20 — Secrets Security (Medium)

**Domain:** Security Fundamentals

Why is mounting a Secret as a volume considered more secure than exposing it as an environment variable?

A) Volumes are encrypted; environment variables are not
B) Environment variables appear in `kubectl describe pod` output, process listings, and crash dumps, while volume-mounted files do not
C) Volume-mounted Secrets are automatically rotated; environment variable Secrets are not
D) There is no security difference — both are equally secure

<details>
<summary>Answer</summary>

**Correct: B) Environment variables appear in `kubectl describe pod` output, process listings, and crash dumps, while volume-mounted files do not**

Environment variables are visible in the pod spec (via `kubectl describe pod`), in the process environment (`/proc/<pid>/environ`), and may be captured in application crash dumps or error logs. Volume-mounted Secrets are accessible only by reading the file inside the container, making them less likely to be unintentionally exposed. Volumes are NOT automatically encrypted (A). Volume-mounted Secrets CAN be automatically updated when the source Secret changes, but this is not the primary security benefit (C). There IS a meaningful security difference (D).
</details>

---

### Question 21 — SecurityContext (Medium)

**Domain:** Security Fundamentals

A pod spec has `runAsNonRoot: true` set at the pod level, but one container has `runAsUser: 0` set at the container level. What happens when the pod is created?

A) The pod is created successfully — container-level settings override pod-level settings
B) The pod fails to start because `runAsUser: 0` (root) conflicts with `runAsNonRoot: true`
C) The pod is created but the container runs as a non-root user, ignoring `runAsUser: 0`
D) The pod is created with a warning but runs as root

<details>
<summary>Answer</summary>

**Correct: B) The pod fails to start because `runAsUser: 0` (root) conflicts with `runAsNonRoot: true`**

While container-level SecurityContext settings do override pod-level settings in general, `runAsNonRoot: true` is a validation constraint. When the kubelet detects that the effective user ID is 0 (root), it refuses to start the container, regardless of whether `runAsUser: 0` was set at the container level. The validation fails because the final result would be running as root, which `runAsNonRoot` explicitly prohibits. The pod does not silently succeed (A, D) or ignore the explicit setting (C).
</details>

---

### Question 22 — Service Account Best Practices (Medium)

**Domain:** Security Fundamentals

A pod does not need to communicate with the Kubernetes API server. Which setting should be applied to reduce its attack surface?

A) `serviceAccountName: cluster-admin`
B) `automountServiceAccountToken: false`
C) `hostNetwork: true`
D) `privileged: true`

<details>
<summary>Answer</summary>

**Correct: B) `automountServiceAccountToken: false`**

Setting `automountServiceAccountToken: false` prevents the kubelet from mounting the service account token into the pod. Since the pod does not need API server access, there is no reason to provide it with a credential that could be stolen and misused. `cluster-admin` (A) is a ClusterRole, not a setting to reduce attack surface — it would massively increase the attack surface. `hostNetwork` (C) and `privileged` (D) both INCREASE the attack surface rather than reducing it.
</details>

---

### Question 23 — NetworkPolicy AND vs OR Logic (Hard)

**Domain:** Security Fundamentals

Consider this NetworkPolicy ingress rule:

```yaml
ingress:
- from:
  - namespaceSelector:
      matchLabels:
        env: production
    podSelector:
      matchLabels:
        role: frontend
```

Which traffic does this allow?

A) All pods in namespaces labeled `env=production` OR all pods labeled `role=frontend` in any namespace
B) Pods labeled `role=frontend` in namespaces labeled `env=production` (both conditions must match)
C) All pods in namespaces labeled `env=production` AND all pods labeled `role=frontend` in the local namespace
D) Only pods in the same namespace labeled `role=frontend`

<details>
<summary>Answer</summary>

**Correct: B) Pods labeled `role=frontend` in namespaces labeled `env=production` (both conditions must match)**

When `namespaceSelector` and `podSelector` are in the SAME `from` entry (same list item, no `-` before `podSelector`), they are combined with AND logic. Both conditions must be true: the source pod must have label `role=frontend` AND be in a namespace with label `env=production`. If they were SEPARATE `from` entries (each starting with `-`), it would be OR logic (A). Answer C misinterprets the AND — it is not "all pods in production namespaces AND all frontend pods." Answer D ignores the `namespaceSelector`.
</details>

---

### Question 24 — PSA Enforcement Modes (Hard)

**Domain:** Security Fundamentals

A namespace has these labels:
```
pod-security.kubernetes.io/enforce: baseline
pod-security.kubernetes.io/warn: restricted
```

A user deploys a pod that runs as root but does NOT use `hostNetwork`. What happens?

A) The pod is rejected because it violates the restricted level
B) The pod is created, and the user receives a warning that it violates the restricted level
C) The pod is rejected because it violates the baseline level
D) The pod is created with no warnings

<details>
<summary>Answer</summary>

**Correct: B) The pod is created, and the user receives a warning that it violates the restricted level**

Running as root is allowed under the Baseline level but violates the Restricted level. Since `enforce` is set to `baseline`, the pod passes enforcement (no `hostNetwork`, no `hostPID`, etc.). Since `warn` is set to `restricted`, the API server returns a warning to the user indicating the pod violates the restricted standard (running as root). The pod is NOT rejected (A, C) because the enforce level is baseline, not restricted. The user DOES receive a warning (D is wrong) because warn is set to restricted.
</details>

---

## Domain 4: Kubernetes Threat Model (16%)

### Question 25 — STRIDE Classification (Easy)

**Domain:** Threat Model

An attacker modifies a container image in a registry by replacing a legitimate tag with a malicious version. Which STRIDE category does this fall under?

A) Spoofing
B) Tampering
C) Information Disclosure
D) Denial of Service

<details>
<summary>Answer</summary>

**Correct: B) Tampering**

Tampering involves unauthorized modification of data. Replacing a legitimate container image tag with a malicious version is a direct modification of a trusted artifact. Spoofing (A) would be impersonating an identity, not modifying data. Information Disclosure (C) would be exposing data, not modifying it. Denial of Service (D) would be making the service unavailable, which is not the primary impact described.
</details>

---

### Question 26 — Attack Vector Identification (Easy)

**Domain:** Threat Model

A Kubernetes cluster has the API server accessible from the internet with `--anonymous-auth=true`. Which type of attack is this cluster most vulnerable to?

A) Supply chain attack
B) Unauthorized access to cluster resources via the API server
C) Container image vulnerability exploitation
D) DNS spoofing within the cluster

<details>
<summary>Answer</summary>

**Correct: B) Unauthorized access to cluster resources via the API server**

An internet-exposed API server with anonymous authentication enabled allows anyone on the internet to make requests to the Kubernetes API. Even with RBAC, the `system:anonymous` user may have default permissions that expose cluster information. This is a direct unauthorized access vector. Supply chain attacks (A) target the software delivery pipeline. Image vulnerability exploitation (C) requires deploying vulnerable images. DNS spoofing (D) is an internal cluster attack.
</details>

---

### Question 27 — Persistence Technique (Medium)

**Domain:** Threat Model

An attacker gains access to a Kubernetes cluster and creates a CronJob that runs every 5 minutes to exfiltrate environment variables from all pods. This is an example of which MITRE ATT&CK tactic?

A) Initial Access
B) Persistence
C) Discovery
D) Credential Access

<details>
<summary>Answer</summary>

**Correct: B) Persistence**

A CronJob that runs on a schedule provides the attacker with a mechanism that survives pod restarts and continues executing even if the attacker's initial access point is closed. This is Persistence — maintaining a foothold in the environment. The Initial Access (A) was achieved before the CronJob was created. Discovery (C) is about mapping the environment. While the CronJob collects environment variables (which may include credentials), the CronJob itself is the persistence mechanism, not the credential access (D).
</details>

---

### Question 28 — Lateral Movement (Medium)

**Domain:** Threat Model

An attacker compromises a pod in the `frontend` namespace. The pod's service account has a ClusterRoleBinding with `get` and `list` permissions on Secrets across all namespaces. Which lateral movement technique does this enable?

A) The attacker can modify RBAC policies to gain admin access
B) The attacker can read Secrets in all namespaces, potentially obtaining database credentials and API keys for other services
C) The attacker can execute commands in pods in other namespaces
D) The attacker can modify the API server configuration

<details>
<summary>Answer</summary>

**Correct: B) The attacker can read Secrets in all namespaces, potentially obtaining database credentials and API keys for other services**

With `get` and `list` on Secrets across all namespaces, the attacker can enumerate and read Secrets containing database passwords, API keys, TLS certificates, and other credentials. These credentials enable access to databases, external services, and potentially other clusters — classic lateral movement. The attacker cannot modify RBAC (A) because they only have `get`/`list`, not `create`/`update`. They cannot exec into pods (C) without separate permissions. They cannot modify the API server (D) without access to the control plane node.
</details>

---

### Question 29 — MITRE ATT&CK Mapping (Hard)

**Domain:** Threat Model

An attacker deploys a mutating admission webhook that injects a sidecar container into every new pod. The sidecar reads the pod's service account token and sends it to an external server. Which MITRE ATT&CK tactics does this attack combine?

A) Persistence + Credential Access
B) Initial Access + Execution
C) Discovery + Lateral Movement
D) Privilege Escalation + Defense Evasion

<details>
<summary>Answer</summary>

**Correct: A) Persistence + Credential Access**

The mutating webhook is a Persistence mechanism — it automatically injects malicious code into every new pod, surviving individual pod deletions and deployments. The sidecar reading service account tokens is Credential Access — harvesting authentication credentials. Initial Access (B) was already achieved before the webhook was created. Discovery (C) is about mapping the environment, not credential theft. While the attack has elements of privilege escalation, the primary tactics are Persistence (webhook) and Credential Access (token theft).
</details>

---

### Question 30 — Cloud Metadata Attack (Hard)

**Domain:** Threat Model

An attacker in a pod on AWS accesses `http://169.254.169.254/latest/meta-data/iam/security-credentials/`. What information can they obtain, and which STRIDE category does this represent?

A) Container logs; Repudiation
B) IAM role temporary credentials (access key, secret key, session token); Information Disclosure
C) The kubelet's TLS certificate; Tampering
D) Other pod IP addresses; Denial of Service

<details>
<summary>Answer</summary>

**Correct: B) IAM role temporary credentials (access key, secret key, session token); Information Disclosure**

The AWS Instance Metadata Service (IMDS) at `169.254.169.254` provides IAM role credentials to the instance. If a pod can reach this endpoint, it can obtain the node's IAM role credentials — temporary access key, secret access key, and session token. This is Information Disclosure under STRIDE — sensitive credentials are exposed to an unauthorized party. These credentials can then be used to access AWS services (S3, RDS, etc.) that the node's IAM role has permissions for. The metadata endpoint does not serve container logs (A), kubelet certificates (C), or pod IPs (D).
</details>

---

## Domain 5: Platform Security (16%)

### Question 31 — OPA/Gatekeeper vs Kyverno (Easy)

**Domain:** Platform Security

What is the key difference between OPA/Gatekeeper and Kyverno as Kubernetes policy engines?

A) OPA/Gatekeeper can only validate; Kyverno can validate and mutate
B) OPA/Gatekeeper uses Rego for policies; Kyverno uses standard Kubernetes YAML
C) OPA/Gatekeeper is a CNCF project; Kyverno is not
D) OPA/Gatekeeper supports image verification; Kyverno does not

<details>
<summary>Answer</summary>

**Correct: B) OPA/Gatekeeper uses Rego for policies; Kyverno uses standard Kubernetes YAML**

The primary distinction is the policy language. OPA/Gatekeeper requires policies to be written in Rego, a purpose-built policy language with a learning curve. Kyverno policies are written as Kubernetes custom resources using standard YAML — no new language required. Both can validate AND mutate (A is wrong). Both are CNCF projects (C is wrong — Kyverno is a CNCF incubating project). Kyverno has built-in image verification, and Gatekeeper can verify images via external data sources (D is misleading).
</details>

---

### Question 32 — Falco Capabilities (Easy)

**Domain:** Platform Security

Which of the following is a capability of Falco?

A) Blocking a process from executing inside a container
B) Detecting that a shell was spawned inside a running container and generating an alert
C) Scanning container images for known CVEs before deployment
D) Encrypting network traffic between pods

<details>
<summary>Answer</summary>

**Correct: B) Detecting that a shell was spawned inside a running container and generating an alert**

Falco monitors system calls (syscalls) at runtime and generates alerts when rules are triggered. Detecting a shell spawn in a container is one of Falco's default rules. Falco is a detection tool, NOT a prevention/blocking tool (A). Image scanning (C) is done by Trivy, Grype, or Clair. Network encryption (D) is provided by service meshes or Cilium, not Falco.
</details>

---

### Question 33 — Service Mesh mTLS (Medium)

**Domain:** Platform Security

What is the difference between TLS and mTLS (mutual TLS) in a service mesh context?

A) TLS encrypts traffic; mTLS does not
B) TLS authenticates only the server to the client; mTLS authenticates both the server and the client to each other
C) TLS works within a cluster; mTLS works across clusters
D) TLS is automatic; mTLS requires manual certificate management

<details>
<summary>Answer</summary>

**Correct: B) TLS authenticates only the server to the client; mTLS authenticates both the server and the client to each other**

In standard TLS, the client verifies the server's identity via its certificate, but the server does not verify the client. In mTLS, both parties present and verify certificates — the server authenticates the client AND the client authenticates the server. This provides both encryption AND mutual authentication. Both TLS and mTLS encrypt traffic (A is wrong). Both can work within or across clusters (C is wrong). In a service mesh, mTLS is typically automatic with mesh-managed certificates (D is wrong — the manual certificate management distinction is incorrect).
</details>

---

### Question 34 — Admission Controller Types (Medium)

**Domain:** Platform Security

In what order are admission controllers invoked during a Kubernetes API request?

A) Validating → Mutating → Authentication → Authorization
B) Authentication → Authorization → Mutating → Validating
C) Mutating → Validating → Authentication → Authorization
D) Authentication → Mutating → Authorization → Validating

<details>
<summary>Answer</summary>

**Correct: B) Authentication → Authorization → Mutating → Validating**

The request flow is: Authentication (who are you?) → Authorization (are you allowed?) → Mutating Admission (modify the request if needed) → Validating Admission (accept or reject the final form). Mutating comes before Validating because validators should check the final, mutated form of the request. All other orderings (A, C, D) are incorrect — authentication and authorization always happen before any admission controller.
</details>

---

### Question 35 — Trivy Capabilities (Medium)

**Domain:** Platform Security

Which of the following can Trivy scan? (Select the BEST answer)

A) Only container images for OS package vulnerabilities
B) Container images, filesystems, Git repositories, IaC files, and Kubernetes clusters
C) Only Kubernetes YAML files for misconfigurations
D) Only running containers for runtime threats

<details>
<summary>Answer</summary>

**Correct: B) Container images, filesystems, Git repositories, IaC files, and Kubernetes clusters**

Trivy is a comprehensive security scanner that goes far beyond just image scanning. It can scan container images (OS packages and application dependencies), local filesystems, Git repositories, Infrastructure as Code files (Terraform, CloudFormation, Kubernetes YAML), and running Kubernetes clusters for misconfigurations and vulnerabilities. It is NOT limited to images only (A) or YAML only (C). Trivy does not monitor runtime behavior like Falco (D) — it performs static analysis.
</details>

---

### Question 36 — Policy Enforcement Scenario (Hard)

**Domain:** Platform Security

An organization wants to ensure that: (1) no pod can use the `latest` image tag, (2) all pods have resource limits, and (3) all container images must be signed with Cosign. Which tooling combination achieves ALL three requirements?

A) Pod Security Admission alone
B) OPA/Gatekeeper for requirements 1 and 2, plus Kyverno for requirement 3
C) Kyverno alone (validate policies for 1 and 2, verifyImages for 3)
D) Falco for all three requirements

<details>
<summary>Answer</summary>

**Correct: C) Kyverno alone (validate policies for 1 and 2, verifyImages for 3)**

Kyverno can handle all three requirements: validate policies can block pods using the `latest` tag and pods without resource limits; the `verifyImages` policy type can verify Cosign signatures on container images. PSA (A) enforces Pod Security Standards but cannot check image tags, resource limits, or image signatures. OPA/Gatekeeper + Kyverno (B) would work but is unnecessarily complex — Kyverno alone covers all requirements. Falco (D) is a detection tool that cannot block deployments.
</details>

---

## Domain 6: Compliance and Security Frameworks (10%)

### Question 37 — CIS Benchmark Levels (Easy)

**Domain:** Compliance

What is the difference between CIS Benchmark Level 1 and Level 2 for Kubernetes?

A) Level 1 is for development clusters; Level 2 is for production clusters
B) Level 1 is basic security with minimal performance impact; Level 2 is defense-in-depth that may impact functionality
C) Level 1 covers the control plane; Level 2 covers worker nodes
D) Level 1 is automated checks; Level 2 is manual checks

<details>
<summary>Answer</summary>

**Correct: B) Level 1 is basic security with minimal performance impact; Level 2 is defense-in-depth that may impact functionality**

CIS Benchmark Level 1 recommendations are practical security settings that can be applied to all environments with minimal impact on performance or functionality. Level 2 recommendations provide additional defense-in-depth but may affect usability or performance — they are recommended for high-security environments. The distinction is NOT about dev/prod (A), control plane/workers (C), or automated/manual (D).
</details>

---

### Question 38 — NIST CSF Functions (Medium)

**Domain:** Compliance

Match the security activity to its NIST Cybersecurity Framework function: "An organization implements RBAC and Network Policies in their Kubernetes cluster."

A) Identify
B) Protect
C) Detect
D) Respond

<details>
<summary>Answer</summary>

**Correct: B) Protect**

Implementing RBAC and Network Policies are protective safeguards — they prevent unauthorized access and restrict network communication. This maps to the Protect function of the NIST CSF. Identify (A) is about understanding assets and risks (inventory, risk assessment). Detect (C) is about identifying security events (monitoring, alerting). Respond (D) is about actions taken after an incident (containment, communication).
</details>

---

### Question 39 — Audit Logging Levels (Medium)

**Domain:** Compliance

A compliance auditor requires that all API requests to access Secrets must log the request metadata AND the request body (to know which Secret was requested). Which Kubernetes audit logging level satisfies this requirement?

A) None
B) Metadata
C) Request
D) RequestResponse

<details>
<summary>Answer</summary>

**Correct: C) Request**

The Request audit level logs request metadata (user, timestamp, resource, verb) AND the request body. This captures which Secret was requested, satisfying the auditor's requirement. None (A) logs nothing. Metadata (B) logs only metadata without the request body — the auditor would not see which specific Secret was accessed. RequestResponse (D) would also work (it logs everything) but is more than required and generates significantly more log volume. The MINIMUM level that satisfies the requirement is Request.
</details>

---

### Question 40 — SOC 2 and Kubernetes (Hard)

**Domain:** Compliance

An organization is preparing for a SOC 2 Type II audit. Which combination of Kubernetes controls demonstrates the "Security" Trust Service Criterion?

A) PodDisruptionBudgets and horizontal pod autoscaling
B) RBAC with least privilege, Network Policies, etcd encryption at rest, and audit logging
C) Resource quotas and LimitRanges
D) Rolling update strategy and readiness probes

<details>
<summary>Answer</summary>

**Correct: B) RBAC with least privilege, Network Policies, etcd encryption at rest, and audit logging**

The SOC 2 Security criterion requires controls that protect against unauthorized access. RBAC enforces authorization, Network Policies restrict network access, etcd encryption protects data at rest, and audit logging provides an evidence trail. PodDisruptionBudgets and autoscaling (A) relate to the Availability criterion, not Security. Resource quotas and LimitRanges (C) relate to resource management, not security controls. Rolling updates and readiness probes (D) relate to availability and processing integrity.
</details>

---

## Scoring Guide

After completing all 40 questions, calculate your score:

| Score | Assessment | Action |
|-------|-----------|--------|
| **35-40 correct (88-100%)** | Exam ready | Schedule your exam within the next week |
| **30-34 correct (75-85%)** | Almost ready | Review incorrect answers, retake in 3-5 days |
| **24-29 correct (60-73%)** | Needs more study | Focus on weak domains for 1-2 weeks, then retake |
| **Below 24 (< 60%)** | Not ready | Complete a structured course before attempting more practice |

### Domain-Specific Scoring

Track your score by domain to identify weak areas:

| Domain | Questions | Your Score | Target |
|--------|-----------|------------|--------|
| Cloud Native Security | Q1-Q6 | __ / 6 | 5+ |
| Cluster Component Security | Q7-Q15 | __ / 9 | 7+ |
| Security Fundamentals | Q16-Q24 | __ / 9 | 7+ |
| Threat Model | Q25-Q30 | __ / 6 | 5+ |
| Platform Security | Q31-Q36 | __ / 6 | 5+ |
| Compliance | Q37-Q40 | __ / 4 | 3+ |
| **Total** | **Q1-Q40** | **__ / 40** | **30+** |
