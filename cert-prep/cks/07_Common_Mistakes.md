# CKS Common Mistakes

The top 15 mistakes candidates make on the CKS exam, sourced from candidate testimonials and exam experience reports. Each includes the technical explanation and how to avoid it.

---

## Mistake 1: Forgetting to Mount hostPath Volumes in API Server Manifest

**What happens:** You add a flag like `--audit-policy-file` or `--encryption-provider-config` to the API server manifest, but the API server fails to restart because the referenced file isn't accessible inside the static pod.

**Why it happens:** The kube-apiserver runs as a static pod. Any file path referenced in its flags must be mounted as a hostPath volume. Candidates remember to add the flag but forget the volume + volumeMount.

**How to avoid it:**

```mermaid
flowchart TD
    Flag["Add flag to API server\n(e.g., --audit-policy-file)"] --> Volume["Add hostPath volume\nfor the directory"]
    Volume --> Mount["Add volumeMount\nfor the container"]
    Mount --> Save["Save manifest"]
    Save --> Verify["Verify with\nps -ef | grep kube-apiserver"]

    style Flag fill:#3498db,color:#fff
    style Volume fill:#e74c3c,color:#fff
    style Mount fill:#e74c3c,color:#fff
    style Verify fill:#2ecc71,color:#fff
```

Every time you add a file-path flag, immediately add:
```yaml
# Volume
- name: my-config
  hostPath:
    path: /etc/kubernetes/my-dir
    type: DirectoryOrCreate

# VolumeMount
- name: my-config
  mountPath: /etc/kubernetes/my-dir
  readOnly: true
```

---

## Mistake 2: Running Trivy on the Wrong Node

**What happens:** You scan an image with Trivy but get "command not found" or scan the wrong image because you're on the wrong node.

**Why it happens:** Trivy is typically installed on specific nodes. The exam question will specify where to run the scan (e.g., "on the control plane node"). Candidates skip this detail and run commands from wherever they are.

**How to avoid it:**
1. Read the question carefully — note which node has Trivy
2. SSH to that node before running the scan
3. After scanning, SSH back if needed

```bash
# Read the question: "Trivy is installed on controlplane"
ssh controlplane
trivy image --severity HIGH,CRITICAL nginx:1.21
```

---

## Mistake 3: Using PSP Habits Instead of PSA

**What happens:** You try to create a PodSecurityPolicy resource and it fails because PSP was removed in Kubernetes v1.25.

**Why it happens:** Older study materials and muscle memory from CKA prep that included PSP. The CKS was overhauled in October 2024 to replace PSP with PSA.

**How to avoid it:**

PSA uses **namespace labels**, not policy objects:

```bash
# This is how you enforce security standards in 2025/2026
kubectl label namespace production \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/warn=restricted
```

**There are no policy objects to create.** If you find yourself writing a YAML manifest for a security policy that enforces pod restrictions, you're likely thinking of the old PSP approach. Use namespace labels instead.

---

## Mistake 4: Not Switching Context Before Each Task

**What happens:** You complete a task perfectly, but in the wrong cluster or namespace. Zero points.

**Why it happens:** Under exam pressure, candidates jump straight to solving without reading the context/namespace header.

**How to avoid it:**
```bash
# FIRST thing for every task
kubectl config use-context <context-from-task>
kubectl config set-context --current --namespace=<namespace-from-task>
```

Make this automatic. Context → Namespace → Solve.

---

## Mistake 5: Manually Restarting Services After Manifest Edit

**What happens:** After editing `/etc/kubernetes/manifests/kube-apiserver.yaml`, you run `systemctl restart kube-apiserver` or `kubectl delete pod`. This causes confusion and wastes time.

**Why it happens:** Instinct from managing regular services. But the API server is a **static pod** managed by the kubelet.

**How to avoid it:**
- Save the manifest file → the kubelet automatically detects the change and restarts the pod
- Wait 10-30 seconds
- Verify: `ps -ef | grep kube-apiserver | grep <flag>`
- If it doesn't come back, your YAML has a syntax error — fix it

**Never** use `systemctl restart` for the API server. **Never** use `kubectl` to manage it (the API server might be down after your edit, so kubectl won't work anyway).

---

## Mistake 6: Overdesigning NetworkPolicies

**What happens:** You create a complex NetworkPolicy with multiple ingress and egress rules when the question only asks for a simple allow or deny.

**Why it happens:** Candidates overthink security implications and try to be thorough. But the exam only scores what's asked.

**How to avoid it:**
- Read what's asked: "deny all ingress" = 5-line YAML
- Start with the simplest policy that satisfies the requirement
- Test connectivity if possible, then move on
- Don't add egress rules unless the question explicitly asks for them

```yaml
# "Deny all ingress to pods in namespace X" — this is it:
spec:
  podSelector: {}
  policyTypes:
  - Ingress
```

---

## Mistake 7: Confusing Falco Rule Syntax

**What happens:** Your Falco rule doesn't trigger because of a syntax error in the condition, wrong field names, or incorrect priority level.

**Why it happens:** Falco uses its own filter language. Candidates confuse it with regex, kubectl output fields, or general Linux commands.

**How to avoid it:**

Know the exact Falco syntax:

```yaml
- rule: My Rule Name
  desc: What this rule detects
  condition: >
    spawned_process and container and proc.name=bash
  output: >
    Alert message (container=%container.name proc=%proc.name user=%user.name)
  priority: WARNING
  tags: [container]
```

Key points:
- `condition` uses Falco filter syntax, not regex
- Common macros: `spawned_process`, `container`, `open_read`, `open_write`
- Common fields: `proc.name`, `fd.name`, `container.name`, `user.name`
- Priority values: EMERGENCY, ALERT, CRITICAL, ERROR, WARNING, NOTICE, INFORMATIONAL, DEBUG
- Output uses `%field.name` format (with %)

---

## Mistake 8: Not Verifying After API Server Changes

**What happens:** You edit the API server manifest and move to the next task, assuming it worked. Later, you realize the API server never restarted because of a YAML error.

**Why it happens:** Time pressure makes candidates skip verification.

**How to avoid it:**

After every API server manifest change:
```bash
# Wait 10-30 seconds, then:
ps -ef | grep kube-apiserver | grep <flag-you-changed>

# If the API server didn't come back:
crictl ps -a | grep apiserver
crictl logs <container-id>

# Common fix: YAML syntax error in the manifest
vi /etc/kubernetes/manifests/kube-apiserver.yaml
```

The 30 seconds spent verifying saves you from losing an entire task worth of points.

---

## Mistake 9: Forgetting AppArmor Profile Must Be on the Node

**What happens:** You create a pod with an AppArmor annotation, but the pod fails to schedule because the AppArmor profile isn't loaded on the node where it runs.

**Why it happens:** Candidates load the profile on the control plane but the pod gets scheduled to a worker node.

**How to avoid it:**
1. SSH to the **correct node** (where the pod will run)
2. Load the profile: `apparmor_parser -q /etc/apparmor.d/<profile>`
3. Verify: `aa-status | grep <profile-name>`
4. Create the pod with `nodeName` if needed to ensure it lands on the right node

```yaml
# The annotation references the CONTAINER name, not the pod name
metadata:
  annotations:
    container.apparmor.security.beta.kubernetes.io/<container-name>: localhost/<profile-name>
```

---

## Mistake 10: Spending Too Long on One Task

**What happens:** You spend 15 minutes on a complex encryption-at-rest task and run out of time with 4 easy tasks unanswered.

**Why it happens:** Tunnel vision. You feel "almost there" and keep trying. The CKS especially triggers this because many tasks involve multiple steps.

**How to avoid it:**

```mermaid
flowchart LR
    Timer{{"3 min\nstuck?"}} -->|"Yes"| Flag["Flag it\nMove on"]
    Timer -->|"No"| Continue["Keep\nworking"]
    Flag --> Next["Do easier\ntasks first"]
    Next --> Return["Come back\nwith fresh eyes"]

    style Timer fill:#f39c12,color:#fff
    style Flag fill:#e74c3c,color:#fff
    style Continue fill:#2ecc71,color:#fff
```

- **Strict 8-minute rule:** If you've spent 8 minutes, flag and move
- You need 67% to pass — you can skip 5-6 tasks and still pass
- Easy tasks (RBAC, PSA labels, simple NetworkPolicy) are worth points too
- The 2-pass strategy: complete easy tasks first, return to hard ones

---

## Mistake 11: Wrong Encryption at Rest Setup

**What happens:** You configure encryption at rest but secrets are still stored in plaintext in etcd.

**Why it happens:** Multiple steps must all be correct: the EncryptionConfiguration file, the API server flag, the volume mount, AND re-encrypting existing secrets.

**How to avoid it:**

The complete checklist:
1. Create `/etc/kubernetes/encryption/config.yaml` with correct EncryptionConfiguration
2. Add `--encryption-provider-config=/etc/kubernetes/encryption/config.yaml` to API server
3. Add hostPath volume for `/etc/kubernetes/encryption`
4. Add volumeMount for the same path
5. Wait for API server restart
6. Verify: create a new secret, check etcd with `etcdctl get ... | hexdump -C`
7. **Existing secrets are NOT re-encrypted automatically** — if asked, run:
   ```bash
   kubectl get secrets --all-namespaces -o json | kubectl replace -f -
   ```

---

## Mistake 12: Confusing Docker Daemon vs Kubernetes Objects

**What happens:** You try to fix a Docker security issue using kubectl commands.

**Why it happens:** Candidates are so focused on Kubernetes that they forget some CKS tasks target the container runtime directly.

**How to avoid it:**

If the question mentions Docker daemon, TCP listeners, docker.sock, or docker group:
- You're working at the **host level**, not Kubernetes
- Edit `/etc/docker/daemon.json` or systemd overrides
- Restart: `systemctl restart docker`
- Don't use kubectl for this

```bash
# Docker daemon fix example:
# Remove TCP listener, keep only Unix socket
vi /etc/docker/daemon.json
# {"hosts": ["unix:///var/run/docker.sock"]}
systemctl daemon-reload
systemctl restart docker
```

---

## Mistake 13: Fixing More Than What's Asked (Trivy/kube-bench)

**What happens:** You scan an image and find 20 vulnerabilities, then spend time fixing all of them when the question only asked for CRITICAL ones.

**Why it happens:** Security instinct. Fixing everything feels like the right thing to do. But the exam only scores exactly what's asked.

**How to avoid it:**
- If the question says "fix HIGH and CRITICAL vulnerabilities" → only fix those
- If it says "save the scan output" → just save it, don't fix anything
- If it says "update to a version with no critical vulnerabilities" → find that version and update

```bash
# Only scan for what's asked
trivy image --severity CRITICAL nginx:1.19
# NOT: trivy image nginx:1.19  (shows everything, wastes time reading)
```

---

## Mistake 14: Incorrect seccomp Profile Path

**What happens:** The pod fails to start with a seccomp error because the profile path is wrong.

**Why it happens:** The `localhostProfile` path is relative to the kubelet's configured seccomp profile root, typically `/var/lib/kubelet/seccomp/`. Candidates either use an absolute path or forget the relative base.

**How to avoid it:**

```yaml
# Profile at /var/lib/kubelet/seccomp/profiles/audit.json
spec:
  securityContext:
    seccompProfile:
      type: Localhost
      localhostProfile: profiles/audit.json  # Relative to /var/lib/kubelet/seccomp/
```

- `type: RuntimeDefault` → no path needed (uses container runtime's default)
- `type: Localhost` → `localhostProfile` is relative to the kubelet's seccomp root
- `type: Unconfined` → no restrictions (insecure)

---

## Mistake 15: Not Reading the Full Task Before Starting

**What happens:** You create a resource, then realize the task had additional requirements you missed. You waste time deleting and recreating.

**Why it happens:** Exam pressure. CKS tasks are often multi-step and candidates start executing after reading the first sentence.

**How to avoid it:**
1. Read the **entire** task (15-20 seconds)
2. Note ALL requirements: node to SSH to, namespace, specific flags, file paths, verification steps
3. Plan your approach mentally
4. Then start executing

**Example trap:**
> On the control plane node, enable audit logging with the policy at `/etc/kubernetes/audit/policy.yaml`. Logs should go to `/var/log/kubernetes/audit.log` with max age 30 days and max backup 10. **Also ensure the API server's authorization mode is set to Node,RBAC.**

If you miss the last sentence, you'll lose points on a fix that takes 5 seconds.

---

## Summary Table

| # | Mistake | Impact | Fix |
|---|---------|--------|-----|
| 1 | Missing hostPath volumes | API server won't start | Always add volume + mount for new file paths |
| 2 | Trivy on wrong node | Command not found | SSH to the node specified in the question |
| 3 | PSP habits instead of PSA | Resource not found | Use namespace labels, not policy objects |
| 4 | Wrong context/namespace | Zero points | Switch context FIRST, every task |
| 5 | Manual service restart | Wasted time, confusion | Let kubelet handle static pod restarts |
| 6 | Overdesigned NetworkPolicies | Wasted time | Keep policies minimal — only what's asked |
| 7 | Bad Falco syntax | Rule doesn't trigger | Learn exact Falco filter language |
| 8 | No verification after changes | Silent failures | Always ps -ef, always check |
| 9 | AppArmor on wrong node | Pod won't schedule | Load profile on the node where pod runs |
| 10 | Too long on one task | Run out of time | 8-minute rule, flag and move |
| 11 | Incomplete encryption setup | Secrets still plaintext | Follow complete checklist |
| 12 | Docker vs Kubernetes confusion | Wrong approach | Docker issues = host-level fixes |
| 13 | Fixing more than asked | Wasted time | Only fix exactly what the question asks |
| 14 | Wrong seccomp path | Pod fails to start | localhostProfile is relative to kubelet root |
| 15 | Not reading full task | Rework needed | Read everything before typing |
