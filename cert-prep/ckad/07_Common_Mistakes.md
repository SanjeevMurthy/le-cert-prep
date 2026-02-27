# CKAD Common Mistakes

The top 15 mistakes candidates make on the CKAD exam, sourced from candidate testimonials and exam experience reports. Each includes the technical explanation and how to avoid it.

---

## Mistake 1: Not Switching Context/Namespace

**What happens:** You complete a task in the wrong cluster or namespace. The solution is technically correct but scores zero because the resources are in the wrong place.

**Why it happens:** In the rush of the exam, candidates start typing kubectl commands immediately without reading the task header that specifies `Context: k8s-cluster2` and `Namespace: production`.

**How to avoid it:**
```bash
# ALWAYS do this first for every task
kubectl config use-context <context-from-task>

# Option A: Set default namespace
kubectl config set-context --current --namespace=<namespace-from-task>

# Option B: Use -n flag with every command
kubectl get pods -n <namespace>
```

**Make it a habit:** Read context + namespace → switch → then start working.

---

## Mistake 2: Writing YAML from Scratch

**What happens:** You spend 10+ minutes writing a Deployment YAML from memory, get the indentation wrong, and waste time debugging syntax errors.

**Why it happens:** Candidates over-prepare with YAML writing and under-prepare with imperative commands.

**How to avoid it:**
```bash
# Generate templates imperatively
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
kubectl create deployment web --image=nginx --dry-run=client -o yaml > deploy.yaml

# Then edit only what you need to add
vi deploy.yaml
```

**Rule of thumb:** If a `kubectl create` or `kubectl run` command exists for it, use it. Only write YAML manually for fields that can't be set imperatively (probes, volumes, security contexts).

---

## Mistake 3: Confusing `port` and `targetPort` in Services

**What happens:** Your Service is created but traffic doesn't reach the pods because port mapping is wrong.

**Technical explanation:**
- `port`: The port the Service listens on (what clients connect to)
- `targetPort`: The port on the container the traffic is forwarded to
- `nodePort`: The port exposed on each node (NodePort type only, range 30000-32767)

```yaml
spec:
  ports:
  - port: 80         # Service listens on 80
    targetPort: 8080  # Forwards to container port 8080
    nodePort: 30080   # Exposed on node (NodePort only)
```

**How to avoid it:**

```mermaid
flowchart LR
    Client(("Client")) -->|"port: 80"| Service["Service\n:80"]
    Service -->|"targetPort: 8080"| Container["Container\n:8080"]
    Node(("Node IP")) -.->|"nodePort: 30080\n(NodePort only)"| Service

    style Client fill:#3498db,color:#fff
    style Service fill:#f39c12,color:#fff
    style Container fill:#2ecc71,color:#fff
    style Node fill:#95a5a6,color:#fff
```

If `targetPort` is omitted, it defaults to `port`.

---

## Mistake 4: Forgetting restartPolicy for Jobs

**What happens:** Your Job YAML fails to apply with an error about `restartPolicy`.

**Technical explanation:** Jobs and CronJobs only support `restartPolicy: Never` or `restartPolicy: OnFailure`. The default for pods is `Always`, which is invalid for Jobs.

```yaml
# WRONG — will error
spec:
  template:
    spec:
      containers: [...]
      # restartPolicy defaults to Always → Job rejected

# CORRECT
spec:
  template:
    spec:
      containers: [...]
      restartPolicy: Never  # or OnFailure
```

**How to avoid it:** When creating Job YAML, always explicitly set `restartPolicy: Never`.

---

## Mistake 5: NetworkPolicy Default Deny Confusion

**What happens:** You create a NetworkPolicy but pods can still communicate freely, or your deny-all policy accidentally blocks your app.

**Technical explanation:**
- **No NetworkPolicies exist** → ALL traffic is allowed (default Kubernetes behavior)
- **Any NetworkPolicy selects a pod** → That pod gets an implicit deny-all for the policy types specified. Only traffic matching a rule is allowed
- NetworkPolicies are **additive** — multiple policies combine with OR logic

```yaml
# This denies ALL ingress to pods labeled role=db
# because policyTypes includes Ingress but no ingress rules are specified
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-db-ingress
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
  - Ingress
  # No ingress rules → deny all ingress
```

**How to avoid it:**
- Empty `podSelector: {}` = selects ALL pods in the namespace
- If you specify `policyTypes: [Ingress]` with no `ingress:` rules → deny all ingress
- If you only specify `policyTypes: [Ingress]`, egress is unaffected (still allowed)

---

## Mistake 6: YAML Indentation Errors

**What happens:** `kubectl apply` fails with cryptic parsing errors. You spend 5+ minutes hunting for a misaligned field.

**Why it happens:** YAML is whitespace-sensitive. One extra or missing space breaks everything.

**How to avoid it:**

1. Set up vim properly at exam start:
```bash
echo 'set tabstop=2 shiftwidth=2 expandtab' >> ~/.vimrc
```

2. Use `kubectl apply` error messages — they tell you the line and field:
```
error: error parsing pod.yaml: error converting YAML to JSON: yaml: line 12: mapping values are not allowed in this context
```

3. Use `kubectl explain` to verify nesting:
```bash
kubectl explain pod.spec.containers.livenessProbe
```

4. When in doubt, generate YAML and compare structure.

---

## Mistake 7: Forgetting the API Group in RBAC Roles

**What happens:** Your Role doesn't grant the expected permissions because the API group is wrong or missing.

**Technical explanation:**
- Core resources (pods, services, configmaps, secrets) → API group: `""` (empty string)
- Deployments, ReplicaSets → API group: `apps`
- Jobs, CronJobs → API group: `batch`
- Ingress, NetworkPolicy → API group: `networking.k8s.io`

```yaml
# WRONG — deployments are NOT in the core API group
rules:
- apiGroups: [""]
  resources: ["deployments"]
  verbs: ["get"]

# CORRECT
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get"]
```

**How to avoid it:**
```bash
# Check which API group a resource belongs to
kubectl api-resources | grep deployment
# NAME          SHORTNAMES   APIVERSION   NAMESPACED   KIND
# deployments   deploy       apps/v1      true         Deployment
```

---

## Mistake 8: Not Verifying Your Work

**What happens:** You create a resource and move on without verifying it works. Later, the autograder marks it wrong because of a subtle error.

**How to avoid it:** Always verify after creating resources:

```bash
# Pod running?
kubectl get pod <name> -n <ns>

# Service has endpoints?
kubectl get endpoints <svc> -n <ns>

# ConfigMap data correct?
kubectl describe configmap <cm> -n <ns>

# Env vars loaded?
kubectl exec <pod> -n <ns> -- env | grep <KEY>

# Volume mounted?
kubectl exec <pod> -n <ns> -- ls <mount-path>

# RBAC working?
kubectl auth can-i <verb> <resource> -n <ns> --as=system:serviceaccount:<ns>:<sa>
```

**Budget 30-60 seconds for verification per task.** It catches errors that would cost you the entire task's points.

---

## Mistake 9: Confusing `command` and `args` with Docker's ENTRYPOINT and CMD

**What happens:** Your container runs the wrong command or fails to start because the override mapping is wrong.

**Technical explanation:**

| Docker | Kubernetes | Description |
|--------|-----------|-------------|
| `ENTRYPOINT` | `command` | The executable to run |
| `CMD` | `args` | Arguments passed to the executable |

- Setting `command` in K8s **overrides** the Docker `ENTRYPOINT`
- Setting `args` in K8s **overrides** the Docker `CMD`
- If you set `command`, the Docker `CMD` is ignored entirely

```yaml
# Equivalent to: docker run nginx sh -c "echo hello && sleep 3600"
containers:
- name: nginx
  image: nginx
  command: ["sh", "-c"]          # overrides ENTRYPOINT
  args: ["echo hello && sleep 3600"]  # overrides CMD
```

**How to avoid it:** Remember: Kubernetes `command` = Docker `ENTRYPOINT`, Kubernetes `args` = Docker `CMD`.

---

## Mistake 10: Spending Too Long on One Task

**What happens:** You spend 15 minutes on a hard task, then run out of time with 4 easy tasks unanswered.

**Why it happens:** Tunnel vision. You feel like you're "almost there" and keep trying.

**How to avoid it:**
- **Strict 8-minute rule**: If you've spent 8 minutes on a task, flag it and move on
- Easy tasks are worth the same as hard tasks — do them first
- The 2-pass strategy: complete easy tasks first, return to hard ones
- You need 66% to pass — you can skip 5-6 tasks and still pass

---

## Mistake 11: Not Using `--force --grace-period=0` for Deletes

**What happens:** You delete a pod and wait 30+ seconds for graceful shutdown, wasting precious exam time.

**How to avoid it:**
```bash
# Slow (waits for graceful termination)
kubectl delete pod nginx -n test

# Fast (immediate deletion)
kubectl delete pod nginx -n test --force --grace-period=0
```

**Alias it:**
```bash
alias kd='kubectl delete --force --grace-period=0'
kd pod/nginx -n test
```

**Note:** Only use `--force` when you need to delete and recreate. Don't use it on production-like tasks where graceful shutdown matters.

---

## Mistake 12: Forgetting `-c <container>` for Multi-Container Pods

**What happens:** `kubectl logs` or `kubectl exec` fails with "a]container name must be specified" error.

**Technical explanation:** When a pod has multiple containers, kubectl doesn't know which one you mean:

```bash
# WRONG — error if pod has multiple containers
kubectl logs multi-pod -n test

# CORRECT — specify the container
kubectl logs multi-pod -n test -c app
kubectl logs multi-pod -n test -c sidecar

# Same for exec
kubectl exec -it multi-pod -n test -c app -- /bin/sh
```

**How to avoid it:**
- If a task involves multi-container pods, always use `-c`
- Use `kubectl describe pod <pod>` to see container names

---

## Mistake 13: Wrong Ingress pathType

**What happens:** Your Ingress routing doesn't work as expected because pathType matching is wrong.

**Technical explanation:**
- `Exact`: Matches the URL path exactly. `/foo` matches `/foo` only, NOT `/foo/bar` or `/foobar`
- `Prefix`: Matches based on URL path prefix split by `/`. `/foo` matches `/foo` AND `/foo/bar`, but NOT `/foobar`
- `ImplementationSpecific`: Matching depends on the IngressClass

**Common trap:** `Prefix` with path `/foo` does NOT match `/foobar` (it's not a string prefix — it's a path segment prefix). But it DOES match `/foo/` and `/foo/anything`.

```yaml
# This matches /api, /api/, /api/v1, /api/users/123
# But NOT /apikey or /api-v2
- path: /api
  pathType: Prefix
```

**How to avoid it:** Use `Prefix` for most cases. Use `Exact` only when the task explicitly requires exact matching. Read the task carefully for which pathType to use.

---

## Mistake 14: SecurityContext at Wrong Level

**What happens:** Your security settings don't take effect because they're at the pod level when they should be at the container level, or vice versa.

**Technical explanation:**

| Setting | Pod Level | Container Level |
|---------|-----------|-----------------|
| `runAsUser` | Yes | Yes (overrides pod) |
| `runAsGroup` | Yes | Yes (overrides pod) |
| `fsGroup` | **Pod only** | No |
| `runAsNonRoot` | Yes | Yes |
| `readOnlyRootFilesystem` | No | **Container only** |
| `capabilities` | No | **Container only** |
| `allowPrivilegeEscalation` | No | **Container only** |

```yaml
spec:
  securityContext:          # Pod level
    runAsUser: 1000
    fsGroup: 2000           # Only works here
  containers:
  - name: app
    securityContext:        # Container level (overrides pod level)
      readOnlyRootFilesystem: true    # Only works here
      capabilities:                    # Only works here
        drop: ["ALL"]
```

```mermaid
flowchart TD
    subgraph pod ["Pod Level (spec.securityContext)"]
        runAsUser_p["runAsUser"]
        runAsGroup_p["runAsGroup"]
        fsGroup["fsGroup ⚠️ Pod ONLY"]
        runAsNonRoot_p["runAsNonRoot"]
    end

    subgraph container ["Container Level (spec.containers[].securityContext)"]
        runAsUser_c["runAsUser (overrides pod)"]
        runAsGroup_c["runAsGroup (overrides pod)"]
        runAsNonRoot_c["runAsNonRoot"]
        readOnly["readOnlyRootFilesystem ⚠️ Container ONLY"]
        caps["capabilities ⚠️ Container ONLY"]
        noEscalate["allowPrivilegeEscalation ⚠️ Container ONLY"]
    end

    style fsGroup fill:#e74c3c,color:#fff
    style readOnly fill:#e74c3c,color:#fff
    style caps fill:#e74c3c,color:#fff
    style noEscalate fill:#e74c3c,color:#fff
    style pod fill:#eaf2f8,stroke:#3498db
    style container fill:#fef9e7,stroke:#f39c12
```

**How to avoid it:** `capabilities` and `readOnlyRootFilesystem` → container level. `fsGroup` → pod level. Everything else → either level (container overrides pod).

---

## Mistake 15: Not Reading the Full Task Before Starting

**What happens:** You create a resource, then realize the task had additional requirements you missed. You waste time deleting and recreating.

**Why it happens:** Exam pressure makes candidates start typing immediately after reading the first sentence.

**How to avoid it:**
1. Read the **entire** task (takes 15-20 seconds)
2. Mentally note all requirements (namespace, labels, specific ports, probes, etc.)
3. Plan your approach (imperative command? YAML? edit existing?)
4. Then start executing

**Example of a trap:**
> Create a Pod named `web` with image `nginx:1.25` in namespace `prod`. The pod should run as user 1000, have a liveness probe on port 80 path `/health`, and mount a ConfigMap named `web-config` at `/etc/config`.

If you just create `kubectl run web --image=nginx:1.25 -n prod`, you'll need to edit the YAML for three more things. Better to generate the template first, add everything, then apply once.

---

## Summary Table

| # | Mistake | Impact | Fix |
|---|---------|--------|-----|
| 1 | Wrong context/namespace | Total task failure | Switch context FIRST |
| 2 | Writing YAML from scratch | 5-10 min wasted | Use imperative + `$do` |
| 3 | port vs targetPort confusion | Service doesn't route | Client→port→Service→targetPort→Container |
| 4 | Wrong Job restartPolicy | Apply fails | Always set `restartPolicy: Never` |
| 5 | NetworkPolicy defaults | Security misconfigured | Know implicit deny behavior |
| 6 | YAML indentation | Apply fails | Set up vim, use generated templates |
| 7 | Wrong RBAC API group | Permissions don't work | Check with `kubectl api-resources` |
| 8 | Not verifying work | Silent failures | Always verify after creating |
| 9 | command/args confusion | Container fails | command=ENTRYPOINT, args=CMD |
| 10 | Too long on one task | Run out of time | 8-minute rule, flag and move on |
| 11 | Slow pod deletion | Time wasted | `--force --grace-period=0` |
| 12 | Missing `-c` flag | Command fails | Always specify container in multi-container pods |
| 13 | Wrong pathType | Routing broken | Prefix = path segment prefix, not string prefix |
| 14 | SecurityContext wrong level | Settings ignored | Capabilities → container; fsGroup → pod |
| 15 | Not reading full task | Rework needed | Read everything before typing |
