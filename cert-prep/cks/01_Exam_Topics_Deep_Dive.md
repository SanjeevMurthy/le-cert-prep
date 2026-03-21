# CKS Exam Topics Deep Dive

A comprehensive breakdown of each CKS exam domain with concepts, tools, hands-on focus areas, tricky areas, and sample scenarios.

---

## Domain 1: Cluster Setup (15%)

### What It Covers

Securing the Kubernetes cluster at the infrastructure level — network policies, Ingress TLS, node metadata protection, and binary integrity verification.

### Key Concepts

#### Network Policies
- Default deny-all ingress/egress as a starting point
- Allow specific pod-to-pod and namespace-to-namespace traffic
- NetworkPolicy only affects pods selected by `podSelector`
- Empty `podSelector: {}` selects ALL pods in the namespace

```yaml
# Default deny all ingress in a namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-ingress
  namespace: production
spec:
  podSelector: {}
  policyTypes:
  - Ingress
```

#### Ingress TLS Configuration
- Configure TLS termination at the Ingress controller
- Create TLS secrets from certificate + key
- Reference the secret in Ingress resources
- Disable HTTP (force HTTPS redirect)

```bash
# Create TLS secret
kubectl create secret tls my-tls-secret \
  --cert=tls.crt --key=tls.key -n production
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: secure-ingress
spec:
  tls:
  - hosts:
    - app.example.com
    secretName: my-tls-secret
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app-svc
            port:
              number: 443
```

#### Protecting Node Metadata
- Cloud provider metadata endpoints (e.g., AWS `169.254.169.254`) must be restricted
- Use NetworkPolicies to block egress to metadata endpoints
- Ensure pods cannot access node-level credentials

#### Verifying Platform Binaries
- Download Kubernetes binaries and verify SHA-256 checksums
- Compare checksums against official release hashes
- Detect tampered binaries before deployment

```bash
# Verify kubectl binary
sha256sum /usr/local/bin/kubectl
# Compare with official hash from kubernetes.io release page
```

### Tricky Areas
- NetworkPolicy `namespaceSelector` vs `podSelector` — understand how they combine in `ingress.from` rules
- An ingress rule with both `namespaceSelector` and `podSelector` in the same `-from` entry means AND logic; separate entries mean OR logic
- Ingress TLS: forgetting the `tls` section means traffic is unencrypted even if the backend uses HTTPS

### Sample Scenarios

**Scenario 1:** Create a NetworkPolicy in namespace `payments` that allows ingress only from pods with label `app=frontend` in namespace `web-tier`. Deny all other ingress.

**Scenario 2:** Configure an existing Ingress resource to use TLS with a certificate stored in Secret `app-tls` in namespace `production`. Ensure only HTTPS traffic is served.

---

## Domain 2: Cluster Hardening (15%)

### What It Covers

Hardening the Kubernetes control plane and API server — RBAC, service accounts, CIS benchmarks, and admission controller configuration.

### Key Concepts

#### RBAC Best Practices

```mermaid
flowchart TD
    subgraph RBAC ["RBAC Model"]
        User["User / ServiceAccount"] -->|"bound via"| RB["RoleBinding\n(namespace-scoped)"]
        User -->|"bound via"| CRB["ClusterRoleBinding\n(cluster-scoped)"]
        RB -->|"references"| Role["Role\n(namespace-scoped)"]
        CRB -->|"references"| CR["ClusterRole\n(cluster-scoped)"]
        Role -->|"grants"| Perms["Permissions\n(verbs on resources)"]
        CR -->|"grants"| Perms
    end

    style User fill:#3498db,color:#fff
    style Role fill:#f39c12,color:#fff
    style CR fill:#e74c3c,color:#fff
    style Perms fill:#2ecc71,color:#fff
```

- **Least privilege:** Grant only the minimum verbs and resources needed
- **Avoid wildcards:** Never use `*` for verbs or resources in production
- **Namespace isolation:** Use Roles (not ClusterRoles) when possible
- **Audit RBAC:** Regularly check who has `cluster-admin` and `*` permissions

```bash
# Check what a service account can do
kubectl auth can-i --list --as=system:serviceaccount:default:my-sa

# Check specific permission
kubectl auth can-i create pods --as=system:serviceaccount:ns1:sa1 -n ns1
```

#### Secure Service Account Usage
- Don't use the `default` service account for workloads
- Set `automountServiceAccountToken: false` when tokens aren't needed
- Use projected service account tokens (bound, time-limited)
- Restrict service account token audiences

```yaml
spec:
  serviceAccountName: my-restricted-sa
  automountServiceAccountToken: false
```

#### CIS Kubernetes Benchmarks
- Run `kube-bench` to identify misconfigurations
- Common fixes are in the API server static pod manifest: `/etc/kubernetes/manifests/kube-apiserver.yaml`
- Key flags to know:

| Flag | Secure Setting |
|------|---------------|
| `--anonymous-auth` | `false` |
| `--authorization-mode` | `Node,RBAC` (never `AlwaysAllow`) |
| `--profiling` | `false` |
| `--insecure-port` | `0` (or removed) |
| `--audit-log-path` | Set to a valid path |
| `--audit-log-maxage` | `30` (or as required) |
| `--enable-admission-plugins` | Include `NodeRestriction` |
| `--kubelet-certificate-authority` | Set to CA cert path |

```bash
# Run kube-bench
kube-bench run --targets=master

# Fix: Edit API server manifest
vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Change the flag, save, kubelet auto-restarts the static pod

# Verify the fix took effect
ps -ef | grep kube-apiserver | grep <flag-name>
```

#### Admission Controllers
- **ImagePolicyWebhook** — validate images against external policy
- **NodeRestriction** — limits what kubelets can modify
- **PodSecurity** — enforces Pod Security Standards
- Enable via `--enable-admission-plugins` on the API server

### Tricky Areas
- **CIS benchmark pattern:** The fix is almost always editing `/etc/kubernetes/manifests/kube-apiserver.yaml`. Don't restart services manually — the kubelet handles it
- After saving the manifest, verify with `ps -ef | grep kube-apiserver` to confirm flags are active
- **ImagePolicyWebhook:** Forgetting to mount the webhook config as a hostPath volume in the API server manifest is the #1 mistake
- Service account token projection: the `expirationSeconds`, `audience`, and `path` fields all matter

### Sample Scenarios

**Scenario 1:** Run `kube-bench` on the control plane node. Fix the CIS finding that anonymous authentication is enabled on the API server. Verify the fix.

**Scenario 2:** Create a ServiceAccount `app-sa` in namespace `secure`. Create a Role that allows only `get` and `list` on Pods. Bind the Role to the ServiceAccount. Verify it cannot create Pods.

**Scenario 3:** Configure the API server to use the ImagePolicyWebhook admission controller with the provided webhook configuration file at `/etc/kubernetes/admission/webhook-config.yaml`.

---

## Domain 3: System Hardening (10%)

### What It Covers

Hardening the underlying host operating system and kernel — minimizing attack surface, AppArmor, seccomp, and reducing host access.

### Key Concepts

#### Minimize Host OS Footprint
- Remove unnecessary packages and services
- Disable unused ports and protocols
- Keep only essential system services running
- Use minimal base OS images for nodes

#### AppArmor

```mermaid
flowchart LR
    Profile["AppArmor\nProfile\n(.aa file)"] -->|"loaded into\nkernel"| Kernel["Linux\nKernel"]
    Kernel -->|"enforces on"| Container["Container\nProcess"]
    Pod["Pod Spec\nannotation"] -->|"references"| Profile

    style Profile fill:#9b59b6,color:#fff
    style Kernel fill:#e74c3c,color:#fff
    style Container fill:#2ecc71,color:#fff
```

- Profiles restrict what a process can access (files, network, capabilities)
- Modes: `enforce` (block violations), `complain` (log only), `unconfined` (disabled)
- Profiles must be loaded on the node before pods can reference them
- Referenced via pod annotation: `container.apparmor.security.beta.kubernetes.io/<container-name>: localhost/<profile-name>`

```bash
# Check loaded profiles
apparmor_status

# Load a profile
apparmor_parser -q /etc/apparmor.d/my-profile

# Verify profile is loaded
aa-status | grep my-profile
```

```yaml
# Pod using AppArmor profile
apiVersion: v1
kind: Pod
metadata:
  name: secured-pod
  annotations:
    container.apparmor.security.beta.kubernetes.io/app: localhost/my-profile
spec:
  containers:
  - name: app
    image: nginx
```

#### Seccomp Profiles

- Filter syscalls available to a container
- Built-in profiles: `RuntimeDefault`, `Unconfined`, `Localhost`
- `RuntimeDefault` blocks ~44 dangerous syscalls — use this as the baseline
- Custom profiles are JSON files placed on the node

```yaml
# Pod using seccomp
spec:
  securityContext:
    seccompProfile:
      type: RuntimeDefault  # or Localhost for custom
      # localhostProfile: profiles/custom.json  # for Localhost type
  containers:
  - name: app
    image: nginx
```

#### Reducing Host Access
- Avoid `hostNetwork: true`, `hostPID: true`, `hostIPC: true`
- Minimize hostPath volume mounts
- Use read-only root filesystem where possible
- Drop all capabilities and add back only what's needed

```yaml
spec:
  containers:
  - name: app
    image: nginx
    securityContext:
      readOnlyRootFilesystem: true
      runAsNonRoot: true
      runAsUser: 1000
      capabilities:
        drop: ["ALL"]
        add: ["NET_BIND_SERVICE"]  # only if needed
```

### Tricky Areas
- AppArmor profiles must be loaded on the **node** where the pod runs — not the control plane
- The AppArmor annotation references the **container name**, not the pod name
- seccomp `RuntimeDefault` vs `Unconfined` — the default depends on the container runtime configuration
- `readOnlyRootFilesystem: true` may break applications that write to `/tmp` — add an emptyDir volume for `/tmp`

### Sample Scenarios

**Scenario 1:** Load the AppArmor profile at `/etc/apparmor.d/k8s-deny-write` on the worker node. Create a pod that uses this profile for its container.

**Scenario 2:** Create a pod with seccomp profile type `RuntimeDefault`. The container should run as non-root user 1000, with a read-only root filesystem and all capabilities dropped.

---

## Domain 4: Minimize Microservice Vulnerabilities (20%)

### What It Covers

Securing workloads at the pod and container level — Pod Security Standards, secrets management, container isolation, and pod-to-pod encryption.

### Key Concepts

#### Pod Security Admission (PSA) & Pod Security Standards (PSS)

```mermaid
flowchart TD
    subgraph PSS ["Pod Security Standards"]
        Privileged["privileged\n(unrestricted)"]
        Baseline["baseline\n(prevents known\nprivilege escalations)"]
        Restricted["restricted\n(heavily restricted,\nhardened)"]
    end

    subgraph Modes ["Enforcement Modes"]
        Enforce["enforce\n(reject pod)"]
        Audit["audit\n(log violation)"]
        Warn["warn\n(show warning)"]
    end

    NS["Namespace Labels"] --> PSS
    NS --> Modes

    style Privileged fill:#e74c3c,color:#fff
    style Baseline fill:#f39c12,color:#fff
    style Restricted fill:#2ecc71,color:#fff
    style Enforce fill:#e74c3c,color:#fff
    style Audit fill:#3498db,color:#fff
    style Warn fill:#f1c40f,color:#000
```

PSA replaced PodSecurityPolicy (PSP). It uses **namespace labels** to enforce security standards:

```bash
# Apply restricted standard in enforce mode
kubectl label namespace production \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest

# Apply baseline with audit + warn
kubectl label namespace staging \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/warn=restricted
```

**PSS Levels:**
- **privileged:** No restrictions (use for system namespaces like `kube-system`)
- **baseline:** Prevents known privilege escalations (no hostNetwork, hostPID, privileged containers)
- **restricted:** Heavily restricted (must run as non-root, drop ALL caps, read-only root fs, seccomp required)

**Modes:**
- **enforce:** Pods violating the standard are rejected
- **audit:** Violations are logged in the audit log
- **warn:** User gets a warning but pod is still created

#### Secrets Management
- Secrets are base64-encoded by default (NOT encrypted)
- Enable **encryption at rest** via EncryptionConfiguration

```yaml
# /etc/kubernetes/encryption/config.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources:
  - secrets
  providers:
  - aescbc:
      keys:
      - name: key1
        secret: <base64-encoded-32-byte-key>
  - identity: {}
```

```bash
# Reference from API server
# Add to kube-apiserver.yaml:
# --encryption-provider-config=/etc/kubernetes/encryption/config.yaml
# + hostPath volume and volumeMount for the config file

# Verify: create a secret and check etcd
kubectl create secret generic test-secret --from-literal=key=value
ETCDCTL_API=3 etcdctl get /registry/secrets/default/test-secret | hexdump -C
# Should show encrypted data, not plaintext
```

#### Cilium Pod-to-Pod Encryption

- Cilium provides transparent encryption of pod-to-pod traffic using WireGuard or IPsec
- East-west traffic encryption protects against network sniffing between pods
- Configured at the CNI level, not per-pod
- WireGuard is the recommended encryption backend (simpler, better performance than IPsec)

**Enabling WireGuard encryption via Helm:**

```bash
# Install or upgrade Cilium with WireGuard encryption enabled
helm upgrade --install cilium cilium/cilium \
  --namespace kube-system \
  --set encryption.enabled=true \
  --set encryption.type=wireguard

# Key Helm values for encryption:
#   encryption.enabled: true
#   encryption.type: wireguard          # or ipsec
#   encryption.wireguard.userspaceFallback: false  # default; use kernel WireGuard
```

**Verifying encryption is working:**

```bash
# Check overall Cilium status (should show "Encryption: Wireguard")
cilium status

# Check encryption status specifically
cilium encrypt status
# Expected output shows WireGuard interfaces and peer count

# Verify WireGuard interfaces exist on each node
wg show

# Monitor encrypted traffic between pods
cilium monitor --type trace
```

**Troubleshooting:**
- Nodes must have Linux kernel >= 5.6 for native WireGuard support (or use the userspace fallback)
- All Cilium agents must be restarted after enabling encryption
- Use `cilium connectivity test` to verify end-to-end connectivity with encryption

#### Istio Service Mesh mTLS

- Istio provides automatic mutual TLS (mTLS) between pods in the mesh
- Strict mTLS ensures all service-to-service communication is encrypted and authenticated
- Configured via `PeerAuthentication` resources

**Enabling strict mTLS mesh-wide:**

```yaml
# Enforce strict mTLS across the entire mesh
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system  # mesh-wide when applied in istio-system
spec:
  mtls:
    mode: STRICT
```

```yaml
# Enforce strict mTLS for a specific namespace
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT
```

**Verifying mTLS is working:**

```bash
# Check mTLS status between services using istioctl
istioctl x describe pod <pod-name> -n <namespace>
# Look for "mTLS" in the output — should show STRICT

# Check proxy configuration for a specific pod
istioctl proxy-config cluster <pod-name> -n <namespace>

# Verify with a test: exec into a pod and attempt a plaintext request
# (should fail under STRICT mTLS)
kubectl exec -it <client-pod> -n <namespace> -- \
  curl http://<service-name>.<namespace>.svc.cluster.local
# With STRICT mTLS, plaintext connections from non-mesh pods are rejected

# View PeerAuthentication policies in effect
kubectl get peerauthentication --all-namespaces
```

**mTLS Modes:**
- `STRICT` — only accept mTLS traffic (reject plaintext)
- `PERMISSIVE` — accept both mTLS and plaintext (default, useful during migration)
- `DISABLE` — disable mTLS for the target workloads

#### Container Isolation
- Use separate namespaces for different tenants/environments
- Apply resource quotas and limit ranges
- Use NetworkPolicies for network-level isolation
- Consider RuntimeClass for stronger isolation (gVisor, Kata Containers)

### Tricky Areas
- PSA is applied via **namespace labels** — there are no separate policy objects to create
- `enforce` mode rejects pods at admission time, but existing pods are not affected (only new/updated pods)
- Encryption at rest requires both the EncryptionConfiguration file AND the API server flag AND a hostPath volume mount
- After enabling encryption at rest, existing secrets are NOT automatically re-encrypted — run `kubectl get secrets --all-namespaces -o json | kubectl replace -f -` to re-encrypt

### Sample Scenarios

**Scenario 1:** Configure namespace `secure-apps` to enforce the `restricted` Pod Security Standard. Verify that a privileged pod is rejected.

**Scenario 2:** Enable encryption at rest for Secrets using the `aescbc` provider. Create a test secret and verify it is encrypted in etcd.

**Scenario 3:** A pod in namespace `payments` should only communicate with pods in namespace `gateway`. Create appropriate NetworkPolicies to enforce this.

---

## Domain 5: Supply Chain Security (20%)

### What It Covers

Securing the software supply chain — image scanning, vulnerability detection, SBOM generation, image signing, static analysis, and minimizing base images.

### Key Concepts

#### Image Scanning with Trivy

```mermaid
flowchart LR
    Image["Container\nImage"] --> Trivy["Trivy\nScan"]
    Trivy --> Report{{"Vulnerabilities\nFound?"}}
    Report -->|"HIGH/CRITICAL"| Block["Block\nDeployment"]
    Report -->|"None/LOW"| Allow["Allow\nDeployment"]

    style Image fill:#3498db,color:#fff
    style Trivy fill:#9b59b6,color:#fff
    style Block fill:#e74c3c,color:#fff
    style Allow fill:#2ecc71,color:#fff
```

```bash
# Scan an image for vulnerabilities
trivy image nginx:1.25

# Filter by severity
trivy image --severity HIGH,CRITICAL nginx:1.25

# Scan and output as JSON
trivy image -f json -o results.json nginx:1.25

# Scan a local image (on the node where it exists)
trivy image --input /path/to/image.tar

# Generate SBOM
trivy image --format cyclonedx -o sbom.json nginx:1.25
```

**Critical Trivy tips for the exam:**
- Run Trivy **on the node where it's installed** (don't assume it's everywhere)
- Focus on what the question asks — if they say HIGH and CRITICAL, don't fix LOW
- Know the difference between `trivy image` (remote/local image) and `trivy fs` (filesystem scan)

#### SBOM Generation
- **Software Bill of Materials** — lists all components/dependencies in an image
- Formats: CycloneDX, SPDX
- Generated using Trivy, bom, or syft
- SBOMs enable vulnerability tracking across the supply chain

```bash
# Generate SBOM with Trivy
trivy image --format spdx-json -o sbom.spdx.json nginx:1.25

# Generate SBOM with bom
bom generate -o sbom.spdx -i nginx:1.25
```

#### Image Signing with Cosign
- Sign container images to verify authenticity
- Verify signatures before deployment
- Integrate with admission controllers to enforce signed images

```bash
# Sign an image
cosign sign --key cosign.key registry.example.com/app:v1

# Verify a signed image
cosign verify --key cosign.pub registry.example.com/app:v1
```

#### Static Analysis Tools

| Tool | What It Does |
|------|-------------|
| **kube-linter** | Lints Kubernetes YAML for security and best-practice issues |
| **Kubesec** | Risk scoring for Kubernetes resource definitions — checks for privileged containers, hostNetwork, capabilities, and other security anti-patterns |
| **kubescape** | Scans clusters and YAML against security frameworks (NSA, MITRE, CIS) |
| **kube-score** | Scores Kubernetes manifests for production readiness |

```bash
# kube-linter
kube-linter lint deployment.yaml

# Kubesec — returns a risk score and list of security issues
kubesec scan pod.yaml
# Output includes:
#   score: numeric risk score (higher = more secure)
#   scoring: list of passed/failed checks
#   Checks for: privileged containers, hostNetwork, hostPID, hostIPC,
#   capabilities (SYS_ADMIN, NET_RAW, etc.), readOnlyRootFilesystem,
#   runAsNonRoot, resource limits, and more

# Scan multiple files
kubesec scan deployment.yaml service.yaml

# Use the hosted API (if available)
curl -sSX POST --data-binary @pod.yaml https://v2.kubesec.io/scan

# kubescape
kubescape scan framework nsa -f deployment.yaml

# kube-score
kube-score score deployment.yaml
```

#### Minimizing Base Images
- Use distroless or alpine-based images
- Multi-stage Docker builds to reduce final image size
- Remove package managers, shells, and debug tools from production images
- Fewer packages = smaller attack surface

```dockerfile
# Multi-stage build
FROM golang:1.21 AS builder
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 go build -o app

FROM gcr.io/distroless/static:nonroot
COPY --from=builder /app/app /app
USER nonroot
ENTRYPOINT ["/app"]
```

### Tricky Areas
- **Trivy on wrong node:** Pay attention to which node has Trivy installed. If the question says "scan on the control plane," SSH to the control plane first
- SBOM format matters: CycloneDX vs SPDX — use whichever the question asks
- Image signing: cosign uses key pairs. Don't confuse `cosign.key` (private, for signing) with `cosign.pub` (public, for verification)
- Static analysis tools report issues but don't fix them — you need to apply the fixes manually

### Sample Scenarios

**Scenario 1:** Scan the image `registry.example.com/app:v2` using Trivy. Identify all HIGH and CRITICAL vulnerabilities. Fix the Deployment to use a version of the image that has no critical vulnerabilities.

**Scenario 2:** Generate a CycloneDX SBOM for the image `nginx:1.25` using Trivy. Save the output to `/opt/sbom/nginx-sbom.json`.

**Scenario 3:** Use `kube-linter` to scan the manifest at `/opt/manifests/deployment.yaml`. Fix any critical security issues identified.

---

## Domain 6: Monitoring, Logging & Runtime Security (20%)

### What It Covers

Detecting and responding to threats at runtime — Falco, audit logging, behavioral analytics, and incident response.

### Key Concepts

#### Falco Runtime Detection

```mermaid
flowchart TD
    Syscalls["System Calls\n(kernel)"] --> Falco["Falco\nEngine"]
    Falco -->|"matches rule?"| Rules["Falco\nRules"]
    Rules -->|"yes"| Alert["Alert\n(stdout, syslog,\nwebhook)"]
    Rules -->|"no"| Pass["Normal\nOperation"]

    style Syscalls fill:#95a5a6,color:#fff
    style Falco fill:#9b59b6,color:#fff
    style Alert fill:#e74c3c,color:#fff
    style Pass fill:#2ecc71,color:#fff
```

Falco monitors system calls and detects suspicious behavior at runtime:

```yaml
# Example Falco rule: detect shell spawned in container
- rule: Shell Spawned in Container
  desc: Detect shell execution inside a container
  condition: >
    spawned_process and container and
    proc.name in (bash, sh, zsh, dash)
  output: >
    Shell spawned in container
    (user=%user.name container=%container.name
    shell=%proc.name parent=%proc.pname
    cmdline=%proc.cmdline image=%container.image.repository)
  priority: WARNING
  tags: [container, shell]
```

```bash
# Check Falco status
systemctl status falco

# Reload Falco rules (without full restart)
kill -1 $(pidof falco)
# OR
systemctl restart falco

# View Falco alerts
journalctl -u falco -f
cat /var/log/falco/falco_output.log
```

**Exam tips for Falco:**
- Syntax accuracy is critical — one typo in `condition`, `output`, or `priority` breaks the rule
- Reload Falco the way the question instructs (HUP signal vs restart)
- Write ONE precise rule for the exact behavior asked — don't add extra rules
- Know the common condition macros: `spawned_process`, `container`, `open_read`, `open_write`

#### Kubernetes Audit Logging

Audit logging records all API requests for security monitoring:

```yaml
# Audit policy example
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
# Log Secret access at RequestResponse level
- level: RequestResponse
  resources:
  - group: ""
    resources: ["secrets"]

# Log all other requests at Metadata level
- level: Metadata
  resources:
  - group: ""
    resources: ["*"]
```

**Audit Levels:**
- `None` — don't log
- `Metadata` — log request metadata (user, timestamp, resource, verb)
- `Request` — log metadata + request body
- `RequestResponse` — log metadata + request body + response body

```bash
# Enable audit logging in API server
# Add to /etc/kubernetes/manifests/kube-apiserver.yaml:
# --audit-policy-file=/etc/kubernetes/audit/policy.yaml
# --audit-log-path=/var/log/kubernetes/audit.log
# --audit-log-maxage=30
# --audit-log-maxbackup=10
# + hostPath volumes for both the policy file and log directory
```

**Critical exam tip:** Audit logging questions are about **enabling** them, not analyzing logs. Go to the API server manifest, add the flags, mount the paths, and verify after restart.

#### Behavioral Analytics
- Detect anomalous API access patterns
- Monitor for unusual namespace access, privilege escalation attempts
- Use audit logs + Falco together for comprehensive detection

#### Incident Response
- Investigate attacks using audit logs and Falco alerts
- Isolate compromised workloads (scale to 0, apply deny-all NetworkPolicy)
- Preserve evidence (don't delete pods before examining)
- Use `kubectl logs`, `kubectl describe`, and `kubectl get events` for investigation

### Tricky Areas
- **Audit logging:** Don't forget to create hostPath volumes AND volumeMounts for both the policy file AND the log directory in the API server manifest
- **Falco rules:** The `condition` field uses Falco's filter syntax, not generic regex. Know the common fields: `proc.name`, `container.name`, `fd.name`, `user.name`
- After editing the API server manifest, wait for the kubelet to restart it. If it doesn't come back, check your YAML for errors with `crictl ps` or check `/var/log/pods/`
- Falco rule `priority` values: EMERGENCY, ALERT, CRITICAL, ERROR, WARNING, NOTICE, INFORMATIONAL, DEBUG

### Sample Scenarios

**Scenario 1:** Create a Falco rule that detects when any process reads `/etc/shadow` inside a container. The rule should have priority WARNING and output the container name, process name, and user.

**Scenario 2:** Enable audit logging on the API server. Use the audit policy at `/etc/kubernetes/audit/policy.yaml`. Logs should be written to `/var/log/kubernetes/audit.log` with a max age of 30 days.

**Scenario 3:** A pod `compromised-app` in namespace `production` is suspected of malicious activity. Investigate using logs and events, then isolate it by applying a deny-all NetworkPolicy.

---

## Domain Coverage Summary

```mermaid
flowchart TD
    subgraph CKS ["CKS Exam Domains"]
        D1["Cluster Setup\n15%\n• Network Policies\n• Ingress TLS\n• Binary Verification"]
        D2["Cluster Hardening\n15%\n• RBAC\n• CIS Benchmarks\n• Admission Controllers"]
        D3["System Hardening\n10%\n• AppArmor\n• Seccomp\n• Host OS"]
        D4["Microservice Vulns\n20%\n• PSA/PSS\n• Secrets Encryption\n• Cilium"]
        D5["Supply Chain\n20%\n• Trivy\n• SBOMs\n• Image Signing"]
        D6["Runtime Security\n20%\n• Falco\n• Audit Logging\n• Incident Response"]
    end

    style D1 fill:#3498db,color:#fff
    style D2 fill:#3498db,color:#fff
    style D3 fill:#95a5a6,color:#fff
    style D4 fill:#e74c3c,color:#fff
    style D5 fill:#e74c3c,color:#fff
    style D6 fill:#e74c3c,color:#fff
```

The three 20% domains (Microservice Vulnerabilities, Supply Chain, Runtime Security) make up **60% of the exam**. Focus your study time proportionally — these three domains are where the exam is won or lost.
