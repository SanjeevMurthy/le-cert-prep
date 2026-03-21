# KCNA Common Mistakes

The 15 most common mistakes candidates make on the KCNA exam, with technical explanations and example questions showing how each mistake costs points.

---

## Mistake 1: Believing Kubernetes Secrets Are Encrypted by Default

### What candidates do wrong
They assume that because Secrets are a "security" resource, the data is encrypted in etcd. They answer questions as if Secrets provide strong confidentiality out of the box.

### Why it is wrong
Secrets are **base64-encoded**, not encrypted. Base64 is an encoding scheme, not encryption — anyone can decode it with a single command (`echo <value> | base64 -d`). Secrets are stored in etcd in this base64-encoded format. Without explicitly configuring `EncryptionConfiguration` for etcd, Secrets are readable by anyone with API access or direct etcd access.

### What to do instead
Remember: **Secrets = base64 encoding = NOT encryption.** Encryption at rest requires explicit configuration. On the exam, any answer claiming Secrets are "encrypted by default" is wrong.

### Example question where this costs points
> "Which statement about Kubernetes Secrets is TRUE?"
> A) Secrets are encrypted at rest by default
> B) Secrets are base64-encoded but not encrypted by default
> C) Secrets can only store text data
> D) Secrets are stored separately from other cluster data

Candidates who believe Secrets are encrypted select A. **Correct answer: B.**

---

## Mistake 2: Thinking kube-proxy Actually Proxies Traffic

### What candidates do wrong
They assume kube-proxy intercepts and forwards network traffic between services and pods, acting as a middleman.

### Why it is wrong
kube-proxy does NOT proxy traffic itself (despite the misleading name). It **programs iptables rules or IPVS rules** on each node. The Linux kernel then handles the actual packet routing based on these rules. kube-proxy just sets up the routing tables.

### What to do instead
Think of kube-proxy as a "rule programmer," not a proxy. It watches the API server for Service and Endpoint changes and updates kernel networking rules accordingly.

### Example question where this costs points
> "How does kube-proxy implement Service routing?"
> A) By acting as a reverse proxy that forwards all traffic
> B) By programming iptables or IPVS rules on each node for kernel-level routing
> C) By modifying DNS records for each Service
> D) By running a load balancer process on each node

Candidates who think kube-proxy proxies traffic select A. **Correct answer: B.**

---

## Mistake 3: Confusing Docker Deprecation with Docker Image Incompatibility

### What candidates do wrong
They think that because Docker was deprecated as a Kubernetes runtime, Docker-built container images no longer work on Kubernetes.

### Why it is wrong
What was removed was **dockershim** — the compatibility layer between the kubelet and Docker. Docker images comply with the **OCI image specification**, which is the same standard used by containerd and CRI-O. Docker-built images work on any OCI-compliant runtime. You can still use Docker to build images and deploy them on Kubernetes clusters running containerd.

### What to do instead
Separate two concepts: Docker the **build tool** (still works, still useful) vs Docker the **runtime** (removed from Kubernetes). The images are fine. The runtime integration was removed.

### Example question where this costs points
> "After the Docker deprecation in Kubernetes 1.24, which statement is true?"
> A) Docker-built images can no longer be used in Kubernetes
> B) Applications currently running on Docker in Kubernetes will stop working
> C) The dockershim was removed, but OCI-compliant images built with Docker still work
> D) Docker must be replaced with Podman on all developer machines

**Correct answer: C.** All other options overstate the impact.

---

## Mistake 4: Believing Namespaces Provide Network Isolation

### What candidates do wrong
They assume that creating namespaces automatically isolates network traffic between them — pods in namespace A cannot communicate with pods in namespace B.

### Why it is wrong
Namespaces are a **logical organizational boundary**, not a security boundary. By default, **all pods can communicate with all other pods across all namespaces.** Namespaces provide scope for names, resource quotas, and RBAC policies — but NOT network isolation.

### What to do instead
Network isolation requires **NetworkPolicies**. Without NetworkPolicies, namespaces are just organizational groupings.

### Example question where this costs points
> "Which statement about Kubernetes namespaces is correct?"
> A) Pods in different namespaces cannot communicate by default
> B) Namespaces provide network isolation automatically
> C) Namespaces provide a scope for names but do not provide network isolation by default
> D) All resources in Kubernetes are namespaced

**Correct answer: C.** A and B are wrong because namespaces do NOT isolate network traffic. D is wrong because some resources (Nodes, PVs, ClusterRoles) are cluster-scoped.

---

## Mistake 5: Confusing Liveness and Readiness Probes

### What candidates do wrong
They mix up the consequences of probe failures. They think a liveness probe failure removes a pod from Service endpoints, or that a readiness probe failure restarts the container.

### Why it is wrong
- **Liveness probe failure**: The kubelet **kills the container and restarts it** (according to the restart policy). It answers: "Is this container alive?"
- **Readiness probe failure**: The pod is **removed from Service endpoints** (stops receiving traffic) but is NOT restarted. It answers: "Is this container ready to serve traffic?"

These are fundamentally different mechanisms with different outcomes.

### What to do instead
Memorize: **Liveness = life or death (restart).** **Readiness = ready or not (traffic routing).** They do different things.

### Example question where this costs points
> "A pod's readiness probe is failing. What is the effect?"
> A) The container is killed and restarted
> B) The pod is removed from Service endpoints and stops receiving traffic
> C) The pod enters Failed state
> D) The node is cordoned

**Correct answer: B.** Candidates who confuse the probes select A (that is the liveness probe behavior).

---

## Mistake 6: Thinking the Scheduler Starts Containers

### What candidates do wrong
They describe the kube-scheduler as the component that starts containers on nodes.

### Why it is wrong
The scheduler only **decides which node** a pod should run on. It does NOT start containers. The flow is:
1. Scheduler selects a node and updates the pod object via the API server (sets `.spec.nodeName`).
2. The **kubelet** on the assigned node notices the new pod assignment.
3. The kubelet instructs the **container runtime** (containerd) to pull the image and start the container.

### What to do instead
Think of the scheduler as a decision-maker, not an executor. It assigns, but the kubelet executes.

### Example question where this costs points
> "Which component is responsible for starting containers on a Kubernetes node?"
> A) kube-scheduler
> B) kube-controller-manager
> C) kubelet
> D) kube-apiserver

**Correct answer: C.** Candidates who confuse scheduling with execution select A.

---

## Mistake 7: Ignoring the "NOT" in Questions

### What candidates do wrong
Under time pressure, they miss negative qualifiers in question stems — "Which is NOT...", "Which is FALSE...", "All EXCEPT..."

### Why it is wrong
Reading "Which is correct?" when the question says "Which is NOT correct?" causes you to select the exact opposite of the right answer.

### What to do instead
Develop a habit: after reading a question, mentally confirm whether it asks for a TRUE answer or a FALSE/NOT answer. Some candidates physically circle or underline "NOT" on scratch paper.

### Example question where this costs points
> "Which of the following is NOT a valid Kubernetes Service type?"
> A) ClusterIP
> B) NodePort
> C) InternalLB
> D) LoadBalancer

If you miss "NOT," you might select A (ClusterIP — a valid type). **Correct answer: C** (InternalLB does not exist).

---

## Mistake 8: Assuming Istio Is a CNCF Project

### What candidates do wrong
They mark Istio as a CNCF graduated project, assuming that because it is the most well-known service mesh and deeply integrated with Kubernetes, it must be a CNCF project.

### Why it is wrong
Istio is **not a CNCF project.** It is governed by the Istio Steering Committee and was primarily developed by Google, IBM, and Lyft. The CNCF graduated service mesh is **Linkerd.** The CNCF graduated proxy used by Istio is **Envoy.**

### What to do instead
Remember: **Linkerd = CNCF graduated service mesh. Envoy = CNCF graduated proxy. Istio = NOT CNCF.** This is a frequently tested distinction.

### Example question where this costs points
> "Which of the following is a CNCF graduated service mesh?"
> A) Istio
> B) Consul
> C) Linkerd
> D) Nginx

**Correct answer: C.** Candidates who assume Istio's popularity makes it CNCF select A.

---

## Mistake 9: Conflating PersistentVolumes and PersistentVolumeClaims

### What candidates do wrong
They treat PVs and PVCs as interchangeable, or they get the scoping wrong — saying PVs are namespaced or PVCs are cluster-scoped.

### Why it is wrong
- **PersistentVolume (PV)**: Cluster-scoped. Represents actual storage (provisioned by admin or dynamically by a StorageClass). Not tied to any namespace.
- **PersistentVolumeClaim (PVC)**: Namespaced. A request for storage by a user. Binds to a PV that meets its requirements.

The relationship is: PVC requests -> Kubernetes binds PVC to a matching PV -> Pod mounts the PVC.

### What to do instead
**PV = the actual storage (cluster-scoped).** **PVC = the request for storage (namespaced).** Think of PVs as "supply" and PVCs as "demand."

### Example question where this costs points
> "Which Kubernetes storage resource is cluster-scoped?"
> A) PersistentVolumeClaim
> B) ConfigMap
> C) PersistentVolume
> D) Secret

**Correct answer: C.** PVs are cluster-scoped. PVCs, ConfigMaps, and Secrets are namespaced.

---

## Mistake 10: Not Understanding GitOps Pull-Based Model

### What candidates do wrong
They describe GitOps as "storing manifests in Git and using a CI pipeline to kubectl apply them." This is traditional CI/CD with Git, not GitOps.

### Why it is wrong
GitOps specifically uses a **pull-based model**: an agent running inside the cluster (Argo CD, Flux) watches a Git repository and pulls changes when detected. In the push model, CI pipelines need cluster credentials to push changes to the cluster — a security concern.

Key difference: In GitOps, cluster credentials stay inside the cluster. In push-based CI/CD, cluster credentials are stored in the CI system.

### What to do instead
GitOps = **pull-based, agent in cluster, continuous reconciliation.** If the question describes pushing from CI to cluster, that is traditional CI/CD, not GitOps.

### Example question where this costs points
> "Which characteristic distinguishes GitOps from traditional CI/CD?"
> A) Using Git for version control
> B) An agent in the cluster continuously pulling and reconciling desired state from Git
> C) Automating the build process
> D) Using containers for deployment

**Correct answer: B.** Traditional CI/CD also uses Git (A), automates builds (C), and deploys containers (D). Only B describes the pull-based reconciliation unique to GitOps.

---

## Mistake 11: Confusing etcd with a Relational Database

### What candidates do wrong
They describe etcd as a "database" and select answers that imply it supports SQL queries, tables, or relational features.

### Why it is wrong
etcd is a **distributed key-value store.** It stores data as simple key-value pairs, not in tables with rows and columns. It uses the **Raft consensus algorithm** for distributed consistency. It is optimized for reads and watches (watching for changes to keys).

### What to do instead
Think of etcd as a highly available, consistent dictionary — you look up values by key. It is NOT a general-purpose database.

### Example question where this costs points
> "How does etcd store Kubernetes cluster state?"
> A) In relational tables with SQL query support
> B) As key-value pairs in a distributed store using Raft consensus
> C) In a document-oriented format like MongoDB
> D) As files on the control plane node's filesystem

**Correct answer: B.**

---

## Mistake 12: Thinking Helm 3 Still Uses Tiller

### What candidates do wrong
They describe the Helm architecture as including Tiller (a server-side component running in the cluster) because they studied from outdated materials.

### Why it is wrong
Tiller was removed in Helm 3 (released November 2019). Helm 3 communicates **directly with the Kubernetes API server** using the user's kubeconfig credentials. Tiller was removed because it required broad cluster permissions and was a security risk.

### What to do instead
If a question mentions Tiller, it is either asking about Helm 2 (legacy) or testing whether you know it was removed. **Helm 3 = no Tiller. Direct API server communication.**

### Example question where this costs points
> "In Helm 3, how are chart releases managed in the cluster?"
> A) Tiller manages releases as ConfigMaps
> B) The Helm CLI communicates directly with the API server, storing release info as Secrets
> C) A Helm controller runs as a Deployment in kube-system
> D) Releases are stored in a central Helm Hub

**Correct answer: B.** A describes Helm 2. C and D are fabricated.

---

## Mistake 13: Not Knowing Which Resources Are Namespaced vs Cluster-Scoped

### What candidates do wrong
They apply namespace logic to cluster-scoped resources or forget that some resources are cluster-scoped.

### Why it is wrong
Most resources are namespaced, but several critical ones are not:
- **Cluster-scoped:** Nodes, PersistentVolumes, ClusterRoles, ClusterRoleBindings, Namespaces themselves, StorageClasses, CustomResourceDefinitions (CRDs)
- **Namespaced:** Pods, Deployments, Services, ConfigMaps, Secrets, PVCs, Roles, RoleBindings, Jobs, DaemonSets, StatefulSets

### What to do instead
Remember the cluster-scoped resources as the exceptions. Everything else is namespaced. When in doubt, ask: "Does this resource apply to the whole cluster or just one team's area?"

### Example question where this costs points
> "Which of the following resources is NOT namespaced?"
> A) Deployment
> B) Service
> C) Node
> D) ConfigMap

**Correct answer: C.** Nodes are cluster-scoped — they belong to the entire cluster, not to any namespace.

---

## Mistake 14: Confusing Node Selectors, Affinity, Taints, and Tolerations

### What candidates do wrong
They mix up these four scheduling mechanisms, especially confusing taints/tolerations with node selectors/affinity.

### Why it is wrong
These are two separate mechanisms:
1. **Node selectors and node affinity**: Pods CHOOSE which nodes they want to run on (based on node labels). The pod says "I want a node with label X."
2. **Taints and tolerations**: Nodes REPEL pods unless the pod has a matching toleration. The node says "No pods unless you tolerate my taint."

They work in opposite directions. Node selectors/affinity = pod attracts to node. Taints/tolerations = node repels pods.

### What to do instead
**Selectors/Affinity = pod's preference.** **Taints/Tolerations = node's restriction.** A pod might need BOTH a matching selector AND a matching toleration to land on a specific node.

### Example question where this costs points
> "A node has taint `dedicated=ml:NoSchedule`. What must a pod have to be scheduled on this node?"
> A) A nodeSelector matching `dedicated=ml`
> B) A toleration matching the taint key, value, and effect
> C) A node affinity rule
> D) A higher priority class

**Correct answer: B.** A nodeSelector matches labels, not taints. A toleration is required to overcome a taint.

---

## Mistake 15: Underestimating Domain 4 (Cloud Native Architecture)

### What candidates do wrong
They spend almost no time on Domain 4 because it is only 12% of the exam. Then they miss most of those 7 questions, which can be the difference between passing and failing.

### Why it is wrong
If you score 75% on Domains 1-3 (which is already the passing threshold), you need those Domain 4 points as a buffer. Missing all 7 Domain 4 questions drops your score from ~75% to ~66% — a clear fail.

Domain 4 covers: microservices, 12-factor app, serverless, service mesh, CNCF landscape/maturity levels, observability, immutable infrastructure. These are conceptual topics that can be learned quickly if you dedicate time to them.

### What to do instead
Spend at least 2-3 hours on Domain 4. The concepts are not technically deep — they are breadth-oriented. Know the CNCF graduated projects, the three pillars of observability, the 12-factor app basics, and what a service mesh does.

### Example question where this costs points
> "Which CNCF graduated project provides log aggregation for cloud native environments?"
> A) Prometheus
> B) Jaeger
> C) Fluentd
> D) Grafana

Underprepared candidates guess randomly. **Correct answer: C.** Prometheus = metrics. Jaeger = traces. Fluentd = logs. Grafana = visualization (not a CNCF graduated project for log aggregation).

---

## Knowledge Gaps Candidates Underestimate

### Gap 1: CNCF Project Classification
Most candidates can name Kubernetes and Prometheus as CNCF projects but cannot identify whether Istio, Docker, or Terraform are CNCF projects (they are not). The exam tests this.

### Gap 2: Container Runtime Layers
The kubelet -> CRI -> containerd -> runc stack is asked about in multiple ways. Know each layer's role.

### Gap 3: Networking Details
Understanding DNS format (`<service>.<namespace>.svc.cluster.local`), CNI vs kube-proxy roles, and NetworkPolicy behavior requires specific study.

### Gap 4: Storage Access Modes
RWO, ROX, RWX, RWOP — candidates often cannot define each one correctly.

### Gap 5: Admission Controllers
Many candidates do not know what admission controllers are (intercept API requests after auth, before persistence) or the difference between validating and mutating admission controllers.

---

## Trap Question Patterns

### The "Sounds Official" Trap
Questions offer an answer that uses Kubernetes terminology in a plausible but incorrect way.
- Example: "The kube-proxy component manages mutual TLS between pods." — Uses real K8s terms but is wrong (mTLS is a service mesh feature).

### The "Partial Truth" Trap
An answer is true in a specific context but wrong in the general case being asked about.
- Example: "Namespaces isolate resources from each other." — Partially true (name scope, quotas) but wrong if the question is about network isolation.

### The "Legacy Knowledge" Trap
Answers that were correct in older versions but are wrong now.
- Example: "Docker is the default container runtime in Kubernetes." — Was true before 1.24.
- Example: "kube-dns provides DNS resolution in Kubernetes." — Was true before CoreDNS became default.

### The "Absolute" Trap
Answers with absolute language that is almost never true in complex systems.
- Example: "Kubernetes guarantees zero downtime during rolling updates." — It provides mechanisms to minimize downtime, but does not guarantee zero downtime in all cases (depends on probes, application behavior, etc.).
