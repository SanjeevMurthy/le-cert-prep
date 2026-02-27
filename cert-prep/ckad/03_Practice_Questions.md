# CKAD Practice Questions

50 scenario-based practice tasks organized by domain. Distribution mirrors exam weights:
- Domain 1 (Config & Security): 13 questions (25%)
- Domain 2 (Design & Build): 10 questions (20%)
- Domain 3 (Deployment): 10 questions (20%)
- Domain 4 (Networking): 10 questions (20%)
- Domain 5 (Observability): 7 questions (15%)

All tasks are CLI-based — exactly like the real exam. Each includes a complete solution with `kubectl` commands and YAML where needed.

---

## Domain 1: Application Environment, Configuration and Security (25%)

### Q1. ConfigMap from Literals

**Task:** Create a ConfigMap named `app-settings` in namespace `config-ns` with the following data:
- `APP_ENV=production`
- `MAX_RETRIES=5`
- `LOG_FORMAT=json`

Create a Pod named `config-pod` using the `busybox:1.36` image that loads ALL keys from the ConfigMap as environment variables. The pod should run `env` and then sleep for 3600 seconds.

<details>
<summary><b>Solution</b></summary>

```bash
# Create namespace
kubectl create namespace config-ns

# Create ConfigMap
kubectl create configmap app-settings -n config-ns \
  --from-literal=APP_ENV=production \
  --from-literal=MAX_RETRIES=5 \
  --from-literal=LOG_FORMAT=json

# Create Pod
kubectl run config-pod -n config-ns --image=busybox:1.36 \
  --dry-run=client -o yaml -- sh -c "env && sleep 3600" > /tmp/config-pod.yaml
```

Edit `/tmp/config-pod.yaml` to add `envFrom`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-pod
  namespace: config-ns
spec:
  containers:
  - name: config-pod
    image: busybox:1.36
    command: ["sh", "-c", "env && sleep 3600"]
    envFrom:
    - configMapRef:
        name: app-settings
  restartPolicy: Never
```

```bash
kubectl apply -f /tmp/config-pod.yaml

# Verify
kubectl logs config-pod -n config-ns | grep -E "APP_ENV|MAX_RETRIES|LOG_FORMAT"
```
</details>

---

### Q2. ConfigMap as Volume Mount

**Task:** Create a ConfigMap named `nginx-config` in namespace `web` from the following content (create a file first):

```
server {
    listen 80;
    server_name localhost;
    location / {
        return 200 "Hello from CKAD\n";
    }
}
```

Create a Pod named `custom-nginx` running `nginx:1.25` that mounts this ConfigMap at `/etc/nginx/conf.d/`.

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace web

# Create config file
cat <<'EOF' > /tmp/default.conf
server {
    listen 80;
    server_name localhost;
    location / {
        return 200 "Hello from CKAD\n";
    }
}
EOF

# Create ConfigMap from file
kubectl create configmap nginx-config -n web --from-file=/tmp/default.conf

# Generate Pod YAML
kubectl run custom-nginx -n web --image=nginx:1.25 \
  --dry-run=client -o yaml > /tmp/custom-nginx.yaml
```

Edit to add volume and volumeMount:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: custom-nginx
  namespace: web
spec:
  containers:
  - name: custom-nginx
    image: nginx:1.25
    volumeMounts:
    - name: config-vol
      mountPath: /etc/nginx/conf.d/
  volumes:
  - name: config-vol
    configMap:
      name: nginx-config
```

```bash
kubectl apply -f /tmp/custom-nginx.yaml

# Verify
kubectl exec custom-nginx -n web -- curl -s localhost
# Should output: Hello from CKAD
```
</details>

---

### Q3. Secrets

**Task:** Create a Secret named `db-credentials` in namespace `app` of type `Opaque` with:
- `username=admin`
- `password=S3cur3P@ss!`

Create a Pod named `db-client` using `mysql:8.0` that uses the Secret values as environment variables `MYSQL_USER` and `MYSQL_PASSWORD`.

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace app

# Create Secret
kubectl create secret generic db-credentials -n app \
  --from-literal=username=admin \
  --from-literal='password=S3cur3P@ss!'

# Generate Pod YAML
kubectl run db-client -n app --image=mysql:8.0 \
  --dry-run=client -o yaml > /tmp/db-client.yaml
```

Edit the YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: db-client
  namespace: app
spec:
  containers:
  - name: db-client
    image: mysql:8.0
    env:
    - name: MYSQL_USER
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: username
    - name: MYSQL_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
    - name: MYSQL_ROOT_PASSWORD
      value: rootpass
```

```bash
kubectl apply -f /tmp/db-client.yaml

# Verify
kubectl exec db-client -n app -- env | grep MYSQL
```
</details>

---

### Q4. ServiceAccount Assignment

**Task:** In namespace `backend`:
1. Create a ServiceAccount named `api-sa`
2. Create a Pod named `api-pod` running `nginx:1.25` that uses the `api-sa` ServiceAccount
3. Ensure the ServiceAccount token is NOT automatically mounted

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace backend

# Create ServiceAccount
kubectl create serviceaccount api-sa -n backend

# Generate Pod YAML
kubectl run api-pod -n backend --image=nginx:1.25 \
  --dry-run=client -o yaml > /tmp/api-pod.yaml
```

Edit the YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api-pod
  namespace: backend
spec:
  serviceAccountName: api-sa
  automountServiceAccountToken: false
  containers:
  - name: api-pod
    image: nginx:1.25
```

```bash
kubectl apply -f /tmp/api-pod.yaml

# Verify ServiceAccount
kubectl get pod api-pod -n backend -o jsonpath='{.spec.serviceAccountName}'
# Should output: api-sa

# Verify no token mounted
kubectl exec api-pod -n backend -- ls /var/run/secrets/kubernetes.io/serviceaccount/ 2>&1
# Should fail / directory should not exist
```
</details>

---

### Q5. SecurityContext — Pod Level

**Task:** Create a Pod named `secure-pod` in namespace `security` using image `busybox:1.36`. The pod should:
- Run as user ID 1000
- Run as group ID 3000
- Have `fsGroup` set to 2000
- Run the command `sh -c "id && sleep 3600"`

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace security
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
  namespace: security
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  containers:
  - name: secure-pod
    image: busybox:1.36
    command: ["sh", "-c", "id && sleep 3600"]
```

```bash
kubectl apply -f /tmp/secure-pod.yaml

# Verify
kubectl logs secure-pod -n security
# Should show: uid=1000 gid=3000 groups=2000
```
</details>

---

### Q6. SecurityContext — Container Level with Capabilities

**Task:** Create a Pod named `cap-pod` in namespace `security` with a container running `nginx:1.25`. The container should:
- Drop ALL capabilities
- Add only `NET_BIND_SERVICE`
- Disallow privilege escalation
- Use a read-only root filesystem
- Mount a writable `emptyDir` at `/var/cache/nginx` and `/var/run`

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cap-pod
  namespace: security
spec:
  containers:
  - name: cap-pod
    image: nginx:1.25
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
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
kubectl apply -f /tmp/cap-pod.yaml

# Verify pod is running
kubectl get pod cap-pod -n security
```
</details>

---

### Q7. Resource Requests and Limits

**Task:** Create a Pod named `resource-pod` in namespace `resources` using `nginx:1.25` with:
- CPU request: 100m
- CPU limit: 500m
- Memory request: 64Mi
- Memory limit: 256Mi

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace resources

kubectl run resource-pod -n resources --image=nginx:1.25 \
  --dry-run=client -o yaml > /tmp/resource-pod.yaml
```

Edit to add resources:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-pod
  namespace: resources
spec:
  containers:
  - name: resource-pod
    image: nginx:1.25
    resources:
      requests:
        cpu: "100m"
        memory: "64Mi"
      limits:
        cpu: "500m"
        memory: "256Mi"
```

```bash
kubectl apply -f /tmp/resource-pod.yaml

# Verify
kubectl describe pod resource-pod -n resources | grep -A 4 "Limits\|Requests"
```
</details>

---

### Q8. RBAC — Role and RoleBinding

**Task:** In namespace `dev`:
1. Create a Role named `deployment-manager` that allows `get`, `list`, `create`, `update`, and `delete` on `deployments` in the `apps` API group
2. Create a RoleBinding named `deploy-binding` that binds this Role to a ServiceAccount named `dev-deployer`
3. Create the ServiceAccount `dev-deployer`

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace dev

# Create ServiceAccount
kubectl create serviceaccount dev-deployer -n dev

# Create Role
kubectl create role deployment-manager -n dev \
  --verb=get,list,create,update,delete \
  --resource=deployments.apps

# Create RoleBinding
kubectl create rolebinding deploy-binding -n dev \
  --role=deployment-manager \
  --serviceaccount=dev:dev-deployer

# Verify permissions
kubectl auth can-i list deployments -n dev --as=system:serviceaccount:dev:dev-deployer
# Should output: yes

kubectl auth can-i delete pods -n dev --as=system:serviceaccount:dev:dev-deployer
# Should output: no
```
</details>

---

### Q9. RBAC — ClusterRole

**Task:** Create a ClusterRole named `node-viewer` that allows `get`, `list`, and `watch` on `nodes`. Bind it to a user named `jane` using a ClusterRoleBinding named `jane-node-viewer`.

<details>
<summary><b>Solution</b></summary>

```bash
# Create ClusterRole
kubectl create clusterrole node-viewer \
  --verb=get,list,watch \
  --resource=nodes

# Create ClusterRoleBinding
kubectl create clusterrolebinding jane-node-viewer \
  --clusterrole=node-viewer \
  --user=jane

# Verify
kubectl auth can-i list nodes --as=jane
# Should output: yes

kubectl auth can-i delete nodes --as=jane
# Should output: no
```
</details>

---

### Q10. ResourceQuota

**Task:** In namespace `limited`:
1. Create a ResourceQuota named `compute-quota` that limits:
   - Maximum 10 pods
   - Total CPU requests: 4
   - Total memory requests: 8Gi
   - Total CPU limits: 8
   - Total memory limits: 16Gi

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace limited

kubectl create quota compute-quota -n limited \
  --hard=pods=10,requests.cpu=4,requests.memory=8Gi,limits.cpu=8,limits.memory=16Gi

# Verify
kubectl describe quota compute-quota -n limited
```
</details>

---

### Q11. Secret as Volume

**Task:** Create a Secret named `tls-secret` in namespace `web` with:
- `tls.crt=LS0tLS1CRUdJ...` (any base64 value)
- `tls.key=LS0tLS1CRUdJ...` (any base64 value)

Mount the Secret as a volume in a Pod named `tls-pod` running `nginx:1.25` at path `/etc/nginx/ssl/` with file permissions `0400`.

<details>
<summary><b>Solution</b></summary>

```bash
# Create Secret
kubectl create secret generic tls-secret -n web \
  --from-literal=tls.crt=LS0tLS1CRUdJ \
  --from-literal=tls.key=LS0tLS1CRUdJ
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: tls-pod
  namespace: web
spec:
  containers:
  - name: tls-pod
    image: nginx:1.25
    volumeMounts:
    - name: tls-vol
      mountPath: /etc/nginx/ssl/
      readOnly: true
  volumes:
  - name: tls-vol
    secret:
      secretName: tls-secret
      defaultMode: 0400
```

```bash
kubectl apply -f /tmp/tls-pod.yaml

# Verify
kubectl exec tls-pod -n web -- ls -la /etc/nginx/ssl/
```
</details>

---

### Q12. LimitRange

**Task:** In namespace `dev`, create a LimitRange named `default-limits` that sets:
- Default CPU limit: 500m
- Default CPU request: 200m
- Default memory limit: 256Mi
- Default memory request: 128Mi

Then create a Pod named `no-resources` with image `nginx:1.25` in the same namespace (without specifying any resources) and verify defaults are applied.

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: dev
spec:
  limits:
  - default:
      cpu: "500m"
      memory: "256Mi"
    defaultRequest:
      cpu: "200m"
      memory: "128Mi"
    type: Container
```

```bash
kubectl apply -f /tmp/limitrange.yaml

# Create pod without resources
kubectl run no-resources -n dev --image=nginx:1.25

# Verify defaults were applied
kubectl describe pod no-resources -n dev | grep -A 4 "Limits\|Requests"
```
</details>

---

### Q13. Environment Variables from Multiple Sources

**Task:** Create a Pod named `multi-env-pod` in namespace `app` with the following environment variables:
- `DB_HOST` from ConfigMap `db-config`, key `host`
- `DB_PASSWORD` from Secret `db-secret`, key `password`
- `APP_VERSION` set directly to `2.1.0`

Create the ConfigMap and Secret first.

<details>
<summary><b>Solution</b></summary>

```bash
# Create ConfigMap
kubectl create configmap db-config -n app --from-literal=host=mysql.app.svc

# Create Secret
kubectl create secret generic db-secret -n app --from-literal=password=mysecretpass
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-env-pod
  namespace: app
spec:
  containers:
  - name: multi-env-pod
    image: busybox:1.36
    command: ["sh", "-c", "env && sleep 3600"]
    env:
    - name: DB_HOST
      valueFrom:
        configMapKeyRef:
          name: db-config
          key: host
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
    - name: APP_VERSION
      value: "2.1.0"
```

```bash
kubectl apply -f /tmp/multi-env-pod.yaml

# Verify
kubectl exec multi-env-pod -n app -- env | grep -E "DB_HOST|DB_PASSWORD|APP_VERSION"
```
</details>

---

## Domain 2: Application Design and Build (20%)

### Q14. Multi-Container Pod — Sidecar Pattern

**Task:** Create a Pod named `sidecar-pod` in namespace `logging` with two containers:
1. **app**: runs `busybox:1.36`, writes the current date and a counter to `/var/log/app.log` every 5 seconds
2. **log-agent**: runs `busybox:1.36`, continuously tails `/var/log/app.log`

Both containers share an `emptyDir` volume mounted at `/var/log`.

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace logging
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-pod
  namespace: logging
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "i=0; while true; do echo \"$(date) - Log entry $i\" >> /var/log/app.log; i=$((i+1)); sleep 5; done"]
    volumeMounts:
    - name: log-vol
      mountPath: /var/log
  - name: log-agent
    image: busybox:1.36
    command: ["sh", "-c", "tail -f /var/log/app.log"]
    volumeMounts:
    - name: log-vol
      mountPath: /var/log
  volumes:
  - name: log-vol
    emptyDir: {}
```

```bash
kubectl apply -f /tmp/sidecar-pod.yaml

# Verify - check the log-agent container's output
kubectl logs sidecar-pod -n logging -c log-agent
```
</details>

---

### Q15. Init Container

**Task:** Create a Pod named `init-pod` in namespace `app` with:
1. An init container named `init-svc` using `busybox:1.36` that waits until a service named `mydb` resolves via DNS: `sh -c "until nslookup mydb.app.svc.cluster.local; do echo waiting; sleep 2; done"`
2. A main container named `app` running `nginx:1.25`

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-pod
  namespace: app
spec:
  initContainers:
  - name: init-svc
    image: busybox:1.36
    command: ["sh", "-c", "until nslookup mydb.app.svc.cluster.local; do echo waiting; sleep 2; done"]
  containers:
  - name: app
    image: nginx:1.25
```

```bash
kubectl apply -f /tmp/init-pod.yaml

# The pod will stay in Init:0/1 until the mydb service exists
kubectl get pod init-pod -n app
# STATUS: Init:0/1

# Create the service to unblock the init container
kubectl create service clusterip mydb -n app --tcp=3306:3306

# Now the pod should transition to Running
kubectl get pod init-pod -n app
```
</details>

---

### Q16. Job with Completions and Parallelism

**Task:** Create a Job named `batch-job` in namespace `batch` that:
- Uses image `busybox:1.36`
- Runs the command `echo "Processing batch item" && sleep 5`
- Requires 6 successful completions
- Runs up to 3 pods in parallel
- Has a backoff limit of 4
- Has an active deadline of 120 seconds

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace batch
```

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: batch-job
  namespace: batch
spec:
  completions: 6
  parallelism: 3
  backoffLimit: 4
  activeDeadlineSeconds: 120
  template:
    spec:
      containers:
      - name: batch
        image: busybox:1.36
        command: ["sh", "-c", "echo 'Processing batch item' && sleep 5"]
      restartPolicy: Never
```

```bash
kubectl apply -f /tmp/batch-job.yaml

# Watch progress
kubectl get jobs batch-job -n batch -w

# Verify completions
kubectl get job batch-job -n batch
# COMPLETIONS should show 6/6
```
</details>

---

### Q17. CronJob

**Task:** Create a CronJob named `log-cleaner` in namespace `maintenance` that:
- Runs every day at 2:30 AM
- Uses image `busybox:1.36`
- Executes `echo "Cleaning logs at $(date)"`
- Keeps 3 successful and 1 failed job history
- Uses `Forbid` concurrency policy

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace maintenance

kubectl create cronjob log-cleaner -n maintenance \
  --image=busybox:1.36 \
  --schedule="30 2 * * *" \
  --dry-run=client -o yaml -- sh -c 'echo "Cleaning logs at $(date)"' > /tmp/cronjob.yaml
```

Edit to add concurrency policy and history limits:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: log-cleaner
  namespace: maintenance
spec:
  schedule: "30 2 * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: log-cleaner
            image: busybox:1.36
            command: ["sh", "-c", "echo \"Cleaning logs at $(date)\""]
          restartPolicy: OnFailure
```

```bash
kubectl apply -f /tmp/cronjob.yaml

# Verify
kubectl get cronjob log-cleaner -n maintenance

# Manually trigger a run to test
kubectl create job --from=cronjob/log-cleaner test-run -n maintenance
kubectl logs job/test-run -n maintenance
```
</details>

---

### Q18. PersistentVolumeClaim

**Task:** Create a PersistentVolumeClaim named `data-pvc` in namespace `storage` with:
- Storage class: `standard`
- Access mode: `ReadWriteOnce`
- Size: 1Gi

Create a Pod named `data-pod` that mounts this PVC at `/data` and runs `nginx:1.25`.

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace storage
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
  namespace: storage
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: standard
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: data-pod
  namespace: storage
spec:
  containers:
  - name: data-pod
    image: nginx:1.25
    volumeMounts:
    - name: data-vol
      mountPath: /data
  volumes:
  - name: data-vol
    persistentVolumeClaim:
      claimName: data-pvc
```

```bash
kubectl apply -f /tmp/data-pod.yaml

# Verify
kubectl get pvc data-pvc -n storage
kubectl exec data-pod -n storage -- df -h /data
```
</details>

---

### Q19. Multi-Container Pod — Adapter Pattern

**Task:** Create a Pod named `adapter-pod` in namespace `logging` with two containers:
1. **app**: `busybox:1.36` — writes unstructured logs to `/var/log/app.log` in format `<timestamp> <level> <message>`
2. **adapter**: `busybox:1.36` — reads `/var/log/app.log`, converts entries to JSON format, and writes to `/var/log/app-json.log`

Share `/var/log` between containers using an `emptyDir` volume.

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: adapter-pod
  namespace: logging
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "while true; do echo \"$(date '+%Y-%m-%d %H:%M:%S') INFO Application running\" >> /var/log/app.log; sleep 5; done"]
    volumeMounts:
    - name: log-vol
      mountPath: /var/log
  - name: adapter
    image: busybox:1.36
    command: ["sh", "-c", "tail -f /var/log/app.log | while read ts1 ts2 level msg; do echo \"{\\\"timestamp\\\":\\\"$ts1 $ts2\\\",\\\"level\\\":\\\"$level\\\",\\\"message\\\":\\\"$msg\\\"}\" >> /var/log/app-json.log; done"]
    volumeMounts:
    - name: log-vol
      mountPath: /var/log
  volumes:
  - name: log-vol
    emptyDir: {}
```

```bash
kubectl apply -f /tmp/adapter-pod.yaml

# Verify JSON output
kubectl exec adapter-pod -n logging -c adapter -- cat /var/log/app-json.log
```
</details>

---

### Q20. Docker/Container Image Concepts

**Task:** Create a Pod named `custom-cmd` in namespace `default` using image `nginx:1.25`. Override the default entrypoint to run a custom command:
- Set the container's command (entrypoint) to `["sh", "-c"]`
- Set the container's args to `["echo 'Custom startup' && nginx -g 'daemon off;'"]`

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: custom-cmd
spec:
  containers:
  - name: custom-cmd
    image: nginx:1.25
    command: ["sh", "-c"]
    args: ["echo 'Custom startup' && nginx -g 'daemon off;'"]
```

```bash
kubectl apply -f /tmp/custom-cmd.yaml

# Verify
kubectl logs custom-cmd
# Should show: Custom startup
kubectl get pod custom-cmd
# Should be Running
```
</details>

---

### Q21. Pod with Multiple Init Containers

**Task:** Create a Pod named `multi-init` in namespace `app` with:
1. Init container `init-download` (`busybox:1.36`): writes "downloaded" to `/work/status.txt`
2. Init container `init-setup` (`busybox:1.36`): appends "configured" to `/work/status.txt`
3. Main container `app` (`busybox:1.36`): reads and prints `/work/status.txt`, then sleeps

All share an `emptyDir` volume at `/work`.

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-init
  namespace: app
spec:
  initContainers:
  - name: init-download
    image: busybox:1.36
    command: ["sh", "-c", "echo downloaded > /work/status.txt"]
    volumeMounts:
    - name: workdir
      mountPath: /work
  - name: init-setup
    image: busybox:1.36
    command: ["sh", "-c", "echo configured >> /work/status.txt"]
    volumeMounts:
    - name: workdir
      mountPath: /work
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "cat /work/status.txt && sleep 3600"]
    volumeMounts:
    - name: workdir
      mountPath: /work
  volumes:
  - name: workdir
    emptyDir: {}
```

```bash
kubectl apply -f /tmp/multi-init.yaml

# Verify
kubectl logs multi-init -n app
# Should show:
# downloaded
# configured
```
</details>

---

### Q22. Labels and Selectors

**Task:**
1. Create three pods in namespace `labeling`:
   - `pod-a`: labels `app=web, tier=frontend`
   - `pod-b`: labels `app=web, tier=backend`
   - `pod-c`: labels `app=api, tier=backend`
2. List all pods with label `app=web`
3. List all pods with label `tier=backend`
4. Add label `version=v1` to all pods with `app=web`

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace labeling

# Create pods with labels
kubectl run pod-a -n labeling --image=nginx:1.25 -l app=web,tier=frontend
kubectl run pod-b -n labeling --image=nginx:1.25 -l app=web,tier=backend
kubectl run pod-c -n labeling --image=nginx:1.25 -l app=api,tier=backend

# List pods with app=web
kubectl get pods -n labeling -l app=web

# List pods with tier=backend
kubectl get pods -n labeling -l tier=backend

# Add label to all pods with app=web
kubectl label pods -n labeling -l app=web version=v1

# Verify
kubectl get pods -n labeling --show-labels
```
</details>

---

### Q23. Annotations

**Task:** Create a Deployment named `annotated-deploy` in namespace `default` with 2 replicas of `nginx:1.25`. Add the following annotations to the Deployment:
- `description: "Main web application"`
- `owner: "team-alpha"`
- `commit: "abc123def"`

<details>
<summary><b>Solution</b></summary>

```bash
# Create deployment
kubectl create deployment annotated-deploy --image=nginx:1.25 --replicas=2

# Add annotations
kubectl annotate deployment annotated-deploy \
  description="Main web application" \
  owner="team-alpha" \
  commit="abc123def"

# Verify
kubectl describe deployment annotated-deploy | grep -A 5 "Annotations"
```
</details>

---

## Domain 3: Application Deployment (20%)

### Q24. Create and Scale a Deployment

**Task:** In namespace `production`:
1. Create a Deployment named `web-frontend` with 3 replicas running `nginx:1.24`
2. Scale it to 5 replicas
3. Verify all 5 replicas are running

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace production

# Create deployment
kubectl create deployment web-frontend -n production --image=nginx:1.24 --replicas=3

# Scale to 5
kubectl scale deployment web-frontend -n production --replicas=5

# Verify
kubectl get deployment web-frontend -n production
# READY should show 5/5

kubectl get pods -n production -l app=web-frontend
# Should show 5 pods
```
</details>

---

### Q25. Rolling Update

**Task:** A Deployment named `api-v1` exists in namespace `production` running `httpd:2.4.57`. Update the image to `httpd:2.4.58` using a rolling update strategy. Verify the rollout completes successfully.

<details>
<summary><b>Solution</b></summary>

```bash
# Perform the rolling update
kubectl set image deployment/api-v1 httpd=httpd:2.4.58 -n production

# Monitor the rollout
kubectl rollout status deployment/api-v1 -n production

# Verify the new image
kubectl describe deployment api-v1 -n production | grep Image

# Check rollout history
kubectl rollout history deployment/api-v1 -n production
```
</details>

---

### Q26. Rollback a Deployment

**Task:** The Deployment `api-v1` in namespace `production` was updated to a broken image `httpd:broken`. Roll it back to the previous working version and verify.

<details>
<summary><b>Solution</b></summary>

```bash
# Check current status (pods will be failing)
kubectl get pods -n production -l app=api-v1

# Check rollout history
kubectl rollout history deployment/api-v1 -n production

# Rollback to previous version
kubectl rollout undo deployment/api-v1 -n production

# Verify rollback
kubectl rollout status deployment/api-v1 -n production
kubectl describe deployment api-v1 -n production | grep Image

# Or rollback to a specific revision
# kubectl rollout undo deployment/api-v1 -n production --to-revision=2
```
</details>

---

### Q27. Deployment Strategy — Recreate

**Task:** Create a Deployment named `batch-app` in namespace `staging` with 3 replicas running `redis:7.0`. Configure it to use the `Recreate` strategy (all old pods are terminated before new ones are created).

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace staging

kubectl create deployment batch-app -n staging --image=redis:7.0 --replicas=3 \
  --dry-run=client -o yaml > /tmp/batch-app.yaml
```

Edit to set strategy:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: batch-app
  namespace: staging
spec:
  replicas: 3
  selector:
    matchLabels:
      app: batch-app
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: batch-app
    spec:
      containers:
      - name: redis
        image: redis:7.0
```

```bash
kubectl apply -f /tmp/batch-app.yaml

# Verify strategy
kubectl describe deployment batch-app -n staging | grep -i strategy
# Should show: Recreate
```
</details>

---

### Q28. RollingUpdate with maxSurge and maxUnavailable

**Task:** Create a Deployment named `gradual-app` in namespace `staging` with 10 replicas running `nginx:1.24`. Configure the rolling update strategy with:
- `maxSurge: 2`
- `maxUnavailable: 1`

Then update the image to `nginx:1.25`.

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gradual-app
  namespace: staging
spec:
  replicas: 10
  selector:
    matchLabels:
      app: gradual-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2
      maxUnavailable: 1
  template:
    metadata:
      labels:
        app: gradual-app
    spec:
      containers:
      - name: nginx
        image: nginx:1.24
```

```bash
kubectl apply -f /tmp/gradual-app.yaml

# Wait for initial deployment
kubectl rollout status deployment/gradual-app -n staging

# Update image
kubectl set image deployment/gradual-app nginx=nginx:1.25 -n staging

# Watch the rolling update (see maxSurge and maxUnavailable in action)
kubectl rollout status deployment/gradual-app -n staging
```
</details>

---

### Q29. Horizontal Pod Autoscaler

**Task:** In namespace `production`, create an HPA for a Deployment named `web-frontend` that:
- Minimum replicas: 3
- Maximum replicas: 10
- Target CPU utilization: 70%

<details>
<summary><b>Solution</b></summary>

```bash
kubectl autoscale deployment web-frontend -n production \
  --min=3 --max=10 --cpu-percent=70

# Verify
kubectl get hpa -n production

# Detailed view
kubectl describe hpa web-frontend -n production
```
</details>

---

### Q30. Helm Install and Upgrade

**Task:**
1. Add the Bitnami Helm repository
2. Install the `bitnami/nginx` chart as release `my-nginx` in namespace `helm-demo` with `replicaCount=2`
3. Upgrade the release to set `replicaCount=4`
4. Check the release history

<details>
<summary><b>Solution</b></summary>

```bash
# Add repository
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Create namespace
kubectl create namespace helm-demo

# Install
helm install my-nginx bitnami/nginx -n helm-demo --set replicaCount=2

# Verify
helm list -n helm-demo
kubectl get pods -n helm-demo

# Upgrade
helm upgrade my-nginx bitnami/nginx -n helm-demo --set replicaCount=4

# Check history
helm history my-nginx -n helm-demo
```
</details>

---

### Q31. Helm Rollback

**Task:** The Helm release `my-nginx` in namespace `helm-demo` was upgraded with a bad configuration. Roll it back to revision 1.

<details>
<summary><b>Solution</b></summary>

```bash
# Check history
helm history my-nginx -n helm-demo

# Rollback to revision 1
helm rollback my-nginx 1 -n helm-demo

# Verify
helm list -n helm-demo
kubectl get pods -n helm-demo
```
</details>

---

### Q32. Blue-Green Deployment (Manual)

**Task:** Implement a blue-green deployment in namespace `bluegreen`:
1. Create Deployment `app-blue` with 3 replicas of `nginx:1.24`, labeled `version=blue`
2. Create a Service `app-svc` that points to `version=blue`
3. Create Deployment `app-green` with 3 replicas of `nginx:1.25`, labeled `version=green`
4. Switch the Service to point to `version=green`

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace bluegreen

# Create blue deployment
kubectl create deployment app-blue -n bluegreen --image=nginx:1.24 --replicas=3 \
  --dry-run=client -o yaml > /tmp/blue.yaml
```

Edit `/tmp/blue.yaml` to add `version: blue` to pod template labels:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-blue
  namespace: bluegreen
spec:
  replicas: 3
  selector:
    matchLabels:
      app: app-blue
      version: blue
  template:
    metadata:
      labels:
        app: app-blue
        version: blue
    spec:
      containers:
      - name: nginx
        image: nginx:1.24
```

```bash
kubectl apply -f /tmp/blue.yaml

# Create Service pointing to blue
kubectl expose deployment app-blue -n bluegreen --name=app-svc --port=80 --target-port=80

# Create green deployment (similar but version=green)
# Use similar YAML with version: green and nginx:1.25
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-green
  namespace: bluegreen
spec:
  replicas: 3
  selector:
    matchLabels:
      app: app-green
      version: green
  template:
    metadata:
      labels:
        app: app-green
        version: green
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
```

```bash
kubectl apply -f /tmp/green.yaml

# Switch service to green
kubectl patch svc app-svc -n bluegreen \
  -p '{"spec":{"selector":{"app":"app-green","version":"green"}}}'

# Verify
kubectl describe svc app-svc -n bluegreen | grep Selector
```
</details>

---

### Q33. Canary Deployment (Manual)

**Task:** In namespace `canary`:
1. Create Deployment `app-stable` with 4 replicas of `nginx:1.24`, labeled `app=myapp`
2. Create a Service `myapp-svc` selecting `app=myapp`
3. Create Deployment `app-canary` with 1 replica of `nginx:1.25`, also labeled `app=myapp`
4. The service now routes ~20% traffic to canary (1/5 pods)

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace canary

# Stable deployment
kubectl create deployment app-stable -n canary --image=nginx:1.24 --replicas=4

# Add common label to stable pods
kubectl patch deployment app-stable -n canary --type=json \
  -p='[{"op":"add","path":"/spec/template/metadata/labels/app","value":"myapp"}]'

# Create Service selecting app=myapp
kubectl create service clusterip myapp-svc -n canary --tcp=80:80 \
  --dry-run=client -o yaml > /tmp/canary-svc.yaml
```

Edit service selector:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-svc
  namespace: canary
spec:
  selector:
    app: myapp
  ports:
  - port: 80
    targetPort: 80
```

```bash
kubectl apply -f /tmp/canary-svc.yaml

# Canary deployment with same app label
kubectl create deployment app-canary -n canary --image=nginx:1.25 --replicas=1

# Add common label
kubectl patch deployment app-canary -n canary --type=json \
  -p='[{"op":"add","path":"/spec/template/metadata/labels/app","value":"myapp"}]'

# Verify: Service endpoints should include all 5 pods
kubectl get endpoints myapp-svc -n canary
```
</details>

---

## Domain 4: Services and Networking (20%)

### Q34. ClusterIP Service

**Task:** In namespace `networking`:
1. Create a Deployment named `backend` with 3 replicas of `nginx:1.25`
2. Expose it as a ClusterIP Service named `backend-svc` on port 80

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace networking

# Create deployment
kubectl create deployment backend -n networking --image=nginx:1.25 --replicas=3

# Expose as ClusterIP
kubectl expose deployment backend -n networking --name=backend-svc --port=80 --target-port=80

# Verify
kubectl get svc backend-svc -n networking
kubectl get endpoints backend-svc -n networking
# Should show 3 endpoint IPs
```
</details>

---

### Q35. NodePort Service

**Task:** Create a Deployment named `web` with 2 replicas of `nginx:1.25` in namespace `networking`. Expose it as a NodePort Service named `web-nodeport` on port 80, with nodePort 30080.

<details>
<summary><b>Solution</b></summary>

```bash
# Create deployment
kubectl create deployment web -n networking --image=nginx:1.25 --replicas=2

# Expose as NodePort
kubectl expose deployment web -n networking --name=web-nodeport \
  --port=80 --target-port=80 --type=NodePort \
  --dry-run=client -o yaml > /tmp/nodeport.yaml
```

Edit to specify nodePort:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
  namespace: networking
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

```bash
kubectl apply -f /tmp/nodeport.yaml

# Verify
kubectl get svc web-nodeport -n networking
# PORT(S) should show 80:30080/TCP
```
</details>

---

### Q36. Ingress — Path-Based Routing

**Task:** In namespace `ingress-demo`, create an Ingress named `app-ingress` that routes:
- `/api` (Prefix) → Service `api-svc` on port 8080
- `/web` (Prefix) → Service `web-svc` on port 80

Use the `nginx` IngressClass.

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: ingress-demo
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-svc
            port:
              number: 8080
      - path: /web
        pathType: Prefix
        backend:
          service:
            name: web-svc
            port:
              number: 80
```

```bash
kubectl apply -f /tmp/ingress.yaml

# Verify
kubectl get ingress app-ingress -n ingress-demo
kubectl describe ingress app-ingress -n ingress-demo
```
</details>

---

### Q37. Ingress — Host-Based Routing

**Task:** Create an Ingress named `multi-host` in namespace `ingress-demo` that routes:
- `api.example.com` → Service `api-svc` on port 8080
- `web.example.com` → Service `web-svc` on port 80

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: multi-host
  namespace: ingress-demo
spec:
  ingressClassName: nginx
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-svc
            port:
              number: 8080
  - host: web.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-svc
            port:
              number: 80
```

```bash
kubectl apply -f /tmp/multi-host.yaml

# Verify
kubectl describe ingress multi-host -n ingress-demo
```
</details>

---

### Q38. NetworkPolicy — Ingress Only

**Task:** In namespace `secure`:
1. Create a NetworkPolicy named `web-policy` that applies to pods labeled `role=web`
2. Allow ingress from any pod in the same namespace on port 80
3. Deny all other ingress traffic

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-policy
  namespace: secure
spec:
  podSelector:
    matchLabels:
      role: web
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector: {}
    ports:
    - port: 80
      protocol: TCP
```

```bash
kubectl apply -f /tmp/web-policy.yaml

# Verify
kubectl describe networkpolicy web-policy -n secure
```
</details>

---

### Q39. NetworkPolicy — Cross-Namespace

**Task:** Create a NetworkPolicy named `allow-frontend` in namespace `backend` that:
- Applies to pods labeled `app=api`
- Allows ingress only from pods in the namespace labeled `purpose=frontend`
- Allows ingress only on port 8080
- Denies all other ingress

<details>
<summary><b>Solution</b></summary>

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
          purpose: frontend
    ports:
    - port: 8080
      protocol: TCP
```

```bash
kubectl apply -f /tmp/allow-frontend.yaml

# Remember to label the frontend namespace
kubectl label namespace frontend purpose=frontend

# Verify
kubectl describe networkpolicy allow-frontend -n backend
```
</details>

---

### Q40. NetworkPolicy — Default Deny All

**Task:** Create a NetworkPolicy in namespace `isolated` that denies ALL ingress and ALL egress traffic to every pod in the namespace.

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
  namespace: isolated
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

```bash
kubectl apply -f /tmp/deny-all.yaml

# Verify
kubectl describe networkpolicy deny-all -n isolated
```

Note: `podSelector: {}` with no `ingress` or `egress` rules means: select all pods, allow nothing.
</details>

---

### Q41. DNS Resolution

**Task:** In namespace `dns-test`:
1. Create a Service named `my-service` (ClusterIP) pointing to any deployment
2. Create a Pod named `dns-tester` using `busybox:1.36`
3. From the pod, resolve the service using its short name, full FQDN, and verify the IP matches

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace dns-test

# Create a deployment and service
kubectl create deployment web -n dns-test --image=nginx:1.25
kubectl expose deployment web -n dns-test --name=my-service --port=80

# Create test pod
kubectl run dns-tester -n dns-test --image=busybox:1.36 -- sleep 3600

# Wait for pod to be ready
kubectl wait --for=condition=Ready pod/dns-tester -n dns-test --timeout=30s

# Test DNS resolution - short name
kubectl exec dns-tester -n dns-test -- nslookup my-service

# Test DNS resolution - FQDN
kubectl exec dns-tester -n dns-test -- nslookup my-service.dns-test.svc.cluster.local

# Get service ClusterIP for comparison
kubectl get svc my-service -n dns-test -o jsonpath='{.spec.clusterIP}'
```
</details>

---

### Q42. Service with Named Ports

**Task:** Create a Deployment named `multi-port` in namespace `networking` running `nginx:1.25`. Create a Service named `multi-port-svc` that exposes:
- Port 80 (named `http`) → container port 80
- Port 443 (named `https`) → container port 443

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: v1
kind: Service
metadata:
  name: multi-port-svc
  namespace: networking
spec:
  selector:
    app: multi-port
  ports:
  - name: http
    port: 80
    targetPort: 80
  - name: https
    port: 443
    targetPort: 443
```

```bash
kubectl create deployment multi-port -n networking --image=nginx:1.25
kubectl apply -f /tmp/multi-port-svc.yaml

# Verify
kubectl describe svc multi-port-svc -n networking
```
</details>

---

### Q43. Headless Service

**Task:** Create a headless Service named `db-headless` in namespace `database` that selects pods with label `app=postgres`. The service should NOT have a ClusterIP (set to `None`).

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db-headless
  namespace: database
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
  - port: 5432
    targetPort: 5432
```

```bash
kubectl create namespace database
kubectl apply -f /tmp/headless.yaml

# Verify
kubectl get svc db-headless -n database
# CLUSTER-IP should show "None"
```
</details>

---

## Domain 5: Application Observability and Maintenance (15%)

### Q44. Liveness Probe — HTTP

**Task:** Create a Deployment named `health-app` in namespace `monitoring` with 2 replicas of `nginx:1.25`. Add a liveness probe that:
- Makes an HTTP GET request to `/` on port 80
- Starts after 10 seconds
- Checks every 5 seconds
- Fails after 3 consecutive failures

<details>
<summary><b>Solution</b></summary>

```bash
kubectl create namespace monitoring

kubectl create deployment health-app -n monitoring --image=nginx:1.25 --replicas=2 \
  --dry-run=client -o yaml > /tmp/health-app.yaml
```

Edit to add liveness probe:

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
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 5
          failureThreshold: 3
```

```bash
kubectl apply -f /tmp/health-app.yaml

# Verify probes
kubectl describe deployment health-app -n monitoring | grep -A 5 "Liveness"
```
</details>

---

### Q45. Readiness Probe — TCP

**Task:** Create a Pod named `tcp-ready` in namespace `monitoring` running `redis:7.0`. Add a readiness probe that:
- Checks TCP connectivity on port 6379
- Starts after 5 seconds
- Checks every 10 seconds

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: tcp-ready
  namespace: monitoring
spec:
  containers:
  - name: redis
    image: redis:7.0
    readinessProbe:
      tcpSocket:
        port: 6379
      initialDelaySeconds: 5
      periodSeconds: 10
```

```bash
kubectl apply -f /tmp/tcp-ready.yaml

# Verify
kubectl describe pod tcp-ready -n monitoring | grep -A 5 "Readiness"
kubectl get pod tcp-ready -n monitoring
# READY should show 1/1 once probe passes
```
</details>

---

### Q46. Startup Probe

**Task:** Create a Pod named `slow-start` in namespace `monitoring` with an application that takes up to 120 seconds to start. Use image `nginx:1.25` and configure:
- A startup probe (HTTP GET `/` on port 80) with `failureThreshold=30` and `periodSeconds=5` (allows up to 150 seconds to start)
- A liveness probe (HTTP GET `/` on port 80) every 10 seconds

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: slow-start
  namespace: monitoring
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
        path: /
        port: 80
      periodSeconds: 10
```

```bash
kubectl apply -f /tmp/slow-start.yaml

# Verify both probes
kubectl describe pod slow-start -n monitoring | grep -A 5 "Startup\|Liveness"
```

Note: The liveness probe is disabled until the startup probe succeeds, preventing premature restarts during slow startup.
</details>

---

### Q47. Debug a CrashLoopBackOff Pod

**Task:** A Pod named `failing-app` in namespace `debug` is in `CrashLoopBackOff`. Investigate and identify the root cause using kubectl commands.

<details>
<summary><b>Solution</b></summary>

```bash
# Step 1: Check pod status and events
kubectl describe pod failing-app -n debug

# Step 2: Check current logs
kubectl logs failing-app -n debug

# Step 3: Check previous container's logs (if it crashed)
kubectl logs failing-app -n debug --previous

# Step 4: Check events in the namespace
kubectl get events -n debug --sort-by=.metadata.creationTimestamp

# Step 5: Check the pod spec for issues
kubectl get pod failing-app -n debug -o yaml

# Common causes:
# - Wrong command/args (container exits immediately)
# - Wrong image or tag
# - Missing ConfigMap/Secret references
# - Permission issues (wrong user/security context)
# - Application error (check logs)
# - OOMKilled (check resource limits)
# - Missing dependencies (check init containers)
```
</details>

---

### Q48. Container Logging — Multi-Container

**Task:** A Pod named `multi-log` in namespace `logging` has two containers: `app` and `sidecar`. Get the logs from:
1. The `app` container
2. The `sidecar` container
3. The previous instance of the `app` container
4. The last 50 lines from the `app` container

<details>
<summary><b>Solution</b></summary>

```bash
# Logs from app container
kubectl logs multi-log -n logging -c app

# Logs from sidecar container
kubectl logs multi-log -n logging -c sidecar

# Previous instance of app container
kubectl logs multi-log -n logging -c app --previous

# Last 50 lines from app
kubectl logs multi-log -n logging -c app --tail=50
```
</details>

---

### Q49. Resource Monitoring with kubectl top

**Task:** In namespace `monitoring`:
1. Find the pod consuming the most CPU
2. Find the pod consuming the most memory
3. Check the node resource usage
4. Save the name of the pod using the most CPU to `/tmp/top-cpu-pod.txt`

<details>
<summary><b>Solution</b></summary>

```bash
# Pod with most CPU
kubectl top pods -n monitoring --sort-by=cpu

# Pod with most memory
kubectl top pods -n monitoring --sort-by=memory

# Node resource usage
kubectl top nodes

# Save top CPU pod name
kubectl top pods -n monitoring --sort-by=cpu --no-headers | head -1 | awk '{print $1}' > /tmp/top-cpu-pod.txt

# Verify
cat /tmp/top-cpu-pod.txt
```
</details>

---

### Q50. Exec Probe and Debugging

**Task:** Create a Pod named `exec-probe` in namespace `monitoring` running `busybox:1.36` with command `sh -c "touch /tmp/healthy && sleep 3600"`. Add a liveness probe that:
- Executes the command `cat /tmp/healthy`
- Starts after 5 seconds
- Checks every 5 seconds
- Fails after 3 consecutive failures

Then simulate a failure by deleting `/tmp/healthy` inside the container and observe the pod getting restarted.

<details>
<summary><b>Solution</b></summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: exec-probe
  namespace: monitoring
spec:
  containers:
  - name: exec-probe
    image: busybox:1.36
    command: ["sh", "-c", "touch /tmp/healthy && sleep 3600"]
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 5
      periodSeconds: 5
      failureThreshold: 3
```

```bash
kubectl apply -f /tmp/exec-probe.yaml

# Wait for pod to be running
kubectl get pod exec-probe -n monitoring

# Simulate failure
kubectl exec exec-probe -n monitoring -- rm /tmp/healthy

# Watch the pod (it should restart after ~15 seconds)
kubectl get pod exec-probe -n monitoring -w
# RESTARTS count should increase

# Check events
kubectl describe pod exec-probe -n monitoring | grep -A 5 "Events"
```
</details>
