# KCSA Exam Topics Deep Dive

A comprehensive breakdown of each KCSA exam domain with concepts, security tools, tricky areas, and sample questions. Domains are ordered by weight — study the heaviest domains first.

---

## Domain 2: Kubernetes Cluster Component Security (22%)

### What It Covers

Security of the Kubernetes control plane and node components — how each component can be hardened, what happens when each is compromised, and the authentication/authorization chain.

### Key Concepts

#### API Server Authentication

The API server is the front door to the cluster. Every request must be authenticated before it is authorized.

**Authentication mechanisms:**

| Method | How It Works | Use Case |
|--------|-------------|----------|
| **X.509 Client Certificates** | Client presents a certificate signed by the cluster CA | Service-to-service (kubelet, scheduler, controller-manager) |
| **Bearer Tokens (Static)** | Token passed in Authorization header | Legacy — avoid in production |
| **Service Account Tokens** | JWT mounted into pods at `/var/run/secrets/kubernetes.io/serviceaccount/token` | Pod-to-API-server communication |
| **OIDC (OpenID Connect)** | External identity provider issues tokens | Human users via IdP (Okta, Azure AD, Google) |
| **Webhook Token Auth** | API server calls external service to validate token | Custom authentication integrations |
| **Bootstrap Tokens** | Short-lived tokens for node bootstrap | `kubeadm join` operations |

**Key exam points:**
- Kubernetes does NOT have a built-in user management system — it relies on external identity sources
- Service accounts are Kubernetes-native; user accounts are not
- Anonymous authentication (`--anonymous-auth=false`) should be disabled in production
- Multiple authenticators can be configured — the first one that succeeds wins

#### API Server Authorization

After authentication, authorization determines what the identity can do.

**Authorization modes (evaluated in order, first allow/deny wins):**

| Mode | Description |
|------|-------------|
| **RBAC** | Role-Based Access Control — most common and recommended |
| **ABAC** | Attribute-Based Access Control — legacy, file-based, requires API server restart to update |
| **Webhook** | Delegates authorization to external service |
| **Node** | Special-purpose authorizer for kubelet requests |
| **AlwaysAllow / AlwaysDeny** | Testing only — never in production |

**Key exam points:**
- The `--authorization-mode` flag on the API server determines which modes are active
- Typical production configuration: `--authorization-mode=Node,RBAC`
- ABAC requires restarting the API server for policy changes — RBAC does not
- Node authorizer restricts kubelets to only read/write resources related to their own node

#### API Server Admission Control

After authentication and authorization, admission controllers can mutate or reject requests.

**Request flow:**
```
Client Request → Authentication → Authorization → Mutating Admission → Validating Admission → etcd
```

**Critical admission controllers:**
- **PodSecurity** — enforces Pod Security Standards at the namespace level
- **NodeRestriction** — prevents kubelets from modifying resources not bound to their node
- **LimitRanger** — enforces default resource limits
- **ResourceQuota** — enforces namespace-level resource quotas
- **ServiceAccount** — auto-mounts service account tokens into pods
- **AlwaysPullImages** — forces image pull on every pod start (prevents cached image attacks)

#### etcd Security

etcd stores all cluster state. Compromising etcd means compromising the entire cluster.

**Hardening requirements:**
- **Encryption at rest:** Enable `EncryptionConfiguration` to encrypt Secrets (and optionally other resources) stored in etcd
- **TLS for client-server communication:** etcd should only accept connections over TLS (`--cert-file`, `--key-file`, `--trusted-ca-file`)
- **TLS for peer communication:** etcd cluster members should communicate over TLS (`--peer-cert-file`, `--peer-key-file`)
- **Access restriction:** Only the API server should have network access to etcd (port 2379)
- **Regular backups:** `etcdctl snapshot save` with encrypted storage

**Key exam points:**
- By default, Kubernetes Secrets are stored in etcd as base64-encoded (NOT encrypted)
- Enabling encryption at rest requires an `EncryptionConfiguration` file and the `--encryption-provider-config` API server flag
- Supported encryption providers: `aescbc`, `aesgcm`, `secretbox`, `kms` (KMS is strongest — uses external key management)
- The `identity` provider means no encryption (passthrough)

#### Kubelet Security

The kubelet is the agent running on every node. It has significant power — it can create, modify, and delete pods on its node.

**Hardening measures:**
- **Disable anonymous authentication:** `--anonymous-auth=false`
- **Enable webhook authorization:** `--authorization-mode=Webhook` (kubelet defers to API server)
- **Disable read-only port:** `--read-only-port=0` (the read-only port 10255 exposes pod/node info without auth)
- **Rotate certificates:** `--rotate-certificates=true`
- **Protect the kubelet API:** Port 10250 (authenticated) should be the only open kubelet port
- **NodeRestriction admission controller:** Limits what the kubelet can do via the API server

#### Container Runtime Security

The container runtime (containerd, CRI-O) executes containers. Its security posture directly affects workload isolation.

**Key concepts:**
- **Runtime classes:** `RuntimeClass` objects allow running workloads with different runtimes (e.g., gVisor/runsc for sandboxed containers, Kata Containers for VM-level isolation)
- **containerd vs CRI-O:** Both are CRI-compliant; CRI-O is purpose-built for Kubernetes
- **Sandboxed runtimes:** gVisor intercepts syscalls in user space; Kata Containers runs each pod in a lightweight VM
- **Read-only root filesystem:** Setting `readOnlyRootFilesystem: true` prevents runtime file modification

#### kube-proxy Security

kube-proxy manages network rules for Service communication.

**Key points:**
- kube-proxy operates in iptables or IPVS mode
- In iptables mode, compromising kube-proxy can allow traffic redirection
- kube-proxy should run with minimal privileges
- Cilium can replace kube-proxy entirely (`--kube-proxy-replacement=true`), reducing the attack surface

#### Control Plane Communication Security

**Key exam points:**
- All control plane components communicate over TLS
- The API server is the single point of communication — no component talks directly to another
- kubelet-to-API-server communication uses client certificates or bootstrap tokens
- Scheduler and controller-manager use kubeconfig files with embedded credentials

### Tricky Areas

- **Authentication vs Authorization confusion:** Authentication proves identity; authorization determines permissions. The exam tests whether you understand the sequence: AuthN → AuthZ → Admission
- **etcd encryption misconception:** Base64 encoding (default for Secrets) is NOT encryption. The exam will test whether you know that enabling encryption at rest is a separate, explicit configuration
- **Kubelet ports:** 10250 (authenticated API) vs 10255 (read-only, unauthenticated) — the exam expects you to know that 10255 should be disabled
- **Node authorizer purpose:** It does not authorize human users — it specifically limits kubelet access to resources on its own node

### Sample Questions

**Q1:** Which Kubernetes component stores all cluster state, and what is the primary security concern if it is accessed without encryption at rest configured?

A) The API server; attackers could modify running pods
B) etcd; Secrets would be stored as base64-encoded plaintext, readable by anyone with etcd access
C) The kubelet; node configurations would be exposed
D) The scheduler; pod placement decisions could be manipulated

<details>
<summary>Answer</summary>

**Correct: B)** etcd stores all cluster state, including Secrets. Without encryption at rest, Secrets are stored as base64-encoded text, which is trivially decodable. Anyone with direct etcd access (bypassing the API server) can read all Secrets. The API server (A) does not store state — it reads from etcd. The kubelet (C) does not store cluster-wide state. The scheduler (D) does not persist data.
</details>

**Q2:** What is the recommended `--authorization-mode` configuration for a production Kubernetes API server?

A) `--authorization-mode=AlwaysAllow`
B) `--authorization-mode=RBAC`
C) `--authorization-mode=Node,RBAC`
D) `--authorization-mode=ABAC,RBAC`

<details>
<summary>Answer</summary>

**Correct: C)** The recommended production configuration is `Node,RBAC`. The Node authorizer restricts kubelets to only access resources bound to their node. RBAC provides fine-grained access control for all other identities. AlwaysAllow (A) grants all requests — never production-appropriate. RBAC alone (B) is functional but misses the kubelet-specific restrictions. ABAC (D) is legacy and requires API server restarts for policy changes.
</details>

**Q3:** A kubelet has `--anonymous-auth=true` and `--read-only-port=10255` configured. Which security risks does this create?

A) Pods on the node can escalate to cluster admin
B) Anyone with network access to port 10255 can query pod and node information without authentication
C) The kubelet will ignore RBAC policies
D) etcd data will be accessible through the kubelet

<details>
<summary>Answer</summary>

**Correct: B)** Port 10255 is the kubelet's read-only port. When enabled, it serves pod lists, node stats, and spec information without requiring any authentication. Combined with `--anonymous-auth=true`, unauthenticated requests to port 10250 are also accepted. This does not directly enable cluster admin escalation (A), bypass RBAC (C), or expose etcd (D).
</details>

---

## Domain 3: Kubernetes Security Fundamentals (22%)

### What It Covers

Core security primitives built into Kubernetes — RBAC, Pod Security Standards, Network Policies, Secrets, SecurityContext, and Service Accounts.

### Key Concepts

#### RBAC (Role-Based Access Control)

RBAC is the primary authorization mechanism in Kubernetes. It connects identities (users, groups, service accounts) to permissions (verbs on resources).

**Four RBAC objects:**

| Object | Scope | Purpose |
|--------|-------|---------|
| **Role** | Namespace | Defines permissions within a single namespace |
| **ClusterRole** | Cluster-wide | Defines permissions across all namespaces or for cluster-scoped resources |
| **RoleBinding** | Namespace | Binds a Role or ClusterRole to subjects within a namespace |
| **ClusterRoleBinding** | Cluster-wide | Binds a ClusterRole to subjects across all namespaces |

**Critical RBAC rules for the exam:**
- A RoleBinding can reference a ClusterRole — it scopes the ClusterRole's permissions to the RoleBinding's namespace
- A ClusterRoleBinding with a ClusterRole grants permissions in ALL namespaces
- Verbs: `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`, `deletecollection`
- The `*` wildcard matches all resources or all verbs
- `escalate` and `bind` are special verbs that control whether a subject can create/modify Roles and RoleBindings with more permissions than they have

**Principle of Least Privilege in RBAC:**
- Never grant `*` verbs or `*` resources unless absolutely necessary
- Avoid ClusterRoleBindings for workload service accounts
- Use namespace-scoped Roles and RoleBindings by default
- Regularly audit RBAC with `kubectl auth can-i`

#### Pod Security Standards (PSS) and Pod Security Admission (PSA)

Pod Security Standards replaced PodSecurityPolicy (removed in v1.25). They define three security levels enforced via namespace labels.

**Three security levels:**

| Level | Description | Key Restrictions |
|-------|-------------|-----------------|
| **Privileged** | Unrestricted — allows everything | No restrictions; equivalent to no policy |
| **Baseline** | Minimally restrictive — prevents known privilege escalations | No `hostNetwork`, no `hostPID`, no `hostIPC`, no privileged containers, restricted volume types |
| **Restricted** | Highly restrictive — best practice hardening | Must run as non-root, must drop ALL capabilities, read-only root filesystem encouraged, seccomp profile required |

**Three enforcement modes (set as namespace labels):**

| Mode | Behavior |
|------|----------|
| **enforce** | Rejects pods that violate the level |
| **audit** | Allows the pod but records a violation in the audit log |
| **warn** | Allows the pod but returns a warning to the user |

**Label format:**
```
pod-security.kubernetes.io/<mode>: <level>
pod-security.kubernetes.io/<mode>-version: <k8s-version>
```

**Example:**
```
pod-security.kubernetes.io/enforce: restricted
pod-security.kubernetes.io/audit: restricted
pod-security.kubernetes.io/warn: restricted
```

**Key exam points:**
- PSA is built into Kubernetes — no external tools needed
- Labels are applied to namespaces, not to individual pods
- You can combine modes: enforce=baseline + warn=restricted (blocks baseline violations, warns on restricted violations)
- PodSecurityPolicy (PSP) was removed in Kubernetes v1.25 — the KCSA only tests PSA/PSS

#### Network Policies

Network Policies are Kubernetes-native firewall rules that control pod-to-pod and pod-to-external traffic.

**Key concepts:**
- By default, all pods can communicate with all other pods (no isolation)
- NetworkPolicy only takes effect when the CNI plugin supports it (Calico, Cilium, Weave — NOT Flannel)
- An empty `podSelector: {}` selects all pods in the namespace
- If no NetworkPolicy selects a pod, all traffic is allowed
- If ANY NetworkPolicy selects a pod, only explicitly allowed traffic passes (implicit deny for the policy types specified)

**Critical distinctions:**
- `policyTypes: [Ingress]` — controls incoming traffic; does NOT affect egress
- `policyTypes: [Egress]` — controls outgoing traffic; does NOT affect ingress
- `policyTypes: [Ingress, Egress]` — controls both directions
- AND vs OR logic in `from`/`to` rules:
  - Single `from` entry with both `namespaceSelector` and `podSelector` = AND (both must match)
  - Separate `from` entries = OR (either can match)

#### Secrets Management

Kubernetes Secrets store sensitive data (passwords, tokens, keys) separately from pod specs.

**Key security concerns:**
- Secrets are base64-encoded by default — NOT encrypted
- Without encryption at rest, Secrets in etcd are readable by anyone with etcd access
- Secrets are accessible to any pod in the same namespace unless restricted by RBAC
- Secret data is transmitted to nodes where pods need it — it passes through the network

**Best practices the exam tests:**
- Enable encryption at rest for etcd (`EncryptionConfiguration`)
- Use RBAC to restrict who can `get`, `list`, or `watch` Secrets
- Mount Secrets as volumes rather than environment variables (env vars appear in `kubectl describe pod`, process listings, and crash dumps)
- Consider external secret managers (Vault, AWS Secrets Manager) for production — Kubernetes Secrets alone are insufficient for high-security environments
- Use short-lived, projected service account tokens instead of static tokens

#### SecurityContext

SecurityContext defines privilege and access control settings at the pod or container level.

**Pod-level settings (apply to all containers):**
- `runAsUser` — UID the process runs as
- `runAsGroup` — GID for the process
- `runAsNonRoot` — reject the pod if the container would run as root
- `fsGroup` — GID for volume ownership
- `supplementalGroups` — additional GIDs
- `seccompProfile` — syscall filtering profile

**Container-level settings:**
- `allowPrivilegeEscalation` — whether a process can gain more privileges than its parent (should be `false`)
- `privileged` — gives the container full host access (should be `false`)
- `readOnlyRootFilesystem` — mounts the root filesystem as read-only
- `capabilities` — fine-grained Linux capability management (`add` / `drop`)

**Key exam point:** Container-level SecurityContext overrides pod-level settings. The "Restricted" Pod Security Standard requires `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, and dropping ALL capabilities.

#### Service Accounts

Every pod runs with a service account identity. Service accounts control what the pod can do when it talks to the API server.

**Key concepts:**
- Every namespace has a `default` service account
- The `default` service account has no RBAC permissions by default (since Kubernetes 1.24+), but the token is still mounted
- Kubernetes 1.24+ uses bound, time-limited, projected service account tokens instead of long-lived Secret-based tokens
- `automountServiceAccountToken: false` disables automatic token mounting — use this for pods that don't need API access
- Create dedicated service accounts per workload with only the permissions that workload needs

### Tricky Areas

- **Role vs ClusterRole with RoleBinding:** A RoleBinding referencing a ClusterRole limits the ClusterRole's permissions to the RoleBinding's namespace. This is a common exam trap — candidates think ClusterRole always means cluster-wide.
- **PSS levels:** Know exactly what each level restricts. Candidates confuse which features are blocked at "baseline" vs "restricted."
- **NetworkPolicy AND vs OR:** Two selectors in one `from` entry = AND. Two separate `from` entries = OR. This is tested frequently.
- **Secrets are not encrypted by default:** The exam will test whether you know that base64 is encoding, not encryption.

### Sample Questions

**Q1:** A RoleBinding in namespace `dev` references a ClusterRole named `pod-reader` that has `get`, `list`, `watch` on pods. What is the effect?

A) The subjects in the RoleBinding can read pods in all namespaces
B) The subjects in the RoleBinding can read pods only in the `dev` namespace
C) The RoleBinding is invalid — you cannot reference a ClusterRole from a RoleBinding
D) The subjects can read pods in `dev` and the default namespace

<details>
<summary>Answer</summary>

**Correct: B)** A RoleBinding scopes any referenced ClusterRole to the RoleBinding's namespace. Even though the ClusterRole defines cluster-wide permissions for pods, the RoleBinding constrains those permissions to only the `dev` namespace. This is a valid and common pattern — it is NOT invalid (C). It does not grant all-namespace access (A) or default-namespace access (D).
</details>

**Q2:** Which Pod Security Standard level requires containers to run as non-root and drop all Linux capabilities?

A) Privileged
B) Baseline
C) Restricted
D) Hardened

<details>
<summary>Answer</summary>

**Correct: C)** The Restricted level requires `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, and dropping ALL capabilities (only `NET_BIND_SERVICE` can be re-added). Privileged (A) allows everything. Baseline (B) prevents known escalations but does not require non-root or capability dropping. Hardened (D) is not a real Pod Security Standard level — only Privileged, Baseline, and Restricted exist.
</details>

**Q3:** An application pod needs to store database credentials. Which approach provides the BEST security?

A) Hardcode the credentials in the container image
B) Store them as environment variables in the pod spec
C) Store them in a Kubernetes Secret and mount as a volume, with etcd encryption at rest enabled
D) Store them in a ConfigMap with restricted RBAC

<details>
<summary>Answer</summary>

**Correct: C)** Mounting Secrets as volumes (rather than environment variables) avoids exposure in `kubectl describe`, process listings, and crash dumps. Enabling encryption at rest ensures Secrets are encrypted in etcd rather than stored as base64-encoded plaintext. Hardcoding in images (A) is the worst option — credentials are in the image layer forever. Environment variables (B) are better than hardcoding but still exposed in multiple ways. ConfigMaps (D) are not designed for sensitive data and are stored as plaintext.
</details>

---

## Domain 4: Kubernetes Threat Model (16%)

### What It Covers

Understanding how attackers target Kubernetes environments — threat modeling frameworks, attack vectors, persistence techniques, and lateral movement patterns.

### Key Concepts

#### STRIDE Threat Model

STRIDE is a framework for categorizing security threats, developed by Microsoft. The KCSA expects you to know each category and how it applies to Kubernetes.

| Category | Description | Kubernetes Example |
|----------|-------------|-------------------|
| **S**poofing | Impersonating another identity | Stolen service account token used to authenticate as a different workload |
| **T**ampering | Unauthorized modification of data | Modifying a container image in a registry to inject malware |
| **R**epudiation | Denying an action occurred | An attacker deletes audit logs after making API calls |
| **I**nformation Disclosure | Exposing data to unauthorized parties | Secrets exposed via etcd without encryption at rest |
| **D**enial of Service | Making resources unavailable | Resource exhaustion attack — pod without limits consumes all node CPU |
| **E**levation of Privilege | Gaining higher access than authorized | Exploiting a container breakout to gain node-level access |

#### MITRE ATT&CK for Containers

MITRE ATT&CK is a knowledge base of adversary tactics and techniques. The Containers matrix describes how attackers operate in containerized environments.

**Key tactics relevant to KCSA:**

| Tactic | Description | Techniques |
|--------|-------------|------------|
| **Initial Access** | How attackers get in | Compromised image in registry, exposed API server, vulnerable application, exposed dashboard |
| **Execution** | Running malicious code | Exec into container (`kubectl exec`), new container with malicious image, sidecar injection |
| **Persistence** | Maintaining access | Backdoor container, malicious admission webhook, cron job, writable hostPath mount |
| **Privilege Escalation** | Gaining higher access | Privileged container, mounting service account tokens, exploiting RBAC misconfigurations |
| **Defense Evasion** | Avoiding detection | Deleting logs, running as legitimate-looking pods, modifying Falco rules |
| **Credential Access** | Stealing credentials | Reading Secrets from etcd, listing Secrets via API, accessing cloud metadata endpoint |
| **Discovery** | Mapping the environment | Listing pods, services, namespaces; querying API server; scanning network |
| **Lateral Movement** | Moving between components | Using stolen service account tokens, exploiting cluster DNS, accessing other namespaces |
| **Impact** | Causing damage | Resource hijacking (crypto mining), data destruction, denial of service |

#### Common Attack Vectors

**1. Exposed Kubernetes API Server**
- API server accessible from the internet without proper authentication
- Anonymous authentication enabled (`--anonymous-auth=true`)
- Insecure port enabled (deprecated but sometimes still found)

**2. Compromised Container Images**
- Pulling images from untrusted registries
- Using images without vulnerability scanning
- Using `latest` tag (mutable — can be replaced with malicious image)
- No image signing or signature verification

**3. Overprivileged Containers**
- Running as root
- Privileged mode enabled
- Excessive Linux capabilities
- hostPID, hostNetwork, hostIPC enabled
- Writable hostPath mounts

**4. RBAC Misconfigurations**
- ClusterRoleBinding granting `cluster-admin` to service accounts
- Wildcard permissions (`*` verbs or `*` resources)
- Ability to create RoleBindings (privilege escalation vector)
- Listing Secrets across namespaces

**5. Exposed Kubernetes Dashboard**
- Dashboard accessible without authentication
- Dashboard service account with cluster-admin privileges
- Dashboard exposed via NodePort or LoadBalancer without restrictions

**6. Cloud Metadata Endpoint Access**
- Pods can reach `169.254.169.254` to access cloud provider metadata
- Can retrieve IAM credentials, instance identity, cloud API tokens
- Network Policies must block this endpoint

#### Persistence Techniques

**How attackers maintain access after initial compromise:**
- **Static Pods:** Writing a pod manifest to `/etc/kubernetes/manifests/` on a node creates a pod that survives kubelet restarts
- **DaemonSets:** Creating a DaemonSet runs a pod on every node (and every new node)
- **CronJobs:** Scheduled jobs that re-execute periodically
- **Mutating Webhooks:** Injecting sidecars or modifying pods as they are created
- **Backdoored Images:** Replacing a legitimate image tag with a trojaned version in the registry
- **Service Account Token Theft:** Extracting projected tokens and using them from outside the cluster

#### Lateral Movement

**How attackers move from one compromised component to others:**
- Access service account tokens → call API server → list/access other namespaces
- Exploit pod networking (flat network by default) → connect to other pods
- Use DNS discovery → resolve service names → connect to internal services
- Access cloud metadata → retrieve cloud credentials → access cloud resources
- Mount hostPath volumes → access node filesystem → read kubelet credentials

### Tricky Areas

- **STRIDE vs MITRE ATT&CK:** STRIDE categorizes threat types; MITRE ATT&CK maps actual attacker behaviors. They are complementary, not competing frameworks.
- **Attack vector specificity:** The exam tests whether you can identify WHICH attack vector applies to a described scenario, not just list them generically.
- **Persistence vs Initial Access:** Candidates confuse techniques for gaining initial access with techniques for maintaining access after compromise.

### Sample Questions

**Q1:** An attacker compromises a pod, reads the service account token, and uses it to list Secrets in other namespaces. Which STRIDE category does reading the Secrets fall under?

A) Spoofing
B) Tampering
C) Information Disclosure
D) Elevation of Privilege

<details>
<summary>Answer</summary>

**Correct: C)** Reading Secrets that the attacker is not authorized to access is Information Disclosure — exposing confidential data to an unauthorized party. The initial use of a stolen token could be classified as Spoofing (A), but the specific act of reading Secrets is Information Disclosure. Tampering (B) involves modifying data. This could also involve Elevation of Privilege (D) if the service account was not supposed to have access, but the direct act described is disclosure of information.
</details>

**Q2:** In the MITRE ATT&CK framework for containers, creating a DaemonSet that runs a cryptominer on every node is an example of which tactic?

A) Initial Access
B) Persistence
C) Lateral Movement
D) Execution

<details>
<summary>Answer</summary>

**Correct: B)** A DaemonSet ensures a pod runs on every node, including new nodes added to the cluster. This is a persistence technique — it maintains the attacker's foothold even if individual pods are deleted, because the DaemonSet controller will recreate them. It also has elements of Impact (cryptomining), but the DaemonSet mechanism itself is Persistence. Initial Access (A) is how the attacker got in, not how they maintain presence. Lateral Movement (C) is about moving between components. Execution (D) is about running code, but the DaemonSet is specifically about ensuring continued execution.
</details>

**Q3:** Which of the following is the MOST effective mitigation against a pod accessing cloud provider metadata at `169.254.169.254`?

A) Setting `runAsNonRoot: true` in the SecurityContext
B) Using a NetworkPolicy to deny egress to the metadata IP
C) Disabling the default service account token mount
D) Enabling Pod Security Admission in restricted mode

<details>
<summary>Answer</summary>

**Correct: B)** A NetworkPolicy with an egress rule blocking traffic to `169.254.169.254/32` directly prevents pods from reaching the cloud metadata endpoint. Running as non-root (A) does not restrict network access. Disabling service account tokens (C) prevents API server access but not metadata access. PSA restricted mode (D) does not include network-level controls for metadata endpoints.
</details>

---

## Domain 1: Overview of Cloud Native Security (14%)

### What It Covers

Foundational security principles for cloud native environments — the 4Cs model, supply chain security, and securing the software delivery pipeline.

### Key Concepts

#### The 4Cs of Cloud Native Security

The 4Cs represent layered defense-in-depth for cloud native environments:

```
+----------------------------------+
|            Code                   |   (innermost)
|   +----------------------------+ |
|   |        Container            | |
|   |   +----------------------+ | |
|   |   |      Cluster          | | |
|   |   |   +--------------+   | | |
|   |   |   |    Cloud      |   | | |
|   |   |   +--------------+   | | |
|   |   +----------------------+ | |
|   +----------------------------+ |
+----------------------------------+
```

| Layer | What It Covers | Security Controls |
|-------|---------------|-------------------|
| **Cloud** | Infrastructure provider (AWS, GCP, Azure, on-prem) | IAM, network segmentation, encryption, compliance, physical security |
| **Cluster** | Kubernetes cluster | RBAC, Network Policies, PSA/PSS, etcd encryption, API server hardening |
| **Container** | Container images and runtime | Image scanning, minimal base images, non-root execution, read-only FS |
| **Code** | Application source code | Secure coding, dependency management, SAST/DAST, secret handling in code |

**Key exam point:** Each layer depends on the layers below it. If the Cloud layer is insecure, no amount of Cluster or Container security can compensate. Security must be addressed at every layer — this is the Defense-in-Depth principle.

#### Supply Chain Security

Supply chain security protects the entire path from code to running container.

**The software supply chain:**
```
Developer Code → Source Repository → Build System → Container Image → Image Registry → Kubernetes Cluster
```

**Attack surfaces at each stage:**

| Stage | Threat | Mitigation |
|-------|--------|------------|
| Source Code | Compromised dependencies, leaked secrets | Dependency scanning, secret scanning, signed commits |
| Build System | Build tampering, compromised CI pipeline | Hardened CI/CD, reproducible builds, SLSA framework |
| Container Image | Vulnerabilities in base images, malware injection | Image scanning (Trivy), minimal base images (distroless), multi-stage builds |
| Image Registry | Unauthorized image push, image tampering | Registry access control, image signing (Cosign/Notary), immutable tags |
| Deployment | Deploying unsigned/unscanned images | Admission controllers that enforce signing policies, image allowlists |

#### Image Scanning

Image scanning identifies known vulnerabilities (CVEs) in container image layers.

**Tools:**
- **Trivy** — Most popular open-source scanner; scans images, filesystems, Git repos, IaC, and SBOMs
- **Grype** — Anchore's open-source vulnerability scanner
- **Clair** — Red Hat's static analysis scanner for containers
- **Snyk Container** — Commercial scanner with developer-focused workflow

**Key exam points:**
- Scanning should happen in CI/CD (before push to registry) AND at deployment time (admission controller)
- Scanners check against vulnerability databases (NVD, vendor-specific advisories)
- Severity levels: Critical, High, Medium, Low, Negligible
- Scanning detects known vulnerabilities only — it cannot find zero-days or logic bugs

#### Image Signing and Verification

Image signing provides cryptographic proof that an image was built by a trusted entity and has not been tampered with.

**Tools:**
- **Cosign** (Sigstore project) — signs OCI container images; stores signatures alongside images in registries
- **Notary (v2) / Notation** — CNCF project for signing and verifying OCI artifacts

**Key workflow:**
1. Build image
2. Sign image with Cosign (attaches signature to registry)
3. Admission controller (e.g., Kyverno, OPA/Gatekeeper) verifies signature at deploy time
4. Unsigned or incorrectly signed images are rejected

#### SBOMs (Software Bill of Materials)

An SBOM is a structured inventory of all components (packages, libraries, dependencies) in a software artifact.

**Formats:**
- **SPDX** — Linux Foundation standard (ISO/IEC 5962:2021)
- **CycloneDX** — OWASP standard, strong support for vulnerability correlation

**Tools for generating SBOMs:**
- **Trivy** — `trivy image --format spdx-json <image>`
- **Syft** — Anchore's SBOM generator
- **docker sbom** — Docker Desktop's built-in SBOM generation

**Why SBOMs matter:**
- Enable rapid vulnerability response (search for affected components across all images)
- Compliance requirement for US federal government (Executive Order 14028)
- Provide transparency into software composition

#### SLSA Framework (Supply-chain Levels for Software Artifacts)

SLSA is a framework for end-to-end software supply chain security.

**Levels:**
| Level | Requirement |
|-------|------------|
| SLSA 1 | Build process is documented |
| SLSA 2 | Build service generates provenance (build metadata) |
| SLSA 3 | Build platform is hardened, provenance is non-forgeable |
| SLSA 4 | Two-person review, hermetic builds |

### Tricky Areas

- **4Cs ordering:** Cloud is the outermost (infrastructure), Code is the innermost (application). Candidates sometimes reverse this.
- **Image signing vs scanning:** Scanning finds vulnerabilities; signing proves provenance and integrity. They are complementary, not alternatives.
- **SBOM vs vulnerability scan:** An SBOM lists components; a vulnerability scan checks those components against CVE databases. An SBOM alone does not tell you if a component is vulnerable.

### Sample Questions

**Q1:** The 4Cs of Cloud Native security model is an implementation of which security principle?

A) Zero Trust
B) Least Privilege
C) Defense-in-Depth
D) Separation of Duties

<details>
<summary>Answer</summary>

**Correct: C)** The 4Cs (Cloud, Cluster, Container, Code) represent concentric layers of security, where each layer provides its own security controls. This is the definition of Defense-in-Depth — multiple layers of protection so that a failure in one layer does not compromise the entire system. Zero Trust (A) is about never trusting any entity by default. Least Privilege (B) is about granting minimum permissions. Separation of Duties (D) is about requiring multiple parties for critical actions.
</details>

**Q2:** What is the primary difference between an SBOM and a vulnerability scan?

A) An SBOM identifies vulnerabilities; a vulnerability scan lists components
B) An SBOM lists all components in software; a vulnerability scan checks those components against known CVE databases
C) They are the same thing — SBOM is the newer term for vulnerability scanning
D) An SBOM only applies to container images; vulnerability scans apply to any software

<details>
<summary>Answer</summary>

**Correct: B)** An SBOM (Software Bill of Materials) is a structured inventory of all components, packages, and dependencies in a software artifact. A vulnerability scan checks those components against databases of known vulnerabilities (CVEs). The SBOM tells you "what's inside"; the scan tells you "what's vulnerable." They are complementary — you can generate an SBOM and then scan it for vulnerabilities. Answer A reverses them. C is incorrect — they are distinct concepts. D is wrong — SBOMs apply to any software, not just container images.
</details>

---

## Domain 5: Platform Security (16%)

### What It Covers

Security tools and platforms that enhance Kubernetes security beyond built-in primitives — admission controllers, service mesh, runtime security, and vulnerability management.

### Key Concepts

#### Admission Controllers (Policy Enforcement)

Admission controllers intercept requests to the API server after authentication and authorization but before the object is persisted.

**Types:**
- **Mutating admission controllers** — can modify the request (e.g., inject sidecars, add labels)
- **Validating admission controllers** — can accept or reject the request (e.g., enforce policies)

**Key tools:**

**OPA/Gatekeeper:**
- Open Policy Agent (OPA) is a general-purpose policy engine
- Gatekeeper is the Kubernetes-native integration for OPA
- Policies are written in Rego (OPA's policy language)
- Uses `ConstraintTemplate` (defines the policy logic) and `Constraint` (applies the template to specific resources)
- Example: "All pods must have resource limits" or "No pod may use the `latest` image tag"

**Kyverno:**
- Kubernetes-native policy engine (does not require Rego)
- Policies are written as Kubernetes YAML — no new language to learn
- Supports validate, mutate, generate, and verify-images policy types
- Example: Kyverno can automatically add labels, inject sidecars, or verify image signatures

**Key exam distinction:**

| Feature | OPA/Gatekeeper | Kyverno |
|---------|---------------|---------|
| Policy Language | Rego | Kubernetes YAML |
| Learning Curve | Steeper (Rego) | Lower (familiar YAML) |
| Image Verification | Via external integration | Built-in `verifyImages` |
| Resource Generation | No | Yes (generate policies) |
| Mutation | Yes | Yes |
| Validation | Yes | Yes |

#### Service Mesh Security

A service mesh provides a dedicated infrastructure layer for managing service-to-service communication.

**Security features of service meshes:**

| Feature | Description |
|---------|-------------|
| **mTLS (Mutual TLS)** | Automatic encryption and mutual authentication between all services — each service has a certificate |
| **Identity-based policies** | Traffic policies based on service identity rather than IP addresses |
| **Certificate management** | Automatic certificate issuance, rotation, and revocation |
| **Observability** | Encrypted traffic visibility — metrics, traces, access logs |

**Key tools:**

| Service Mesh | Notes |
|-------------|-------|
| **Istio** | Most feature-rich; uses Envoy sidecar proxies; heavier resource footprint |
| **Linkerd** | Lightweight; Rust-based micro-proxies; lower resource overhead |
| **Cilium** | eBPF-based; can provide mesh features without sidecars; also a CNI |

**Key exam point:** A service mesh provides mTLS transparently to applications — developers do not need to implement TLS in their code. The mesh handles certificate management, encryption, and identity verification at the infrastructure level.

#### Runtime Security (Falco)

Runtime security monitors container behavior at execution time to detect anomalies and attacks.

**Falco:**
- CNCF graduated project for runtime threat detection
- Monitors Linux system calls (syscalls) via kernel module or eBPF
- Detects unexpected behaviors: shell in container, sensitive file access, outbound connections, privilege escalation
- Uses rules with conditions, outputs, and priorities
- Integrates with alerting systems (Slack, PagerDuty, SIEM)

**What Falco detects:**
- Shell spawned inside a container
- Read/write to sensitive files (`/etc/shadow`, `/etc/passwd`)
- Unexpected outbound network connections
- Process running as root when it shouldn't be
- Container privilege escalation attempts
- Binary executed that was not in the original image

**Key exam point:** Falco is a detection tool, not a prevention tool. It alerts you that something suspicious happened — it does not block the action. For prevention, you need admission controllers, SecurityContext, or AppArmor/seccomp.

#### Image Signing and Verification (Cosign / Notary)

**Cosign (Sigstore):**
- Signs container images using public/private key pairs or keyless signing (via OIDC identity)
- Stores signatures as OCI artifacts alongside images in any OCI-compliant registry
- Can be verified by admission controllers (Kyverno's `verifyImages`, OPA/Gatekeeper with external data)
- Part of the Sigstore project (also includes Rekor for transparency logs, Fulcio for certificate authority)

**Notary / Notation:**
- CNCF project for signing OCI artifacts
- Notation is the CLI tool
- Based on the Notary v2 specification
- Integration with registries that support the OCI distribution spec

**Key exam point:** Image signing proves WHO built the image and that it has NOT been tampered with. Image scanning tells you WHAT vulnerabilities are in the image. Both should be used together.

#### Vulnerability Scanning (Trivy)

**Trivy capabilities:**
- Container image scanning (CVEs in OS packages and application dependencies)
- Filesystem scanning (local project vulnerabilities)
- IaC scanning (Terraform, CloudFormation, Kubernetes YAML misconfigurations)
- SBOM generation (SPDX, CycloneDX formats)
- Kubernetes cluster scanning (running workloads)
- License scanning

**Key exam point:** Trivy is the most versatile scanner in the cloud native ecosystem. Know its multiple scan modes — the exam may ask about scanning IaC or generating SBOMs, not just image scanning.

#### Other Platform Security Tools

| Tool | Purpose |
|------|---------|
| **kube-bench** | Checks Kubernetes cluster against CIS Benchmark recommendations |
| **kubescape** | Security posture scanning against NSA, MITRE, and CIS frameworks |
| **kube-linter** | Static analysis of Kubernetes YAML for best practices |
| **Kubesec** | Security risk scoring for Kubernetes resource definitions |

### Tricky Areas

- **OPA/Gatekeeper vs Kyverno:** Know the differences, especially that Kyverno uses YAML policies while Gatekeeper uses Rego. The exam tests whether you know which tool uses which language.
- **Falco: detection vs prevention:** Falco detects threats but does NOT block them. Candidates sometimes attribute prevention capabilities to Falco.
- **Service mesh mTLS:** mTLS provides both encryption AND mutual authentication. The exam distinguishes between TLS (server-side auth only) and mTLS (both sides authenticate).
- **Cosign vs Trivy:** Cosign signs images (provenance); Trivy scans images (vulnerabilities). They solve different problems.

### Sample Questions

**Q1:** A team wants to enforce that all container images deployed to their cluster must be signed by a trusted build system. Which combination of tools achieves this?

A) Trivy for scanning + Falco for runtime monitoring
B) Cosign for signing + Kyverno (verifyImages) for enforcement at admission
C) OPA/Gatekeeper for policy + Trivy for scanning
D) Notary for signing + Falco for enforcement

<details>
<summary>Answer</summary>

**Correct: B)** Cosign signs container images with cryptographic signatures. Kyverno's `verifyImages` policy type verifies those signatures at admission time — unsigned images are rejected before they can be deployed. Trivy (A, C) scans for vulnerabilities but does not verify signatures. Falco (A, D) is a runtime detection tool — it cannot block deployments at admission time. OPA/Gatekeeper (C) can enforce policies but does not natively verify image signatures without external data.
</details>

**Q2:** What is the PRIMARY security benefit of a service mesh like Istio or Linkerd?

A) It prevents container image vulnerabilities
B) It provides automatic mutual TLS encryption between services without application changes
C) It replaces the need for Kubernetes Network Policies
D) It monitors system calls for runtime threat detection

<details>
<summary>Answer</summary>

**Correct: B)** The primary security benefit of a service mesh is automatic mTLS — encrypting and mutually authenticating all service-to-service traffic without requiring application code changes. The mesh handles certificate management and encryption transparently. It does not scan images (A), does not replace Network Policies (C) — they operate at different layers (service mesh at L7, Network Policies at L3/L4), and does not monitor syscalls (D) — that is Falco's role.
</details>

**Q3:** Falco detects that a shell process (`/bin/bash`) was spawned inside a production container. What does Falco do in response?

A) Kills the shell process immediately
B) Terminates the pod
C) Generates an alert based on the matching rule
D) Blocks all network traffic from the container

<details>
<summary>Answer</summary>

**Correct: C)** Falco is a detection and alerting tool. When a rule condition is met (e.g., shell spawned in container), Falco generates an alert with the configured output format and priority level. It does NOT kill processes (A), terminate pods (B), or block network traffic (D). Falco's alerts can be sent to downstream systems (SIEM, Slack, PagerDuty) where automated response actions can be triggered, but Falco itself only detects and alerts.
</details>

---

## Domain 6: Compliance and Security Frameworks (10%)

### What It Covers

Industry security frameworks and compliance standards as they relate to Kubernetes and cloud native environments — how to audit, benchmark, and demonstrate compliance.

### Key Concepts

#### CIS Benchmarks for Kubernetes

The Center for Internet Security (CIS) publishes detailed security configuration benchmarks for Kubernetes.

**What CIS Benchmarks cover:**
- Control plane component configurations (API server, etcd, scheduler, controller manager)
- Worker node configurations (kubelet, kube-proxy)
- Policy recommendations (RBAC, PSS, Network Policies)
- Managed Kubernetes service-specific benchmarks (EKS, GKE, AKS)

**Benchmark levels:**

| Level | Description |
|-------|-------------|
| **Level 1** | Basic security settings that can be applied without significant performance impact; should be applied to all clusters |
| **Level 2** | Defense-in-depth settings that may impact functionality or performance; recommended for high-security environments |

**Tool:** `kube-bench` — automates CIS Benchmark checks against a running cluster

**Key exam points:**
- CIS Benchmarks are recommendations, not requirements (unless a compliance framework mandates them)
- Managed Kubernetes services (EKS, GKE, AKS) have separate, adapted benchmarks because users don't control the control plane
- kube-bench produces PASS, FAIL, WARN, and INFO results for each check

#### NIST Frameworks

**NIST Cybersecurity Framework (CSF):**

Five core functions:

| Function | Description | Kubernetes Relevance |
|----------|-------------|---------------------|
| **Identify** | Understand what assets need protection | Inventory of clusters, namespaces, workloads, service accounts |
| **Protect** | Implement safeguards | RBAC, Network Policies, PSA/PSS, encryption, admission controllers |
| **Detect** | Identify security events | Falco, audit logging, monitoring, anomaly detection |
| **Respond** | Incident response actions | Isolate compromised pods, revoke credentials, forensic analysis |
| **Recover** | Restore normal operations | Backup/restore, disaster recovery, post-incident review |

**NIST SP 800-190 (Application Container Security Guide):**
- Specifically addresses container security risks
- Covers image vulnerabilities, registry security, orchestrator risks, container runtime risks, host OS risks
- Directly applicable to Kubernetes environments

**Key exam point:** NIST provides frameworks (how to think about security), not specific technical configurations. CIS provides benchmarks (specific settings to apply). They complement each other.

#### SOC 2 (Service Organization Control 2)

SOC 2 defines five Trust Service Criteria:

| Criteria | Description | Kubernetes Relevance |
|----------|-------------|---------------------|
| **Security** | Protection against unauthorized access | RBAC, Network Policies, encryption, admission controllers |
| **Availability** | System uptime and performance | Redundant control planes, resource limits, PodDisruptionBudgets |
| **Processing Integrity** | Accurate and complete data processing | Immutable containers, image signing, audit trails |
| **Confidentiality** | Protection of sensitive data | Secrets encryption, mTLS, data classification |
| **Privacy** | Personal data handling | Data residency controls, access logging, GDPR alignment |

**Key exam point:** SOC 2 is about demonstrating that controls exist and operate effectively over time. In Kubernetes, this means audit logging must be enabled, RBAC must be properly configured, and evidence of compliance must be retained.

#### PCI DSS (Payment Card Industry Data Security Standard)

PCI DSS is required for any organization that processes, stores, or transmits credit card data.

**Kubernetes-relevant requirements:**

| Requirement | Kubernetes Implementation |
|-------------|--------------------------|
| Network segmentation | Network Policies, namespace isolation, service mesh |
| Encryption of cardholder data | etcd encryption at rest, mTLS for in-transit encryption |
| Access control | RBAC with least privilege, service account restrictions |
| Monitoring and logging | Audit logging, Falco runtime detection, SIEM integration |
| Vulnerability management | Image scanning (Trivy), regular patching, CIS benchmark compliance |
| Secure development | Image signing, SBOM generation, CI/CD pipeline security |

**Key exam point:** PCI DSS requires specific technical controls, not just policy documents. In Kubernetes, you must demonstrate that cardholder data is encrypted both at rest (etcd) and in transit (TLS/mTLS), with strict access controls (RBAC) and continuous monitoring (audit logs).

#### GDPR (General Data Protection Regulation)

GDPR is the EU regulation governing personal data. Its implications for Kubernetes:

- **Data residency:** Kubernetes workloads processing EU personal data may need to run in EU regions
- **Right to erasure:** Must be able to identify and delete personal data — requires understanding where data is stored across pods, volumes, and databases
- **Access logging:** Must track who accessed personal data — Kubernetes audit logging provides this for API server interactions
- **Data minimization:** Only store and process the minimum personal data necessary
- **Breach notification:** Must detect and report breaches within 72 hours — Falco and audit logging support detection

#### Audit Logging in Kubernetes

Kubernetes audit logging records all requests to the API server and is essential for compliance.

**Audit levels:**

| Level | What's Recorded |
|-------|----------------|
| **None** | Nothing logged |
| **Metadata** | Request metadata (user, timestamp, resource, verb) but no request/response body |
| **Request** | Metadata + request body |
| **RequestResponse** | Metadata + request body + response body |

**Key exam point:** Compliance frameworks (SOC 2, PCI DSS) typically require at least Metadata-level audit logging. For sensitive operations (Secrets access, RBAC changes), Request or RequestResponse level is recommended.

### Tricky Areas

- **CIS Benchmark levels:** Level 1 is the minimum baseline; Level 2 is enhanced. The exam tests whether you know that Level 1 should always be applied and Level 2 is for high-security environments.
- **NIST CSF vs CIS Benchmarks:** NIST provides a framework for thinking about security (Identify, Protect, Detect, Respond, Recover). CIS provides specific technical benchmarks. They are not interchangeable.
- **SOC 2 Trust Service Criteria:** Know all five (Security, Availability, Processing Integrity, Confidentiality, Privacy). Security is the only mandatory criteria — the others are optional based on the service.
- **Audit logging levels:** Know the hierarchy: None < Metadata < Request < RequestResponse. Higher levels capture more data but consume more storage.

### Sample Questions

**Q1:** An auditor requests evidence that your Kubernetes cluster meets CIS Benchmark Level 1 standards. Which tool can generate a report showing compliance?

A) Trivy
B) kube-bench
C) Falco
D) OPA/Gatekeeper

<details>
<summary>Answer</summary>

**Correct: B)** kube-bench is specifically designed to check Kubernetes cluster configurations against CIS Benchmark recommendations. It produces a report with PASS/FAIL/WARN results for each benchmark item. Trivy (A) scans for vulnerabilities and misconfigurations but is not CIS-specific. Falco (C) is a runtime detection tool. OPA/Gatekeeper (D) enforces policies but does not produce CIS compliance reports.
</details>

**Q2:** Which NIST Cybersecurity Framework function does deploying Falco for runtime threat detection fall under?

A) Identify
B) Protect
C) Detect
D) Respond

<details>
<summary>Answer</summary>

**Correct: C)** Falco provides runtime threat detection — it identifies security events as they happen by monitoring system calls and alerting on suspicious behavior. This maps directly to the Detect function of the NIST CSF. Identify (A) is about understanding assets and risks. Protect (B) is about implementing safeguards like RBAC or encryption. Respond (D) is about actions taken after an incident is detected.
</details>

**Q3:** A company processing credit card transactions runs workloads in Kubernetes. PCI DSS requires encryption of cardholder data in transit. Which Kubernetes security mechanism satisfies this requirement?

A) Storing cardholder data in Kubernetes Secrets
B) Enabling etcd encryption at rest
C) Deploying a service mesh with mTLS between all services handling card data
D) Applying the Restricted Pod Security Standard

<details>
<summary>Answer</summary>

**Correct: C)** PCI DSS requires encryption of cardholder data in transit. A service mesh with mTLS encrypts all service-to-service communication automatically, satisfying this requirement. Kubernetes Secrets (A) address storage, not transit encryption. etcd encryption at rest (B) is encryption at rest, not in transit. Pod Security Standards (D) restrict pod capabilities but do not provide network encryption.
</details>

---

> **Study Strategy:** Spend 44% of your time on Domains 2 and 3 (Cluster Component Security + Security Fundamentals) — they carry the most weight. Spend 32% on Domains 4 and 5 (Threat Model + Platform Security). Spend the remaining 24% on Domains 1 and 6 (Cloud Native Security + Compliance). Within each domain, focus on understanding WHY each security control exists, not just WHAT it does — the KCSA tests conceptual understanding, not CLI commands.
