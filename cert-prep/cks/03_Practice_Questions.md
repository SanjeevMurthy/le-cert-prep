# CKS Practice Questions

50 scenario-based practice tasks organized by exam domain. Each task mimics the real CKS exam format — hands-on CLI tasks with specific requirements. Solutions include exact commands and YAML.

**Domain distribution mirrors exam weights:**
- Cluster Setup (15%) — 7 questions
- Cluster Hardening (15%) — 8 questions
- System Hardening (10%) — 5 questions
- Minimize Microservice Vulnerabilities (20%) — 10 questions
- Supply Chain Security (20%) — 10 questions
- Monitoring, Logging & Runtime Security (20%) — 10 questions

---

## Domain 1: Cluster Setup (15%)

### Question 1 — Default Deny NetworkPolicy

**Context:** `k8s-cluster1` | **Namespace:** `payments`

Create a NetworkPolicy named `deny-all` in namespace `payments` that denies all ingress AND egress traffic to all pods.

<details>
<summary>Solution</summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
  namespace: payments
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

```bash
kubectl apply -f deny-all.yaml
# Verify
kubectl get networkpolicy -n payments
kubectl describe networkpolicy deny-all -n payments
```
</details>

---

### Question 2 — Allow Specific Ingress

**Context:** `k8s-cluster1` | **Namespace:** `backend`

Create a NetworkPolicy named `allow-frontend` in namespace `backend` that:
- Selects pods with label `app=api`
- Allows ingress only from pods with label `app=frontend` in namespace `frontend`
- Allows ingress on port 8080

<details>
<summary>Solution</summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend
  namespace: backend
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
      podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
```

```bash
kubectl apply -f allow-frontend.yaml
kubectl get netpol -n backend
```
</details>

---

### Question 3 — Ingress TLS Configuration

**Context:** `k8s-cluster2` | **Namespace:** `web`

An Ingress resource named `app-ingress` exists in namespace `web`. Configure it to use TLS with:
- Host: `app.example.com`
- TLS Secret: `app-tls-secret` (already exists in namespace `web`)

<details>
<summary>Solution</summary>

```bash
kubectl edit ingress app-ingress -n web
```

Add the `tls` section:

```yaml
spec:
  tls:
  - hosts:
    - app.example.com
    secretName: app-tls-secret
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

```bash
# Verify
kubectl describe ingress app-ingress -n web
```
</details>

---

### Question 4 — Verify Binary Integrity

**Context:** `k8s-cluster1` | **Node:** `controlplane`

The kubectl binary at `/usr/local/bin/kubectl` may have been tampered with. The expected SHA-256 hash is stored at `/opt/kubectl-sha256.txt`. Verify the integrity of the binary and save the result (`OK` or `TAMPERED`) to `/opt/binary-check-result.txt`.

<details>
<summary>Solution</summary>

```bash
# Get the actual hash
ACTUAL=$(sha256sum /usr/local/bin/kubectl | awk '{print $1}')
EXPECTED=$(cat /opt/kubectl-sha256.txt | awk '{print $1}')

if [ "$ACTUAL" = "$EXPECTED" ]; then
  echo "OK" > /opt/binary-check-result.txt
else
  echo "TAMPERED" > /opt/binary-check-result.txt
fi

cat /opt/binary-check-result.txt
```
</details>

---

### Question 5 — Restrict Metadata Access

**Context:** `k8s-cluster1` | **Namespace:** `default`

Create a NetworkPolicy named `deny-metadata` that prevents all pods in the `default` namespace from accessing the cloud provider metadata endpoint at `169.254.169.254`.

<details>
<summary>Solution</summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-metadata
  namespace: default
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

```bash
kubectl apply -f deny-metadata.yaml
kubectl describe netpol deny-metadata -n default
```
</details>

---

### Question 6 — Create TLS Secret for Ingress

**Context:** `k8s-cluster2` | **Namespace:** `secure`

Create a TLS Secret named `web-tls` in namespace `secure` using the certificate at `/opt/certs/tls.crt` and key at `/opt/certs/tls.key`.

<details>
<summary>Solution</summary>

```bash
kubectl create secret tls web-tls \
  --cert=/opt/certs/tls.crt \
  --key=/opt/certs/tls.key \
  -n secure

# Verify
kubectl get secret web-tls -n secure
kubectl describe secret web-tls -n secure
```
</details>

---

### Question 7 — Egress NetworkPolicy

**Context:** `k8s-cluster1` | **Namespace:** `monitoring`

Create a NetworkPolicy named `allow-dns-only` in namespace `monitoring` that:
- Selects all pods
- Denies all egress except DNS (UDP port 53)

<details>
<summary>Solution</summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-only
  namespace: monitoring
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
```

```bash
kubectl apply -f allow-dns-only.yaml
kubectl describe netpol allow-dns-only -n monitoring
```
</details>

---

## Domain 2: Cluster Hardening (15%)

### Question 8 — Fix Anonymous Auth (CIS Benchmark)

**Context:** `k8s-cluster1` | **Node:** `controlplane`

The CIS benchmark report indicates that anonymous authentication is enabled on the API server. Fix this by disabling anonymous authentication. Verify the fix.

<details>
<summary>Solution</summary>

```bash
# SSH to control plane node
ssh controlplane

# Edit API server manifest
vi /etc/kubernetes/manifests/kube-apiserver.yaml

# Find or add the flag:
# --anonymous-auth=false

# Save and exit. Kubelet will auto-restart the API server.

# Wait for API server to restart, then verify:
ps -ef | grep kube-apiserver | grep anonymous-auth
# Should show --anonymous-auth=false
```
</details>

---

### Question 9 — Create Restricted Role

**Context:** `k8s-cluster1` | **Namespace:** `dev`

Create a ServiceAccount `app-sa` in namespace `dev`. Create a Role `pod-reader` that allows only `get`, `list`, and `watch` on Pods. Bind the Role to the ServiceAccount.

<details>
<summary>Solution</summary>

```bash
kubectl create serviceaccount app-sa -n dev
kubectl create role pod-reader --verb=get,list,watch --resource=pods -n dev
kubectl create rolebinding pod-reader-binding \
  --role=pod-reader \
  --serviceaccount=dev:app-sa \
  -n dev

# Verify
kubectl auth can-i get pods -n dev --as=system:serviceaccount:dev:app-sa
# yes
kubectl auth can-i create pods -n dev --as=system:serviceaccount:dev:app-sa
# no
kubectl auth can-i delete pods -n dev --as=system:serviceaccount:dev:app-sa
# no
```
</details>

---

### Question 10 — Disable Profiling on API Server

**Context:** `k8s-cluster1` | **Node:** `controlplane`

The CIS benchmark requires profiling to be disabled on the API server. Fix the configuration and verify.

<details>
<summary>Solution</summary>

```bash
ssh controlplane

vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Add or modify: --profiling=false

# Wait for restart, then verify:
ps -ef | grep kube-apiserver | grep profiling
# Should show --profiling=false
```
</details>

---

### Question 11 — Configure ImagePolicyWebhook

**Context:** `k8s-cluster1` | **Node:** `controlplane`

Configure the API server to use the ImagePolicyWebhook admission controller. The webhook configuration file is at `/etc/kubernetes/admission/image-policy-config.yaml`. The admission control config file is at `/etc/kubernetes/admission/admission-control.yaml`.

<details>
<summary>Solution</summary>

```bash
ssh controlplane

vi /etc/kubernetes/manifests/kube-apiserver.yaml

# Add to --enable-admission-plugins:
# --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook

# Add the admission control config flag:
# --admission-control-config-file=/etc/kubernetes/admission/admission-control.yaml

# Add hostPath volume:
# - name: admission-config
#   hostPath:
#     path: /etc/kubernetes/admission
#     type: DirectoryOrCreate

# Add volumeMount:
# - name: admission-config
#   mountPath: /etc/kubernetes/admission
#   readOnly: true

# Save and wait for restart
ps -ef | grep kube-apiserver | grep ImagePolicyWebhook
```
</details>

---

### Question 12 — Run kube-bench

**Context:** `k8s-cluster1` | **Node:** `controlplane`

Run `kube-bench` against the control plane node targeting the master checks. Save the output to `/opt/kube-bench-results.txt`.

<details>
<summary>Solution</summary>

```bash
ssh controlplane

kube-bench run --targets=master > /opt/kube-bench-results.txt

# Review results
cat /opt/kube-bench-results.txt | grep FAIL
```
</details>

---

### Question 13 — Disable Automount Service Account Token

**Context:** `k8s-cluster1` | **Namespace:** `secure`

A Deployment named `backend` exists in namespace `secure`. Modify it so that the pods do NOT automount the service account token.

<details>
<summary>Solution</summary>

```bash
kubectl edit deployment backend -n secure
```

Add under `spec.template.spec`:

```yaml
spec:
  template:
    spec:
      automountServiceAccountToken: false
```

```bash
# Verify
kubectl get pods -n secure -l app=backend -o jsonpath='{.items[0].spec.automountServiceAccountToken}'
# false
```
</details>

---

### Question 14 — Fix Authorization Mode

**Context:** `k8s-cluster1` | **Node:** `controlplane`

The API server authorization mode includes `AlwaysAllow`. Fix it to use `Node,RBAC` instead. Verify the change.

<details>
<summary>Solution</summary>

```bash
ssh controlplane

vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Change: --authorization-mode=AlwaysAllow
# To:     --authorization-mode=Node,RBAC

# Wait for restart, then verify:
ps -ef | grep kube-apiserver | grep authorization-mode
# Should show --authorization-mode=Node,RBAC
```
</details>

---

### Question 15 — Create ClusterRole for Node Reading

**Context:** `k8s-cluster1`

Create a ClusterRole named `node-viewer` that allows `get`, `list`, and `watch` on Nodes. Bind it to user `jane` using a ClusterRoleBinding named `jane-node-viewer`.

<details>
<summary>Solution</summary>

```bash
kubectl create clusterrole node-viewer --verb=get,list,watch --resource=nodes
kubectl create clusterrolebinding jane-node-viewer \
  --clusterrole=node-viewer --user=jane

# Verify
kubectl auth can-i list nodes --as=jane
# yes
kubectl auth can-i delete nodes --as=jane
# no
```
</details>

---

## Domain 3: System Hardening (10%)

### Question 16 — Apply AppArmor Profile

**Context:** `k8s-cluster1` | **Node:** `worker01` | **Namespace:** `default`

An AppArmor profile named `k8s-deny-write` exists at `/etc/apparmor.d/k8s-deny-write` on node `worker01`. Load the profile, then create a Pod named `secured-pod` with image `nginx` that uses this profile.

<details>
<summary>Solution</summary>

```bash
# SSH to the worker node
ssh worker01

# Load the AppArmor profile
apparmor_parser -q /etc/apparmor.d/k8s-deny-write

# Verify it's loaded
aa-status | grep k8s-deny-write

# Exit back to control plane
exit
```

Create the pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secured-pod
  annotations:
    container.apparmor.security.beta.kubernetes.io/nginx: localhost/k8s-deny-write
spec:
  nodeName: worker01  # ensure it runs on the node with the profile
  containers:
  - name: nginx
    image: nginx
```

```bash
kubectl apply -f secured-pod.yaml
kubectl get pod secured-pod
```
</details>

---

### Question 17 — Seccomp RuntimeDefault

**Context:** `k8s-cluster1` | **Namespace:** `secure`

Create a Pod named `hardened-pod` in namespace `secure` with image `nginx` that:
- Uses seccomp profile type `RuntimeDefault`
- Runs as user 1000
- Has a read-only root filesystem
- Drops all capabilities

<details>
<summary>Solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hardened-pod
  namespace: secure
spec:
  securityContext:
    seccompProfile:
      type: RuntimeDefault
    runAsUser: 1000
  containers:
  - name: nginx
    image: nginx
    securityContext:
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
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

```bash
kubectl apply -f hardened-pod.yaml
kubectl get pod hardened-pod -n secure
```
</details>

---

### Question 18 — Remove Unnecessary Packages

**Context:** `k8s-cluster1` | **Node:** `worker01`

The worker node `worker01` has unnecessary packages installed. Remove the package `netcat-openbsd` and verify it's removed.

<details>
<summary>Solution</summary>

```bash
ssh worker01

apt-get remove -y netcat-openbsd
apt-get autoremove -y

# Verify
dpkg -l | grep netcat
# Should return empty or show as deinstalled
```
</details>

---

### Question 19 — Fix Privileged Container

**Context:** `k8s-cluster1` | **Namespace:** `default`

A Pod named `insecure-pod` is running with a privileged container. Modify it to:
- Remove privileged mode
- Set `allowPrivilegeEscalation: false`
- Drop all capabilities
- Run as non-root user 1000

<details>
<summary>Solution</summary>

```bash
kubectl get pod insecure-pod -o yaml > /tmp/insecure-pod.yaml
kubectl delete pod insecure-pod --force --grace-period=0
vi /tmp/insecure-pod.yaml
```

Update the security context:

```yaml
spec:
  containers:
  - name: app
    securityContext:
      privileged: false
      allowPrivilegeEscalation: false
      runAsNonRoot: true
      runAsUser: 1000
      capabilities:
        drop: ["ALL"]
```

```bash
kubectl apply -f /tmp/insecure-pod.yaml
kubectl get pod insecure-pod
```
</details>

---

### Question 20 — Apply Seccomp Localhost Profile

**Context:** `k8s-cluster1` | **Namespace:** `restricted`

A custom seccomp profile exists at `/var/lib/kubelet/seccomp/profiles/audit.json` on all nodes. Create a Pod named `audit-pod` in namespace `restricted` with image `busybox` using this Localhost seccomp profile. The command should be `sh -c "echo test && sleep 3600"`.

<details>
<summary>Solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: audit-pod
  namespace: restricted
spec:
  securityContext:
    seccompProfile:
      type: Localhost
      localhostProfile: profiles/audit.json
  containers:
  - name: busybox
    image: busybox
    command: ["sh", "-c", "echo test && sleep 3600"]
```

```bash
kubectl apply -f audit-pod.yaml
kubectl get pod audit-pod -n restricted
```
</details>

---

## Domain 4: Minimize Microservice Vulnerabilities (20%)

### Question 21 — Enforce Restricted PSS

**Context:** `k8s-cluster1` | **Namespace:** `production`

Configure namespace `production` to enforce the `restricted` Pod Security Standard. Also set `audit` and `warn` modes to `restricted`.

<details>
<summary>Solution</summary>

```bash
kubectl label namespace production \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/audit-version=latest \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/warn-version=latest

# Verify
kubectl get namespace production -o yaml | grep pod-security

# Test: try to create a privileged pod (should be rejected)
kubectl run test --image=nginx -n production --dry-run=server -o yaml
```
</details>

---

### Question 22 — Baseline PSS with Warn

**Context:** `k8s-cluster1` | **Namespace:** `staging`

Configure namespace `staging` to:
- Enforce the `baseline` Pod Security Standard
- Warn with `restricted` standard
- Audit with `restricted` standard

<details>
<summary>Solution</summary>

```bash
kubectl label namespace staging \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted

# Verify
kubectl describe namespace staging | grep pod-security
```
</details>

---

### Question 23 — Encryption at Rest

**Context:** `k8s-cluster1` | **Node:** `controlplane`

Enable encryption at rest for Secrets using the `aescbc` provider. The encryption key (base64-encoded) is `Y2hhbmdlbWUxMjM0NTY3ODkwMTIzNDU2Nzg5MDEyMzQ1`. Create the configuration at `/etc/kubernetes/encryption/config.yaml` and configure the API server.

<details>
<summary>Solution</summary>

```bash
ssh controlplane

mkdir -p /etc/kubernetes/encryption

cat <<'EOF' > /etc/kubernetes/encryption/config.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources:
  - secrets
  providers:
  - aescbc:
      keys:
      - name: key1
        secret: Y2hhbmdlbWUxMjM0NTY3ODkwMTIzNDU2Nzg5MDEyMzQ1
  - identity: {}
EOF

vi /etc/kubernetes/manifests/kube-apiserver.yaml
# Add flag:
# --encryption-provider-config=/etc/kubernetes/encryption/config.yaml
# Add volume:
# - name: encryption-config
#   hostPath:
#     path: /etc/kubernetes/encryption
#     type: DirectoryOrCreate
# Add volumeMount:
# - name: encryption-config
#   mountPath: /etc/kubernetes/encryption
#   readOnly: true

# Wait for API server restart, then verify:
kubectl create secret generic test-encryption --from-literal=key=value -n default
ETCDCTL_API=3 etcdctl get /registry/secrets/default/test-encryption \
  --cert /etc/kubernetes/pki/etcd/server.crt \
  --key /etc/kubernetes/pki/etcd/server.key \
  --cacert /etc/kubernetes/pki/etcd/ca.crt | hexdump -C | head -20
# Should show encrypted data (k8s:enc:aescbc:v1:key1)
```
</details>

---

### Question 24 — Secret from Literal

**Context:** `k8s-cluster1` | **Namespace:** `app`

Create a Secret named `db-credentials` in namespace `app` with:
- `username=admin`
- `password=S3cur3P@ss!`

Create a Pod named `db-client` with image `busybox` that mounts this secret as environment variables. The command should be `sleep 3600`.

<details>
<summary>Solution</summary>

```bash
kubectl create secret generic db-credentials \
  --from-literal=username=admin \
  --from-literal='password=S3cur3P@ss!' \
  -n app
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: db-client
  namespace: app
spec:
  containers:
  - name: busybox
    image: busybox
    command: ["sleep", "3600"]
    envFrom:
    - secretRef:
        name: db-credentials
```

```bash
kubectl apply -f db-client.yaml
# Verify
kubectl exec db-client -n app -- env | grep -E "username|password"
```
</details>

---

### Question 25 — Container Isolation with SecurityContext

**Context:** `k8s-cluster1` | **Namespace:** `secure`

Create a Pod named `isolated-app` in namespace `secure` with image `nginx:1.25` that:
- Runs as user 1000, group 3000
- Has `fsGroup` 2000
- Drops all capabilities and adds only `NET_BIND_SERVICE`
- Sets `allowPrivilegeEscalation: false`
- Uses `readOnlyRootFilesystem: true`

<details>
<summary>Solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: isolated-app
  namespace: secure
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  containers:
  - name: nginx
    image: nginx:1.25
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
        add: ["NET_BIND_SERVICE"]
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

```bash
kubectl apply -f isolated-app.yaml
kubectl get pod isolated-app -n secure
```
</details>

---

### Question 26 — Fix Insecure Pod for Restricted PSS

**Context:** `k8s-cluster1` | **Namespace:** `restricted-ns`

Namespace `restricted-ns` has PSS `restricted` enforced. A Pod manifest at `/opt/pod.yaml` fails to deploy. Fix the manifest so it complies with the restricted standard and deploy it.

<details>
<summary>Solution</summary>

```bash
# Try to apply and see the error
kubectl apply -f /opt/pod.yaml
# Error will show which fields violate restricted standard

# Common fixes for restricted PSS compliance:
vi /opt/pod.yaml
```

Ensure these fields are set:

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: app
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
      # Remove: privileged: true
      # Remove: hostNetwork: true, hostPID: true
```

```bash
kubectl apply -f /opt/pod.yaml
kubectl get pod -n restricted-ns
```
</details>

---

### Question 27 — Mount Secret as Volume

**Context:** `k8s-cluster1` | **Namespace:** `secure`

A Secret named `app-config` exists in namespace `secure`. Create a Pod named `config-reader` with image `busybox` that mounts this secret at `/etc/app/config` as read-only. Command: `sleep 3600`.

<details>
<summary>Solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-reader
  namespace: secure
spec:
  containers:
  - name: busybox
    image: busybox
    command: ["sleep", "3600"]
    volumeMounts:
    - name: app-config
      mountPath: /etc/app/config
      readOnly: true
  volumes:
  - name: app-config
    secret:
      secretName: app-config
```

```bash
kubectl apply -f config-reader.yaml
kubectl exec config-reader -n secure -- ls /etc/app/config
```
</details>

---

### Question 28 — RuntimeClass with gVisor

**Context:** `k8s-cluster1` | **Namespace:** `sandbox`

A RuntimeClass named `gvisor` already exists in the cluster. Create a Pod named `sandbox-pod` in namespace `sandbox` with image `nginx` that uses this RuntimeClass.

<details>
<summary>Solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sandbox-pod
  namespace: sandbox
spec:
  runtimeClassName: gvisor
  containers:
  - name: nginx
    image: nginx
```

```bash
kubectl apply -f sandbox-pod.yaml
kubectl get pod sandbox-pod -n sandbox -o jsonpath='{.spec.runtimeClassName}'
# gvisor
```
</details>

---

### Question 29 — Projected Service Account Token

**Context:** `k8s-cluster1` | **Namespace:** `auth`

Create a Pod named `token-pod` in namespace `auth` with image `busybox` that:
- Uses ServiceAccount `api-sa` (already exists)
- Does NOT automount the default token
- Projects a service account token with audience `api` and expiration of 3600 seconds at `/var/run/secrets/api-token`
- Command: `sleep 3600`

<details>
<summary>Solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: token-pod
  namespace: auth
spec:
  serviceAccountName: api-sa
  automountServiceAccountToken: false
  containers:
  - name: busybox
    image: busybox
    command: ["sleep", "3600"]
    volumeMounts:
    - name: api-token
      mountPath: /var/run/secrets/api-token
      readOnly: true
  volumes:
  - name: api-token
    projected:
      sources:
      - serviceAccountToken:
          audience: api
          expirationSeconds: 3600
          path: token
```

```bash
kubectl apply -f token-pod.yaml
kubectl exec token-pod -n auth -- cat /var/run/secrets/api-token/token
```
</details>

---

### Question 30 — Network Policy for Namespace Isolation

**Context:** `k8s-cluster1` | **Namespace:** `database`

Create a NetworkPolicy named `allow-only-backend` in namespace `database` that:
- Allows ingress to pods with label `app=mysql` only from namespace `backend`
- Allows ingress on port 3306
- Denies all other ingress

<details>
<summary>Solution</summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-only-backend
  namespace: database
spec:
  podSelector:
    matchLabels:
      app: mysql
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: backend
    ports:
    - protocol: TCP
      port: 3306
```

```bash
kubectl apply -f allow-only-backend.yaml
```
</details>

---

## Domain 5: Supply Chain Security (20%)

### Question 31 — Trivy Image Scan

**Context:** `k8s-cluster1` | **Node:** `controlplane`

Scan the image `nginx:1.21` using Trivy for HIGH and CRITICAL vulnerabilities. Save the output to `/opt/trivy-results.txt`.

<details>
<summary>Solution</summary>

```bash
trivy image --severity HIGH,CRITICAL nginx:1.21 > /opt/trivy-results.txt

# Review
cat /opt/trivy-results.txt
```
</details>

---

### Question 32 — Fix Vulnerable Image

**Context:** `k8s-cluster1` | **Namespace:** `production`

A Deployment `web-app` in namespace `production` uses image `nginx:1.19`. Scan it with Trivy (on the control plane node). The image has critical vulnerabilities. Update the Deployment to use `nginx:1.25` which has no critical vulnerabilities. Verify the rollout.

<details>
<summary>Solution</summary>

```bash
# Scan the current image
trivy image --severity CRITICAL nginx:1.19

# Update the deployment
kubectl set image deployment/web-app nginx=nginx:1.25 -n production

# Verify rollout
kubectl rollout status deployment/web-app -n production

# Verify new image
kubectl get deployment web-app -n production -o jsonpath='{.spec.template.spec.containers[0].image}'
# nginx:1.25
```
</details>

---

### Question 33 — Generate SBOM

**Context:** `k8s-cluster1` | **Node:** `controlplane`

Generate a CycloneDX SBOM for the image `nginx:1.25` using Trivy. Save the output to `/opt/sbom/nginx-cyclonedx.json`.

<details>
<summary>Solution</summary>

```bash
mkdir -p /opt/sbom

trivy image --format cyclonedx -o /opt/sbom/nginx-cyclonedx.json nginx:1.25

# Verify
cat /opt/sbom/nginx-cyclonedx.json | head -20
```
</details>

---

### Question 34 — Static Analysis with kube-linter

**Context:** `k8s-cluster1`

Run `kube-linter` on the manifest at `/opt/manifests/deployment.yaml`. Save the output to `/opt/kube-linter-results.txt`. Then fix any issues related to running as non-root and resource limits.

<details>
<summary>Solution</summary>

```bash
# Run kube-linter
kube-linter lint /opt/manifests/deployment.yaml > /opt/kube-linter-results.txt

# Review issues
cat /opt/kube-linter-results.txt

# Fix the deployment
vi /opt/manifests/deployment.yaml
```

Add/fix security settings:

```yaml
spec:
  containers:
  - name: app
    resources:
      limits:
        cpu: "500m"
        memory: "256Mi"
      requests:
        cpu: "100m"
        memory: "128Mi"
    securityContext:
      runAsNonRoot: true
      readOnlyRootFilesystem: true
```

```bash
kubectl apply -f /opt/manifests/deployment.yaml
```
</details>

---

### Question 35 — Minimize Dockerfile

**Context:** `k8s-cluster1`

A Dockerfile at `/opt/docker/Dockerfile` builds an application but uses `ubuntu:22.04` as the base image and installs unnecessary packages. Rewrite it using a multi-stage build with a distroless or minimal base image. The application is a Go binary built with `go build -o /app`.

<details>
<summary>Solution</summary>

```dockerfile
# /opt/docker/Dockerfile
FROM golang:1.21 AS builder
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 go build -o /app/server

FROM gcr.io/distroless/static:nonroot
COPY --from=builder /app/server /server
USER nonroot
ENTRYPOINT ["/server"]
```

```bash
# Verify it builds (if docker is available)
docker build -t secure-app /opt/docker/
```
</details>

---

### Question 36 — Trivy Filesystem Scan

**Context:** `k8s-cluster1` | **Node:** `controlplane`

Scan the directory `/opt/app-code` for vulnerabilities using Trivy filesystem scan. Save the results to `/opt/fs-scan-results.txt`.

<details>
<summary>Solution</summary>

```bash
trivy fs /opt/app-code > /opt/fs-scan-results.txt

cat /opt/fs-scan-results.txt
```
</details>

---

### Question 37 — Image Allowlist with OPA

**Context:** `k8s-cluster1`

An OPA Gatekeeper ConstraintTemplate `k8sallowedrepos` exists. Create a Constraint named `allowed-repos` that only allows images from `docker.io/library/` and `gcr.io/my-project/`. Apply it cluster-wide.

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
    - "gcr.io/my-project/"
```

```bash
kubectl apply -f allowed-repos.yaml

# Test: should be rejected
kubectl run test --image=quay.io/unknown/app --dry-run=server -o yaml
```
</details>

---

### Question 38 — Verify Image Signature

**Context:** `k8s-cluster1` | **Node:** `controlplane`

Verify the signature of image `registry.example.com/app:v1` using cosign with the public key at `/opt/keys/cosign.pub`. Save the verification output to `/opt/verification-result.txt`.

<details>
<summary>Solution</summary>

```bash
cosign verify --key /opt/keys/cosign.pub registry.example.com/app:v1 > /opt/verification-result.txt 2>&1

cat /opt/verification-result.txt
```
</details>

---

### Question 39 — SPDX SBOM

**Context:** `k8s-cluster1` | **Node:** `controlplane`

Generate an SPDX-format SBOM for image `python:3.11-slim` and save it to `/opt/sbom/python-spdx.json`.

<details>
<summary>Solution</summary>

```bash
mkdir -p /opt/sbom

trivy image --format spdx-json -o /opt/sbom/python-spdx.json python:3.11-slim

cat /opt/sbom/python-spdx.json | head -20
```
</details>

---

### Question 40 — Scan Running Pods for Vulnerabilities

**Context:** `k8s-cluster1` | **Namespace:** `production`

List all pod images in namespace `production`. Scan each image with Trivy for CRITICAL vulnerabilities. Save the names of pods with critical vulnerabilities to `/opt/vulnerable-pods.txt` (one pod name per line).

<details>
<summary>Solution</summary>

```bash
# List pods and their images
kubectl get pods -n production -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[0].image}{"\n"}{end}' > /tmp/pod-images.txt

# Scan each image and record vulnerable pods
> /opt/vulnerable-pods.txt
while IFS=$'\t' read -r pod image; do
  if trivy image --severity CRITICAL --quiet "$image" 2>/dev/null | grep -q "CRITICAL"; then
    echo "$pod" >> /opt/vulnerable-pods.txt
  fi
done < /tmp/pod-images.txt

cat /opt/vulnerable-pods.txt
```
</details>

---

## Domain 6: Monitoring, Logging & Runtime Security (20%)

### Question 41 — Create Falco Rule

**Context:** `k8s-cluster1` | **Node:** `controlplane`

Create a Falco rule in `/etc/falco/rules.d/custom-rules.yaml` that detects when any process reads `/etc/shadow` inside a container. The rule should:
- Be named `Detect Shadow File Read`
- Have priority WARNING
- Output: container name, process name, and user name

<details>
<summary>Solution</summary>

```yaml
# /etc/falco/rules.d/custom-rules.yaml
- rule: Detect Shadow File Read
  desc: Detect reading of /etc/shadow in a container
  condition: >
    open_read and container and fd.name=/etc/shadow
  output: >
    Shadow file read in container
    (container=%container.name process=%proc.name user=%user.name
    command=%proc.cmdline image=%container.image.repository)
  priority: WARNING
  tags: [filesystem, container]
```

```bash
# Reload Falco
kill -1 $(pidof falco)
# OR
systemctl restart falco

# Verify rule is loaded
falco --list | grep "Detect Shadow"
```
</details>

---

### Question 42 — Enable Audit Logging

**Context:** `k8s-cluster1` | **Node:** `controlplane`

Enable audit logging on the API server with:
- Audit policy file: `/etc/kubernetes/audit/policy.yaml` (already exists)
- Audit log path: `/var/log/kubernetes/audit.log`
- Max age: 30 days
- Max backup: 10 files

<details>
<summary>Solution</summary>

```bash
ssh controlplane

# Ensure log directory exists
mkdir -p /var/log/kubernetes

vi /etc/kubernetes/manifests/kube-apiserver.yaml
```

Add flags:
```yaml
- --audit-policy-file=/etc/kubernetes/audit/policy.yaml
- --audit-log-path=/var/log/kubernetes/audit.log
- --audit-log-maxage=30
- --audit-log-maxbackup=10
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
    path: /var/log/kubernetes
    type: DirectoryOrCreate
```

Add volumeMounts:
```yaml
volumeMounts:
- name: audit-policy
  mountPath: /etc/kubernetes/audit
  readOnly: true
- name: audit-log
  mountPath: /var/log/kubernetes
```

```bash
# Wait for API server restart
# Verify
ps -ef | grep kube-apiserver | grep audit
ls -la /var/log/kubernetes/audit.log
```
</details>

---

### Question 43 — Create Audit Policy

**Context:** `k8s-cluster1` | **Node:** `controlplane`

Create an audit policy at `/etc/kubernetes/audit/policy.yaml` that:
- Logs Secret access at `RequestResponse` level
- Logs ConfigMap access at `Request` level
- Logs all other resources at `Metadata` level
- Ignores requests to the `/healthz` endpoint

<details>
<summary>Solution</summary>

```yaml
# /etc/kubernetes/audit/policy.yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
# Skip healthz
- level: None
  nonResourceURLs:
  - "/healthz*"

# Log Secret access at RequestResponse
- level: RequestResponse
  resources:
  - group: ""
    resources: ["secrets"]

# Log ConfigMap access at Request
- level: Request
  resources:
  - group: ""
    resources: ["configmaps"]

# Log everything else at Metadata
- level: Metadata
  resources:
  - group: ""
    resources: ["*"]
```

```bash
# Apply by saving the file and restarting API server (if audit logging flags are configured)
```
</details>

---

### Question 44 — Investigate Suspicious Pod

**Context:** `k8s-cluster1` | **Namespace:** `production`

Pod `suspicious-app` in namespace `production` is suspected of malicious activity. Investigate it and save findings:
1. Save the pod logs to `/opt/investigation/pod-logs.txt`
2. Save the pod description to `/opt/investigation/pod-describe.txt`
3. Check if any process inside the container is running as root and save to `/opt/investigation/process-check.txt`

<details>
<summary>Solution</summary>

```bash
mkdir -p /opt/investigation

# Pod logs
kubectl logs suspicious-app -n production > /opt/investigation/pod-logs.txt

# Pod description
kubectl describe pod suspicious-app -n production > /opt/investigation/pod-describe.txt

# Process check inside container
kubectl exec suspicious-app -n production -- ps -eo uid,pid,cmd > /opt/investigation/process-check.txt
```
</details>

---

### Question 45 — Isolate Compromised Pod

**Context:** `k8s-cluster1` | **Namespace:** `production`

Pod `compromised-app` in namespace `production` has been confirmed as compromised. Isolate it immediately by:
1. Creating a deny-all NetworkPolicy that targets this specific pod
2. Do NOT delete the pod (preserve for investigation)

<details>
<summary>Solution</summary>

```bash
# Get the pod's labels
kubectl get pod compromised-app -n production --show-labels
```

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: isolate-compromised-app
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: compromised-app  # use actual label from pod
  policyTypes:
  - Ingress
  - Egress
```

```bash
kubectl apply -f isolate-compromised-app.yaml

# Verify isolation
kubectl describe netpol isolate-compromised-app -n production
```
</details>

---

### Question 46 — Falco Rule for Process Execution

**Context:** `k8s-cluster1` | **Node:** `controlplane`

Create a Falco rule that detects when `kubectl` is executed inside any container. Save the rule to `/etc/falco/rules.d/kubectl-detect.yaml`.

<details>
<summary>Solution</summary>

```yaml
# /etc/falco/rules.d/kubectl-detect.yaml
- rule: kubectl Executed in Container
  desc: Detect kubectl execution inside a container
  condition: >
    spawned_process and container and proc.name=kubectl
  output: >
    kubectl executed in container
    (user=%user.name container=%container.name
    command=%proc.cmdline image=%container.image.repository
    namespace=%k8s.ns.name pod=%k8s.pod.name)
  priority: WARNING
  tags: [container, process]
```

```bash
# Reload Falco
kill -1 $(pidof falco)
```
</details>

---

### Question 47 — Audit Log Analysis

**Context:** `k8s-cluster1` | **Node:** `controlplane`

Audit logs are written to `/var/log/kubernetes/audit.log`. Find all entries where Secrets were accessed in namespace `kube-system` and save the usernames who accessed them to `/opt/secret-accessors.txt` (one per line, deduplicated).

<details>
<summary>Solution</summary>

```bash
cat /var/log/kubernetes/audit.log | \
  jq -r 'select(.objectRef.resource=="secrets" and .objectRef.namespace=="kube-system") | .user.username' | \
  sort -u > /opt/secret-accessors.txt

cat /opt/secret-accessors.txt
```
</details>

---

### Question 48 — Runtime Monitoring with Falco

**Context:** `k8s-cluster1` | **Node:** `controlplane`

Falco is running on the control plane node. Check the Falco logs for any alerts generated in the last hour. Save all CRITICAL and ERROR level alerts to `/opt/falco-critical-alerts.txt`.

<details>
<summary>Solution</summary>

```bash
journalctl -u falco --since "1 hour ago" | grep -E "Critical|Error" > /opt/falco-critical-alerts.txt

# Alternative if Falco logs to file:
grep -E "Critical|Error" /var/log/falco/falco_output.log > /opt/falco-critical-alerts.txt

cat /opt/falco-critical-alerts.txt
```
</details>

---

### Question 49 — Detect Container Escape Attempt

**Context:** `k8s-cluster1` | **Node:** `controlplane`

Create a Falco rule in `/etc/falco/rules.d/escape-detect.yaml` that detects when a process inside a container attempts to access `/proc/1/root` (a common container escape technique). Priority: CRITICAL.

<details>
<summary>Solution</summary>

```yaml
# /etc/falco/rules.d/escape-detect.yaml
- rule: Container Escape Attempt via Proc
  desc: Detect access to host proc filesystem from container
  condition: >
    open_read and container and
    fd.name startswith /proc/1/root
  output: >
    Container escape attempt detected
    (container=%container.name process=%proc.name user=%user.name
    file=%fd.name command=%proc.cmdline
    namespace=%k8s.ns.name pod=%k8s.pod.name)
  priority: CRITICAL
  tags: [container, escape]
```

```bash
kill -1 $(pidof falco)
```
</details>

---

### Question 50 — Secure Docker Daemon

**Context:** `k8s-cluster1` | **Node:** `worker01`

The Docker daemon on `worker01` is listening on a TCP port. Fix the configuration so Docker only listens on the Unix socket. Verify the fix.

<details>
<summary>Solution</summary>

```bash
ssh worker01

# Check current configuration
cat /etc/docker/daemon.json
# or check systemd override
systemctl cat docker | grep -i "hosts\|tcp"

# Edit daemon.json to remove TCP listener
vi /etc/docker/daemon.json
```

Remove any `"hosts": ["tcp://..."]` entries. Ensure only the Unix socket:

```json
{
  "hosts": ["unix:///var/run/docker.sock"]
}
```

Or if using systemd override:
```bash
vi /etc/systemd/system/docker.service.d/override.conf
# Remove -H tcp://0.0.0.0:2375 or similar
```

```bash
# Restart Docker
systemctl daemon-reload
systemctl restart docker

# Verify — should NOT listen on TCP
ss -tlnp | grep docker
# Should only show unix socket, no TCP listeners

# Verify Docker still works
docker ps
```
</details>

---

## Question Summary by Domain

| Domain | Weight | Questions | Numbers |
|--------|--------|-----------|---------|
| Cluster Setup | 15% | 7 | 1-7 |
| Cluster Hardening | 15% | 8 | 8-15 |
| System Hardening | 10% | 5 | 16-20 |
| Minimize Microservice Vulnerabilities | 20% | 10 | 21-30 |
| Supply Chain Security | 20% | 10 | 31-40 |
| Monitoring, Logging & Runtime Security | 20% | 10 | 41-50 |
| **Total** | **100%** | **50** | |
