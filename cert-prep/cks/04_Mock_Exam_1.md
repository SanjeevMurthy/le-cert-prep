# CKS Mock Exam 1

Standard difficulty — 16 tasks — 2 hours

---

## Exam Instructions

This mock exam simulates the real CKS (Certified Kubernetes Security Specialist) exam environment. Follow these rules for an authentic experience:

| Rule | Detail |
|------|--------|
| **Time Limit** | 2 hours (set a timer) |
| **Passing Score** | 67% (you need at least 67 out of 100 points) |
| **Allowed Resources** | Only `kubernetes.io/docs`, `kubernetes.io/blog`, and `github.com/kubernetes` (and their subdomains) |
| **Format** | Hands-on CLI — no multiple choice |
| **Clusters** | Tasks specify which cluster to work in via a `kubectl config use-context <context>` command |
| **Important** | Read each task fully before starting. Tasks are independent — skip and return to hard ones. |

### Cluster Contexts

| Context Name | Description |
|-------------|-------------|
| `cks-cluster1` | 1 control-plane + 2 workers, kubeadm-based, Kubernetes v1.34 |
| `cks-cluster2` | 1 control-plane + 1 worker, kubeadm-based, Kubernetes v1.34 |
| `cks-cluster3` | 1 control-plane + 1 worker, kubeadm-based, Kubernetes v1.34, Falco installed |

### Tips

1. Use `kubectl config use-context <context>` at the start of every task
2. Verify your work — run the verification steps described in each task
3. Save YAML to files before applying (you can fix mistakes more easily)
4. Budget roughly 7-8 minutes per task, but allocate more time for high-weight tasks
5. Do NOT spend more than 10 minutes on any single task — move on and come back

### Domain Weight Distribution

```mermaid
pie title Mock Exam 1 — Domain Weight Distribution
    "Cluster Setup (15%)" : 15
    "Cluster Hardening (15%)" : 15
    "System Hardening (10%)" : 10
    "Minimize Microservice Vulnerabilities (20%)" : 20
    "Supply Chain Security (20%)" : 20
    "Monitoring, Logging & Runtime Security (20%)" : 20
```

---

## Tasks

---

### Task 1 — NetworkPolicy: Isolate the `payments` Namespace

| | |
|---|---|
| **Weight** | 7% |
| **Domain** | Cluster Setup |
| **Context** | `kubectl config use-context cks-cluster1` |
| **Namespace** | `payments` |

The `payments` namespace runs pods that handle sensitive financial transactions. Currently, there are no NetworkPolicies in place, meaning all ingress and egress traffic is unrestricted.

**Requirements:**

1. Create a NetworkPolicy named `payments-default-deny` in the `payments` namespace that denies **all** ingress and egress traffic by default
2. Create a second NetworkPolicy named `payments-allow-api` in the `payments` namespace that:
   - Selects pods with label `app=payment-processor`
   - Allows **ingress** only from pods with label `app=api-gateway` in the `gateway` namespace, on port `8443` (TCP)
   - Allows **egress** only to pods with label `app=payment-db` in the `payments` namespace, on port `5432` (TCP)
   - Allows **egress** to DNS (UDP port `53`) in the `kube-system` namespace

---

### Task 2 — Ingress TLS Termination

| | |
|---|---|
| **Weight** | 4% |
| **Domain** | Cluster Setup |
| **Context** | `kubectl config use-context cks-cluster1` |
| **Namespace** | `web-portal` |

An existing Ingress resource named `portal-ingress` in the `web-portal` namespace currently serves traffic over HTTP. You need to secure it with TLS.

**Requirements:**

1. A TLS certificate and key already exist at `/opt/certs/portal.crt` and `/opt/certs/portal.key` on the control-plane node
2. Create a TLS Secret named `portal-tls` in the `web-portal` namespace using the certificate and key files
3. Update the `portal-ingress` Ingress resource to:
   - Enforce TLS for host `portal.example.com`
   - Use the `portal-tls` secret
   - Redirect HTTP to HTTPS using the annotation `nginx.ingress.kubernetes.io/ssl-redirect: "true"`

---

### Task 3 — Verify Kubernetes Binary Integrity

| | |
|---|---|
| **Weight** | 4% |
| **Domain** | Cluster Setup |
| **Context** | `kubectl config use-context cks-cluster2` |
| **Node** | `cks-cluster2-controlplane` |

A security audit requires you to verify that the Kubernetes binaries on the control-plane node have not been tampered with.

**Requirements:**

1. SSH into `cks-cluster2-controlplane`
2. Compute the SHA-512 hash of `/usr/bin/kubelet`
3. Compare it with the official hash stored at `/opt/hashes/kubelet-sha512.txt`
4. Write the result to `/opt/audit/kubelet-integrity.txt`:
   - Write `PASS` if the hashes match
   - Write `FAIL` if the hashes do not match
5. Repeat the same process for `/usr/bin/kubectl`, comparing with `/opt/hashes/kubectl-sha512.txt`, and write the result to `/opt/audit/kubectl-integrity.txt`

---

### Task 4 — CIS Benchmark Remediation with kube-bench

| | |
|---|---|
| **Weight** | 8% |
| **Domain** | Cluster Hardening |
| **Context** | `kubectl config use-context cks-cluster2` |
| **Node** | `cks-cluster2-controlplane` |

The `cks-cluster2` cluster has been scanned with `kube-bench` and several critical findings were reported for the API server.

**Requirements:**

Fix the following issues in the kube-apiserver manifest (`/etc/kubernetes/manifests/kube-apiserver.yaml`):

1. **[CIS 1.2.16]** Ensure the `--audit-log-path` argument is set. Set it to `/var/log/kubernetes/audit/audit.log`
2. **[CIS 1.2.17]** Ensure the `--audit-log-maxage` argument is set to `30`
3. **[CIS 1.2.18]** Ensure the `--audit-log-maxbackup` argument is set to `10`
4. **[CIS 1.2.19]** Ensure the `--audit-log-maxsize` argument is set to `100`
5. **[CIS 1.2.6]** Ensure the `--kubelet-certificate-authority` argument is set. Point it to `/etc/kubernetes/pki/ca.crt`

Ensure the necessary `hostPath` volume and volumeMount exist so that the audit log directory `/var/log/kubernetes/audit/` is mounted into the pod. Wait for the API server to restart successfully.

---

### Task 5 — RBAC: Least-Privilege ServiceAccount

| | |
|---|---|
| **Weight** | 7% |
| **Domain** | Cluster Hardening |
| **Context** | `kubectl config use-context cks-cluster1` |
| **Namespace** | `monitoring` |

A Deployment named `metric-collector` in the `monitoring` namespace currently uses the `default` ServiceAccount, which has a ClusterRoleBinding to the `cluster-admin` ClusterRole (created by mistake).

**Requirements:**

1. Delete the ClusterRoleBinding named `monitoring-default-admin` that grants `cluster-admin` to the `default` ServiceAccount in `monitoring`
2. Create a new ServiceAccount named `metric-reader` in the `monitoring` namespace
3. Create a ClusterRole named `metrics-read-only` that allows:
   - `get`, `list`, `watch` on resources: `pods`, `nodes`, `services`
   - `get`, `list` on resources: `pods/metrics`, `nodes/metrics`
4. Create a ClusterRoleBinding named `metric-reader-binding` that binds the `metrics-read-only` ClusterRole to the `metric-reader` ServiceAccount in the `monitoring` namespace
5. Update the `metric-collector` Deployment to:
   - Use the `metric-reader` ServiceAccount
   - Set `automountServiceAccountToken: true`

---

### Task 6 — Restrict API Server Access & Admission Controllers

| | |
|---|---|
| **Weight** | 5% |
| **Domain** | Cluster Hardening |
| **Context** | `kubectl config use-context cks-cluster2` |
| **Node** | `cks-cluster2-controlplane` |

Harden the API server configuration on `cks-cluster2`.

**Requirements:**

1. Edit `/etc/kubernetes/manifests/kube-apiserver.yaml` and ensure:
   - `--anonymous-auth=false` is set
   - The `--enable-admission-plugins` flag includes **at least** the following: `NodeRestriction,PodSecurity`
   - `--insecure-port` is not present (or set to `0` if it exists)
   - `--profiling=false` is set
2. Wait for the API server to restart and verify it is healthy

---

### Task 7 — AppArmor Profile for a Pod

| | |
|---|---|
| **Weight** | 5% |
| **Domain** | System Hardening |
| **Context** | `kubectl config use-context cks-cluster1` |
| **Namespace** | `restricted` |
| **Node** | `cks-cluster1-worker01` |

An AppArmor profile named `k8s-restricted-write` has already been loaded on `cks-cluster1-worker01`. This profile denies file writes to sensitive paths.

**Requirements:**

1. Verify the profile is loaded on the worker node by checking `/sys/kernel/security/apparmor/profiles`
2. A Pod spec file exists at `/opt/manifests/secure-app.yaml`. Update it so that the container named `app` uses the `k8s-restricted-write` AppArmor profile
3. The pod must be scheduled on `cks-cluster1-worker01` using a `nodeSelector` with label `kubernetes.io/hostname: cks-cluster1-worker01`
4. Apply the manifest and ensure the pod is running

> **Hint:** Kubernetes v1.30+ uses the `securityContext.appArmorProfile` field (GA). You do not need annotations.

---

### Task 8 — Seccomp Profile for a Deployment

| | |
|---|---|
| **Weight** | 5% |
| **Domain** | System Hardening |
| **Context** | `kubectl config use-context cks-cluster1` |
| **Namespace** | `sandboxed` |

A Deployment named `data-processor` runs in the `sandboxed` namespace. It currently has no seccomp profile applied.

**Requirements:**

1. A custom seccomp profile exists at `/var/lib/kubelet/seccomp/profiles/audit-write.json` on all worker nodes
2. Update the `data-processor` Deployment so that **all containers** use this custom seccomp profile via `securityContext.seccompProfile`
3. Ensure the `seccompProfile` is set at the **pod level** (not container level) with:
   - `type: Localhost`
   - `localhostProfile: profiles/audit-write.json`
4. Verify the pods restart and are running

---

### Task 9 — Pod Security Admission (PSA) Enforcement

| | |
|---|---|
| **Weight** | 7% |
| **Domain** | Minimize Microservice Vulnerabilities |
| **Context** | `kubectl config use-context cks-cluster1` |
| **Namespace** | `production` |

The `production` namespace must enforce strict pod security standards.

**Requirements:**

1. Label the `production` namespace to:
   - **Enforce** the `restricted` Pod Security Standard (latest version)
   - **Warn** on the `restricted` Pod Security Standard (latest version)
   - **Audit** on the `restricted` Pod Security Standard (latest version)
2. A Deployment named `legacy-app` in `production` is currently running a pod with `privileged: true` and `runAsUser: 0`. Fix the Deployment so it complies with the `restricted` standard:
   - Remove `privileged: true` (or set to `false`)
   - Set `runAsNonRoot: true`
   - Set `runAsUser: 1000`
   - Set `allowPrivilegeEscalation: false`
   - Add `drop: ["ALL"]` to `capabilities`
   - Set `seccompProfile.type: RuntimeDefault`
3. Verify the Deployment rolls out successfully with no PSA violations

---

### Task 10 — Encrypt Secrets at Rest

| | |
|---|---|
| **Weight** | 7% |
| **Domain** | Minimize Microservice Vulnerabilities |
| **Context** | `kubectl config use-context cks-cluster2` |
| **Node** | `cks-cluster2-controlplane` |

Secrets in `cks-cluster2` are currently stored unencrypted in etcd.

**Requirements:**

1. Create an `EncryptionConfiguration` file at `/etc/kubernetes/enc/encryption-config.yaml` with:
   - Resource: `secrets`
   - Provider: `aescbc` with a key named `secret-key-1` and a base64-encoded 32-byte secret of your choice
   - Fallback provider: `identity: {}` (to allow reading existing unencrypted secrets)
2. Update the kube-apiserver manifest to use this encryption configuration with:
   - Flag: `--encryption-provider-config=/etc/kubernetes/enc/encryption-config.yaml`
   - Ensure the `/etc/kubernetes/enc/` directory is mounted via a `hostPath` volume
3. Wait for the API server to restart
4. Re-encrypt all existing Secrets in the `default` namespace so they are encrypted with the new configuration
5. Verify by reading a secret directly from etcd and confirming it is encrypted (starts with `k8s:enc:aescbc:v1:secret-key-1`)

---

### Task 11 — SecurityContext: Hardened Pod

| | |
|---|---|
| **Weight** | 6% |
| **Domain** | Minimize Microservice Vulnerabilities |
| **Context** | `kubectl config use-context cks-cluster1` |
| **Namespace** | `secure-apps` |

Create a maximally hardened pod in the `secure-apps` namespace.

**Requirements:**

Create a Pod named `hardened-pod` with the following specifications:

1. Image: `nginx:1.27-alpine`
2. Pod-level security:
   - `runAsNonRoot: true`
   - `runAsUser: 10001`
   - `runAsGroup: 10001`
   - `fsGroup: 10001`
   - `seccompProfile.type: RuntimeDefault`
3. Container-level security (container name: `web`):
   - `allowPrivilegeEscalation: false`
   - `readOnlyRootFilesystem: true`
   - `capabilities.drop: ["ALL"]`
4. The container needs to write to `/var/cache/nginx` and `/tmp`, so mount an `emptyDir` volume to each path
5. Set resource limits: `cpu: 200m`, `memory: 128Mi`
6. Set resource requests: `cpu: 100m`, `memory: 64Mi`

---

### Task 12 — Trivy Image Scanning

| | |
|---|---|
| **Weight** | 7% |
| **Domain** | Supply Chain Security |
| **Context** | `kubectl config use-context cks-cluster1` |
| **Namespace** | `staging` |

The `staging` namespace has several Deployments using container images that may contain critical vulnerabilities.

**Requirements:**

1. Use `trivy` (available on the control-plane node) to scan the following images:
   - `nginx:1.19.0`
   - `redis:6.0.5`
   - `node:14-buster`
   - `alpine:3.16`
2. Identify which images have **CRITICAL** severity vulnerabilities
3. Write the names of images that have CRITICAL vulnerabilities (one per line) to `/opt/trivy/critical-images.txt`
4. For the Deployment named `web-frontend` (currently using `nginx:1.19.0`), update its image to `nginx:1.27-alpine` (a patched, minimal image)
5. For the Deployment named `cache-layer` (currently using `redis:6.0.5`), update its image to `redis:7.4-alpine`

---

### Task 13 — Static Analysis with kube-linter

| | |
|---|---|
| **Weight** | 6% |
| **Domain** | Supply Chain Security |
| **Context** | `kubectl config use-context cks-cluster1` |

Multiple manifest files exist in `/opt/manifests/review/` on the control-plane node.

**Requirements:**

1. Run `kube-linter lint /opt/manifests/review/` to identify security issues
2. The file `/opt/manifests/review/deployment-insecure.yaml` defines a Deployment named `insecure-app`. Fix the following issues identified by kube-linter:
   - Add a `readinessProbe` and `livenessProbe` to the container
   - Set CPU and memory resource `requests` and `limits`
   - Set `runAsNonRoot: true` in the pod-level `securityContext`
   - Set `readOnlyRootFilesystem: true` in the container-level `securityContext`
3. Re-run `kube-linter lint` on the fixed file and confirm no critical checks fail
4. Save the clean lint output to `/opt/manifests/review/lint-result.txt`

---

### Task 14 — Image Signing Verification with cosign

| | |
|---|---|
| **Weight** | 7% |
| **Domain** | Supply Chain Security |
| **Context** | `kubectl config use-context cks-cluster1` |
| **Namespace** | `verified-apps` |

Your organization requires all container images to be signed before deployment.

**Requirements:**

1. A cosign public key exists at `/opt/cosign/cosign.pub` on the control-plane node
2. Verify the signature of the image `docker.io/mycompany/app:v2.1.0` using the public key:
   ```
   cosign verify --key /opt/cosign/cosign.pub docker.io/mycompany/app:v2.1.0
   ```
3. Write the verification result (`VERIFIED` or `UNVERIFIED`) to `/opt/cosign/verification-result.txt`
4. A second image `docker.io/mycompany/worker:v1.3.0` is also deployed. Verify it the same way and append its result on a new line in the same file
5. If any image fails verification, scale the corresponding Deployment in the `verified-apps` namespace to `0` replicas:
   - `app-deployment` uses `docker.io/mycompany/app:v2.1.0`
   - `worker-deployment` uses `docker.io/mycompany/worker:v1.3.0`

---

### Task 15 — Falco Custom Rule for Sensitive File Access

| | |
|---|---|
| **Weight** | 8% |
| **Domain** | Monitoring, Logging & Runtime Security |
| **Context** | `kubectl config use-context cks-cluster3` |

Falco is installed on `cks-cluster3` and running as a DaemonSet in the `falco` namespace. You need to add a custom rule.

**Requirements:**

1. Create a custom Falco rules file at `/etc/falco/rules.d/custom-rules.yaml` on the control-plane node with the following rule:
   - **Rule name:** `Detect Sensitive Mount in Container`
   - **Description:** `Alert when a container mounts /etc/shadow or /etc/passwd from the host`
   - **Condition:** A container is started AND the container mounts include `/etc/shadow` or `/etc/passwd`
   - **Output:** `Sensitive host file mounted in container (user=%user.name container=%container.name image=%container.image.repository mount=%mnt.dest)`
   - **Priority:** `WARNING`
   - **Tags:** `security`, `mount`
2. Create a second rule in the same file:
   - **Rule name:** `Detect Shell in Container`
   - **Description:** `Alert when a shell is spawned inside a container`
   - **Condition:** `spawned_process and container and proc.name in (bash, sh, dash, zsh)`
   - **Output:** `Shell spawned in container (user=%user.name container=%container.name shell=%proc.name parent=%proc.pname cmdline=%proc.cmdline)`
   - **Priority:** `NOTICE`
   - **Tags:** `security`, `shell`
3. Restart Falco (or reload rules via `kill -1`) and verify the rules are loaded
4. Test the shell rule by exec-ing into any running pod and spawning a shell, then check Falco logs for the alert

---

### Task 16 — Audit Logging & Incident Investigation

| | |
|---|---|
| **Weight** | 7% |
| **Domain** | Monitoring, Logging & Runtime Security |
| **Context** | `kubectl config use-context cks-cluster3` |
| **Namespace** | `audit-test` |

Enable Kubernetes audit logging and investigate a security incident.

**Requirements:**

**Part A — Enable Audit Logging:**

1. Create an audit policy file at `/etc/kubernetes/audit/policy.yaml` with the following rules:
   - Log **all** requests to `secrets` at the `Metadata` level
   - Log **all** requests to `configmaps` at the `Request` level
   - Log `create`, `update`, `delete` on `pods` and `deployments` at the `RequestResponse` level
   - Set a catch-all rule to log everything else at the `None` level
2. Configure the kube-apiserver to use this audit policy:
   - `--audit-policy-file=/etc/kubernetes/audit/policy.yaml`
   - `--audit-log-path=/var/log/kubernetes/audit/audit.log`
   - `--audit-log-maxage=7`
   - `--audit-log-maxbackup=3`
   - `--audit-log-maxsize=50`
3. Ensure the policy file and log directory are mounted correctly
4. Wait for the API server to restart

**Part B — Investigate Incident:**

5. An unauthorized Secret was created in the `audit-test` namespace. Search the audit log to find:
   - Which user created a Secret named `suspicious-secret` in the `audit-test` namespace
   - Write the username to `/opt/incident/suspect-user.txt`
6. Find all `delete` operations on Pods in the `audit-test` namespace from the audit log and write the count to `/opt/incident/delete-count.txt`

---

## Score Sheet

Use this to track your progress during the exam:

| Task | Domain | Weight | Completed? |
|------|--------|--------|------------|
| 1 | Cluster Setup | 7% | |
| 2 | Cluster Setup | 4% | |
| 3 | Cluster Setup | 4% | |
| 4 | Cluster Hardening | 8% | |
| 5 | Cluster Hardening | 7% | |
| 6 | Cluster Hardening | 5% | |
| 7 | System Hardening | 5% | |
| 8 | System Hardening | 5% | |
| 9 | Microservice Vulns | 7% | |
| 10 | Microservice Vulns | 7% | |
| 11 | Microservice Vulns | 6% | |
| 12 | Supply Chain | 7% | |
| 13 | Supply Chain | 6% | |
| 14 | Supply Chain | 7% | |
| 15 | Runtime Security | 8% | |
| 16 | Runtime Security | 7% | |
| | **Total** | **100%** | |

**Passing: 67/100**

---
---

## Answer Key

Complete solutions for all 16 tasks. Only consult after completing the exam or when stuck.

```mermaid
flowchart LR
    subgraph Domains
        A[Cluster Setup\n15%]
        B[Cluster Hardening\n20%]
        C[System Hardening\n10%]
        D[Microservice Vulns\n20%]
        E[Supply Chain\n20%]
        F[Runtime Security\n15%]
    end
    subgraph Tasks
        T1[T1: NetPol]
        T2[T2: TLS Ingress]
        T3[T3: Binary Verify]
        T4[T4: CIS Bench]
        T5[T5: RBAC]
        T6[T6: API Hardening]
        T7[T7: AppArmor]
        T8[T8: Seccomp]
        T9[T9: PSA]
        T10[T10: Encrypt Secrets]
        T11[T11: SecurityCtx]
        T12[T12: Trivy]
        T13[T13: kube-linter]
        T14[T14: cosign]
        T15[T15: Falco Rules]
        T16[T16: Audit Logging]
    end
    A --> T1 & T2 & T3
    B --> T4 & T5 & T6
    C --> T7 & T8
    D --> T9 & T10 & T11
    E --> T12 & T13 & T14
    F --> T15 & T16
```

---

### Answer 1 — NetworkPolicy: Isolate the `payments` Namespace

**Step 1: Default deny all traffic**

```yaml
# /opt/answers/payments-default-deny.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: payments-default-deny
  namespace: payments
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

```bash
kubectl apply -f /opt/answers/payments-default-deny.yaml
```

**Step 2: Allow specific traffic for payment-processor pods**

```yaml
# /opt/answers/payments-allow-api.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: payments-allow-api
  namespace: payments
spec:
  podSelector:
    matchLabels:
      app: payment-processor
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: gateway
      podSelector:
        matchLabels:
          app: api-gateway
    ports:
    - protocol: TCP
      port: 8443
  egress:
  # Allow traffic to payment-db
  - to:
    - podSelector:
        matchLabels:
          app: payment-db
    ports:
    - protocol: TCP
      port: 5432
  # Allow DNS resolution
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
    ports:
    - protocol: UDP
      port: 53
```

```bash
kubectl apply -f /opt/answers/payments-allow-api.yaml
```

**Verification:**

```bash
kubectl get networkpolicy -n payments
kubectl describe networkpolicy payments-default-deny -n payments
kubectl describe networkpolicy payments-allow-api -n payments
```

```mermaid
flowchart LR
    subgraph gateway namespace
        GW[api-gateway]
    end
    subgraph payments namespace
        PP[payment-processor]
        DB[payment-db]
    end
    subgraph kube-system namespace
        DNS[CoreDNS :53/UDP]
    end
    GW -- "ingress :8443/TCP" --> PP
    PP -- "egress :5432/TCP" --> DB
    PP -- "egress :53/UDP" --> DNS
    style PP fill:#f9f,stroke:#333,stroke-width:2px
```

---

### Answer 2 — Ingress TLS Termination

**Step 1: Create the TLS Secret**

```bash
kubectl create secret tls portal-tls \
  --cert=/opt/certs/portal.crt \
  --key=/opt/certs/portal.key \
  -n web-portal
```

**Step 2: Update the Ingress**

```bash
kubectl edit ingress portal-ingress -n web-portal
```

Ensure the Ingress looks like this:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: portal-ingress
  namespace: web-portal
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  tls:
  - hosts:
    - portal.example.com
    secretName: portal-tls
  rules:
  - host: portal.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: portal-svc
            port:
              number: 443
```

**Verification:**

```bash
kubectl get ingress portal-ingress -n web-portal
kubectl describe ingress portal-ingress -n web-portal
# Confirm TLS section shows portal-tls secret
kubectl get secret portal-tls -n web-portal
```

---

### Answer 3 — Verify Kubernetes Binary Integrity

```bash
# SSH into the node
ssh cks-cluster2-controlplane

# Verify kubelet
ACTUAL_KUBELET=$(sha512sum /usr/bin/kubelet | awk '{print $1}')
EXPECTED_KUBELET=$(cat /opt/hashes/kubelet-sha512.txt | awk '{print $1}')

if [ "$ACTUAL_KUBELET" = "$EXPECTED_KUBELET" ]; then
  echo "PASS" > /opt/audit/kubelet-integrity.txt
else
  echo "FAIL" > /opt/audit/kubelet-integrity.txt
fi

# Verify kubectl
ACTUAL_KUBECTL=$(sha512sum /usr/bin/kubectl | awk '{print $1}')
EXPECTED_KUBECTL=$(cat /opt/hashes/kubectl-sha512.txt | awk '{print $1}')

if [ "$ACTUAL_KUBECTL" = "$EXPECTED_KUBECTL" ]; then
  echo "PASS" > /opt/audit/kubectl-integrity.txt
else
  echo "FAIL" > /opt/audit/kubectl-integrity.txt
fi

# Verify results
cat /opt/audit/kubelet-integrity.txt
cat /opt/audit/kubectl-integrity.txt
```

---

### Answer 4 — CIS Benchmark Remediation with kube-bench

**SSH into the control-plane node, then edit the API server manifest:**

```bash
ssh cks-cluster2-controlplane
```

**Create the audit log directory:**

```bash
mkdir -p /var/log/kubernetes/audit/
```

**Edit the kube-apiserver manifest:**

```bash
vim /etc/kubernetes/manifests/kube-apiserver.yaml
```

Add the following flags to the `command` section:

```yaml
spec:
  containers:
  - command:
    - kube-apiserver
    # ... existing flags ...
    - --audit-log-path=/var/log/kubernetes/audit/audit.log
    - --audit-log-maxage=30
    - --audit-log-maxbackup=10
    - --audit-log-maxsize=100
    - --kubelet-certificate-authority=/etc/kubernetes/pki/ca.crt
```

Add the `volumeMount` for the audit log directory:

```yaml
    volumeMounts:
    # ... existing mounts ...
    - mountPath: /var/log/kubernetes/audit/
      name: audit-log
```

Add the `volume` definition:

```yaml
  volumes:
  # ... existing volumes ...
  - hostPath:
      path: /var/log/kubernetes/audit/
      type: DirectoryOrCreate
    name: audit-log
```

**Verification:**

```bash
# Wait for API server to restart (may take 1-2 minutes)
watch crictl ps | grep kube-apiserver

# Verify the flags
kubectl -n kube-system get pod kube-apiserver-cks-cluster2-controlplane -o yaml | grep audit

# Check audit log is being written
ls -la /var/log/kubernetes/audit/audit.log

# Run kube-bench again to confirm fixes
kube-bench run --targets=master --check=1.2.6,1.2.16,1.2.17,1.2.18,1.2.19
```

---

### Answer 5 — RBAC: Least-Privilege ServiceAccount

**Step 1: Delete the overly permissive ClusterRoleBinding**

```bash
kubectl delete clusterrolebinding monitoring-default-admin
```

**Step 2: Create the new ServiceAccount**

```bash
kubectl create serviceaccount metric-reader -n monitoring
```

**Step 3: Create the ClusterRole**

```yaml
# /opt/answers/metrics-read-only.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: metrics-read-only
rules:
- apiGroups: [""]
  resources: ["pods", "nodes", "services"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["metrics.k8s.io"]
  resources: ["pods", "nodes"]
  verbs: ["get", "list"]
```

```bash
kubectl apply -f /opt/answers/metrics-read-only.yaml
```

**Step 4: Create the ClusterRoleBinding**

```bash
kubectl create clusterrolebinding metric-reader-binding \
  --clusterrole=metrics-read-only \
  --serviceaccount=monitoring:metric-reader
```

**Step 5: Update the Deployment**

```bash
kubectl -n monitoring set serviceaccount deployment/metric-collector metric-reader
```

Or edit directly:

```bash
kubectl edit deployment metric-collector -n monitoring
```

Ensure the pod spec includes:

```yaml
spec:
  template:
    spec:
      serviceAccountName: metric-reader
      automountServiceAccountToken: true
```

**Verification:**

```bash
# Confirm old binding is gone
kubectl get clusterrolebinding monitoring-default-admin 2>&1 | grep "not found"

# Confirm new setup
kubectl get serviceaccount metric-reader -n monitoring
kubectl describe clusterrole metrics-read-only
kubectl describe clusterrolebinding metric-reader-binding

# Check deployment uses the new SA
kubectl get deployment metric-collector -n monitoring -o jsonpath='{.spec.template.spec.serviceAccountName}'

# Test permissions
kubectl auth can-i list pods --as=system:serviceaccount:monitoring:metric-reader
kubectl auth can-i delete pods --as=system:serviceaccount:monitoring:metric-reader
# First should return "yes", second should return "no"
```

```mermaid
flowchart TD
    SA_OLD[default SA\nmonitoring ns]
    SA_NEW[metric-reader SA\nmonitoring ns]
    CRB_OLD[monitoring-default-admin\nClusterRoleBinding]
    CRB_NEW[metric-reader-binding\nClusterRoleBinding]
    CR_OLD[cluster-admin\nClusterRole]
    CR_NEW[metrics-read-only\nClusterRole]
    DEP[metric-collector\nDeployment]

    SA_OLD -. "DELETED" .-> CRB_OLD
    CRB_OLD -. "DELETED" .-> CR_OLD
    DEP --> SA_NEW
    SA_NEW --> CRB_NEW
    CRB_NEW --> CR_NEW
    CR_NEW --> |"get,list,watch"| PODS[pods, nodes, services]
    CR_NEW --> |"get,list"| METRICS[pods/metrics, nodes/metrics]

    style CRB_OLD fill:#fcc,stroke:#c00,stroke-dasharray: 5 5
    style SA_OLD fill:#fcc,stroke:#c00,stroke-dasharray: 5 5
    style CR_OLD fill:#fcc,stroke:#c00,stroke-dasharray: 5 5
    style SA_NEW fill:#cfc,stroke:#0a0
    style CRB_NEW fill:#cfc,stroke:#0a0
    style CR_NEW fill:#cfc,stroke:#0a0
```

---

### Answer 6 — Restrict API Server Access & Admission Controllers

```bash
ssh cks-cluster2-controlplane
vim /etc/kubernetes/manifests/kube-apiserver.yaml
```

Ensure these flags exist in the `command` section:

```yaml
spec:
  containers:
  - command:
    - kube-apiserver
    # ... existing flags ...
    - --anonymous-auth=false
    - --enable-admission-plugins=NodeRestriction,PodSecurity
    - --profiling=false
```

If `--insecure-port` exists, remove it entirely or set it to `0`:

```yaml
    - --insecure-port=0
```

**Verification:**

```bash
# Wait for the API server to restart
watch crictl ps | grep kube-apiserver

# Verify flags
kubectl -n kube-system get pod kube-apiserver-cks-cluster2-controlplane -o yaml | grep -E "anonymous-auth|enable-admission|insecure-port|profiling"

# Test anonymous access is denied
curl -k https://localhost:6443/api/v1/namespaces
# Should return "Unauthorized"

# Verify admission plugins
kubectl -n kube-system describe pod kube-apiserver-cks-cluster2-controlplane | grep admission
```

---

### Answer 7 — AppArmor Profile for a Pod

**Step 1: Verify the profile is loaded**

```bash
ssh cks-cluster1-worker01
cat /sys/kernel/security/apparmor/profiles | grep k8s-restricted-write
# Should show: k8s-restricted-write (enforce)
```

**Step 2: Update the pod manifest**

Edit `/opt/manifests/secure-app.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-app
  namespace: restricted
spec:
  nodeSelector:
    kubernetes.io/hostname: cks-cluster1-worker01
  containers:
  - name: app
    image: nginx:1.27-alpine
    securityContext:
      appArmorProfile:
        type: Localhost
        localhostProfile: k8s-restricted-write
```

**Step 3: Apply and verify**

```bash
kubectl apply -f /opt/manifests/secure-app.yaml

# Verify pod is running
kubectl get pod secure-app -n restricted

# Verify AppArmor is applied
kubectl get pod secure-app -n restricted -o jsonpath='{.spec.containers[0].securityContext.appArmorProfile}'
```

---

### Answer 8 — Seccomp Profile for a Deployment

**Step 1: Edit the Deployment**

```bash
kubectl edit deployment data-processor -n sandboxed
```

Add the `seccompProfile` at the pod level:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: data-processor
  namespace: sandboxed
spec:
  template:
    spec:
      securityContext:
        seccompProfile:
          type: Localhost
          localhostProfile: profiles/audit-write.json
      containers:
      - name: processor
        # ... existing container spec ...
```

**Step 2: Verify**

```bash
# Watch the rollout
kubectl rollout status deployment data-processor -n sandboxed

# Verify the seccomp profile
kubectl get deployment data-processor -n sandboxed -o jsonpath='{.spec.template.spec.securityContext.seccompProfile}'
# Output: {"localhostProfile":"profiles/audit-write.json","type":"Localhost"}

# Verify pods are running
kubectl get pods -n sandboxed -l app=data-processor
```

---

### Answer 9 — Pod Security Admission (PSA) Enforcement

**Step 1: Label the namespace**

```bash
kubectl label namespace production \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/warn-version=latest \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/audit-version=latest \
  --overwrite
```

**Step 2: Fix the legacy-app Deployment**

```bash
kubectl edit deployment legacy-app -n production
```

Update the pod spec to comply with the `restricted` standard:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: legacy-app
  namespace: production
spec:
  template:
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
      - name: app
        image: mycompany/legacy-app:latest
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
          # Remove privileged: true or set to false
```

**Verification:**

```bash
# Verify namespace labels
kubectl get namespace production --show-labels

# Verify rollout succeeds
kubectl rollout status deployment legacy-app -n production

# Verify no PSA warnings
kubectl get pods -n production

# Test — try creating a privileged pod (should be rejected)
kubectl run test-privileged --image=nginx --restart=Never -n production \
  --overrides='{"spec":{"containers":[{"name":"test","image":"nginx","securityContext":{"privileged":true}}]}}'
# Should fail with: "violates PodSecurity 'restricted:latest'"
```

```mermaid
flowchart TD
    NS[production namespace]
    PSA[Pod Security Admission]
    LABELS["enforce=restricted\nwarn=restricted\naudit=restricted"]

    NS --> LABELS
    LABELS --> PSA

    subgraph "Pod Admission Check"
        POD_IN[Incoming Pod]
        CHECK{Meets restricted\nstandard?}
        ALLOW[Admit Pod]
        DENY[Reject Pod]
    end

    PSA --> CHECK
    POD_IN --> CHECK
    CHECK -- Yes --> ALLOW
    CHECK -- No --> DENY

    style DENY fill:#fcc,stroke:#c00
    style ALLOW fill:#cfc,stroke:#0a0
```

---

### Answer 10 — Encrypt Secrets at Rest

**Step 1: Generate a 32-byte encryption key**

```bash
ssh cks-cluster2-controlplane

# Generate a random 32-byte key, base64-encoded
ENCRYPTION_KEY=$(head -c 32 /dev/urandom | base64)
echo $ENCRYPTION_KEY
```

**Step 2: Create the EncryptionConfiguration**

```bash
mkdir -p /etc/kubernetes/enc/
```

```yaml
# /etc/kubernetes/enc/encryption-config.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources:
  - secrets
  providers:
  - aescbc:
      keys:
      - name: secret-key-1
        secret: <PASTE_ENCRYPTION_KEY_HERE>
  - identity: {}
```

```bash
cat > /etc/kubernetes/enc/encryption-config.yaml <<EOF
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources:
  - secrets
  providers:
  - aescbc:
      keys:
      - name: secret-key-1
        secret: ${ENCRYPTION_KEY}
  - identity: {}
EOF
```

**Step 3: Update kube-apiserver manifest**

```bash
vim /etc/kubernetes/manifests/kube-apiserver.yaml
```

Add the flag:

```yaml
    - --encryption-provider-config=/etc/kubernetes/enc/encryption-config.yaml
```

Add the volumeMount:

```yaml
    volumeMounts:
    - mountPath: /etc/kubernetes/enc
      name: enc-config
      readOnly: true
```

Add the volume:

```yaml
  volumes:
  - hostPath:
      path: /etc/kubernetes/enc
      type: DirectoryOrCreate
    name: enc-config
```

**Step 4: Wait for API server restart and re-encrypt existing secrets**

```bash
# Wait for restart
watch crictl ps | grep kube-apiserver

# Re-encrypt all secrets in default namespace
kubectl get secrets -n default -o json | kubectl replace -f -
```

**Step 5: Verify encryption**

```bash
# Read a secret directly from etcd
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/default/default-token | hexdump -C | head -20

# Should see "k8s:enc:aescbc:v1:secret-key-1" prefix in the output
```

```mermaid
flowchart LR
    CLIENT[kubectl create secret] --> API[kube-apiserver]
    API --> ENC[EncryptionConfiguration]
    ENC --> AESCBC[aescbc provider\nsecret-key-1]
    AESCBC --> ETCD[etcd\nk8s:enc:aescbc:v1:secret-key-1:...]

    API2[kubectl get secret] --> API
    API --> DEC[Decrypt with\nsame key]
    DEC --> PLAIN[Plaintext secret\nreturned to user]

    style ETCD fill:#ffc,stroke:#aa0
    style AESCBC fill:#cfc,stroke:#0a0
```

---

### Answer 11 — SecurityContext: Hardened Pod

```yaml
# /opt/answers/hardened-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: hardened-pod
  namespace: secure-apps
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: web
    image: nginx:1.27-alpine
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop:
        - ALL
    resources:
      requests:
        cpu: 100m
        memory: 64Mi
      limits:
        cpu: 200m
        memory: 128Mi
    volumeMounts:
    - name: cache
      mountPath: /var/cache/nginx
    - name: tmp
      mountPath: /tmp
  volumes:
  - name: cache
    emptyDir: {}
  - name: tmp
    emptyDir: {}
```

```bash
kubectl apply -f /opt/answers/hardened-pod.yaml

# Verification
kubectl get pod hardened-pod -n secure-apps
kubectl describe pod hardened-pod -n secure-apps

# Verify security settings
kubectl get pod hardened-pod -n secure-apps -o jsonpath='{.spec.securityContext}'
kubectl get pod hardened-pod -n secure-apps -o jsonpath='{.spec.containers[0].securityContext}'

# Verify read-only root filesystem — writes to / should fail
kubectl exec hardened-pod -n secure-apps -- touch /test-file 2>&1
# Should fail: "Read-only file system"

# Verify writable volumes work
kubectl exec hardened-pod -n secure-apps -- touch /tmp/test-file
kubectl exec hardened-pod -n secure-apps -- touch /var/cache/nginx/test-file
```

---

### Answer 12 — Trivy Image Scanning

**Step 1: Scan each image for CRITICAL vulnerabilities**

```bash
trivy image --severity CRITICAL --quiet nginx:1.19.0
trivy image --severity CRITICAL --quiet redis:6.0.5
trivy image --severity CRITICAL --quiet node:14-buster
trivy image --severity CRITICAL --quiet alpine:3.16
```

**Step 2: Record images with CRITICAL vulnerabilities**

Typically `nginx:1.19.0`, `redis:6.0.5`, and `node:14-buster` will have CRITICAL CVEs. `alpine:3.16` usually has none or very few.

```bash
mkdir -p /opt/trivy

# Write results (adjust based on actual scan output)
cat > /opt/trivy/critical-images.txt <<EOF
nginx:1.19.0
redis:6.0.5
node:14-buster
EOF
```

**Step 3: Update vulnerable Deployments**

```bash
# Update web-frontend to patched nginx
kubectl set image deployment/web-frontend \
  web-frontend=nginx:1.27-alpine -n staging

# Update cache-layer to patched redis
kubectl set image deployment/cache-layer \
  cache-layer=redis:7.4-alpine -n staging
```

**Verification:**

```bash
# Verify new images are deployed
kubectl get deployment web-frontend -n staging -o jsonpath='{.spec.template.spec.containers[0].image}'
# Output: nginx:1.27-alpine

kubectl get deployment cache-layer -n staging -o jsonpath='{.spec.template.spec.containers[0].image}'
# Output: redis:7.4-alpine

# Verify rollouts
kubectl rollout status deployment web-frontend -n staging
kubectl rollout status deployment cache-layer -n staging

# Confirm new images have no CRITICAL vulnerabilities
trivy image --severity CRITICAL --quiet nginx:1.27-alpine
trivy image --severity CRITICAL --quiet redis:7.4-alpine
```

---

### Answer 13 — Static Analysis with kube-linter

**Step 1: Run initial scan**

```bash
kube-linter lint /opt/manifests/review/
```

**Step 2: Fix the deployment-insecure.yaml file**

Original (before fix):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: insecure-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: insecure-app
  template:
    metadata:
      labels:
        app: insecure-app
    spec:
      containers:
      - name: app
        image: mycompany/app:latest
```

Fixed version:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: insecure-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: insecure-app
  template:
    metadata:
      labels:
        app: insecure-app
    spec:
      securityContext:
        runAsNonRoot: true
      containers:
      - name: app
        image: mycompany/app:latest
        securityContext:
          readOnlyRootFilesystem: true
        resources:
          requests:
            cpu: 100m
            memory: 64Mi
          limits:
            cpu: 200m
            memory: 128Mi
        readinessProbe:
          httpGet:
            path: /healthz
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 15
```

**Step 3: Re-run lint and save output**

```bash
kube-linter lint /opt/manifests/review/deployment-insecure.yaml > /opt/manifests/review/lint-result.txt 2>&1
cat /opt/manifests/review/lint-result.txt
```

---

### Answer 14 — Image Signing Verification with cosign

**Step 1: Verify the first image**

```bash
cosign verify --key /opt/cosign/cosign.pub docker.io/mycompany/app:v2.1.0

if [ $? -eq 0 ]; then
  echo "VERIFIED" > /opt/cosign/verification-result.txt
else
  echo "UNVERIFIED" > /opt/cosign/verification-result.txt
fi
```

**Step 2: Verify the second image**

```bash
cosign verify --key /opt/cosign/cosign.pub docker.io/mycompany/worker:v1.3.0

if [ $? -eq 0 ]; then
  echo "VERIFIED" >> /opt/cosign/verification-result.txt
else
  echo "UNVERIFIED" >> /opt/cosign/verification-result.txt
fi
```

**Step 3: Scale down unverified deployments**

```bash
# Check the results
cat /opt/cosign/verification-result.txt

# If app image is UNVERIFIED:
kubectl scale deployment app-deployment --replicas=0 -n verified-apps

# If worker image is UNVERIFIED:
kubectl scale deployment worker-deployment --replicas=0 -n verified-apps
```

**Verification:**

```bash
cat /opt/cosign/verification-result.txt
kubectl get deployments -n verified-apps
```

---

### Answer 15 — Falco Custom Rule for Sensitive File Access

**Step 1: Create the custom rules file**

```bash
ssh cks-cluster3-controlplane

mkdir -p /etc/falco/rules.d/
```

```yaml
# /etc/falco/rules.d/custom-rules.yaml
- rule: Detect Sensitive Mount in Container
  desc: Alert when a container mounts /etc/shadow or /etc/passwd from the host
  condition: >
    container and evt.type = container and
    (container.mounts contains "/etc/shadow" or container.mounts contains "/etc/passwd")
  output: >
    Sensitive host file mounted in container
    (user=%user.name container=%container.name image=%container.image.repository mount=%mnt.dest)
  priority: WARNING
  tags: [security, mount]

- rule: Detect Shell in Container
  desc: Alert when a shell is spawned inside a container
  condition: >
    spawned_process and container and proc.name in (bash, sh, dash, zsh)
  output: >
    Shell spawned in container
    (user=%user.name container=%container.name shell=%proc.name parent=%proc.pname cmdline=%proc.cmdline)
  priority: NOTICE
  tags: [security, shell]
```

**Step 2: Restart Falco to load new rules**

```bash
# If Falco is running as a DaemonSet, restart it:
kubectl rollout restart daemonset falco -n falco

# Or if on the node directly, send SIGHUP:
# kill -1 $(pidof falco)
```

**Step 3: Verify rules are loaded**

```bash
# Check Falco logs for successful rule loading
kubectl logs -n falco -l app.kubernetes.io/name=falco --tail=50 | grep -i "rules"

# Alternatively:
kubectl logs -n falco -l app.kubernetes.io/name=falco --tail=10 | grep "custom-rules"
```

**Step 4: Test the shell detection rule**

```bash
# Find a running pod
kubectl get pods -A | head -5

# Exec into a pod to trigger the rule
kubectl exec -it <any-running-pod> -n <namespace> -- /bin/sh

# Check Falco logs for the alert
kubectl logs -n falco -l app.kubernetes.io/name=falco --tail=20 | grep "Shell spawned"
```

---

### Answer 16 — Audit Logging & Incident Investigation

**Part A: Enable Audit Logging**

**Step 1: Create the audit policy**

```bash
ssh cks-cluster3-controlplane
mkdir -p /etc/kubernetes/audit/
mkdir -p /var/log/kubernetes/audit/
```

```yaml
# /etc/kubernetes/audit/policy.yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
# Log all secret access at Metadata level
- level: Metadata
  resources:
  - group: ""
    resources: ["secrets"]

# Log all configmap access at Request level
- level: Request
  resources:
  - group: ""
    resources: ["configmaps"]

# Log create/update/delete on pods and deployments at RequestResponse level
- level: RequestResponse
  resources:
  - group: ""
    resources: ["pods"]
  - group: "apps"
    resources: ["deployments"]
  verbs: ["create", "update", "delete"]

# Catch-all: log nothing else
- level: None
```

**Step 2: Configure the kube-apiserver**

```bash
vim /etc/kubernetes/manifests/kube-apiserver.yaml
```

Add flags:

```yaml
    - --audit-policy-file=/etc/kubernetes/audit/policy.yaml
    - --audit-log-path=/var/log/kubernetes/audit/audit.log
    - --audit-log-maxage=7
    - --audit-log-maxbackup=3
    - --audit-log-maxsize=50
```

Add volumeMounts:

```yaml
    volumeMounts:
    - mountPath: /etc/kubernetes/audit/
      name: audit-policy
      readOnly: true
    - mountPath: /var/log/kubernetes/audit/
      name: audit-log
```

Add volumes:

```yaml
  volumes:
  - hostPath:
      path: /etc/kubernetes/audit/
      type: DirectoryOrCreate
    name: audit-policy
  - hostPath:
      path: /var/log/kubernetes/audit/
      type: DirectoryOrCreate
    name: audit-log
```

**Step 3: Wait for API server restart**

```bash
watch crictl ps | grep kube-apiserver

# Verify audit log is being written
ls -la /var/log/kubernetes/audit/audit.log
tail -5 /var/log/kubernetes/audit/audit.log
```

**Part B: Investigate Incident**

**Step 5: Find who created the suspicious secret**

```bash
mkdir -p /opt/incident

# Search for the secret creation event
cat /var/log/kubernetes/audit/audit.log | \
  jq 'select(.objectRef.name=="suspicious-secret" and .objectRef.namespace=="audit-test" and .verb=="create")' | \
  jq -r '.user.username' | head -1 > /opt/incident/suspect-user.txt

cat /opt/incident/suspect-user.txt
```

Alternatively using grep:

```bash
grep '"suspicious-secret"' /var/log/kubernetes/audit/audit.log | \
  grep '"verb":"create"' | \
  jq -r '.user.username' | head -1 > /opt/incident/suspect-user.txt
```

**Step 6: Count pod delete operations**

```bash
cat /var/log/kubernetes/audit/audit.log | \
  jq 'select(.objectRef.resource=="pods" and .objectRef.namespace=="audit-test" and .verb=="delete")' | \
  jq -r '.objectRef.name' | wc -l > /opt/incident/delete-count.txt

cat /opt/incident/delete-count.txt
```

**Verification:**

```bash
cat /opt/incident/suspect-user.txt
cat /opt/incident/delete-count.txt

# Verify audit logging is working
kubectl create secret generic test-audit-secret --from-literal=key=value -n audit-test
tail -20 /var/log/kubernetes/audit/audit.log | jq '.objectRef.name' | grep test-audit-secret
kubectl delete secret test-audit-secret -n audit-test
```

```mermaid
flowchart TD
    API[kube-apiserver]
    POLICY["/etc/kubernetes/audit/policy.yaml"]
    LOG["/var/log/kubernetes/audit/audit.log"]

    API --> POLICY
    POLICY --> |"secrets → Metadata\nconfigmaps → Request\npods/deployments CUD → RequestResponse\nall else → None"| LOG

    subgraph Investigation
        LOG --> Q1["Who created\nsuspicious-secret?"]
        LOG --> Q2["How many pod\ndeletes?"]
        Q1 --> R1["/opt/incident/suspect-user.txt"]
        Q2 --> R2["/opt/incident/delete-count.txt"]
    end
```

---

## Exam Review Checklist

After completing the exam, review your work against these criteria:

| Check | Description |
|-------|-------------|
| **NetworkPolicies** | Are both default-deny and allow policies in place? Do they select the correct pods and ports? |
| **TLS** | Is the secret created correctly? Does the Ingress reference it? Is SSL redirect enabled? |
| **Binary Integrity** | Did you compare the correct hash algorithm (SHA-512)? Are results written to the correct files? |
| **CIS Benchmarks** | Are all 5 flags added? Is the volume mount correct? Did the API server restart? |
| **RBAC** | Is the old binding deleted? Does the new role have minimal permissions? Is the deployment updated? |
| **API Hardening** | Is anonymous auth off? Are admission plugins correct? Is profiling disabled? |
| **AppArmor** | Is the correct profile type (`Localhost`) used? Is `nodeSelector` set? |
| **Seccomp** | Is the profile at the pod level? Is the `localhostProfile` path correct (relative to seccomp root)? |
| **PSA** | Are all 3 modes (enforce/warn/audit) set? Does the deployment comply with `restricted`? |
| **Encryption at Rest** | Is the EncryptionConfiguration valid? Did you re-encrypt existing secrets? Can you verify in etcd? |
| **Hardened Pod** | Are all security fields set? Are `emptyDir` volumes mounted for writable paths? Are resources set? |
| **Trivy** | Did you scan all 4 images? Did you update both deployments? Are results in the correct file? |
| **kube-linter** | Are probes, resources, `runAsNonRoot`, and `readOnlyRootFilesystem` all added? |
| **cosign** | Did you verify both images? Did you scale down failed verifications? |
| **Falco** | Are both rules syntactically correct? Did you restart Falco? Did you test the shell rule? |
| **Audit Logging** | Are all 4 policy rules correct? Are volumes mounted? Did you find the suspect user and delete count? |
