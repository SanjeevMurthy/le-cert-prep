# KCSA Common Mistakes

The top 15 mistakes candidates make on the KCSA exam, sourced from candidate experience reports and exam objective analysis. Each includes the technical explanation, why it is wrong, what to do instead, and an example question that tests this mistake.

---

## Mistake 1: Confusing PSS Levels — Thinking Baseline Blocks Root

**What happens:** Candidates select "Baseline" when asked which Pod Security Standard level prevents running as root.

**Why it is wrong:** The Baseline level prevents known privilege escalations (hostNetwork, hostPID, privileged containers) but does NOT require `runAsNonRoot`. Only the **Restricted** level requires running as non-root, dropping all capabilities, and setting a seccomp profile.

**What to do instead:** Memorize the escalation chain:

| Feature | Privileged | Baseline | Restricted |
|---------|-----------|----------|------------|
| hostNetwork | Allowed | **Blocked** | **Blocked** |
| Privileged containers | Allowed | **Blocked** | **Blocked** |
| Run as root | Allowed | **Allowed** | **Blocked** |
| Capabilities | Allowed | Allowed | **Must drop ALL** |
| seccomp profile | Not required | Not required | **Required** |

**Example question:**

Which PSS level must be enforced to ensure no container runs as the root user?

A) Privileged
B) Baseline
C) Restricted
D) Default

**Correct: C)** Restricted requires `runAsNonRoot: true`. Baseline allows root. Privileged allows everything. Default (D) is not a real PSS level.

---

## Mistake 2: Saying Secrets Are Encrypted by Default

**What happens:** Candidates answer that Kubernetes Secrets are encrypted at rest by default and therefore secure without additional configuration.

**Why it is wrong:** Kubernetes Secrets are stored in etcd as **base64-encoded** data by default. Base64 is an encoding scheme, not encryption. Anyone with etcd access can decode them trivially with `base64 --decode`. Encryption at rest requires explicitly configuring an `EncryptionConfiguration` and specifying a provider (aescbc, aesgcm, kms).

**What to do instead:** Remember: **base64 =/= encryption.** Always look for answers that mention explicitly configuring encryption at rest. The `identity` provider in EncryptionConfiguration means passthrough — no encryption.

**Example question:**

By default, how are Kubernetes Secrets stored in etcd?

A) Encrypted with AES-256
B) Base64-encoded (not encrypted)
C) Hashed with bcrypt
D) Stored in a separate encrypted database

**Correct: B)** Base64 encoding is the default. AES-256 (A) requires explicit configuration. Secrets are not hashed (C) or stored separately (D).

---

## Mistake 3: Thinking Falco Can Block or Prevent Attacks

**What happens:** Candidates select Falco as the answer when a question asks about preventing, blocking, or remediating security threats.

**Why it is wrong:** Falco is a **detection and alerting** tool. It monitors system calls, detects suspicious behavior, and generates alerts. It does NOT kill processes, terminate pods, block network traffic, or reject API requests. For prevention, you need admission controllers (OPA/Gatekeeper, Kyverno), SecurityContext, AppArmor, or seccomp.

**What to do instead:** Any question about **detecting** = Falco. Any question about **blocking/preventing** = admission controllers, PSA, SecurityContext, or Network Policies.

**Detection vs Prevention:**

| Action | Tool |
|--------|------|
| Detect shell in container | Falco |
| Block privileged containers | PSA (enforce: restricted) or admission controller |
| Alert on file access | Falco |
| Reject unsigned images | Kyverno (verifyImages) or admission controller |
| Detect outbound connection | Falco |
| Block outbound connection | NetworkPolicy |

**Example question:**

An organization wants to automatically terminate pods that spawn shell processes. Which tool achieves this?

A) Falco
B) An admission controller with a policy that blocks shell-capable images
C) Falco can detect the shell, but a separate response automation system is needed to terminate the pod
D) Network Policies

**Correct: C)** Falco detects the shell but cannot terminate the pod. A response system (e.g., Falco Sidekick + Kubernetes integration) can take action based on Falco alerts. An admission controller (B) can prevent images with shells from deploying but cannot detect shells spawned after deployment.

---

## Mistake 4: Confusing Role vs ClusterRole Scope with RoleBindings

**What happens:** Candidates think a RoleBinding that references a ClusterRole grants cluster-wide permissions, or that RoleBindings cannot reference ClusterRoles at all.

**Why it is wrong:**
- A RoleBinding CAN reference a ClusterRole — this is valid and common
- When a RoleBinding references a ClusterRole, the ClusterRole's permissions are **scoped to the RoleBinding's namespace**
- Only a ClusterRoleBinding grants cluster-wide permissions

**What to do instead:**

| Binding | Role Type | Scope |
|---------|-----------|-------|
| RoleBinding + Role | Namespace-scoped | Permissions in the binding's namespace |
| RoleBinding + ClusterRole | Namespace-scoped | ClusterRole scoped DOWN to the binding's namespace |
| ClusterRoleBinding + ClusterRole | Cluster-wide | Permissions in ALL namespaces |

**Example question:**

A RoleBinding in namespace `dev` references ClusterRole `pod-reader`. What can the bound user do?

A) Read pods in all namespaces
B) Read pods only in the `dev` namespace
C) The binding is invalid
D) Read pods in dev and kube-system

**Correct: B)** The RoleBinding scopes the ClusterRole to only the `dev` namespace.

---

## Mistake 5: Confusing NetworkPolicy AND vs OR Logic

**What happens:** Candidates misread NetworkPolicy `from`/`to` rules and confuse when selectors are combined with AND logic vs OR logic.

**Why it is wrong:** The distinction depends on YAML structure:
- **Same `from` item** (no dash before the second selector) = **AND** — both conditions must match
- **Separate `from` items** (each has its own dash) = **OR** — either condition can match

**What to do instead:**

```yaml
# AND logic — both must match:
ingress:
- from:
  - namespaceSelector:        # <- one dash
      matchLabels:
        env: production
    podSelector:               # <- NO dash (same item)
      matchLabels:
        role: frontend
# Result: pods labeled role=frontend IN namespaces labeled env=production

# OR logic — either can match:
ingress:
- from:
  - namespaceSelector:        # <- dash
      matchLabels:
        env: production
  - podSelector:              # <- dash (separate item)
      matchLabels:
        role: frontend
# Result: ANY pod in production namespaces OR any frontend pod in the local namespace
```

**Example question:**

A NetworkPolicy has a single `from` entry with both `namespaceSelector: {matchLabels: {tier: web}}` and `podSelector: {matchLabels: {app: nginx}}` in the same item. Which traffic is allowed?

A) All pods in web-tier namespaces OR all nginx pods in any namespace
B) Only nginx pods in web-tier namespaces
C) All pods in web-tier namespaces
D) Only nginx pods in the local namespace

**Correct: B)** Same item = AND logic. Both conditions must be true.

---

## Mistake 6: Not Knowing Which Tool Does What

**What happens:** Candidates confuse similar-sounding tools — e.g., thinking Trivy does runtime detection, kube-bench scans images, or Kubesec is a service mesh.

**Why it is wrong:** Each tool has a specific purpose. The exam tests precise tool knowledge.

**What to do instead:** Memorize this table cold:

| Tool | Category | What It Does | What It Does NOT Do |
|------|----------|-------------|-------------------|
| **Falco** | Runtime detection | Monitors syscalls, alerts on anomalies | Does NOT block, prevent, or scan images |
| **Trivy** | Scanning | Scans images, YAML, Terraform, generates SBOMs | Does NOT monitor runtime or sign images |
| **kube-bench** | CIS compliance | Checks cluster against CIS Benchmarks | Does NOT scan images or monitor runtime |
| **Cosign** | Image signing | Signs and verifies container image signatures | Does NOT scan for vulnerabilities |
| **OPA/Gatekeeper** | Policy enforcement | Validates/mutates requests at admission (Rego language) | Does NOT scan images or detect runtime threats |
| **Kyverno** | Policy enforcement | Validates/mutates/generates at admission (YAML), verifies images | Does NOT detect runtime threats |
| **kubescape** | Posture scanning | Scans against NSA/MITRE/CIS frameworks | Does NOT monitor runtime |
| **kube-linter** | Static analysis | Checks YAML for best practices | Does NOT scan images or monitor runtime |
| **Kubesec** | Static analysis | Risk scores for K8s YAML resources | Does NOT scan images or monitor runtime |

**Example question:**

Which tool checks a Kubernetes cluster's configuration against CIS Benchmark recommendations?

A) Trivy
B) kube-bench
C) Falco
D) Kubesec

**Correct: B)** kube-bench is specifically designed for CIS Benchmark checking.

---

## Mistake 7: Confusing PSP and PSA

**What happens:** Candidates reference PodSecurityPolicy (PSP) in their answers, or do not realize PSP was removed from Kubernetes.

**Why it is wrong:** PodSecurityPolicy was removed in Kubernetes v1.25. The KCSA exam only tests Pod Security Admission (PSA) with Pod Security Standards (PSS). PSA uses namespace labels, not separate policy objects.

**What to do instead:**

| Feature | PSP (Removed) | PSA (Current) |
|---------|--------------|---------------|
| Configuration | Policy objects | Namespace labels |
| Enforcement | Admission controller + RBAC | Built-in admission (PodSecurity) |
| Levels | Custom per policy | Three standard levels: Privileged, Baseline, Restricted |
| Status | Removed in v1.25 | Built into Kubernetes |

If you see any answer mentioning PodSecurityPolicy, it is almost certainly wrong.

**Example question:**

How do you enforce the Restricted security standard on the `production` namespace?

A) Create a PodSecurityPolicy named `restricted` and bind it via RBAC
B) Label the namespace: `pod-security.kubernetes.io/enforce: restricted`
C) Apply a NetworkPolicy named `restricted`
D) Set `--enable-admission-plugins=PodSecurityPolicy` on the API server

**Correct: B)** PSA uses namespace labels. PSP (A, D) is removed. NetworkPolicy (C) controls network traffic, not pod security.

---

## Mistake 8: Thinking Default NetworkPolicy Behavior Is Deny

**What happens:** Candidates answer that Kubernetes denies all traffic by default or that pods are isolated by default.

**Why it is wrong:** By default, with no NetworkPolicies, all pods can communicate with all other pods across all namespaces. The default is **allow-all**. Isolation only begins when a NetworkPolicy selects a pod.

**What to do instead:** Remember: **No policy = everything allowed.** You must explicitly create deny policies.

**Example question:**

A namespace has no NetworkPolicies. Can pods in this namespace receive traffic from pods in other namespaces?

A) No — cross-namespace traffic is denied by default
B) Yes — without NetworkPolicies, all traffic is allowed
C) Only if a ClusterNetworkPolicy exists
D) Only if both namespaces have matching labels

**Correct: B)** Default behavior is allow-all. NetworkPolicies are needed to restrict traffic.

---

## Mistake 9: Mixing Up STRIDE and MITRE ATT&CK

**What happens:** Candidates apply STRIDE categories when asked about MITRE ATT&CK tactics, or vice versa.

**Why it is wrong:** STRIDE and MITRE ATT&CK serve different purposes:

| Framework | Purpose | Categories |
|-----------|---------|-----------|
| **STRIDE** | Classifies types of threats | Spoofing, Tampering, Repudiation, Information Disclosure, DoS, Elevation of Privilege |
| **MITRE ATT&CK** | Maps attacker behaviors (tactics and techniques) | Initial Access, Execution, Persistence, Privilege Escalation, Defense Evasion, Credential Access, Discovery, Lateral Movement, Impact |

**What to do instead:** Read the question carefully. If it asks about a "STRIDE category" or "threat type," use STRIDE. If it asks about a "tactic," "technique," or "ATT&CK," use MITRE ATT&CK.

**Example question:**

An attacker creates a CronJob that exfiltrates data every hour. Which MITRE ATT&CK tactic does the CronJob represent?

A) Spoofing (STRIDE)
B) Persistence (MITRE ATT&CK)
C) Tampering (STRIDE)
D) Discovery (MITRE ATT&CK)

**Correct: B)** The CronJob is a Persistence mechanism in MITRE ATT&CK — it maintains the attacker's foothold. Spoofing (A) and Tampering (C) are STRIDE categories, not MITRE ATT&CK tactics.

---

## Mistake 10: Not Knowing the API Request Flow

**What happens:** Candidates select wrong answers about when admission controllers, authentication, or authorization happen.

**Why it is wrong:** The request flow has a strict order that determines system behavior:

```
Request → Authentication → Authorization → Mutating Admission → Validating Admission → etcd
```

- Mutating admission happens BEFORE validating admission (so validators check the final, mutated form)
- Authentication happens BEFORE authorization (you must know WHO before checking WHAT they can do)
- Admission happens AFTER authorization (authorized requests can still be rejected by admission controllers)

**What to do instead:** Memorize the order. If a question asks "when does X happen," place it in the flow.

**Example question:**

An OPA/Gatekeeper policy should reject pods without resource limits. At which stage does Gatekeeper evaluate the request?

A) During authentication
B) During authorization
C) During validating admission (after mutating admission)
D) After the pod is stored in etcd

**Correct: C)** Gatekeeper is a validating admission webhook. It evaluates requests after authentication, authorization, and mutating admission, but before the object is persisted to etcd.

---

## Mistake 11: Confusing etcd Encryption Providers

**What happens:** Candidates do not understand the difference between encryption providers or think `identity` means encrypted.

**Why it is wrong:**

| Provider | What It Does |
|----------|-------------|
| `identity` | No encryption — passthrough (data stored as-is) |
| `aescbc` | AES-CBC encryption with a locally stored key |
| `aesgcm` | AES-GCM encryption (authenticated encryption) — must rotate keys frequently |
| `secretbox` | Uses XSalsa20 + Poly1305 encryption |
| `kms` | Delegates encryption to external key management (strongest — key never leaves KMS) |

The **first provider** in the list is used for WRITING new data. For READING, providers are tried in order until one succeeds.

**What to do instead:** Remember: `identity` = no encryption. `kms` = strongest. First provider = write. All providers tried = read.

**Example question:**

An EncryptionConfiguration lists providers: `aescbc`, `identity`. An existing unencrypted Secret is read. Which provider handles the read?

A) `aescbc`
B) `identity`
C) The read fails
D) Both simultaneously

**Correct: B)** `aescbc` tries to decrypt but fails (data was not encrypted). `identity` succeeds because it reads data as-is.

---

## Mistake 12: Thinking Service Mesh Replaces NetworkPolicies

**What happens:** Candidates answer that deploying a service mesh eliminates the need for NetworkPolicies.

**Why it is wrong:** Service meshes (Istio, Linkerd) and NetworkPolicies operate at different layers:
- **NetworkPolicies:** L3/L4 (IP addresses, ports, protocols)
- **Service mesh:** L7 (HTTP methods, paths, headers, service identity, mTLS)

They are complementary. NetworkPolicies restrict which pods can communicate at the network level. The service mesh encrypts and controls traffic at the application level. Both should be used together for defense-in-depth.

**What to do instead:** Any answer saying one "replaces" the other is wrong. They complement each other.

**Example question:**

An Istio service mesh with strict mTLS is deployed. Are Kubernetes NetworkPolicies still needed?

A) No — mTLS provides all necessary security
B) Yes — NetworkPolicies provide L3/L4 network isolation that the service mesh does not replace
C) No — Istio's AuthorizationPolicy replaces NetworkPolicies
D) Yes — but only for egress traffic

**Correct: B)** NetworkPolicies and service mesh operate at different layers. Both are needed for comprehensive security.

---

## Mistake 13: Confusing Authentication and Authorization

**What happens:** Candidates mix up mechanisms for authentication (proving identity) with authorization (checking permissions).

**Why it is wrong:**

| Aspect | Authentication (AuthN) | Authorization (AuthZ) |
|--------|----------------------|---------------------|
| Question | "Who are you?" | "What can you do?" |
| Mechanisms | X.509 certs, OIDC, service account tokens, bearer tokens | RBAC, ABAC, Webhook, Node authorizer |
| Kubernetes API flag | `--authentication-*` | `--authorization-mode` |

**What to do instead:** If the question asks about identity verification → Authentication. If it asks about permissions → Authorization.

**Example question:**

OIDC (OpenID Connect) is a mechanism for:

A) Authorization — determining what a user can access
B) Authentication — verifying a user's identity via an external identity provider
C) Admission — controlling what resources can be created
D) Encryption — securing data in transit

**Correct: B)** OIDC is an authentication protocol. The identity provider verifies the user's identity and issues a token. RBAC (authorization) determines what the authenticated user can do.

---

## Mistake 14: Not Knowing NIST CSF Functions

**What happens:** Candidates cannot correctly map Kubernetes security controls to the five NIST CSF functions.

**Why it is wrong:** The five functions (Identify, Protect, Detect, Respond, Recover) have specific meanings:

**Quick mapping:**

| NIST Function | Kubernetes Example | Common Wrong Mapping |
|--------------|-------------------|---------------------|
| Identify | Asset inventory, risk assessment | Candidates confuse with Detect |
| Protect | RBAC, Network Policies, encryption | Candidates confuse with Detect |
| Detect | Falco, audit logging, monitoring | Candidates confuse with Protect |
| Respond | Pod isolation, credential revocation | Candidates confuse with Recover |
| Recover | Backup/restore, rebuilding | Candidates confuse with Respond |

**What to do instead:** Protect = preventive controls (before the incident). Detect = detective controls (during/after). Respond = immediate reaction. Recover = return to normal.

**Example question:**

Implementing RBAC with least privilege maps to which NIST CSF function?

A) Identify
B) Protect
C) Detect
D) Recover

**Correct: B)** RBAC is a protective safeguard — it prevents unauthorized access before an incident occurs.

---

## Mistake 15: Ignoring the "MOST" and "BEST" Qualifiers

**What happens:** Candidates select an answer that is technically correct but not the BEST answer when the question asks for "MOST effective," "BEST practice," or "PRIMARY benefit."

**Why it is wrong:** The KCSA often presents multiple partially correct answers. The exam expects you to identify the BEST one.

**What to do instead:**

**Decision hierarchy:**
1. The most specific answer beats a vague one
2. The answer that addresses the root cause beats a symptom fix
3. Defense-in-depth answers beat single-control answers
4. The answer most aligned with the principle of least privilege wins
5. The answer that matches the official Kubernetes recommendation wins

**Example question:**

What is the MOST effective way to protect Kubernetes Secrets?

A) Use RBAC to restrict access
B) Store Secrets in environment variables
C) Enable etcd encryption at rest, use RBAC, mount Secrets as volumes (not env vars), and use external secret management
D) Base64-encode the Secrets

**Correct: C)** While RBAC (A) is important, the MOST effective approach combines multiple controls — encryption at rest, RBAC, volume mounts, and external secret management. Base64 (D) is the default and provides no security. Environment variables (B) expose secrets in multiple ways.

---

> **Bottom Line:** Most KCSA mistakes come from imprecise knowledge — confusing similar concepts, attributing wrong capabilities to tools, or missing subtle distinctions in security standards. The 15 mistakes above represent the highest-frequency errors. If you understand WHY each mistake is wrong, you will avoid them on exam day.
