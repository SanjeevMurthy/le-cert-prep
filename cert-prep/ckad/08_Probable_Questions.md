# CKAD Probable Exam Questions

25 questions sourced from recent candidate reports, blogs, forums, and exam experience posts. Each includes a source citation and the full solution.

> **Note:** The CKAD exam draws from a question bank, so exact questions vary between sittings. However, these represent the most commonly reported task types and scenarios. Focus on the patterns, not memorizing specific questions.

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

## Question Frequency Summary

Based on candidate reports, the most frequently appearing task types:

| Rank | Task Type | Frequency | Domain |
|------|-----------|-----------|--------|
| 1 | Deployments (create, update, rollback) | Very High | 3 |
| 2 | ConfigMaps and Secrets | Very High | 1 |
| 3 | Ingress | High | 4 |
| 4 | Multi-container Pods (sidecar/init) | High | 2 |
| 5 | NetworkPolicies | High | 4 |
| 6 | Services (ClusterIP, NodePort) | High | 4 |
| 7 | SecurityContext | Medium-High | 1 |
| 8 | Probes (liveness/readiness) | Medium-High | 5 |
| 9 | RBAC (Role/RoleBinding) | Medium | 1 |
| 10 | Jobs/CronJobs | Medium | 2 |
| 11 | Debugging (CrashLoopBackOff) | Medium | 5 |
| 12 | Helm (install/upgrade) | Medium | 3 |
| 13 | Resource Requests/Limits | Medium | 1 |
| 14 | Logging (kubectl logs) | Medium | 5 |
| 15 | PVCs | Low-Medium | 2 |
