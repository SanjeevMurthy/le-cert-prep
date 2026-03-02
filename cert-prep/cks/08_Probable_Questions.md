# CKS Probable Questions

25 questions sourced from candidate testimonials, exam experience blogs, forums, and reported exam patterns. These represent the most commonly reported question types and scenarios from the 2025/2026 CKS exam.

> **Disclaimer:** These are reported/probable questions based on candidate experiences — not guaranteed exam content. The CKS draws from a question pool and your specific exam will vary. Use these to identify patterns and focus your preparation.

---

## Cluster Setup

### Question 1 — Default Deny NetworkPolicy

**Source:** Multiple candidate reports on r/kubernetes (2025-2026); consistently reported as appearing in most CKS exams

**Task:** Create a NetworkPolicy in a specified namespace that denies all ingress and egress traffic. Then create a second policy that allows specific traffic from a labeled namespace on a specific port.

**Why it's likely:** NetworkPolicies are the most consistently reported topic across CKS candidate experiences. Nearly every exam includes at least one.

<details>
<summary>Solution</summary>

```yaml
# Deny all
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
  namespace: target-ns
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress

---
# Allow specific traffic
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-specific
  namespace: target-ns
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: frontend
    ports:
    - protocol: TCP
      port: 8080
```

**Related topics:** NetworkPolicy selectors (AND vs OR logic), egress DNS exceptions, namespace label selectors
</details>

---

### Question 2 — Configure Ingress TLS

**Source:** DevOpsDynamo CKS guide (Medium, Jul 2025); r/kubernetes candidate reports

**Task:** Configure an existing Ingress resource to use TLS termination with a specified Secret. Ensure the Ingress serves HTTPS traffic for a specific hostname.

<details>
<summary>Solution</summary>

```bash
kubectl create secret tls app-tls --cert=tls.crt --key=tls.key -n web
kubectl edit ingress app-ingress -n web
# Add tls section with hosts and secretName
```

**Related topics:** TLS Secret creation, Ingress annotations for HTTPS redirect
</details>

---

### Question 3 — Verify Kubernetes Binary Integrity

**Source:** CKS curriculum domain 1; multiple 2025 candidate reports on dev.to

**Task:** Verify the SHA-256 hash of a kubectl or kubelet binary against a known good hash. Report whether the binary has been tampered with.

<details>
<summary>Solution</summary>

```bash
sha256sum /usr/local/bin/kubectl
# Compare with expected hash
# Write result to specified output file
```

**Related topics:** sha256sum, binary verification, supply chain integrity at infrastructure level
</details>

---

## Cluster Hardening

### Question 4 — CIS Benchmark Fix: API Server Flags

**Source:** DevOpsDynamo "CKS Exam Preparation Guide" (Medium, Jan 2026) — explicitly described as "very predictable"; multiple candidates confirm

**Task:** A kube-bench report shows that anonymous authentication is enabled and profiling is not disabled. Fix both issues on the API server. Verify the changes.

**Why it's likely:** CIS benchmark questions appear in virtually every CKS exam. The pattern is always: API server manifest → fix flag → verify.

<details>
<summary>Solution</summary>

```bash
vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Set: --anonymous-auth=false
# Set: --profiling=false

# Verify
ps -ef | grep kube-apiserver | grep -E "anonymous-auth|profiling"
```

**Related topics:** All API server flags: `--authorization-mode`, `--insecure-port`, `--audit-log-path`, `--kubelet-certificate-authority`
</details>

---

### Question 5 — RBAC: Restricted ServiceAccount

**Source:** Consistently reported across CKS candidate experiences (2024-2026)

**Task:** Create a ServiceAccount, Role, and RoleBinding. The role should grant minimal permissions (e.g., get/list pods). Verify that the ServiceAccount cannot perform unauthorized actions.

<details>
<summary>Solution</summary>

```bash
kubectl create sa restricted-sa -n app
kubectl create role pod-viewer --verb=get,list --resource=pods -n app
kubectl create rolebinding pod-viewer-binding --role=pod-viewer --serviceaccount=app:restricted-sa -n app

# Verify
kubectl auth can-i get pods -n app --as=system:serviceaccount:app:restricted-sa  # yes
kubectl auth can-i delete pods -n app --as=system:serviceaccount:app:restricted-sa  # no
```

**Related topics:** ClusterRole vs Role, service account automount, projected tokens
</details>

---

### Question 6 — ImagePolicyWebhook Admission Controller

**Source:** DevOpsDynamo CKS guide; KodeKloud CKS course reports

**Task:** Configure the API server to use the ImagePolicyWebhook admission controller with a provided configuration file. Ensure images from untrusted registries are blocked.

**Why it's likely:** ImagePolicyWebhook is a signature CKS task. The main challenge is getting the volume mounts right.

<details>
<summary>Solution</summary>

```bash
vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Add: --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook
# Add: --admission-control-config-file=/etc/kubernetes/admission/config.yaml
# Add hostPath volume + volumeMount for /etc/kubernetes/admission

# Wait for restart, verify
ps -ef | grep kube-apiserver | grep ImagePolicyWebhook
```

**Related topics:** admission-control-config-file, hostPath volumes, webhook timeout configuration
</details>

---

### Question 7 — kube-bench Scan and Fix

**Source:** Multiple 2025/2026 candidate reports; Civo exam tips article

**Task:** Run kube-bench on the control plane. Identify failed checks. Fix 2-3 specific findings (e.g., authorization mode, anonymous auth, profiling).

<details>
<summary>Solution</summary>

```bash
kube-bench run --targets=master > /opt/results.txt
grep FAIL /opt/results.txt
# Fix each finding in /etc/kubernetes/manifests/kube-apiserver.yaml
```

**Related topics:** kube-bench targets, CIS benchmark sections, controller manager and scheduler checks
</details>

---

## System Hardening

### Question 8 — AppArmor Profile Application

**Source:** CKS curriculum; multiple candidate reports (2025-2026)

**Task:** Load an AppArmor profile on a worker node. Create a pod that uses this profile via an annotation. Verify the profile is enforced.

**Why it's likely:** AppArmor appears in most CKS exams. The key challenge is remembering the annotation syntax and loading the profile on the correct node.

<details>
<summary>Solution</summary>

```bash
# On the worker node:
apparmor_parser -q /etc/apparmor.d/k8s-profile
aa-status | grep k8s-profile
```

```yaml
metadata:
  annotations:
    container.apparmor.security.beta.kubernetes.io/nginx: localhost/k8s-profile
spec:
  nodeName: worker01
  containers:
  - name: nginx
    image: nginx
```

**Related topics:** AppArmor modes (enforce/complain/unconfined), aa-status, profile loading
</details>

---

### Question 9 — Seccomp Profile Application

**Source:** CKS curriculum domain 3; 2025 candidate reports

**Task:** Create a pod that uses either RuntimeDefault seccomp profile or a custom Localhost profile. The pod should also run as non-root with a read-only root filesystem.

<details>
<summary>Solution</summary>

```yaml
spec:
  securityContext:
    seccompProfile:
      type: RuntimeDefault
    runAsNonRoot: true
    runAsUser: 1000
  containers:
  - name: app
    securityContext:
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
```

**Related topics:** Localhost profiles, kubelet seccomp root path, RuntimeDefault vs Unconfined
</details>

---

## Minimize Microservice Vulnerabilities

### Question 10 — Pod Security Admission Enforcement

**Source:** DevOpsDynamo "New CKS Exam" (Medium, Jul 2025) — explicitly listed as new exam focus; multiple 2025/2026 reports

**Task:** Configure a namespace to enforce the `restricted` Pod Security Standard. Set audit and warn modes to `restricted`. Verify that non-compliant pods are rejected.

**Why it's likely:** PSA replaced PSP as the core workload security mechanism. Every recent candidate report mentions PSA questions.

<details>
<summary>Solution</summary>

```bash
kubectl label namespace secure \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/warn=restricted

# Test: privileged pod should be rejected
kubectl run test --image=nginx -n secure --dry-run=server
```

**Related topics:** PSS levels (privileged/baseline/restricted), enforce vs audit vs warn modes, migrating from PSP
</details>

---

### Question 11 — Encryption at Rest for Secrets

**Source:** DevOpsDynamo CKS guide (Jan 2026) — explicitly described; multiple candidate reports

**Task:** Enable encryption at rest for Kubernetes Secrets using aescbc provider. Create the EncryptionConfiguration, configure the API server, and verify secrets are encrypted in etcd.

**Why it's likely:** Encryption at rest is a multi-step task that tests both configuration skills and understanding of etcd storage.

<details>
<summary>Solution</summary>

```bash
# Create EncryptionConfiguration
# Add --encryption-provider-config to API server
# Add volume + mount
# Verify: kubectl create secret, then etcdctl get | hexdump -C
```

**Related topics:** EncryptionConfiguration resource, aescbc vs aesgcm vs secretbox providers, etcdctl verification
</details>

---

### Question 12 — Fix Pod for Restricted PSS Compliance

**Source:** 2025/2026 candidate reports on r/kubernetes

**Task:** A pod or deployment fails to deploy in a namespace with `restricted` PSS enforced. Fix the manifest to make it compliant.

<details>
<summary>Solution</summary>

Common fixes for restricted compliance:
- Set `runAsNonRoot: true`
- Set `allowPrivilegeEscalation: false`
- Drop ALL capabilities
- Add seccomp profile `RuntimeDefault`
- Remove `privileged: true`, `hostNetwork`, `hostPID`

**Related topics:** PSS requirements per level, container vs pod securityContext
</details>

---

### Question 13 — Secure Secret Usage

**Source:** Consistently reported (2024-2026)

**Task:** Create a Secret and mount it in a pod — either as environment variables or as a volume. Ensure the pod doesn't automount the default service account token.

<details>
<summary>Solution</summary>

```bash
kubectl create secret generic db-creds --from-literal=user=admin --from-literal=pass=secret -n app
```

```yaml
spec:
  automountServiceAccountToken: false
  containers:
  - name: app
    envFrom:
    - secretRef:
        name: db-creds
```

**Related topics:** Secret volumes vs envFrom, automountServiceAccountToken, projected tokens
</details>

---

## Supply Chain Security

### Question 14 — Trivy Image Scanning

**Source:** DevOpsDynamo CKS guide (Jan 2026) — "Focus strictly on what the question asks"; ubiquitous in candidate reports

**Task:** Scan a container image with Trivy for HIGH and CRITICAL vulnerabilities. Then update a Deployment to use a patched version of the image.

**Why it's likely:** Trivy scanning appears in virtually every CKS exam. The key is running it on the correct node and filtering by severity.

<details>
<summary>Solution</summary>

```bash
trivy image --severity HIGH,CRITICAL registry.example.com/app:v1
# Review output for critical CVEs

kubectl set image deployment/web-app app=registry.example.com/app:v2 -n production
kubectl rollout status deployment/web-app -n production
```

**Related topics:** trivy image vs trivy fs, SBOM generation, severity filtering
</details>

---

### Question 15 — SBOM Generation

**Source:** DevOpsDynamo "New CKS Exam" (Jul 2025) — explicitly listed as new curriculum item; CKS exam objectives 2025/2026

**Task:** Generate a Software Bill of Materials (SBOM) for a specified container image in CycloneDX or SPDX format. Save the output to a specified path.

**Why it's likely:** SBOMs are new to the CKS curriculum post-2024 overhaul. Supply chain security is 20% of the exam.

<details>
<summary>Solution</summary>

```bash
trivy image --format cyclonedx -o /opt/sbom/output.json nginx:1.25
# or
trivy image --format spdx-json -o /opt/sbom/output.json nginx:1.25
```

**Related topics:** CycloneDX vs SPDX formats, VEX metadata, bom tool as alternative
</details>

---

### Question 16 — Minimize Base Image / Dockerfile Fix

**Source:** CKS curriculum domain 5; multiple candidate reports

**Task:** A Dockerfile uses a large base image and installs unnecessary packages. Rewrite it using a multi-stage build with a minimal/distroless base image.

<details>
<summary>Solution</summary>

```dockerfile
FROM golang:1.21 AS builder
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 go build -o /app/server

FROM gcr.io/distroless/static:nonroot
COPY --from=builder /app/server /server
USER nonroot
ENTRYPOINT ["/server"]
```

**Related topics:** Distroless images, alpine images, removing package managers and shells, USER directive
</details>

---

### Question 17 — Static Analysis with kube-linter

**Source:** DevOpsDynamo "New CKS Exam" (Jul 2025) — listed as new curriculum tool; 2025 candidate mentions

**Task:** Run kube-linter or kubescape against Kubernetes manifests. Fix identified security issues (e.g., missing resource limits, running as root, no seccomp profile).

<details>
<summary>Solution</summary>

```bash
kube-linter lint /opt/manifests/deployment.yaml
# Fix issues identified:
# - Add resources.limits
# - Set runAsNonRoot: true
# - Set readOnlyRootFilesystem: true
vi /opt/manifests/deployment.yaml
kubectl apply -f /opt/manifests/deployment.yaml
```

**Related topics:** kubescape frameworks (NSA, MITRE, CIS), kube-score scoring, CI pipeline integration
</details>

---

### Question 18 — OPA/Gatekeeper Image Restriction

**Source:** DevOpsDynamo CKS guide (Jan 2026); CKS curriculum

**Task:** Given an existing ConstraintTemplate, create a Constraint that only allows images from specific trusted registries. Verify that pods with untrusted images are rejected.

<details>
<summary>Solution</summary>

```yaml
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sAllowedRepos
metadata:
  name: allowed-repos
spec:
  match:
    kinds:
    - apiGroups: [""]
      kinds: ["Pod"]
  parameters:
    repos:
    - "docker.io/library/"
    - "gcr.io/trusted-project/"
```

**Related topics:** ConstraintTemplate CRDs, Gatekeeper audit mode, dryrun vs enforce
</details>

---

## Monitoring, Logging & Runtime Security

### Question 19 — Falco Custom Rule

**Source:** DevOpsDynamo CKS guide (Jan 2026) — detailed Falco patterns; multiple candidate reports confirm Falco presence

**Task:** Create a Falco rule that detects a specific behavior (e.g., reading /etc/shadow, executing a shell, accessing /dev/mem) inside a container. Set the correct priority and output fields.

**Why it's likely:** Falco was added to the CKS curriculum in the 2024 overhaul. Every recent candidate reports at least one Falco task.

<details>
<summary>Solution</summary>

```yaml
- rule: Shadow File Access in Container
  desc: Detect reading of /etc/shadow inside a container
  condition: >
    open_read and container and fd.name=/etc/shadow
  output: >
    Shadow file read (container=%container.name user=%user.name
    process=%proc.name command=%proc.cmdline)
  priority: WARNING
  tags: [filesystem, container]
```

```bash
kill -1 $(pidof falco)  # Reload rules
```

**Related topics:** Falco macros, condition syntax, output fields, rule priority levels, rule reload methods
</details>

---

### Question 20 — Enable Audit Logging

**Source:** DevOpsDynamo CKS guide (Jan 2026) — "questions are about enabling, not analyzing"; consistent candidate reports

**Task:** Enable audit logging on the API server using a provided audit policy file. Configure log path, max age, and max backup. Verify audit logs are being written.

**Why it's likely:** Audit logging is the second most commonly reported task after NetworkPolicies. The pattern is always: add flags + add volumes.

<details>
<summary>Solution</summary>

```bash
vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Add flags:
# --audit-policy-file=/etc/kubernetes/audit/policy.yaml
# --audit-log-path=/var/log/kubernetes/audit.log
# --audit-log-maxage=30
# --audit-log-maxbackup=10

# Add TWO hostPath volumes:
# 1. /etc/kubernetes/audit (for policy)
# 2. /var/log/kubernetes (for logs)

# Verify
ps -ef | grep kube-apiserver | grep audit
ls -la /var/log/kubernetes/audit.log
```

**Related topics:** Audit policy levels (None/Metadata/Request/RequestResponse), audit backends (log vs webhook)
</details>

---

### Question 21 — Create Audit Policy

**Source:** CKS curriculum; 2025 candidate reports

**Task:** Create an audit policy that logs Secret access at RequestResponse level, other resources at Metadata level, and ignores health check endpoints.

<details>
<summary>Solution</summary>

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
- level: None
  nonResourceURLs: ["/healthz*"]
- level: RequestResponse
  resources:
  - group: ""
    resources: ["secrets"]
- level: Metadata
  resources:
  - group: ""
    resources: ["*"]
```

**Related topics:** Audit policy rule ordering (first match wins), user/group filtering, namespace filtering
</details>

---

### Question 22 — Investigate and Isolate Compromised Pod

**Source:** CKS curriculum domain 6; 2025/2026 candidate reports; DevOpsDynamo materials

**Task:** A pod is suspected of malicious activity. Investigate using logs and events. Then isolate the pod using a NetworkPolicy without deleting it (preserve for forensics).

<details>
<summary>Solution</summary>

```bash
# Investigate
kubectl logs suspicious-pod -n production > /opt/investigation/logs.txt
kubectl describe pod suspicious-pod -n production > /opt/investigation/describe.txt
kubectl get events -n production --sort-by=.metadata.creationTimestamp > /opt/investigation/events.txt
```

```yaml
# Isolate (deny all ingress and egress for this specific pod)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: isolate-pod
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: suspicious-pod
  policyTypes:
  - Ingress
  - Egress
```

**Related topics:** Pod forensics, container exec investigation, scaling to 0 replicas as alternative isolation
</details>

---

### Question 23 — Docker Daemon Hardening

**Source:** DevOpsDynamo CKS guide (Jan 2026) — explicitly described pattern; candidate reports

**Task:** The Docker daemon on a worker node is listening on a TCP port. Fix the configuration to only listen on the Unix socket. Verify the Docker socket ownership is root:root.

<details>
<summary>Solution</summary>

```bash
ssh worker01
vi /etc/docker/daemon.json
# Remove tcp:// listener
# Ensure: {"hosts": ["unix:///var/run/docker.sock"]}
systemctl daemon-reload
systemctl restart docker

# Verify
ss -tlnp | grep docker  # No TCP listeners
ls -la /var/run/docker.sock  # Should be root:root
```

**Related topics:** Docker daemon configuration, docker group membership, socket permissions
</details>

---

### Question 24 — Cluster Upgrade

**Source:** DevOpsDynamo CKS guide (Jan 2026) — "less about knowledge, more about discipline"; candidate reports

**Task:** Upgrade a Kubernetes node (control plane or worker) from one version to another. Follow the correct order: drain → upgrade → uncordon.

<details>
<summary>Solution</summary>

```bash
# Drain the node
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data

# Upgrade kubeadm
apt-get update && apt-get install -y kubeadm=1.33.x-*
kubeadm upgrade apply v1.33.x  # control plane only

# Upgrade kubelet and kubectl
apt-get install -y kubelet=1.33.x-* kubectl=1.33.x-*
systemctl daemon-reload
systemctl restart kubelet

# Uncordon
kubectl uncordon <node>
kubectl get nodes
```

**Related topics:** kubeadm upgrade plan, worker node upgrade vs control plane, version skew policy
</details>

---

### Question 25 — Cilium Network Policy or Istio mTLS

**Source:** DevOpsDynamo "New CKS Exam" (Jul 2025) — Cilium and Istio explicitly added; 2025 candidate reports

**Task:** Either: Apply a Cilium-based network policy to control L3/L4 traffic between pods. Or: Configure Istio PeerAuthentication to enforce mTLS at the namespace level.

<details>
<summary>Solution</summary>

**Cilium NetworkPolicy:**
```yaml
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: allow-frontend
  namespace: app
spec:
  endpointSelector:
    matchLabels:
      app: backend
  ingress:
  - fromEndpoints:
    - matchLabels:
        app: frontend
    toPorts:
    - ports:
      - port: "8080"
        protocol: TCP
```

**Istio PeerAuthentication:**
```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: enforce-mtls
  namespace: production
spec:
  mtls:
    mode: STRICT
```

**Related topics:** Cilium L3/L4 policies, ICMP handling, Istio sidecar injection, PeerAuthentication scope (mesh/namespace/workload)
</details>

---

## Recurring Patterns Across Sources

Based on all research, these are the most frequently reported question categories:

```mermaid
pie title Most Reported CKS Question Types
    "NetworkPolicies" : 20
    "CIS/API Server Fixes" : 18
    "Falco Rules" : 15
    "RBAC Setup" : 12
    "Audit Logging" : 12
    "Trivy Scanning" : 10
    "PSA/PSS" : 8
    "AppArmor/Seccomp" : 5
```

| Category | Frequency | Source Count |
|----------|-----------|-------------|
| NetworkPolicies | Nearly every exam | 10+ candidate reports |
| CIS Benchmark / API Server flags | Nearly every exam | 8+ reports |
| Falco custom rules | Most exams (post-2024) | 6+ reports |
| RBAC (Role/ClusterRole/Binding) | Most exams | 8+ reports |
| Audit logging | Most exams | 7+ reports |
| Trivy image scanning | Most exams | 6+ reports |
| Pod Security Admission | Growing frequency | 5+ reports |
| AppArmor/Seccomp | Periodic | 4+ reports |
| Encryption at rest | Periodic | 3+ reports |
| Docker daemon hardening | Periodic | 3+ reports |
| Cilium/Istio | New (post-2024) | 2+ reports |
| SBOM generation | New (post-2024) | 2+ reports |
