# CKAD Mock Exam 1

**Duration:** 2 hours | **Tasks:** 16 | **Passing Score:** 66% (≥11/16) | **Difficulty:** Standard

> **Instructions:** This mock exam simulates the real CKAD exam. Complete all tasks using only `kubectl` and the Kubernetes documentation (kubernetes.io/docs). Time yourself strictly — 2 hours maximum. Do NOT look at the answer key until you've attempted all tasks.
>
> Each task specifies the cluster context and namespace. Always switch context first: `kubectl config use-context <context>`

---

## Questions

### Task 1 — ConfigMap and Pod [Domain 1]
**Context:** `k8s-cluster1` | **Namespace:** `data`

Create a ConfigMap named `cache-config` with the following data:
- `CACHE_SIZE=256`
- `CACHE_TTL=3600`
- `CACHE_BACKEND=redis`

Create a Pod named `cache-app` using image `redis:7.0` that loads all keys from the ConfigMap as environment variables.

---

### Task 2 — Secret and Volume Mount [Domain 1]
**Context:** `k8s-cluster1` | **Namespace:** `secure-app`

Create a Secret named `api-keys` with:
- `primary-key=abc123xyz`
- `backup-key=def456uvw`

Create a Pod named `api-consumer` using `busybox:1.36` that mounts this Secret at `/etc/api-keys/` as a volume with file permissions `0444`. The pod should run `sleep 3600`.

---

### Task 3 — SecurityContext [Domain 1]
**Context:** `k8s-cluster1` | **Namespace:** `hardened`

Create a Pod named `locked-down` using image `nginx:1.25` that:
- Runs as user 1001 and group 1001
- Has a read-only root filesystem
- Drops ALL capabilities and adds only `NET_BIND_SERVICE`
- Disallows privilege escalation
- Mounts an emptyDir at `/var/cache/nginx` and `/var/run` (nginx needs writable dirs)

---

### Task 4 — RBAC [Domain 1]
**Context:** `k8s-cluster1` | **Namespace:** `team-alpha`

Create:
1. A ServiceAccount named `ci-bot`
2. A Role named `ci-role` that allows `get`, `list`, `create`, `update` on `deployments` (apps API group) and `get`, `list` on `pods` and `services`
3. A RoleBinding named `ci-binding` that binds `ci-role` to `ci-bot`

---

### Task 5 — Multi-Container Pod [Domain 2]
**Context:** `k8s-cluster1` | **Namespace:** `web-apps`

Create a Pod named `web-logger` with:
1. Container `web` running `nginx:1.25` serving content on port 80
2. Container `logger` running `busybox:1.36` that tails `/var/log/nginx/access.log`

Both containers share an emptyDir volume mounted at `/var/log/nginx` in both containers.

---

### Task 6 — Job [Domain 2]
**Context:** `k8s-cluster2` | **Namespace:** `batch-processing`

Create a Job named `data-processor` that:
- Uses image `busybox:1.36`
- Runs the command: `sh -c "echo Processing item $RANDOM && sleep 10"`
- Requires 4 successful completions
- Runs 2 pods in parallel
- Has an active deadline of 120 seconds
- Has a backoff limit of 3

---

### Task 7 — Init Container [Domain 2]
**Context:** `k8s-cluster2` | **Namespace:** `web-apps`

Create a Pod named `webapp` with:
1. An init container named `init-config` (image `busybox:1.36`) that writes `server_ready=true` to `/config/status`
2. A main container named `app` (image `nginx:1.25`) that mounts the same volume at `/usr/share/nginx/html`

Use an emptyDir volume for sharing data.

---

### Task 8 — Deployment with Rolling Update [Domain 3]
**Context:** `k8s-cluster2` | **Namespace:** `production`

Create a Deployment named `payment-api` with:
- 5 replicas of `httpd:2.4.57`
- Rolling update strategy: `maxSurge=2`, `maxUnavailable=1`
- Container port 80

Then update the image to `httpd:2.4.58` and verify the rollout.

---

### Task 9 — Deployment Rollback [Domain 3]
**Context:** `k8s-cluster2` | **Namespace:** `production`

The Deployment `payment-api` from Task 8 has been updated to a broken image `httpd:9.9.9`. The rollout is stuck. Roll it back to the last working version and verify all pods are running.

---

### Task 10 — Helm [Domain 3]
**Context:** `k8s-cluster2` | **Namespace:** `helm-apps`

Using Helm:
1. Add the Bitnami repository (https://charts.bitnami.com/bitnami)
2. Install chart `bitnami/redis` as release `my-cache` in namespace `helm-apps` with `architecture=standalone`
3. List the installed releases in the namespace

---

### Task 11 — ClusterIP and NodePort Services [Domain 4]
**Context:** `k8s-cluster1` | **Namespace:** `services`

1. Create a Deployment named `frontend` with 2 replicas of `nginx:1.25`
2. Expose it as a ClusterIP Service named `frontend-internal` on port 80
3. Also expose it as a NodePort Service named `frontend-external` on port 80 with nodePort 31080

---

### Task 12 — Ingress [Domain 4]
**Context:** `k8s-cluster1` | **Namespace:** `services`

Create an Ingress named `app-routes` that:
- Uses IngressClass `nginx`
- Routes `shop.example.com/products` (Prefix) to Service `products-svc` port 8080
- Routes `shop.example.com/cart` (Prefix) to Service `cart-svc` port 8080
- Routes `admin.example.com/` (Prefix) to Service `admin-svc` port 9090

---

### Task 13 — NetworkPolicy [Domain 4]
**Context:** `k8s-cluster1` | **Namespace:** `restricted`

Create a NetworkPolicy named `db-firewall` that:
- Applies to pods with label `tier=database`
- Allows ingress ONLY from pods with label `tier=application` on port 5432
- Allows egress ONLY to pods with label `tier=monitoring` on port 9090
- Denies all other traffic

---

### Task 14 — Probes [Domain 5]
**Context:** `k8s-cluster2` | **Namespace:** `monitoring`

Modify the Deployment `health-check-app` (already exists, running `nginx:1.25`) to add:
- A readiness probe: HTTP GET on `/ready` port 80, initial delay 5s, period 10s
- A liveness probe: HTTP GET on `/healthz` port 80, initial delay 15s, period 20s, failure threshold 3

---

### Task 15 — Debugging [Domain 5]
**Context:** `k8s-cluster2` | **Namespace:** `debug`

A Pod named `broken-pod` exists but is not running. Investigate the issue, identify the root cause, and fix the pod so it runs successfully. Document the commands you used and the root cause you found.

---

### Task 16 — Logging and Monitoring [Domain 5]
**Context:** `k8s-cluster2` | **Namespace:** `monitoring`

1. Find the pod consuming the most memory in namespace `monitoring`
2. Save the logs of that pod from the last 2 hours to `/tmp/high-mem-logs.txt`
3. Get the events in the namespace sorted by creation timestamp and save to `/tmp/namespace-events.txt`

---

## Answer Key

### Task 1 — Solution

```bash
kubectl config use-context k8s-cluster1
kubectl create namespace data

# Create ConfigMap
kubectl create configmap cache-config -n data \
  --from-literal=CACHE_SIZE=256 \
  --from-literal=CACHE_TTL=3600 \
  --from-literal=CACHE_BACKEND=redis

# Create Pod with envFrom
kubectl run cache-app -n data --image=redis:7.0 --dry-run=client -o yaml > /tmp/cache-app.yaml
```

Edit the YAML to add `envFrom`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cache-app
  namespace: data
spec:
  containers:
  - name: cache-app
    image: redis:7.0
    envFrom:
    - configMapRef:
        name: cache-config
```

```bash
kubectl apply -f /tmp/cache-app.yaml

# Verify
kubectl exec cache-app -n data -- env | grep -E "CACHE_SIZE|CACHE_TTL|CACHE_BACKEND"
```

---

### Task 2 — Solution

```bash
kubectl create namespace secure-app

# Create Secret
kubectl create secret generic api-keys -n secure-app \
  --from-literal=primary-key=abc123xyz \
  --from-literal=backup-key=def456uvw
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api-consumer
  namespace: secure-app
spec:
  containers:
  - name: api-consumer
    image: busybox:1.36
    command: ["sleep", "3600"]
    volumeMounts:
    - name: api-keys-vol
      mountPath: /etc/api-keys/
      readOnly: true
  volumes:
  - name: api-keys-vol
    secret:
      secretName: api-keys
      defaultMode: 0444
```

```bash
kubectl apply -f /tmp/api-consumer.yaml
kubectl exec api-consumer -n secure-app -- ls -la /etc/api-keys/
kubectl exec api-consumer -n secure-app -- cat /etc/api-keys/primary-key
```

---

### Task 3 — Solution

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: locked-down
  namespace: hardened
spec:
  securityContext:
    runAsUser: 1001
    runAsGroup: 1001
  containers:
  - name: nginx
    image: nginx:1.25
    securityContext:
      readOnlyRootFilesystem: true
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
        add: ["NET_BIND_SERVICE"]
    volumeMounts:
    - name: cache
      mountPath: /var/cache/nginx
    - name: run
      mountPath: /var/run
  volumes:
  - name: cache
    emptyDir: {}
  - name: run
    emptyDir: {}
```

```bash
kubectl create namespace hardened
kubectl apply -f /tmp/locked-down.yaml
kubectl get pod locked-down -n hardened
```

---

### Task 4 — Solution

```bash
kubectl create namespace team-alpha

# ServiceAccount
kubectl create serviceaccount ci-bot -n team-alpha

# Role
kubectl create role ci-role -n team-alpha \
  --verb=get,list,create,update --resource=deployments.apps \
  --verb=get,list --resource=pods \
  --verb=get,list --resource=services

# RoleBinding
kubectl create rolebinding ci-binding -n team-alpha \
  --role=ci-role --serviceaccount=team-alpha:ci-bot

# Verify
kubectl auth can-i create deployments -n team-alpha --as=system:serviceaccount:team-alpha:ci-bot
# yes
kubectl auth can-i delete pods -n team-alpha --as=system:serviceaccount:team-alpha:ci-bot
# no
```

Note: The `kubectl create role` command with multiple `--verb` and `--resource` flags may need to be done as a YAML file if the CLI doesn't support multiple rules. Alternative:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: ci-role
  namespace: team-alpha
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "create", "update"]
- apiGroups: [""]
  resources: ["pods", "services"]
  verbs: ["get", "list"]
```

---

### Task 5 — Solution

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-logger
  namespace: web-apps
spec:
  containers:
  - name: web
    image: nginx:1.25
    volumeMounts:
    - name: log-vol
      mountPath: /var/log/nginx
  - name: logger
    image: busybox:1.36
    command: ["sh", "-c", "tail -f /var/log/nginx/access.log"]
    volumeMounts:
    - name: log-vol
      mountPath: /var/log/nginx
  volumes:
  - name: log-vol
    emptyDir: {}
```

```bash
kubectl create namespace web-apps
kubectl apply -f /tmp/web-logger.yaml
kubectl logs web-logger -n web-apps -c logger
```

---

### Task 6 — Solution

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: data-processor
  namespace: batch-processing
spec:
  completions: 4
  parallelism: 2
  activeDeadlineSeconds: 120
  backoffLimit: 3
  template:
    spec:
      containers:
      - name: processor
        image: busybox:1.36
        command: ["sh", "-c", "echo Processing item $RANDOM && sleep 10"]
      restartPolicy: Never
```

```bash
kubectl create namespace batch-processing
kubectl apply -f /tmp/data-processor.yaml
kubectl get job data-processor -n batch-processing -w
```

---

### Task 7 — Solution

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
  namespace: web-apps
spec:
  initContainers:
  - name: init-config
    image: busybox:1.36
    command: ["sh", "-c", "echo 'server_ready=true' > /config/status"]
    volumeMounts:
    - name: shared
      mountPath: /config
  containers:
  - name: app
    image: nginx:1.25
    volumeMounts:
    - name: shared
      mountPath: /usr/share/nginx/html
  volumes:
  - name: shared
    emptyDir: {}
```

```bash
kubectl apply -f /tmp/webapp.yaml
kubectl exec webapp -n web-apps -- cat /usr/share/nginx/html/status
# Output: server_ready=true
```

---

### Task 8 — Solution

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-api
  namespace: production
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2
      maxUnavailable: 1
  selector:
    matchLabels:
      app: payment-api
  template:
    metadata:
      labels:
        app: payment-api
    spec:
      containers:
      - name: httpd
        image: httpd:2.4.57
        ports:
        - containerPort: 80
```

```bash
kubectl create namespace production
kubectl apply -f /tmp/payment-api.yaml
kubectl rollout status deployment/payment-api -n production

# Update image
kubectl set image deployment/payment-api httpd=httpd:2.4.58 -n production
kubectl rollout status deployment/payment-api -n production
```

---

### Task 9 — Solution

```bash
# Check rollout status (will show it's stuck)
kubectl rollout status deployment/payment-api -n production

# Check rollout history
kubectl rollout history deployment/payment-api -n production

# Rollback to previous version
kubectl rollout undo deployment/payment-api -n production

# Verify
kubectl rollout status deployment/payment-api -n production
kubectl get pods -n production -l app=payment-api
kubectl describe deployment payment-api -n production | grep Image
```

---

### Task 10 — Solution

```bash
# Add Bitnami repo
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Create namespace
kubectl create namespace helm-apps

# Install Redis
helm install my-cache bitnami/redis -n helm-apps --set architecture=standalone

# List releases
helm list -n helm-apps
```

---

### Task 11 — Solution

```bash
kubectl create namespace services

# Create deployment
kubectl create deployment frontend -n services --image=nginx:1.25 --replicas=2

# ClusterIP service
kubectl expose deployment frontend -n services --name=frontend-internal --port=80 --target-port=80

# NodePort service (generate YAML to set nodePort)
kubectl expose deployment frontend -n services --name=frontend-external \
  --port=80 --target-port=80 --type=NodePort --dry-run=client -o yaml > /tmp/frontend-np.yaml
```

Edit to add specific nodePort:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-external
  namespace: services
spec:
  type: NodePort
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 80
    nodePort: 31080
```

```bash
kubectl apply -f /tmp/frontend-np.yaml
kubectl get svc -n services
```

---

### Task 12 — Solution

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-routes
  namespace: services
spec:
  ingressClassName: nginx
  rules:
  - host: shop.example.com
    http:
      paths:
      - path: /products
        pathType: Prefix
        backend:
          service:
            name: products-svc
            port:
              number: 8080
      - path: /cart
        pathType: Prefix
        backend:
          service:
            name: cart-svc
            port:
              number: 8080
  - host: admin.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: admin-svc
            port:
              number: 9090
```

```bash
kubectl apply -f /tmp/app-routes.yaml
kubectl describe ingress app-routes -n services
```

---

### Task 13 — Solution

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-firewall
  namespace: restricted
spec:
  podSelector:
    matchLabels:
      tier: database
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          tier: application
    ports:
    - port: 5432
      protocol: TCP
  egress:
  - to:
    - podSelector:
        matchLabels:
          tier: monitoring
    ports:
    - port: 9090
      protocol: TCP
```

```bash
kubectl create namespace restricted
kubectl apply -f /tmp/db-firewall.yaml
kubectl describe networkpolicy db-firewall -n restricted
```

---

### Task 14 — Solution

```bash
kubectl edit deployment health-check-app -n monitoring
```

Add probes to the container spec:

```yaml
        readinessProbe:
          httpGet:
            path: /ready
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /healthz
            port: 80
          initialDelaySeconds: 15
          periodSeconds: 20
          failureThreshold: 3
```

```bash
kubectl rollout status deployment/health-check-app -n monitoring
kubectl describe deployment health-check-app -n monitoring | grep -A 5 "Liveness\|Readiness"
```

---

### Task 15 — Solution

```bash
# Step 1: Check pod status
kubectl get pod broken-pod -n debug

# Step 2: Describe the pod
kubectl describe pod broken-pod -n debug

# Step 3: Check logs
kubectl logs broken-pod -n debug
kubectl logs broken-pod -n debug --previous

# Step 4: Check events
kubectl get events -n debug --sort-by=.metadata.creationTimestamp

# Common fixes based on root cause:
# - ImagePullBackOff: Fix image name
#   kubectl edit pod broken-pod -n debug (change image)
#   OR delete and recreate with correct image
#
# - CrashLoopBackOff: Fix command/args
#   kubectl get pod broken-pod -n debug -o yaml > /tmp/fix.yaml
#   Edit /tmp/fix.yaml, delete old pod, apply fixed version
#
# - Pending (no node): Check resource requests, node capacity, taints
#
# - Missing ConfigMap/Secret: Create the missing resource
```

---

### Task 16 — Solution

```bash
# Find pod with most memory
kubectl top pods -n monitoring --sort-by=memory

# Save the pod name
TOP_POD=$(kubectl top pods -n monitoring --sort-by=memory --no-headers | head -1 | awk '{print $1}')

# Get logs from last 2 hours
kubectl logs $TOP_POD -n monitoring --since=2h > /tmp/high-mem-logs.txt

# Get sorted events
kubectl get events -n monitoring --sort-by=.metadata.creationTimestamp > /tmp/namespace-events.txt

# Verify
cat /tmp/high-mem-logs.txt | head
cat /tmp/namespace-events.txt | head
```
