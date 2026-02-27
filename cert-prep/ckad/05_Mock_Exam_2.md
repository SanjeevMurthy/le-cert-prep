# CKAD Mock Exam 2 — Advanced

**Duration:** 2 hours | **Tasks:** 16 | **Passing Score:** 66% (≥11/16) | **Difficulty:** Hard

> **Instructions:** This mock exam is intentionally harder than Mock Exam 1 and the real CKAD exam. If you can score 70%+ on this exam within the time limit, you are well-prepared for the actual exam.
>
> Each task specifies the cluster context and namespace. Always switch context first.

---

## Questions

### Task 1 — ConfigMap from File + Selective Env Vars [Domain 1]
**Context:** `k8s-prod` | **Namespace:** `ecommerce`

A configuration file exists at `/opt/app/database.properties` with the following content:
```
db.host=postgres.ecommerce.svc
db.port=5432
db.name=shopdb
db.pool.size=20
db.pool.timeout=30000
```

Create a ConfigMap named `db-properties` from this file. Then create a Pod named `shop-api` using `busybox:1.36` that:
- Sets env var `DATABASE_HOST` from ConfigMap key `db.host`
- Sets env var `DATABASE_NAME` from ConfigMap key `db.name`
- Mounts the entire ConfigMap as a volume at `/etc/db-config/`
- Runs `sh -c "env && cat /etc/db-config/database.properties && sleep 3600"`

---

### Task 2 — Complex RBAC [Domain 1]
**Context:** `k8s-prod` | **Namespace:** `ci-cd`

Set up the following RBAC configuration:
1. Create ServiceAccount `pipeline-runner`
2. Create a Role `pipeline-role` that can:
   - `get`, `list`, `create`, `update`, `delete` on `deployments` and `services`
   - `get`, `list` on `pods` and `pods/log`
   - `create` on `jobs`
3. Bind the role to the ServiceAccount
4. Verify that `pipeline-runner` can create deployments but cannot delete pods

---

### Task 3 — Pod SecurityContext + ServiceAccount [Domain 1]
**Context:** `k8s-prod` | **Namespace:** `secure`

Create a Pod named `secure-worker` using `nginx:1.25` that:
- Uses ServiceAccount `worker-sa` (create it first)
- Does NOT automount the ServiceAccount token
- Runs as non-root (runAsNonRoot: true, runAsUser: 10001)
- Has fsGroup 20001
- Has a read-only root filesystem
- Drops ALL capabilities
- Mounts writable emptyDir volumes at `/var/cache/nginx`, `/var/run`, and `/tmp`

---

### Task 4 — ResourceQuota + LimitRange Interaction [Domain 1]
**Context:** `k8s-prod` | **Namespace:** `quota-test`

1. Create a LimitRange named `mem-limits` that sets:
   - Default memory request: 128Mi
   - Default memory limit: 256Mi
   - Min memory: 64Mi
   - Max memory: 512Mi

2. Create a ResourceQuota named `mem-quota` that limits:
   - Total memory requests to 1Gi
   - Total memory limits to 2Gi
   - Maximum 5 pods

3. Create a Pod named `quota-pod` with image `nginx:1.25` and memory request 200Mi, limit 400Mi
4. Verify the quota usage after creating the pod

---

### Task 5 — Complex Multi-Container with Init + Sidecar [Domain 2]
**Context:** `k8s-staging` | **Namespace:** `complex-app`

Create a Pod named `full-stack` with:
1. **Init container** `init-db-check`: uses `busybox:1.36`, runs `sh -c "until nslookup db-service.complex-app.svc.cluster.local; do echo 'Waiting for DB'; sleep 3; done"`
2. **Init container** `init-schema`: uses `busybox:1.36`, writes "schema_version=3.2" to `/shared/schema.txt`
3. **Main container** `app`: uses `nginx:1.25`, mounts shared volume at `/app/config`
4. **Sidecar container** `metrics`: uses `busybox:1.36`, runs `sh -c "while true; do echo $(date) metrics_collected >> /app/config/metrics.log; sleep 10; done"`

All containers share an emptyDir volume named `shared-data`.

---

### Task 6 — CronJob with Edge Cases [Domain 2]
**Context:** `k8s-staging` | **Namespace:** `scheduling`

Create a CronJob named `report-gen` that:
- Runs at 6:15 AM on weekdays only (Mon-Fri)
- Uses image `busybox:1.36`
- Runs `sh -c "echo Report $(date '+%Y-%m-%d') generated && sleep 30"`
- Uses concurrency policy `Replace` (kill old job if new one starts)
- Keeps 5 successful and 2 failed job history entries
- Has a starting deadline of 200 seconds
- Each job has a backoff limit of 2 and active deadline of 120 seconds

---

### Task 7 — PVC with Specific StorageClass [Domain 2]
**Context:** `k8s-staging` | **Namespace:** `storage`

1. Create a PersistentVolumeClaim named `fast-storage` with:
   - StorageClass: `fast-ssd`
   - Access mode: `ReadWriteOnce`
   - Size: 5Gi

2. Create a Deployment named `db-app` with 1 replica of `postgres:15` that:
   - Mounts the PVC at `/var/lib/postgresql/data`
   - Sets env var `POSTGRES_PASSWORD=mysecretpw` from a Secret named `pg-secret`
   - Sets env var `PGDATA=/var/lib/postgresql/data/pgdata`
   - Has resource requests: cpu 250m, memory 256Mi

---

### Task 8 — Complex Deployment Update Scenario [Domain 3]
**Context:** `k8s-staging` | **Namespace:** `production`

1. Create a Deployment `order-service` with 6 replicas of `httpd:2.4.57`, rolling update strategy (maxSurge=1, maxUnavailable=2)
2. Record the deployment in history (use `--record` or annotation)
3. Update the image to `httpd:2.4.58`
4. While the update is in progress, pause it
5. Resume the update
6. Verify the rollout completed
7. Check the revision history

---

### Task 9 — HPA + Scale Down [Domain 3]
**Context:** `k8s-staging` | **Namespace:** `production`

1. A Deployment named `web-tier` with 5 replicas of `nginx:1.25` exists
2. Create an HPA named `web-hpa` targeting:
   - Min replicas: 2
   - Max replicas: 15
   - Target CPU utilization: 60%
3. Manually scale the deployment to 1 replica — what happens with the HPA?
4. Delete the HPA and verify the deployment stays at its current replica count

---

### Task 10 — Helm with Custom Values [Domain 3]
**Context:** `k8s-staging` | **Namespace:** `monitoring`

1. Install `bitnami/nginx` as `web-proxy` in namespace `monitoring` with these overrides:
   - `replicaCount=3`
   - `service.type=ClusterIP`
   - `resources.requests.memory=128Mi`
   - `resources.requests.cpu=100m`
2. Verify the release is deployed
3. Upgrade the release to `replicaCount=5`
4. Roll back to the first revision

---

### Task 11 — Ingress with TLS [Domain 4]
**Context:** `k8s-prod` | **Namespace:** `web`

1. Create a TLS Secret named `tls-secret` using cert and key files at `/opt/certs/tls.crt` and `/opt/certs/tls.key`
2. Create an Ingress named `secure-ingress` that:
   - Uses IngressClass `nginx`
   - Terminates TLS for host `secure.example.com` using `tls-secret`
   - Routes all traffic for `secure.example.com/` (Prefix) to Service `web-svc` port 443
   - Routes `secure.example.com/api` (Exact) to Service `api-svc` port 8443

---

### Task 12 — Complex NetworkPolicy [Domain 4]
**Context:** `k8s-prod` | **Namespace:** `microservices`

Create a NetworkPolicy named `api-gateway-policy` for pods labeled `role=api-gateway` that:
- **Ingress**: Allow from any namespace with label `zone=public` on ports 80 and 443
- **Ingress**: Allow from pods labeled `role=frontend` in the same namespace on port 8080
- **Egress**: Allow to pods labeled `role=backend` in the same namespace on port 3000
- **Egress**: Allow DNS resolution (port 53 TCP and UDP to any destination)
- Deny all other traffic

---

### Task 13 — Service Troubleshooting [Domain 4]
**Context:** `k8s-prod` | **Namespace:** `troubleshoot`

A Deployment `web-app` (3 replicas, image nginx:1.25, container port 80) exists and all pods are running. A Service `web-svc` exists but is not routing traffic to the pods. Diagnose and fix the issue. (Hint: the service selector doesn't match the pod labels)

---

### Task 14 — All Three Probe Types [Domain 5]
**Context:** `k8s-staging` | **Namespace:** `observability`

Create a Deployment named `resilient-app` with 3 replicas of `nginx:1.25` that has ALL three probe types:
- **Startup probe**: HTTP GET `/` port 80, failureThreshold 30, periodSeconds 5
- **Liveness probe**: HTTP GET `/healthz` port 80, initialDelaySeconds 0, periodSeconds 15, failureThreshold 3
- **Readiness probe**: HTTP GET `/ready` port 80, initialDelaySeconds 0, periodSeconds 5, successThreshold 1

---

### Task 15 — Multi-Container Debugging [Domain 5]
**Context:** `k8s-staging` | **Namespace:** `debug`

A Pod named `debug-me` has three containers: `web`, `cache`, and `worker`. Perform these tasks:
1. Get logs from the `worker` container only
2. Get the previous logs from the `web` container
3. Get the last 100 lines of logs from the `cache` container
4. Shell into the `web` container and check if port 80 is listening
5. Get all events related to this pod

---

### Task 16 — Resource Usage Analysis [Domain 5]
**Context:** `k8s-staging` | **Namespace:** `analysis`

1. List all pods in namespace `analysis` sorted by CPU usage
2. List all pods sorted by memory usage
3. Find the node with the highest CPU utilization
4. For the pod consuming the most CPU, save its full YAML spec to `/tmp/top-cpu-spec.yaml`
5. For the same pod, save its logs from the last 30 minutes to `/tmp/top-cpu-logs.txt`

---

## Answer Key

### Task 1 — Solution

```bash
kubectl config use-context k8s-prod
kubectl create namespace ecommerce

# Create the properties file
mkdir -p /opt/app
cat <<'EOF' > /opt/app/database.properties
db.host=postgres.ecommerce.svc
db.port=5432
db.name=shopdb
db.pool.size=20
db.pool.timeout=30000
EOF

# Create ConfigMap from file
kubectl create configmap db-properties -n ecommerce --from-file=/opt/app/database.properties
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shop-api
  namespace: ecommerce
spec:
  containers:
  - name: shop-api
    image: busybox:1.36
    command: ["sh", "-c", "env && cat /etc/db-config/database.properties && sleep 3600"]
    env:
    - name: DATABASE_HOST
      valueFrom:
        configMapKeyRef:
          name: db-properties
          key: db.host
    - name: DATABASE_NAME
      valueFrom:
        configMapKeyRef:
          name: db-properties
          key: db.name
    volumeMounts:
    - name: db-config
      mountPath: /etc/db-config/
  volumes:
  - name: db-config
    configMap:
      name: db-properties
```

Note: When creating a ConfigMap from a file with `--from-file`, the key is the filename (`database.properties`) and the value is the file contents. To use individual keys like `db.host`, you'd need to create the ConfigMap with `--from-env-file` instead:

```bash
kubectl create configmap db-properties -n ecommerce --from-env-file=/opt/app/database.properties
```

This makes each line a separate key-value pair in the ConfigMap.

```bash
kubectl apply -f /tmp/shop-api.yaml

# Verify
kubectl logs shop-api -n ecommerce | head -20
```

---

### Task 2 — Solution

```bash
kubectl create namespace ci-cd
kubectl create serviceaccount pipeline-runner -n ci-cd
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pipeline-role
  namespace: ci-cd
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "create", "update", "delete"]
- apiGroups: [""]
  resources: ["services"]
  verbs: ["get", "list", "create", "update", "delete"]
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list"]
- apiGroups: ["batch"]
  resources: ["jobs"]
  verbs: ["create"]
```

```bash
kubectl apply -f /tmp/pipeline-role.yaml

kubectl create rolebinding pipeline-binding -n ci-cd \
  --role=pipeline-role \
  --serviceaccount=ci-cd:pipeline-runner

# Verify
kubectl auth can-i create deployments -n ci-cd --as=system:serviceaccount:ci-cd:pipeline-runner
# yes
kubectl auth can-i delete pods -n ci-cd --as=system:serviceaccount:ci-cd:pipeline-runner
# no
kubectl auth can-i get pods/log -n ci-cd --as=system:serviceaccount:ci-cd:pipeline-runner
# yes
```

---

### Task 3 — Solution

```bash
kubectl create namespace secure
kubectl create serviceaccount worker-sa -n secure
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-worker
  namespace: secure
spec:
  serviceAccountName: worker-sa
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    fsGroup: 20001
  containers:
  - name: nginx
    image: nginx:1.25
    securityContext:
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
    volumeMounts:
    - name: cache
      mountPath: /var/cache/nginx
    - name: run
      mountPath: /var/run
    - name: tmp
      mountPath: /tmp
  volumes:
  - name: cache
    emptyDir: {}
  - name: run
    emptyDir: {}
  - name: tmp
    emptyDir: {}
```

```bash
kubectl apply -f /tmp/secure-worker.yaml
kubectl get pod secure-worker -n secure
kubectl exec secure-worker -n secure -- id
# uid=10001 gid=0(root) groups=20001
```

---

### Task 4 — Solution

```bash
kubectl create namespace quota-test
```

```yaml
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
kubectl apply -f /tmp/quota-lr.yaml

# Create pod with specific resources
kubectl run quota-pod -n quota-test --image=nginx:1.25 \
  --dry-run=client -o yaml > /tmp/quota-pod.yaml
```

Edit to add resources:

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
# Used: requests.memory=200Mi, limits.memory=400Mi, pods=1
```

---

### Task 5 — Solution

```bash
kubectl create namespace complex-app
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: full-stack
  namespace: complex-app
spec:
  initContainers:
  - name: init-db-check
    image: busybox:1.36
    command: ["sh", "-c", "until nslookup db-service.complex-app.svc.cluster.local; do echo 'Waiting for DB'; sleep 3; done"]
  - name: init-schema
    image: busybox:1.36
    command: ["sh", "-c", "echo 'schema_version=3.2' > /shared/schema.txt"]
    volumeMounts:
    - name: shared-data
      mountPath: /shared
  containers:
  - name: app
    image: nginx:1.25
    volumeMounts:
    - name: shared-data
      mountPath: /app/config
  - name: metrics
    image: busybox:1.36
    command: ["sh", "-c", "while true; do echo \"$(date) metrics_collected\" >> /app/config/metrics.log; sleep 10; done"]
    volumeMounts:
    - name: shared-data
      mountPath: /app/config
  volumes:
  - name: shared-data
    emptyDir: {}
```

```bash
kubectl apply -f /tmp/full-stack.yaml

# Create the db-service so init container passes
kubectl create service clusterip db-service -n complex-app --tcp=5432:5432

# Verify
kubectl get pod full-stack -n complex-app
kubectl exec full-stack -n complex-app -c app -- cat /app/config/schema.txt
```

---

### Task 6 — Solution

```bash
kubectl create namespace scheduling
```

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: report-gen
  namespace: scheduling
spec:
  schedule: "15 6 * * 1-5"
  concurrencyPolicy: Replace
  successfulJobsHistoryLimit: 5
  failedJobsHistoryLimit: 2
  startingDeadlineSeconds: 200
  jobTemplate:
    spec:
      backoffLimit: 2
      activeDeadlineSeconds: 120
      template:
        spec:
          containers:
          - name: reporter
            image: busybox:1.36
            command: ["sh", "-c", "echo Report $(date '+%Y-%m-%d') generated && sleep 30"]
          restartPolicy: OnFailure
```

```bash
kubectl apply -f /tmp/report-gen.yaml
kubectl get cronjob report-gen -n scheduling

# Test with manual trigger
kubectl create job --from=cronjob/report-gen test-report -n scheduling
kubectl logs job/test-report -n scheduling
```

---

### Task 7 — Solution

```bash
kubectl create namespace storage

# Create Secret for postgres password
kubectl create secret generic pg-secret -n storage --from-literal=POSTGRES_PASSWORD=mysecretpw
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: fast-storage
  namespace: storage
spec:
  storageClassName: fast-ssd
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: db-app
  namespace: storage
spec:
  replicas: 1
  selector:
    matchLabels:
      app: db-app
  template:
    metadata:
      labels:
        app: db-app
    spec:
      containers:
      - name: postgres
        image: postgres:15
        env:
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: pg-secret
              key: POSTGRES_PASSWORD
        - name: PGDATA
          value: /var/lib/postgresql/data/pgdata
        resources:
          requests:
            cpu: 250m
            memory: 256Mi
        volumeMounts:
        - name: db-storage
          mountPath: /var/lib/postgresql/data
      volumes:
      - name: db-storage
        persistentVolumeClaim:
          claimName: fast-storage
```

```bash
kubectl apply -f /tmp/db-app.yaml
kubectl get pvc fast-storage -n storage
kubectl get pods -n storage
```

---

### Task 8 — Solution

```bash
kubectl create namespace production
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: production
  annotations:
    kubernetes.io/change-cause: "Initial deployment httpd:2.4.57"
spec:
  replicas: 6
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 2
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
      - name: httpd
        image: httpd:2.4.57
```

```bash
kubectl apply -f /tmp/order-service.yaml
kubectl rollout status deployment/order-service -n production

# Update image
kubectl set image deployment/order-service httpd=httpd:2.4.58 -n production
kubectl annotate deployment/order-service kubernetes.io/change-cause="Update to httpd:2.4.58" -n production --overwrite

# Pause the rollout
kubectl rollout pause deployment/order-service -n production

# Resume the rollout
kubectl rollout resume deployment/order-service -n production

# Verify
kubectl rollout status deployment/order-service -n production

# Check history
kubectl rollout history deployment/order-service -n production
```

---

### Task 9 — Solution

```bash
# Create HPA
kubectl autoscale deployment web-tier -n production --name=web-hpa \
  --min=2 --max=15 --cpu-percent=60

# Verify HPA
kubectl get hpa web-hpa -n production

# Scale to 1 — HPA will override this and scale back to min (2)
kubectl scale deployment web-tier -n production --replicas=1
# After a short time, HPA will set replicas back to at least 2

# Verify
kubectl get deployment web-tier -n production
# Replicas will be 2 (HPA minimum)

# Delete HPA
kubectl delete hpa web-hpa -n production

# Deployment keeps its current replicas (doesn't reset)
kubectl get deployment web-tier -n production
```

---

### Task 10 — Solution

```bash
kubectl create namespace monitoring

# Add repo
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Install with custom values
helm install web-proxy bitnami/nginx -n monitoring \
  --set replicaCount=3 \
  --set service.type=ClusterIP \
  --set resources.requests.memory=128Mi \
  --set resources.requests.cpu=100m

# Verify
helm list -n monitoring
kubectl get pods -n monitoring

# Upgrade
helm upgrade web-proxy bitnami/nginx -n monitoring --set replicaCount=5

# Rollback
helm rollback web-proxy 1 -n monitoring

# Verify
helm history web-proxy -n monitoring
```

---

### Task 11 — Solution

```bash
# Create TLS Secret
kubectl create secret tls tls-secret -n web \
  --cert=/opt/certs/tls.crt \
  --key=/opt/certs/tls.key
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: secure-ingress
  namespace: web
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - secure.example.com
    secretName: tls-secret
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
              number: 8443
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-svc
            port:
              number: 443
```

```bash
kubectl apply -f /tmp/secure-ingress.yaml
kubectl describe ingress secure-ingress -n web
```

Note: Order matters — put the more specific path (`/api` Exact) before the less specific one (`/` Prefix).

---

### Task 12 — Solution

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-gateway-policy
  namespace: microservices
spec:
  podSelector:
    matchLabels:
      role: api-gateway
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          zone: public
    ports:
    - port: 80
      protocol: TCP
    - port: 443
      protocol: TCP
  - from:
    - podSelector:
        matchLabels:
          role: frontend
    ports:
    - port: 8080
      protocol: TCP
  egress:
  - to:
    - podSelector:
        matchLabels:
          role: backend
    ports:
    - port: 3000
      protocol: TCP
  - ports:
    - port: 53
      protocol: TCP
    - port: 53
      protocol: UDP
```

```bash
kubectl create namespace microservices
kubectl apply -f /tmp/api-gw-policy.yaml
kubectl describe networkpolicy api-gateway-policy -n microservices
```

Key points:
- DNS egress uses empty `to` field (any destination) with port 53
- Separate ingress rules for different sources (they are OR'd)
- Both TCP and UDP for DNS

---

### Task 13 — Solution

```bash
# Check pod labels
kubectl get pods -n troubleshoot --show-labels

# Check service selector
kubectl describe svc web-svc -n troubleshoot

# Check endpoints (will be empty if selector doesn't match)
kubectl get endpoints web-svc -n troubleshoot

# Compare: the service selector labels must match the pod labels
# Fix: patch the service selector to match actual pod labels
kubectl get deployment web-app -n troubleshoot -o jsonpath='{.spec.template.metadata.labels}'
# e.g., outputs: {"app":"web-app"}

kubectl get svc web-svc -n troubleshoot -o jsonpath='{.spec.selector}'
# e.g., outputs: {"app":"webapp"} (wrong!)

# Fix the service selector
kubectl patch svc web-svc -n troubleshoot -p '{"spec":{"selector":{"app":"web-app"}}}'

# Verify endpoints now populated
kubectl get endpoints web-svc -n troubleshoot
```

---

### Task 14 — Solution

```bash
kubectl create namespace observability
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: resilient-app
  namespace: observability
spec:
  replicas: 3
  selector:
    matchLabels:
      app: resilient-app
  template:
    metadata:
      labels:
        app: resilient-app
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        startupProbe:
          httpGet:
            path: /
            port: 80
          failureThreshold: 30
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /healthz
            port: 80
          initialDelaySeconds: 0
          periodSeconds: 15
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /ready
            port: 80
          initialDelaySeconds: 0
          periodSeconds: 5
          successThreshold: 1
```

```bash
kubectl apply -f /tmp/resilient-app.yaml
kubectl rollout status deployment/resilient-app -n observability
kubectl describe deployment resilient-app -n observability
```

Key insight: Startup probe must succeed before liveness and readiness probes become active. This prevents premature restarts for slow-starting applications.

---

### Task 15 — Solution

```bash
# 1. Logs from worker container
kubectl logs debug-me -n debug -c worker

# 2. Previous logs from web container
kubectl logs debug-me -n debug -c web --previous

# 3. Last 100 lines from cache container
kubectl logs debug-me -n debug -c cache --tail=100

# 4. Shell into web container
kubectl exec -it debug-me -n debug -c web -- /bin/sh
# Inside the shell:
# netstat -tlnp | grep 80
# OR
# ss -tlnp | grep 80
# OR
# cat /proc/net/tcp
# exit

# 5. Events for the pod
kubectl get events -n debug --field-selector involvedObject.name=debug-me --sort-by=.metadata.creationTimestamp
```

---

### Task 16 — Solution

```bash
# 1. Pods sorted by CPU
kubectl top pods -n analysis --sort-by=cpu

# 2. Pods sorted by memory
kubectl top pods -n analysis --sort-by=memory

# 3. Node with highest CPU
kubectl top nodes --sort-by=cpu | head -2

# 4. Get top CPU pod name and save spec
TOP_POD=$(kubectl top pods -n analysis --sort-by=cpu --no-headers | head -1 | awk '{print $1}')
kubectl get pod $TOP_POD -n analysis -o yaml > /tmp/top-cpu-spec.yaml

# 5. Save logs from last 30 minutes
kubectl logs $TOP_POD -n analysis --since=30m > /tmp/top-cpu-logs.txt

# Verify
ls -la /tmp/top-cpu-spec.yaml /tmp/top-cpu-logs.txt
```
