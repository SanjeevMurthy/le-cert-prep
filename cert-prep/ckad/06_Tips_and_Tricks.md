# CKAD Tips and Tricks

Speed is everything on the CKAD. You have ~7 minutes per task. These tips can save you 30+ minutes across the exam.

---

## 1. Essential Aliases and Shell Setup

Run these **immediately** when the exam starts (takes 30 seconds, saves minutes):

```bash
# Core alias — saves thousands of keystrokes
alias k=kubectl

# Enable autocompletion for kubectl AND the alias
source <(kubectl completion bash)
complete -o default -F __start_kubectl k

# Shorter dry-run + YAML output
export do="--dry-run=client -o yaml"

# Quick namespace flag
alias kn='kubectl -n'

# Quick apply/delete
alias ka='kubectl apply -f'
alias kd='kubectl delete --force --grace-period=0'

# Quick get with more info
alias kgp='kubectl get pods'
alias kgd='kubectl get deployments'
alias kgs='kubectl get svc'
alias kgi='kubectl get ingress'
alias kgn='kubectl get networkpolicies'
```

### How to Use Them

```bash
# Instead of: kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
# Type:
k run nginx --image=nginx $do > pod.yaml

# Instead of: kubectl get pods -n my-namespace
# Type:
k get pods -n my-namespace

# Quick delete (no waiting)
kd pod/broken-pod -n debug
```

---

## 2. kubectl Autocompletion

Autocompletion is your best friend. It completes:
- Resource types (`po<TAB>` → `pods`)
- Resource names (`k get pod nginx<TAB>` → `k get pod nginx-deployment-abc123`)
- Flags (`--image<TAB>`, `--namespace<TAB>`)
- Namespaces, contexts, and more

```bash
# Already set up above, but if not:
source <(kubectl completion bash)
# For zsh:
source <(kubectl completion zsh)
```

**Pro tip:** Press TAB twice to see all completions. This is especially useful for remembering pod names.

---

## 3. Imperative Commands — Your Biggest Time Saver

Never write YAML from scratch when an imperative command exists. These are 3-5x faster.

### Creating Resources

```bash
# Pod
k run nginx --image=nginx:1.25
k run nginx --image=nginx:1.25 --port=80
k run nginx --image=nginx:1.25 -l app=web,tier=frontend
k run nginx --image=nginx:1.25 --env="DB_HOST=mysql" --env="DB_PORT=3306"

# Deployment
k create deployment web --image=nginx:1.25 --replicas=3
k create deployment web --image=nginx:1.25 --port=80

# Service (expose existing resource)
k expose deployment web --port=80 --target-port=8080
k expose deployment web --port=80 --type=NodePort
k expose pod nginx --port=80 --name=nginx-svc

# ConfigMap
k create configmap my-config --from-literal=key1=val1 --from-literal=key2=val2
k create configmap my-config --from-file=config.txt
k create configmap my-config --from-env-file=config.env

# Secret
k create secret generic my-secret --from-literal=user=admin --from-literal=pass=s3cret
k create secret tls my-tls --cert=tls.crt --key=tls.key

# ServiceAccount
k create serviceaccount my-sa -n my-namespace

# Job
k create job my-job --image=busybox -- echo "hello"

# CronJob
k create cronjob my-cron --image=busybox --schedule="*/5 * * * *" -- echo "tick"

# Role & RoleBinding
k create role pod-reader --verb=get,list,watch --resource=pods
k create rolebinding pod-reader-binding --role=pod-reader --serviceaccount=default:my-sa

# ClusterRole & ClusterRoleBinding
k create clusterrole node-reader --verb=get,list --resource=nodes
k create clusterrolebinding node-reader-binding --clusterrole=node-reader --user=jane

# Namespace
k create namespace my-ns

# ResourceQuota
k create quota my-quota --hard=pods=10,requests.cpu=4,requests.memory=8Gi

# Ingress (if supported in your version)
k create ingress my-ingress --rule="host/path=svc:port"
```

### Generating YAML Templates

The `--dry-run=client -o yaml` pattern generates YAML without creating the resource:

```bash
# Generate pod YAML
k run nginx --image=nginx $do > pod.yaml

# Generate deployment YAML
k create deployment web --image=nginx $do > deploy.yaml

# Generate service YAML
k expose deployment web --port=80 $do > svc.yaml

# Generate job YAML
k create job test --image=busybox $do -- echo hello > job.yaml

# Then edit the YAML to add what you need (probes, volumes, etc.)
vi pod.yaml
k apply -f pod.yaml
```

---

## 4. vim Essentials

The exam terminal uses `vi`/`vim`. Know these basics:

### Must-Know Commands

```
i          → Insert mode (start typing)
ESC        → Back to normal mode
:wq        → Save and quit
:q!        → Quit without saving
dd         → Delete current line
yy         → Copy current line
p          → Paste below
u          → Undo
/pattern   → Search forward
n          → Next search result
:set nu    → Show line numbers
:set paste → Enable paste mode (preserves indentation when pasting)
```

### YAML-Friendly vim Settings

Add these to make YAML editing easier:

```bash
# Run once at exam start:
cat <<'EOF' >> ~/.vimrc
set tabstop=2
set shiftwidth=2
set expandtab
set autoindent
set paste
EOF
```

This ensures:
- Tab = 2 spaces (YAML standard)
- Auto-indentation follows current line
- Pasted content keeps its formatting

### Quick Editing Tricks

```
:.,$d      → Delete from current line to end of file
dG         → Delete from current line to end of file (normal mode)
gg         → Go to first line
G          → Go to last line
:5         → Go to line 5
v + select + d → Visual delete
```

---

## 5. YAML Editing Workflow

### The Fastest Workflow

1. Generate YAML with imperative command + `$do`
2. Redirect to a file
3. Edit only what you need to add
4. Apply

```bash
# Example: Create a pod with a liveness probe
k run probe-pod --image=nginx --port=80 $do > /tmp/pod.yaml
vi /tmp/pod.yaml
# Add the livenessProbe section
k apply -f /tmp/pod.yaml
```

### Common Additions to Generated YAML

Most tasks require adding one or more of these to a generated template:

| What to Add | Where in YAML |
|-------------|---------------|
| Liveness/Readiness probe | `spec.containers[].livenessProbe` |
| Resources (requests/limits) | `spec.containers[].resources` |
| Environment variables | `spec.containers[].env` |
| envFrom (ConfigMap/Secret) | `spec.containers[].envFrom` |
| Volume mounts | `spec.containers[].volumeMounts` |
| Volumes | `spec.volumes` |
| SecurityContext | `spec.securityContext` or `spec.containers[].securityContext` |
| ServiceAccount | `spec.serviceAccountName` |
| Init containers | `spec.initContainers` |
| Node selector | `spec.nodeSelector` |

### Using kubectl edit

For modifying existing resources:

```bash
k edit deployment web -n production
# Opens in vim — make changes, save, and it applies immediately
```

---

## 6. Context and Namespace Switching

**Critical:** Every task specifies a context and namespace. ALWAYS switch first.

```bash
# Switch context (cluster)
k config use-context <context-name>

# Set default namespace for current context
k config set-context --current --namespace=<namespace>

# Or just use -n flag with every command
k get pods -n <namespace>
```

**Tip:** Setting the default namespace saves you from typing `-n` repeatedly for multi-step tasks in the same namespace.

---

## 7. Finding Information Fast in Kubernetes Docs

During the exam, you have access to kubernetes.io/docs. Use the search bar efficiently:

### Quick Search Patterns

| Need | Search For |
|------|------------|
| NetworkPolicy YAML | "networkpolicy" → Tasks → Network Policies |
| Probe configuration | "configure liveness" |
| SecurityContext | "security context" |
| RBAC setup | "rbac" |
| PV/PVC | "persistent volumes" |
| Ingress | "ingress" → Concepts → Ingress |
| ConfigMap | "configmap" |
| CronJob | "cronjob" |

### Copy-Paste from Docs

1. Find the relevant page
2. Look for the YAML example
3. Copy the YAML
4. Paste into your terminal: `cat <<'EOF' > /tmp/resource.yaml` ... paste ... `EOF`
5. Edit as needed
6. Apply

---

## 8. Using kubectl explain

Don't remember a field name? Use `kubectl explain`:

```bash
# Top-level fields
k explain pod.spec

# Nested fields
k explain pod.spec.containers.livenessProbe
k explain pod.spec.securityContext
k explain deployment.spec.strategy
k explain networkpolicy.spec

# Recursive (shows everything)
k explain pod.spec --recursive | grep -i volume
k explain deployment.spec.strategy --recursive
```

This is faster than searching docs for field names.

---

## 9. Time Management Strategy

### The 2-Pass Approach

```mermaid
flowchart TD
    Start["Exam Starts\n(2 hours)"] --> Setup["Setup Aliases & vim\n(~1 min)"]
    Setup --> Task["Next Task"]

    Task --> Read["Read Full Task"]
    Read --> Switch["Switch Context\n& Namespace"]
    Switch --> Assess{"Difficulty?"}

    Assess -->|"Easy\n< 5 min"| Do["Complete Task"]
    Assess -->|"Stuck > 3 min"| Flag["Flag & Skip"]

    Do --> Verify["Verify Solution"]
    Verify --> More{"More\nTasks?"}
    Flag --> More

    More -->|"Yes"| Task
    More -->|"No (Pass 1 done)"| Pass2["Pass 2: Flagged Tasks\n(~30 min remaining)"]

    Pass2 --> Finish(("Submit"))

    style Start fill:#3498db,color:#fff
    style Flag fill:#f39c12,color:#fff
    style Do fill:#2ecc71,color:#fff
    style Finish fill:#2ecc71,color:#fff,stroke-width:3px
```

**Pass 1 (90 minutes):** Go through all tasks sequentially.
- If a task takes <5 minutes → do it
- If you're stuck >3 minutes → flag it and move on
- Aim to complete 12-14 tasks in Pass 1

**Pass 2 (30 minutes):** Return to flagged tasks.
- You now have context from completing other tasks
- Focus on partial credit — even an incomplete answer may score points

### Time Allocation by Task Type

| Task Type | Target Time |
|-----------|-------------|
| Simple resource creation (Pod, ConfigMap, Secret) | 3-4 min |
| Deployment with update/rollback | 5-6 min |
| Multi-container Pod or Ingress/NetworkPolicy | 6-8 min |
| Debugging / troubleshooting | 5-7 min |
| RBAC setup | 4-5 min |

### Red Flags — You're Spending Too Long

- Writing YAML from scratch → Use imperative commands
- Searching docs for >2 minutes → Try `kubectl explain` instead
- Debugging your own YAML indentation → Use `kubectl apply` error messages to pinpoint issues
- Trying to make it perfect → Good enough = passing

---

## 10. Quick Debugging Commands

```bash
# Why is my pod not running?
k describe pod <pod> -n <ns>        # Check Events section at the bottom
k logs <pod> -n <ns>                # Application logs
k logs <pod> -n <ns> --previous     # Logs from crashed container
k get events -n <ns> --sort-by=.metadata.creationTimestamp

# Why is my service not working?
k get endpoints <svc> -n <ns>       # Empty = selector mismatch
k describe svc <svc> -n <ns>       # Check selector
k get pods -n <ns> --show-labels   # Compare with service selector

# Resource usage
k top pods -n <ns> --sort-by=cpu
k top pods -n <ns> --sort-by=memory

# Quick pod test
k run test --image=busybox --rm -it -- wget -qO- http://<svc>
k run test --image=busybox --rm -it -- nslookup <svc>
```

---

## 11. PSI Secure Browser Tips

### Before the Exam
- Install PSI Secure Browser and test it days before
- Clear your desk completely — nothing except computer, keyboard, mouse, water in a clear container
- Ensure your webcam and microphone work
- Have your government-issued photo ID ready
- Use wired internet if possible (WiFi drops can cause issues)
- Close ALL other applications

### During Check-In
- Allow 20-30 minutes for check-in (it's slow)
- You'll need to show your room with your webcam
- Show your desk, under your desk, walls
- Remove all papers, books, phones from the room
- Second monitors must be unplugged (not just turned off)

### During the Exam
- The terminal may lag slightly — type carefully and wait for responses
- Use `Ctrl+Shift+V` to paste in the terminal (not `Ctrl+V`)
- Copy from docs tab works with `Ctrl+C`, then paste in terminal with `Ctrl+Shift+V`
- You can open ONE extra browser tab for kubernetes.io docs
- Don't panic if the environment feels slow — everyone experiences this
- The notepad feature exists but most candidates don't use it

### Known Issues
- Terminal paste sometimes doesn't work → type `Ctrl+Shift+V` or right-click paste
- Browser may feel sluggish → be patient between keystrokes
- If your connection drops briefly, you usually get reconnected without losing progress
- The proctor may message you → check the chat if notified

---

## 12. Quick Reference — Most Used Commands

```bash
# === PODS ===
k run nginx --image=nginx
k get pods -A                       # All namespaces
k get pods -o wide                  # Shows node, IP
k delete pod nginx --force --grace-period=0

# === DEPLOYMENTS ===
k create deploy web --image=nginx --replicas=3
k scale deploy web --replicas=5
k set image deploy/web nginx=nginx:1.25
k rollout status deploy/web
k rollout undo deploy/web
k rollout history deploy/web

# === SERVICES ===
k expose deploy web --port=80
k expose deploy web --port=80 --type=NodePort

# === CONFIG ===
k create cm my-cm --from-literal=k=v
k create secret generic my-s --from-literal=k=v

# === RBAC ===
k create sa my-sa
k create role my-r --verb=get --resource=pods
k create rolebinding my-rb --role=my-r --serviceaccount=default:my-sa
k auth can-i get pods --as=system:serviceaccount:default:my-sa

# === JOBS ===
k create job my-j --image=busybox -- echo hello
k create cj my-cj --image=busybox --schedule="* * * * *" -- echo hi

# === DEBUG ===
k describe pod <pod>
k logs <pod> -c <container>
k exec -it <pod> -- /bin/sh
k top pods --sort-by=cpu

# === CONTEXT ===
k config use-context <ctx>
k config set-context --current --namespace=<ns>
```

---

## 13. Exam Day Checklist

```
□ PSI Secure Browser installed and tested
□ Government photo ID ready
□ Room cleared (no papers, phones, extra screens)
□ Water in clear container (optional)
□ Webcam and microphone tested
□ Wired internet (recommended)
□ All other applications closed
□ Bathroom visit before starting
□ 20-30 minutes buffer for check-in
□ Know your aliases (practice typing them)
□ vim settings memorized (tabstop, shiftwidth, expandtab)
```
