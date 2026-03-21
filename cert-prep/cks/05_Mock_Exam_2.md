# CKS Mock Exam 2

## Hard difficulty — 16 tasks — 2 hours

---

## Exam Instructions

- This is a **performance-based exam**. All tasks are completed via the command line on pre-configured clusters.
- You have access to **4 clusters**: `controlplane`, `worker-1`, `worker-2`, and `infra-node`. Tasks specify which cluster/context to use.
- You may use the Kubernetes documentation at [https://kubernetes.io/docs](https://kubernetes.io/docs) and tools man pages during the exam.
- Each task specifies a **weight** (percentage of total score). The weights sum to 100%.
- The passing score is **67%**.
- Use `kubectl config use-context <context>` to switch between clusters as instructed.
- Unless stated otherwise, all resources should be created in the namespace specified in the task.
- Pay close attention to **resource names, namespaces, and labels** — exact matches are required for grading.
- Some tasks require SSH access to nodes: use `ssh <node-name>` and `exit` when done.

```
Total Tasks:    16
Total Time:     120 minutes
Passing Score:  67%
Recommended:    ~7.5 minutes per task (budget extra for complex tasks)
```

```mermaid
pie title Task Weight Distribution by Domain
    "Cluster Setup" : 17
    "Cluster Hardening" : 18
    "System Hardening" : 8
    "Microservice Vulnerabilities" : 19
    "Supply Chain Security" : 19
    "Runtime Security" : 19
```

---

## Tasks

---

### Task 1 — Complex Multi-Tier NetworkPolicy (8%)

| Field     | Value                                     |
| --------- | ----------------------------------------- |
| Context   | `kubectl config use-context controlplane` |
| Namespace | `ecommerce`                               |

The namespace `ecommerce` contains a three-tier application:

- **Frontend** pods labeled `tier=frontend` on port `8080`
- **API** pods labeled `tier=api` on port `3000`
- **Database** pods labeled `tier=db` on port `5432`

Create the following NetworkPolicies in the `ecommerce` namespace:

1. **`frontend-policy`**: Frontend pods may only receive ingress from any namespace on port `8080`, and may only send egress to API pods on port `3000` and to DNS (UDP `53` in `kube-system`).

2. **`api-policy`**: API pods may only receive ingress from Frontend pods on port `3000`, and may only send egress to Database pods on port `5432` and to DNS (UDP `53` in `kube-system`).

3. **`db-policy`**: Database pods may only receive ingress from API pods on port `5432`. Database pods must have **no egress** at all.

4. Create a **default-deny-all** policy named `default-deny` that denies all ingress and egress for all pods in the namespace (the specific policies above will override for matched pods).

---

### Task 2 — ImagePolicyWebhook Admission Controller (9%)

| Field   | Value                                     |
| ------- | ----------------------------------------- |
| Context | `kubectl config use-context controlplane` |
| Node    | `ssh controlplane`                        |

Set up an `ImagePolicyWebhook` admission controller on the `controlplane` node:

1. An image verification webhook server is already running at `https://image-bouncer.default.svc:8443/image_policy`.

2. Create an `AdmissionConfiguration` file at `/etc/kubernetes/admission/admission-config.yaml` that configures the `ImagePolicyWebhook` plugin with:
   - `kubeConfigFile` pointing to `/etc/kubernetes/admission/image-policy-webhook.kubeconfig`
   - `allowTTL`: `50`
   - `denyTTL`: `50`
   - `retryBackoff`: `500`
   - `defaultAllow`: **false** (deny images if webhook is unreachable)

3. Create the kubeconfig file at `/etc/kubernetes/admission/image-policy-webhook.kubeconfig` that points to the webhook server at the URL above, using the CA certificate at `/etc/kubernetes/pki/ca.crt`.

4. Modify the kube-apiserver manifest to:
   - Enable the `ImagePolicyWebhook` admission plugin (add it to the existing `--enable-admission-plugins` flag)
   - Add the `--admission-control-config-file` flag pointing to your admission config
   - Mount the `/etc/kubernetes/admission/` directory into the API server pod

5. Wait for the API server to restart and verify that an image from `docker.io/library/nginx:latest` is **denied**.

---

### Task 3 — RBAC Least-Privilege for CI/CD ServiceAccount (7%)

| Field     | Value                                     |
| --------- | ----------------------------------------- |
| Context   | `kubectl config use-context controlplane` |
| Namespace | `cicd-pipeline`                           |

A CI/CD pipeline service account exists but has overly broad permissions. Lock it down:

1. Create the namespace `cicd-pipeline` if it does not exist.

2. Create a ServiceAccount named `deployer` in `cicd-pipeline` with `automountServiceAccountToken: false`.

3. Create a Role named `deployer-role` that allows **only**:
   - `get`, `list`, `watch`, `create`, `update`, `patch` on `deployments` (apps/v1)
   - `get`, `list`, `watch`, `create`, `update`, `patch` on `services` (core)
   - `get`, `list` on `configmaps` and `secrets` (core)
   - No `delete` on any resource. No access to any other resource types.

4. Create a RoleBinding named `deployer-binding` binding the Role to the ServiceAccount.

5. Create a **ClusterRole** named `deployer-node-reader` that allows only `get` and `list` on `nodes`, and bind it to the `deployer` ServiceAccount with a **ClusterRoleBinding** named `deployer-node-reader-binding`.

6. Verify using `kubectl auth can-i` that:
   - `deployer` CAN create deployments in `cicd-pipeline`
   - `deployer` CANNOT delete secrets in `cicd-pipeline`
   - `deployer` CAN list nodes cluster-wide

---

### Task 4 — CIS Benchmark Remediation (4%)

| Field   | Value                                     |
| ------- | ----------------------------------------- |
| Context | `kubectl config use-context controlplane` |
| Node    | `ssh controlplane`                        |

`kube-bench` has been run on the `controlplane` node and found the following failures. Fix each one:

1. **1.2.16**: The `--audit-log-path` argument is not set on the API server. Set it to `/var/log/kubernetes/apiserver-audit.log`.

2. **1.2.17**: The `--audit-log-maxage` argument is not set. Set it to `30`.

3. **1.2.18**: The `--audit-log-maxbackup` argument is not set. Set it to `10`.

4. **1.2.19**: The `--audit-log-maxsize` argument is not set. Set it to `100`.

5. **1.3.2**: The `--profiling` argument on the controller-manager is not set to `false`. Fix it.

6. **1.4.1**: The `--profiling` argument on the scheduler is not set to `false`. Fix it.

Ensure the API server, controller-manager, and scheduler all restart successfully after changes.

---

### Task 5 — AppArmor Profile Enforcement (8%)

| Field     | Value                                     |
| --------- | ----------------------------------------- |
| Context   | `kubectl config use-context controlplane` |
| Node      | `ssh worker-1`                            |
| Namespace | `apparmor-test`                           |

1. SSH to `worker-1` and create an AppArmor profile at `/etc/apparmor.d/restricted-container` with the following rules:
   - Deny all file writes except to `/tmp/**` and `/var/log/**`
   - Deny all network raw access
   - Deny mount operations
   - Allow read access to all files
   - Allow network TCP and UDP connections
   - The profile must be named `restricted-container`

2. Load the profile and verify it is in **enforce** mode.

3. Back on the controlplane, create a namespace `apparmor-test`.

4. Create a Pod named `secured-app` in `apparmor-test` that:
   - Uses image `nginx:1.25-alpine`
   - Runs on `worker-1` (use `nodeSelector` with `kubernetes.io/hostname: worker-1`)
   - Applies the `restricted-container` AppArmor profile to the container named `web`
   - Sets `runAsNonRoot: true`, `runAsUser: 1000`, `readOnlyRootFilesystem: false`
   - Drops all capabilities except `NET_BIND_SERVICE`

5. Verify the Pod is running and the AppArmor profile is active by checking `/proc/1/attr/current` inside the container.

---

### Task 6 — Full Encryption at Rest Configuration (7%)

| Field     | Value                                     |
| --------- | ----------------------------------------- |
| Context   | `kubectl config use-context controlplane` |
| Node      | `ssh controlplane`                        |
| Namespace | `secret-store`                            |

Configure encryption at rest for Secrets in etcd:

1. Create an `EncryptionConfiguration` at `/etc/kubernetes/enc/encryption-config.yaml` with:
   - Provider: `aescbc` as the first provider
   - A secret key named `encryption-key-1` with a 32-byte base64-encoded value (generate one)
   - `identity` as the second (fallback) provider
   - Resource: `secrets`

2. Modify the kube-apiserver manifest to:
   - Add the `--encryption-provider-config` flag pointing to your config
   - Mount `/etc/kubernetes/enc/` into the API server pod at the same path

3. Wait for the API server to restart.

4. Create the namespace `secret-store` and a Secret named `test-encryption` in it with data `key=TopSecretValue2025`.

5. Verify the Secret is encrypted in etcd by reading it directly from etcd using `etcdctl` — the value should NOT be readable as plain text.

6. Show how to read the Secret normally via `kubectl` to prove decryption works.

---

### Task 7 — Pod Security Admission (Namespace-Level Enforcement) (6%)

| Field      | Value                                     |
| ---------- | ----------------------------------------- |
| Context    | `kubectl config use-context controlplane` |
| Namespaces | `psa-restricted`, `psa-baseline`          |

1. Create a namespace `psa-restricted` with the following Pod Security Admission labels:
   - **Enforce**: `restricted` (latest version)
   - **Warn**: `restricted` (latest version)
   - **Audit**: `restricted` (latest version)

2. Create a namespace `psa-baseline` with:
   - **Enforce**: `baseline` (latest version)
   - **Warn**: `restricted` (latest version)
   - **Audit**: `restricted` (latest version)

3. In `psa-restricted`, attempt to create a Pod named `violation-test` using image `nginx:1.25` that runs as root (`runAsUser: 0`) and is privileged (`privileged: true`). **This must be rejected.** Save the error output to `/root/psa-restricted-error.txt`.

4. In `psa-baseline`, create a Pod named `baseline-app` using image `nginx:1.25-alpine` that:
   - Runs as non-root (`runAsNonRoot: true`, `runAsUser: 65534`)
   - Drops `ALL` capabilities
   - Sets `allowPrivilegeEscalation: false`
   - Sets `seccompProfile` to `RuntimeDefault`
   - This pod must run successfully (it should pass baseline enforcement and only warn on restricted)

5. Save any warnings generated for the `baseline-app` Pod to `/root/psa-baseline-warnings.txt`.

---

### Task 8 — Secrets Management and RBAC Lockdown (6%)

| Field     | Value                                     |
| --------- | ----------------------------------------- |
| Context   | `kubectl config use-context controlplane` |
| Namespace | `payments`                                |

1. Create namespace `payments`.

2. Create a Secret named `payment-gateway-creds` of type `Opaque` with:
   - `api_key=<KEY>`
   - `api_secret=<SECRET>`

3. Create a ServiceAccount `payment-processor` in the `payments` namespace.

4. Create a Role `secret-reader` that allows only `get` on the specific Secret `payment-gateway-creds` (use `resourceNames` field).

5. Bind the role to the `payment-processor` ServiceAccount.

6. Create a Pod named `payment-worker` in `payments` that:
   - Uses the `payment-processor` ServiceAccount
   - Mounts the Secret as a volume at `/etc/payment-creds` with `readOnly: true` and `defaultMode: 0400`
   - Uses image `busybox:1.36` with command `["sleep", "3600"]`
   - Has `automountServiceAccountToken: false`
   - Runs as non-root user `1000`

7. Verify the SA can `get` the `payment-gateway-creds` secret but NOT `list` secrets in the namespace.

---

### Task 9 — Trivy Multi-Image Vulnerability Scanning (6%)

| Field     | Value                                     |
| --------- | ----------------------------------------- |
| Context   | `kubectl config use-context controlplane` |
| Namespace | `production`                              |

The `production` namespace has several running Deployments. Scan and remediate:

1. List all unique container images used across all Pods in the `production` namespace. Save this list to `/root/production-images.txt`.

2. Using `trivy`, scan each image for `HIGH` and `CRITICAL` vulnerabilities. Save the full scan results to `/root/trivy-scan-results.txt`.

3. Identify which images have **CRITICAL** vulnerabilities and write the image names (one per line) to `/root/critical-images.txt`.

4. For any Deployment using an image with CRITICAL vulnerabilities, update it to use the patched version:
   - `nginx:1.19` should be updated to `nginx:1.25-alpine`
   - `redis:6.0` should be updated to `redis:7.2-alpine`
   - `node:16` should be updated to `node:20-slim`
   - `python:3.8` should be updated to `python:3.12-slim`

5. Re-scan the updated images and confirm no CRITICAL vulnerabilities remain. Save proof to `/root/trivy-rescan-results.txt`.

---

### Task 10 — Static Analysis with Kubescape and Remediation (7%)

| Field     | Value                                     |
| --------- | ----------------------------------------- |
| Context   | `kubectl config use-context controlplane` |
| Namespace | `webapp`                                  |

1. A Deployment manifest exists at `/root/webapp-deployment.yaml`. Scan it using `kubescape` with the NSA framework. Save the output to `/root/kubescape-results.txt`.

2. Based on the scan results, create a **fixed** version of the manifest at `/root/webapp-deployment-fixed.yaml` that addresses all security findings. At minimum, ensure:
   - All containers run as non-root
   - All containers drop all capabilities
   - `allowPrivilegeEscalation` is set to `false`
   - A `seccompProfile` of type `RuntimeDefault` is applied
   - Resource limits (CPU and memory) are set
   - `readOnlyRootFilesystem` is `true`
   - `automountServiceAccountToken` is `false`
   - Image uses a specific tag (not `latest`)

3. Apply the fixed manifest to the `webapp` namespace.

4. Rescan the running deployment using `kubescape` and save the improved results to `/root/kubescape-results-fixed.txt`.

---

### Task 11 — Image Signing Verification with Cosign (6%)

| Field   | Value                                     |
| ------- | ----------------------------------------- |
| Context | `kubectl config use-context controlplane` |

1. A container image `registry.internal:5000/app-server:v2.1.0` exists in the internal registry.

2. Verify whether this image has been signed using `cosign`. Save the verification output to `/root/cosign-verify-output.txt`.

3. The public key for verification is at `/root/cosign/cosign.pub`.

4. If the image is NOT signed, sign it using the private key at `/root/cosign/cosign.key` (password is in `/root/cosign/password.txt`).

5. Create an OPA/Gatekeeper `ConstraintTemplate` named `k8simagessigned` and a `Constraint` named `require-signed-images` that:
   - Applies to all Pods in namespaces labeled `enforce-signing=true`
   - Rejects Pods whose images are not from `registry.internal:5000/`
   - Save the template to `/root/cosign/constraint-template.yaml`
   - Save the constraint to `/root/cosign/constraint.yaml`
   - Apply both resources

---

### Task 12 — Full Audit Logging Pipeline (7%)

| Field   | Value                                     |
| ------- | ----------------------------------------- |
| Context | `kubectl config use-context controlplane` |
| Node    | `ssh controlplane`                        |

Configure comprehensive API server audit logging:

1. Create an audit policy at `/etc/kubernetes/audit/audit-policy.yaml` with the following rules (in order):
   - **Do not log** requests to the `/healthz*`, `/readyz*`, or `/livez*` endpoints
   - **Do not log** watch requests by `system:kube-proxy`
   - Log **Metadata** level for all requests to `secrets`, `configmaps`, and `tokenreviews`
   - Log **RequestResponse** level for all `create`, `update`, `patch`, `delete` operations on `deployments`, `statefulsets`, `daemonsets` (apps group)
   - Log **Request** level for all operations in the `rbac.authorization.k8s.io` group
   - Log **Metadata** level for everything else as a catch-all

2. Configure the kube-apiserver to use this policy:
   - `--audit-policy-file=/etc/kubernetes/audit/audit-policy.yaml`
   - `--audit-log-path=/var/log/kubernetes/audit/audit.log`
   - `--audit-log-maxage=7`
   - `--audit-log-maxbackup=5`
   - `--audit-log-maxsize=200`
   - Mount the audit policy directory and the audit log directory into the API server pod

3. Wait for the API server to restart.

4. Create a Secret named `audit-test-secret` in the `default` namespace to generate an audit event.

5. Query the audit log to find the event for the Secret creation and save the matching log line(s) to `/root/audit-secret-event.txt`.

---

### Task 13 — Falco Custom Rules for Crypto Mining Detection (7%)

| Field   | Value                                     |
| ------- | ----------------------------------------- |
| Context | `kubectl config use-context controlplane` |
| Node    | `ssh controlplane`                        |

Create advanced Falco rules to detect crypto mining and suspicious container behavior:

1. Create a Falco rules file at `/etc/falco/rules.d/crypto-mining.yaml` with the following rules:

   **Rule 1** — `Detect Crypto Mining Process`:
   - Trigger when any process with names matching `xmrig`, `minerd`, `cpuminer`, `stratum`, or `cryptonight` is spawned inside a container
   - Priority: `CRITICAL`
   - Output must include: timestamp, container ID, container name, process name, process command line, user, Pod name, namespace
   - Tags: `crypto`, `mining`, `mitre_execution`

   **Rule 2** — `Detect Connection to Mining Pool`:
   - Trigger when an outbound connection is made from a container to known mining pool ports: `3333`, `4444`, `5555`, `8333`, `8888`, `9999`, `14433`, `14444`
   - Priority: `WARNING`
   - Output must include: timestamp, container name, destination IP, destination port, process name, Pod name, namespace
   - Tags: `crypto`, `network`, `mitre_command_and_control`

   **Rule 3** — `Detect Suspicious Binary Download in Container`:
   - Trigger when `curl`, `wget`, or `fetch` is executed inside a container and the command line contains `.sh`, `.bin`, `.elf`, or `pastebin`
   - Priority: `WARNING`
   - Output must include: timestamp, container name, process name, full command line, user, Pod name, namespace
   - Tags: `supply_chain`, `download`, `mitre_execution`

2. Validate the Falco rules file syntax.

3. Restart the Falco service and confirm it loads without errors.

4. Save the Falco service status to `/root/falco-status.txt`.

---

### Task 14 — Incident Response: Compromised Pod Investigation (6%)

| Field     | Value                                     |
| --------- | ----------------------------------------- |
| Context   | `kubectl config use-context controlplane` |
| Namespace | `compromised`                             |

A Pod named `web-frontend-7d8f9c6b4-x2k9p` in the `compromised` namespace has been flagged by Falco for suspicious activity. Investigate and respond:

1. **Identify** the running processes inside the compromised Pod. Save the output of `ps aux` from inside the Pod to `/root/incident/compromised-processes.txt`.

2. **Check** the network connections from the Pod. Save the output of `netstat -tunap` or `ss -tunap` from inside the Pod to `/root/incident/compromised-network.txt`.

3. **Examine** the filesystem. Check for any recently modified or suspicious files in `/tmp`, `/dev/shm`, and `/var/tmp`. Save findings to `/root/incident/compromised-filesystem.txt`.

4. **Isolate** the Pod by creating a NetworkPolicy named `isolate-compromised` that:
   - Selects the compromised Pod by its labels
   - Denies ALL ingress and ALL egress traffic (completely network-isolate the Pod)

5. **Collect** the Pod's YAML manifest and save it to `/root/incident/compromised-pod-manifest.yaml`.

6. **Document** the incident by writing a summary to `/root/incident/incident-report.txt` containing:
   - The Pod name and namespace
   - The node the Pod is running on
   - The container image used
   - What suspicious indicators were found
   - What containment action was taken

---

### Task 15 — Seccomp Profile and Security Context Hardening (4%)

| Field     | Value                                     |
| --------- | ----------------------------------------- |
| Context   | `kubectl config use-context controlplane` |
| Node      | `ssh worker-2`                            |
| Namespace | `secure-workloads`                        |

1. On `worker-2`, create a custom seccomp profile at `/var/lib/kubelet/seccomp/profiles/strict-profile.json` that:
   - Sets `defaultAction` to `SCMP_ACT_ERRNO`
   - Allows only these syscalls: `accept`, `accept4`, `access`, `arch_prctl`, `bind`, `brk`, `capget`, `capset`, `chdir`, `clone`, `close`, `connect`, `dup`, `dup2`, `dup3`, `epoll_create`, `epoll_create1`, `epoll_ctl`, `epoll_wait`, `execve`, `exit`, `exit_group`, `fcntl`, `fstat`, `futex`, `getcwd`, `getdents64`, `getegid`, `geteuid`, `getgid`, `getpid`, `getppid`, `getuid`, `ioctl`, `listen`, `lseek`, `mmap`, `mprotect`, `munmap`, `nanosleep`, `newfstatat`, `openat`, `pipe`, `pipe2`, `poll`, `prctl`, `pread64`, `pwrite64`, `read`, `recvfrom`, `recvmsg`, `rt_sigaction`, `rt_sigprocmask`, `rt_sigreturn`, `select`, `sendmsg`, `sendto`, `set_robust_list`, `set_tid_address`, `setsockopt`, `sigaltstack`, `socket`, `stat`, `uname`, `write`

2. Create the namespace `secure-workloads`.

3. Create a Pod named `hardened-pod` in `secure-workloads`:
   - Image: `busybox:1.36`
   - Command: `["sh", "-c", "echo Hardened && sleep 3600"]`
   - Runs on `worker-2` (`nodeSelector`)
   - Uses the custom seccomp profile via `localhostProfile` pointing to `profiles/strict-profile.json`
   - Security context: `runAsNonRoot: true`, `runAsUser: 65534`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`
   - Drop `ALL` capabilities

4. Verify the Pod is running successfully.

---

### Task 16 — Cilium Network Policy with L7 Filtering (4%)

| Field     | Value                                     |
| --------- | ----------------------------------------- |
| Context   | `kubectl config use-context controlplane` |
| Namespace | `api-gateway`                             |

The cluster uses Cilium as the CNI. Create Cilium-specific network policies:

1. Create the namespace `api-gateway`.

2. Create a `CiliumNetworkPolicy` named `api-l7-policy` in `api-gateway` that applies to Pods labeled `app=api-server` and:
   - Allows ingress HTTP traffic only on port `8080` with these L7 rules:
     - `GET` requests to paths `/api/v1/health` and `/api/v1/status` are allowed from **any** source
     - `POST` requests to path `/api/v1/data` are allowed only from Pods labeled `role=writer`
     - `DELETE` requests are **not** allowed from any source
   - Allows egress to `kube-dns` on UDP port `53`
   - Allows egress to Pods labeled `app=backend-db` on TCP port `5432`
   - Denies all other ingress and egress

3. Apply the policy and verify it is active using `cilium` CLI or `kubectl get ciliumnetworkpolicies`.

---

## Summary Table

| Task | Domain                       | Weight   | Topic                             |
| ---- | ---------------------------- | -------- | --------------------------------- |
| 1    | Cluster Setup                | 8%       | Multi-tier NetworkPolicy          |
| 2    | Cluster Setup                | 9%       | ImagePolicyWebhook setup          |
| 3    | Cluster Hardening            | 7%       | RBAC least-privilege              |
| 4    | Cluster Hardening            | 4%       | CIS benchmark remediation         |
| 5    | System Hardening             | 8%       | AppArmor profile enforcement      |
| 6    | Microservice Vulnerabilities | 7%       | Encryption at rest                |
| 7    | Microservice Vulnerabilities | 6%       | Pod Security Admission            |
| 8    | Microservice Vulnerabilities | 6%       | Secrets + RBAC lockdown           |
| 9    | Supply Chain Security        | 6%       | Trivy multi-image scanning        |
| 10   | Supply Chain Security        | 7%       | Kubescape static analysis         |
| 11   | Supply Chain Security        | 6%       | Cosign image signing + Gatekeeper |
| 12   | Runtime Security             | 7%       | Full audit logging pipeline       |
| 13   | Runtime Security             | 7%       | Falco crypto mining rules         |
| 14   | Runtime Security             | 6%       | Incident response                 |
| 15   | System Hardening             | 4%       | Seccomp profile hardening         |
| 16   | Cluster Setup                | 4%       | Cilium L7 network policy          |
|      |                              | **100%** |                                   |

---

## Answer Key

---

### Answer 1 — Complex Multi-Tier NetworkPolicy

```mermaid
graph LR
    Internet((Internet)) -->|port 8080| FE[Frontend<br/>tier=frontend]
    FE -->|port 3000| API[API<br/>tier=api]
    API -->|port 5432| DB[Database<br/>tier=db]
    FE -.->|UDP 53| DNS[kube-dns]
    API -.->|UDP 53| DNS
    DB -.-x|No Egress| Blocked((Blocked))

    style DB fill:#f66,stroke:#333
    style FE fill:#6f6,stroke:#333
    style API fill:#66f,stroke:#333,color:#fff
```

**Step 1: Default deny all**

```yaml
# default-deny.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: ecommerce
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

```bash
kubectl apply -f default-deny.yaml
```

**Step 2: Frontend policy**

```yaml
# frontend-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: frontend-policy
  namespace: ecommerce
spec:
  podSelector:
    matchLabels:
      tier: frontend
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from: [] # from any source
      ports:
        - protocol: TCP
          port: 8080
  egress:
    - to:
        - podSelector:
            matchLabels:
              tier: api
      ports:
        - protocol: TCP
          port: 3000
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53
```

```bash
kubectl apply -f frontend-policy.yaml
```

**Step 3: API policy**

```yaml
# api-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-policy
  namespace: ecommerce
spec:
  podSelector:
    matchLabels:
      tier: api
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              tier: frontend
      ports:
        - protocol: TCP
          port: 3000
  egress:
    - to:
        - podSelector:
            matchLabels:
              tier: db
      ports:
        - protocol: TCP
          port: 5432
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53
```

```bash
kubectl apply -f api-policy.yaml
```

**Step 4: Database policy (no egress)**

```yaml
# db-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
  namespace: ecommerce
spec:
  podSelector:
    matchLabels:
      tier: db
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              tier: api
      ports:
        - protocol: TCP
          port: 5432
  # No egress rules = all egress denied (since Egress is listed in policyTypes)
```

```bash
kubectl apply -f db-policy.yaml
```

**Verification:**

```bash
# Verify all policies are created
kubectl get networkpolicies -n ecommerce

# Test: Frontend can reach API (from a frontend pod)
kubectl exec -n ecommerce <frontend-pod> -- wget -qO- --timeout=3 http://<api-pod-ip>:3000

# Test: Database cannot reach anything
kubectl exec -n ecommerce <db-pod> -- wget -qO- --timeout=3 http://1.1.1.1 # should fail
```

---

### Answer 2 — ImagePolicyWebhook Admission Controller

```mermaid
sequenceDiagram
    participant User
    participant APIServer
    participant Webhook as ImagePolicyWebhook<br/>(image-bouncer)
    User->>APIServer: Create Pod (image: nginx:latest)
    APIServer->>Webhook: ImageReview request
    Webhook-->>APIServer: Deny (untrusted image)
    APIServer-->>User: 403 Forbidden
```

**Step 1: Create the admission configuration**

```bash
ssh controlplane
mkdir -p /etc/kubernetes/admission
```

```yaml
# /etc/kubernetes/admission/admission-config.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AdmissionConfiguration
plugins:
  - name: ImagePolicyWebhook
    configuration:
      imagePolicy:
        kubeConfigFile: /etc/kubernetes/admission/image-policy-webhook.kubeconfig
        allowTTL: 50
        denyTTL: 50
        retryBackoff: 500
        defaultAllow: false
```

**Step 2: Create the kubeconfig for the webhook**

```yaml
# /etc/kubernetes/admission/image-policy-webhook.kubeconfig
apiVersion: v1
kind: Config
clusters:
  - name: image-bouncer
    cluster:
      certificate-authority: /etc/kubernetes/pki/ca.crt
      server: https://image-bouncer.default.svc:8443/image_policy
contexts:
  - name: image-bouncer
    context:
      cluster: image-bouncer
      user: apiserver
current-context: image-bouncer
users:
  - name: apiserver
    user:
      client-certificate: /etc/kubernetes/pki/apiserver.crt
      client-key: /etc/kubernetes/pki/apiserver-key.pem
```

**Step 3: Edit the kube-apiserver manifest**

```bash
vi /etc/kubernetes/manifests/kube-apiserver.yaml
```

Add to the command section (modify existing `--enable-admission-plugins` flag):

```yaml
- --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook
- --admission-control-config-file=/etc/kubernetes/admission/admission-config.yaml
```

Add the volume mount to the apiserver container:

```yaml
volumeMounts:
  - name: admission-config
    mountPath: /etc/kubernetes/admission
    readOnly: true
```

Add the volume to the Pod spec:

```yaml
volumes:
  - name: admission-config
    hostPath:
      path: /etc/kubernetes/admission
      type: DirectoryOrCreate
```

**Step 4: Wait and verify**

```bash
# Wait for API server to restart
watch crictl ps | grep kube-apiserver

# Test: Try to create a pod with nginx:latest (should be denied)
kubectl run test-nginx --image=docker.io/library/nginx:latest
# Expected: Error from server (Forbidden): ...image policy webhook denied the request...
```

---

### Answer 3 — RBAC Least-Privilege for CI/CD ServiceAccount

```mermaid
graph TD
    SA[ServiceAccount<br/>deployer] -->|RoleBinding| R[Role<br/>deployer-role]
    SA -->|ClusterRoleBinding| CR[ClusterRole<br/>deployer-node-reader]
    R -->|Allows| D[Deployments: get/list/watch/create/update/patch]
    R -->|Allows| S[Services: get/list/watch/create/update/patch]
    R -->|Allows| CM[ConfigMaps: get/list]
    R -->|Allows| SEC[Secrets: get/list]
    CR -->|Allows| N[Nodes: get/list]
    R -.-x|Denies| DEL((delete anything))

    style DEL fill:#f66,stroke:#333
```

**Step 1: Create namespace and ServiceAccount**

```bash
kubectl create namespace cicd-pipeline
```

```yaml
# deployer-sa.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: deployer
  namespace: cicd-pipeline
automountServiceAccountToken: false
```

```bash
kubectl apply -f deployer-sa.yaml
```

**Step 2: Create the Role**

```yaml
# deployer-role.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployer-role
  namespace: cicd-pipeline
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["services"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["configmaps", "secrets"]
    verbs: ["get", "list"]
```

```bash
kubectl apply -f deployer-role.yaml
```

**Step 3: Create the RoleBinding**

```yaml
# deployer-binding.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: deployer-binding
  namespace: cicd-pipeline
subjects:
  - kind: ServiceAccount
    name: deployer
    namespace: cicd-pipeline
roleRef:
  kind: Role
  name: deployer-role
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f deployer-binding.yaml
```

**Step 4: Create ClusterRole and ClusterRoleBinding for node access**

```yaml
# deployer-node-reader.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: deployer-node-reader
rules:
  - apiGroups: [""]
    resources: ["nodes"]
    verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: deployer-node-reader-binding
subjects:
  - kind: ServiceAccount
    name: deployer
    namespace: cicd-pipeline
roleRef:
  kind: ClusterRole
  name: deployer-node-reader
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f deployer-node-reader.yaml
```

**Step 5: Verification**

```bash
# Can create deployments
kubectl auth can-i create deployments -n cicd-pipeline \
  --as=system:serviceaccount:cicd-pipeline:deployer
# Expected: yes

# Cannot delete secrets
kubectl auth can-i delete secrets -n cicd-pipeline \
  --as=system:serviceaccount:cicd-pipeline:deployer
# Expected: no

# Can list nodes
kubectl auth can-i list nodes \
  --as=system:serviceaccount:cicd-pipeline:deployer
# Expected: yes

# Cannot delete deployments
kubectl auth can-i delete deployments -n cicd-pipeline \
  --as=system:serviceaccount:cicd-pipeline:deployer
# Expected: no
```

---

### Answer 4 — CIS Benchmark Remediation

**Step 1: Fix API server audit log settings**

```bash
ssh controlplane
vi /etc/kubernetes/manifests/kube-apiserver.yaml
```

Add these flags to the kube-apiserver command:

```yaml
- --audit-log-path=/var/log/kubernetes/apiserver-audit.log
- --audit-log-maxage=30
- --audit-log-maxbackup=10
- --audit-log-maxsize=100
```

Add a volume mount for the log directory:

```yaml
volumeMounts:
  - name: audit-log
    mountPath: /var/log/kubernetes
    readOnly: false
```

Add the volume:

```yaml
volumes:
  - name: audit-log
    hostPath:
      path: /var/log/kubernetes
      type: DirectoryOrCreate
```

**Step 2: Fix controller-manager profiling**

```bash
vi /etc/kubernetes/manifests/kube-controller-manager.yaml
```

Add to the command:

```yaml
- --profiling=false
```

**Step 3: Fix scheduler profiling**

```bash
vi /etc/kubernetes/manifests/kube-scheduler.yaml
```

Add to the command:

```yaml
- --profiling=false
```

**Step 4: Verify all components restart**

```bash
# Create the log directory if it doesn't exist
mkdir -p /var/log/kubernetes

# Watch for all components to restart
watch crictl ps

# Or check component health
kubectl get componentstatuses 2>/dev/null
kubectl get pods -n kube-system | grep -E "apiserver|controller|scheduler"
```

---

### Answer 5 — AppArmor Profile Enforcement

**Step 1: Create the AppArmor profile on worker-1**

```bash
ssh worker-1
```

```bash
cat > /etc/apparmor.d/restricted-container << 'EOF'
#include <tunables/global>

profile restricted-container flags=(attach_disconnected,mediate_deleted) {
  #include <abstractions/base>

  # Allow read access to all files
  file,

  # Deny all file writes except to /tmp and /var/log
  deny /** w,
  /tmp/** rw,
  /var/log/** rw,

  # Allow network TCP and UDP
  network tcp,
  network udp,

  # Deny raw network access
  deny network raw,

  # Deny mount
  deny mount,
}
EOF
```

**Step 2: Load and verify the profile**

```bash
apparmor_parser -r /etc/apparmor.d/restricted-container
aa-status | grep restricted-container
# Should appear under "enforce" mode
exit
```

**Step 3: Create namespace and Pod**

```bash
kubectl create namespace apparmor-test
```

```yaml
# secured-app.yaml
apiVersion: v1
kind: Pod
metadata:
  name: secured-app
  namespace: apparmor-test
  annotations:
    container.apparmor.security.beta.kubernetes.io/web: localhost/restricted-container
spec:
  nodeSelector:
    kubernetes.io/hostname: worker-1
  containers:
    - name: web
      image: nginx:1.25-alpine
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        readOnlyRootFilesystem: false
        capabilities:
          drop:
            - ALL
          add:
            - NET_BIND_SERVICE
```

> **Note:** On Kubernetes v1.30+, AppArmor can be set via `securityContext.appArmorProfile` instead of annotations:
>
> ```yaml
> securityContext:
>   appArmorProfile:
>     type: Localhost
>     localhostProfile: restricted-container
> ```

```bash
kubectl apply -f secured-app.yaml
```

**Step 4: Verify**

```bash
# Check pod is running
kubectl get pod -n apparmor-test secured-app

# Check AppArmor profile is active
kubectl exec -n apparmor-test secured-app -- cat /proc/1/attr/current
# Expected output: restricted-container (enforce)
```

---

### Answer 6 — Full Encryption at Rest Configuration

```mermaid
flowchart LR
    kubectl -->|"kubectl create secret"| APIServer
    APIServer -->|"Encrypt with aescbc"| etcd[(etcd)]
    APIServer -->|"Decrypt with aescbc"| kubectl2[kubectl get secret]

    subgraph EncryptionConfig
        aescbc["aescbc<br/>(primary)"]
        identity["identity<br/>(fallback)"]
    end

    APIServer --> EncryptionConfig
```

**Step 1: Generate a 32-byte key and create the config**

```bash
ssh controlplane
mkdir -p /etc/kubernetes/enc

# Generate a 32-byte base64-encoded key
ENCRYPTION_KEY=$(head -c 32 /dev/urandom | base64)

cat > /etc/kubernetes/enc/encryption-config.yaml << EOF
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources:
  - secrets
  providers:
  - aescbc:
      keys:
      - name: encryption-key-1
        secret: ${ENCRYPTION_KEY}
  - identity: {}
EOF
```

**Step 2: Modify the API server manifest**

```bash
vi /etc/kubernetes/manifests/kube-apiserver.yaml
```

Add the flag:

```yaml
- --encryption-provider-config=/etc/kubernetes/enc/encryption-config.yaml
```

Add the volume mount:

```yaml
volumeMounts:
  - name: enc-config
    mountPath: /etc/kubernetes/enc
    readOnly: true
```

Add the volume:

```yaml
volumes:
  - name: enc-config
    hostPath:
      path: /etc/kubernetes/enc
      type: DirectoryOrCreate
```

**Step 3: Wait for restart**

```bash
watch crictl ps | grep kube-apiserver
# Wait until the container is running and stable
```

**Step 4: Create a test secret**

```bash
kubectl create namespace secret-store
kubectl create secret generic test-encryption -n secret-store \
  --from-literal=key=TopSecretValue2025
```

**Step 5: Verify encryption in etcd**

```bash
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/secret-store/test-encryption | hexdump -C

# The output should show "k8s:enc:aescbc:v1:encryption-key-1" prefix
# followed by encrypted (non-readable) data — NOT plain text "TopSecretValue2025"
```

**Step 6: Verify decryption via kubectl**

```bash
kubectl get secret test-encryption -n secret-store -o jsonpath='{.data.key}' | base64 -d
# Expected output: TopSecretValue2025
```

---

### Answer 7 — Pod Security Admission (Namespace-Level Enforcement)

```mermaid
graph TB
    subgraph "psa-restricted namespace"
        direction TB
        R_ENF["Enforce: restricted"] --> R_WARN["Warn: restricted"] --> R_AUD["Audit: restricted"]
        R_ENF -.-x|REJECTED| VP[violation-test<br/>privileged + root]
    end

    subgraph "psa-baseline namespace"
        direction TB
        B_ENF["Enforce: baseline"] --> B_WARN["Warn: restricted"] --> B_AUD["Audit: restricted"]
        B_ENF -->|ALLOWED| BA[baseline-app<br/>non-root + hardened]
        B_WARN -.->|WARNING| WF[Warning output]
    end

    style VP fill:#f66,stroke:#333
    style BA fill:#6f6,stroke:#333
```

**Step 1: Create psa-restricted namespace**

```bash
kubectl create namespace psa-restricted
kubectl label namespace psa-restricted \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/warn-version=latest \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/audit-version=latest
```

**Step 2: Create psa-baseline namespace**

```bash
kubectl create namespace psa-baseline
kubectl label namespace psa-baseline \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/enforce-version=latest \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/warn-version=latest \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/audit-version=latest
```

**Step 3: Attempt restricted violation and save error**

```yaml
# violation-test.yaml
apiVersion: v1
kind: Pod
metadata:
  name: violation-test
  namespace: psa-restricted
spec:
  containers:
    - name: test
      image: nginx:1.25
      securityContext:
        runAsUser: 0
        privileged: true
```

```bash
kubectl apply -f violation-test.yaml 2>&1 | tee /root/psa-restricted-error.txt
# Expected: Error from server (Forbidden): ...violates PodSecurity "restricted:latest"...
```

**Step 4: Create compliant baseline pod**

```yaml
# baseline-app.yaml
apiVersion: v1
kind: Pod
metadata:
  name: baseline-app
  namespace: psa-baseline
spec:
  containers:
    - name: app
      image: nginx:1.25-alpine
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
        seccompProfile:
          type: RuntimeDefault
```

```bash
kubectl apply -f baseline-app.yaml 2>&1 | tee /root/psa-baseline-warnings.txt
# The pod should be created but with warnings about restricted level violations
# (e.g., missing readOnlyRootFilesystem if not set, etc.)
```

**Step 5: Verify**

```bash
kubectl get pod -n psa-restricted violation-test
# Should not exist (was rejected)

kubectl get pod -n psa-baseline baseline-app
# Should be Running
```

---

### Answer 8 — Secrets Management and RBAC Lockdown

**Step 1: Create namespace and secret**

```bash
kubectl create namespace payments

kubectl create secret generic payment-gateway-creds -n payments \
  --from-literal=api_key=<KEY> \
  --from-literal=api_secret=<SECRET>
```

**Step 2: Create ServiceAccount**

```bash
kubectl create serviceaccount payment-processor -n payments
```

**Step 3: Create Role with resourceNames restriction**

```yaml
# secret-reader.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: secret-reader
  namespace: payments
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["payment-gateway-creds"]
    verbs: ["get"]
```

```bash
kubectl apply -f secret-reader.yaml
```

**Step 4: Create RoleBinding**

```bash
kubectl create rolebinding secret-reader-binding \
  -n payments \
  --role=secret-reader \
  --serviceaccount=payments:payment-processor
```

**Step 5: Create the Pod**

```yaml
# payment-worker.yaml
apiVersion: v1
kind: Pod
metadata:
  name: payment-worker
  namespace: payments
spec:
  serviceAccountName: payment-processor
  automountServiceAccountToken: false
  containers:
    - name: worker
      image: busybox:1.36
      command: ["sleep", "3600"]
      securityContext:
        runAsUser: 1000
        runAsNonRoot: true
      volumeMounts:
        - name: payment-creds
          mountPath: /etc/payment-creds
          readOnly: true
  volumes:
    - name: payment-creds
      secret:
        secretName: payment-gateway-creds
        defaultMode: 0400
```

```bash
kubectl apply -f payment-worker.yaml
```

**Step 6: Verification**

```bash
# Can get the specific secret
kubectl auth can-i get secrets/payment-gateway-creds -n payments \
  --as=system:serviceaccount:payments:payment-processor
# Expected: yes

# Cannot list secrets
kubectl auth can-i list secrets -n payments \
  --as=system:serviceaccount:payments:payment-processor
# Expected: no

# Cannot get other secrets
kubectl auth can-i get secrets/other-secret -n payments \
  --as=system:serviceaccount:payments:payment-processor
# Expected: no

# Verify mount inside the pod
kubectl exec -n payments payment-worker -- ls -la /etc/payment-creds/
kubectl exec -n payments payment-worker -- cat /etc/payment-creds/api_key
```

---

### Answer 9 — Trivy Multi-Image Vulnerability Scanning

**Step 1: List all images**

```bash
kubectl get pods -n production -o jsonpath='{range .items[*]}{range .spec.containers[*]}{.image}{"\n"}{end}{end}' | sort -u > /root/production-images.txt

cat /root/production-images.txt
```

**Step 2: Scan each image**

```bash
# Clear/create the results file
> /root/trivy-scan-results.txt

# Scan each image
while IFS= read -r image; do
  echo "=== Scanning: ${image} ===" >> /root/trivy-scan-results.txt
  trivy image --severity HIGH,CRITICAL "${image}" >> /root/trivy-scan-results.txt 2>&1
  echo "" >> /root/trivy-scan-results.txt
done < /root/production-images.txt
```

**Step 3: Extract images with CRITICAL vulnerabilities**

```bash
# Find images with CRITICAL hits
> /root/critical-images.txt
current_image=""
while IFS= read -r line; do
  if [[ "$line" == "=== Scanning:"* ]]; then
    current_image=$(echo "$line" | sed 's/=== Scanning: \(.*\) ===/\1/')
  fi
  if echo "$line" | grep -q "CRITICAL"; then
    echo "$current_image" >> /root/critical-images.txt
  fi
done < /root/trivy-scan-results.txt

# Deduplicate
sort -u -o /root/critical-images.txt /root/critical-images.txt
cat /root/critical-images.txt
```

**Step 4: Update deployments with patched images**

```bash
# Update each deployment's image
# First identify which deployments use which images
kubectl get deployments -n production -o jsonpath='{range .items[*]}{.metadata.name}{"="}{range .spec.template.spec.containers[*]}{.image}{","}{end}{"\n"}{end}'

# Example updates (adjust deployment names based on actual output):
kubectl set image deployment/<deployment-name> <container-name>=nginx:1.25-alpine -n production
kubectl set image deployment/<deployment-name> <container-name>=redis:7.2-alpine -n production
kubectl set image deployment/<deployment-name> <container-name>=node:20-slim -n production
kubectl set image deployment/<deployment-name> <container-name>=python:3.12-slim -n production

# Wait for rollouts
kubectl rollout status deployment -n production --timeout=120s
```

**Step 5: Rescan updated images**

```bash
> /root/trivy-rescan-results.txt
for image in nginx:1.25-alpine redis:7.2-alpine node:20-slim python:3.12-slim; do
  echo "=== Scanning: ${image} ===" >> /root/trivy-rescan-results.txt
  trivy image --severity CRITICAL "${image}" >> /root/trivy-rescan-results.txt 2>&1
  echo "" >> /root/trivy-rescan-results.txt
done

# Verify no CRITICAL vulnerabilities
grep -c "CRITICAL" /root/trivy-rescan-results.txt
# Expected: 0 (or only in the header lines, not actual findings)
```

---

### Answer 10 — Static Analysis with Kubescape and Remediation

**Step 1: Scan the original manifest**

```bash
kubescape scan framework nsa /root/webapp-deployment.yaml \
  --format pretty-printer \
  --output /root/kubescape-results.txt
```

**Step 2: Create the fixed manifest**

```yaml
# /root/webapp-deployment-fixed.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: webapp
  labels:
    app: webapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: webapp
          image: nginx:1.25-alpine # Specific tag, not "latest"
          ports:
            - containerPort: 8080
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 200m
              memory: 256Mi
          volumeMounts:
            - name: tmp
              mountPath: /tmp
            - name: cache
              mountPath: /var/cache/nginx
            - name: run
              mountPath: /var/run
      volumes:
        - name: tmp
          emptyDir: {}
        - name: cache
          emptyDir: {}
        - name: run
          emptyDir: {}
```

**Step 3: Apply the fixed manifest**

```bash
kubectl create namespace webapp --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f /root/webapp-deployment-fixed.yaml
kubectl rollout status deployment webapp -n webapp
```

**Step 4: Rescan**

```bash
kubescape scan framework nsa deployment/webapp -n webapp \
  --format pretty-printer \
  --output /root/kubescape-results-fixed.txt

# Compare scores — the fixed version should have a significantly higher score
```

---

### Answer 11 — Image Signing Verification with Cosign

**Step 1: Verify the image**

```bash
cosign verify --key /root/cosign/cosign.pub \
  registry.internal:5000/app-server:v2.1.0 2>&1 | tee /root/cosign-verify-output.txt
```

**Step 2: Sign if not already signed**

```bash
# If verification failed (no signature found):
export COSIGN_PASSWORD=$(cat /root/cosign/password.txt)

cosign sign --key /root/cosign/cosign.key \
  registry.internal:5000/app-server:v2.1.0

# Verify again
cosign verify --key /root/cosign/cosign.pub \
  registry.internal:5000/app-server:v2.1.0
```

**Step 3: Create the OPA Gatekeeper ConstraintTemplate**

```yaml
# /root/cosign/constraint-template.yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: k8simagessigned
spec:
  crd:
    spec:
      names:
        kind: K8sImagesSigned
      validation:
        openAPIV3Schema:
          type: object
          properties:
            allowedRegistries:
              type: array
              items:
                type: string
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8simagessigned

        violation[{"msg": msg}] {
          container := input.review.object.spec.containers[_]
          not startswith(container.image, input.parameters.allowedRegistries[_])
          msg := sprintf("Container image '%v' is not from an allowed registry. Allowed: %v", [container.image, input.parameters.allowedRegistries])
        }

        violation[{"msg": msg}] {
          container := input.review.object.spec.initContainers[_]
          not startswith(container.image, input.parameters.allowedRegistries[_])
          msg := sprintf("Init container image '%v' is not from an allowed registry. Allowed: %v", [container.image, input.parameters.allowedRegistries])
        }
```

**Step 4: Create the Constraint**

```yaml
# /root/cosign/constraint.yaml
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sImagesSigned
metadata:
  name: require-signed-images
spec:
  match:
    kinds:
      - apiGroups: [""]
        kinds: ["Pod"]
    namespaceSelector:
      matchLabels:
        enforce-signing: "true"
  parameters:
    allowedRegistries:
      - "registry.internal:5000/"
```

**Step 5: Apply**

```bash
kubectl apply -f /root/cosign/constraint-template.yaml

# Wait for the template to be ready
sleep 5
kubectl get constrainttemplate k8simagessigned

kubectl apply -f /root/cosign/constraint.yaml
kubectl get k8simagessigned require-signed-images
```

**Verification:**

```bash
# Label a test namespace
kubectl create namespace signing-test
kubectl label namespace signing-test enforce-signing=true

# This should be DENIED (image from docker.io)
kubectl run test --image=nginx:latest -n signing-test
# Expected: admission webhook denied the request

# This should be ALLOWED (image from internal registry)
kubectl run test --image=registry.internal:5000/app-server:v2.1.0 -n signing-test
# Expected: pod created
```

---

### Answer 12 — Full Audit Logging Pipeline

```mermaid
flowchart TB
    subgraph "Audit Policy Rules (Priority Order)"
        R1["1. None: /healthz, /readyz, /livez"]
        R2["2. None: watch by system:kube-proxy"]
        R3["3. Metadata: secrets, configmaps, tokenreviews"]
        R4["4. RequestResponse: CUD on deployments, statefulsets, daemonsets"]
        R5["5. Request: all RBAC operations"]
        R6["6. Metadata: catch-all"]
    end

    R1 --> R2 --> R3 --> R4 --> R5 --> R6

    API[API Server] -->|writes| LOG["/var/log/kubernetes/audit/audit.log"]
```

**Step 1: Create the audit policy**

```bash
ssh controlplane
mkdir -p /etc/kubernetes/audit
mkdir -p /var/log/kubernetes/audit
```

```yaml
# /etc/kubernetes/audit/audit-policy.yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  # 1. Do not log health check endpoints
  - level: None
    nonResourceURLs:
      - "/healthz*"
      - "/readyz*"
      - "/livez*"

  # 2. Do not log watch requests by system:kube-proxy
  - level: None
    users: ["system:kube-proxy"]
    verbs: ["watch"]

  # 3. Metadata for secrets, configmaps, and tokenreviews
  - level: Metadata
    resources:
      - group: ""
        resources: ["secrets", "configmaps"]
      - group: "authentication.k8s.io"
        resources: ["tokenreviews"]

  # 4. RequestResponse for CUD on apps resources
  - level: RequestResponse
    resources:
      - group: "apps"
        resources: ["deployments", "statefulsets", "daemonsets"]
    verbs: ["create", "update", "patch", "delete"]

  # 5. Request level for all RBAC operations
  - level: Request
    resources:
      - group: "rbac.authorization.k8s.io"

  # 6. Catch-all: Metadata for everything else
  - level: Metadata
```

**Step 2: Configure the API server**

```bash
vi /etc/kubernetes/manifests/kube-apiserver.yaml
```

Add flags:

```yaml
- --audit-policy-file=/etc/kubernetes/audit/audit-policy.yaml
- --audit-log-path=/var/log/kubernetes/audit/audit.log
- --audit-log-maxage=7
- --audit-log-maxbackup=5
- --audit-log-maxsize=200
```

Add volume mounts:

```yaml
volumeMounts:
  - name: audit-policy
    mountPath: /etc/kubernetes/audit
    readOnly: true
  - name: audit-log
    mountPath: /var/log/kubernetes/audit
    readOnly: false
```

Add volumes:

```yaml
volumes:
  - name: audit-policy
    hostPath:
      path: /etc/kubernetes/audit
      type: DirectoryOrCreate
  - name: audit-log
    hostPath:
      path: /var/log/kubernetes/audit
      type: DirectoryOrCreate
```

**Step 3: Wait for restart**

```bash
watch crictl ps | grep kube-apiserver
# Wait for the apiserver container to be running and stable
```

**Step 4: Generate an audit event**

```bash
kubectl create secret generic audit-test-secret -n default \
  --from-literal=data=test-value
```

**Step 5: Query the audit log**

```bash
# Search for the Secret creation event
grep '"audit-test-secret"' /var/log/kubernetes/audit/audit.log | \
  grep '"create"' > /root/audit-secret-event.txt

# View the result
cat /root/audit-secret-event.txt

# You can pretty-print one event with jq:
grep '"audit-test-secret"' /var/log/kubernetes/audit/audit.log | \
  grep '"create"' | head -1 | jq .
```

---

### Answer 13 — Falco Custom Rules for Crypto Mining Detection

**Step 1: Create the rules file**

```bash
ssh controlplane
mkdir -p /etc/falco/rules.d
```

```yaml
# /etc/falco/rules.d/crypto-mining.yaml
- list: mining_process_names
  items: [xmrig, minerd, cpuminer, stratum, cryptonight]

- list: mining_pool_ports
  items: [3333, 4444, 5555, 8333, 8888, 9999, 14433, 14444]

- list: download_tools
  items: [curl, wget, fetch]

- list: suspicious_extensions
  items: [".sh", ".bin", ".elf", "pastebin"]

- macro: is_mining_process
  condition: proc.name in (mining_process_names)

- macro: is_mining_port
  condition: fd.sport in (mining_pool_ports)

- macro: is_download_tool
  condition: proc.name in (download_tools)

- macro: has_suspicious_extension
  condition: >
    (proc.cmdline contains ".sh" or
     proc.cmdline contains ".bin" or
     proc.cmdline contains ".elf" or
     proc.cmdline contains "pastebin")

- rule: Detect Crypto Mining Process
  desc: >
    Detects known crypto mining processes spawned inside a container.
  condition: >
    spawned_process and
    container and
    is_mining_process
  output: >
    Crypto mining process detected
    (timestamp=%evt.time container_id=%container.id container_name=%container.name
    process=%proc.name cmdline=%proc.cmdline user=%user.name
    pod_name=%k8s.pod.name namespace=%k8s.ns.name)
  priority: CRITICAL
  tags: [crypto, mining, mitre_execution]

- rule: Detect Connection to Mining Pool
  desc: >
    Detects outbound connections from a container to known mining pool ports.
  condition: >
    evt.type in (connect, sendto, sendmsg) and
    evt.dir = > and
    container and
    fd.type = ipv4 and
    is_mining_port
  output: >
    Connection to mining pool detected
    (timestamp=%evt.time container_name=%container.name
    dest_ip=%fd.sip dest_port=%fd.sport process=%proc.name
    pod_name=%k8s.pod.name namespace=%k8s.ns.name)
  priority: WARNING
  tags: [crypto, network, mitre_command_and_control]

- rule: Detect Suspicious Binary Download in Container
  desc: >
    Detects use of download tools to fetch potentially malicious payloads inside a container.
  condition: >
    spawned_process and
    container and
    is_download_tool and
    has_suspicious_extension
  output: >
    Suspicious binary download detected
    (timestamp=%evt.time container_name=%container.name
    process=%proc.name cmdline=%proc.cmdline user=%user.name
    pod_name=%k8s.pod.name namespace=%k8s.ns.name)
  priority: WARNING
  tags: [supply_chain, download, mitre_execution]
```

**Step 2: Validate the rules**

```bash
falco --validate /etc/falco/rules.d/crypto-mining.yaml
# Expected: Rule validation successful
```

**Step 3: Restart Falco and verify**

```bash
systemctl restart falco
systemctl status falco > /root/falco-status.txt
cat /root/falco-status.txt

# Check Falco logs for any rule loading errors
journalctl -u falco --no-pager | tail -20
```

---

### Answer 14 — Incident Response: Compromised Pod Investigation

**Step 1: Create incident directory**

```bash
mkdir -p /root/incident
```

**Step 2: Investigate running processes**

```bash
kubectl exec -n compromised web-frontend-7d8f9c6b4-x2k9p -- ps aux \
  > /root/incident/compromised-processes.txt 2>&1
```

**Step 3: Check network connections**

```bash
kubectl exec -n compromised web-frontend-7d8f9c6b4-x2k9p -- \
  sh -c 'netstat -tunap 2>/dev/null || ss -tunap' \
  > /root/incident/compromised-network.txt 2>&1
```

**Step 4: Examine filesystem**

```bash
kubectl exec -n compromised web-frontend-7d8f9c6b4-x2k9p -- \
  sh -c 'echo "=== /tmp ===" && ls -la /tmp/ && find /tmp -mmin -60 -ls 2>/dev/null; echo "=== /dev/shm ===" && ls -la /dev/shm/; echo "=== /var/tmp ===" && ls -la /var/tmp/ && find /var/tmp -mmin -60 -ls 2>/dev/null' \
  > /root/incident/compromised-filesystem.txt 2>&1
```

**Step 5: Isolate the Pod with a deny-all NetworkPolicy**

First, get the Pod's labels:

```bash
kubectl get pod -n compromised web-frontend-7d8f9c6b4-x2k9p --show-labels
# e.g., app=web-frontend, pod-template-hash=7d8f9c6b4
```

```yaml
# isolate-compromised.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: isolate-compromised
  namespace: compromised
spec:
  podSelector:
    matchLabels:
      app: web-frontend
      pod-template-hash: 7d8f9c6b4
  policyTypes:
    - Ingress
    - Egress
  # No ingress or egress rules = deny all
```

```bash
kubectl apply -f isolate-compromised.yaml
```

**Step 6: Collect the Pod manifest**

```bash
kubectl get pod -n compromised web-frontend-7d8f9c6b4-x2k9p -o yaml \
  > /root/incident/compromised-pod-manifest.yaml
```

**Step 7: Write the incident report**

```bash
# Gather information
NODE=$(kubectl get pod -n compromised web-frontend-7d8f9c6b4-x2k9p -o jsonpath='{.spec.nodeName}')
IMAGE=$(kubectl get pod -n compromised web-frontend-7d8f9c6b4-x2k9p -o jsonpath='{.spec.containers[0].image}')

cat > /root/incident/incident-report.txt << EOF
INCIDENT REPORT
===============
Date: $(date -u)

Pod Name:   web-frontend-7d8f9c6b4-x2k9p
Namespace:  compromised
Node:       ${NODE}
Image:      ${IMAGE}

SUSPICIOUS INDICATORS:
- [Document findings from ps aux output — e.g., unexpected processes like xmrig, reverse shells]
- [Document findings from netstat — e.g., connections to known mining pools or C2 servers]
- [Document findings from filesystem — e.g., suspicious scripts in /tmp, binaries in /dev/shm]

CONTAINMENT ACTIONS TAKEN:
1. Network isolation applied via NetworkPolicy "isolate-compromised"
   - All ingress traffic denied
   - All egress traffic denied
2. Pod manifest preserved for forensic analysis
3. Process list, network connections, and filesystem state captured

RECOMMENDATIONS:
- Delete and recreate the Deployment with a clean image
- Investigate how the compromise occurred (check for vulnerable dependencies, exposed credentials)
- Review RBAC permissions for the service account used by this Pod
- Scan the container image for known vulnerabilities
EOF
```

---

### Answer 15 — Seccomp Profile and Security Context Hardening

**Step 1: Create the seccomp profile on worker-2**

```bash
ssh worker-2
mkdir -p /var/lib/kubelet/seccomp/profiles
```

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": ["SCMP_ARCH_X86_64", "SCMP_ARCH_X86", "SCMP_ARCH_AARCH64"],
  "syscalls": [
    {
      "names": [
        "accept",
        "accept4",
        "access",
        "arch_prctl",
        "bind",
        "brk",
        "capget",
        "capset",
        "chdir",
        "clone",
        "close",
        "connect",
        "dup",
        "dup2",
        "dup3",
        "epoll_create",
        "epoll_create1",
        "epoll_ctl",
        "epoll_wait",
        "execve",
        "exit",
        "exit_group",
        "fcntl",
        "fstat",
        "futex",
        "getcwd",
        "getdents64",
        "getegid",
        "geteuid",
        "getgid",
        "getpid",
        "getppid",
        "getuid",
        "ioctl",
        "listen",
        "lseek",
        "mmap",
        "mprotect",
        "munmap",
        "nanosleep",
        "newfstatat",
        "openat",
        "pipe",
        "pipe2",
        "poll",
        "prctl",
        "pread64",
        "pwrite64",
        "read",
        "recvfrom",
        "recvmsg",
        "rt_sigaction",
        "rt_sigprocmask",
        "rt_sigreturn",
        "select",
        "sendmsg",
        "sendto",
        "set_robust_list",
        "set_tid_address",
        "setsockopt",
        "sigaltstack",
        "socket",
        "stat",
        "uname",
        "write"
      ],
      "action": "SCMP_ACT_ALLOW"
    }
  ]
}
```

```bash
# Write the above JSON to the profile file
cat > /var/lib/kubelet/seccomp/profiles/strict-profile.json << 'PROFILE'
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": ["SCMP_ARCH_X86_64","SCMP_ARCH_X86","SCMP_ARCH_AARCH64"],
  "syscalls": [
    {
      "names": ["accept","accept4","access","arch_prctl","bind","brk","capget","capset","chdir","clone","close","connect","dup","dup2","dup3","epoll_create","epoll_create1","epoll_ctl","epoll_wait","execve","exit","exit_group","fcntl","fstat","futex","getcwd","getdents64","getegid","geteuid","getgid","getpid","getppid","getuid","ioctl","listen","lseek","mmap","mprotect","munmap","nanosleep","newfstatat","openat","pipe","pipe2","poll","prctl","pread64","pwrite64","read","recvfrom","recvmsg","rt_sigaction","rt_sigprocmask","rt_sigreturn","select","sendmsg","sendto","set_robust_list","set_tid_address","setsockopt","sigaltstack","socket","stat","uname","write"],
      "action": "SCMP_ACT_ALLOW"
    }
  ]
}
PROFILE

exit
```

**Step 2: Create namespace and Pod**

```bash
kubectl create namespace secure-workloads
```

```yaml
# hardened-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: hardened-pod
  namespace: secure-workloads
spec:
  nodeSelector:
    kubernetes.io/hostname: worker-2
  containers:
    - name: hardened
      image: busybox:1.36
      command: ["sh", "-c", "echo Hardened && sleep 3600"]
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
        readOnlyRootFilesystem: true
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
        seccompProfile:
          type: Localhost
          localhostProfile: profiles/strict-profile.json
```

```bash
kubectl apply -f hardened-pod.yaml
```

**Step 3: Verify**

```bash
kubectl get pod -n secure-workloads hardened-pod
# Expected: Running

kubectl logs -n secure-workloads hardened-pod
# Expected: "Hardened"

# Verify seccomp annotation/status
kubectl get pod -n secure-workloads hardened-pod -o jsonpath='{.spec.containers[0].securityContext.seccompProfile}'
# Expected: {"type":"Localhost","localhostProfile":"profiles/strict-profile.json"}
```

---

### Answer 16 — Cilium Network Policy with L7 Filtering

```mermaid
flowchart TB
    subgraph "api-gateway namespace"
        API[app=api-server<br/>:8080]
        DB[app=backend-db<br/>:5432]
    end

    ANY((Any Source)) -->|"GET /api/v1/health ✅<br/>GET /api/v1/status ✅"| API
    WRITER[role=writer] -->|"POST /api/v1/data ✅"| API
    ANY -.->|"DELETE /* ❌"| API
    API -->|"TCP 5432 ✅"| DB
    API -->|"UDP 53 ✅"| DNS[kube-dns]
    API -.->|"All other egress ❌"| BLOCK((Blocked))

    style BLOCK fill:#f66,stroke:#333
```

**Step 1: Create namespace**

```bash
kubectl create namespace api-gateway
```

**Step 2: Create the CiliumNetworkPolicy**

```yaml
# api-l7-policy.yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: api-l7-policy
  namespace: api-gateway
spec:
  endpointSelector:
    matchLabels:
      app: api-server
  ingress:
    # Allow GET /health and /status from any source
    - fromEndpoints:
        - {}
      toPorts:
        - ports:
            - port: "8080"
              protocol: TCP
          rules:
            http:
              - method: GET
                path: "/api/v1/health"
              - method: GET
                path: "/api/v1/status"
    # Allow POST /data only from role=writer
    - fromEndpoints:
        - matchLabels:
            role: writer
      toPorts:
        - ports:
            - port: "8080"
              protocol: TCP
          rules:
            http:
              - method: POST
                path: "/api/v1/data"
  egress:
    # Allow DNS
    - toEndpoints:
        - matchLabels:
            k8s:io.kubernetes.pod.namespace: kube-system
            k8s-app: kube-dns
      toPorts:
        - ports:
            - port: "53"
              protocol: UDP
    # Allow egress to backend-db
    - toEndpoints:
        - matchLabels:
            app: backend-db
      toPorts:
        - ports:
            - port: "5432"
              protocol: TCP
```

```bash
kubectl apply -f api-l7-policy.yaml
```

**Step 3: Verify**

```bash
# Check the policy is applied
kubectl get ciliumnetworkpolicies -n api-gateway
kubectl describe ciliumnetworkpolicy api-l7-policy -n api-gateway

# If cilium CLI is available:
cilium policy get -n api-gateway

# Test from a pod (create a test pod first)
kubectl run test-curl --image=curlimages/curl -n api-gateway --rm -it -- \
  curl -s http://<api-server-ip>:8080/api/v1/health
# Expected: Allowed (200 OK)

kubectl run test-curl --image=curlimages/curl -n api-gateway --rm -it -- \
  curl -s -X DELETE http://<api-server-ip>:8080/api/v1/data
# Expected: Denied (connection dropped or 403)
```

---

## Quick Reference: Key Commands

| Task               | Key Command                                                                         |
| ------------------ | ----------------------------------------------------------------------------------- |
| Switch context     | `kubectl config use-context <ctx>`                                                  |
| Check RBAC         | `kubectl auth can-i <verb> <resource> --as=system:serviceaccount:<ns>:<sa>`         |
| Verify AppArmor    | `aa-status`, `cat /proc/1/attr/current`                                             |
| Check etcd         | `ETCDCTL_API=3 etcdctl get <key> --endpoints=... --cacert=... --cert=... --key=...` |
| Trivy scan         | `trivy image --severity HIGH,CRITICAL <image>`                                      |
| Cosign verify      | `cosign verify --key <pubkey> <image>`                                              |
| Falco validate     | `falco --validate <rules-file>`                                                     |
| Kubescape scan     | `kubescape scan framework nsa <manifest>`                                           |
| Audit log query    | `grep '<keyword>' /var/log/kubernetes/audit/audit.log \| jq .`                      |
| API server restart | Watch with `watch crictl ps \| grep kube-apiserver`                                 |
