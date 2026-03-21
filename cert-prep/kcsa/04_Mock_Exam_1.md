# KCSA Mock Exam 1

Standard difficulty — 60 questions — 90 minutes

---

## Exam Instructions

This mock exam simulates the real KCSA (Kubernetes and Cloud Native Security Associate) exam. Follow these rules for an authentic experience:

| Rule | Detail |
|------|--------|
| **Time Limit** | 90 minutes (set a timer) |
| **Passing Score** | 75% (you need at least 45 out of 60 correct) |
| **Format** | Multiple-choice questions — select the ONE best answer |
| **Allowed Resources** | None — this is a closed-book exam |
| **Important** | Read each question fully before answering. Do not spend more than 2 minutes on any single question. Flag difficult questions and return to them. |

### Domain Weight Distribution

```mermaid
pie title Mock Exam 1 — Domain Weight Distribution
    "Cloud Native Security (14%)" : 8
    "Cluster Component Security (22%)" : 14
    "Security Fundamentals (22%)" : 13
    "Threat Model (16%)" : 10
    "Platform Security (16%)" : 10
    "Compliance & Frameworks (10%)" : 5
```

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
The 4Cs of Cloud Native Security represent which security approach?

A) Microsegmentation
B) Zero Trust Architecture
C) Defense-in-Depth
D) Shift Left Security

---

### Q2
Which tool generates a Software Bill of Materials (SBOM) in SPDX or CycloneDX format from a container image?

A) Falco
B) Trivy
C) kube-bench
D) OPA/Gatekeeper

---

### Q3
In the software supply chain, at which stage does image signing with Cosign typically occur?

A) During source code development
B) After the container image is built, before pushing to the registry
C) During Kubernetes pod scheduling
D) At runtime, when the container starts

---

### Q4
What is the primary benefit of using distroless container images?

A) They are faster to build
B) They reduce the attack surface by removing shells, package managers, and unnecessary OS components
C) They include built-in vulnerability scanning
D) They automatically enforce Pod Security Standards

---

### Q5
Which SBOM format is an ISO/IEC standard maintained by the Linux Foundation?

A) CycloneDX
B) SPDX
C) SARIF
D) STIX

---

### Q6
A CI/CD pipeline builds an image, signs it with Cosign, and pushes both to the registry. What happens if an attacker replaces the image in the registry after signing?

A) The Cosign signature automatically updates to match the new image
B) The signature becomes invalid because the image digest has changed
C) The signature remains valid because it is tied to the image tag
D) Cosign detects the change and removes the attacker's image

---

### Q7
Which component of the SLSA framework ensures that build metadata cannot be forged?

A) Source code review
B) Non-forgeable provenance
C) Hermetic builds
D) Dependency management

---

### Q8
An organization discovers that a third-party library in their container image has a critical CVE. Which supply chain security practice would have enabled them to identify the affected image most quickly?

A) Image signing
B) Runtime monitoring with Falco
C) SBOM analysis — searching the SBOM for the affected library across all images
D) Network Policies blocking egress

---

### Q9
Which Kubernetes component is the ONLY one that communicates directly with etcd?

A) kubelet
B) kube-scheduler
C) kube-apiserver
D) kube-controller-manager

---

### Q10
What is the purpose of the `--anonymous-auth=false` flag on the Kubernetes API server?

A) It disables all authentication
B) It prevents unauthenticated requests from being accepted by the API server
C) It blocks all traffic from service accounts
D) It disables RBAC authorization

---

### Q11
Which encryption provider in an EncryptionConfiguration uses an external key management service for the strongest key protection?

A) aescbc
B) aesgcm
C) identity
D) kms

---

### Q12
The `NodeRestriction` admission controller prevents kubelets from doing which of the following?

A) Scheduling pods on their own node
B) Modifying labels on nodes other than their own
C) Reading ConfigMaps referenced by pods on their node
D) Pulling container images from private registries

---

### Q13
What is the default kubelet read-only port, and why should it be disabled?

A) Port 10250; it allows unauthenticated write access
B) Port 10255; it exposes pod and node information without authentication
C) Port 6443; it bypasses API server authentication
D) Port 2379; it exposes etcd data

---

### Q14
Which authentication mechanism does Kubernetes use natively for pod-to-API-server communication?

A) X.509 client certificates
B) OIDC tokens
C) Service account tokens (JWTs)
D) LDAP

---

### Q15
In the API server request flow, what is the correct order of processing?

A) Authorization → Authentication → Admission → etcd
B) Authentication → Admission → Authorization → etcd
C) Authentication → Authorization → Mutating Admission → Validating Admission → etcd
D) Admission → Authentication → Authorization → etcd

---

### Q16
Why is ABAC (Attribute-Based Access Control) generally not recommended for production Kubernetes clusters?

A) ABAC does not support namespace-scoped permissions
B) ABAC policies are stored in a file and require restarting the API server to update
C) ABAC cannot be combined with other authorization modes
D) ABAC does not support denying requests

---

### Q17
Which container runtime provides VM-level isolation by running each pod in a lightweight virtual machine?

A) containerd
B) CRI-O
C) Kata Containers
D) runc

---

### Q18
A security team wants to ensure that all communication between the API server and etcd is encrypted. Which etcd configuration flags must be set?

A) `--listen-peer-urls` and `--initial-cluster`
B) `--cert-file`, `--key-file`, and `--trusted-ca-file`
C) `--data-dir` and `--snapshot-count`
D) `--advertise-client-urls` and `--listen-client-urls`

---

### Q19
gVisor (runsc) provides container isolation by:

A) Running each container in a separate virtual machine
B) Intercepting system calls in user space, preventing direct kernel access
C) Encrypting all container filesystem operations
D) Replacing the container network stack with an encrypted tunnel

---

### Q20
Which API server flag configures the authorization modes used by the cluster?

A) `--enable-admission-plugins`
B) `--authentication-token-webhook-config-file`
C) `--authorization-mode`
D) `--service-account-key-file`

---

### Q21
An organization uses OpenID Connect (OIDC) for Kubernetes authentication. Which entity issues the identity tokens?

A) The Kubernetes API server
B) The kubelet
C) An external Identity Provider (e.g., Okta, Azure AD, Google)
D) etcd

---

### Q22
Bootstrap tokens in Kubernetes are primarily used for:

A) Authenticating end users to the Kubernetes dashboard
B) Allowing new nodes to join the cluster during `kubeadm join`
C) Encrypting secrets at rest in etcd
D) Signing container images

---

### Q23
What is the fundamental difference between a Role and a ClusterRole in Kubernetes RBAC?

A) A Role uses Rego; a ClusterRole uses YAML
B) A Role is scoped to a namespace; a ClusterRole is scoped to the entire cluster or cluster-scoped resources
C) A Role applies to pods; a ClusterRole applies to services
D) A Role is for read operations; a ClusterRole is for write operations

---

### Q24
Which Pod Security Standard level blocks containers from running with `hostPID: true`?

A) Only Restricted
B) Both Baseline and Restricted
C) Only Privileged
D) None — `hostPID` is always allowed

---

### Q25
A namespace has no NetworkPolicies applied. A pod in that namespace attempts to connect to a pod in a different namespace. What happens?

A) The connection is denied because cross-namespace traffic is blocked by default
B) The connection is allowed because the default behavior with no NetworkPolicies is allow-all
C) The connection is allowed only if both namespaces have the same labels
D) The connection is denied unless a ClusterNetworkPolicy exists

---

### Q26
Which RBAC verb is needed to modify an existing Deployment?

A) `create`
B) `get`
C) `update`
D) `list`

---

### Q27
A Kubernetes Secret is created with `kubectl create secret generic db-creds --from-literal=password=hunter2`. Without encryption at rest configured, how is this stored in etcd?

A) Encrypted with AES-256-CBC
B) Hashed with SHA-256
C) Base64-encoded (trivially decodable)
D) Stored as plaintext with no encoding

---

### Q28
Which setting prevents a container from gaining more privileges than its parent process?

A) `runAsNonRoot: true`
B) `readOnlyRootFilesystem: true`
C) `allowPrivilegeEscalation: false`
D) `privileged: false`

---

### Q29
In Kubernetes 1.24+, what changed about service account tokens?

A) Service accounts were deprecated
B) Long-lived Secret-based tokens were replaced with bound, time-limited, projected tokens
C) Service accounts no longer support RBAC
D) All service accounts were given cluster-admin permissions

---

### Q30
A NetworkPolicy with `policyTypes: [Ingress]` and no `ingress` rules is applied to a namespace. What traffic is affected?

A) All ingress is allowed; egress is unaffected
B) All ingress is denied; egress is unaffected
C) All ingress and egress are denied
D) The NetworkPolicy has no effect

---

### Q31
Which command checks whether user `alice` can delete pods in namespace `production`?

A) `kubectl auth can-i delete pods -n production --as alice`
B) `kubectl get rbac alice -n production`
C) `kubectl describe role alice -n production`
D) `kubectl auth verify alice delete pods -n production`

---

### Q32
A pod has `automountServiceAccountToken: false` configured. What is the effect?

A) The pod cannot be created
B) No service account token is mounted into the pod, preventing API server authentication from within the pod
C) The pod uses the cluster-admin service account
D) RBAC is disabled for the pod

---

### Q33
In PSA namespace labels, what does the `audit` mode do?

A) Rejects pods that violate the security level
B) Allows the pod but records a violation in the API server audit log
C) Sends a warning to the user but does not log anything
D) Automatically remediates the pod to comply with the security level

---

### Q34
A ClusterRoleBinding binds ClusterRole `view` to the group `developers`. What permissions do members of the `developers` group have?

A) View (get, list, watch) resources only in the default namespace
B) View (get, list, watch) resources in ALL namespaces
C) Full admin access to all resources
D) View resources only in namespaces labeled `env=dev`

---

### Q35
Which SecurityContext field controls the Linux capabilities assigned to a container?

A) `runAsUser`
B) `capabilities`
C) `seccompProfile`
D) `fsGroup`

---

### Q36
In the STRIDE model, an attacker deleting Kubernetes audit logs after performing malicious actions is an example of:

A) Spoofing
B) Tampering
C) Repudiation
D) Denial of Service

---

### Q37
According to the MITRE ATT&CK framework for containers, deploying a pod with a cryptocurrency miner image is primarily categorized as:

A) Initial Access
B) Execution
C) Impact (Resource Hijacking)
D) Discovery

---

### Q38
An attacker exploits a vulnerability in a web application pod to gain shell access. From the shell, they access `http://169.254.169.254` to retrieve AWS credentials. Which MITRE ATT&CK tactic is retrieving the credentials?

A) Persistence
B) Defense Evasion
C) Credential Access
D) Lateral Movement

---

### Q39
A Kubernetes cluster runs pods without resource limits. An attacker deploys a pod that consumes all available CPU and memory on a node. This attack maps to which STRIDE category?

A) Spoofing
B) Information Disclosure
C) Denial of Service
D) Elevation of Privilege

---

### Q40
Which of the following is the MOST dangerous RBAC misconfiguration from a privilege escalation perspective?

A) A service account with `get` permission on ConfigMaps
B) A service account with `create` permission on RoleBindings and `bind` verb on ClusterRoles
C) A user with `list` permission on pods in one namespace
D) A service account with `watch` permission on events

---

### Q41
An attacker writes a pod manifest to `/etc/kubernetes/manifests/` on a worker node. What happens?

A) Nothing — only control plane manifests work in this directory
B) The kubelet automatically creates the pod as a static pod, giving the attacker persistent access
C) The API server rejects the pod because it was not created via `kubectl`
D) The pod is created but immediately terminated by the scheduler

---

### Q42
Which technique allows an attacker to intercept and modify traffic between services in a Kubernetes cluster if they compromise the kube-proxy component?

A) DNS spoofing
B) iptables rule manipulation to redirect service traffic
C) Certificate signing request injection
D) Container image replacement

---

### Q43
A pod is running with `hostNetwork: true`. What is the security implication?

A) The pod can only communicate with pods on the same node
B) The pod shares the node's network namespace, potentially accessing node-level services and listening on node ports
C) The pod's network traffic is encrypted by default
D) The pod cannot access the Kubernetes API server

---

### Q44
An attacker discovers the Kubernetes Dashboard is exposed via a NodePort service with no authentication. What is the MOST likely first action?

A) Deploy a DaemonSet with a cryptominer
B) Enumerate cluster resources (pods, services, secrets, namespaces) to map the environment
C) Modify the kube-apiserver manifest
D) Delete all pods in the cluster

---

### Q45
Static pods created by writing manifests to `/etc/kubernetes/manifests/` differ from regular pods in that:

A) They can be deleted via `kubectl delete`
B) They are managed directly by the kubelet and survive kubelet restarts
C) They are managed by the scheduler
D) They cannot mount volumes

---

### Q46
What policy language does OPA/Gatekeeper use for defining Kubernetes admission policies?

A) YAML
B) JSON
C) Rego
D) HCL

---

### Q47
Kyverno's `verifyImages` policy type is used for:

A) Scanning container images for CVEs
B) Verifying that container images are signed with a trusted key before admission
C) Monitoring running containers for runtime threats
D) Ensuring images are pulled from an approved registry

---

### Q48
Falco monitors which system-level interface to detect runtime threats?

A) Kubernetes API server audit logs
B) Container image layers
C) Linux system calls (syscalls) via kernel module or eBPF
D) Network packets between pods

---

### Q49
An Istio service mesh is deployed in a cluster. What happens to traffic between two services that both have Envoy sidecars?

A) Traffic is encrypted with mTLS — both services mutually authenticate and encrypt their communication
B) Traffic is routed through the Kubernetes API server
C) Traffic is blocked unless a NetworkPolicy explicitly allows it
D) Traffic is sent in plaintext by default

---

### Q50
Which tool would you use to check if a Kubernetes cluster meets CIS Benchmark recommendations?

A) Trivy
B) Falco
C) kube-bench
D) Cosign

---

### Q51
What distinguishes a mutating admission webhook from a validating admission webhook?

A) Mutating webhooks run after validating webhooks
B) Mutating webhooks can modify the request object; validating webhooks can only accept or reject
C) Validating webhooks can modify the request; mutating webhooks cannot
D) They are the same thing with different names

---

### Q52
Which Kubernetes mechanism allows running workloads with different container runtimes (e.g., standard runc vs sandboxed gVisor)?

A) PodSecurityPolicy
B) RuntimeClass
C) PriorityClass
D) StorageClass

---

### Q53
An organization uses Cilium as their CNI. What is ONE security benefit Cilium provides over traditional CNI plugins?

A) Cilium provides built-in vulnerability scanning
B) Cilium can provide pod-to-pod encryption via WireGuard and can replace kube-proxy
C) Cilium automatically signs container images
D) Cilium enforces CIS Benchmarks

---

### Q54
kubescape is used for:

A) Runtime threat detection
B) Image signing and verification
C) Security posture scanning against NSA, MITRE, and CIS frameworks
D) Service mesh mTLS configuration

---

### Q55
Which tool provides static analysis and risk scoring for Kubernetes resource definitions (YAML)?

A) Falco
B) Kubesec
C) Cosign
D) Linkerd

---

### Q56
What is the difference between CIS Benchmark Level 1 and Level 2?

A) Level 1 is for managed Kubernetes; Level 2 is for self-managed
B) Level 1 is basic security with minimal performance impact; Level 2 provides defense-in-depth that may affect performance
C) Level 1 is automated; Level 2 is manual
D) Level 1 covers networking; Level 2 covers storage

---

### Q57
The five functions of the NIST Cybersecurity Framework are:

A) Plan, Build, Run, Monitor, Improve
B) Identify, Protect, Detect, Respond, Recover
C) Prevent, Detect, Analyze, Respond, Report
D) Assess, Remediate, Monitor, Audit, Certify

---

### Q58
Which Kubernetes audit logging level records request metadata AND the request body?

A) None
B) Metadata
C) Request
D) RequestResponse

---

### Q59
PCI DSS requires encryption of cardholder data. In a Kubernetes environment, which TWO mechanisms together address both encryption at rest and in transit?

A) RBAC + Network Policies
B) etcd encryption at rest + service mesh with mTLS
C) Pod Security Standards + seccomp profiles
D) Audit logging + Falco monitoring

---

### Q60
SOC 2 Type II differs from SOC 2 Type I in that:

A) Type II covers more Trust Service Criteria
B) Type II evaluates the operating effectiveness of controls over a period of time, not just their design at a point in time
C) Type II is only for cloud providers
D) Type II does not require audit logging

---

## Answer Key

### Q1
**Correct: C) Defense-in-Depth**

The 4Cs (Cloud, Cluster, Container, Code) represent multiple concentric security layers, which is the definition of Defense-in-Depth. Each layer provides independent security controls so that a breach at one layer does not automatically compromise the others. Microsegmentation (A) is a network-level technique. Zero Trust (B) is about verifying every request. Shift Left (D) is about moving security earlier in the development lifecycle.

---

### Q2
**Correct: B) Trivy**

Trivy can generate SBOMs in both SPDX and CycloneDX formats using commands like `trivy image --format spdx-json <image>`. Falco (A) is a runtime detection tool. kube-bench (C) checks CIS Benchmarks. OPA/Gatekeeper (D) enforces admission policies.

---

### Q3
**Correct: B) After the container image is built, before pushing to the registry**

Image signing with Cosign typically occurs in the CI/CD pipeline after the image is built and tested, but before (or alongside) pushing to the registry. The signature is attached to the image digest. It does not happen during development (A), scheduling (C), or runtime (D).

---

### Q4
**Correct: B) They reduce the attack surface by removing shells, package managers, and unnecessary OS components**

Distroless images contain only the application and its runtime dependencies — no shell, no package manager, no OS utilities. This dramatically reduces the attack surface and the number of potential CVEs. They are not necessarily faster to build (A). They do not include scanning (C) or enforce PSS (D).

---

### Q5
**Correct: B) SPDX**

SPDX (Software Package Data Exchange) is an ISO/IEC 5962:2021 standard maintained by the Linux Foundation. CycloneDX (A) is an OWASP standard. SARIF (C) is for static analysis results. STIX (D) is for cyber threat intelligence.

---

### Q6
**Correct: B) The signature becomes invalid because the image digest has changed**

Cosign signatures are bound to the image digest (SHA-256 hash), not the tag. If an attacker replaces the image, the digest changes, and the existing signature no longer matches — verification fails. Signatures do not auto-update (A). Tags are mutable but digests are not (C). Cosign does not actively monitor registries (D).

---

### Q7
**Correct: B) Non-forgeable provenance**

SLSA Level 3 requires non-forgeable provenance — build metadata that cannot be created or modified outside the build platform. This ensures that build records accurately represent what was built and how. Source code review (A) is SLSA Level 4. Hermetic builds (C) are part of SLSA Level 4. Dependency management (D) is not a specific SLSA level component.

---

### Q8
**Correct: C) SBOM analysis — searching the SBOM for the affected library across all images**

With SBOMs for all images, you can instantly search for the affected library across your entire portfolio without rescanning every image. This enables rapid response to newly discovered CVEs. Image signing (A) proves provenance, not vulnerability status. Falco (B) detects runtime behavior, not library composition. Network Policies (D) control traffic, not vulnerabilities.

---

### Q9
**Correct: C) kube-apiserver**

The API server is the single component that reads from and writes to etcd. All other components (kubelet, scheduler, controller manager) interact with cluster state exclusively through the API server. This design creates a single point of access control for all cluster data.

---

### Q10
**Correct: B) It prevents unauthenticated requests from being accepted by the API server**

Setting `--anonymous-auth=false` ensures that every request to the API server must include valid authentication credentials. Without this flag, the API server assigns unauthenticated requests to the `system:anonymous` user, which may have some default permissions. It does not disable all auth (A), block service accounts (C), or disable RBAC (D).

---

### Q11
**Correct: D) kms**

The KMS (Key Management Service) provider delegates key management to an external service (AWS KMS, Azure Key Vault, Google Cloud KMS, HashiCorp Vault). The encryption key never leaves the KMS — only encrypted/decrypted data is exchanged. `aescbc` (A) and `aesgcm` (B) store the encryption key locally in the EncryptionConfiguration file. `identity` (C) means no encryption.

---

### Q12
**Correct: B) Modifying labels on nodes other than their own**

NodeRestriction limits kubelets so they can only modify their own node's labels (with restrictions on certain label prefixes) and only access resources (Secrets, ConfigMaps) bound to pods on their node. It does not prevent pod scheduling (A), reading pod-bound ConfigMaps (C), or image pulling (D).

---

### Q13
**Correct: B) Port 10255; it exposes pod and node information without authentication**

Port 10255 is the kubelet's read-only HTTP port. It serves endpoints like `/pods`, `/spec`, and `/stats` without any authentication or authorization. Anyone with network access can query this information. It should be disabled with `--read-only-port=0`. Port 10250 (A) is the authenticated HTTPS port. Port 6443 (C) is the API server. Port 2379 (D) is etcd.

---

### Q14
**Correct: C) Service account tokens (JWTs)**

Kubernetes natively uses projected service account tokens (JWTs) for pod-to-API-server authentication. These tokens are mounted into pods at `/var/run/secrets/kubernetes.io/serviceaccount/token`. X.509 certificates (A) are used for component-to-API-server communication (kubelet, scheduler). OIDC (B) is for external identity providers. LDAP (D) is not natively supported.

---

### Q15
**Correct: C) Authentication → Authorization → Mutating Admission → Validating Admission → etcd**

The complete request flow is: first verify identity (authentication), then check permissions (authorization), then allow mutating webhooks to modify the request, then allow validating webhooks to accept/reject the final form, and finally persist to etcd. All other orderings are incorrect.

---

### Q16
**Correct: B) ABAC policies are stored in a file and require restarting the API server to update**

ABAC policies are defined in a JSON file specified by `--authorization-policy-file`. Any policy change requires restarting the API server to take effect. RBAC policies, in contrast, are Kubernetes API objects that can be updated dynamically. ABAC can support namespaces (A), can be combined with other modes (C), and can deny requests (D).

---

### Q17
**Correct: C) Kata Containers**

Kata Containers runs each pod in a lightweight VM with its own kernel, providing stronger isolation than shared-kernel containers. containerd (A) and CRI-O (B) are CRI-compliant runtimes that use shared kernel isolation. runc (D) is the default OCI runtime that also uses shared kernel namespaces.

---

### Q18
**Correct: B) `--cert-file`, `--key-file`, and `--trusted-ca-file`**

These flags configure TLS for etcd client connections: `--cert-file` specifies the server certificate, `--key-file` specifies the private key, and `--trusted-ca-file` specifies the CA certificate for verifying client certificates. The other options configure cluster membership (A), storage (C), and network addressing (D), not encryption.

---

### Q19
**Correct: B) Intercepting system calls in user space, preventing direct kernel access**

gVisor implements a user-space kernel that intercepts and handles container system calls, preventing containers from directly interacting with the host kernel. This reduces the kernel attack surface. It does not use VMs (A), encrypt filesystems (C), or replace the network stack (D).

---

### Q20
**Correct: C) `--authorization-mode`**

The `--authorization-mode` flag on the kube-apiserver specifies which authorization modules are active and their evaluation order (e.g., `--authorization-mode=Node,RBAC`). `--enable-admission-plugins` (A) controls admission controllers. The webhook config (B) is for token authentication. The service account key (D) is for token verification.

---

### Q21
**Correct: C) An external Identity Provider (e.g., Okta, Azure AD, Google)**

In OIDC authentication, the Identity Provider (IdP) authenticates users and issues ID tokens. The API server validates these tokens using the IdP's public keys. The API server (A) does not issue tokens — it validates them. The kubelet (B) and etcd (D) are not involved in OIDC authentication.

---

### Q22
**Correct: B) Allowing new nodes to join the cluster during `kubeadm join`**

Bootstrap tokens are short-lived tokens used by kubeadm to authenticate new nodes during the cluster join process. They have a limited lifespan and restricted permissions. They are not for dashboard access (A), etcd encryption (C), or image signing (D).

---

### Q23
**Correct: B) A Role is scoped to a namespace; a ClusterRole is scoped to the entire cluster or cluster-scoped resources**

This is the fundamental scope difference. Roles can only grant access within a single namespace. ClusterRoles can grant access across all namespaces or to cluster-scoped resources (nodes, namespaces, PVs). They do not use different languages (A), apply to different resource types (C), or separate read/write operations (D).

---

### Q24
**Correct: B) Both Baseline and Restricted**

Both the Baseline and Restricted Pod Security Standard levels block `hostPID: true`. The Baseline level was specifically designed to prevent known privilege escalations, and `hostPID` (which exposes all host processes) is one of them. The Privileged level (C) allows everything. "None" (D) is wrong because two levels block it.

---

### Q25
**Correct: B) The connection is allowed because the default behavior with no NetworkPolicies is allow-all**

Without any NetworkPolicies, Kubernetes applies no network restrictions. All pods can communicate with all other pods across all namespaces. There is no default cross-namespace blocking (A), no label requirement (C), and no ClusterNetworkPolicy prerequisite (D).

---

### Q26
**Correct: C) `update`**

The `update` verb is required to modify an existing resource. `create` (A) is for creating new resources. `get` (B) is for reading. `list` (D) is for listing multiple resources. To modify an existing Deployment, the user needs `update` permission on the `deployments` resource.

---

### Q27
**Correct: C) Base64-encoded (trivially decodable)**

Without explicit encryption at rest configuration, Kubernetes Secrets are stored in etcd as base64-encoded data. Base64 is a reversible encoding, not encryption — `echo "aHVudGVyMg==" | base64 --decode` reveals the original value. AES-256-CBC (A) requires explicit EncryptionConfiguration. SHA-256 hashing (B) is not used. The data is base64-encoded, not raw plaintext (D).

---

### Q28
**Correct: C) `allowPrivilegeEscalation: false`**

`allowPrivilegeEscalation: false` sets the `no_new_privs` flag on the container process, preventing it from gaining additional privileges through setuid/setgid binaries or other mechanisms. `runAsNonRoot` (A) prevents running as root but does not prevent escalation from a non-root user. `readOnlyRootFilesystem` (B) prevents filesystem writes. `privileged: false` (D) prevents full host access but does not block all escalation paths.

---

### Q29
**Correct: B) Long-lived Secret-based tokens were replaced with bound, time-limited, projected tokens**

Starting in Kubernetes 1.24, the automatic creation of long-lived Secret-based service account tokens was removed. Instead, the TokenRequest API creates bound, time-limited tokens that are projected into pods. This reduces the window of exposure if a token is compromised. Service accounts were NOT deprecated (A), still support RBAC (C), and were NOT given admin permissions (D).

---

### Q30
**Correct: B) All ingress is denied; egress is unaffected**

A NetworkPolicy with `policyTypes: [Ingress]` and no `ingress` rules selects all matching pods and applies an implicit deny to ingress traffic. Since no ingress rules are specified, no ingress is allowed. Egress is unaffected because `Egress` is not listed in `policyTypes`. It does not allow all ingress (A), deny egress (C), or have no effect (D).

---

### Q31
**Correct: A) `kubectl auth can-i delete pods -n production --as alice`**

`kubectl auth can-i` is the standard way to check permissions. The `--as` flag impersonates the specified user. This command returns "yes" or "no" based on the RBAC configuration. The other commands (B, C, D) are either incorrect syntax or non-existent.

---

### Q32
**Correct: B) No service account token is mounted into the pod, preventing API server authentication from within the pod**

`automountServiceAccountToken: false` stops the kubelet from projecting the service account token into the pod. Without this token, the pod cannot authenticate to the API server. The pod is still created (A). It does not use cluster-admin (C). RBAC is not disabled (D) — there is simply no token to authenticate with.

---

### Q33
**Correct: B) Allows the pod but records a violation in the API server audit log**

The `audit` mode in PSA allows the pod to be created but records a violation event in the Kubernetes audit log. This is useful for monitoring violations without blocking workloads. `enforce` rejects pods (A). `warn` returns a warning to the user but does NOT log to the audit log (C). No mode auto-remediates (D).

---

### Q34
**Correct: B) View (get, list, watch) resources in ALL namespaces**

A ClusterRoleBinding with the built-in `view` ClusterRole grants get/list/watch permissions across all namespaces. The `view` ClusterRole includes read access to most resources (pods, services, deployments, etc.) but excludes Secrets and RBAC objects. It is not limited to default namespace (A), does not grant admin access (C), and is not filtered by labels (D).

---

### Q35
**Correct: B) `capabilities`**

The `capabilities` field under a container's SecurityContext allows you to `add` or `drop` Linux capabilities (e.g., `NET_BIND_SERVICE`, `SYS_ADMIN`). `runAsUser` (A) sets the UID. `seccompProfile` (C) configures syscall filtering. `fsGroup` (D) sets volume ownership GID.

---

### Q36
**Correct: C) Repudiation**

Repudiation is the ability to deny that an action occurred. By deleting audit logs, the attacker removes evidence of their actions, making it impossible to prove who did what. Spoofing (A) is identity impersonation. Tampering (B) involves modifying data (the logs were deleted, not altered). DoS (D) is about availability.

---

### Q37
**Correct: C) Impact (Resource Hijacking)**

Deploying a cryptominer is Impact — specifically Resource Hijacking, where the attacker uses cluster compute resources for their own financial gain. Initial Access (A) is how they got in. Execution (B) is about running code, but the cryptominer's purpose is impact. Discovery (D) is about mapping the environment.

---

### Q38
**Correct: C) Credential Access**

Accessing the cloud metadata endpoint to retrieve IAM credentials is Credential Access — obtaining authentication material to access cloud services. The initial exploit was Initial Access. Persistence (A) is about maintaining access. Defense Evasion (B) is about avoiding detection. Lateral Movement (D) would be using those credentials to access other services, but retrieving them is Credential Access.

---

### Q39
**Correct: C) Denial of Service**

A resource exhaustion attack that consumes all node CPU and memory, starving legitimate workloads, is Denial of Service. It makes the node's resources unavailable to other pods. Spoofing (A) is identity impersonation. Information Disclosure (B) is data exposure. Elevation of Privilege (D) is gaining higher access.

---

### Q40
**Correct: B) A service account with `create` permission on RoleBindings and `bind` verb on ClusterRoles**

This combination allows a service account to create new RoleBindings that reference any ClusterRole, effectively granting itself (or others) any permission — including `cluster-admin`. This is the most dangerous privilege escalation vector. Reading ConfigMaps (A), listing pods (C), and watching events (D) are read-only operations with minimal escalation potential.

---

### Q41
**Correct: B) The kubelet automatically creates the pod as a static pod, giving the attacker persistent access**

Any manifest placed in the kubelet's static pod directory (`/etc/kubernetes/manifests/` by default) is automatically created and managed by the kubelet — regardless of whether it is a control plane component. This works on any node and provides persistence because the kubelet recreates the pod if it is deleted. Static pods are NOT limited to control plane (A). The API server does not process them (C). The scheduler does not manage them (D).

---

### Q42
**Correct: B) iptables rule manipulation to redirect service traffic**

kube-proxy manages iptables (or IPVS) rules that implement Kubernetes Service routing. If compromised, an attacker can modify these rules to redirect traffic to malicious endpoints or intercept service-to-service communication. DNS spoofing (A) is a separate attack vector. CSR injection (C) and image replacement (D) are not kube-proxy-specific.

---

### Q43
**Correct: B) The pod shares the node's network namespace, potentially accessing node-level services and listening on node ports**

`hostNetwork: true` places the pod in the node's network namespace. The pod can access all network interfaces, listen on any port, and reach node-local services (metadata endpoints, kubelet API). It is NOT limited to same-node communication (A). Traffic is NOT encrypted (C). The pod CAN access the API server (D).

---

### Q44
**Correct: B) Enumerate cluster resources (pods, services, secrets, namespaces) to map the environment**

In the MITRE ATT&CK framework, Discovery is typically the first post-access tactic. An attacker will enumerate the environment to understand what resources exist, what services are running, and where to find valuable targets. Deploying a DaemonSet (A) comes after understanding the environment. Modifying the API server (C) requires node access. Deleting all pods (D) would alert operators immediately.

---

### Q45
**Correct: B) They are managed directly by the kubelet and survive kubelet restarts**

Static pods are created and managed by the kubelet directly, without going through the API server's scheduler or controller manager. They survive kubelet restarts because the kubelet re-reads the static pod directory on startup. They CANNOT be deleted via kubectl (A) — a mirror pod appears in the API but deleting it has no effect. They are NOT managed by the scheduler (C). They CAN mount volumes (D).

---

### Q46
**Correct: C) Rego**

OPA (Open Policy Agent) uses Rego as its policy language. Gatekeeper, the Kubernetes-native integration for OPA, uses ConstraintTemplates written in Rego to define policy logic. YAML (A) is used by Kyverno, not Gatekeeper. JSON (B) and HCL (D) are not used for Gatekeeper policies.

---

### Q47
**Correct: B) Verifying that container images are signed with a trusted key before admission**

Kyverno's `verifyImages` policy type checks that container images have valid cryptographic signatures (e.g., Cosign signatures) before allowing them to be deployed. It does NOT scan for CVEs (A) — that is Trivy's job. It does NOT monitor runtime behavior (C) — that is Falco. While it can enforce registry restrictions, `verifyImages` specifically verifies signatures (D is too narrow).

---

### Q48
**Correct: C) Linux system calls (syscalls) via kernel module or eBPF**

Falco monitors system calls at the kernel level, either through a kernel module or an eBPF probe. This gives it visibility into file access, process execution, network connections, and other low-level operations. It does not primarily monitor API server logs (A), image layers (B), or network packets (D).

---

### Q49
**Correct: A) Traffic is encrypted with mTLS — both services mutually authenticate and encrypt their communication**

When both services have Envoy sidecars (injected by Istio), traffic between them is automatically encrypted with mutual TLS. Both services present certificates and verify each other's identity. Traffic does not go through the API server (B). It is not blocked by default (C). mTLS is enabled by default in most Istio configurations (D).

---

### Q50
**Correct: C) kube-bench**

kube-bench is specifically designed to run the CIS Kubernetes Benchmark checks against a cluster. It evaluates API server, etcd, scheduler, controller manager, kubelet, and kube-proxy configurations against CIS recommendations. Trivy (A) scans for vulnerabilities. Falco (B) detects runtime threats. Cosign (D) signs images.

---

### Q51
**Correct: B) Mutating webhooks can modify the request object; validating webhooks can only accept or reject**

Mutating admission webhooks can change the request (add labels, inject sidecars, set defaults). Validating webhooks can only accept or reject the request — they cannot modify it. Mutating webhooks run BEFORE validating webhooks (A is reversed). C reverses the capabilities. They are NOT the same (D).

---

### Q52
**Correct: B) RuntimeClass**

RuntimeClass is a Kubernetes API resource that maps workloads to specific container runtimes. You create a RuntimeClass pointing to a runtime handler (e.g., `gvisor`, `kata`), then reference it in a pod spec with `runtimeClassName`. PSP (A) is deprecated. PriorityClass (C) is for scheduling priority. StorageClass (D) is for storage provisioning.

---

### Q53
**Correct: B) Cilium can provide pod-to-pod encryption via WireGuard and can replace kube-proxy**

Cilium uses eBPF for networking and can encrypt pod-to-pod traffic using WireGuard. It can also replace kube-proxy entirely (kube-proxy replacement mode), reducing the attack surface. Cilium does not scan images (A), sign images (C), or enforce CIS Benchmarks (D).

---

### Q54
**Correct: C) Security posture scanning against NSA, MITRE, and CIS frameworks**

kubescape scans Kubernetes clusters and YAML files against security frameworks including NSA Kubernetes Hardening Guide, MITRE ATT&CK for Containers, and CIS Benchmarks. It is NOT a runtime detection tool (A), image signer (B), or service mesh configurator (D).

---

### Q55
**Correct: B) Kubesec**

Kubesec performs static analysis on Kubernetes resource definitions and assigns a security risk score. It checks for issues like running as root, privilege escalation, and missing security settings. Falco (A) is runtime detection. Cosign (C) is for image signing. Linkerd (D) is a service mesh.

---

### Q56
**Correct: B) Level 1 is basic security with minimal performance impact; Level 2 provides defense-in-depth that may affect performance**

CIS Benchmark Level 1 recommendations are practical and can be applied broadly with minimal impact. Level 2 adds defense-in-depth settings that may restrict functionality or affect performance, recommended for high-security environments. The distinction is NOT about managed vs self-managed (A), automated vs manual (C), or networking vs storage (D).

---

### Q57
**Correct: B) Identify, Protect, Detect, Respond, Recover**

The five core functions of the NIST Cybersecurity Framework are Identify, Protect, Detect, Respond, and Recover. These provide a structured approach to managing cybersecurity risk. The other options (A, C, D) are not the NIST CSF functions.

---

### Q58
**Correct: C) Request**

The Request audit level records request metadata (user, timestamp, resource, verb) AND the request body. None (A) logs nothing. Metadata (B) logs only metadata without the body. RequestResponse (D) logs metadata, request body, AND response body. The question asks for metadata AND request body, which is the Request level.

---

### Q59
**Correct: B) etcd encryption at rest + service mesh with mTLS**

etcd encryption at rest protects cardholder data stored in Kubernetes (at rest). A service mesh with mTLS encrypts all service-to-service communication (in transit). Together, they cover both PCI DSS encryption requirements. RBAC + Network Policies (A) address access control, not encryption. PSS + seccomp (C) restrict pod behavior, not data encryption. Audit logging + Falco (D) provide monitoring, not encryption.

---

### Q60
**Correct: B) Type II evaluates the operating effectiveness of controls over a period of time, not just their design at a point in time**

SOC 2 Type I evaluates whether controls are properly designed at a specific point in time. SOC 2 Type II evaluates whether those controls actually operated effectively over a period (typically 6-12 months). Type II is more rigorous and more valuable because it proves sustained compliance. It does NOT cover more criteria (A). It is NOT limited to cloud providers (C). It DOES require audit logging (D).

---

## Scoring

Count your correct answers and calculate your percentage:

| Score | Percentage | Assessment |
|-------|-----------|------------|
| 54-60 | 90-100% | Outstanding — exam ready |
| 45-53 | 75-88% | Passing — ready, review weak areas |
| 36-44 | 60-73% | Close — study weak domains for 1 week |
| 27-35 | 45-58% | Needs work — complete a course first |
| Below 27 | < 45% | Not ready — structured study required |

### Your Score: ___ / 60 = ___%
