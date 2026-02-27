# CKAD Exam Topics — Deep Dive

A thorough breakdown of every domain, including concepts you must know, hands-on skills tested, tricky areas, and sample scenarios.

---

## Domain 1: Application Environment, Configuration and Security (25%)

This is the **heaviest domain** — one quarter of the exam. Expect 4-5 tasks covering configuration and security primitives.

### Core Concepts

#### ConfigMaps
- Create from literals, files, and directories
- Mount as environment variables (single key or `envFrom`) and as volumes
- Understand that ConfigMap updates propagate to volume mounts (eventually) but NOT to env vars (requires pod restart)

#### Secrets
- Types: `Opaque`, `kubernetes.io/dockerconfigjson`, `kubernetes.io/tls`
- Create from literals and files (`kubectl create secret generic`)
- Mount as env vars or volume files
- Values are base64-encoded, **not encrypted** at rest by default
- Know how to decode: `echo <value> | base64 -d`

#### ServiceAccounts
- Every pod runs with a ServiceAccount (default: `default`)
- Create and assign ServiceAccounts to pods via `spec.serviceAccountName`
- Token automounting: `automountServiceAccountToken: false`
- Understand the relationship between ServiceAccounts, Roles, and RoleBindings

#### SecurityContexts
- Pod-level vs container-level security contexts
- `runAsUser`, `runAsGroup`, `fsGroup`
- `runAsNonRoot: true`
- `readOnlyRootFilesystem: true`
- Capabilities: `add` and `drop` (e.g., `NET_ADMIN`, `SYS_TIME`)
- `allowPrivilegeEscalation: false`

#### Resource Requirements
- `requests` vs `limits` — know the difference
- CPU units: `1` = 1 vCPU, `100m` = 0.1 vCPU
- Memory units: `Mi`, `Gi` (binary) vs `M`, `G` (decimal)
- What happens when limits are exceeded (CPU: throttled, Memory: OOMKilled)
- LimitRanges and ResourceQuotas at namespace level

#### RBAC (Role-Based Access Control)
- `Role` vs `ClusterRole`
- `RoleBinding` vs `ClusterRoleBinding`
- Verbs: `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`
- API groups: core (`""`), `apps`, `batch`, `networking.k8s.io`
- `kubectl auth can-i` to test permissions

### Tricky Areas
- **ConfigMap vs Secret choice**: Know when each is appropriate (sensitive data = Secret)
- **SecurityContext inheritance**: Container-level overrides pod-level settings
- **Resource units**: `1Gi` ≠ `1G` (1 GiB = 1073741824 bytes vs 1 GB = 1000000000 bytes)
- **RBAC API groups**: Forgetting the API group in a Role spec is a common error

### Sample Scenarios

**Scenario 1.1:** Create a ConfigMap named `app-config` in namespace `prod` with keys `DB_HOST=mysql-svc` and `LOG_LEVEL=info`. Create a Pod named `app-pod` that uses this ConfigMap to set environment variables.

**Scenario 1.2:** A Pod named `secure-pod` is running in namespace `secure-ns`. Modify it to run as user ID 1000, group ID 3000, with a read-only root filesystem. The container should drop all capabilities and only add `NET_BIND_SERVICE`.

**Scenario 1.3:** Create a Role named `pod-reader` in namespace `dev` that allows `get`, `list`, and `watch` on Pods. Bind it to a ServiceAccount named `dev-sa` using a RoleBinding named `pod-reader-binding`.

---

## Domain 2: Application Design and Build (20%)

### Core Concepts

#### Pod Design
- Labels and selectors — how they connect resources
- Annotations — metadata that doesn't affect selection
- Label selectors: equality-based (`=`, `!=`) and set-based (`in`, `notin`, `exists`)

#### Multi-Container Patterns

```mermaid
flowchart LR
    subgraph Pod
        direction TB
        subgraph init ["Init Phase (sequential)"]
            I1["Init Container 1"] --> I2["Init Container 2"]
        end
        subgraph run ["Run Phase (parallel)"]
            Main["Main Container"]
            SC["Sidecar\n(log shipper, proxy)"]
            AD["Adapter\n(transforms output)"]
            AM["Ambassador\n(external proxy)"]
        end
        init --> run
    end

    style init fill:#fff3cd,stroke:#ffc107
    style run fill:#d4edda,stroke:#28a745
    style Main fill:#007bff,color:#fff
```

- **Sidecar**: Extends/enhances the main container (e.g., log shipper, proxy)
- **Init containers**: Run before app containers, must complete successfully
  - Use cases: wait for a service, populate shared volume, run migrations
  - `spec.initContainers[]` — separate from `spec.containers[]`
- **Ambassador**: Proxy for external communication
- **Adapter**: Transforms output for consumption

#### Jobs and CronJobs
- **Job**: `spec.completions`, `spec.parallelism`, `spec.backoffLimit`, `spec.activeDeadlineSeconds`
- **CronJob**: `spec.schedule` (cron format), `spec.concurrencyPolicy` (`Allow`, `Forbid`, `Replace`)
- `spec.successfulJobsHistoryLimit`, `spec.failedJobsHistoryLimit`
- `restartPolicy` must be `Never` or `OnFailure` for Jobs (not `Always`)

#### Volumes
- `emptyDir` — ephemeral, shared between containers in a pod
- `hostPath` — mounts a file/directory from the host node
- `persistentVolumeClaim` — claims storage from a PV
- Access modes: `ReadWriteOnce`, `ReadOnlyMany`, `ReadWriteMany`
- Storage classes and dynamic provisioning

**PV/PVC Lifecycle:**

```mermaid
flowchart LR
    A["Provisioning"] --> B["Binding"]
    B --> C["Using"]
    C --> D["Reclaiming"]
    D -->|Retain| E["Released"]
    D -->|Delete| F["Deleted"]
    D -->|Recycle| G["Available"]

    style A fill:#3498db,color:#fff
    style B fill:#2ecc71,color:#fff
    style C fill:#f39c12,color:#fff
    style D fill:#e74c3c,color:#fff
```

#### Building Container Images
- Dockerfile instructions: `FROM`, `COPY`, `RUN`, `CMD`, `ENTRYPOINT`, `EXPOSE`, `ENV`, `WORKDIR`
- `CMD` vs `ENTRYPOINT` — know the difference and how they interact
- Multi-stage builds for smaller images
- In K8s: `command` overrides `ENTRYPOINT`, `args` overrides `CMD`

### Tricky Areas
- **Init containers block**: All init containers must complete before app containers start
- **Job restartPolicy**: Cannot use `Always` — only `Never` or `OnFailure`
- **CronJob schedule timezone**: UTC by default
- **command/args vs ENTRYPOINT/CMD**: Many candidates confuse these mappings
- **emptyDir lifetime**: Lives and dies with the Pod, NOT the container

### Sample Scenarios

**Scenario 2.1:** Create a Pod named `multi-pod` with two containers. The main container (`app`) runs `nginx:1.25` and serves files from `/usr/share/nginx/html`. A sidecar container (`content`) runs `busybox` and writes the current date to `/output/index.html` every 10 seconds. Both containers share an `emptyDir` volume.

**Scenario 2.2:** Create a CronJob named `cleanup-job` in namespace `maintenance` that runs every 15 minutes. It should execute `find /tmp -mtime +7 -delete` using the `busybox` image. Limit to 3 successful job history and 1 failed job history. Set a backoff limit of 2.

**Scenario 2.3:** Create a Pod with an init container that waits for a Service named `db-service` to be available (using `nslookup db-service`). Once the init container succeeds, the main container should start running `nginx`.

---

## Domain 3: Application Deployment (20%)

### Core Concepts

#### Deployments
- Create imperatively: `kubectl create deployment`
- Replicas: `spec.replicas`
- Strategy types: `RollingUpdate` (default) and `Recreate`
- RollingUpdate params: `maxSurge`, `maxUnavailable`
- Pod template: `spec.template` (contains pod spec)
- Selector: `spec.selector.matchLabels` must match `spec.template.metadata.labels`

#### Rolling Updates and Rollbacks
- `kubectl set image deployment/<name> <container>=<image>`
- `kubectl rollout status deployment/<name>`
- `kubectl rollout history deployment/<name>`
- `kubectl rollout undo deployment/<name>` (rollback to previous)
- `kubectl rollout undo deployment/<name> --to-revision=<N>`
- `kubectl rollout pause/resume deployment/<name>`
- Revision history: controlled by `spec.revisionHistoryLimit`

#### Scaling
- `kubectl scale deployment/<name> --replicas=<N>`
- Horizontal Pod Autoscaler (HPA): `kubectl autoscale deployment/<name> --min=<N> --max=<N> --cpu-percent=<N>`
- HPA requires metrics-server to be running

#### Helm Basics
- Helm is the package manager for Kubernetes
- Key commands: `helm install`, `helm upgrade`, `helm rollback`, `helm uninstall`
- `helm list` — show installed releases
- `helm repo add`, `helm repo update`, `helm search repo`
- `helm show values <chart>` — view configurable values
- Override values: `--set key=value` or `-f values.yaml`
- Releases, charts, and repositories concepts

#### Deployment Strategies (Conceptual)

```mermaid
flowchart LR
    subgraph bluegreen ["Blue-Green"]
        direction TB
        SVC1["Service"] -->|"switch selector"| Blue["v1 (Blue)\n3 replicas"]
        SVC1 -.->|"cutover"| Green["v2 (Green)\n3 replicas"]
    end

    subgraph canary ["Canary"]
        direction TB
        SVC2["Service\napp=myapp"] --> Stable["v1 (Stable)\n4 replicas"]
        SVC2 --> Canary["v2 (Canary)\n1 replica"]
    end

    style Blue fill:#3498db,color:#fff
    style Green fill:#2ecc71,color:#fff
    style Stable fill:#3498db,color:#fff
    style Canary fill:#f39c12,color:#fff
```

- **Blue-Green**: Two environments, switch traffic via Service selector
- **Canary**: Route small percentage of traffic to new version
- Implemented manually via label selectors and multiple Deployments

### Tricky Areas
- **Recreate vs RollingUpdate**: Recreate has downtime; RollingUpdate doesn't
- **maxSurge + maxUnavailable**: Understanding how they control the update pace
- **Rollback doesn't change the image tag in spec**: It creates a new revision by restoring the old pod template
- **Helm release names**: Must be unique within a namespace
- **Context switching**: Always verify you're in the right cluster/namespace before deploying

### Sample Scenarios

**Scenario 3.1:** Create a Deployment named `web-app` with 4 replicas running `nginx:1.24`. Update the image to `nginx:1.25` using a rolling update with `maxSurge=1` and `maxUnavailable=0`. Verify the rollout status. Then roll back to the previous version.

**Scenario 3.2:** A Deployment named `api-server` exists in namespace `production`. Scale it to 6 replicas. Then set up an HPA that maintains between 3 and 10 replicas, targeting 70% CPU utilization.

**Scenario 3.3:** Install a Helm chart named `bitnami/nginx` as release `my-web` in namespace `web`. Override the `replicaCount` to 3 and `service.type` to `NodePort`. Then upgrade the release to set `replicaCount` to 5.

---

## Domain 4: Services and Networking (20%)

### Core Concepts

#### Services
- **ClusterIP** (default): Internal-only access within the cluster
- **NodePort**: Exposes on each node's IP at a static port (30000-32767)
- **LoadBalancer**: Provisions external load balancer (cloud only)
- **ExternalName**: Maps to a DNS name (CNAME record)
- `kubectl expose` — fastest way to create a Service
- Selector-based: Service routes to Pods matching the label selector
- Headless services: `clusterIP: None` — returns Pod IPs directly

#### Ingress
- Layer 7 (HTTP/HTTPS) routing
- Requires an Ingress Controller (e.g., nginx-ingress)
- `pathType`: `Prefix`, `Exact`, `ImplementationSpecific`
- TLS termination via Secrets
- Default backend for unmatched routes
- **IngressClass**: Specifies which controller handles the Ingress

**Ingress Routing Patterns:**

```mermaid
flowchart LR
    Client(("Client")) --> Ingress["Ingress Controller"]

    subgraph path ["Path-Based Routing"]
        Ingress -->|"/app1"| SvcA["Service A"]
        Ingress -->|"/app2"| SvcB["Service B"]
    end

    subgraph host ["Host-Based Routing"]
        Ingress -->|"app1.example.com"| SvcC["Service A"]
        Ingress -->|"app2.example.com"| SvcD["Service B"]
    end

    SvcA --> PodA1["Pod"] & PodA2["Pod"]
    SvcB --> PodB1["Pod"] & PodB2["Pod"]

    style Client fill:#e74c3c,color:#fff
    style Ingress fill:#3498db,color:#fff
```

#### NetworkPolicies

```mermaid
flowchart TD
    subgraph before ["Default: No NetworkPolicy"]
        A1["Pod A"] <-->|"all traffic\nallowed"| B1["Pod B"]
        A1 <--> C1["Pod C"]
        B1 <--> C1
    end

    subgraph after ["With NetworkPolicy on Pod B"]
        A2["Pod A\n(role=api)"] -->|"allowed\n(matches rule)"| B2["Pod B\n(role=db)"]
        C2["Pod C"] -.-x|"denied\n(no matching rule)"| B2
    end

    style B2 fill:#e74c3c,color:#fff
    style A2 fill:#2ecc71,color:#fff
    style C2 fill:#95a5a6,color:#fff
```

- By default, all pods can communicate with all other pods
- NetworkPolicies are **additive** — if any policy selects a pod, only traffic matching a rule is allowed
- `podSelector`: Which pods the policy applies to
- `ingress` rules: Incoming traffic (from)
- `egress` rules: Outgoing traffic (to)
- Selectors: `podSelector`, `namespaceSelector`, `ipBlock`
- Empty `podSelector: {}` = all pods in the namespace
- Requires a CNI that supports NetworkPolicies (Calico, Cilium, etc.)

#### DNS
- Service DNS: `<service-name>.<namespace>.svc.cluster.local`
- Pod DNS: `<pod-ip-dashed>.<namespace>.pod.cluster.local`
- Within same namespace: just use `<service-name>`
- Cross-namespace: use `<service-name>.<namespace>`

### Tricky Areas
- **NetworkPolicy default behavior**: No policies = all traffic allowed. Adding ANY policy that selects a pod = deny all except what's explicitly allowed
- **Ingress pathType**: `Prefix` matches `/foo` AND `/foobar`; `Exact` matches only `/foo`
- **Service ports**: `port` = service port, `targetPort` = container port — mixing these up is extremely common
- **NodePort range**: 30000-32767 only
- **Ingress without controller**: Creating an Ingress resource without a controller does nothing

### Sample Scenarios

**Scenario 4.1:** Create a Deployment named `backend` running `nginx` with 3 replicas in namespace `app`. Expose it as a ClusterIP Service named `backend-svc` on port 80. Then create an Ingress named `backend-ingress` that routes traffic from path `/api` (Prefix) to `backend-svc` on port 80.

**Scenario 4.2:** In namespace `secure`, create a NetworkPolicy named `db-policy` that applies to pods labeled `role=db`. Allow ingress only from pods labeled `role=api` in the same namespace on port 3306. Deny all other ingress traffic. Allow all egress traffic.

**Scenario 4.3:** There are two namespaces: `frontend` and `backend`. Create a NetworkPolicy in `backend` that allows ingress traffic to pods labeled `app=api` only from pods in the `frontend` namespace. Block all other ingress.

---

## Domain 5: Application Observability and Maintenance (15%)

This is the **lightest domain** by weight but tasks here are often straightforward — easy points if you know the commands.

### Core Concepts

#### Probes

```mermaid
flowchart TD
    Start["Container Starts"] --> SP{"Startup Probe\nconfigured?"}
    SP -->|No| LR["Liveness & Readiness\nProbes Active"]
    SP -->|Yes| SPCheck{"Startup\nProbe"}
    SPCheck -->|Success| LR
    SPCheck -->|Failure| Kill["Kill Container"]

    LR --> LP{"Liveness\nProbe"}
    LR --> RP{"Readiness\nProbe"}

    LP -->|Success| Healthy["Container Healthy"]
    LP -->|Failure| Restart["Restart Container"]

    RP -->|Success| Ready["Added to\nService Endpoints"]
    RP -->|Failure| NotReady["Removed from\nService Endpoints"]

    style Kill fill:#e74c3c,color:#fff
    style Restart fill:#e67e22,color:#fff
    style Healthy fill:#2ecc71,color:#fff
    style Ready fill:#2ecc71,color:#fff
    style NotReady fill:#f39c12,color:#fff
```

- **Liveness Probe**: Is the container alive? Failure → restart container
- **Readiness Probe**: Is the container ready to serve traffic? Failure → remove from Service endpoints
- **Startup Probe**: Has the container started? Failure → kill container. Disables liveness/readiness until it succeeds
- Probe types:
  - `httpGet`: HTTP request to a path/port
  - `tcpSocket`: TCP connection to a port
  - `exec`: Run a command inside the container
  - `grpc`: gRPC health check
- Key parameters: `initialDelaySeconds`, `periodSeconds`, `timeoutSeconds`, `failureThreshold`, `successThreshold`

#### Logging
- `kubectl logs <pod>` — view container logs
- `kubectl logs <pod> -c <container>` — specific container in multi-container pod
- `kubectl logs <pod> --previous` — logs from previous (crashed) container instance
- `kubectl logs <pod> -f` — follow/stream logs
- `kubectl logs <pod> --tail=<N>` — last N lines

#### Debugging
- `kubectl describe pod <pod>` — events, conditions, status
- `kubectl get events --sort-by=.metadata.creationTimestamp`
- `kubectl exec -it <pod> -- <command>` — run command in container
- `kubectl exec -it <pod> -c <container> -- /bin/sh` — shell into specific container
- Common issues: `ImagePullBackOff`, `CrashLoopBackOff`, `Pending`, `ErrImagePull`
- `kubectl get pod <pod> -o yaml` — full pod spec for debugging

#### Monitoring
- `kubectl top nodes` — node resource usage (requires metrics-server)
- `kubectl top pods` — pod resource usage
- `kubectl top pods --sort-by=cpu` or `--sort-by=memory`
- `kubectl top pods -A` — across all namespaces

#### API Deprecations
- Understand that API versions change between K8s releases
- `kubectl api-resources` — list available API resources
- `kubectl api-versions` — list available API versions
- `kubectl explain <resource>` — documentation for resource fields

### Tricky Areas
- **Liveness vs Readiness**: Liveness restarts the container; readiness removes from service. Using liveness where readiness is needed can cause restart loops
- **Startup probe interactions**: While a startup probe is configured and hasn't succeeded, liveness and readiness probes are disabled
- **--previous flag**: Only works if there was a previous container instance (useful for CrashLoopBackOff)
- **Multi-container logging**: Must specify `-c <container>` or you get an error
- **metrics-server**: `kubectl top` won't work without it — know this for debugging

### Sample Scenarios

**Scenario 5.1:** A Pod named `web-app` in namespace `default` is in `CrashLoopBackOff`. Investigate the issue using appropriate kubectl commands. Identify the root cause from the logs and events, and fix the pod.

**Scenario 5.2:** Add a liveness probe to the container in Deployment `api-server` in namespace `prod`. The probe should make an HTTP GET request to path `/healthz` on port 8080. It should start checking after 15 seconds, check every 10 seconds, and consider the container unhealthy after 3 consecutive failures.

**Scenario 5.3:** Find the pod consuming the most CPU in namespace `monitoring`. Get the logs of that pod from the last 1 hour and save them to `/tmp/high-cpu-logs.txt`.

---

## Cross-Domain Tips

1. **Namespace awareness**: Almost every task specifies a namespace. Always use `-n <namespace>` or switch context.
2. **Imperative first, declarative if needed**: Use `kubectl run`, `kubectl create`, `kubectl expose` whenever possible, then edit with `kubectl edit`.
3. **YAML generation**: `kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml` — generate templates quickly.
4. **Documentation navigation**: Bookmark key pages in kubernetes.io/docs — you'll have access during the exam.
5. **Context switching**: `kubectl config use-context <context>` — always do this first for each task.
