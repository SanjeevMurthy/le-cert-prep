# CKAD Probable Exam Questions

50 questions sourced from recent candidate reports, blogs, forums, killer.sh simulator leaks, and exam experience posts. Each includes a source citation, confidence level, and full solution.

> **Disclaimer:** These are reported/probable questions, not guaranteed to appear. The CKAD exam draws from a question bank, so exact questions vary between sittings. Focus on the patterns, not memorizing specific questions.
>
> **Confidence levels:**
> - **Verbatim** — exact question text from killer.sh simulator or candidate forum posts
> - **Paraphrased** — task described by candidates with enough detail to reconstruct
> - **Inferred** — task type consistently mentioned across multiple sources without specific details

---

## Domain 1: Application Environment, Configuration and Security (25%)

### PQ1. ConfigMap with Environment Variables and Volume Mount

**Source:** [Aravind Kumar — CKAD 2026 Exam Experience (Medium)](https://medium.com/@araviku04/ckad-2026-what-to-expect-how-i-passed-448f134ac8b5) — Reports ConfigMap tasks were common and straightforward.

**Task:** Create a ConfigMap named `webapp-config` in namespace `production` with:
- `DB_URL=jdbc:postgresql://db:5432/myapp`
- `CACHE_ENABLED=true`

Create a Pod named `webapp` using `nginx:1.25` that:
- Exposes `DB_URL` as an environment variable
- Mounts the entire ConfigMap at `/etc/config/`

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace production

kubectl create configmap webapp-config -n production \
  --from-literal=DB_URL="jdbc:postgresql://db:5432/myapp" \
  --from-literal=CACHE_ENABLED=true
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
  namespace: production
spec:
  containers:
  - name: webapp
    image: nginx:1.25
    env:
    - name: DB_URL
      valueFrom:
        configMapKeyRef:
          name: webapp-config
          key: DB_URL
    volumeMounts:
    - name: config-vol
      mountPath: /etc/config/
  volumes:
  - name: config-vol
    configMap:
      name: webapp-config
```

```bash
kubectl apply -f /tmp/webapp.yaml
kubectl exec webapp -n production -- env | grep DB_URL
kubectl exec webapp -n production -- cat /etc/config/CACHE_ENABLED
```
</details>

---

### PQ2. Secret with Volume Mount and Specific Permissions

**Source:** [DevOpsCube CKAD Study Guide](https://devopscube.com/ckad-exam-study-guide/) — Secrets with volume mounts are a staple question.

**Task:** Create a Secret named `app-credentials` in namespace `secure` with:
- `api-key=sk-abc123def456`
- `api-secret=supersecret789`

Create a Pod named `api-client` using `busybox:1.36` that mounts this Secret at `/etc/credentials/` with file permission `0400`. The pod should run `sleep 3600`.

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace secure

kubectl create secret generic app-credentials -n secure \
  --from-literal=api-key=sk-abc123def456 \
  --from-literal=api-secret=supersecret789
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api-client
  namespace: secure
spec:
  containers:
  - name: api-client
    image: busybox:1.36
    command: ["sleep", "3600"]
    volumeMounts:
    - name: creds
      mountPath: /etc/credentials/
      readOnly: true
  volumes:
  - name: creds
    secret:
      secretName: app-credentials
      defaultMode: 0400
```

```bash
kubectl apply -f /tmp/api-client.yaml
kubectl exec api-client -n secure -- ls -la /etc/credentials/
kubectl exec api-client -n secure -- cat /etc/credentials/api-key
```
</details>

---

### PQ3. SecurityContext with Non-Root User

**Source:** [CKAD Failed Attempt Lessons (Medium)](https://safeti.medium.com/ckad-preparation-guide-lessons-from-my-failed-attempt-e673c1b5118d) — SecurityContext questions tripped up the author.

**Task:** Modify an existing Pod `app-pod` in namespace `restricted` to:
- Run as user 2000 and group 3000
- Set fsGroup to 4000
- Use a read-only root filesystem
- Drop all capabilities and add only `NET_BIND_SERVICE`
- Mount writable emptyDir at `/tmp` and `/var/cache`

<details>
<summary><b>Solution</b></summary>

```bash
# Export existing pod
kubectl get pod app-pod -n restricted -o yaml > /tmp/app-pod.yaml

# Delete the old pod
kubectl delete pod app-pod -n restricted --force --grace-period=0

# Edit /tmp/app-pod.yaml — remove status, metadata.uid, metadata.resourceVersion, etc.
# Add security context and volumes:
```

```yaml
spec:
  securityContext:
    runAsUser: 2000
    runAsGroup: 3000
    fsGroup: 4000
  containers:
  - name: app
    # ... existing fields ...
    securityContext:
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
        add: ["NET_BIND_SERVICE"]
    volumeMounts:
    - name: tmp
      mountPath: /tmp
    - name: cache
      mountPath: /var/cache
  volumes:
  - name: tmp
    emptyDir: {}
  - name: cache
    emptyDir: {}
```

```bash
kubectl apply -f /tmp/app-pod.yaml
kubectl exec app-pod -n restricted -- id
```
</details>

---

### PQ4. RBAC — ServiceAccount with Role

**Source:** [GitHub jamesbuckett/ckad-tips](https://github.com/jamesbuckett/ckad-tips) — RBAC is frequently tested; know the imperative commands.

**Task:** In namespace `dev-team`:
1. Create a ServiceAccount `build-bot`
2. Create a Role `build-role` allowing `get`, `list`, `create` on `pods`, `deployments.apps`, and `services`
3. Bind the role to the ServiceAccount
4. Verify the ServiceAccount can create pods but cannot delete them

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace dev-team
kubectl create serviceaccount build-bot -n dev-team

# Create role (may need YAML for multiple API groups)
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: build-role
  namespace: dev-team
rules:
- apiGroups: [""]
  resources: ["pods", "services"]
  verbs: ["get", "list", "create"]
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "create"]
```

```bash
kubectl apply -f /tmp/build-role.yaml

kubectl create rolebinding build-binding -n dev-team \
  --role=build-role \
  --serviceaccount=dev-team:build-bot

# Verify
kubectl auth can-i create pods -n dev-team --as=system:serviceaccount:dev-team:build-bot
# yes
kubectl auth can-i delete pods -n dev-team --as=system:serviceaccount:dev-team:build-bot
# no
```
</details>

---

### PQ5. ResourceRequirements and LimitRange

**Source:** [Civo — Tips to Ace CKA and CKAD Exams](https://www.civo.com/learn/tips-to-ace-cka-and-ckad-exams) — Resource management questions appear frequently.

**Task:** In namespace `resource-mgmt`:
1. Create a LimitRange that sets default CPU request to 100m, default CPU limit to 500m
2. Create a Pod named `worker` with image `nginx:1.25` specifying CPU request 200m, memory request 128Mi, CPU limit 1, memory limit 512Mi
3. Verify the resource settings are applied

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace resource-mgmt
```

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: cpu-defaults
  namespace: resource-mgmt
spec:
  limits:
  - type: Container
    defaultRequest:
      cpu: "100m"
    default:
      cpu: "500m"
```

```bash
kubectl apply -f /tmp/limitrange.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: worker
  namespace: resource-mgmt
spec:
  containers:
  - name: worker
    image: nginx:1.25
    resources:
      requests:
        cpu: "200m"
        memory: "128Mi"
      limits:
        cpu: "1"
        memory: "512Mi"
```

```bash
kubectl apply -f /tmp/worker.yaml
kubectl describe pod worker -n resource-mgmt | grep -A 6 "Limits\|Requests"
```
</details>

---

### PQ6. ServiceAccount Token Automounting

**Source:** [Reddit r/kubernetes — CKAD exam tips thread](https://www.reddit.com/r/kubernetes/) — Multiple candidates report ServiceAccount token questions.

**Task:** Create a Pod named `no-token-pod` in namespace `secure` using `nginx:1.25` that:
- Uses the ServiceAccount `restricted-sa` (create it)
- Does NOT automount the ServiceAccount token

Verify no token is mounted in the pod.

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create serviceaccount restricted-sa -n secure
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: no-token-pod
  namespace: secure
spec:
  serviceAccountName: restricted-sa
  automountServiceAccountToken: false
  containers:
  - name: nginx
    image: nginx:1.25
```

```bash
kubectl apply -f /tmp/no-token.yaml

# Verify — directory should not exist or be empty
kubectl exec no-token-pod -n secure -- ls /var/run/secrets/kubernetes.io/serviceaccount/ 2>&1
# Should error or show nothing
```
</details>

---

## Domain 2: Application Design and Build (20%)

### PQ7. Sidecar Container for Log Shipping

**Source:** [Aravind Kumar — CKAD 2026](https://medium.com/@araviku04/ckad-2026-what-to-expect-how-i-passed-448f134ac8b5) — Multi-container patterns with shared volumes are heavily tested.

**Task:** Create a Pod named `log-shipper` in namespace `logging` with:
1. Container `app` running `busybox:1.36` that writes timestamped logs to `/var/log/app/output.log` every 3 seconds
2. Container `shipper` running `busybox:1.36` that tails `/var/log/app/output.log` and outputs to stdout

Both containers share a volume mounted at `/var/log/app`.

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace logging
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: log-shipper
  namespace: logging
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "while true; do echo \"$(date) - App log entry\" >> /var/log/app/output.log; sleep 3; done"]
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
  - name: shipper
    image: busybox:1.36
    command: ["sh", "-c", "tail -f /var/log/app/output.log"]
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
  volumes:
  - name: logs
    emptyDir: {}
```

```bash
kubectl apply -f /tmp/log-shipper.yaml
kubectl logs log-shipper -n logging -c shipper
```
</details>

---

### PQ8. CronJob with Specific Schedule

**Source:** [DevOpsCube CKAD Study Guide](https://devopscube.com/ckad-exam-study-guide/) — CronJobs are commonly tested; know the cron schedule format.

**Task:** Create a CronJob named `backup-job` in namespace `maintenance` that:
- Runs every 6 hours (at minute 0)
- Uses image `busybox:1.36`
- Runs `echo "Backup completed at $(date)"`
- Keeps 2 successful and 1 failed job in history
- Uses `Forbid` concurrency policy

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace maintenance

kubectl create cronjob backup-job -n maintenance \
  --image=busybox:1.36 \
  --schedule="0 */6 * * *" \
  --dry-run=client -o yaml -- sh -c 'echo "Backup completed at $(date)"' > /tmp/backup.yaml
```

Edit to add concurrency policy and history limits:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup-job
  namespace: maintenance
spec:
  schedule: "0 */6 * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 2
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup-job
            image: busybox:1.36
            command: ["sh", "-c", "echo \"Backup completed at $(date)\""]
          restartPolicy: OnFailure
```

```bash
kubectl apply -f /tmp/backup.yaml

# Verify
kubectl get cronjob backup-job -n maintenance

# Test manually
kubectl create job --from=cronjob/backup-job test-backup -n maintenance
kubectl logs job/test-backup -n maintenance
```
</details>

---

### PQ9. Init Container Waiting for Dependency

**Source:** [Multiple Reddit posts, Kubernetes official docs examples](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/) — Init containers waiting for services are a classic question.

**Task:** Create a Pod named `web-app` in namespace `app` with:
1. An init container named `wait-for-redis` using `busybox:1.36` that waits until `redis-service` resolves via DNS
2. An init container named `wait-for-db` using `busybox:1.36` that waits until `db-service` resolves via DNS
3. A main container named `web` running `nginx:1.25`

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-app
  namespace: app
spec:
  initContainers:
  - name: wait-for-redis
    image: busybox:1.36
    command: ["sh", "-c", "until nslookup redis-service.app.svc.cluster.local; do echo waiting for redis; sleep 2; done"]
  - name: wait-for-db
    image: busybox:1.36
    command: ["sh", "-c", "until nslookup db-service.app.svc.cluster.local; do echo waiting for db; sleep 2; done"]
  containers:
  - name: web
    image: nginx:1.25
```

```bash
kubectl create namespace app
kubectl apply -f /tmp/web-app.yaml

# Pod stays Init:0/2 until both services exist
kubectl get pod web-app -n app

# Create the services to unblock
kubectl create service clusterip redis-service -n app --tcp=6379:6379
kubectl create service clusterip db-service -n app --tcp=5432:5432

# Pod should transition to Running
kubectl get pod web-app -n app
```
</details>

---

## Domain 3: Application Deployment (20%)

### PQ10. Deployment Rolling Update and Rollback

**Source:** [Aravind Kumar — CKAD 2026](https://medium.com/@araviku04/ckad-2026-what-to-expect-how-i-passed-448f134ac8b5) — Reports Deployment tasks were the most common, especially rolling updates.

**Task:**
1. Create a Deployment named `api-gateway` in namespace `prod` with 4 replicas of `nginx:1.24`
2. Update the image to `nginx:1.25` and verify the rollout
3. Check the rollout history
4. Roll back to the first revision

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace prod

# Create deployment
kubectl create deployment api-gateway -n prod --image=nginx:1.24 --replicas=4

# Wait for rollout
kubectl rollout status deployment/api-gateway -n prod

# Update image
kubectl set image deployment/api-gateway nginx=nginx:1.25 -n prod

# Verify
kubectl rollout status deployment/api-gateway -n prod

# Check history
kubectl rollout history deployment/api-gateway -n prod

# Rollback to revision 1
kubectl rollout undo deployment/api-gateway -n prod --to-revision=1

# Verify
kubectl rollout status deployment/api-gateway -n prod
kubectl describe deployment api-gateway -n prod | grep Image
# Should show nginx:1.24
```
</details>

---

### PQ11. Deployment Scaling and HPA

**Source:** [Civo — Tips to Ace CKA and CKAD](https://www.civo.com/learn/tips-to-ace-cka-and-ckad-exams) — Scaling and autoscaling are commonly tested together.

**Task:**
1. Scale the Deployment `api-gateway` in namespace `prod` to 6 replicas
2. Create an HPA named `api-hpa` targeting 50% CPU utilization with min 3 and max 10 replicas

<details>
<summary><b>Solution</b></summary>

```bash
# Scale
kubectl scale deployment api-gateway -n prod --replicas=6

# Verify
kubectl get deployment api-gateway -n prod

# Create HPA
kubectl autoscale deployment api-gateway -n prod --name=api-hpa \
  --cpu-percent=50 --min=3 --max=10

# Verify
kubectl get hpa api-hpa -n prod
```
</details>

---

### PQ12. Helm Operations

**Source:** [DevOpsCube CKAD Study Guide](https://devopscube.com/ckad-exam-study-guide/) — Helm basics are tested; know install, upgrade, rollback, uninstall.

**Task:**
1. Add the Bitnami Helm repo
2. Install `bitnami/nginx` as release `web-server` in namespace `web` with `service.type=ClusterIP`
3. Upgrade the release to set `replicaCount=3`
4. Roll back to the first revision
5. Uninstall the release

<details>
<summary><b>Solution</b></summary>

```bash
# Add repo
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

kubectl create namespace web

# Install
helm install web-server bitnami/nginx -n web --set service.type=ClusterIP

# Verify
helm list -n web
kubectl get pods -n web

# Upgrade
helm upgrade web-server bitnami/nginx -n web --set replicaCount=3

# Check history
helm history web-server -n web

# Rollback
helm rollback web-server 1 -n web

# Uninstall
helm uninstall web-server -n web
```
</details>

---

## Domain 4: Services and Networking (20%)

### PQ13. Ingress with Path-Based Routing

**Source:** [Aravind Kumar — CKAD 2026](https://medium.com/@araviku04/ckad-2026-what-to-expect-how-i-passed-448f134ac8b5) — Reports Ingress was heavily tested in his exam sitting.

**Task:** Create an Ingress named `store-ingress` in namespace `store` that:
- Uses IngressClass `nginx`
- Routes `store.example.com/products` (Prefix) → Service `products-svc` on port 80
- Routes `store.example.com/orders` (Prefix) → Service `orders-svc` on port 80
- Routes `store.example.com/` (Prefix) → Service `homepage-svc` on port 80

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: store-ingress
  namespace: store
spec:
  ingressClassName: nginx
  rules:
  - host: store.example.com
    http:
      paths:
      - path: /products
        pathType: Prefix
        backend:
          service:
            name: products-svc
            port:
              number: 80
      - path: /orders
        pathType: Prefix
        backend:
          service:
            name: orders-svc
            port:
              number: 80
      - path: /
        pathType: Prefix
        backend:
          service:
            name: homepage-svc
            port:
              number: 80
```

```bash
kubectl create namespace store
kubectl apply -f /tmp/store-ingress.yaml
kubectl describe ingress store-ingress -n store
```

**Note:** Order matters — more specific paths (`/products`, `/orders`) should come before the catch-all (`/`).
</details>

---

### PQ14. NetworkPolicy — Allow Specific Pods

**Source:** [Domenic Cassisi — CKAD Exam Experience](https://dcassisi.com/2026/01/24/i-passed-the-ckad-my-exam-experience/) — NetworkPolicies appeared in his exam.

**Task:** In namespace `backend`:
1. Create a default-deny ingress NetworkPolicy named `default-deny` for all pods
2. Create a NetworkPolicy named `allow-web` that allows ingress to pods labeled `app=api` from pods labeled `app=web` on port 8080

<details>
<summary><b>Solution</b></summary>

```yaml
# Default deny all ingress
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: backend
spec:
  podSelector: {}
  policyTypes:
  - Ingress
---
# Allow specific traffic
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web
  namespace: backend
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: web
    ports:
    - port: 8080
      protocol: TCP
```

```bash
kubectl create namespace backend
kubectl apply -f /tmp/netpol.yaml
kubectl get networkpolicies -n backend
```

**Key insight:** NetworkPolicies are additive. The `default-deny` policy denies all ingress to all pods. The `allow-web` policy then allows specific traffic to `app=api` pods. Other pods still have all ingress denied.
</details>

---

### PQ15. Service Exposure — ClusterIP to NodePort

**Source:** [Multiple candidate reports on Reddit r/kubernetes] — Service type questions are common.

**Task:**
1. Create a Deployment `frontend` with 3 replicas of `nginx:1.25` in namespace `web`
2. Expose it as a ClusterIP Service named `frontend-svc` on port 80
3. Convert the service to NodePort with nodePort 30088

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace web

# Create deployment
kubectl create deployment frontend -n web --image=nginx:1.25 --replicas=3

# Create ClusterIP service
kubectl expose deployment frontend -n web --name=frontend-svc --port=80 --target-port=80

# Convert to NodePort (easiest: delete and recreate or patch)
kubectl patch svc frontend-svc -n web -p '{"spec":{"type":"NodePort","ports":[{"port":80,"targetPort":80,"nodePort":30088}]}}'

# Verify
kubectl get svc frontend-svc -n web
# TYPE: NodePort, PORT(S): 80:30088/TCP
```

Alternative (delete and recreate):
```bash
kubectl delete svc frontend-svc -n web
kubectl expose deployment frontend -n web --name=frontend-svc --port=80 --target-port=80 --type=NodePort --dry-run=client -o yaml > /tmp/svc.yaml
# Edit to add nodePort: 30088
kubectl apply -f /tmp/svc.yaml
```
</details>

---

### PQ16. NetworkPolicy with Namespace Selector

**Source:** [Kubernetes official exam curriculum](https://github.com/cncf/curriculum) — Cross-namespace NetworkPolicies are in the official curriculum.

**Task:** Create a NetworkPolicy named `cross-ns-policy` in namespace `database` that:
- Applies to pods labeled `app=postgres`
- Allows ingress only from namespaces labeled `env=production` on port 5432
- Denies all other ingress and all egress except DNS (port 53)

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: cross-ns-policy
  namespace: database
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          env: production
    ports:
    - port: 5432
      protocol: TCP
  egress:
  - ports:
    - port: 53
      protocol: TCP
    - port: 53
      protocol: UDP
```

```bash
kubectl create namespace database
kubectl apply -f /tmp/cross-ns.yaml

# Don't forget to label the production namespace
kubectl label namespace production env=production

kubectl describe networkpolicy cross-ns-policy -n database
```
</details>

---

## Domain 5: Application Observability and Maintenance (15%)

### PQ17. Liveness and Readiness Probes

**Source:** [CKAD Failed Attempt Lessons (Medium)](https://safeti.medium.com/ckad-preparation-guide-lessons-from-my-failed-attempt-e673c1b5118d) — Author missed points on probe configuration.

**Task:** Create a Deployment named `health-app` in namespace `monitoring` with 2 replicas of `nginx:1.25`. Configure:
- Liveness probe: HTTP GET `/healthz` on port 80, initial delay 10s, period 15s, failure threshold 3
- Readiness probe: HTTP GET `/ready` on port 80, initial delay 5s, period 5s, success threshold 2

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace monitoring

kubectl create deployment health-app -n monitoring --image=nginx:1.25 --replicas=2 \
  --dry-run=client -o yaml > /tmp/health-app.yaml
```

Edit to add probes:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: health-app
  namespace: monitoring
spec:
  replicas: 2
  selector:
    matchLabels:
      app: health-app
  template:
    metadata:
      labels:
        app: health-app
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        livenessProbe:
          httpGet:
            path: /healthz
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 15
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /ready
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
          successThreshold: 2
```

```bash
kubectl apply -f /tmp/health-app.yaml
kubectl describe deployment health-app -n monitoring
```
</details>

---

### PQ18. Debugging a Failing Pod

**Source:** [Domenic Cassisi — CKAD Exam Experience](https://dcassisi.com/2026/01/24/i-passed-the-ckad-my-exam-experience/) — Debugging tasks require methodical investigation.

**Task:** A Pod named `app-crash` in namespace `debug` is in `CrashLoopBackOff`. Identify the root cause and fix it.

<details>
<summary><b>Solution</b></summary>

```bash
# Step 1: Get pod status
kubectl get pod app-crash -n debug

# Step 2: Describe for events
kubectl describe pod app-crash -n debug
# Look at: Events, State, Last State, Reason

# Step 3: Check logs
kubectl logs app-crash -n debug
kubectl logs app-crash -n debug --previous

# Step 4: Check pod spec
kubectl get pod app-crash -n debug -o yaml

# Common fixes:
# A) Wrong image → export, fix image, delete, recreate
kubectl get pod app-crash -n debug -o yaml > /tmp/fix.yaml
# Edit image name
kubectl delete pod app-crash -n debug --force --grace-period=0
kubectl apply -f /tmp/fix.yaml

# B) Wrong command → same export/fix/recreate workflow
# C) Missing config/secret → create the missing resource
# D) OOMKilled → increase memory limit
# E) Permission error → fix SecurityContext
```
</details>

---

### PQ19. kubectl top and Resource Analysis

**Source:** [Civo — Tips to Ace CKA and CKAD](https://www.civo.com/learn/tips-to-ace-cka-and-ckad-exams) — `kubectl top` is commonly tested.

**Task:**
1. Find the pod using the most CPU in namespace `workloads`
2. Find the pod using the most memory in namespace `workloads`
3. Save the name of the highest-CPU pod to `/opt/answers/top-cpu.txt`
4. Save the logs (last 1 hour) of that pod to `/opt/answers/top-cpu-logs.txt`

<details>
<summary><b>Solution</b></summary>

```bash
# Most CPU
kubectl top pods -n workloads --sort-by=cpu
# Note the first pod name

# Most memory
kubectl top pods -n workloads --sort-by=memory

# Save the pod name
mkdir -p /opt/answers
kubectl top pods -n workloads --sort-by=cpu --no-headers | head -1 | awk '{print $1}' > /opt/answers/top-cpu.txt

# Save logs
TOP_POD=$(cat /opt/answers/top-cpu.txt)
kubectl logs $TOP_POD -n workloads --since=1h > /opt/answers/top-cpu-logs.txt
```
</details>

---

### PQ20. Exec Probe for Liveness

**Source:** [Kubernetes docs — Configure Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) — Exec probes are tested alongside HTTP probes.

**Task:** Create a Pod named `exec-health` in namespace `monitoring` running `busybox:1.36` with:
- Command: `sh -c "touch /tmp/healthy && sleep 600"`
- Liveness probe: exec command `cat /tmp/healthy`, initial delay 5s, period 10s

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: exec-health
  namespace: monitoring
spec:
  containers:
  - name: exec-health
    image: busybox:1.36
    command: ["sh", "-c", "touch /tmp/healthy && sleep 600"]
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 5
      periodSeconds: 10
```

```bash
kubectl apply -f /tmp/exec-health.yaml
kubectl describe pod exec-health -n monitoring | grep -A 5 Liveness
```
</details>

---

### PQ21. Multi-Container Pod Logging

**Source:** [Multiple Reddit CKAD experience posts] — Multi-container log access is a common quick task.

**Task:** A Pod named `multi-app` in namespace `production` has containers `web`, `api`, and `worker`.
1. Get logs from the `api` container
2. Get the last 50 lines from the `worker` container
3. Stream (follow) the logs from the `web` container
4. Get the previous container logs from `api`

<details>
<summary><b>Solution</b></summary>

```bash
# Logs from api
kubectl logs multi-app -n production -c api

# Last 50 lines from worker
kubectl logs multi-app -n production -c worker --tail=50

# Stream web logs (Ctrl+C to stop)
kubectl logs multi-app -n production -c web -f

# Previous api logs
kubectl logs multi-app -n production -c api --previous
```
</details>

---

### PQ22. Deployment with Recreate Strategy

**Source:** [CKAD Exercises GitHub (dgkanatsios)](https://github.com/dgkanatsios/CKAD-exercises) — Strategy types are tested.

**Task:** Create a Deployment `batch-processor` in namespace `batch` with 3 replicas of `redis:7.0` using the `Recreate` strategy. Update the image to `redis:7.2` and observe that all old pods are terminated before new ones are created.

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: batch-processor
  namespace: batch
spec:
  replicas: 3
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: batch-processor
  template:
    metadata:
      labels:
        app: batch-processor
    spec:
      containers:
      - name: redis
        image: redis:7.0
```

```bash
kubectl create namespace batch
kubectl apply -f /tmp/batch-proc.yaml
kubectl rollout status deployment/batch-processor -n batch

# Update image
kubectl set image deployment/batch-processor redis=redis:7.2 -n batch

# Watch — all old pods terminate, then new ones start
kubectl get pods -n batch -w
kubectl rollout status deployment/batch-processor -n batch
```
</details>

---

### PQ23. Job with Specific Completions

**Source:** [KodeKloud CKAD course practice labs] — Job configuration is frequently tested.

**Task:** Create a Job named `pi-calc` in namespace `compute` that:
- Uses image `perl:5.34`
- Runs `perl -Mbignum=bpi -wle "print bpi(2000)"`
- Requires 1 completion
- Has a backoff limit of 4
- Has an active deadline of 60 seconds

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace compute

kubectl create job pi-calc -n compute --image=perl:5.34 \
  --dry-run=client -o yaml -- perl -Mbignum=bpi -wle "print bpi(2000)" > /tmp/pi.yaml
```

Edit to add limits:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: pi-calc
  namespace: compute
spec:
  completions: 1
  backoffLimit: 4
  activeDeadlineSeconds: 60
  template:
    spec:
      containers:
      - name: pi-calc
        image: perl:5.34
        command: ["perl", "-Mbignum=bpi", "-wle", "print bpi(2000)"]
      restartPolicy: Never
```

```bash
kubectl apply -f /tmp/pi.yaml
kubectl get job pi-calc -n compute -w
kubectl logs job/pi-calc -n compute
```
</details>

---

### PQ24. Ingress with Default Backend

**Source:** [Kubernetes docs — Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) — Default backends appear in some exam tasks.

**Task:** Create an Ingress named `catch-all` in namespace `web` that:
- Uses IngressClass `nginx`
- Has a default backend pointing to Service `default-svc` on port 80
- Routes `app.example.com/v1` (Prefix) → Service `v1-svc` port 80
- Routes `app.example.com/v2` (Prefix) → Service `v2-svc` port 80

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: catch-all
  namespace: web
spec:
  ingressClassName: nginx
  defaultBackend:
    service:
      name: default-svc
      port:
        number: 80
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /v1
        pathType: Prefix
        backend:
          service:
            name: v1-svc
            port:
              number: 80
      - path: /v2
        pathType: Prefix
        backend:
          service:
            name: v2-svc
            port:
              number: 80
```

```bash
kubectl apply -f /tmp/catch-all.yaml
kubectl describe ingress catch-all -n web
```

Traffic to any path not matching `/v1` or `/v2` routes to `default-svc`.
</details>

---

### PQ25. Labels, Selectors, and Filtering

**Source:** [CKAD Exercises GitHub (dgkanatsios)](https://github.com/dgkanatsios/CKAD-exercises) — Label operations are quick-win tasks.

**Task:**
1. List all pods in all namespaces with label `env=production`
2. List all pods in namespace `app` with labels `tier=frontend` AND `version=v2`
3. Add label `monitored=true` to all pods in namespace `app` with `tier=frontend`
4. Remove label `deprecated` from pod `old-app` in namespace `app`

<details>
<summary><b>Solution</b></summary>

```bash
# 1. All pods with env=production across all namespaces
kubectl get pods -A -l env=production

# 2. Multiple label selectors (AND)
kubectl get pods -n app -l tier=frontend,version=v2

# 3. Add label to matching pods
kubectl label pods -n app -l tier=frontend monitored=true

# 4. Remove label (use minus sign)
kubectl label pod old-app -n app deprecated-

# Verify
kubectl get pods -n app --show-labels
```
</details>

---

---

## NEW Questions (Deep Research Update — March 2026)

The following 25 questions were compiled from intensive research across Reddit, KodeKloud forums, killer.sh simulator leaks, candidate blog posts, and GitHub repos. These cover task types NOT already represented in PQ1-PQ25 above.

---

## Domain 1: Application Environment, Configuration and Security (25%) — Continued

### PQ26. Fix a Broken Deployment Due to Incorrect Secret Reference

**Source:** [TechWithMohamed — How To Pass CKAD 2025 (scored 92/100)](https://techwithmohamed.com/blog/ckad-exam-study-guide/) — Reports this as a common real exam scenario: "broken deployment due to incorrect secret — fix and redeploy"
**Confidence:** paraphrased

**Task:** A Deployment named `payment-api` in namespace `finance` is failing to roll out. The pods are in `CreateContainerConfigError` status. Identify the issue (incorrect Secret reference) and fix it so the Deployment runs successfully.

<details>
<summary><b>Solution</b></summary>

```bash
# Step 1: Check the Deployment and pods
kubectl get pods -n finance
kubectl describe pod <failing-pod-name> -n finance
# Look in Events section for: "secret 'db-credentials' not found"

# Step 2: Check what Secret the Deployment expects
kubectl get deployment payment-api -n finance -o yaml | grep -A 5 secretKeyRef
# Or look at env/volume sections referencing secrets

# Step 3: List available secrets
kubectl get secrets -n finance
# Maybe the secret is named 'db-creds' not 'db-credentials'

# Step 4: Fix — either rename the secret or patch the deployment
# Option A: Create the missing secret
kubectl create secret generic db-credentials -n finance \
  --from-literal=DB_USER=admin \
  --from-literal=DB_PASS=s3cret

# Option B: Patch the deployment to use the correct secret name
kubectl edit deployment payment-api -n finance
# Change secretKeyRef.name from 'db-credentials' to 'db-creds'

# Verify
kubectl rollout status deployment/payment-api -n finance
kubectl get pods -n finance
```
</details>

---

### PQ27. Custom Resource Definitions — Create and Query CRs

**Source:** [Official CKAD Curriculum](https://training.linuxfoundation.org/certification/certified-kubernetes-application-developer-ckad/) + [KodeKloud CKAD Questions](https://github.com/jamesbuckett/ckad-questions) — CRDs are in the current CKAD syllabus as of 2025.
**Confidence:** inferred from pattern

**Task:** A Custom Resource Definition named `operators.stable.example.com` is already installed in the cluster. Create a custom resource of type `Operator` with the following:
- Name: `my-operator`
- Namespace: `crd-test`
- Spec: `email: admin@example.com`, `name: MyApp`, `replicas: 3`

List all custom resources of this type in the namespace.

<details>
<summary><b>Solution</b></summary>

```bash
# First, inspect the CRD to understand the schema
kubectl get crd operators.stable.example.com -o yaml

# Or use api-resources to find the short name
kubectl api-resources | grep operators
```

```yaml
apiVersion: stable.example.com/v1
kind: Operator
metadata:
  name: my-operator
  namespace: crd-test
spec:
  email: admin@example.com
  name: MyApp
  replicas: 3
```

```bash
kubectl create namespace crd-test
kubectl apply -f /tmp/my-operator.yaml

# List custom resources
kubectl get operators -n crd-test
kubectl describe operator my-operator -n crd-test
```
</details>

---

### PQ28. ServiceAccount Token — Extract and Decode

**Source:** [Killer.sh CKAD Simulator Q5](https://ettoreciarcia.com/killersh-simulations/CKAD.html) — Official exam simulator bundled with CKAD registration.
**Confidence:** verbatim (killer.sh simulator)

**Task:** In namespace `neptune`, a ServiceAccount `neptune-sa-v2` exists with an associated Secret. Write the base64-decoded token from that Secret to the file `/opt/course/5/token`.

<details>
<summary><b>Solution</b></summary>

```bash
# Find the ServiceAccount
kubectl get sa neptune-sa-v2 -n neptune -o yaml

# Find the associated secret
kubectl get sa neptune-sa-v2 -n neptune -o jsonpath='{.secrets[0].name}'
# e.g., neptune-sa-v2-token-abc12

# Get the token and decode it
kubectl get secret neptune-sa-v2-token-abc12 -n neptune \
  -o jsonpath='{.data.token}' | base64 -d > /opt/course/5/token

# Verify
cat /opt/course/5/token | head -c 50
```

**Note:** In Kubernetes 1.24+, ServiceAccount tokens are no longer auto-created as Secrets. You may need to use `kubectl create token neptune-sa-v2 -n neptune` instead and redirect the output:

```bash
kubectl create token neptune-sa-v2 -n neptune > /opt/course/5/token
```
</details>

---

### PQ29. Convert Pod to Deployment with SecurityContext

**Source:** [Killer.sh CKAD Simulator Q9](https://ettoreciarcia.com/killersh-simulations/CKAD.html) — "Convert single Pod to Deployment with security context settings."
**Confidence:** verbatim (killer.sh simulator)

**Task:** A single Pod named `holy-api` exists in namespace `pluto`. Convert it into a Deployment named `holy-api` with 3 replicas. Add the following security context to the container:
- `allowPrivilegeEscalation: false`
- `privileged: false`

<details>
<summary><b>Solution</b></summary>

```bash
# Export the existing pod
kubectl get pod holy-api -n pluto -o yaml > /tmp/holy-api.yaml

# Delete the pod
kubectl delete pod holy-api -n pluto --force --grace-period=0
```

Convert the Pod YAML to a Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: holy-api
  namespace: pluto
spec:
  replicas: 3
  selector:
    matchLabels:
      app: holy-api
  template:
    metadata:
      labels:
        app: holy-api
    spec:
      containers:
      - name: holy-api  # keep original container name
        image: # keep original image
        securityContext:
          allowPrivilegeEscalation: false
          privileged: false
        # ... keep other original container settings
```

```bash
kubectl apply -f /tmp/holy-api-deploy.yaml
kubectl rollout status deployment/holy-api -n pluto
kubectl get pods -n pluto -l app=holy-api
```

**Key technique:** Export pod → strip metadata (uid, resourceVersion, status) → wrap in Deployment template → add securityContext → apply.
</details>

---

### PQ30. ResourceQuota and LimitRange Interaction

**Source:** [KodeKloud CKAD Questions](https://github.com/jamesbuckett/ckad-questions) + [Killer.sh patterns](https://ettoreciarcia.com/killersh-simulations/CKAD.html)
**Confidence:** paraphrased

**Task:** In namespace `quota-test`:
1. Create a LimitRange `mem-limits` with: default memory request 128Mi, default memory limit 256Mi, min 64Mi, max 512Mi
2. Create a ResourceQuota `mem-quota` limiting: total memory requests to 1Gi, total memory limits to 2Gi, max 5 pods
3. Create a Pod `quota-pod` with image `nginx:1.25`, memory request 200Mi, limit 400Mi
4. Verify the quota usage shows the pod's resource consumption
5. Try creating a pod that exceeds the quota and observe the error

<details>
<summary><b>Solution</b></summary>

```yaml
# LimitRange
apiVersion: v1
kind: LimitRange
metadata:
  name: mem-limits
  namespace: quota-test
spec:
  limits:
  - type: Container
    default:
      memory: 256Mi
    defaultRequest:
      memory: 128Mi
    min:
      memory: 64Mi
    max:
      memory: 512Mi
---
# ResourceQuota
apiVersion: v1
kind: ResourceQuota
metadata:
  name: mem-quota
  namespace: quota-test
spec:
  hard:
    requests.memory: 1Gi
    limits.memory: 2Gi
    pods: "5"
```

```bash
kubectl create namespace quota-test
kubectl apply -f /tmp/quota-lr.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: quota-pod
  namespace: quota-test
spec:
  containers:
  - name: nginx
    image: nginx:1.25
    resources:
      requests:
        memory: 200Mi
      limits:
        memory: 400Mi
```

```bash
kubectl apply -f /tmp/quota-pod.yaml

# Verify quota usage
kubectl describe quota mem-quota -n quota-test
# Shows: Used requests.memory=200Mi/1Gi, limits.memory=400Mi/2Gi, pods=1/5

# Try exceeding the max per-container limit (512Mi from LimitRange)
kubectl run exceed-pod -n quota-test --image=nginx:1.25 \
  --dry-run=client -o yaml > /tmp/exceed.yaml
# Edit to set memory limit to 600Mi
# kubectl apply -f /tmp/exceed.yaml
# Error: maximum memory limit per Container is 512Mi
```
</details>

---

## Domain 2: Application Design and Build (20%) — Continued

### PQ31. Docker/Podman Image Build and Export

**Source:** [Killer.sh CKAD Simulator Q11](https://ettoreciarcia.com/killersh-simulations/CKAD.html) + [KodeKloud Forum — CKAD exam experience (91% pass)](https://kodekloud.com/community/t/sharing-my-experience-with-the-exam-possible-to-view-questions-we-got-wrong-on-ckad-exam/414327) — Candidate confirmed: "one of the questions had me perform a task with docker/podman."
**Confidence:** paraphrased (confirmed by multiple candidates)

**Task:** A Dockerfile exists at `/opt/app/Dockerfile`. Perform the following:
1. Build the image using Docker with tag `my-app:v1`
2. Tag the image as `registry.local:5000/my-app:v1`
3. Export the image to `/opt/app/my-app-v1.tar` using `docker save`

<details>
<summary><b>Solution</b></summary>

```bash
# Build the image
cd /opt/app
docker build -t my-app:v1 .

# Tag for registry
docker tag my-app:v1 registry.local:5000/my-app:v1

# Export as tar
docker save my-app:v1 -o /opt/app/my-app-v1.tar

# Verify
ls -la /opt/app/my-app-v1.tar
docker images | grep my-app
```

**Alternative with Podman** (exam may use either):
```bash
podman build -t my-app:v1 /opt/app/
podman tag my-app:v1 registry.local:5000/my-app:v1
podman save my-app:v1 -o /opt/app/my-app-v1.tar
```

**Key point:** The exam may test Docker OR Podman. Commands are nearly identical — just replace `docker` with `podman`. The key commands to know: `build`, `tag`, `save`, `push`, `run`, `logs`, `ps`.
</details>

---

### PQ32. PersistentVolume + PVC + Deployment Mount

**Source:** [Killer.sh CKAD Simulator Q12](https://ettoreciarcia.com/killersh-simulations/CKAD.html) — "Create PersistentVolume, PersistentVolumeClaim, and Deployment mounting the volume."
**Confidence:** verbatim (killer.sh simulator)

**Task:**
1. Create a PersistentVolume named `earth-data-pv` with 2Gi capacity, `ReadWriteOnce` access mode, and hostPath `/Volumes/Data`
2. Create a PersistentVolumeClaim named `earth-data-pvc` in namespace `earth` requesting 2Gi with `ReadWriteOnce`
3. Create a Deployment named `project-earthflower` in namespace `earth` with 1 replica of `httpd:2.4.41-alpine` that mounts the PVC at `/tmp/project-data`

<details>
<summary><b>Solution</b></summary>

```yaml
# PersistentVolume (cluster-scoped)
apiVersion: v1
kind: PersistentVolume
metadata:
  name: earth-data-pv
spec:
  capacity:
    storage: 2Gi
  accessModes:
  - ReadWriteOnce
  hostPath:
    path: /Volumes/Data
---
# PersistentVolumeClaim
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: earth-data-pvc
  namespace: earth
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
```

```bash
kubectl create namespace earth
kubectl apply -f /tmp/pv-pvc.yaml

# Verify PVC is bound
kubectl get pvc earth-data-pvc -n earth
# STATUS should be Bound
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: project-earthflower
  namespace: earth
spec:
  replicas: 1
  selector:
    matchLabels:
      app: project-earthflower
  template:
    metadata:
      labels:
        app: project-earthflower
    spec:
      containers:
      - name: httpd
        image: httpd:2.4.41-alpine
        volumeMounts:
        - name: data
          mountPath: /tmp/project-data
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: earth-data-pvc
```

```bash
kubectl apply -f /tmp/earthflower.yaml
kubectl get pods -n earth
kubectl exec <pod-name> -n earth -- ls /tmp/project-data
```
</details>

---

### PQ33. StorageClass Creation and PVC Pending Diagnosis

**Source:** [Killer.sh CKAD Simulator Q13](https://ettoreciarcia.com/killersh-simulations/CKAD.html) — "Create StorageClass, PVC, document pending status reason."
**Confidence:** verbatim (killer.sh simulator)

**Task:**
1. Create a StorageClass named `moon-retain` with provisioner `moon-retainer` and `reclaimPolicy: Retain`
2. Create a PVC named `moon-pvc-126` in namespace `moon` requesting 3Gi with `ReadWriteOnce` using the `moon-retain` StorageClass
3. The PVC will be in `Pending` status. Write the reason why it's pending to `/opt/course/13/reason.txt`

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: moon-retain
provisioner: moon-retainer
reclaimPolicy: Retain
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: moon-pvc-126
  namespace: moon
spec:
  storageClassName: moon-retain
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 3Gi
```

```bash
kubectl create namespace moon
kubectl apply -f /tmp/sc-pvc.yaml

# Check PVC status
kubectl get pvc moon-pvc-126 -n moon
# STATUS: Pending

# Find the reason
kubectl describe pvc moon-pvc-126 -n moon
# Events section will show something like:
# "waiting for first consumer to be created before binding"
# OR "no persistent volumes available for this claim"

# Write the reason
echo "The PVC is pending because the provisioner 'moon-retainer' does not exist as an actual storage provisioner in the cluster, so no PV can be dynamically provisioned." > /opt/course/13/reason.txt
```

**Key insight:** If a StorageClass references a non-existent provisioner, PVCs using it will stay `Pending` forever. This tests your ability to diagnose storage issues.
</details>

---

### PQ34. Create a Job from an Existing CronJob

**Source:** [dev.to — "CKAD is Easier Than CKA" (Jan 2026, scored 81%)](https://dev.to/suzuki0430/ckad-is-easier-than-cka-how-i-passed-with-20-hours-of-study-432d) — Candidate specifically highlighted this as important CKAD knowledge.
**Confidence:** paraphrased

**Task:** A CronJob named `daily-report` exists in namespace `reporting`. It runs on a daily schedule. Create a one-off Job named `test-report` from this CronJob to test it immediately without waiting for the next scheduled run. Verify the Job completes successfully and check its logs.

<details>
<summary><b>Solution</b></summary>

```bash
# Create Job from CronJob
kubectl create job test-report --from=cronjob/daily-report -n reporting

# Watch until completion
kubectl get job test-report -n reporting -w

# Check logs
kubectl logs job/test-report -n reporting

# Verify the job completed
kubectl get job test-report -n reporting
# COMPLETIONS: 1/1
```

**Key command:** `kubectl create job <name> --from=cronjob/<cronjob-name>` — this is an often-overlooked command that candidates report seeing on the real exam. It's faster than waiting for the schedule and useful for testing.
</details>

---

### PQ35. Multi-Container Pod with Per-Container User IDs

**Source:** [Matthew Palmer CKAD Practice Exam Q3](https://matthewpalmer.net/kubernetes-app-developer/articles/ckad-practice-exam.html) — Practice exam modeled on real exam patterns.
**Confidence:** paraphrased

**Task:** Create a Pod named `dual-user-pod` in namespace `security` with two containers:
1. Container `app-a` running `alpine:3.18` as user ID 1000, command `sleep 3600`
2. Container `app-b` running `alpine:3.18` as user ID 2000, command `sleep 3600`

Both containers should use file system group ID 3000 (set at pod level).

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dual-user-pod
  namespace: security
spec:
  securityContext:
    fsGroup: 3000
  containers:
  - name: app-a
    image: alpine:3.18
    command: ["sleep", "3600"]
    securityContext:
      runAsUser: 1000
  - name: app-b
    image: alpine:3.18
    command: ["sleep", "3600"]
    securityContext:
      runAsUser: 2000
```

```bash
kubectl create namespace security
kubectl apply -f /tmp/dual-user.yaml

# Verify
kubectl exec dual-user-pod -n security -c app-a -- id
# uid=1000 gid=0(root) groups=3000
kubectl exec dual-user-pod -n security -c app-b -- id
# uid=2000 gid=0(root) groups=3000
```

**Key insight:** `runAsUser` is set at container level (different per container), while `fsGroup` is set at pod level (shared). Container-level SecurityContext overrides pod-level for overlapping fields.
</details>

---

## Domain 3: Application Deployment (20%) — Continued

### PQ36. Canary Deployment via Replica Ratio

**Source:** [KodeKloud CKAD Verification Guide](https://kodekloud.com/blog/ckad-exam-verification-guide/) + [dgkanatsios/CKAD-exercises](https://github.com/dgkanatsios/CKAD-exercises) — Canary deployments are in the official CKAD curriculum.
**Confidence:** paraphrased

**Task:** An existing Deployment `web-stable` in namespace `canary-test` has 4 replicas of `nginx:1.24` with label `app=web`. A Service `web-svc` selects pods with `app=web`.

Create a canary Deployment named `web-canary` with 1 replica of `nginx:1.25` that also has the label `app=web` so the Service routes ~20% of traffic to the canary (1 out of 5 pods).

Verify traffic is split by curling the service multiple times.

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-canary
  namespace: canary-test
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
      version: canary
  template:
    metadata:
      labels:
        app: web
        version: canary
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
```

```bash
kubectl apply -f /tmp/web-canary.yaml

# Verify: Service now has 5 endpoints (4 stable + 1 canary)
kubectl get endpoints web-svc -n canary-test
# Should show 5 IPs

# Verify traffic split (run multiple times)
for i in $(seq 1 10); do
  kubectl run test-$i --image=busybox --rm -it --restart=Never -n canary-test \
    -- wget -qO- http://web-svc 2>/dev/null | head -1
done
```

**Key insight:** Canary works because the Service selects on `app=web`, which both Deployments share. Traffic split is proportional to replica count: 4/(4+1) = 80% stable, 1/(4+1) = 20% canary.
</details>

---

### PQ37. Helm Multi-Operation Task

**Source:** [Killer.sh CKAD Simulator Q4](https://ettoreciarcia.com/killersh-simulations/CKAD.html) — "Manage multiple Helm releases in a namespace."
**Confidence:** verbatim (killer.sh simulator)

**Task:** In namespace `mercury`, perform the following Helm operations:
1. Delete the release `internal-issue-report-apiv1`
2. Upgrade release `internal-issue-report-apiv2` to chart version `4.5.0`
3. Install a new release `internal-issue-report-apache` using `bitnami/apache` with `replicaCount=2`
4. There's a broken release in status `pending-install`. Find and delete it.

<details>
<summary><b>Solution</b></summary>

```bash
# 1. Delete release
helm uninstall internal-issue-report-apiv1 -n mercury

# 2. Upgrade release (may need to update repo first)
helm repo update
helm upgrade internal-issue-report-apiv2 bitnami/nginx -n mercury --version 4.5.0

# 3. Install new release
helm install internal-issue-report-apache bitnami/apache -n mercury \
  --set replicaCount=2

# 4. Find broken release
helm list -n mercury -a
# Look for STATUS: pending-install

# Delete the broken release
helm uninstall <broken-release-name> -n mercury

# If uninstall fails for pending-install, use:
kubectl delete secret -n mercury -l owner=helm,name=<broken-release-name>
# Then:
helm uninstall <broken-release-name> -n mercury

# Verify
helm list -n mercury
```

**Key insight:** `helm list -a` shows ALL releases including failed/pending ones. Regular `helm list` only shows deployed releases. A `pending-install` release can sometimes be cleaned up by deleting its Helm secrets.
</details>

---

### PQ38. Fix Deprecated API Version

**Source:** [TechWithMohamed — CKAD 2025](https://techwithmohamed.com/blog/ckad-exam-study-guide/) — "Identify and fix older resource versions, e.g., Deployment apps/v1beta1 to apps/v1." Also [KodeKloud API Deprecations notes](https://notes.kodekloud.com/docs/Certified-Kubernetes-Application-Developer-CKAD/Security/API-Deprecations).
**Confidence:** paraphrased (reported by multiple candidates)

**Task:** A manifest file at `/opt/manifests/old-ingress.yaml` uses a deprecated API version. Update the manifest to use the current stable API version and apply it.

The file contains:
```yaml
apiVersion: networking.k8s.io/v1beta1
kind: Ingress
...
```

<details>
<summary><b>Solution</b></summary>

```bash
# Check what API versions are available
kubectl api-versions | grep networking
# networking.k8s.io/v1

# Edit the file
vi /opt/manifests/old-ingress.yaml
```

Changes needed when migrating `networking.k8s.io/v1beta1` → `networking.k8s.io/v1`:

1. Change `apiVersion: networking.k8s.io/v1beta1` → `apiVersion: networking.k8s.io/v1`
2. Add `pathType` to each path (required in v1): `pathType: Prefix` or `pathType: Exact`
3. Change `backend` format:
   ```yaml
   # OLD (v1beta1)
   backend:
     serviceName: my-svc
     servicePort: 80

   # NEW (v1)
   backend:
     service:
       name: my-svc
       port:
         number: 80
   ```
4. Add `ingressClassName` if needed (replaces the annotation `kubernetes.io/ingress.class`)

```bash
kubectl apply -f /opt/manifests/old-ingress.yaml
kubectl describe ingress <name> -n <namespace>
```

**Key insight:** The most commonly deprecated APIs on the exam are Ingress (`v1beta1` → `v1`) and batch resources. Use `kubectl api-resources` to find the correct apiVersion for any resource.
</details>

---

### PQ39. Blue-Green Deployment via Service Selector Switch

**Source:** [KodeKloud CKAD Questions](https://github.com/jamesbuckett/ckad-questions) + [KodeKloud Verification Guide](https://kodekloud.com/blog/ckad-exam-verification-guide/)
**Confidence:** paraphrased

**Task:**
1. A Deployment `blue-deploy` (3 replicas, `nginx:1.24`, label `version=blue`) and Service `app-svc` (selector: `version=blue`) exist in namespace `bg-test`
2. Create a Deployment `green-deploy` with 3 replicas of `nginx:1.25` and label `version=green`
3. Switch the Service to route traffic to the green deployment
4. Verify all traffic goes to green pods

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: green-deploy
  namespace: bg-test
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: green
  template:
    metadata:
      labels:
        app: myapp
        version: green
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
```

```bash
kubectl apply -f /tmp/green-deploy.yaml
kubectl rollout status deployment/green-deploy -n bg-test

# Switch the Service selector from blue to green
kubectl patch svc app-svc -n bg-test \
  -p '{"spec":{"selector":{"version":"green"}}}'

# Verify — endpoints should now point to green pods only
kubectl get endpoints app-svc -n bg-test
kubectl describe svc app-svc -n bg-test | grep Selector
# Selector: version=green
```

**Key insight:** Blue-green works by running both versions simultaneously and switching the Service selector. The old (blue) deployment can be kept running as a rollback option, then deleted once green is verified.
</details>

---

## Domain 4: Services and Networking (20%) — Continued

### PQ40. Fix a Broken Ingress Returning 404

**Source:** [TechWithMohamed — CKAD 2025](https://techwithmohamed.com/blog/ckad-exam-study-guide/) — "One task included fixing a broken Ingress that returned 404."
**Confidence:** paraphrased (reported by multiple 2025 candidates)

**Task:** An Ingress named `web-ingress` exists in namespace `web-app` but returns 404 for all requests. The backend Service `web-svc` is running and healthy. Diagnose and fix the Ingress.

<details>
<summary><b>Solution</b></summary>

```bash
# Step 1: Check the Ingress spec
kubectl describe ingress web-ingress -n web-app
# Look at: Rules, Backends, Annotations

# Step 2: Common issues to check:
# a) Wrong service name
kubectl get svc -n web-app
# Compare service names in Ingress rules vs actual services

# b) Wrong service port
kubectl get svc web-svc -n web-app -o jsonpath='{.spec.ports[0].port}'
# Compare with port in Ingress backend

# c) Wrong path or pathType
kubectl get ingress web-ingress -n web-app -o yaml | grep -A 5 paths

# d) Missing ingressClassName
kubectl get ingress web-ingress -n web-app -o yaml | grep ingressClassName
# If missing, add it:
kubectl edit ingress web-ingress -n web-app
# Add: spec.ingressClassName: nginx

# e) Wrong host
# Verify the host matches what you're curling

# Step 3: Fix the identified issue
kubectl edit ingress web-ingress -n web-app
# Correct the service name, port, path, or ingressClassName

# Step 4: Verify
kubectl describe ingress web-ingress -n web-app
# Check Events for errors
# Check Backends shows correct service:port (endpoints)
```

**Common causes of 404:**
1. Service name typo in Ingress backend
2. Wrong port number (e.g., targetPort instead of service port)
3. Missing `ingressClassName`
4. pathType mismatch (Exact when Prefix needed, or vice versa)
</details>

---

### PQ41. NetworkPolicy — Adjust Pod Labels to Match Existing Policy

**Source:** [KodeKloud Forum — Network Policy CKAD Question](https://kodekloud.com/community/t/network-policy-ckad-question/468278) — Candidate posted this exact scenario. Also [TechWithMohamed](https://techwithmohamed.com/blog/ckad-exam-study-guide/): "Don't modify the policy — adjust Pod labels."
**Confidence:** verbatim (posted by candidate on KodeKloud forum)

**Task:** In namespace `ckad00018`, pods `web` and `db` exist. A new pod `ckad00018-newpod` has been created. Configure `ckad00018-newpod` so that it can send and receive traffic **only** to and from pods `web` and `db`, using existing NetworkPolicies.

**You must NOT create, modify, or delete any NetworkPolicy.** Only adjust pod labels.

<details>
<summary><b>Solution</b></summary>

```bash
# Step 1: Examine existing NetworkPolicies
kubectl get networkpolicies -n ckad00018
kubectl describe networkpolicy -n ckad00018

# Step 2: Check what labels the policies select
# Look at podSelector, ingress.from.podSelector, egress.to.podSelector
# e.g., the policy allows traffic between pods with label 'app: trusted'

# Step 3: Check labels on web and db pods
kubectl get pods -n ckad00018 --show-labels
# e.g., web has app=trusted, db has app=trusted

# Step 4: Label the new pod to match the policy
kubectl label pod ckad00018-newpod -n ckad00018 app=trusted

# Step 5: Verify — the new pod should now be covered by the NetworkPolicy
kubectl get pods -n ckad00018 --show-labels

# Test connectivity
kubectl exec ckad00018-newpod -n ckad00018 -- wget -qO- --timeout=2 http://web
kubectl exec ckad00018-newpod -n ckad00018 -- wget -qO- --timeout=2 http://db
```

**Key insight:** This is a tricky exam pattern — you're NOT asked to write a NetworkPolicy (which candidates expect). Instead, you must read existing policies, understand their selectors, and add the right labels to a pod so it matches. Read the question carefully!
</details>

---

### PQ42. Service Creation with Verification and Output to File

**Source:** [Killer.sh CKAD Simulator Q10](https://ettoreciarcia.com/killersh-simulations/CKAD.html) — "Create Service, test with curl, save response and logs to files."
**Confidence:** verbatim (killer.sh simulator)

**Task:**
1. Create a Pod named `api-pod` using `nginx:1.17.3-alpine` in namespace `pluto`
2. Create a ClusterIP Service named `api-svc` exposing the Pod on port 3333 targeting container port 80
3. Test the Service with `curl` from a temporary pod and save the response to `/opt/course/10/service_test.html`
4. Save the logs of `api-pod` to `/opt/course/10/service_test.log`

<details>
<summary><b>Solution</b></summary>

```bash
# Create pod
kubectl run api-pod -n pluto --image=nginx:1.17.3-alpine --port=80

# Create service
kubectl expose pod api-pod -n pluto --name=api-svc --port=3333 --target-port=80

# Verify service
kubectl get svc api-svc -n pluto
kubectl get endpoints api-svc -n pluto

# Test with curl from a temp pod
kubectl run test-curl --image=busybox --rm -it --restart=Never -n pluto \
  -- wget -qO- http://api-svc:3333 > /opt/course/10/service_test.html

# Save logs
kubectl logs api-pod -n pluto > /opt/course/10/service_test.log

# Verify
cat /opt/course/10/service_test.html
cat /opt/course/10/service_test.log
```

**Key point:** `port` (3333) is what the Service listens on; `targetPort` (80) is what the container listens on. The curl hits port 3333.
</details>

---

### PQ43. Ingress with TLS Termination

**Source:** [Killer.sh patterns](https://ettoreciarcia.com/killersh-simulations/CKAD.html) + [Multiple candidate reports on Medium](https://medium.com/@araviku04/ckad-2026-what-to-expect-how-i-passed-448f134ac8b5) — TLS Ingress is in the CKAD curriculum.
**Confidence:** paraphrased

**Task:** Create an Ingress named `secure-app-ingress` in namespace `web` that:
1. Uses IngressClass `nginx`
2. Terminates TLS for `secure.example.com` using an existing Secret `tls-cert`
3. Routes `secure.example.com/` (Prefix) to Service `web-svc` on port 80
4. Routes `secure.example.com/api` (Exact) to Service `api-svc` on port 8080

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: secure-app-ingress
  namespace: web
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - secure.example.com
    secretName: tls-cert
  rules:
  - host: secure.example.com
    http:
      paths:
      - path: /api
        pathType: Exact
        backend:
          service:
            name: api-svc
            port:
              number: 8080
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-svc
            port:
              number: 80
```

```bash
kubectl apply -f /tmp/secure-ingress.yaml
kubectl describe ingress secure-app-ingress -n web
```

**Key points:**
- More specific paths (`/api` Exact) must come before catch-all (`/` Prefix)
- The TLS Secret must be type `kubernetes.io/tls` with `tls.crt` and `tls.key` data
- If creating the Secret: `kubectl create secret tls tls-cert --cert=tls.crt --key=tls.key -n web`
</details>

---

## Domain 5: Application Observability and Maintenance (15%) — Continued

### PQ44. Pod Running But Not Receiving Traffic (Readiness Probe Failure)

**Source:** [KodeKloud CKAD Verification Guide](https://kodekloud.com/blog/ckad-exam-verification-guide/) — "Pod appears Running but its service returns no response."
**Confidence:** paraphrased

**Task:** A Pod named `api-server` in namespace `production` shows status `Running` but the Service `api-svc` returns no response when curled. Investigate and fix the issue.

<details>
<summary><b>Solution</b></summary>

```bash
# Step 1: Check pod readiness
kubectl get pods -n production
# Look at READY column: 0/1 means the readiness probe is failing

# Step 2: Check the readiness probe config
kubectl describe pod api-server -n production
# Look at:
# Readiness: http-get http://:8080/ready
# Conditions: Ready: False

# Step 3: Check what's actually running
kubectl exec api-server -n production -- wget -qO- http://localhost:8080/ready
# May return error — the endpoint or port might be wrong

# Step 4: Check what port the app is listening on
kubectl exec api-server -n production -- netstat -tlnp
# Or: ss -tlnp

# Step 5: Fix the readiness probe
# If the app listens on port 3000 but probe checks 8080:
kubectl get pod api-server -n production -o yaml > /tmp/fix-api.yaml
# Edit: change readiness probe port from 8080 to 3000
kubectl delete pod api-server -n production --force --grace-period=0
kubectl apply -f /tmp/fix-api.yaml

# Step 6: Verify
kubectl get pods -n production
# READY: 1/1
kubectl get endpoints api-svc -n production
# Should show the pod IP
```

**Key insight:** `Running` ≠ `Ready`. A pod can be Running but if its readiness probe fails, it's removed from Service endpoints and receives no traffic. Always check the READY column.
</details>

---

### PQ45. Move Pod Between Namespaces

**Source:** [Killer.sh CKAD Simulator Q7](https://ettoreciarcia.com/killersh-simulations/CKAD.html) — "Search for the correct Pod in Namespace 'saturn' and move it to Namespace 'neptune'."
**Confidence:** verbatim (killer.sh simulator)

**Task:** Find the Pod with label `project=my-happy-shop` in namespace `saturn` and move it to namespace `neptune`.

<details>
<summary><b>Solution</b></summary>

```bash
# Find the pod
kubectl get pods -n saturn -l project=my-happy-shop
# e.g., pod name: web-server-abc123

# Export the pod YAML
kubectl get pod web-server-abc123 -n saturn -o yaml > /tmp/move-pod.yaml

# Clean up the YAML — remove:
# - metadata.namespace (change to neptune)
# - metadata.uid
# - metadata.resourceVersion
# - metadata.creationTimestamp
# - status section entirely
vi /tmp/move-pod.yaml
# Change namespace: saturn → namespace: neptune

# Delete from source namespace
kubectl delete pod web-server-abc123 -n saturn --force --grace-period=0

# Create in target namespace
kubectl apply -f /tmp/move-pod.yaml

# Verify
kubectl get pods -n neptune -l project=my-happy-shop
```

**Key insight:** Pods cannot be moved between namespaces directly. You must export → clean → change namespace → delete original → recreate. This is a common exam task that tests your understanding of Kubernetes resource lifecycle.
</details>

---

### PQ46. JSONPath for Extracting Pod Information

**Source:** [KodeKloud CKAD Questions](https://github.com/jamesbuckett/ckad-questions) — JSONPath extraction is part of the observability domain.
**Confidence:** paraphrased

**Task:**
1. Get the `hostIP` of a pod named `json-pod` in namespace `data` using JSONPath and save it to `/opt/answers/host-ip.txt`
2. Get the pod's container image using JSONPath and save to `/opt/answers/image.txt`
3. List all pod names in namespace `data` using JSONPath

<details>
<summary><b>Solution</b></summary>

```bash
# hostIP
kubectl get pod json-pod -n data \
  -o jsonpath='{.status.hostIP}' > /opt/answers/host-ip.txt

# Container image
kubectl get pod json-pod -n data \
  -o jsonpath='{.spec.containers[0].image}' > /opt/answers/image.txt

# All pod names in namespace
kubectl get pods -n data \
  -o jsonpath='{.items[*].metadata.name}'

# Alternatively, one per line:
kubectl get pods -n data \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}'

# Verify
cat /opt/answers/host-ip.txt
cat /opt/answers/image.txt
```

**Useful JSONPath patterns for the exam:**
```bash
# Get all container images across all pods
kubectl get pods -A -o jsonpath='{range .items[*]}{.spec.containers[*].image}{"\n"}{end}'

# Get pod name and status
kubectl get pods -n data -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.phase}{"\n"}{end}'

# Get specific annotation
kubectl get pod <name> -o jsonpath='{.metadata.annotations.my-annotation}'
```
</details>

---

### PQ47. Startup Probe for Slow-Starting Application

**Source:** [Killer.sh patterns](https://ettoreciarcia.com/killersh-simulations/CKAD.html) + [KodeKloud Verification Guide](https://kodekloud.com/blog/ckad-exam-verification-guide/) — Startup probes are in the current CKAD curriculum.
**Confidence:** paraphrased

**Task:** A Deployment `slow-app` in namespace `monitoring` runs a Java application that takes up to 60 seconds to start. Currently, the liveness probe restarts the container before it finishes starting.

Add a startup probe (HTTP GET `/started` on port 8080) that allows up to 120 seconds for startup (`failureThreshold=24`, `periodSeconds=5`). Keep the existing liveness probe as-is.

<details>
<summary><b>Solution</b></summary>

```bash
kubectl edit deployment slow-app -n monitoring
```

Add the startup probe to the container spec:

```yaml
        startupProbe:
          httpGet:
            path: /started
            port: 8080
          failureThreshold: 24
          periodSeconds: 5
        # Existing liveness probe stays unchanged
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8080
          periodSeconds: 15
          failureThreshold: 3
```

```bash
kubectl rollout status deployment/slow-app -n monitoring
kubectl describe deployment slow-app -n monitoring | grep -A 5 "Startup\|Liveness"
```

**Key insight:** While the startup probe is configured and hasn't succeeded, liveness and readiness probes are **disabled**. This gives the container time to start. Total startup allowance = `failureThreshold × periodSeconds` = 24 × 5 = 120 seconds. After startup probe succeeds, liveness probe takes over.
</details>

---

### PQ48. ConfigMap as Volume for Web Content

**Source:** [Killer.sh CKAD Simulator Q15](https://ettoreciarcia.com/killersh-simulations/CKAD.html) — "Create ConfigMap from file, verify nginx serves content."
**Confidence:** verbatim (killer.sh simulator)

**Task:**
1. A file exists at `/opt/course/15/web-moon.html` with HTML content
2. Create a ConfigMap named `configmap-web-moon-html` in namespace `moon` from this file, with the key `index.html`
3. An nginx Deployment `web-moon` exists in `moon` that already mounts this ConfigMap. Verify it serves the correct content by curling the Service.

<details>
<summary><b>Solution</b></summary>

```bash
# Create ConfigMap from file with a specific key
kubectl create configmap configmap-web-moon-html -n moon \
  --from-file=index.html=/opt/course/15/web-moon.html

# Verify the ConfigMap
kubectl describe configmap configmap-web-moon-html -n moon

# The Deployment should automatically pick up the ConfigMap
# (if it was already configured to mount it)

# Find the Service
kubectl get svc -n moon

# Test the content
kubectl run test-curl --image=busybox --rm -it --restart=Never -n moon \
  -- wget -qO- http://web-moon-svc
# Should display the HTML content from web-moon.html
```

**Key point:** `--from-file=index.html=/path/to/file` creates a ConfigMap where the key is `index.html` (not the filename). This is important when the Deployment mounts the ConfigMap and expects a specific key name.
</details>

---

### PQ49. Sidecar Container Added to Existing Deployment

**Source:** [Killer.sh CKAD Simulator Q16](https://ettoreciarcia.com/killersh-simulations/CKAD.html) — "Add sidecar container to Deployment that tails log file."
**Confidence:** verbatim (killer.sh simulator)

**Task:** A Deployment named `cleaner` exists in namespace `mercury`. Its main container writes logs to `/var/log/cleaner/cleaner.log` via an emptyDir volume mounted at `/var/log/cleaner`.

Add a sidecar container named `logger-con` using `busybox:1.31.0` that:
- Mounts the same volume at `/var/log/cleaner`
- Runs `tail -f /var/log/cleaner/cleaner.log` to stream logs to stdout

<details>
<summary><b>Solution</b></summary>

```bash
kubectl edit deployment cleaner -n mercury
```

Add the sidecar container to the `spec.template.spec.containers` array:

```yaml
      containers:
      - name: cleaner    # existing container
        image: # existing image
        volumeMounts:
        - name: logs
          mountPath: /var/log/cleaner
      - name: logger-con   # NEW sidecar
        image: busybox:1.31.0
        command: ["sh", "-c", "tail -f /var/log/cleaner/cleaner.log"]
        volumeMounts:
        - name: logs
          mountPath: /var/log/cleaner
      volumes:
      - name: logs        # should already exist
        emptyDir: {}
```

```bash
kubectl rollout status deployment/cleaner -n mercury

# Verify sidecar is streaming logs
kubectl logs deployment/cleaner -n mercury -c logger-con
```

**Key technique:** When adding a sidecar to an existing Deployment, use `kubectl edit` to add the new container to the containers array. The volume (emptyDir) should already exist — just add a `volumeMount` for it in the new container.
</details>

---

### PQ50. Events Filtering and Sorting

**Source:** [KodeKloud CKAD Questions](https://github.com/jamesbuckett/ckad-questions) + [Multiple candidate reports](https://kodekloud.com/blog/ckad-exam-verification-guide/)
**Confidence:** paraphrased

**Task:**
1. Get all events in namespace `troubleshoot` sorted by creation timestamp and save to `/opt/answers/events.txt`
2. Get events related to Pod `broken-app` only
3. Get Warning events across all namespaces from the last 10 minutes

<details>
<summary><b>Solution</b></summary>

```bash
# 1. All events sorted by timestamp
kubectl get events -n troubleshoot \
  --sort-by=.metadata.creationTimestamp > /opt/answers/events.txt

# 2. Events for a specific pod
kubectl get events -n troubleshoot \
  --field-selector involvedObject.name=broken-app

# 3. Warning events across all namespaces (last 10 minutes)
kubectl get events -A --field-selector type=Warning

# Alternative: using describe for pod-specific events
kubectl describe pod broken-app -n troubleshoot
# Events section at the bottom shows recent events for that pod

# Verify
cat /opt/answers/events.txt | head -20
```

**Key flags:**
- `--sort-by=.metadata.creationTimestamp` — chronological order
- `--field-selector involvedObject.name=<pod>` — filter by resource
- `--field-selector type=Warning` — only warnings
- `-A` — all namespaces
</details>

---

## Question Frequency Summary (Updated)

Based on 25+ candidate reports, killer.sh simulator analysis, and forum posts from 2025-2026:

| Rank | Task Type | Frequency | Domain | New? |
|------|-----------|-----------|--------|------|
| 1 | Deployments (create, update, rollback) | Very High | 3 | |
| 2 | ConfigMaps and Secrets | Very High | 1 | |
| 3 | Ingress (create + troubleshoot 404) | High | 4 | Updated |
| 4 | Multi-container Pods (sidecar/init) | High | 2 | |
| 5 | NetworkPolicies (including label-matching trick) | High | 4 | Updated |
| 6 | Services (ClusterIP, NodePort) + verification | High | 4 | |
| 7 | SecurityContext (pod + container level) | Medium-High | 1 | |
| 8 | Probes (liveness/readiness/startup) | Medium-High | 5 | |
| 9 | RBAC (Role/RoleBinding) | Medium | 1 | |
| 10 | Jobs/CronJobs (including create-from-cronjob) | Medium | 2 | Updated |
| 11 | Docker/Podman image build and export | Medium | 2 | **New** |
| 12 | Helm (install/upgrade/delete/fix broken) | Medium | 3 | Updated |
| 13 | Resource Requests/Limits + Quotas | Medium | 1 | Updated |
| 14 | Debugging (CrashLoopBackOff, broken secrets) | Medium | 5 | Updated |
| 15 | PV/PVC creation and mounting | Medium | 2 | Updated |
| 16 | Canary/Blue-Green deployments | Medium | 3 | **New** |
| 17 | Deprecated API version fixes | Low-Medium | 3/5 | **New** |
| 18 | CRDs (query and create custom resources) | Low-Medium | 1 | **New** |
| 19 | Move pod between namespaces | Low-Medium | 5 | **New** |
| 20 | JSONPath extraction | Low-Medium | 5 | **New** |

---

## Domain Heat Map

Which domains have the most reported questions (indicates real exam emphasis):

```
Domain 1 (Config & Security - 25%):  ████████████████ 12 questions (PQ1-6, PQ26-30)
Domain 2 (Design & Build - 20%):     ██████████████   10 questions (PQ7-9, PQ31-35)
Domain 3 (Deployment - 20%):         ████████████     10 questions (PQ10-12, PQ22-23, PQ36-39)
Domain 4 (Networking - 20%):         ██████████████   10 questions (PQ13-16, PQ24, PQ40-43)
Domain 5 (Observability - 15%):      ████████         8 questions  (PQ17-21, PQ25, PQ44-50)
```

**Key pattern:** Domain 1 questions appear more frequently than its 25% weight suggests — expect 4-5 tasks from this domain. Deployments (Domain 3) dominate by volume even though they're "only" 20%.

---

## Patterns Section — Recurring Themes Across Sources

These patterns appeared in 3+ independent sources:

| Pattern | Sources | Significance |
|---------|---------|-------------|
| **Debug broken resources** (wrong secret, wrong image, wrong probe) | 5/8 sources | ~30% of tasks involve fixing existing broken resources, not creating from scratch |
| **NetworkPolicy label trick** (adjust labels, don't modify policy) | 3/8 sources | Candidates consistently report this as unexpected — study it |
| **Docker/Podman build + save** | 4/8 sources | Confirmed on real exam; know `docker build`, `tag`, `save`, `push` |
| **Helm multi-operation** (install + upgrade + delete + fix) | 4/8 sources | Exam may test multiple Helm operations in one task |
| **Pod-to-Deployment conversion** | 3/8 sources | Export pod YAML → wrap in Deployment template → add features |
| **CronJob → Job creation** | 3/8 sources | `kubectl create job --from=cronjob/<name>` is a must-know command |
| **Ingress troubleshooting** (not just creation) | 4/8 sources | Fixing a broken Ingress is as likely as creating one from scratch |
| **SSH per question** | 3/8 sources | Aliases don't persist between questions; set them up quickly each time |

---

## Deep Research Sources

| Source | Type | URL |
|--------|------|-----|
| Killer.sh CKAD Simulator (leaked) | Simulator questions | ettoreciarcia.com/killersh-simulations/CKAD.html |
| TechWithMohamed — CKAD 2025 (92/100) | Candidate report | techwithmohamed.com/blog/ckad-exam-study-guide/ |
| KodeKloud Forum — CKAD Experience (91%) | Candidate report | kodekloud.com/community/t/sharing-my-experience-with-the-exam |
| KodeKloud Forum — NetworkPolicy Q | Verbatim question | kodekloud.com/community/t/network-policy-ckad-question/468278 |
| KodeKloud Forum — Ingress Q | Verbatim question | kodekloud.com/community/t/ckad-ingress-related-question/478389 |
| dev.to — CKAD Easier Than CKA (81%) | Candidate report (Jan 2026) | dev.to/suzuki0430/ckad-is-easier-than-cka |
| KodeKloud Verification Guide | Exam patterns | kodekloud.com/blog/ckad-exam-verification-guide/ |
| dgkanatsios/CKAD-exercises (28k stars) | Practice repo | github.com/dgkanatsios/CKAD-exercises |
| jamesbuckett/ckad-questions | Practice repo | github.com/jamesbuckett/ckad-questions |
| Matthew Palmer CKAD Practice Exam | Practice exam | matthewpalmer.net/kubernetes-app-developer/articles/ckad-practice-exam.html |
| Medium — CKAD 2026 What to Expect | Candidate report | medium.com/@araviku04/ckad-2026-what-to-expect |
| Medium — CKAD Failed Attempt Lessons | Candidate report | safeti.medium.com/ckad-preparation-guide-lessons-from-my-failed-attempt |
| DevOpsCube CKAD Guide | Study guide | devopscube.com/ckad-exam-study-guide/ |
| ContainersSimplified 150 Questions | Practice bank | containerssimplified.com/learning/kubernetes-practice-question/ |
