# KCNA Practice Questions

40 practice questions organized by domain, distributed to match exam weights:
- Kubernetes Fundamentals: 18 questions (44%)
- Container Orchestration: 11 questions (28%)
- Cloud Native Application Delivery: 7 questions (16%)
- Cloud Native Architecture: 4 questions (12%)

Difficulty mix: 30% Easy, 50% Medium, 20% Hard

**Instructions:** Attempt all questions before checking answers. Each question has exactly one correct answer.

---

## Domain 1: Kubernetes Fundamentals (18 Questions)

### Question 1 (Easy)
**Domain:** Kubernetes Fundamentals

Which component stores all cluster state in Kubernetes?

A) kube-apiserver
B) etcd
C) kube-controller-manager
D) kubelet

---

### Question 2 (Easy)
**Domain:** Kubernetes Fundamentals

What is the smallest deployable unit in Kubernetes?

A) Container
B) Pod
C) Deployment
D) ReplicaSet

---

### Question 3 (Easy)
**Domain:** Kubernetes Fundamentals

Which Service type makes a service accessible from outside the cluster by exposing it on a static port on each node?

A) ClusterIP
B) ExternalName
C) NodePort
D) Headless

---

### Question 4 (Medium)
**Domain:** Kubernetes Fundamentals

A developer creates a Deployment with `replicas: 3`. One of the pods is accidentally deleted. What happens?

A) The Deployment enters a failed state
B) The remaining two pods continue running and no replacement is created
C) A new pod is automatically created to maintain three replicas
D) The entire Deployment is restarted

---

### Question 5 (Medium)
**Domain:** Kubernetes Fundamentals

Which Kubernetes resource provides persistent, network-accessible storage that survives pod restarts?

A) emptyDir volume
B) ConfigMap
C) PersistentVolumeClaim bound to a PersistentVolume
D) hostPath volume

---

### Question 6 (Medium)
**Domain:** Kubernetes Fundamentals

In Kubernetes RBAC, what is the difference between a Role and a ClusterRole?

A) A Role is for users, a ClusterRole is for service accounts
B) A Role grants permissions within a namespace, a ClusterRole grants permissions cluster-wide
C) A Role is read-only, a ClusterRole allows write operations
D) There is no difference; they are interchangeable

---

### Question 7 (Medium)
**Domain:** Kubernetes Fundamentals

What DNS name can a pod use to access a service called `backend` in the `production` namespace from the `staging` namespace?

A) backend
B) backend.production
C) backend.production.svc.cluster.local
D) production.backend.cluster

---

### Question 8 (Medium)
**Domain:** Kubernetes Fundamentals

Which statement about Kubernetes Secrets is correct?

A) Secrets are encrypted by default at rest in etcd
B) Secrets are base64-encoded but not encrypted by default
C) Secrets can only be accessed by cluster administrators
D) Secrets are stored in a separate, encrypted database outside etcd

---

### Question 9 (Medium)
**Domain:** Kubernetes Fundamentals

What is the role of the kube-scheduler?

A) It runs containers on the assigned node
B) It assigns newly created pods to an appropriate node
C) It monitors the health of running containers
D) It manages the container runtime on each node

---

### Question 10 (Hard)
**Domain:** Kubernetes Fundamentals

A pod is configured with a `nodeSelector: { gpu: "true" }` but no nodes in the cluster have the label `gpu=true`. What happens?

A) The pod is scheduled on a random node
B) The pod remains in Pending state indefinitely
C) The scheduler automatically adds the label to a node
D) The pod fails and enters the Failed phase

---

### Question 11 (Easy)
**Domain:** Kubernetes Fundamentals

Which namespace contains the Kubernetes control plane components?

A) default
B) kube-system
C) kube-public
D) kube-control-plane

---

### Question 12 (Medium)
**Domain:** Kubernetes Fundamentals

What is the primary function of kube-proxy?

A) Proxying all pod-to-pod traffic through a central proxy
B) Managing TLS certificates for the cluster
C) Programming network rules that enable Service-based routing
D) Providing a web-based UI for cluster management

---

### Question 13 (Medium)
**Domain:** Kubernetes Fundamentals

Which access mode allows a PersistentVolume to be mounted as read-write by multiple nodes simultaneously?

A) ReadWriteOnce (RWO)
B) ReadOnlyMany (ROX)
C) ReadWriteMany (RWX)
D) ReadWriteOncePod (RWOP)

---

### Question 14 (Hard)
**Domain:** Kubernetes Fundamentals

A Deployment has `strategy: RollingUpdate` with `maxUnavailable: 1` and `maxSurge: 1` and `replicas: 4`. During a rolling update, what is the maximum number of pods that can exist at any point?

A) 4
B) 5
C) 6
D) 3

---

### Question 15 (Medium)
**Domain:** Kubernetes Fundamentals

Which component is responsible for ensuring the actual state of the cluster matches the desired state?

A) kube-scheduler
B) kube-apiserver
C) kube-controller-manager
D) kubelet

---

### Question 16 (Easy)
**Domain:** Kubernetes Fundamentals

How do containers within the same pod communicate with each other?

A) Via the Service mesh
B) Through a shared external load balancer
C) Via localhost using different ports
D) Through the Kubernetes API server

---

### Question 17 (Hard)
**Domain:** Kubernetes Fundamentals

A taint `dedicated=gpu:NoSchedule` is applied to a node. Which pod specification would allow a pod to be scheduled on this node?

A) `nodeSelector: { dedicated: gpu }`
B) `tolerations: [{ key: "dedicated", operator: "Equal", value: "gpu", effect: "NoSchedule" }]`
C) `affinity: { nodeAffinity: { required: { nodeSelectorTerms: [{ matchExpressions: [{ key: dedicated, operator: In, values: [gpu] }] }] } } }`
D) `annotations: { dedicated: gpu }`

---

### Question 18 (Hard)
**Domain:** Kubernetes Fundamentals

Which statement about NetworkPolicies is correct?

A) By default, all pods are isolated and NetworkPolicies are required to allow traffic
B) NetworkPolicies only control ingress traffic, not egress
C) If no NetworkPolicy applies to a pod, all traffic is allowed to and from it
D) NetworkPolicies are enforced by the kubelet on each node

---

---

## Domain 2: Container Orchestration (11 Questions)

### Question 19 (Easy)
**Domain:** Container Orchestration

What is the primary difference between a container and a virtual machine?

A) Containers have their own operating system kernel; VMs share the host kernel
B) Containers share the host OS kernel; VMs include their own OS kernel
C) Containers provide stronger isolation than VMs
D) Containers can only run Linux applications

---

### Question 20 (Easy)
**Domain:** Container Orchestration

Which container runtime is the default in most modern Kubernetes distributions?

A) Docker
B) containerd
C) runc
D) Podman

---

### Question 21 (Medium)
**Domain:** Container Orchestration

What does the OCI (Open Container Initiative) standardize?

A) Kubernetes cluster management
B) Container image format, runtime specification, and distribution
C) Cloud provider APIs for container services
D) Container networking protocols

---

### Question 22 (Medium)
**Domain:** Container Orchestration

Which Kubernetes resource would you use to run a batch data processing task that should execute once and then terminate?

A) Deployment
B) DaemonSet
C) Job
D) StatefulSet

---

### Question 23 (Medium)
**Domain:** Container Orchestration

What is required for the Horizontal Pod Autoscaler (HPA) to function?

A) A service mesh
B) The Metrics Server
C) Prometheus
D) A cloud provider load balancer

---

### Question 24 (Medium)
**Domain:** Container Orchestration

A container exits with a non-zero exit code repeatedly. The pod status shows `CrashLoopBackOff`. What does this status indicate?

A) The pod has been permanently failed and will not be restarted
B) Kubernetes is restarting the container with increasing delay between restarts
C) The node running the pod has run out of resources
D) The container image cannot be pulled from the registry

---

### Question 25 (Medium)
**Domain:** Container Orchestration

Which workload resource provides stable network identifiers and ordered deployment for stateful applications?

A) Deployment
B) ReplicaSet
C) StatefulSet
D) DaemonSet

---

### Question 26 (Hard)
**Domain:** Container Orchestration

In the container runtime architecture, what is the relationship between containerd and runc?

A) They are competing alternatives — you use one or the other
B) containerd is a high-level runtime that uses runc as the low-level OCI runtime to create containers
C) runc is the high-level runtime that manages containerd
D) containerd replaces runc entirely in Kubernetes 1.24+

---

### Question 27 (Easy)
**Domain:** Container Orchestration

What is a container image?

A) A running instance of an application
B) A virtual machine snapshot
C) A read-only template containing application code, dependencies, and metadata
D) A network configuration file

---

### Question 28 (Medium)
**Domain:** Container Orchestration

Which probe type is used to determine if a container should be restarted?

A) Readiness probe
B) Liveness probe
C) Startup probe
D) Health probe

---

### Question 29 (Medium)
**Domain:** Container Orchestration

What happens when Docker is deprecated as a Kubernetes container runtime?

A) Docker-built images can no longer be used in Kubernetes
B) Docker containers currently running will be terminated
C) The dockershim interface is removed, but OCI-compliant images built with Docker still work
D) Docker must be uninstalled from all cluster nodes

---

---

## Domain 3: Cloud Native Application Delivery (7 Questions)

### Question 30 (Easy)
**Domain:** Cloud Native Application Delivery

What is Helm in the Kubernetes ecosystem?

A) A monitoring tool for cluster health
B) A package manager for Kubernetes applications
C) A container runtime
D) A CNI plugin for networking

---

### Question 31 (Medium)
**Domain:** Cloud Native Application Delivery

What was the major architectural change from Helm 2 to Helm 3?

A) Helm 3 introduced chart repositories
B) Helm 3 removed Tiller, eliminating the need for a server-side component
C) Helm 3 switched from YAML to JSON for chart definitions
D) Helm 3 added mandatory chart signing

---

### Question 32 (Medium)
**Domain:** Cloud Native Application Delivery

In a GitOps workflow, how are changes deployed to a Kubernetes cluster?

A) A CI pipeline pushes changes directly to the cluster using kubectl
B) An agent in the cluster continuously pulls and reconciles desired state from a Git repository
C) A developer manually applies changes after reviewing Git diffs
D) The Git server sends webhooks directly to the Kubernetes API server

---

### Question 33 (Medium)
**Domain:** Cloud Native Application Delivery

How does Kustomize differ from Helm?

A) Kustomize uses templates; Helm uses plain YAML
B) Kustomize uses overlays and patches on plain YAML; Helm uses Go templates
C) Kustomize requires a server-side component; Helm does not
D) Kustomize is for production only; Helm is for development only

---

### Question 34 (Easy)
**Domain:** Cloud Native Application Delivery

Which of the following are CNCF graduated GitOps tools? (Choose the best answer)

A) Jenkins and GitHub Actions
B) Argo CD and Flux
C) Spinnaker and Tekton
D) Helm and Kustomize

---

### Question 35 (Medium)
**Domain:** Cloud Native Application Delivery

What is the key advantage of the pull-based GitOps deployment model over traditional push-based CI/CD?

A) It is faster to deploy changes
B) Cluster credentials do not need to be stored in the CI/CD system
C) It eliminates the need for a Git repository
D) It supports more programming languages

---

### Question 36 (Hard)
**Domain:** Cloud Native Application Delivery

A team uses Argo CD for GitOps. A team member manually runs `kubectl edit` to change a Deployment's replica count directly in the cluster. What happens next?

A) The change persists and Argo CD updates Git to match
B) Argo CD detects drift between Git and the cluster and reverts the change to match the Git-defined state
C) Argo CD crashes because of the unexpected change
D) Nothing — Argo CD only checks Git during scheduled intervals

---

---

## Domain 4: Cloud Native Architecture (4 Questions)

### Question 37 (Medium)
**Domain:** Cloud Native Architecture

According to the 12-Factor App methodology, how should application configuration be managed?

A) Hardcoded in the application source code
B) Stored in environment variables, separate from the codebase
C) Compiled into the container image at build time
D) Stored in a shared database accessible by all applications

---

### Question 38 (Medium)
**Domain:** Cloud Native Architecture

Which of the following correctly lists the three pillars of observability?

A) Availability, durability, and scalability
B) Metrics, logs, and traces
C) CPU, memory, and disk
D) Authentication, authorization, and auditing

---

### Question 39 (Medium)
**Domain:** Cloud Native Architecture

What is the primary purpose of a service mesh?

A) To provide container runtime isolation
B) To manage service-to-service communication, including traffic management, security (mTLS), and observability
C) To orchestrate container scheduling across nodes
D) To provide persistent storage for stateful applications

---

### Question 40 (Hard)
**Domain:** Cloud Native Architecture

Which statement about CNCF project maturity levels is correct?

A) Sandbox projects are production-ready and widely adopted
B) Graduated projects have demonstrated widespread adoption and strong governance
C) Incubating projects cannot be used in production
D) All Kubernetes ecosystem tools are CNCF graduated projects

---

---

# Answer Key

## Domain 1: Kubernetes Fundamentals

### Question 1 — Answer: B
**Correct: B) etcd**
etcd is the distributed key-value store that holds all cluster state — every resource definition, configuration, and secret.

Why others are wrong:
- A) kube-apiserver is the component that reads from and writes to etcd, but it does not store data itself — it is the API layer.
- C) kube-controller-manager watches and reconciles state but stores nothing — it relies on the API server (which relies on etcd).
- D) kubelet runs on worker nodes and manages containers. It does not store cluster state.

---

### Question 2 — Answer: B
**Correct: B) Pod**
A pod is the smallest deployable unit in Kubernetes. It wraps one or more containers and is the unit of scheduling.

Why others are wrong:
- A) Container is a runtime concept, not a Kubernetes scheduling unit. Kubernetes schedules pods, not individual containers.
- C) Deployment is a higher-level abstraction that manages pods through ReplicaSets.
- D) ReplicaSet manages a set of pods but is itself not the smallest deployable unit.

---

### Question 3 — Answer: C
**Correct: C) NodePort**
NodePort exposes a service on a static port (30000-32767) on every node's IP address, making it accessible from outside the cluster.

Why others are wrong:
- A) ClusterIP is internal-only — not accessible from outside the cluster.
- B) ExternalName maps to a DNS CNAME record and does not expose anything on a port.
- D) Headless is not a Service type — it refers to a ClusterIP Service with `clusterIP: None`, used for direct pod discovery.

---

### Question 4 — Answer: C
**Correct: C) A new pod is automatically created to maintain three replicas**
The ReplicaSet controller (managed by the Deployment) detects that the actual count (2) does not match the desired count (3) and creates a replacement pod.

Why others are wrong:
- A) The Deployment does not fail — it is designed to handle pod failures through self-healing.
- B) The whole point of a Deployment/ReplicaSet is to maintain the desired number of replicas.
- D) The entire Deployment is not restarted — only the missing pod is replaced.

---

### Question 5 — Answer: C
**Correct: C) PersistentVolumeClaim bound to a PersistentVolume**
PVCs provide persistent, network-accessible storage that survives pod restarts and rescheduling.

Why others are wrong:
- A) emptyDir is ephemeral — it is deleted when the pod is removed from the node.
- B) ConfigMap stores configuration data, not general-purpose storage.
- D) hostPath mounts a path from the host node. It survives pod restarts only if the pod is rescheduled to the same node, and it ties the pod to a specific node.

---

### Question 6 — Answer: B
**Correct: B) A Role grants permissions within a namespace, a ClusterRole grants permissions cluster-wide**
Roles are namespaced and define permissions for resources within that namespace. ClusterRoles are cluster-scoped and can define permissions for cluster-wide resources (like nodes) or be used across all namespaces.

Why others are wrong:
- A) Both can be used for users and service accounts — the distinction is scope, not identity type.
- C) Both Roles and ClusterRoles can define read and write permissions. The verbs are the same.
- D) They are not interchangeable — they have different scopes.

---

### Question 7 — Answer: C
**Correct: C) backend.production.svc.cluster.local**
To access a service in a different namespace, you need at least `<service>.<namespace>` or the fully qualified name.

Why others are wrong:
- A) `backend` alone resolves only within the same namespace (staging, in this case).
- B) `backend.production` works in practice (DNS search domains will resolve it), but C is the fully qualified and most correct answer. On the exam, when both a short form and FQDN are options, the FQDN is the safest answer.
- D) `production.backend.cluster` is not a valid Kubernetes DNS format — the order is wrong.

---

### Question 8 — Answer: B
**Correct: B) Secrets are base64-encoded but not encrypted by default**
By default, Secrets are stored as base64-encoded data in etcd. Anyone with API access can decode them. Encryption at rest requires explicit configuration (EncryptionConfiguration).

Why others are wrong:
- A) Encryption at rest is NOT enabled by default. This is a very common exam trap.
- C) Secrets can be accessed by any user or service account with appropriate RBAC permissions, not just admins.
- D) Secrets are stored in etcd, the same store as all other cluster data.

---

### Question 9 — Answer: B
**Correct: B) It assigns newly created pods to an appropriate node**
The scheduler watches for pods without a node assignment and selects the best node based on resource requirements, constraints, and policies.

Why others are wrong:
- A) The kubelet runs containers on the node, not the scheduler.
- C) The kubelet (via probes) monitors container health, not the scheduler.
- D) The kubelet manages the container runtime, not the scheduler. The scheduler only makes placement decisions.

---

### Question 10 — Answer: B
**Correct: B) The pod remains in Pending state indefinitely**
The scheduler cannot find a node matching the `nodeSelector` constraint, so the pod stays in Pending with an event like "no nodes available to schedule pods."

Why others are wrong:
- A) The scheduler does not ignore nodeSelector constraints — they are hard requirements.
- C) The scheduler never modifies node labels. That would violate the declarative model.
- D) The pod does not fail — it remains Pending. There is no error in the pod spec; it is just unsatisfiable.

---

### Question 11 — Answer: B
**Correct: B) kube-system**
Control plane components (API server, scheduler, controller manager, CoreDNS, kube-proxy) run in the kube-system namespace.

Why others are wrong:
- A) `default` is where user workloads go when no namespace is specified.
- C) `kube-public` is for publicly readable data (like cluster-info ConfigMap).
- D) `kube-control-plane` does not exist as a default namespace.

---

### Question 12 — Answer: C
**Correct: C) Programming network rules that enable Service-based routing**
kube-proxy programs iptables or IPVS rules on each node so that traffic destined for a Service IP is routed to the correct backend pods.

Why others are wrong:
- A) kube-proxy does NOT proxy all traffic through itself (despite its name). It sets up kernel-level rules.
- B) TLS certificate management is handled by certificate authorities, cert-manager, or the API server, not kube-proxy.
- D) kube-proxy has no UI component.

---

### Question 13 — Answer: C
**Correct: C) ReadWriteMany (RWX)**
RWX allows the volume to be mounted as read-write by multiple nodes simultaneously. Required for shared file systems.

Why others are wrong:
- A) ReadWriteOnce (RWO) allows read-write access from a single node only.
- B) ReadOnlyMany (ROX) allows read-only access from multiple nodes — not read-write.
- D) ReadWriteOncePod (RWOP) restricts access to a single pod, even more restrictive than RWO.

---

### Question 14 — Answer: B
**Correct: B) 5**
With `replicas: 4` and `maxSurge: 1`, the maximum number of pods is `4 + 1 = 5`. maxSurge determines how many extra pods can exist above the desired count during an update.

Why others are wrong:
- A) 4 would mean no surge at all, which contradicts `maxSurge: 1`.
- C) 6 would require `maxSurge: 2`.
- D) 3 is below the desired count — that relates to maxUnavailable (which allows `4 - 1 = 3` minimum), not the maximum.

---

### Question 15 — Answer: C
**Correct: C) kube-controller-manager**
The controller manager runs reconciliation loops (via controllers like Deployment controller, ReplicaSet controller, Node controller) that continuously ensure the actual state matches the desired state.

Why others are wrong:
- A) kube-scheduler only handles node assignment for unscheduled pods. It does not reconcile general state.
- B) kube-apiserver receives and validates requests but does not actively reconcile state.
- D) kubelet ensures containers are running on its specific node, but the broader state reconciliation is done by the controller manager.

---

### Question 16 — Answer: C
**Correct: C) Via localhost using different ports**
Containers in the same pod share a network namespace — they have the same IP address and communicate via localhost.

Why others are wrong:
- A) A service mesh is for inter-pod (inter-service) communication, not intra-pod.
- B) Load balancers are for external traffic distribution, not container-to-container within a pod.
- D) The API server is for cluster management operations, not application-level communication between containers.

---

### Question 17 — Answer: B
**Correct: B) tolerations: [{ key: "dedicated", operator: "Equal", value: "gpu", effect: "NoSchedule" }]**
To be scheduled on a tainted node, a pod must have a matching toleration. The toleration must match the taint's key, value, and effect.

Why others are wrong:
- A) nodeSelector matches labels, not taints. A node label and a node taint are different things. The pod would also need the toleration to overcome the taint.
- C) Node affinity, like nodeSelector, matches labels, not taints. It does not override taints.
- D) Annotations are metadata and have no effect on scheduling.

---

### Question 18 — Answer: C
**Correct: C) If no NetworkPolicy applies to a pod, all traffic is allowed to and from it**
By default, Kubernetes is fully open — all pods can communicate with all other pods. NetworkPolicies are additive restrictions.

Why others are wrong:
- A) This is backwards. By default, pods are NOT isolated. Isolation begins when a NetworkPolicy selects a pod.
- B) NetworkPolicies can control both ingress AND egress traffic.
- D) NetworkPolicies are enforced by the CNI plugin (e.g., Calico, Cilium), not the kubelet.

---

## Domain 2: Container Orchestration

### Question 19 — Answer: B
**Correct: B) Containers share the host OS kernel; VMs include their own OS kernel**
Containers use namespaces and cgroups for isolation while sharing the host kernel. VMs run on a hypervisor with separate kernels.

Why others are wrong:
- A) This is the exact opposite — VMs have their own kernel, containers share the host kernel.
- C) VMs generally provide stronger isolation because of hardware-level separation via the hypervisor.
- D) Containers can run Linux and Windows applications (on their respective host kernels).

---

### Question 20 — Answer: B
**Correct: B) containerd**
containerd is the default runtime in most Kubernetes distributions (EKS, GKE, AKS, k3s, kubeadm).

Why others are wrong:
- A) Docker (dockershim) was removed as a supported runtime in Kubernetes 1.24.
- C) runc is a low-level OCI runtime used by containerd, not a standalone Kubernetes runtime.
- D) Podman is a Docker alternative for building/running containers locally, not a Kubernetes runtime.

---

### Question 21 — Answer: B
**Correct: B) Container image format, runtime specification, and distribution**
OCI defines three specifications: Image Spec, Runtime Spec, and Distribution Spec.

Why others are wrong:
- A) Kubernetes cluster management is handled by Kubernetes itself, not OCI.
- C) Cloud provider APIs are proprietary — OCI focuses on container-level standards.
- D) Container networking is handled by CNI (Container Network Interface), not OCI.

---

### Question 22 — Answer: C
**Correct: C) Job**
A Job creates a pod that runs to completion. It is designed for batch processing, data migration, and one-time tasks.

Why others are wrong:
- A) Deployments are for long-running services, not one-off tasks. They restart pods indefinitely.
- B) DaemonSets run a pod on every node — overkill and wrong pattern for a batch job.
- D) StatefulSets are for stateful services (databases), not batch processing.

---

### Question 23 — Answer: B
**Correct: B) The Metrics Server**
HPA needs resource metrics (CPU, memory) to make scaling decisions. The Metrics Server collects these from kubelets and exposes them via the Metrics API.

Why others are wrong:
- A) A service mesh handles traffic, not resource metrics for autoscaling.
- C) Prometheus can be used for custom metrics with HPA, but the basic requirement is the Metrics Server for standard CPU/memory scaling.
- D) A load balancer distributes traffic but does not provide the metrics HPA needs.

---

### Question 24 — Answer: B
**Correct: B) Kubernetes is restarting the container with increasing delay between restarts**
CrashLoopBackOff means the container keeps crashing and Kubernetes is applying exponential backoff (10s, 20s, 40s, up to 5 minutes) before retrying.

Why others are wrong:
- A) The pod is not permanently failed — Kubernetes will keep retrying (with backoff). The pod remains in Running phase with CrashLoopBackOff status.
- C) Resource exhaustion causes different symptoms (Evicted pods, OOMKilled status), not CrashLoopBackOff.
- D) Image pull failures show `ImagePullBackOff` or `ErrImagePull`, not `CrashLoopBackOff`.

---

### Question 25 — Answer: C
**Correct: C) StatefulSet**
StatefulSets provide stable network identifiers (pod-0, pod-1), stable persistent storage (per-pod PVCs), and ordered deployment/scaling.

Why others are wrong:
- A) Deployments do not guarantee stable identifiers or ordered operations.
- B) ReplicaSets provide no stable identifiers or ordering.
- D) DaemonSets ensure per-node pods but do not provide stable identifiers or ordered operations.

---

### Question 26 — Answer: B
**Correct: B) containerd is a high-level runtime that uses runc as the low-level OCI runtime to create containers**
The container runtime stack is layered: kubelet -> CRI -> containerd (high-level) -> runc (low-level OCI runtime that creates the container process).

Why others are wrong:
- A) They are not alternatives — they operate at different layers and work together.
- C) The relationship is inverted. containerd is high-level; runc is low-level.
- D) containerd does not replace runc — it uses runc. Both are still present in the container runtime stack.

---

### Question 27 — Answer: C
**Correct: C) A read-only template containing application code, dependencies, and metadata**
Container images are immutable templates built in layers. Running an image creates a container (a running instance).

Why others are wrong:
- A) A running instance is a container, not an image.
- B) A VM snapshot captures an entire OS state. Images are much lighter and layer-based.
- D) Network configuration files are separate from container images.

---

### Question 28 — Answer: B
**Correct: B) Liveness probe**
If a liveness probe fails, the kubelet kills the container and restarts it. It answers: "Is this container still alive and functioning?"

Why others are wrong:
- A) Readiness probes control traffic routing (removing pods from Service endpoints), not container restarts.
- C) Startup probes delay liveness/readiness checks for slow-starting containers but do not directly trigger restarts after the container is running.
- D) "Health probe" is not a specific Kubernetes probe type.

---

### Question 29 — Answer: C
**Correct: C) The dockershim interface is removed, but OCI-compliant images built with Docker still work**
Docker images conform to OCI image standards. containerd and CRI-O can run them. Only the Docker runtime interface (dockershim) was removed.

Why others are wrong:
- A) This is the most common misconception. Docker-built images are OCI-compliant and work with any OCI runtime.
- B) Existing containers are not affected by the runtime change during a Kubernetes upgrade — only the interface changes.
- D) Docker can remain installed for local development — it is only the Kubernetes-Docker integration that was removed.

---

## Domain 3: Cloud Native Application Delivery

### Question 30 — Answer: B
**Correct: B) A package manager for Kubernetes applications**
Helm packages Kubernetes manifests into distributable, versioned charts — analogous to apt/yum/brew for Kubernetes.

Why others are wrong:
- A) Monitoring is handled by Prometheus, Grafana, etc., not Helm.
- C) Container runtimes (containerd, CRI-O) run containers. Helm deploys applications.
- D) CNI plugins (Calico, Cilium) handle networking. Helm handles application packaging.

---

### Question 31 — Answer: B
**Correct: B) Helm 3 removed Tiller, eliminating the need for a server-side component**
Tiller ran in the cluster with elevated privileges and was a security concern. Helm 3 communicates directly with the API server using kubeconfig credentials.

Why others are wrong:
- A) Chart repositories existed in Helm 2 already.
- C) Helm 3 still uses YAML (and Go templates) for chart definitions.
- D) Chart signing exists but is not mandatory in Helm 3.

---

### Question 32 — Answer: B
**Correct: B) An agent in the cluster continuously pulls and reconciles desired state from a Git repository**
GitOps uses a pull-based model. Agents like Argo CD or Flux run in the cluster, watch a Git repo, and reconcile the cluster state to match.

Why others are wrong:
- A) Push-based deployment via CI pipelines is traditional CI/CD, not GitOps.
- C) Manual application is not GitOps — the process must be automated.
- D) While webhooks can trigger faster reconciliation, the core model is agent-based pulling, not direct webhook-to-API-server communication.

---

### Question 33 — Answer: B
**Correct: B) Kustomize uses overlays and patches on plain YAML; Helm uses Go templates**
Kustomize modifies existing YAML through patches and overlays. Helm generates YAML from Go template files with value substitution.

Why others are wrong:
- A) This is backwards — Helm uses templates, Kustomize uses plain YAML.
- C) Neither requires a server-side component (Helm 3 removed Tiller, Kustomize is client-side / built into kubectl).
- D) Both can be used in any environment.

---

### Question 34 — Answer: B
**Correct: B) Argo CD and Flux**
Both Argo CD and Flux are CNCF graduated projects specifically designed for GitOps-based continuous delivery.

Why others are wrong:
- A) Jenkins and GitHub Actions are general-purpose CI/CD tools, not CNCF projects.
- C) Spinnaker is a CD platform (not CNCF graduated). Tekton is a CNCF project but is a CI/CD framework, not specifically a GitOps tool.
- D) Helm is a package manager and Kustomize is a config management tool — neither are GitOps tools.

---

### Question 35 — Answer: B
**Correct: B) Cluster credentials do not need to be stored in the CI/CD system**
In pull-based GitOps, the agent runs inside the cluster. Cluster credentials never leave the cluster. In push-based CI/CD, the pipeline needs cluster credentials to run kubectl commands.

Why others are wrong:
- A) Pull-based GitOps may actually be slightly slower (polling interval), not faster.
- C) GitOps absolutely requires a Git repository — it is the single source of truth.
- D) Programming language support is irrelevant to the deployment model.

---

### Question 36 — Answer: B
**Correct: B) Argo CD detects drift between Git and the cluster and reverts the change to match the Git-defined state**
This is the core GitOps principle: continuous reconciliation. Argo CD compares the actual cluster state to the desired state in Git and corrects any drift. If auto-sync is enabled, the manual change will be reverted. Even without auto-sync, Argo CD will flag it as "out of sync."

Why others are wrong:
- A) GitOps agents never modify Git — the flow is Git to cluster, not cluster to Git.
- C) Argo CD is designed to handle drift — it does not crash from unexpected changes.
- D) Argo CD continuously watches (or polls at short intervals) — it does not only check at scheduled times.

---

## Domain 4: Cloud Native Architecture

### Question 37 — Answer: B
**Correct: B) Stored in environment variables, separate from the codebase**
Factor 3 (Config) of the 12-Factor App states that config varies between deployments (staging, production) and should be stored in the environment, not in code.

Why others are wrong:
- A) Hardcoding configuration in source code violates Factor 3 and makes environment-specific deployment impossible without code changes.
- C) Compiling config into the image means building a separate image per environment, which is wasteful and error-prone.
- D) A shared database for configuration creates tight coupling and a single point of failure.

---

### Question 38 — Answer: B
**Correct: B) Metrics, logs, and traces**
These are the universally recognized three pillars of observability in cloud native systems.

Why others are wrong:
- A) Availability, durability, and scalability are cloud infrastructure properties, not observability pillars.
- C) CPU, memory, and disk are resource types — a subset of metrics, not the pillars of observability.
- D) Authentication, authorization, and auditing (AAA) are security concepts.

---

### Question 39 — Answer: B
**Correct: B) To manage service-to-service communication, including traffic management, security (mTLS), and observability**
A service mesh is a dedicated infrastructure layer that handles inter-service communication concerns transparently.

Why others are wrong:
- A) Container runtime isolation is handled by the container runtime (containerd, runc), not a service mesh.
- C) Container scheduling is handled by the kube-scheduler, not a service mesh.
- D) Persistent storage is handled by PersistentVolumes and StorageClasses, not a service mesh.

---

### Question 40 — Answer: B
**Correct: B) Graduated projects have demonstrated widespread adoption and strong governance**
CNCF Graduated status requires a project to demonstrate a healthy rate of adoption, documented governance, and security audits.

Why others are wrong:
- A) Sandbox projects are early-stage and experimental — explicitly NOT production-ready.
- C) Incubating projects CAN be used in production — many organizations do. They are growing but not yet fully mature.
- D) Many Kubernetes ecosystem tools are not CNCF projects at all (e.g., Istio is not CNCF graduated).
