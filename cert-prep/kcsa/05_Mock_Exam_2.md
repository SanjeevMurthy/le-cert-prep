# KCSA Mock Exam 2

Higher difficulty — 60 questions — 90 minutes

---

## Exam Instructions

This is the second mock exam, designed to be slightly harder than Mock Exam 1. Questions emphasize edge cases, distinctions between similar concepts, and scenario-based reasoning.

| Rule | Detail |
|------|--------|
| **Time Limit** | 90 minutes (set a timer) |
| **Passing Score** | 75% (you need at least 45 out of 60 correct) |
| **Format** | Multiple-choice questions — select the ONE best answer |
| **Allowed Resources** | None — this is a closed-book exam |
| **Important** | This exam is intentionally harder. If you score 70%+ here, you are well-prepared for the real exam. |

### Domain Weight Distribution

| Domain | Questions | Weight |
|--------|-----------|--------|
| Overview of Cloud Native Security | Q1-Q8 | 14% |
| Kubernetes Cluster Component Security | Q9-Q22 | 22% |
| Kubernetes Security Fundamentals | Q23-Q35 | 22% |
| Kubernetes Threat Model | Q36-Q45 | 16% |
| Platform Security | Q46-Q55 | 16% |
| Compliance and Security Frameworks | Q56-Q60 | 10% |

---

## Questions

### Q1
In the 4Cs model, if the Cloud layer has a misconfigured IAM policy allowing public access to the cluster's underlying VMs, which statement is TRUE?

A) Kubernetes Network Policies can fully mitigate this risk
B) Pod Security Standards will prevent unauthorized access
C) No amount of Cluster, Container, or Code security can compensate for the Cloud layer vulnerability
D) RBAC will block the unauthorized access

---

### Q2
A team generates SBOMs for all container images. A new critical CVE is published for `libssl 3.0.2`. How does having SBOMs help?

A) The SBOMs automatically patch the affected images
B) The SBOMs can be searched to instantly identify all images containing `libssl 3.0.2` without rescanning
C) The SBOMs block deployment of affected images
D) The SBOMs encrypt the vulnerable library

---

### Q3
Cosign supports "keyless signing" using OIDC identity. What does this mean?

A) Images are signed without any cryptographic mechanism
B) A short-lived certificate is issued based on the signer's OIDC identity (e.g., GitHub Actions identity), eliminating the need to manage long-lived signing keys
C) The image is encrypted instead of signed
D) Only public images can be signed without a key

---

### Q4
Which SLSA level requires hermetic and reproducible builds?

A) SLSA Level 1
B) SLSA Level 2
C) SLSA Level 3
D) SLSA Level 4

---

### Q5
An organization uses multi-stage Docker builds to produce their container images. Why is this a supply chain security best practice?

A) Multi-stage builds are faster
B) The final image contains only the application and runtime — build tools, compilers, and intermediate artifacts are excluded, reducing the attack surface
C) Multi-stage builds automatically sign images
D) Multi-stage builds enforce Pod Security Standards

---

### Q6
The Sigstore project includes multiple components. What is the role of Rekor in the Sigstore ecosystem?

A) Rekor is a container image scanner
B) Rekor is an immutable transparency log that records signing events for public verification
C) Rekor is a certificate authority that issues signing certificates
D) Rekor is a Kubernetes admission controller

---

### Q7
A container image is scanned with Trivy and shows 0 CVEs. Does this guarantee the image is secure?

A) Yes — 0 CVEs means no vulnerabilities
B) No — scanning only detects known vulnerabilities; zero-days, logic bugs, and misconfigurations are not detected by CVE scanning
C) Yes — Trivy scans for all possible security issues
D) No — but only because Trivy is unreliable

---

### Q8
What is the relationship between VEX (Vulnerability Exploitability eXchange) and SBOMs?

A) VEX replaces SBOMs
B) VEX provides additional context about whether a vulnerability in an SBOM is actually exploitable in the specific product
C) VEX and SBOMs are the same thing
D) VEX is only used for source code, not container images

---

### Q9
The Kubernetes API server is configured with `--authorization-mode=Node,RBAC`. A request is made by a kubelet. In what order are the authorization modes evaluated?

A) RBAC first, then Node
B) Both simultaneously
C) Node first — if it allows or denies, the decision is final; if it makes no decision, RBAC is evaluated
D) Node first, but RBAC can override Node's decision

---

### Q10
An EncryptionConfiguration has the following providers listed: `kms`, `aescbc`, `identity`. A NEW Secret is created. Which provider encrypts it?

A) `identity` — because it is the fallback
B) `aescbc` — because it is in the middle
C) `kms` — because the FIRST provider in the list is used for writing
D) All three providers encrypt it simultaneously

---

### Q11
What happens to the Kubernetes cluster if etcd becomes unavailable?

A) Nothing — the cluster continues to operate normally using cached state
B) Existing workloads continue running, but no new resources can be created, modified, or deleted
C) All running pods are immediately terminated
D) Only the scheduler is affected

---

### Q12
The API server flag `--enable-admission-plugins=NodeRestriction,PodSecurity,AlwaysPullImages` is set. A pod spec includes `imagePullPolicy: IfNotPresent`. What happens to the `imagePullPolicy` when the pod is created?

A) It remains `IfNotPresent` because the pod spec explicitly set it
B) It is mutated to `Always` by the `AlwaysPullImages` admission controller
C) The pod is rejected because of the policy conflict
D) The `imagePullPolicy` is removed

---

### Q13
A kubelet is configured with `--authorization-mode=Webhook`. What does this mean?

A) The kubelet uses a static file for authorization decisions
B) The kubelet delegates authorization decisions to the API server, which evaluates RBAC policies
C) The kubelet allows all requests without authorization
D) The kubelet uses OIDC tokens for authorization

---

### Q14
Which API server flag specifies the file containing TLS certificate and key pairs for serving HTTPS?

A) `--etcd-certfile`
B) `--tls-cert-file` and `--tls-private-key-file`
C) `--service-account-key-file`
D) `--client-ca-file`

---

### Q15
An administrator runs `kubectl get secrets -A`. This command lists all Secrets in all namespaces. What RBAC permissions are required for this?

A) A Role with `get` and `list` on secrets in one namespace
B) A ClusterRole with `list` on secrets, bound via ClusterRoleBinding
C) Any authenticated user can list secrets
D) Only the `system:admin` user can list secrets

---

### Q16
What is the security risk of etcd peer communication without TLS?

A) Pods cannot access Secrets
B) An attacker with network access between etcd members could intercept or tamper with cluster state replication
C) The API server cannot connect to etcd
D) kubelet certificates cannot be rotated

---

### Q17
The `--service-account-lookup=true` flag on the API server does what?

A) Creates service accounts automatically
B) Validates that the service account token's associated service account still exists before accepting the request
C) Lists all service accounts in the cluster
D) Rotates service account tokens

---

### Q18
A pod runs a container with `securityContext.privileged: true`. What access does this container have?

A) Standard container access with no additional privileges
B) Full access to the host's devices, can mount any filesystem, bypasses all kernel security modules (AppArmor, SELinux, seccomp)
C) Access to other containers in the same pod only
D) Access to the Kubernetes API server with cluster-admin privileges

---

### Q19
Which control plane component is responsible for ensuring the desired number of pod replicas are running?

A) kube-scheduler
B) kube-controller-manager
C) kube-apiserver
D) etcd

---

### Q20
An organization configures the API server with `--audit-policy-file`. What does this file control?

A) Which authorization mode is used
B) Which API requests are logged, at what level (None, Metadata, Request, RequestResponse), and for which resources
C) Which admission controllers are enabled
D) Which users are allowed to access the API

---

### Q21
What is the security benefit of projected service account tokens compared to Secret-based tokens?

A) Projected tokens are encrypted; Secret-based tokens are not
B) Projected tokens are bound to specific pods, have a limited lifetime, and have a specific audience — reducing the impact of token theft
C) Projected tokens work with all Kubernetes versions; Secret-based tokens are deprecated in all versions
D) Projected tokens give more permissions than Secret-based tokens

---

### Q22
The kubelet's `--protect-kernel-defaults=true` flag does what?

A) Encrypts all kubelet communications
B) Causes the kubelet to error if required kernel parameters are not set to the kubelet's expected values, preventing startup on misconfigured nodes
C) Enables AppArmor on the node
D) Disables anonymous access to the kubelet API

---

### Q23
A ClusterRole has these rules:
```yaml
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]
- apiGroups: [""]
  resources: ["pods/exec"]
  verbs: ["create"]
```

What can a subject bound to this ClusterRole do?

A) Only read pod information
B) Read pod information AND exec into containers (which provides shell access to running containers)
C) Delete pods
D) Create new pods

---

### Q24
Which Pod Security Standard level requires a seccomp profile to be set?

A) Privileged
B) Baseline
C) Restricted
D) All levels

---

### Q25
A namespace has this NetworkPolicy:
```yaml
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: monitoring
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: database
    ports:
    - protocol: TCP
      port: 5432
```

Can pods in this namespace communicate with each other?

A) Yes — ingress and egress between pods in the same namespace is always allowed
B) No — the ingress rule only allows traffic from the `monitoring` namespace, and the egress rule only allows traffic to the `database` namespace on port 5432
C) Yes — podSelector: {} means all traffic is allowed
D) No — but only egress is blocked

---

### Q26
What is the difference between `kubectl auth can-i --list` and `kubectl auth can-i get pods`?

A) There is no difference
B) `--list` shows all permissions for the current user; `get pods` checks a specific permission
C) `--list` shows all users; `get pods` shows one user
D) `--list` is deprecated

---

### Q27
A Kubernetes Secret of type `kubernetes.io/tls` stores:

A) OAuth tokens
B) A TLS certificate and its associated private key
C) Docker registry credentials
D) SSH keys

---

### Q28
In RBAC, what does the `escalate` verb on the `roles` resource allow?

A) Deleting Roles
B) Creating or modifying a Role to have more permissions than the subject currently has
C) Listing all Roles
D) Binding a Role to a user

---

### Q29
A pod has this SecurityContext:
```yaml
securityContext:
  capabilities:
    drop:
    - ALL
    add:
    - NET_BIND_SERVICE
```

What is the effect?

A) The container has all Linux capabilities
B) The container has no capabilities
C) The container drops all capabilities and adds only NET_BIND_SERVICE — allowing it to bind to ports below 1024 but nothing else
D) The container has the same capabilities as a privileged container

---

### Q30
A Network Policy allows egress to DNS (UDP port 53) in the kube-system namespace. Why is this rule commonly needed?

A) To allow pods to communicate with the API server
B) To allow pods to resolve service names to IP addresses via CoreDNS, which runs in kube-system
C) To allow pods to access external websites
D) To allow kubelet communication

---

### Q31
The `enforce` mode of Pod Security Admission is set to `restricted` on a namespace. A Deployment tries to create a pod with `runAsNonRoot: false`. What happens?

A) The pod is created with a warning
B) The pod is created but logged in the audit log
C) The pod creation is rejected by the API server
D) The Deployment is created but the pod is never started

---

### Q32
What is the key difference between Kubernetes Secrets and ConfigMaps from a security perspective?

A) Secrets are encrypted at rest by default; ConfigMaps are not
B) Secrets are base64-encoded and can have RBAC, encryption at rest, and restricted access configured; ConfigMaps are intended for non-sensitive data
C) There is no security difference
D) ConfigMaps are more secure than Secrets

---

### Q33
A service account in namespace `frontend` has a RoleBinding to a Role that grants `get` on pods in `frontend`. The same service account has a ClusterRoleBinding to a ClusterRole that grants `list` on pods. What are the combined permissions?

A) `get` on pods in `frontend` only
B) `list` on pods in all namespaces only
C) `get` on pods in `frontend` AND `list` on pods in all namespaces (permissions are additive)
D) The ClusterRoleBinding overrides the RoleBinding

---

### Q34
Which Kubernetes resource allows you to set default resource requests and limits for pods in a namespace?

A) ResourceQuota
B) LimitRange
C) PodDisruptionBudget
D) NetworkPolicy

---

### Q35
A pod mounts a `hostPath` volume pointing to `/var/log`. What is the security risk?

A) No risk — `/var/log` is read-only
B) The pod can read (and potentially write) host node log files, which may contain sensitive information from other pods and system services
C) The pod can only access its own logs
D) `hostPath` volumes are blocked by default

---

### Q36
An attacker steals a service account token from a compromised pod. Using this token from their laptop (outside the cluster), they access the Kubernetes API. Which STRIDE category does the API access represent?

A) Spoofing — the attacker is impersonating the service account identity
B) Tampering
C) Repudiation
D) Denial of Service

---

### Q37
In the MITRE ATT&CK matrix for containers, an attacker running `kubectl get namespaces`, `kubectl get pods -A`, and `kubectl get services -A` is performing which tactic?

A) Persistence
B) Discovery
C) Credential Access
D) Initial Access

---

### Q38
An attacker creates a MutatingWebhookConfiguration that modifies every new pod to mount the host's Docker socket. This combines which MITRE ATT&CK tactics?

A) Discovery + Impact
B) Persistence + Privilege Escalation
C) Initial Access + Execution
D) Credential Access + Lateral Movement

---

### Q39
A container runs with `hostPID: true`. What attack technique does this enable?

A) The container can see all processes on the host, enabling it to read environment variables and memory of other containers via `/proc/<pid>/environ` and `/proc/<pid>/maps`
B) The container can access the Kubernetes API with cluster-admin privileges
C) The container can modify network routes
D) The container can access etcd directly

---

### Q40
An attacker deploys a pod that uses DNS to exfiltrate data by encoding sensitive data in DNS query names (e.g., `data.attacker.com`). Which MITRE ATT&CK tactic does this represent?

A) Discovery
B) Credential Access
C) Exfiltration (Command and Control / Impact)
D) Persistence

---

### Q41
Which Kubernetes-native mechanism can prevent a pod from accessing the cloud metadata endpoint at `169.254.169.254`?

A) Pod Security Standards
B) RBAC
C) Network Policy with an egress deny rule for CIDR `169.254.169.254/32`
D) SecurityContext

---

### Q42
An attacker with access to the Kubernetes API creates a Service of type `ExternalName` pointing to an internal database. What attack technique is this?

A) Persistence
B) Lateral Movement — using the Kubernetes DNS to create a stable route to an internal resource
C) Information Disclosure
D) Denial of Service

---

### Q43
A pod's container image includes `curl`, `wget`, `nmap`, and `nc`. What threat does this pose?

A) The tools automatically create security vulnerabilities
B) These tools give an attacker who gains container access the ability to scan networks, download payloads, and establish reverse shells
C) The tools bypass RBAC permissions
D) The tools disable NetworkPolicies

---

### Q44
An attacker creates a ValidatingWebhookConfiguration that blocks all pod deletions. What MITRE ATT&CK tactic does this represent?

A) Persistence — preventing defenders from removing the attacker's pods
B) Discovery
C) Initial Access
D) Credential Access

---

### Q45
Which combination of container settings provides the STRONGEST isolation for a multi-tenant cluster?

A) NetworkPolicies + RBAC
B) Namespace isolation + resource quotas
C) Sandboxed runtime (gVisor/Kata) + NetworkPolicies + RBAC + Pod Security Standards (restricted)
D) Service mesh + audit logging

---

### Q46
An OPA/Gatekeeper ConstraintTemplate defines:

A) The specific resources the policy applies to
B) The policy logic written in Rego that can be parameterized
C) The Kubernetes namespace where the policy is active
D) The RBAC permissions needed to create the policy

---

### Q47
Kyverno can generate resources automatically. Which of the following is a valid use case?

A) Kyverno generates new nodes when cluster capacity is low
B) Kyverno generates a default NetworkPolicy in every new namespace to enforce deny-all by default
C) Kyverno generates SSL certificates for all pods
D) Kyverno generates etcd backups

---

### Q48
Falco rules use three key fields. What are they?

A) apiVersion, kind, metadata
B) condition, output, priority
C) match, action, target
D) selector, template, spec

---

### Q49
A service mesh provides mTLS between services. A NetworkPolicy is also applied that restricts traffic between the same services. Do these conflict?

A) Yes — the service mesh and NetworkPolicy cannot coexist
B) No — they operate at different layers; NetworkPolicies operate at L3/L4 (IP/port), while the service mesh operates at L7 (application layer). Both are applied
C) Yes — the service mesh overrides NetworkPolicies
D) No — because the service mesh disables NetworkPolicies

---

### Q50
Which tool can scan Kubernetes YAML manifests, Terraform files, AND container images for security issues?

A) Falco
B) kube-bench
C) Trivy
D) Cosign

---

### Q51
An organization uses Kyverno to enforce that all pods must have a label `team`. A pod is submitted without this label. What happens if the Kyverno policy is a `mutate` policy that adds the label from the namespace annotation?

A) The pod is rejected
B) The pod is created with the `team` label automatically added from the namespace annotation
C) The pod is created without the label
D) Kyverno deletes the pod

---

### Q52
What is the difference between Istio's `PeerAuthentication` and `AuthorizationPolicy`?

A) They are the same thing
B) `PeerAuthentication` controls mTLS mode (whether mTLS is required); `AuthorizationPolicy` controls which services can access which services based on identity
C) `PeerAuthentication` is for external traffic; `AuthorizationPolicy` is for internal traffic
D) `PeerAuthentication` replaces RBAC; `AuthorizationPolicy` replaces NetworkPolicies

---

### Q53
kube-linter checks Kubernetes YAML for which types of issues?

A) Runtime syscall violations
B) Best practice violations like missing resource limits, running as root, missing readiness probes, and missing network policies
C) CIS Benchmark compliance
D) Image vulnerability CVEs

---

### Q54
An admission controller rejects all images not from `registry.internal.com`. Which tool is BEST suited for this?

A) Falco
B) Trivy
C) OPA/Gatekeeper or Kyverno (validating admission policy)
D) kube-bench

---

### Q55
Cilium uses eBPF instead of iptables for networking. What is ONE security advantage of this approach?

A) eBPF programs run in user space, which is safer
B) eBPF provides kernel-level visibility into network traffic with lower overhead, enabling more granular security policies (L7 filtering, DNS-aware policies)
C) eBPF encrypts all traffic by default
D) eBPF replaces RBAC

---

### Q56
An organization runs kube-bench and receives a FAIL for CIS Benchmark item 1.2.6: "Ensure that the --kubelet-certificate-authority flag is set." What does this mean?

A) The kubelet does not have a certificate
B) The API server is not verifying the kubelet's TLS certificate, meaning it could be connecting to a rogue kubelet
C) etcd certificates are misconfigured
D) RBAC is not enabled

---

### Q57
NIST SP 800-190 (Application Container Security Guide) specifically addresses which risks?

A) Only cloud infrastructure risks
B) Image vulnerabilities, registry security, orchestrator (Kubernetes) risks, container runtime risks, and host OS risks
C) Only network security risks
D) Only compliance and audit requirements

---

### Q58
For SOC 2 compliance, why is Kubernetes audit logging essential?

A) Audit logs are optional for SOC 2
B) Audit logs provide evidence that access controls are operating effectively — showing who accessed what resources and when, which auditors require for the Security Trust Service Criterion
C) Audit logs replace the need for RBAC
D) Audit logs are only needed for PCI DSS

---

### Q59
An organization must demonstrate GDPR compliance for a Kubernetes workload processing EU personal data. Which Kubernetes capability supports the "right to erasure"?

A) Pod Security Standards
B) Network Policies
C) The ability to identify and delete data across persistent volumes, databases, and backups accessible from the cluster
D) Image scanning with Trivy

---

### Q60
A compliance framework requires that any change to RBAC resources (Roles, ClusterRoles, RoleBindings, ClusterRoleBindings) must be logged with full request details. Which audit policy configuration satisfies this?

A) Audit level `None` for all resources
B) Audit level `Metadata` for RBAC resources
C) Audit level `Request` or `RequestResponse` for RBAC resources
D) No audit policy is needed — RBAC changes are logged automatically

---

## Answer Key

### Q1
**Correct: C) No amount of Cluster, Container, or Code security can compensate for the Cloud layer vulnerability**

The 4Cs model establishes that each inner layer depends on the security of the outer layers. If the Cloud layer (infrastructure) is compromised — in this case, VMs publicly accessible due to IAM misconfiguration — Kubernetes-level controls (Network Policies, PSS, RBAC) cannot prevent direct access to the underlying infrastructure. The attacker bypasses Kubernetes entirely by accessing the VMs directly.

---

### Q2
**Correct: B) The SBOMs can be searched to instantly identify all images containing `libssl 3.0.2` without rescanning**

SBOMs provide a pre-computed inventory of all components in each image. When a new CVE is published, you search the SBOMs rather than rescanning every image. This dramatically reduces response time from hours to seconds. SBOMs do not auto-patch (A), block deployments (C), or encrypt anything (D).

---

### Q3
**Correct: B) A short-lived certificate is issued based on the signer's OIDC identity (e.g., GitHub Actions identity), eliminating the need to manage long-lived signing keys**

Keyless signing uses Sigstore's Fulcio CA to issue a short-lived certificate based on the signer's OIDC identity. The signing event is recorded in the Rekor transparency log. This eliminates the operational burden of managing, rotating, and securing long-lived signing keys. It is NOT unsigned (A), NOT encryption (C), and works with any image (D).

---

### Q4
**Correct: D) SLSA Level 4**

SLSA Level 4 requires hermetic builds (no network access, no uncontrolled external dependencies) and reproducible builds (building the same source always produces the same output). Level 1 is documented build (A). Level 2 is build service with provenance (B). Level 3 is hardened build platform (C).

---

### Q5
**Correct: B) The final image contains only the application and runtime — build tools, compilers, and intermediate artifacts are excluded, reducing the attack surface**

Multi-stage builds allow you to use one stage for building (with compilers, build tools) and a separate stage for the final image (only runtime and application binary). Build tools and intermediate files are not included in the final image, reducing the attack surface and potential CVEs. They are not inherently faster (A), do not sign images (C), or enforce PSS (D).

---

### Q6
**Correct: B) Rekor is an immutable transparency log that records signing events for public verification**

Rekor is an append-only transparency log in the Sigstore ecosystem. It records who signed what and when, providing an auditable trail. This enables anyone to verify that a signing event occurred. Rekor is not a scanner (A), not a CA (C — that is Fulcio), and not an admission controller (D).

---

### Q7
**Correct: B) No — scanning only detects known vulnerabilities; zero-days, logic bugs, and misconfigurations are not detected by CVE scanning**

0 CVEs means no KNOWN vulnerabilities were found. This does not guarantee the image is free from zero-day vulnerabilities, application logic bugs, misconfigured services, embedded secrets, or overprivileged configurations. CVE scanning is necessary but not sufficient for security. Trivy IS reliable (D is wrong), but even perfect tools cannot find unknown vulnerabilities.

---

### Q8
**Correct: B) VEX provides additional context about whether a vulnerability in an SBOM is actually exploitable in the specific product**

VEX (Vulnerability Exploitability eXchange) is a companion to SBOMs. An SBOM might list a vulnerable component, but VEX can indicate that the vulnerability is "not affected" because the vulnerable code path is not used, or "under investigation." This reduces false positives in vulnerability management. VEX does NOT replace SBOMs (A), is NOT the same as SBOMs (C), and applies to any software (D).

---

### Q9
**Correct: C) Node first — if it allows or denies, the decision is final; if it makes no decision, RBAC is evaluated**

Authorization modes are evaluated in the order specified. The Node authorizer handles kubelet-specific requests. If Node makes a decision (allow or deny), that decision is used. If the Node authorizer does not handle the request (returns "no opinion"), RBAC is evaluated next. They are NOT evaluated in reverse order (A), simultaneously (B), or with RBAC overriding (D).

---

### Q10
**Correct: C) `kms` — because the FIRST provider in the list is used for writing**

When writing new data, Kubernetes uses the FIRST provider in the EncryptionConfiguration. Since `kms` is listed first, all new Secrets are encrypted using the KMS provider. For reading, providers are tried in order until one successfully decrypts. `identity` (A) is the fallback for reading. `aescbc` (B) is second. They do not encrypt simultaneously (D).

---

### Q11
**Correct: B) Existing workloads continue running, but no new resources can be created, modified, or deleted**

When etcd is unavailable, the API server cannot persist any changes. Existing pods continue running because the kubelet manages them locally. However, no new pods can be scheduled, no Deployments can be updated, and no resources can be modified. Pods are NOT immediately terminated (C). The cluster does NOT operate normally (A). All control plane functions are affected, not just the scheduler (D).

---

### Q12
**Correct: B) It is mutated to `Always` by the `AlwaysPullImages` admission controller**

The `AlwaysPullImages` admission controller is a mutating admission controller that changes `imagePullPolicy` to `Always` on all containers, regardless of what the pod spec originally set. This ensures that registry credentials are verified on every pull and prevents use of potentially malicious cached images. The spec does not remain unchanged (A). The pod is not rejected (C). The field is not removed (D).

---

### Q13
**Correct: B) The kubelet delegates authorization decisions to the API server, which evaluates RBAC policies**

When the kubelet is configured with webhook authorization, it sends authorization requests to the API server's SubjectAccessReview endpoint. The API server then evaluates its own authorization policies (typically RBAC) to determine if the request to the kubelet should be allowed. It does not use a static file (A), allow everything (C), or use OIDC (D).

---

### Q14
**Correct: B) `--tls-cert-file` and `--tls-private-key-file`**

These flags specify the TLS certificate and private key the API server uses for its HTTPS endpoint. `--etcd-certfile` (A) is for the API server's client certificate when connecting to etcd. `--service-account-key-file` (C) is for verifying service account tokens. `--client-ca-file` (D) is the CA used to verify client certificates.

---

### Q15
**Correct: B) A ClusterRole with `list` on secrets, bound via ClusterRoleBinding**

`kubectl get secrets -A` lists Secrets across ALL namespaces. This requires a ClusterRole with `list` permission on the `secrets` resource, bound to the user via a ClusterRoleBinding. A namespace-scoped Role (A) would only allow listing in one namespace. Not all users can list secrets (C). It is not limited to a specific user (D) — any user with the correct RBAC can do this.

---

### Q16
**Correct: B) An attacker with network access between etcd members could intercept or tamper with cluster state replication**

etcd peer communication replicates data between etcd cluster members. Without TLS, this communication is plaintext, allowing a network attacker to eavesdrop on all cluster state changes or inject tampered data. This does not affect pod Secret access (A), API server connectivity (C), or certificate rotation (D) directly.

---

### Q17
**Correct: B) Validates that the service account token's associated service account still exists before accepting the request**

With `--service-account-lookup=true`, the API server checks that the service account referenced by a token still exists. If the service account was deleted, the token is rejected. This prevents use of tokens from deleted service accounts. It does not create accounts (A), list them (C), or rotate tokens (D).

---

### Q18
**Correct: B) Full access to the host's devices, can mount any filesystem, bypasses all kernel security modules (AppArmor, SELinux, seccomp)**

A privileged container has nearly equivalent access to the host as a process running directly on the host. It can access all devices in `/dev`, mount filesystems, load kernel modules, and bypass AppArmor, SELinux, and seccomp profiles. It does not give API server admin access (D) — that requires separate RBAC permissions. It is not limited to the pod (C) or standard access (A).

---

### Q19
**Correct: B) kube-controller-manager**

The controller manager runs controllers including the ReplicaSet controller, which ensures the desired number of replicas are running. The scheduler (A) assigns pods to nodes. The API server (C) handles requests. etcd (D) stores state. The controller manager watches for discrepancies between desired and actual state and takes corrective action.

---

### Q20
**Correct: B) Which API requests are logged, at what level (None, Metadata, Request, RequestResponse), and for which resources**

The audit policy file defines rules that specify the audit level for different types of API requests. Each rule can match on users, resources, namespaces, and verbs, and specifies the audit level. It does not control authorization (A), admission controllers (C), or user access (D).

---

### Q21
**Correct: B) Projected tokens are bound to specific pods, have a limited lifetime, and have a specific audience — reducing the impact of token theft**

Projected service account tokens include three key improvements: they are bound to the specific pod (cannot be used by other pods), they expire after a configurable time (default 1 hour), and they have an audience field (can only be used with specific API servers). This limits the blast radius of token theft. They are NOT encrypted differently (A). Secret-based tokens are not deprecated in all versions (C). They do NOT give more permissions (D).

---

### Q22
**Correct: B) Causes the kubelet to error if required kernel parameters are not set to the kubelet's expected values, preventing startup on misconfigured nodes**

`--protect-kernel-defaults=true` makes the kubelet check that certain kernel parameters (e.g., `vm.overcommit_memory`, `kernel.panic`) are set to values that the kubelet requires. If they are not, the kubelet refuses to start. This prevents running Kubernetes on nodes with insecure kernel configurations. It does not encrypt communications (A), enable AppArmor (C), or disable anonymous access (D).

---

### Q23
**Correct: B) Read pod information AND exec into containers (which provides shell access to running containers)**

The `pods/exec` subresource with `create` verb allows `kubectl exec` — gaining shell access inside running containers. This is a highly privileged permission because it enables code execution inside any container the subject has access to. Combined with `get`/`list` on pods, the subject can find and exec into any container. They cannot delete (C) or create (D) pods without those specific verbs.

---

### Q24
**Correct: C) Restricted**

The Restricted level requires that pods have a seccomp profile set (either `RuntimeDefault` or `Localhost`). The Baseline level (B) does not require seccomp — it only prevents known escalations. The Privileged level (A) has no restrictions. Not all levels require it (D).

---

### Q25
**Correct: B) No — the ingress rule only allows traffic from the `monitoring` namespace, and the egress rule only allows traffic to the `database` namespace on port 5432**

The policy selects all pods (empty `podSelector`) and specifies both Ingress and Egress policy types. Ingress is only allowed from namespaces labeled `name=monitoring`. Egress is only allowed to namespaces labeled `name=database` on TCP port 5432. Pods in this namespace cannot communicate with each other because the ingress rule does not include the local namespace, and the egress rule does not allow traffic to the local namespace. Same-namespace traffic is NOT always allowed (A). Empty `podSelector` means "select all pods" for policy application, not "allow all" (C).

---

### Q26
**Correct: B) `--list` shows all permissions for the current user; `get pods` checks a specific permission**

`kubectl auth can-i --list` shows all verbs and resources the current user is authorized for across the cluster (or in a specific namespace with `-n`). `kubectl auth can-i get pods` checks a single specific permission and returns "yes" or "no." They serve different purposes (A). `--list` does not show users (C) and is not deprecated (D).

---

### Q27
**Correct: B) A TLS certificate and its associated private key**

A Secret of type `kubernetes.io/tls` requires `tls.crt` (certificate) and `tls.key` (private key) data fields. It is specifically designed for TLS certificate/key pairs used by Ingress controllers and other TLS-terminating components. OAuth tokens (A) use `Opaque` type. Docker credentials (C) use `kubernetes.io/dockerconfigjson`. SSH keys (D) use `kubernetes.io/ssh-auth`.

---

### Q28
**Correct: B) Creating or modifying a Role to have more permissions than the subject currently has**

The `escalate` verb is a special RBAC verb that allows a subject to create or modify Roles/ClusterRoles with permissions exceeding their own. Without `escalate`, RBAC prevents privilege escalation — you cannot grant permissions you do not already have. It does not delete Roles (A), list them (C), or bind them (D — that is the `bind` verb).

---

### Q29
**Correct: C) The container drops all capabilities and adds only NET_BIND_SERVICE — allowing it to bind to ports below 1024 but nothing else**

`drop: ALL` removes all Linux capabilities. `add: NET_BIND_SERVICE` adds back only the ability to bind to privileged ports (below 1024). This is the principle of least privilege — granting only the minimum capability needed. The container does not have all capabilities (A), is not empty (B — it has one capability), and is far from privileged (D).

---

### Q30
**Correct: B) To allow pods to resolve service names to IP addresses via CoreDNS, which runs in kube-system**

CoreDNS (the cluster DNS service) runs in the `kube-system` namespace. When a NetworkPolicy restricts egress, pods cannot reach CoreDNS unless an explicit egress rule allows UDP port 53 to kube-system. Without DNS resolution, pods cannot connect to services by name. This is not about API server communication (A), external websites (C), or kubelet (D).

---

### Q31
**Correct: C) The pod creation is rejected by the API server**

The `enforce` mode rejects pods that violate the specified Pod Security Standard level. The Restricted level requires `runAsNonRoot: true`, so `runAsNonRoot: false` is a direct violation. The pod is rejected at admission time — the API server returns an error. It is not just warned (A), not just audited (B), and the Deployment controller will record the failure event (D is inaccurate — the pod is never created, not "created but not started").

---

### Q32
**Correct: B) Secrets are base64-encoded and can have RBAC, encryption at rest, and restricted access configured; ConfigMaps are intended for non-sensitive data**

Secrets are designed for sensitive data with additional security options: RBAC can restrict access, encryption at rest can be configured, and they are not displayed by default in `kubectl get` output. ConfigMaps store non-sensitive configuration data. Secrets are NOT encrypted by default (A is wrong). There IS a meaningful difference (C). ConfigMaps are NOT more secure (D).

---

### Q33
**Correct: C) `get` on pods in `frontend` AND `list` on pods in all namespaces (permissions are additive)**

RBAC permissions are additive (union). The RoleBinding grants `get` on pods in `frontend`. The ClusterRoleBinding grants `list` on pods cluster-wide. Both bindings apply simultaneously — the service account has both permissions. RBAC never subtracts permissions. Bindings do not override each other (D).

---

### Q34
**Correct: B) LimitRange**

A LimitRange sets default resource requests/limits for pods in a namespace and can enforce minimum/maximum values. ResourceQuota (A) sets aggregate limits for the entire namespace (total CPU, memory, pod count) but does not set per-pod defaults. PodDisruptionBudget (C) controls availability during disruptions. NetworkPolicy (D) controls network traffic.

---

### Q35
**Correct: B) The pod can read (and potentially write) host node log files, which may contain sensitive information from other pods and system services**

A `hostPath` volume mounting `/var/log` gives the pod access to the node's log directory. Node logs may contain application logs from other pods, system service logs, kubelet logs, and other sensitive information. With write access, the pod could also tamper with logs. `/var/log` is NOT read-only by default (A). The pod accesses ALL logs in the directory, not just its own (C). `hostPath` volumes are NOT blocked by default (D) — only the Restricted PSS level blocks them.

---

### Q36
**Correct: A) Spoofing — the attacker is impersonating the service account identity**

Using a stolen service account token to make API requests is identity spoofing. The attacker is presenting credentials that belong to a different identity (the service account) and being treated as that identity by the API server. The actual act of authenticating with a stolen credential is Spoofing. Subsequent actions (like reading data) would be Information Disclosure, but the authentication act itself is Spoofing.

---

### Q37
**Correct: B) Discovery**

Running commands to enumerate namespaces, pods, and services across the cluster is the Discovery tactic — mapping the environment to understand what resources exist and identify valuable targets. This is typically one of the first tactics after gaining access. Persistence (A) is about maintaining access. Credential Access (C) is about stealing credentials. Initial Access (D) was already achieved.

---

### Q38
**Correct: B) Persistence + Privilege Escalation**

The MutatingWebhookConfiguration provides Persistence — it automatically modifies every new pod, surviving pod deletions and redeployments. Mounting the Docker socket provides Privilege Escalation — access to the container runtime socket allows creating privileged containers, effectively giving root access to the node. Discovery + Impact (A) does not fit. Initial Access (C) was already achieved. Credential Access + Lateral Movement (D) are not the primary tactics.

---

### Q39
**Correct: A) The container can see all processes on the host, enabling it to read environment variables and memory of other containers via `/proc/<pid>/environ` and `/proc/<pid>/maps`**

`hostPID: true` shares the host's PID namespace. The container can see ALL processes running on the host, including those in other containers. Via `/proc/<pid>/environ`, the container can read environment variables (which may contain secrets) of any process. This does not directly give API admin access (B), modify routes (C), or access etcd (D).

---

### Q40
**Correct: C) Exfiltration (Command and Control / Impact)**

DNS tunneling (encoding data in DNS queries) is an exfiltration technique — data leaves the cluster via DNS queries to an attacker-controlled DNS server. This can bypass egress Network Policies because DNS traffic (UDP 53) is often allowed. Discovery (A) is about mapping. Credential Access (B) is about stealing credentials. Persistence (D) is about maintaining access.

---

### Q41
**Correct: C) Network Policy with an egress deny rule for CIDR `169.254.169.254/32`**

A NetworkPolicy can block egress traffic to specific CIDR ranges. By denying egress to `169.254.169.254/32`, pods are prevented from reaching the cloud metadata endpoint. Pod Security Standards (A) restrict pod configurations but not network destinations. RBAC (B) controls Kubernetes API access, not network traffic. SecurityContext (D) controls container privileges, not network routing.

---

### Q42
**Correct: B) Lateral Movement — using the Kubernetes DNS to create a stable route to an internal resource**

An ExternalName Service creates a CNAME DNS record within the cluster. By pointing it to an internal database hostname, the attacker creates a stable, DNS-based route to a resource that might otherwise require direct IP access. This facilitates lateral movement by making internal services easily accessible from any pod. It is not purely Persistence (A), Information Disclosure (C), or DoS (D).

---

### Q43
**Correct: B) These tools give an attacker who gains container access the ability to scan networks, download payloads, and establish reverse shells**

Including network utilities in container images provides post-exploitation capabilities. `nmap` scans networks, `curl`/`wget` download additional payloads, and `nc` (netcat) establishes reverse shells. Distroless images mitigate this by excluding all such tools. The tools do not automatically create vulnerabilities (A), bypass RBAC (C), or disable NetworkPolicies (D).

---

### Q44
**Correct: A) Persistence — preventing defenders from removing the attacker's pods**

A ValidatingWebhookConfiguration that blocks all pod deletions prevents incident responders from removing malicious pods. This is a Persistence technique — ensuring the attacker's foothold cannot be easily removed. It is not Discovery (B), Initial Access (C), or Credential Access (D).

---

### Q45
**Correct: C) Sandboxed runtime (gVisor/Kata) + NetworkPolicies + RBAC + Pod Security Standards (restricted)**

The strongest isolation combines multiple layers: sandboxed runtimes provide VM-level or user-space kernel isolation; NetworkPolicies restrict network communication; RBAC controls API access; and PSS Restricted prevents privilege escalation. NetworkPolicies + RBAC alone (A) lack runtime isolation. Namespaces + quotas (B) do not provide security isolation. Service mesh + audit logging (D) provide encryption and visibility but not container isolation.

---

### Q46
**Correct: B) The policy logic written in Rego that can be parameterized**

A ConstraintTemplate defines the Rego logic for a policy class. It can be parameterized so that the same logic can be applied with different parameters via Constraint objects. The Constraint (not the Template) specifies which resources to target (A). The Template is not namespace-scoped (C). RBAC is separate (D).

---

### Q47
**Correct: B) Kyverno generates a default NetworkPolicy in every new namespace to enforce deny-all by default**

Kyverno's `generate` policy type can automatically create resources when a trigger occurs (e.g., new namespace creation). Generating a default deny-all NetworkPolicy in every new namespace is a common and valid use case. Kyverno cannot create nodes (A), generate SSL certificates (C), or create etcd backups (D).

---

### Q48
**Correct: B) condition, output, priority**

Falco rules consist of: `condition` (a filter expression using syscall fields that defines when the rule triggers), `output` (the alert message template with dynamic fields), and `priority` (severity level: EMERGENCY, ALERT, CRITICAL, ERROR, WARNING, NOTICE, INFORMATIONAL, DEBUG). The other options describe Kubernetes resources (A, D) or generic firewall rules (C).

---

### Q49
**Correct: B) No — they operate at different layers; NetworkPolicies operate at L3/L4 (IP/port), while the service mesh operates at L7 (application layer). Both are applied**

NetworkPolicies and service mesh security are complementary, not conflicting. NetworkPolicies filter at the network layer (IP addresses, ports, protocols). The service mesh operates at the application layer (HTTP methods, paths, service identities, mTLS). Both are enforced — traffic must be allowed by NetworkPolicies AND authorized by the service mesh. They can coexist (A, C wrong) and do not disable each other (D).

---

### Q50
**Correct: C) Trivy**

Trivy is a comprehensive scanner that can analyze container images (CVEs), Kubernetes YAML (misconfigurations), Terraform/CloudFormation (IaC misconfigurations), filesystems, and Git repositories. Falco (A) is runtime detection. kube-bench (B) checks CIS Benchmarks only. Cosign (D) signs images.

---

### Q51
**Correct: B) The pod is created with the `team` label automatically added from the namespace annotation**

A Kyverno mutate policy modifies the request before it is persisted. If the policy is configured to add the `team` label from the namespace annotation, the pod is created with the label automatically added — the user does not need to include it. The pod is NOT rejected (A — that would be a validate policy). It is NOT created without the label (C). Kyverno does NOT delete pods (D).

---

### Q52
**Correct: B) `PeerAuthentication` controls mTLS mode (whether mTLS is required); `AuthorizationPolicy` controls which services can access which services based on identity**

`PeerAuthentication` sets the mTLS mode (STRICT, PERMISSIVE, DISABLE) at mesh, namespace, or workload level. `AuthorizationPolicy` defines access control rules based on service identity, request attributes, and more. They are NOT the same (A), NOT split by traffic direction (C), and do NOT replace Kubernetes-native tools (D).

---

### Q53
**Correct: B) Best practice violations like missing resource limits, running as root, missing readiness probes, and missing network policies**

kube-linter performs static analysis on Kubernetes YAML manifests, checking for common best practice violations and security misconfigurations. It does not monitor runtime (A), check CIS benchmarks (C), or scan for image CVEs (D).

---

### Q54
**Correct: C) OPA/Gatekeeper or Kyverno (validating admission policy)**

Admission controllers are the correct mechanism for enforcing image registry restrictions. OPA/Gatekeeper or Kyverno can create policies that validate the image field of container specs and reject pods using images from unapproved registries. Falco (A) detects runtime events but cannot block deployments. Trivy (B) scans for vulnerabilities. kube-bench (D) checks CIS benchmarks.

---

### Q55
**Correct: B) eBPF provides kernel-level visibility into network traffic with lower overhead, enabling more granular security policies (L7 filtering, DNS-aware policies)**

eBPF programs run in KERNEL space (not user space — A is wrong), providing deep visibility into network traffic with minimal overhead. This enables Cilium to implement L7-aware security policies (e.g., allow HTTP GET but deny POST), DNS-aware policies, and process-level network filtering. eBPF does not encrypt by default (C) and does not replace RBAC (D).

---

### Q56
**Correct: B) The API server is not verifying the kubelet's TLS certificate, meaning it could be connecting to a rogue kubelet**

The `--kubelet-certificate-authority` flag tells the API server which CA to use when verifying the kubelet's TLS certificate. Without this flag, the API server does not verify the kubelet's certificate, meaning it could be communicating with a man-in-the-middle or rogue kubelet. This is NOT about the kubelet lacking a certificate (A), etcd (C), or RBAC (D).

---

### Q57
**Correct: B) Image vulnerabilities, registry security, orchestrator (Kubernetes) risks, container runtime risks, and host OS risks**

NIST SP 800-190 specifically addresses application container security across all layers: images, registries, orchestrators, runtimes, and host operating systems. It is NOT limited to cloud infrastructure (A), network security (C), or compliance (D).

---

### Q58
**Correct: B) Audit logs provide evidence that access controls are operating effectively — showing who accessed what resources and when, which auditors require for the Security Trust Service Criterion**

SOC 2 Type II requires evidence that security controls are operating effectively over time. Kubernetes audit logs demonstrate that access controls (RBAC) are functioning, showing who performed which actions on which resources. Without audit logs, there is no evidence trail for auditors. Audit logs are NOT optional for SOC 2 Security (A). They do NOT replace RBAC (C). They are needed for SOC 2, not just PCI DSS (D).

---

### Q59
**Correct: C) The ability to identify and delete data across persistent volumes, databases, and backups accessible from the cluster**

GDPR's "right to erasure" (Article 17) requires organizations to delete personal data upon request. In a Kubernetes environment, this means identifying where personal data resides (databases, persistent volumes, logs, backups) and being able to delete it completely. This requires data mapping and deletion capabilities. PSS (A), Network Policies (B), and Trivy (D) do not address data erasure.

---

### Q60
**Correct: C) Audit level `Request` or `RequestResponse` for RBAC resources**

The `Request` level logs metadata AND the request body, showing the full content of RBAC changes (who changed what, and what the new permissions are). `RequestResponse` also captures the response. `None` (A) logs nothing. `Metadata` (B) logs who made the change and when, but not the details of what changed. RBAC changes are NOT automatically logged at the required detail level (D) — audit logging must be explicitly configured.

---

## Scoring

Count your correct answers and calculate your percentage:

| Score | Percentage | Assessment |
|-------|-----------|------------|
| 54-60 | 90-100% | Outstanding — exam ready |
| 45-53 | 75-88% | Passing — ready with minor review |
| 36-44 | 60-73% | Close — focus on weak domains |
| 27-35 | 45-58% | Needs significant study |
| Below 27 | < 45% | Not ready — structured course recommended |

> **Note:** This mock exam is intentionally harder than Mock Exam 1. If you score 70%+ here, you are well-prepared for the real KCSA exam.

### Your Score: ___ / 60 = ___%
