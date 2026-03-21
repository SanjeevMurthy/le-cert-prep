# KCNA Exam Topics Deep Dive

This document covers every domain tested on the KCNA exam. Domains are ordered and weighted by their importance on the exam. Spend proportional time on each.

---

## Domain 1: Kubernetes Fundamentals (44%)

This is the largest domain and your highest priority. Nearly half of all exam questions come from here. You need deep conceptual understanding of how Kubernetes works, its architecture, and its core resources.

### 1.1 Kubernetes Architecture

#### Control Plane Components

The control plane runs on master nodes and makes global decisions about the cluster.

**kube-apiserver**
- The front door to the entire cluster. Every interaction with Kubernetes goes through the API server — kubectl commands, internal component communication, external integrations.
- It is the only component that communicates directly with etcd.
- It handles authentication, authorization (RBAC), admission control, and request validation.
- It exposes a RESTful API. When you run `kubectl get pods`, kubectl sends an HTTP GET request to the API server.

**etcd**
- A distributed key-value store that holds all cluster state — every resource definition, every configuration, every secret.
- It is the single source of truth. If etcd is lost and not backed up, the cluster state is gone.
- It uses the Raft consensus algorithm for distributed consistency.
- Only the API server reads from and writes to etcd. No other component touches it directly.
- Exam trap: etcd is NOT a database in the relational sense. It is a key-value store optimized for reads and watches.

**kube-scheduler**
- Watches for newly created pods that have no node assigned and selects a node for them to run on.
- Scheduling decisions consider: resource requirements (CPU, memory), node affinity/anti-affinity, taints and tolerations, data locality, inter-pod affinity.
- The scheduler does NOT place the pod on the node. It tells the API server which node was selected, and the kubelet on that node does the actual work.
- Two-phase process: filtering (eliminate unsuitable nodes) then scoring (rank remaining nodes).

**kube-controller-manager**
- Runs multiple controllers as a single process. Each controller watches the cluster state via the API server and makes changes to move the current state toward the desired state.
- Key controllers: ReplicaSet controller (ensures correct number of pod replicas), Deployment controller (manages rollouts), Node controller (monitors node health), Job controller, Endpoint controller, ServiceAccount controller.
- This is the "reconciliation loop" concept: continuously compare desired state vs actual state and take corrective action.

**cloud-controller-manager**
- Separates cloud-provider-specific logic from core Kubernetes logic.
- Handles: load balancer provisioning, node lifecycle (detecting when a cloud VM is terminated), route configuration, volume provisioning on cloud storage.
- Only present when running Kubernetes on a cloud provider. Not used in bare-metal or local installations.

#### Node Components

These run on every worker node.

**kubelet**
- An agent running on each node. It receives pod specifications from the API server and ensures the described containers are running and healthy.
- It communicates with the container runtime (containerd, CRI-O) via the Container Runtime Interface (CRI).
- It reports node status and pod status back to the API server.
- The kubelet does NOT run as a container itself — it runs as a system process on the node.

**kube-proxy**
- Maintains network rules on each node that allow network communication to pods.
- Implements Kubernetes Service abstraction by programming iptables rules (or IPVS rules) to route traffic to the correct backend pods.
- When you create a ClusterIP Service, kube-proxy is what makes that virtual IP actually route to the right pods.
- Exam nuance: kube-proxy does NOT proxy traffic itself (despite the name). It sets up rules so the kernel handles routing.

**Container Runtime**
- The software responsible for actually running containers.
- Kubernetes supports any runtime that implements the Container Runtime Interface (CRI).
- Common runtimes: **containerd** (default in most distributions), **CRI-O** (popular in OpenShift).
- Docker was deprecated as a runtime in Kubernetes 1.24 (removed dockershim). Docker-built images still work; only the Docker runtime was removed.

#### Key Architecture Concepts

**Desired State vs Actual State**
- You declare what you want (desired state) via manifests. Kubernetes controllers continuously reconcile actual state to match.
- This is a declarative model, not imperative. You say "I want 3 replicas" not "start 3 pods."

**API Groups and Versioning**
- Resources belong to API groups: `apps/v1` (Deployments), `v1` (core — Pods, Services), `batch/v1` (Jobs).
- `apiVersion` in a manifest tells you which group and version a resource belongs to.

### 1.2 Core Kubernetes Resources

#### Pods
- The smallest deployable unit in Kubernetes. A pod is one or more containers that share network namespace, storage, and lifecycle.
- Every container in a pod shares the same IP address and port space. Containers in a pod communicate via `localhost`.
- Pods are ephemeral — they are not repaired, they are replaced. If a pod dies, the controller creates a new one with a new IP.
- You almost never create pods directly. You use Deployments, StatefulSets, DaemonSets, or Jobs.
- Multi-container pod patterns: sidecar (helper container alongside main), init container (runs before main containers start), ambassador, adapter.

#### ReplicaSets
- Ensures a specified number of pod replicas are running at any time.
- Uses label selectors to identify which pods it manages.
- You rarely create ReplicaSets directly — Deployments manage them for you.
- If a pod is deleted, the ReplicaSet controller creates a replacement.

#### Deployments
- The standard way to manage stateless applications.
- Provides declarative updates: rolling updates, rollbacks, scaling.
- A Deployment creates and manages ReplicaSets. When you update a Deployment, it creates a new ReplicaSet and gradually shifts pods from old to new.
- Rolling update strategy: `maxUnavailable` and `maxSurge` control how many pods can be down or extra during updates.
- Rollback: `kubectl rollout undo deployment/<name>` reverts to the previous ReplicaSet.

#### Services
- An abstraction that provides a stable network endpoint for a set of pods. Pods come and go, but the Service IP and DNS name remain constant.
- **ClusterIP** (default): Exposes the service on an internal cluster IP. Only reachable from within the cluster. Most common type.
- **NodePort**: Exposes the service on a static port on every node's IP. Accessible from outside the cluster via `<NodeIP>:<NodePort>`. Port range: 30000-32767.
- **LoadBalancer**: Provisions an external load balancer (on cloud providers). Creates a ClusterIP and NodePort automatically underneath.
- **ExternalName**: Maps a service to a DNS name (CNAME record). No proxying, no cluster IP.
- Services use label selectors to determine which pods receive traffic.
- Kubernetes creates DNS entries for services: `<service-name>.<namespace>.svc.cluster.local`.

#### Namespaces
- Virtual clusters within a physical cluster. Used to divide cluster resources among multiple users, teams, or projects.
- Default namespaces: `default` (where resources go if no namespace is specified), `kube-system` (control plane components), `kube-public` (publicly accessible data), `kube-node-lease` (node heartbeats).
- Namespaces provide scope for names — you can have a service called `frontend` in both `team-a` and `team-b` namespaces.
- Namespaces do NOT provide network isolation by default. You need NetworkPolicies for that.
- Not all resources are namespaced. Nodes, PersistentVolumes, and ClusterRoles are cluster-scoped.

#### ConfigMaps and Secrets
- **ConfigMaps**: Store non-sensitive configuration data as key-value pairs. Can be consumed as environment variables or mounted as files in a pod.
- **Secrets**: Store sensitive data (passwords, tokens, keys). Base64-encoded (NOT encrypted by default — this is a common exam trap). Can be encrypted at rest if configured.
- Both decouple configuration from container images, following the 12-factor app methodology.

#### Labels and Selectors
- **Labels**: Key-value pairs attached to objects (pods, services, nodes). Used for organization and selection. Example: `app: frontend`, `env: production`.
- **Selectors**: Used by Services, Deployments, and other controllers to identify target objects. Two types: equality-based (`app=frontend`) and set-based (`env in (production, staging)`).
- Labels are fundamental to how Kubernetes works. Services find pods through labels. Deployments manage pods through labels.

#### Annotations
- Key-value metadata attached to objects, similar to labels but NOT used for selection.
- Used for: build information, last-applied-configuration, tool-specific metadata.
- Cannot be used in selectors — that is a key difference from labels.

### 1.3 Kubernetes Networking

**The Kubernetes Networking Model** has three fundamental rules:
1. Every pod gets its own IP address.
2. Pods on the same node can communicate without NAT.
3. Pods on different nodes can communicate without NAT.

**Container Network Interface (CNI)**
- A specification for how network plugins integrate with container runtimes.
- Popular CNI plugins: Calico (most common, supports NetworkPolicies), Flannel (simple overlay), Cilium (eBPF-based, high performance), Weave Net.
- The CNI plugin is responsible for assigning IP addresses to pods and setting up routing.

**DNS in Kubernetes**
- CoreDNS is the default DNS server in Kubernetes (replaced kube-dns).
- Every Service gets a DNS record: `<service>.<namespace>.svc.cluster.local`.
- Pods within the same namespace can reference a service by just its name (e.g., `my-service`). Cross-namespace requires the full form or at least `<service>.<namespace>`.

**NetworkPolicies**
- Control traffic flow at the IP/port level for pods.
- By default, all pods can communicate with all other pods (no isolation).
- A NetworkPolicy selects pods (via labels) and defines ingress and/or egress rules.
- Require a CNI plugin that supports NetworkPolicies (Calico, Cilium — Flannel does NOT support them).

### 1.4 Storage

**Volumes**
- A directory accessible to containers in a pod. Kubernetes supports many volume types.
- **emptyDir**: Created when a pod is assigned to a node, deleted when the pod is removed. Good for scratch space and sharing data between containers in a pod.
- **hostPath**: Mounts a directory from the host node's filesystem. Use with caution — ties the pod to a specific node.
- **configMap / secret**: Mounts ConfigMap or Secret data as files.

**PersistentVolumes (PV) and PersistentVolumeClaims (PVC)**
- **PV**: A piece of storage provisioned by an admin or dynamically by a StorageClass. Cluster-scoped (not namespaced).
- **PVC**: A request for storage by a user. Namespaced. Binds to a PV that satisfies its requirements.
- Access modes: ReadWriteOnce (RWO — single node), ReadOnlyMany (ROX — multiple nodes read), ReadWriteMany (RWX — multiple nodes read/write).
- **StorageClasses**: Enable dynamic provisioning. When a PVC references a StorageClass, Kubernetes automatically creates the PV.
- Reclaim policies: Retain (keep PV after PVC is deleted), Delete (delete PV when PVC is deleted), Recycle (deprecated).

### 1.5 Security Basics

**RBAC (Role-Based Access Control)**
- Controls who can do what in the cluster.
- Four objects: **Role** (permissions within a namespace), **ClusterRole** (permissions cluster-wide), **RoleBinding** (grants a Role to a user/group in a namespace), **ClusterRoleBinding** (grants a ClusterRole cluster-wide).
- A Role defines verbs (get, list, create, delete, update) on resources (pods, services, deployments).
- Service accounts are used for pod-to-API-server authentication. Every pod runs as a service account (default: `default`).

**Security Contexts**
- Define privilege and access control settings for a pod or container.
- Examples: `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `capabilities: drop: [ALL]`.

**Admission Controllers**
- Intercept requests to the API server after authentication/authorization but before persistence.
- Examples: `NamespaceLifecycle`, `ResourceQuota`, `PodSecurity`.
- Can be validating (reject bad requests) or mutating (modify requests).

### 1.6 Scheduling

**Node Selectors**
- Simplest way to constrain pods to specific nodes. Uses labels on nodes.
- Example: `nodeSelector: { disktype: ssd }` — pod only runs on nodes with that label.

**Taints and Tolerations**
- **Taints** are applied to nodes and repel pods (like a "keep out" sign).
- **Tolerations** are applied to pods and allow them to schedule onto tainted nodes.
- Use cases: dedicated nodes for specific workloads, nodes with specialized hardware.
- Taint effects: `NoSchedule` (do not schedule new pods), `PreferNoSchedule` (try to avoid), `NoExecute` (evict existing pods too).

**Affinity and Anti-Affinity**
- More expressive than node selectors. Supports `requiredDuringSchedulingIgnoredDuringExecution` (hard) and `preferredDuringSchedulingIgnoredDuringExecution` (soft).
- **Node affinity**: Constrain which nodes a pod can run on.
- **Pod affinity/anti-affinity**: Schedule pods relative to other pods (co-locate or spread).

### 1.7 Hands-On Focus Areas for Domain 1
- Be able to explain what happens when you run `kubectl create deployment nginx --image=nginx --replicas=3` — step by step from API server to running containers.
- Understand the flow: kubectl -> API server -> etcd -> scheduler -> kubelet -> container runtime.
- Know which component does what. The scheduler does NOT start containers. The kubelet does.
- Know Service types and when to use each.
- Understand the relationship: Deployment manages ReplicaSet manages Pods.

### 1.8 Tricky Areas in Domain 1
- **etcd is a key-value store, not a relational database.** Questions may try to call it a database.
- **Secrets are base64-encoded, not encrypted.** Anyone with API access can decode them unless encryption at rest is configured.
- **kube-proxy does not proxy traffic.** It programs iptables/IPVS rules.
- **Namespaces do not provide network isolation.** You need NetworkPolicies for that.
- **PersistentVolumes are cluster-scoped.** PVCs are namespaced. Do not confuse them.
- **Docker deprecation:** Docker as a runtime was removed, but Docker images still work on containerd/CRI-O.

### 1.9 Sample Questions — Domain 1

**Q1.** Which Kubernetes component is solely responsible for communicating with etcd?

A) kube-scheduler
B) kubelet
C) kube-apiserver
D) kube-controller-manager

**Answer: C.** The kube-apiserver is the only component that reads from and writes to etcd. All other components interact with cluster state through the API server.

**Q2.** A pod has two containers. How do they communicate with each other?

A) Through a Service
B) Via the cluster network using pod IPs
C) Through localhost, sharing the same network namespace
D) They cannot communicate directly

**Answer: C.** Containers within the same pod share a network namespace, meaning they share an IP address and communicate via localhost on different ports.

**Q3.** What is the default Service type in Kubernetes?

A) NodePort
B) LoadBalancer
C) ClusterIP
D) ExternalName

**Answer: C.** ClusterIP is the default. It creates an internal-only virtual IP accessible within the cluster.

---

## Domain 2: Container Orchestration (28%)

This domain covers containerization fundamentals, container runtimes, orchestration concepts, and the Kubernetes approach to scheduling, scaling, and managing containerized workloads.

### 2.1 Container Fundamentals

#### What is a Container?
- A container is an isolated process (or group of processes) running on a host OS. It is NOT a virtual machine.
- Containers use Linux kernel features for isolation: **namespaces** (isolate what a process can see — PID, network, mount, user, UTS, IPC) and **cgroups** (limit what a process can use — CPU, memory, I/O).
- Containers share the host kernel. VMs each have their own kernel. This is why containers are lighter and faster to start.

#### Container Images
- A container image is a read-only template containing the application, its dependencies, and metadata.
- Images are built in layers. Each instruction in a Dockerfile creates a layer. Layers are cached and shared between images.
- Images are stored in registries: Docker Hub, Amazon ECR, Google Container Registry (GCR), GitHub Container Registry (GHCR), Harbor (open source).
- Image naming: `registry/repository:tag` — e.g., `docker.io/library/nginx:1.25`. The `latest` tag is used when no tag is specified (this is a common source of problems — always use explicit tags).

#### OCI Standards
- The **Open Container Initiative (OCI)** defines industry standards for container formats and runtimes.
- **OCI Image Spec**: Defines how container images are structured (layers, manifests, configs).
- **OCI Runtime Spec**: Defines how to run a container (lifecycle, configuration). Reference implementation: **runc**.
- **OCI Distribution Spec**: Defines how to distribute (push/pull) container images.
- OCI ensures interoperability — images built with Docker work with containerd, CRI-O, Podman, etc.

#### Container Runtimes

**High-level runtimes (CRI implementations)**
- **containerd**: The industry standard. Extracted from Docker, now a CNCF graduated project. Default runtime in most Kubernetes distributions (EKS, GKE, AKS, k3s).
- **CRI-O**: Purpose-built for Kubernetes. Lightweight, implements only what Kubernetes needs. Default in Red Hat OpenShift.

**Low-level runtimes (OCI implementations)**
- **runc**: The reference OCI runtime. Both containerd and CRI-O use runc under the hood by default to actually create and run containers.
- **gVisor (runsc)**: Provides an additional security layer by intercepting system calls. Used for untrusted workloads.
- **Kata Containers**: Runs containers inside lightweight VMs for stronger isolation.

**The Container Runtime Interface (CRI)**
- A plugin interface that allows the kubelet to communicate with any compatible container runtime.
- The kubelet speaks CRI; the runtime implements CRI. This decoupled Docker from Kubernetes.
- Flow: kubelet -> CRI -> containerd -> runc -> container process.

### 2.2 Container Orchestration Concepts

#### Why Orchestration?
Running a single container on a single machine is easy. Running hundreds of containers across dozens of machines requires:
- **Scheduling**: Deciding which machine runs which container based on resource availability.
- **Scaling**: Adding or removing container instances based on demand.
- **Service discovery**: Allowing containers to find and communicate with each other.
- **Load balancing**: Distributing traffic across container instances.
- **Self-healing**: Detecting failed containers and replacing them automatically.
- **Rolling updates**: Updating applications without downtime.
- **Secret and config management**: Injecting configuration and sensitive data securely.

#### Kubernetes as an Orchestrator
Kubernetes is the dominant container orchestration platform. Alternatives exist but have largely been superseded:
- **Docker Swarm**: Simpler but far less capable. Docker Inc. now recommends Kubernetes.
- **Apache Mesos / Marathon**: Was popular for large-scale deployments, now largely replaced by Kubernetes.
- **Nomad (HashiCorp)**: Still active. Simpler than Kubernetes, supports non-container workloads. Niche usage.

### 2.3 Scheduling and Lifecycle

**Pod Lifecycle**
- Pending -> Running -> Succeeded/Failed
- **Pending**: Pod accepted but not yet running. Reasons: waiting for scheduling, pulling images, mounting volumes.
- **Running**: At least one container is running or starting.
- **Succeeded**: All containers terminated successfully (exit code 0). Applies to Jobs.
- **Failed**: All containers terminated, at least one with a non-zero exit code.
- **CrashLoopBackOff**: Not a phase but a status. The container keeps crashing and Kubernetes is applying exponential backoff before restarting.

**Container Restart Policies**
- `Always` (default for Deployments): Restart the container whenever it exits.
- `OnFailure`: Restart only if the container exits with a non-zero exit code. Used for Jobs.
- `Never`: Never restart. Used for one-shot tasks.

**Health Checks (Probes)**
- **Liveness probe**: Is the container alive? If it fails, kubelet kills the container and restarts it. Use case: detect deadlocks.
- **Readiness probe**: Is the container ready to serve traffic? If it fails, the pod is removed from Service endpoints. Use case: wait for initialization.
- **Startup probe**: Has the container started successfully? Disables liveness/readiness checks until it succeeds. Use case: slow-starting applications.
- Probe mechanisms: HTTP GET, TCP socket, exec command, gRPC.

### 2.4 Scaling

**Horizontal Pod Autoscaler (HPA)**
- Automatically scales the number of pods based on CPU utilization, memory, or custom metrics.
- Requires the Metrics Server to be installed in the cluster.
- Example: "Maintain average CPU utilization at 50% across all pods."
- Scales both up and down. Has a cooldown period to avoid thrashing.

**Vertical Pod Autoscaler (VPA)**
- Adjusts CPU and memory requests/limits for containers. Instead of adding more pods, it makes existing pods bigger.
- Cannot be used simultaneously with HPA on the same metric.

**Cluster Autoscaler**
- Scales the number of nodes in the cluster. When pods cannot be scheduled due to insufficient resources, it adds nodes. When nodes are underutilized, it removes them.
- Works with cloud providers (AWS Auto Scaling Groups, GCP Managed Instance Groups, Azure VMSS).

**Manual Scaling**
- `kubectl scale deployment <name> --replicas=5`
- Directly changes the desired replica count.

### 2.5 Advanced Workload Types

**StatefulSets**
- For stateful applications (databases, message queues). Provides stable network identifiers (pod-0, pod-1, pod-2), stable persistent storage, and ordered deployment/scaling.
- Pods have predictable names: `<statefulset-name>-<ordinal>`.
- Each pod gets its own PersistentVolumeClaim.
- Ordered operations: pods are created sequentially (0, then 1, then 2) and deleted in reverse.

**DaemonSets**
- Ensures a copy of a pod runs on every node (or a subset of nodes).
- Use cases: log collectors (Fluentd), monitoring agents (Prometheus Node Exporter), network plugins (Calico, Cilium).
- When a new node is added to the cluster, the DaemonSet automatically adds a pod to it.

**Jobs and CronJobs**
- **Job**: Runs a pod to completion. Useful for batch processing, data migration, backups.
- **CronJob**: Runs Jobs on a schedule (cron syntax). Example: `*/5 * * * *` runs every 5 minutes.
- Jobs support parallelism and completions parameters.

### 2.6 Hands-On Focus Areas for Domain 2
- Understand the difference between containers and VMs at a technical level (namespaces/cgroups vs hypervisor).
- Know the container runtime stack: kubelet -> CRI -> containerd -> runc.
- Be able to explain why Docker was deprecated as a Kubernetes runtime and what changed.
- Understand all three autoscaling types (HPA, VPA, Cluster Autoscaler) and when to use each.
- Know when to use Deployment vs StatefulSet vs DaemonSet vs Job.

### 2.7 Tricky Areas in Domain 2
- **Containers share the host kernel.** If a question asks about kernel isolation, that is VMs, not containers.
- **Docker images still work.** The Docker runtime was removed, not Docker image compatibility.
- **HPA requires Metrics Server.** Without it, HPA cannot function.
- **StatefulSets are NOT just "Deployments with storage."** They provide ordered operations and stable identifiers.
- **CrashLoopBackOff is not a pod phase.** It is a container status indicating repeated failures with backoff.
- **DaemonSets run on ALL nodes by default,** including control plane nodes if tolerations are set.

### 2.8 Sample Questions — Domain 2

**Q1.** What Linux kernel features provide the isolation that makes containers possible?

A) Hypervisor and virtual hardware
B) Namespaces and cgroups
C) SELinux and AppArmor
D) Firewalls and VLANs

**Answer: B.** Namespaces isolate what a process can see (PID, network, mount, etc.) and cgroups limit what a process can use (CPU, memory, I/O). Together they create container isolation.

**Q2.** Which probe type should you use to prevent traffic from being sent to a pod that is still initializing?

A) Liveness probe
B) Readiness probe
C) Startup probe
D) Health probe

**Answer: B.** Readiness probes determine if a pod should receive traffic. A failing readiness probe removes the pod from Service endpoints. The startup probe delays other probes but does not directly control traffic routing.

**Q3.** Which workload resource ensures exactly one pod runs on every node in the cluster?

A) Deployment
B) ReplicaSet
C) StatefulSet
D) DaemonSet

**Answer: D.** DaemonSets ensure one pod runs on every node (or a selected subset). Deployments and ReplicaSets just maintain a replica count without per-node guarantees.

---

## Domain 3: Cloud Native Application Delivery (16%)

This domain covers how applications are packaged, deployed, and managed in cloud native environments. It spans Helm, Kustomize, GitOps, and CI/CD practices.

### 3.1 Application Delivery Fundamentals

#### The Problem
Deploying a Kubernetes application requires multiple manifest files — Deployments, Services, ConfigMaps, Secrets, Ingress, etc. Managing these manually across environments (dev, staging, production) is error-prone and unscalable.

Cloud native application delivery tools solve:
- **Packaging**: Bundle all manifests into a distributable unit.
- **Templating**: Generate environment-specific manifests from templates.
- **Versioning**: Track which version of an application is deployed where.
- **Rollback**: Return to a previous version easily.

### 3.2 Helm

**What is Helm?**
- The package manager for Kubernetes. Think of it as apt/yum/brew for Kubernetes.
- A CNCF graduated project — the most widely adopted packaging tool.

**Key Concepts**
- **Chart**: A Helm package. Contains all the Kubernetes manifests (templates), default values, metadata, and documentation needed to deploy an application.
- **Release**: An instance of a chart running in a cluster. You can install the same chart multiple times with different names and configurations.
- **Repository**: A place to store and share charts. Examples: Artifact Hub, Bitnami charts, custom repos.
- **Values**: Configuration parameters that customize a chart installation. Provided via `values.yaml` or `--set` flags.

**How Helm Works**
1. Chart templates contain Kubernetes manifests with Go template placeholders: `{{ .Values.replicaCount }}`
2. When you install a chart, Helm renders templates by substituting values, producing standard Kubernetes YAML.
3. The rendered manifests are applied to the cluster.
4. Helm tracks releases and their revisions, enabling upgrades and rollbacks.

**Common Helm Commands (Conceptual)**
- `helm install <release-name> <chart>` — Install a chart
- `helm upgrade <release-name> <chart>` — Upgrade a release
- `helm rollback <release-name> <revision>` — Roll back to a previous revision
- `helm uninstall <release-name>` — Remove a release
- `helm repo add <name> <url>` — Add a chart repository
- `helm search repo <keyword>` — Search for charts

**Helm 3 vs Helm 2**
- Helm 3 removed Tiller (the server-side component). Helm 3 communicates directly with the API server using your kubeconfig credentials.
- Helm 3 uses Kubernetes Secrets (by default) to store release metadata, instead of ConfigMaps.
- The exam focuses on Helm 3. If a question mentions Tiller, the answer is likely about Helm 2 (legacy).

### 3.3 Kustomize

**What is Kustomize?**
- A configuration management tool built into kubectl (`kubectl apply -k`).
- Uses a template-free approach — instead of templating manifests, it patches plain YAML files.

**How Kustomize Works**
- You create a `kustomization.yaml` file that references base manifests and defines overlays (patches, additions, transformations).
- **Bases**: Original, unmodified manifests. Reusable across environments.
- **Overlays**: Environment-specific modifications layered on top of bases (e.g., different replica counts for staging vs production).

**Kustomize vs Helm**
| Aspect | Helm | Kustomize |
|---|---|---|
| Approach | Templating | Patching/Overlays |
| Complexity | Higher (Go templates) | Lower (plain YAML) |
| Distribution | Charts via repositories | Git directories |
| Built into kubectl | No (separate tool) | Yes (`kubectl apply -k`) |
| Best for | Complex apps, sharing | Simple customization |

### 3.4 GitOps

**What is GitOps?**
- An operational framework where Git is the single source of truth for declarative infrastructure and applications.
- Core principle: the desired state of the system is stored in Git, and automated processes ensure the actual state matches.

**GitOps Principles (per OpenGitOps)**
1. **Declarative**: The desired state is expressed declaratively (e.g., Kubernetes manifests in Git).
2. **Versioned and immutable**: Desired state is stored in a way that enforces immutability and versioning (Git provides this naturally).
3. **Pulled automatically**: Agents automatically pull the desired state from Git.
4. **Continuously reconciled**: Agents continuously compare actual state to desired state and correct any drift.

**GitOps Tools**
- **Argo CD**: A CNCF graduated project. Provides a declarative GitOps continuous delivery tool for Kubernetes. Features a web UI, CLI, and supports multiple sync strategies.
- **Flux**: A CNCF graduated project. A GitOps toolkit for Kubernetes. Lightweight, composable, integrates deeply with Helm and Kustomize.

**Push vs Pull Model**
- **Push-based CI/CD** (traditional): CI pipeline builds the artifact and pushes changes to the cluster (e.g., `kubectl apply` in a Jenkins pipeline).
- **Pull-based GitOps**: An agent in the cluster watches a Git repo and pulls changes when it detects drift. More secure (cluster credentials stay in the cluster, not in CI pipelines).

### 3.5 CI/CD in Cloud Native

**Continuous Integration (CI)**
- Developers merge code frequently. Each merge triggers automated builds and tests.
- CI tools: Jenkins, GitHub Actions, GitLab CI, Tekton (Kubernetes-native CI), CircleCI.
- CI output for containerized apps: a tested container image pushed to a registry.

**Continuous Delivery/Deployment (CD)**
- **Continuous Delivery**: Automated pipeline that can deploy to production at any time but requires manual approval.
- **Continuous Deployment**: Every change that passes tests is automatically deployed to production.
- CD for Kubernetes: Argo CD, Flux, Spinnaker.

**Tekton**
- A Kubernetes-native CI/CD framework. Runs pipelines as Kubernetes resources (Tasks, Pipelines, PipelineRuns).
- A CNCF project that uses CRDs (Custom Resource Definitions) to define CI/CD pipelines.

### 3.6 Hands-On Focus Areas for Domain 3
- Understand what a Helm chart contains and how values override defaults.
- Know the difference between Helm (templating) and Kustomize (patching).
- Be able to explain GitOps principles — especially the pull-based model and continuous reconciliation.
- Know what Argo CD and Flux are and that they are CNCF projects.
- Understand the CI/CD pipeline: code -> build -> test -> image -> registry -> deploy.

### 3.7 Tricky Areas in Domain 3
- **Helm 3 does NOT use Tiller.** If a question mentions Tiller, it is about Helm 2 or the answer involves explaining it was removed.
- **Kustomize is built into kubectl.** You do not need to install anything extra.
- **GitOps is pull-based, not push-based.** The cluster pulls desired state from Git, not the other way around.
- **Argo CD and Flux are both CNCF graduated projects.** Do not confuse their maturity levels.
- **CI is not CD.** CI builds and tests. CD deploys. They are related but distinct.

### 3.8 Sample Questions — Domain 3

**Q1.** What component did Helm 3 remove compared to Helm 2?

A) Chart Museum
B) Tiller
C) Helm Controller
D) Release Manager

**Answer: B.** Helm 3 removed Tiller, the server-side component that ran in the cluster. Helm 3 communicates directly with the Kubernetes API server.

**Q2.** In a GitOps workflow, what is the single source of truth for the desired state of the cluster?

A) The container registry
B) The CI/CD pipeline
C) A Git repository
D) The Kubernetes API server

**Answer: C.** In GitOps, a Git repository holds the declarative desired state. Agents in the cluster continuously reconcile the actual state to match what is in Git.

---

## Domain 4: Cloud Native Architecture (12%)

This domain covers architectural patterns, design principles, and ecosystem awareness for cloud native applications. Though it has the lowest weight, it is conceptually broad and questions can be tricky.

### 4.1 Cloud Native Definition

The CNCF defines cloud native as:

> Cloud native technologies empower organizations to build and run scalable applications in modern, dynamic environments such as public, private, and hybrid clouds. Containers, service meshes, microservices, immutable infrastructure, and declarative APIs exemplify this approach.

Key characteristics of cloud native applications:
- **Containerized**: Packaged in containers for consistency and portability.
- **Dynamically orchestrated**: Managed by orchestrators like Kubernetes for resource optimization.
- **Microservices-oriented**: Decomposed into loosely coupled, independently deployable services.
- **Automated**: Deployed and managed through automation (CI/CD, IaC).

### 4.2 Microservices Architecture

**What are Microservices?**
- An architectural style where an application is structured as a collection of small, independent services.
- Each service owns its own data, has a single responsibility, and communicates via well-defined APIs (typically REST or gRPC).

**Microservices vs Monolith**
| Aspect | Monolith | Microservices |
|---|---|---|
| Deployment | Single deployable unit | Independent deployments per service |
| Scaling | Scale entire application | Scale individual services |
| Technology | Single tech stack | Polyglot (different languages per service) |
| Data | Shared database | Database per service |
| Complexity | Simple to start | Operational complexity (networking, debugging) |
| Failure | Single point of failure | Isolated failures (if designed well) |

**When to Use Microservices**
- Large teams that need to deploy independently.
- Applications with components that have different scaling requirements.
- Not suitable for small applications or small teams — the operational overhead is not worth it.

### 4.3 The 12-Factor App

The 12-Factor App methodology defines best practices for building cloud native applications. The most exam-relevant factors:

1. **Codebase**: One codebase tracked in version control, many deploys.
2. **Dependencies**: Explicitly declare and isolate dependencies (no relying on system-wide packages).
3. **Config**: Store configuration in the environment, not in code. (Kubernetes: ConfigMaps, Secrets, environment variables.)
4. **Backing Services**: Treat databases, message queues, caches as attached resources. Swap them without code changes.
5. **Build, Release, Run**: Strict separation between build (create artifact), release (combine artifact with config), and run (execute in environment).
6. **Processes**: Applications should be stateless. State should be stored in backing services.
7. **Port Binding**: Export services via port binding (the app is self-contained).
8. **Concurrency**: Scale out via the process model (horizontal scaling — run more instances, not bigger instances).
9. **Disposability**: Fast startup and graceful shutdown. Containers exemplify this.
10. **Dev/Prod Parity**: Keep development, staging, and production as similar as possible.
11. **Logs**: Treat logs as event streams. Write to stdout/stderr, let the platform collect them.
12. **Admin Processes**: Run admin/management tasks as one-off processes (Jobs in Kubernetes).

### 4.4 Serverless

**What is Serverless?**
- A cloud computing model where the cloud provider manages the server infrastructure. Developers deploy functions or containers without managing servers.
- "Serverless" does not mean no servers — it means the developer does not manage them.

**Function as a Service (FaaS)**
- Event-driven: functions execute in response to events (HTTP requests, message queue events, file uploads).
- Scale to zero: when not in use, no resources are consumed (and no cost incurred).
- Cloud: AWS Lambda, Google Cloud Functions, Azure Functions.

**Kubernetes-Based Serverless**
- **Knative**: A Kubernetes-based platform for deploying and managing serverless workloads. Provides auto-scaling (including to zero), event-driven architecture, and simplified deployment. A CNCF incubating project.
- **OpenFaaS**: Open-source serverless framework for Kubernetes.

### 4.5 Service Mesh

**What is a Service Mesh?**
- A dedicated infrastructure layer for managing service-to-service communication. Handles traffic management, security (mTLS), and observability without changing application code.
- Implemented via sidecar proxies (a proxy container alongside each application container) or, in newer approaches, via a sidecar-less eBPF-based model.

**Service Mesh Capabilities**
- **Traffic management**: Load balancing, traffic splitting (canary deployments), retries, circuit breaking.
- **Security**: Mutual TLS (mTLS) between services — automatic encryption and identity verification.
- **Observability**: Distributed tracing, metrics, access logs — without modifying application code.

**Service Mesh Implementations**
- **Istio**: The most widely known service mesh. Uses Envoy proxy as its data plane. Not a CNCF project (Google-led).
- **Linkerd**: A CNCF graduated project. Lighter weight than Istio. Uses its own Rust-based micro-proxy.
- **Envoy**: A CNCF graduated project. A high-performance proxy that serves as the data plane for Istio and other meshes.

### 4.6 Observability

**The Three Pillars of Observability**
1. **Metrics**: Numerical measurements over time (CPU usage, request rate, error rate). Tools: **Prometheus** (CNCF graduated — the standard for Kubernetes metrics), **Grafana** (visualization).
2. **Logs**: Discrete event records. Tools: **Fluentd** (CNCF graduated), Fluent Bit, ELK Stack (Elasticsearch, Logstash, Kibana).
3. **Traces**: End-to-end request paths across microservices. Tools: **Jaeger** (CNCF graduated), Zipkin.
- **OpenTelemetry**: A CNCF project that provides a unified standard for collecting metrics, logs, and traces. Merges the former OpenTracing and OpenCensus projects.

### 4.7 The CNCF Landscape

The CNCF (Cloud Native Computing Foundation) is part of the Linux Foundation and governs the cloud native ecosystem.

**Project Maturity Levels**
- **Sandbox**: Early-stage projects. Experimental, not production-ready.
- **Incubating**: Growing projects with increasing adoption. Used in production by some organizations.
- **Graduated**: Mature projects with widespread adoption, strong governance, and production readiness. Examples: Kubernetes, Prometheus, Envoy, Helm, Argo, Flux, containerd, CoreDNS, etcd, Fluentd, Harbor, Jaeger, Linkerd, Rook, Vitess.

**CNCF Trail Map**
- A recommended path for cloud native adoption: Containerization -> CI/CD -> Orchestration -> Observability -> Service Mesh -> Networking -> Distributed Database -> Messaging -> Container Registry -> Software Distribution -> Security.

### 4.8 Additional Architecture Concepts

**Immutable Infrastructure**
- Servers/containers are never modified after deployment. If a change is needed, deploy a new version and destroy the old one.
- Containers are inherently immutable — you build a new image, you do not patch a running container.

**Infrastructure as Code (IaC)**
- Managing infrastructure through code/configuration files rather than manual processes.
- Tools: Terraform, Pulumi, AWS CloudFormation, Crossplane (Kubernetes-native IaC).

**API Gateway**
- A single entry point for API consumers. Handles routing, rate limiting, authentication, and aggregation.
- In Kubernetes: Ingress controllers (NGINX, Traefik) and the newer Gateway API serve similar purposes.

### 4.9 Hands-On Focus Areas for Domain 4
- Know the CNCF project maturity levels and be able to classify key projects (Kubernetes = graduated, Knative = incubating).
- Understand the 12-factor app methodology — especially factors related to configuration, statelessness, and logging.
- Know the three pillars of observability and the CNCF tools for each.
- Understand what a service mesh does and the sidecar proxy pattern.

### 4.10 Tricky Areas in Domain 4
- **Serverless still has servers.** The developer just does not manage them.
- **Service mesh sidecar proxies are separate containers in the pod,** not separate pods.
- **Prometheus is for metrics, not logs.** Fluentd is for logs.
- **Istio is NOT a CNCF project.** Linkerd and Envoy are. This is a common exam trap.
- **OpenTelemetry replaces both OpenTracing and OpenCensus.** Questions may reference these older projects.
- **Cloud native does NOT mean "runs on AWS/GCP/Azure."** It means applications designed for dynamic, scalable, containerized environments — including on-premises.

### 4.11 Sample Questions — Domain 4

**Q1.** Which CNCF graduated project provides a standard for collecting telemetry data including metrics, logs, and traces?

A) Prometheus
B) Jaeger
C) OpenTelemetry
D) Fluentd

**Answer: C.** OpenTelemetry is the CNCF project that unifies the collection of metrics, logs, and traces. Prometheus handles metrics only, Jaeger handles traces only, Fluentd handles logs only. (Note: as of early 2025 OpenTelemetry is incubating — exam questions may reflect updated status. Know that it unifies telemetry regardless.)

**Q2.** According to the 12-Factor App methodology, where should application configuration be stored?

A) In the application source code
B) In a configuration file bundled with the application
C) In the environment
D) In a shared database

**Answer: C.** Factor 3 (Config) states that configuration should be stored in the environment, separate from code. In Kubernetes, this maps to ConfigMaps, Secrets, and environment variables.

**Q3.** What is the key characteristic of immutable infrastructure?

A) Servers are patched in place with the latest updates
B) Infrastructure changes require manual approval
C) Servers are never modified after deployment — changes require replacement
D) All infrastructure is managed by a single team

**Answer: C.** Immutable infrastructure means you never modify running servers or containers. To make changes, you deploy a new version and destroy the old one. This ensures consistency and eliminates configuration drift.
