# CKS Tips and Tricks

Speed and pattern recognition win the CKS exam. You have ~7 minutes per task. These tips — sourced from candidate reports and exam experiences — can save you 30+ minutes.

---

## 1. Essential Aliases and Shell Setup

Run these **immediately** when the exam starts (~30 seconds):

```bash
# Core alias
alias k=kubectl

# Autocompletion for kubectl AND the alias
source <(kubectl completion bash)
complete -o default -F __start_kubectl k

# Dry-run shortcut
export do="--dry-run=client -o yaml"

# Quick delete (no waiting)
alias kd='kubectl delete --force --grace-period=0'

# Quick apply
alias ka='kubectl apply -f'

# Quick gets
alias kgp='kubectl get pods'
alias kgn='kubectl get netpol'
alias kgs='kubectl get secrets'
```

### vim Settings (Do This First)

```bash
cat <<'EOF' >> ~/.vimrc
set tabstop=2
set shiftwidth=2
set expandtab
set autoindent
EOF
```

---

## 2. Mental Models — The Key to CKS Speed

The CKS is not about deep knowledge — it's about **pattern recognition**. Each question type has a predictable workflow. Build these mental models before the exam.

### The CIS Benchmark Pattern

```mermaid
flowchart LR
    CIS["CIS Finding\n(question)"] --> Manifest["Edit\n/etc/kubernetes/manifests/\nkube-apiserver.yaml"]
    Manifest --> Fix["Change/Add\nthe Flag"]
    Fix --> Save["Save\n(kubelet auto-restarts)"]
    Save --> Verify["ps -ef | grep\nkube-apiserver"]

    style CIS fill:#3498db,color:#fff
    style Manifest fill:#f39c12,color:#fff
    style Verify fill:#2ecc71,color:#fff
```

**Mental shortcut:** CIS + API server = static pod manifest. Every time.

The moment you see a CIS question:
1. SSH to control plane → `vi /etc/kubernetes/manifests/kube-apiserver.yaml`
2. Find or add the flag exactly as the question/report says
3. Save → kubelet auto-restarts
4. Verify: `ps -ef | grep kube-apiserver | grep <flag-name>`

**Never** restart services manually. **Never** use kubectl to patch the API server.

### The Audit Logging Pattern

```mermaid
flowchart TD
    Q["Audit Logging\nQuestion"] --> Policy["Create/Verify\nAudit Policy File"]
    Policy --> Manifest["Edit API Server\nManifest"]
    Manifest --> Flags["Add Flags:\n--audit-policy-file\n--audit-log-path\n--audit-log-maxage"]
    Flags --> Volumes["Add hostPath\nVolumes + Mounts\n(BOTH policy + log dir)"]
    Volumes --> Verify["Verify:\nps -ef + check log file"]

    style Q fill:#3498db,color:#fff
    style Volumes fill:#e74c3c,color:#fff
    style Verify fill:#2ecc71,color:#fff
```

The **#1 mistake** is forgetting the hostPath volumes. You need TWO:
1. Volume for the audit policy directory
2. Volume for the audit log directory

### The Encryption at Rest Pattern

1. Create/edit the EncryptionConfiguration file
2. Add `--encryption-provider-config` flag to API server manifest
3. Add hostPath volume and mount for the config
4. Wait for restart
5. Create a test secret
6. Verify with `etcdctl get ... | hexdump -C`

### The Falco Rule Pattern

1. Open the rules file the question references
2. Write ONE rule — `rule`, `desc`, `condition`, `output`, `priority`
3. Syntax accuracy is everything — check condition macros and field names
4. Reload: `kill -1 $(pidof falco)` or `systemctl restart falco`
5. Move on

### The Trivy Pattern

1. SSH to the correct node (read the question carefully!)
2. Run `trivy image --severity HIGH,CRITICAL <image>`
3. Fix only what the question asks
4. If asked to fix: `kubectl set image deployment/<name> <container>=<new-image>`

### The PSA Pattern

Label the namespace — that's it:
```bash
kubectl label namespace <ns> \
  pod-security.kubernetes.io/enforce=<level> \
  pod-security.kubernetes.io/audit=<level> \
  pod-security.kubernetes.io/warn=<level>
```

### The NetworkPolicy Pattern

1. Start with deny-all if asked
2. Allow exactly what's requested — nothing more
3. Apply, test, move on
4. Don't overdesign

### The Kubesec Pattern

```bash
kubesec scan pod.yaml         # Risk score for a single resource
kubesec scan deployment.yaml  # Works on any Kubernetes resource YAML
# Key checks: privileged containers, hostNetwork, hostPID, capabilities,
#   runAsRoot, readOnlyRootFilesystem, resource limits
# Score: higher = more secure, negative = critical issues
# Exam tip: Often paired with kube-linter — know both tools
```

---

## 3. Per-Tool Fast Patterns

### kube-bench
```bash
# Run master checks
kube-bench run --targets=master

# Run worker checks
kube-bench run --targets=node

# Save output
kube-bench run --targets=master > /opt/results.txt
```

### Trivy
```bash
# Image scan
trivy image nginx:1.25
trivy image --severity HIGH,CRITICAL nginx:1.25

# Filesystem scan
trivy fs /opt/app/

# Generate SBOM
trivy image --format cyclonedx -o sbom.json nginx:1.25
trivy image --format spdx-json -o sbom.json nginx:1.25

# Quiet mode (less output)
trivy image --quiet --severity CRITICAL nginx:1.25
```

### Falco
```bash
# Check status
systemctl status falco

# View logs
journalctl -u falco -f
cat /var/log/falco/falco_output.log

# Reload rules (without full restart)
kill -1 $(pidof falco)

# Full restart
systemctl restart falco

# List rules
falco --list
```

Common Falco condition macros:
- `spawned_process` — a new process was created
- `container` — event is from inside a container
- `open_read` — file opened for reading
- `open_write` — file opened for writing

Common Falco output fields:
- `%container.name`, `%container.image.repository`
- `%proc.name`, `%proc.cmdline`
- `%user.name`, `%user.uid`
- `%fd.name` (file descriptor / path)
- `%k8s.ns.name`, `%k8s.pod.name`

### AppArmor
```bash
# Check loaded profiles
aa-status
apparmor_status

# Load a profile
apparmor_parser -q /etc/apparmor.d/<profile>

# Remove a profile
apparmor_parser -R /etc/apparmor.d/<profile>
```

### Kubesec
```bash
# Risk score for a single resource
kubesec scan pod.yaml

# Works on any Kubernetes resource YAML
kubesec scan deployment.yaml

# Key checks: privileged containers, hostNetwork, hostPID, capabilities,
#   runAsRoot, readOnlyRootFilesystem, resource limits
# Score: higher = more secure, negative = critical issues
# Exam tip: Often paired with kube-linter — know both tools
```

### cosign
```bash
# Generate key pair
cosign generate-key-pair

# Sign image
cosign sign --key cosign.key <image>

# Verify image
cosign verify --key cosign.pub <image>
```

---

## 4. Context and Namespace Switching

**Every task specifies a context.** ALWAYS switch first:

```bash
# Switch context
k config use-context <context-name>

# Set default namespace
k config set-context --current --namespace=<namespace>

# Or use -n flag
k get pods -n <namespace>
```

---

## 5. Time Management Strategy

### The 2-Pass Approach

```mermaid
flowchart TD
    Start["Exam Starts\n(2 hours)"] --> Setup["Setup Aliases & vim\n(~30 sec)"]
    Setup --> Task["Next Task"]

    Task --> Read["Read Full Task"]
    Read --> Switch["Switch Context\n& Namespace"]
    Switch --> Assess{{"Difficulty?"}}

    Assess -->|"Know the pattern\n< 5 min"| Execute["Execute\nPatern"]
    Assess -->|"Stuck > 3 min"| Flag["Flag & Skip"]

    Execute --> Verify["Verify Solution"]
    Verify --> More{{"More\nTasks?"}}
    Flag --> More

    More -->|"Yes"| Task
    More -->|"No"| Pass2["Pass 2: Flagged Tasks\n(~30 min remaining)"]

    Pass2 --> Finish(("Submit"))

    style Start fill:#3498db,color:#fff
    style Flag fill:#f39c12,color:#fff
    style Execute fill:#2ecc71,color:#fff
    style Finish fill:#2ecc71,color:#fff,stroke-width:3px
```

**Pass 1 (90 minutes):**
- Execute each task by pattern recognition
- If stuck >3 minutes → flag and move
- Quick tasks (RBAC, simple NetworkPolicy, PSA labels): 3-4 minutes
- Medium tasks (Falco rules, audit logging, CIS fixes): 5-7 minutes

**Pass 2 (30 minutes):**
- Return to flagged tasks
- Partial credit is possible — even incomplete answers score
- Focus on getting something down for every flagged task

### Time Allocation by Task Type

| Task Type | Target Time |
|-----------|-------------|
| RBAC Role/Binding creation | 3-4 min |
| Simple NetworkPolicy | 3-4 min |
| PSA namespace labeling | 2-3 min |
| CIS benchmark fix (single flag) | 3-5 min |
| Trivy scan + image fix | 4-5 min |
| Falco custom rule | 5-7 min |
| Audit logging setup | 6-8 min |
| Encryption at rest | 6-8 min |
| ImagePolicyWebhook | 6-8 min |
| AppArmor/seccomp + pod | 5-7 min |

### Red Flags — You're Spending Too Long

- Writing YAML from scratch → generate with `kubectl create $do`
- Searching docs for >2 minutes → use `kubectl explain` instead
- Debugging YAML indentation → use `kubectl apply` error messages
- Overdesigning NetworkPolicies → keep them minimal
- Trying to make it perfect → good enough = passing

---

## 6. API Server Manifest Editing — Critical Knowledge

The API server manifest is the most commonly edited file in the CKS exam:

**Location:** `/etc/kubernetes/manifests/kube-apiserver.yaml`

### Common Flags You'll Edit

```yaml
# Security flags
- --anonymous-auth=false
- --authorization-mode=Node,RBAC
- --profiling=false
- --insecure-port=0

# Audit logging
- --audit-policy-file=/etc/kubernetes/audit/policy.yaml
- --audit-log-path=/var/log/kubernetes/audit.log
- --audit-log-maxage=30
- --audit-log-maxbackup=10

# Encryption
- --encryption-provider-config=/etc/kubernetes/encryption/config.yaml

# Admission controllers
- --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook,PodSecurity
- --admission-control-config-file=/etc/kubernetes/admission/config.yaml

# TLS
- --kubelet-certificate-authority=/etc/kubernetes/pki/ca.crt
- --tls-cert-file=/etc/kubernetes/pki/apiserver.crt
- --tls-private-key-file=/etc/kubernetes/pki/apiserver.key
```

### Adding Volumes (The Most Forgotten Step)

Every time you reference a new file path in an API server flag, you MUST add:

```yaml
# Under spec.containers[0].volumeMounts:
volumeMounts:
- name: my-config
  mountPath: /etc/kubernetes/my-dir
  readOnly: true

# Under spec.volumes:
volumes:
- name: my-config
  hostPath:
    path: /etc/kubernetes/my-dir
    type: DirectoryOrCreate
```

### After Editing

1. Save the file
2. Wait ~30 seconds for kubelet to detect the change
3. Verify: `ps -ef | grep kube-apiserver | grep <flag>`
4. If API server doesn't come back: check your YAML syntax
   - `crictl ps -a | grep apiserver` — check container status
   - `crictl logs <container-id>` — check error messages
   - Common issue: YAML syntax error or wrong volume path

---

## 7. Quick Debugging Commands

```bash
# API server not coming back after manifest edit?
crictl ps -a | grep apiserver
crictl logs <container-id>
cat /var/log/pods/kube-system_kube-apiserver-*/kube-apiserver/*.log | tail -50

# Pod not running?
k describe pod <pod> -n <ns>   # Check Events
k logs <pod> -n <ns>           # App logs
k logs <pod> -n <ns> --previous  # Previous crash

# NetworkPolicy not working?
k get netpol -n <ns> -o yaml   # Check selectors
k get pods -n <ns> --show-labels  # Compare labels

# RBAC not working?
k auth can-i <verb> <resource> --as=<user> -n <ns>
k auth can-i --list --as=system:serviceaccount:<ns>:<sa> -n <ns>

# AppArmor profile not found?
ssh <node> && aa-status | grep <profile-name>
# Profile must be loaded on the NODE where the pod runs
```

---

## 8. Using kubectl explain

Faster than searching docs:

```bash
k explain pod.spec.securityContext
k explain pod.spec.containers.securityContext
k explain networkpolicy.spec
k explain networkpolicy.spec.ingress
k explain role.rules
```

---

## 9. Copy-Paste in the Exam

| Action | Shortcut |
|--------|----------|
| Copy from terminal | `Ctrl+Shift+C` or select + right-click |
| Paste in terminal | `Ctrl+Shift+V` or right-click paste |
| Copy from docs tab | `Ctrl+C` |
| Paste from docs to terminal | `Ctrl+Shift+V` |

**If paste doesn't work:** right-click → Paste. The PSI browser terminal can be finicky.

---

## 10. Using the Documentation Tab

You have ONE extra tab for kubernetes.io:

**Quick search targets:**
| Need | Search For |
|------|-----------|
| NetworkPolicy YAML | "network policies" |
| PSA/PSS | "pod security admission" |
| RBAC | "rbac" |
| Audit Logging | "auditing" |
| Encryption at Rest | "encrypt data" |
| SecurityContext | "security context" |
| AppArmor | "apparmor" |
| Seccomp | "seccomp" |
| Admission Controllers | "admission controllers" |
| Ingress TLS | "ingress" → look for TLS section |

---

## 11. Exam Day Checklist

```
□ PSI Secure Browser installed and tested
□ Government photo ID ready (matches registration name)
□ Room cleared (no papers, phones, extra monitors)
□ Water in clear container (optional)
□ Webcam and microphone tested
□ Wired internet (recommended)
□ All applications closed, notifications disabled
□ Second monitor unplugged (not just off)
□ Aliases memorized (type without looking)
□ vim settings memorized
□ Mental models for each pattern reviewed
□ 20-30 minutes buffer for check-in
```

---

## 12. Quick Reference — Most Used Commands

```bash
# === CONTEXT ===
k config use-context <ctx>
k config set-context --current --namespace=<ns>

# === RBAC ===
k create sa <name> -n <ns>
k create role <name> --verb=get,list --resource=pods -n <ns>
k create rolebinding <name> --role=<role> --serviceaccount=<ns>:<sa> -n <ns>
k create clusterrole <name> --verb=get,list --resource=nodes
k create clusterrolebinding <name> --clusterrole=<cr> --user=<user>
k auth can-i <verb> <resource> --as=<user> -n <ns>

# === NETWORK POLICIES ===
k get netpol -n <ns>
k describe netpol <name> -n <ns>

# === PSA ===
k label namespace <ns> pod-security.kubernetes.io/enforce=restricted

# === SECRETS ===
k create secret generic <name> --from-literal=key=val -n <ns>
k create secret tls <name> --cert=tls.crt --key=tls.key -n <ns>

# === SCANNING ===
trivy image --severity HIGH,CRITICAL <image>
trivy image --format cyclonedx -o sbom.json <image>
kube-bench run --targets=master
kubesec scan pod.yaml

# === DEBUGGING ===
k describe pod <pod> -n <ns>
k logs <pod> -n <ns>
crictl ps -a | grep apiserver
ps -ef | grep kube-apiserver
```
