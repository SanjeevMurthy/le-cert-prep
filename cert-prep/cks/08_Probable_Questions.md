# CKS Probable Questions

55 questions sourced from candidate testimonials, exam experience blogs, forums, GitHub practice repos, and reported exam patterns. Questions 1-25 are from the original 2025/2026 compilation. Questions 26-55 were added in March 2026 from deep research across 12+ web searches and 10+ page fetches covering Reddit, KodeKloud forums, killer.sh simulator patterns, GitHub practice repos, and candidate blog posts.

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

### Question 26 — Protect Cloud Node Metadata with NetworkPolicy *(NEW)*

**Source:** [techiescamp/cks-certification-guide](https://github.com/techiescamp/cks-certification-guide); multiple GitHub study repos; RX-M CKS training module
**Confidence:** Paraphrased (multiple independent sources describe same pattern)

**Task:** Create a NetworkPolicy that blocks all pod egress traffic to the cloud metadata endpoint (169.254.169.254/32) while allowing all other egress traffic. Apply to all pods in a given namespace.

<details>
<summary>Solution</summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-metadata
  namespace: target-ns
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except:
        - 169.254.169.254/32
```

**Related topics:** Cloud metadata SSRF attacks, GCE/AWS/Azure metadata endpoints, ipBlock with except
</details>

---

### Question 27 — API Server NodePort to ClusterIP Conversion *(NEW)*

**Source:** [snigdhasambitak/cks](https://github.com/snigdhasambitak/cks) (Question 3); killer.sh simulator patterns
**Confidence:** Verbatim (exact question from multiple practice sets)

**Task:** The Kubernetes API server is exposed via a NodePort service. Change the setup so it is only accessible via ClusterIP. Remove the `--kubernetes-service-node-port` flag from the API server manifest and delete/recreate the kubernetes service.

<details>
<summary>Solution</summary>

```bash
# Edit API server manifest
vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Remove: --kubernetes-service-node-port=xxxxx

# Delete the existing kubernetes service (it will be auto-recreated as ClusterIP)
kubectl delete svc kubernetes -n default

# Wait for kubelet to restart the API server
# Verify
kubectl get svc kubernetes -n default
# TYPE should be ClusterIP
```

**Related topics:** API server flags, service types, minimizing cluster external exposure
</details>

---

### Question 50 — Kubernetes Dashboard Security *(NEW)*

**Source:** [theJaxon/CKS](https://github.com/theJaxon/CKS) (Exercise 6); CKS curriculum (Minimize GUI access)
**Confidence:** Paraphrased (described in practice repos)

**Task:** Secure the Kubernetes dashboard: create a ServiceAccount with limited RBAC, remove any existing admin-level ClusterRoleBindings, ensure the dashboard is accessible only via localhost (port-forward), disable insecure port access.

<details>
<summary>Solution</summary>

```bash
# Create restricted ServiceAccount
kubectl create sa dashboard-viewer -n kubernetes-dashboard
kubectl create clusterrole dashboard-view --verb=get,list,watch --resource=pods,deployments,services

# Remove overly permissive bindings
kubectl delete clusterrolebinding kubernetes-dashboard-admin 2>/dev/null
kubectl create clusterrolebinding dashboard-viewer-binding \
  --clusterrole=dashboard-view --serviceaccount=kubernetes-dashboard:dashboard-viewer

# Access only via port-forward
kubectl port-forward svc/kubernetes-dashboard 8443:443 -n kubernetes-dashboard
```

**Related topics:** Dashboard RBAC, ClusterRoleBinding audit, port-forward access
</details>

---

### Question 51 — Deny Egress Outside Cluster + Allow DNS *(NEW)*

**Source:** Multiple practice sets; commonly described egress + DNS exception pattern
**Confidence:** Paraphrased (consistent across 3+ sources)

**Task:** Create a NetworkPolicy that denies all egress traffic to destinations outside the cluster, but allows DNS resolution (port 53 UDP/TCP) to CoreDNS pods.

<details>
<summary>Solution</summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: restrict-egress
  namespace: target-ns
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  # Allow DNS
  - to:
    - namespaceSelector: {}
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
  # Allow cluster-internal traffic only
  - to:
    - podSelector: {}
    - namespaceSelector: {}
```

**Related topics:** DNS resolution in NetworkPolicies, CoreDNS labels, egress vs ingress policy interaction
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

### Question 28 — Kubelet Security Hardening *(NEW)*

**Source:** [KodeKloud Kubelet Security notes](https://notes.kodekloud.com/docs/Certified-Kubernetes-Security-Specialist-CKS/Cluster-Setup-and-Hardening/Kubelet-Security); [UnixArena CKS Q&A](https://unixarena.com/2024/10/how-to-pass-the-cks-exam-questions-and-answers-you-need-to-know.html/) (Q2); imyashkale.com CKS guide
**Confidence:** Paraphrased (very consistent across 4+ sources)

**Task:** Fix the kubelet configuration on a worker node: disable anonymous authentication (`anonymous: enabled: false`), set authorization mode to Webhook, disable the read-only port (`readOnlyPort: 0`), and ensure client certificate authentication is enabled. Restart kubelet and verify.

<details>
<summary>Solution</summary>

```bash
ssh worker01
vi /var/lib/kubelet/config.yaml
```

```yaml
# Fix these settings:
authentication:
  anonymous:
    enabled: false
  x509:
    clientCAFile: /etc/kubernetes/pki/ca.crt
authorization:
  mode: Webhook
readOnlyPort: 0
```

```bash
systemctl restart kubelet
systemctl status kubelet

# Verify anonymous access is denied
curl -sk https://localhost:10250/pods  # Should return 401
```

**Related topics:** Kubelet config vs API server config, `/var/lib/kubelet/config.yaml` vs command-line flags, CIS benchmark section 4
</details>

---

### Question 29 — Certificate Signing Request (CSR) Approval *(NEW)*

**Source:** [techiescamp/cks-certification-guide](https://github.com/techiescamp/cks-certification-guide); Kubernetes official docs; multiple CKS study guides
**Confidence:** Paraphrased (consistently described across sources)

**Task:** A user needs access to the cluster. Create a private key, generate a CSR, create a CertificateSigningRequest object in Kubernetes, approve it, retrieve the signed certificate, and create a kubeconfig context for the new user.

<details>
<summary>Solution</summary>

```bash
# Generate key and CSR
openssl genrsa -out jane.key 2048
openssl req -new -key jane.key -subj "/CN=jane/O=developers" -out jane.csr

# Create K8s CSR object
cat <<EOF | kubectl apply -f -
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: jane
spec:
  request: $(cat jane.csr | base64 | tr -d '\n')
  signerName: kubernetes.io/kube-apiserver-client
  usages:
  - client auth
EOF

# Approve and retrieve
kubectl certificate approve jane
kubectl get csr jane -o jsonpath='{.status.certificate}' | base64 -d > jane.crt

# Create kubeconfig context
kubectl config set-credentials jane --client-key=jane.key --client-certificate=jane.crt
kubectl config set-context jane-context --cluster=kubernetes --user=jane
```

**Related topics:** CSR signerName options, certificate expiry, RBAC binding for new user
</details>

---

### Question 30 — Delete system:anonymous ClusterRoleBinding *(NEW)*

**Source:** [UnixArena CKS Q&A](https://unixarena.com/2024/10/how-to-pass-the-cks-exam-questions-and-answers-you-need-to-know.html/) (Q13); [theJaxon/CKS](https://github.com/theJaxon/CKS) (Exercise 7)
**Confidence:** Verbatim (exact task from multiple practice sets)

**Task:** Reconfigure the API server with `--authorization-mode=Node,RBAC`, enable the NodeRestriction admission plugin, and delete the `system:anonymous` ClusterRoleBinding to prevent anonymous API access.

<details>
<summary>Solution</summary>

```bash
vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Ensure: --authorization-mode=Node,RBAC
# Ensure: --enable-admission-plugins=NodeRestriction

# Delete anonymous binding
kubectl delete clusterrolebinding system:anonymous

# Verify
kubectl auth can-i get pods --as=system:anonymous  # no
```

**Related topics:** Anonymous access, authorization modes, Node authorizer
</details>

---

### Question 31 — NodeRestriction Admission Controller Verification *(NEW)*

**Source:** [theJaxon/CKS](https://github.com/theJaxon/CKS) (Exercise 9); CKS curriculum
**Confidence:** Paraphrased (described in detail in practice repos)

**Task:** Enable the NodeRestriction admission plugin. Verify that a kubelet on a worker node cannot modify labels on other nodes or list namespaces, but can modify its own labels.

<details>
<summary>Solution</summary>

```bash
# Ensure NodeRestriction is enabled
vi /etc/kubernetes/manifests/kube-apiserver.yaml
# --enable-admission-plugins=NodeRestriction,...

# On worker node, using kubelet credentials:
# This should SUCCEED (labeling own node)
kubectl --kubeconfig=/etc/kubernetes/kubelet.conf label node worker01 test=ok

# This should FAIL (labeling another node)
kubectl --kubeconfig=/etc/kubernetes/kubelet.conf label node controlplane test=ok
# Error: "nodes "controlplane" is forbidden"
```

**Related topics:** NodeRestriction plugin, kubelet RBAC, node labels vs restricted labels (node-restriction.kubernetes.io/*)
</details>

---

### Question 48 — TLS Cipher Suite and Minimum Version Restriction *(NEW)*

**Source:** [KodeKloud forum](https://kodekloud.com/community/t/cks-exam-experience/463973) (candidate: "a question about TLS that you need to delete some tls protocol between kube API server and etcd"); [kodekloudhub Cipher Suites module](https://github.com/kodekloudhub/certified-kubernetes-security-specialist-cks-course/blob/main/docs/03-Cluster-Setup-and-Hardening/49-Cipher-Suites.md)
**Confidence:** Paraphrased (reported by actual exam candidate)

**Task:** Restrict the API server to use TLS 1.2 minimum and a specific cipher suite. Apply the same cipher restriction to etcd.

<details>
<summary>Solution</summary>

```bash
vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Add:
# --tls-min-version=VersionTLS12
# --tls-cipher-suites=TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256

vi /etc/kubernetes/manifests/etcd.yaml
# Add:
# --cipher-suites=TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256

# Wait for components to restart, verify
ps -ef | grep kube-apiserver | grep tls-min-version
ps -ef | grep etcd | grep cipher-suites
```

**Related topics:** TLS versions, cipher suite names, etcd security, CIS benchmark TLS checks
</details>

---

### Question 49 — etcd Security: Disable auto-tls *(NEW)*

**Source:** [UnixArena CKS Q&A](https://unixarena.com/2024/10/how-to-pass-the-cks-exam-questions-and-answers-you-need-to-know.html/) (Q2); CIS benchmark remediation guides
**Confidence:** Paraphrased (consistent across multiple CIS benchmark remediation sources)

**Task:** Fix etcd configuration: delete or set `--auto-tls=false`, and ensure `--client-cert-auth=true`. This typically comes from a kube-bench CIS benchmark finding.

<details>
<summary>Solution</summary>

```bash
vi /etc/kubernetes/manifests/etcd.yaml
# Remove or set: --auto-tls=false
# Ensure: --client-cert-auth=true

# Verify etcd restarts cleanly
crictl ps | grep etcd
ps -ef | grep etcd | grep -E "auto-tls|client-cert-auth"
```

**Related topics:** etcd peer TLS, etcd encryption at rest (separate topic), CIS benchmark section 2
</details>

---

### Question 52 — RBAC: Edit Existing Role + Create New Role *(NEW)*

**Source:** [UnixArena CKS Q&A](https://unixarena.com/2024/10/how-to-pass-the-cks-exam-questions-and-answers-you-need-to-know.html/) (Q5)
**Confidence:** Verbatim (exact task from practice set)

**Task:** Edit an existing Role to restrict its permissions to only `get` on Pods. Create a new Role allowing `update` on StatefulSets. Create a RoleBinding binding both to a specific ServiceAccount.

<details>
<summary>Solution</summary>

```bash
# Edit existing role
kubectl edit role existing-role -n app
# Change verbs to only ["get"], resources to only ["pods"]

# Create new role
kubectl create role statefulset-updater --verb=update --resource=statefulsets -n app

# Create combined binding (need separate bindings or aggregated roles)
kubectl create rolebinding combined-binding --role=existing-role --serviceaccount=app:target-sa -n app
kubectl create rolebinding statefulset-binding --role=statefulset-updater --serviceaccount=app:target-sa -n app

# Verify
kubectl auth can-i get pods -n app --as=system:serviceaccount:app:target-sa
kubectl auth can-i update statefulsets -n app --as=system:serviceaccount:app:target-sa
```

**Related topics:** Multiple RoleBindings per ServiceAccount, Role editing, verb restrictions
</details>

---

### Question 55 — kubeconfig Context Extraction and Certificate Decoding *(NEW)*

**Source:** [snigdhasambitak/cks](https://github.com/snigdhasambitak/cks) (Q1); killer.sh simulator
**Confidence:** Verbatim (exact question from practice set)

**Task:** Extract all context names from a kubeconfig file and write to a file. Decode the base64 certificate for a specific user and save the decoded certificate to a file.

<details>
<summary>Solution</summary>

```bash
# Extract all context names
kubectl config get-contexts -o name > /opt/contexts.txt

# Decode user certificate
kubectl config view --raw -o jsonpath='{.users[?(@.name=="admin")].user.client-certificate-data}' | base64 -d > /opt/admin.crt

# Inspect the certificate
openssl x509 -in /opt/admin.crt -text -noout
```

**Related topics:** kubeconfig structure, jsonpath queries, certificate inspection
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

### Question 32 — Identify and Kill Suspicious Process / Close Open Port *(NEW)*

**Source:** [theJaxon/CKS](https://github.com/theJaxon/CKS) (open port exercises); [techiescamp/cks-certification-guide](https://github.com/techiescamp/cks-certification-guide)
**Confidence:** Paraphrased (consistent across 3+ sources as exam-like task)

**Task:** On a worker node, find a process listening on a specific port (e.g., port 21 or 8080) using network tools. Identify the binary, kill the process, and remove the binary. Verify the port is no longer open.

<details>
<summary>Solution</summary>

```bash
ssh worker01

# Find process on the port
ss -tlnp | grep ':8080'
# or
lsof -i :8080

# Identify PID and binary path
ls -la /proc/<PID>/exe

# Kill the process
kill -9 <PID>

# Remove the binary
rm /usr/bin/suspicious-binary

# Verify port is closed
ss -tlnp | grep ':8080'  # Should return nothing
```

**Related topics:** `ss -tlnp`, `lsof`, `/proc/<PID>/exe`, minimizing host OS footprint
</details>

---

### Question 33 — Disable Unnecessary System Services *(NEW)*

**Source:** [techiescamp/cks-certification-guide](https://github.com/techiescamp/cks-certification-guide); CKS curriculum domain 3
**Confidence:** Inferred (consistently listed as curriculum topic)

**Task:** Identify and disable unnecessary services running on a node (e.g., snapd, cups, or other non-essential services). Remove unnecessary packages.

<details>
<summary>Solution</summary>

```bash
ssh worker01

# List running services
systemctl list-units --type=service --state=running

# Identify non-essential services
# Stop and disable
systemctl stop snapd
systemctl disable snapd
systemctl stop cups
systemctl disable cups

# Remove unnecessary packages
apt remove -y cups snapd

# Verify
systemctl list-units --type=service --state=running | wc -l
```

**Related topics:** systemctl, service management, CIS benchmark OS hardening, least privilege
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

### Question 34 — RuntimeClass with gVisor Sandbox *(NEW)*

**Source:** [snigdhasambitak/cks](https://github.com/snigdhasambitak/cks) (killer.sh); [UnixArena CKS Q&A](https://unixarena.com/2024/10/how-to-pass-the-cks-exam-questions-and-answers-you-need-to-know.html/) (Q1); [DevSecOps Puziol](https://devsecops.puziol.com.br/en/kubernetes/cks/solved-questions/question-10-gvisor-runtime-sandbox/) (Q10); [theJaxon/CKS](https://github.com/theJaxon/CKS) (Exercise 14)
**Confidence:** Verbatim (exact same question reported across 4+ independent sources — very high confidence)

**Task:** Create a RuntimeClass named `gvisor` with handler `runsc`. Create a Pod in a specific namespace using that RuntimeClass. Verify the pod runs in a sandboxed environment by capturing dmesg output showing gVisor initialization.

<details>
<summary>Solution</summary>

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sandboxed-pod
  namespace: secure
spec:
  runtimeClassName: gvisor
  containers:
  - name: app
    image: nginx
    command: ["sh", "-c", "dmesg | head -5"]
```

```bash
kubectl apply -f runtimeclass.yaml
kubectl apply -f sandboxed-pod.yaml
kubectl logs sandboxed-pod -n secure
# Output should show "Starting gVisor" or similar gVisor kernel message
```

**Related topics:** RuntimeClass handlers, container runtime interface (CRI), kata containers vs gVisor, node scheduling with RuntimeClass
</details>

---

### Question 35 — Inspect and Delete Non-Immutable Pods *(NEW)*

**Source:** [UnixArena CKS Q&A](https://unixarena.com/2024/10/how-to-pass-the-cks-exam-questions-and-answers-you-need-to-know.html/) (Q9); killer.sh simulator patterns
**Confidence:** Verbatim (exact question from practice sets)

**Task:** Inspect all pods in a namespace. Delete any pod that is NOT immutable (e.g., pods with emptyDir/hostPath volumes, pods without readOnlyRootFilesystem, pods with privileged security context).

<details>
<summary>Solution</summary>

```bash
# List all pods with their security settings
kubectl get pods -n target-ns -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].securityContext}{"\n"}{end}'

# Check each pod for immutability violations
for pod in $(kubectl get pods -n target-ns -o name); do
  echo "=== $pod ==="
  kubectl get $pod -n target-ns -o jsonpath='{.spec.containers[*].securityContext.readOnlyRootFilesystem}'
  echo ""
  kubectl get $pod -n target-ns -o jsonpath='{.spec.volumes[*].hostPath}'
  echo ""
done

# Delete non-immutable pods
kubectl delete pod non-immutable-pod1 non-immutable-pod2 -n target-ns
```

**Related topics:** Container immutability definition, readOnlyRootFilesystem, emptyDir for temp data, volume inspection
</details>

---

### Question 36 — Container Immutability with readOnlyRootFilesystem + emptyDir *(NEW)*

**Source:** [theJaxon/CKS](https://github.com/theJaxon/CKS) (Exercise 24); KodeKloud CKS course; RX-M training module
**Confidence:** Paraphrased (described identically across multiple sources)

**Task:** Create a pod with `readOnlyRootFilesystem: true` and mount an emptyDir volume at `/tmp` for writable temporary data. Verify the container cannot write to any other path.

<details>
<summary>Solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: immutable-pod
  namespace: secure
spec:
  containers:
  - name: app
    image: nginx
    securityContext:
      readOnlyRootFilesystem: true
    volumeMounts:
    - name: tmp
      mountPath: /tmp
  volumes:
  - name: tmp
    emptyDir: {}
```

```bash
kubectl apply -f immutable-pod.yaml
# Verify: write to /tmp succeeds
kubectl exec immutable-pod -- sh -c "echo test > /tmp/test.txt && cat /tmp/test.txt"
# Verify: write elsewhere fails
kubectl exec immutable-pod -- sh -c "echo test > /etc/test.txt"  # Read-only file system error
```

**Related topics:** readOnlyRootFilesystem, emptyDir vs hostPath, container immutability best practices
</details>

---

### Question 37 — Service Account Cleanup: Delete Unused ServiceAccounts *(NEW)*

**Source:** [UnixArena CKS Q&A](https://unixarena.com/2024/10/how-to-pass-the-cks-exam-questions-and-answers-you-need-to-know.html/) (Q3); multiple study guides
**Confidence:** Verbatim (exact task from practice set)

**Task:** Create a new ServiceAccount with `automountServiceAccountToken: false`. Then identify and delete ALL unused ServiceAccounts in a namespace (ones not referenced by any pod).

<details>
<summary>Solution</summary>

```bash
# Create new SA with automount disabled
kubectl create sa secure-sa -n app
kubectl patch sa secure-sa -n app -p '{"automountServiceAccountToken": false}'

# Find all SAs in namespace
kubectl get sa -n app -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}' > /tmp/all-sa.txt

# Find SAs used by pods
kubectl get pods -n app -o jsonpath='{range .items[*]}{.spec.serviceAccountName}{"\n"}{end}' | sort -u > /tmp/used-sa.txt

# Find unused SAs (excluding 'default')
comm -23 <(sort /tmp/all-sa.txt) <(sort /tmp/used-sa.txt) | grep -v '^default$' | while read sa; do
  kubectl delete sa "$sa" -n app
done
```

**Related topics:** automountServiceAccountToken, projected tokens, SA audit, default SA
</details>

---

### Question 53 — Secret Retrieval and Decoding from etcd *(NEW)*

**Source:** [UnixArena CKS Q&A](https://unixarena.com/2024/10/how-to-pass-the-cks-exam-questions-and-answers-you-need-to-know.html/) (Q7)
**Confidence:** Verbatim (exact multi-step secret task)

**Task:** Retrieve an existing secret's fields using jsonpath and base64 decoding. Store each field in separate files. Create a new secret from literals. Create a Pod mounting the secret as a volume.

<details>
<summary>Solution</summary>

```bash
# Extract and decode secret fields
kubectl get secret db-secret -n app -o jsonpath='{.data.username}' | base64 -d > /opt/secrets/username.txt
kubectl get secret db-secret -n app -o jsonpath='{.data.password}' | base64 -d > /opt/secrets/password.txt

# Create new secret
kubectl create secret generic new-secret --from-literal=api-key=supersecret -n app
```

```yaml
# Pod mounting secret as volume
apiVersion: v1
kind: Pod
metadata:
  name: secret-pod
  namespace: app
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: secret-vol
      mountPath: /etc/secrets
      readOnly: true
  volumes:
  - name: secret-vol
    secret:
      secretName: new-secret
```

**Related topics:** jsonpath, base64 decoding, secret volumes vs envFrom, readOnly mounts
</details>

---

### Question 54 — Pod Security Standard: Enforce Baseline to Block hostPath *(NEW)*

**Source:** [snigdhasambitak/cks](https://github.com/snigdhasambitak/cks) (Q4); killer.sh patterns
**Confidence:** Verbatim (exact question from practice set)

**Task:** Enforce `baseline` Pod Security Standard on a namespace to prevent hostPath volume mounts. Delete violating pods. Capture ReplicaSet rejection events to a file for evidence.

<details>
<summary>Solution</summary>

```bash
# Label namespace with baseline enforcement
kubectl label namespace target-ns \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/warn=baseline

# Delete pods that violate baseline (e.g., with hostPath)
kubectl get pods -n target-ns -o json | jq -r '.items[] | select(.spec.volumes[]?.hostPath != null) | .metadata.name' | while read pod; do
  kubectl delete pod "$pod" -n target-ns
done

# Capture rejection events
kubectl get events -n target-ns --field-selector reason=FailedCreate -o wide > /opt/evidence/rejections.txt
```

**Related topics:** Baseline vs restricted PSS, hostPath prohibition, event filtering, ReplicaSet rollout blocking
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

### Question 38 — Trivy Scan ALL Pods and Delete Vulnerable Ones *(NEW)*

**Source:** [UnixArena CKS Q&A](https://unixarena.com/2024/10/how-to-pass-the-cks-exam-questions-and-answers-you-need-to-know.html/) (Q12); [snigdhasambitak/cks](https://github.com/snigdhasambitak/cks); multiple candidate reports
**Confidence:** Verbatim (exact question from multiple sources — very high confidence)

**Task:** Use Trivy to scan images of ALL pods in a namespace for HIGH/CRITICAL vulnerabilities. Delete pods (or scale deployments to 0) whose images have critical vulnerabilities.

<details>
<summary>Solution</summary>

```bash
# Get all unique images in the namespace
kubectl get pods -n production -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'

# Scan each image
trivy image --severity HIGH,CRITICAL nginx:1.19  # Example: has CVEs
trivy image --severity HIGH,CRITICAL nginx:1.25  # Example: clean

# Delete pods with vulnerable images
kubectl delete pod vulnerable-pod-1 vulnerable-pod-2 -n production
# Or scale deployments to 0
kubectl scale deployment vulnerable-app --replicas=0 -n production
```

**Related topics:** Batch scanning, deployment vs pod deletion, severity thresholds, `--exit-code 1` for scripting
</details>

---

### Question 39 — Image Digest Enforcement *(NEW)*

**Source:** [theJaxon/CKS](https://github.com/theJaxon/CKS) (Exercise 18); supply chain security best practices
**Confidence:** Paraphrased (described in practice repos)

**Task:** In the kube-apiserver manifest or a deployment, replace image tags with their SHA256 digests to ensure deterministic image pulls.

<details>
<summary>Solution</summary>

```bash
# Get the digest of an image
crictl pull nginx:1.25
crictl images --digests | grep nginx
# or
trivy image nginx:1.25 --format json | jq '.Metadata.RepoDigests'

# Replace tag with digest in manifest
vi /opt/manifests/deployment.yaml
# Change: image: nginx:1.25
# To:     image: nginx@sha256:abc123...

kubectl apply -f /opt/manifests/deployment.yaml
```

**Related topics:** Image digests vs tags, `imagePullPolicy: Always` vs digests, registry mirroring
</details>

---

### Question 40 — Cosign Image Signing and Verification *(NEW)*

**Source:** SFEIR supply chain training; Sigstore documentation; CKS curriculum 2025/2026
**Confidence:** Inferred (consistently listed as new curriculum topic, no verbatim exam question found yet)

**Task:** Sign a container image using cosign with a provided key. Verify the signature. Configure a Kubernetes admission policy to only allow images with valid signatures.

<details>
<summary>Solution</summary>

```bash
# Generate key pair (if not provided)
cosign generate-key-pair

# Sign an image
cosign sign --key cosign.key registry.example.com/app:v1

# Verify signature
cosign verify --key cosign.pub registry.example.com/app:v1

# For admission enforcement, use a policy engine like Kyverno or Connaisseur
# Example Kyverno policy:
```

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: verify-image-signatures
spec:
  validationFailureAction: Enforce
  rules:
  - name: verify-cosign
    match:
      any:
      - resources:
          kinds:
          - Pod
    verifyImages:
    - imageReferences:
      - "registry.example.com/*"
      attestors:
      - entries:
        - keys:
            publicKeys: |-
              -----BEGIN PUBLIC KEY-----
              ...
              -----END PUBLIC KEY-----
```

**Related topics:** Sigstore, cosign key management, Kyverno image verification, keyless signing with OIDC
</details>

---

### Question 41 — Fix Dockerfile + Deployment Manifest Security Issues *(NEW)*

**Source:** [UnixArena CKS Q&A](https://unixarena.com/2024/10/how-to-pass-the-cks-exam-questions-and-answers-you-need-to-know.html/) (Q8); consistent across multiple practice sets
**Confidence:** Verbatim (exact combined Dockerfile + manifest fix pattern)

**Task:** Given a Dockerfile with security issues (running as root, unnecessary packages) AND a Kubernetes deployment manifest, fix BOTH: add `USER nobody` to Dockerfile, and add `securityContext` with `runAsUser: 65535`, resource limits/requests, and drop capabilities in the deployment.

<details>
<summary>Solution</summary>

```dockerfile
# BEFORE (insecure)
FROM ubuntu:latest
RUN apt-get update && apt-get install -y curl wget vim
COPY app /app
ENTRYPOINT ["/app"]

# AFTER (secure)
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y --no-install-recommends curl && rm -rf /var/lib/apt/lists/*
COPY app /app
USER nobody
ENTRYPOINT ["/app"]
```

```yaml
# Deployment manifest fixes
spec:
  containers:
  - name: app
    image: myapp:v2
    securityContext:
      runAsUser: 65535
      runAsNonRoot: true
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
    resources:
      limits:
        cpu: "500m"
        memory: "128Mi"
      requests:
        cpu: "100m"
        memory: "64Mi"
```

**Related topics:** Dockerfile best practices, USER directive, `--no-install-recommends`, securityContext fields
</details>

---

### Question 42 — Private Registry ImagePullSecret *(NEW)*

**Source:** [theJaxon/CKS](https://github.com/theJaxon/CKS) (Exercise 17); CKS curriculum
**Confidence:** Paraphrased (described in practice repos)

**Task:** Configure a pod to pull images from a private container registry. Create an ImagePullSecret with registry credentials, reference it in the pod spec.

<details>
<summary>Solution</summary>

```bash
# Create ImagePullSecret
kubectl create secret docker-registry regcred \
  --docker-server=registry.example.com \
  --docker-username=admin \
  --docker-password=secretpass \
  --docker-email=admin@example.com \
  -n app
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-pod
  namespace: app
spec:
  imagePullSecrets:
  - name: regcred
  containers:
  - name: app
    image: registry.example.com/private-app:v1
```

**Related topics:** `docker-registry` secret type, SA-level imagePullSecrets, registry authentication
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
apt-get update && apt-get install -y kubeadm=1.34.x-*
kubeadm upgrade apply v1.34.x  # control plane only

# Upgrade kubelet and kubectl
apt-get install -y kubelet=1.34.x-* kubectl=1.34.x-*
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

### Question 43 — Falco Log Format Customization and Output Redirection *(NEW)*

**Source:** [snigdhasambitak/cks](https://github.com/snigdhasambitak/cks) (Q2); [UnixArena CKS Q&A](https://unixarena.com/2024/10/how-to-pass-the-cks-exam-questions-and-answers-you-need-to-know.html/) (Q15); [KodeKloud forum](https://kodekloud.com/community/t/cks-exam-experience/463973) candidate reports
**Confidence:** Verbatim (exact same question described across 3+ independent sources — very high confidence)

**Task:** Reconfigure Falco to change the output format to include timestamp with nanoseconds, container ID, container name, and user name. Redirect output to a log file (not stdout). Ensure the log file is appended to. Capture at least 30 seconds of violations.

<details>
<summary>Solution</summary>

```bash
ssh controlplane  # or whichever node runs Falco

# Edit Falco config
vi /etc/falco/falco.yaml
```

```yaml
# Change output settings:
json_output: false
stdout_output:
  enabled: false

file_output:
  enabled: true
  keep_alive: true
  filename: /opt/falco/output.log

# Customize output format in rules file if needed:
# output: "%evt.time,%container.id,%container.name,%user.name"
```

```bash
# Restart Falco
systemctl restart falco

# Wait 30+ seconds, verify output
cat /opt/falco/output.log
```

**Related topics:** Falco configuration file, output channels (stdout/file/syslog/http), json_output, output format fields
</details>

---

### Question 44 — Investigate with strace: Identify Suspicious Syscalls *(NEW)*

**Source:** [theJaxon/CKS](https://github.com/theJaxon/CKS) (Exercise 22); [KodeKloud forum](https://kodekloud.com/community/t/cks-exam-experience-and-question-on-crictl/469694) candidate reports
**Confidence:** Paraphrased (described in practice repos and candidate reports)

**Task:** A container is suspected of making unauthorized system calls. Use `strace` to trace the process. Identify the suspicious syscall pattern. Record findings. Alternatively, use `/proc/<PID>/fd` and `/proc/<PID>/environ` to investigate.

<details>
<summary>Solution</summary>

```bash
ssh worker01

# Find the container's PID
crictl ps | grep suspicious-container
crictl inspect <CONTAINER_ID> | jq '.info.pid'
# or
ps -ef | grep <process-name>

# Trace syscalls
strace -p <PID> -f -o /opt/investigation/strace.log &
sleep 30
kill %1

# Investigate /proc
ls -la /proc/<PID>/fd           # Open file descriptors
cat /proc/<PID>/environ | tr '\0' '\n'  # Environment variables
cat /proc/<PID>/cmdline | tr '\0' ' '   # Command line

# Record findings
grep -E "connect|open|execve" /opt/investigation/strace.log > /opt/investigation/findings.txt
```

**Related topics:** `strace` flags (-f for follow forks, -e for filtering syscalls), `/proc` filesystem, container PID namespace
</details>

---

### Question 45 — crictl Container Inspection *(NEW)*

**Source:** [KodeKloud forum](https://kodekloud.com/community/t/cks-exam-experience-and-question-on-crictl/469694) (candidate reported crictl configuration issues cost them 3 questions); KodeKloud community threads
**Confidence:** Paraphrased (reported by actual exam candidates as appearing in real exam)

**Task:** Use `crictl ps`, `crictl inspect`, and `crictl logs` to investigate a running container on a specific node. Identify the container ID, image used, and any suspicious activity. May need to configure `/etc/crictl.yaml` runtime endpoint first.

<details>
<summary>Solution</summary>

```bash
ssh worker01

# CRITICAL: Ensure crictl is configured (many candidates fail here!)
cat /etc/crictl.yaml
# If missing or wrong, create/fix:
cat <<EOF > /etc/crictl.yaml
runtime-endpoint: unix:///var/run/containerd/containerd.sock
image-endpoint: unix:///var/run/containerd/containerd.sock
timeout: 10
EOF

# List containers
crictl ps
crictl ps -a  # Include stopped containers

# Inspect specific container
crictl inspect <CONTAINER_ID>
crictl inspect <CONTAINER_ID> | jq '.info.config.image'
crictl inspect <CONTAINER_ID> | jq '.info.pid'

# Check logs
crictl logs <CONTAINER_ID>
crictl logs --tail 50 <CONTAINER_ID>

# List images
crictl images
```

**Related topics:** containerd vs CRI-O endpoints, crictl vs kubectl, `/etc/crictl.yaml` configuration, container runtime debugging
</details>

---

### Question 46 — Audit Policy: Advanced Rules with Resource-Level Filtering *(NEW)*

**Source:** [UnixArena CKS Q&A](https://unixarena.com/2024/10/how-to-pass-the-cks-exam-questions-and-answers-you-need-to-know.html/) (Q6); [theJaxon/CKS](https://github.com/theJaxon/CKS) (Exercise 25)
**Confidence:** Verbatim (exact task described in practice sets)

**Task:** Extend an existing audit policy to log CronJobs at Request level, PersistentVolumes at RequestResponse level, ConfigMaps and Secrets at Metadata level, with a catch-all rule for remaining resources. Configure log retention for 30 days with a maximum of 10 backup files.

<details>
<summary>Solution</summary>

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
# Ignore health checks
- level: None
  nonResourceURLs: ["/healthz*", "/livez*", "/readyz*"]

# CronJobs at Request level
- level: Request
  resources:
  - group: "batch"
    resources: ["cronjobs"]

# PersistentVolumes at RequestResponse
- level: RequestResponse
  resources:
  - group: ""
    resources: ["persistentvolumes"]

# ConfigMaps and Secrets at Metadata
- level: Metadata
  resources:
  - group: ""
    resources: ["configmaps", "secrets"]

# Catch-all
- level: Metadata
  omitStages:
  - "RequestReceived"
```

```bash
vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Ensure these flags:
# --audit-log-maxage=30
# --audit-log-maxbackup=10
```

**Related topics:** Audit policy rule ordering (first match wins), API groups for different resources, omitStages
</details>

---

### Question 47 — Falco: Identify Offending Pods and Scale to Zero *(NEW)*

**Source:** [snigdhasambitak/cks](https://github.com/snigdhasambitak/cks) (Q2); [UnixArena CKS Q&A](https://unixarena.com/2024/10/how-to-pass-the-cks-exam-questions-and-answers-you-need-to-know.html/) (Q15); multiple practice sets
**Confidence:** Verbatim (exact same multi-step Falco + remediation pattern across 3+ sources)

**Task:** Using Falco logs (syslog), identify which pods are running unwanted package management processes (e.g., apt/apk in nginx containers) or modifying sensitive files. Save the offending pod information. Scale the parent deployments to 0 replicas.

<details>
<summary>Solution</summary>

```bash
# Check Falco logs for violations
cat /var/log/syslog | grep falco | grep -i "package management"
# or
journalctl -u falco | grep "Launch Package Management"

# Extract pod names from Falco output
# Falco output typically includes: container_name, k8s_pod_name
cat /var/log/syslog | grep falco | grep "package" | awk '{print $NF}' > /opt/falco-findings/pods.txt

# Identify parent deployments
kubectl get pod <offending-pod> -n production -o jsonpath='{.metadata.ownerReferences[0].name}'

# Scale deployments to zero
kubectl scale deployment compromised-app --replicas=0 -n production

# Verify
kubectl get pods -n production | grep compromised
```

**Related topics:** Falco default rules (Launch Package Management Process), syslog output, pod-to-deployment mapping via ownerReferences
</details>

---

## Recurring Patterns Across Sources

Based on all research (original 2025 + March 2026 deep research update), these are the most frequently reported question categories:

```mermaid
pie title Most Reported CKS Question Types (2026 Updated)
    "NetworkPolicies" : 20
    "CIS/API Server/Kubelet Fixes" : 18
    "Falco (rules + logs + remediation)" : 17
    "RBAC Setup & Audit" : 12
    "Audit Logging" : 12
    "Trivy Scanning + Remediation" : 12
    "RuntimeClass/gVisor" : 8
    "PSA/PSS" : 8
    "Container Immutability" : 6
    "AppArmor/Seccomp" : 5
    "Supply Chain (cosign/digests)" : 5
    "crictl Investigation" : 5
```

| Category | Frequency | Source Count | Trend |
|----------|-----------|-------------|-------|
| NetworkPolicies (deny-all, egress, metadata) | Nearly every exam | 10+ candidate reports | Stable — expanding to egress + DNS patterns |
| CIS Benchmark / API Server + Kubelet flags | Nearly every exam | 8+ reports | Expanding — kubelet now separate from API server |
| Falco (rules + log format + remediation) | 2-3 questions per exam | 6+ reports | **Growing** — now multi-step with remediation |
| RBAC (Role/ClusterRole/Binding + audit) | Most exams | 8+ reports | Stable — adding edit/cleanup patterns |
| Audit logging (enable + advanced policies) | Most exams | 7+ reports | Expanding — more complex policy rules |
| Trivy image scanning + pod deletion | Most exams | 6+ reports | Expanding — batch scan + delete pattern |
| RuntimeClass / gVisor | Frequent | 4+ reports | **New high-confidence** — 4+ independent sources |
| Pod Security Admission (restricted + baseline) | Growing frequency | 5+ reports | Growing — baseline level questions appearing |
| Container immutability (readOnlyRootFilesystem) | Periodic | 3+ reports | Stable |
| AppArmor/Seccomp | Periodic | 4+ reports | Stable |
| Supply chain (cosign, digests, Dockerfile) | Growing | 3+ reports | **New** — post-2024 curriculum additions |
| crictl investigation | Periodic | 3+ reports | **Critical trap** — misconfiguration costs multiple questions |
| Encryption at rest | Periodic | 3+ reports | Stable |
| TLS cipher suites | Periodic | 2+ reports | New — reported by exam candidates |
| CSR approval workflow | Periodic | 2+ reports | Stable |
| Kubernetes Dashboard security | Periodic | 2+ reports | Stable |

### Key Insights from March 2026 Research

1. **Falco is now a 2-3 question topic** — not just rule creation, but log format customization, output redirection, and using Falco output to identify and remediate offending pods.

2. **crictl is a real exam trap** — a KodeKloud forum candidate reported losing 3 questions because crictl wasn't configured. Always check `/etc/crictl.yaml` first.

3. **RuntimeClass/gVisor appears in 4+ independent sources** with nearly identical question text. Very high probability of appearing on the real exam.

4. **The "scan + delete" pattern is common** — multiple questions follow: use a tool (Trivy, Falco, kube-bench) to identify problems, then remediate (delete pods, scale to 0, fix config).

5. **Kubelet hardening is distinct from API server hardening** — know both `/var/lib/kubelet/config.yaml` AND `/etc/kubernetes/manifests/kube-apiserver.yaml`.

6. **Supply chain security has grown** — cosign/sigstore image signing, image digest enforcement, and private registry configuration complement existing Trivy/SBOM/Dockerfile coverage.

7. **Time pressure is the #1 candidate complaint** — 16-17 questions in 2 hours is extremely tight. Questions requiring node SSH + investigation (crictl, strace, process investigation) are the biggest time sinks.

### Sources

**GitHub Practice Repos:**
- [snigdhasambitak/cks](https://github.com/snigdhasambitak/cks) — Practice questions closely matching killer.sh simulator
- [theJaxon/CKS](https://github.com/theJaxon/CKS/blob/main/README.md) — 28 exercises covering all domains
- [techiescamp/cks-certification-guide](https://github.com/techiescamp/cks-certification-guide) — Comprehensive guide with topics
- [moabukar/CKS-Exercises](https://github.com/moabukar/CKS-Exercises-Certified-Kubernetes-Security-Specialist) — Exercises by domain
- [kodekloudhub/cks-course](https://github.com/kodekloudhub/certified-kubernetes-security-specialist-cks-course) — Cipher suites module

**Candidate Experience & Q&A:**
- [UnixArena CKS Q&A](https://unixarena.com/2024/10/how-to-pass-the-cks-exam-questions-and-answers-you-need-to-know.html/) — 15 detailed questions with solutions
- [KodeKloud CKS Exam Experience thread](https://kodekloud.com/community/t/cks-exam-experience/463973) — Candidate reports on TLS, Falco, crictl
- [KodeKloud crictl exam thread](https://kodekloud.com/community/t/cks-exam-experience-and-question-on-crictl/469694) — crictl configuration issues
- [DevSecOps Puziol solved questions](https://devsecops.puziol.com.br/en/kubernetes/cks/solved-questions/question-10-gvisor-runtime-sandbox/) — 25+ solved questions

**Exam Guides:**
- [DevOpsCube CKS Study Guide](https://devopscube.com/cks-exam-guide-tips/) — Exam structure and domain weights
- [reintech.io CKS Preparation 2026](https://reintech.io/blog/kubernetes-certification-guide-cka-ckad-cks-exam-preparation-2026) — Updated 2026 exam info
- [KodeKloud Kubelet Security notes](https://notes.kodekloud.com/docs/Certified-Kubernetes-Security-Specialist-CKS/Cluster-Setup-and-Hardening/Kubelet-Security) — Kubelet hardening specifics
