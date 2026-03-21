# KCNA Mock Exam 1

## Exam Simulation Instructions

- **Total Questions:** 60
- **Time Limit:** 90 minutes
- **Passing Score:** 75% (45 out of 60)
- **Rules:** No external resources. No searching. Simulate real exam conditions.
- **Scoring:** Each question is worth 1 point. No partial credit. No penalty for wrong answers.

Set a 90-minute timer before starting. Answer ALL questions before checking the answer key at the bottom.

---

## Questions

### Q1
Which Kubernetes component watches for newly created pods with no assigned node and selects a node for them?

A) kube-controller-manager
B) kubelet
C) kube-scheduler
D) kube-apiserver

### Q2
What is the default Service type in Kubernetes?

A) NodePort
B) LoadBalancer
C) ClusterIP
D) ExternalName

### Q3
Which of these is a CNCF graduated project?

A) Istio
B) Docker
C) Prometheus
D) Ansible

### Q4
A Deployment with 5 replicas has one pod in CrashLoopBackOff. How many healthy pods can serve traffic?

A) 5
B) 4
C) 0
D) It depends on readiness probe configuration

### Q5
In the context of containers, what do Linux cgroups provide?

A) Process isolation (what a process can see)
B) Resource limits (what a process can use)
C) File system encryption
D) Network firewall rules

### Q6
Which tool is built into kubectl for managing configuration overlays without templates?

A) Helm
B) Kustomize
C) Jsonnet
D) Skaffold

### Q7
What does the Container Runtime Interface (CRI) define?

A) How containers communicate with each other over the network
B) How the kubelet communicates with container runtimes
C) How images are stored in registries
D) How pods are scheduled to nodes

### Q8
According to the 12-Factor App methodology, how should logs be handled?

A) Written to log files on disk
B) Stored in a centralized database
C) Treated as event streams, written to stdout/stderr
D) Sent directly to a monitoring service via API

### Q9
Which Kubernetes resource is cluster-scoped (NOT namespaced)?

A) Pod
B) Deployment
C) Service
D) PersistentVolume

### Q10
A team wants to deploy a log collector on every node in the cluster. Which resource should they use?

A) Deployment with replicas equal to node count
B) DaemonSet
C) StatefulSet
D) Job

### Q11
What happens when a readiness probe fails for a pod?

A) The pod is killed and restarted
B) The pod is removed from Service endpoints (stops receiving traffic)
C) The pod enters Failed state
D) The node is marked as unhealthy

### Q12
In GitOps, what serves as the single source of truth?

A) The Kubernetes API server
B) A container registry
C) A Git repository
D) The CI/CD pipeline configuration

### Q13
Which Kubernetes object binds a Role to a user within a specific namespace?

A) ClusterRoleBinding
B) RoleBinding
C) ServiceAccount
D) NetworkPolicy

### Q14
What is the primary advantage of containerd over Docker as a Kubernetes runtime?

A) containerd supports more image formats
B) containerd is lighter — it does not include unnecessary Docker components like the Docker CLI and daemon
C) containerd is faster at building images
D) containerd provides a web UI

### Q15
Which of the following describes a microservices architecture?

A) A single application deployed as one large, monolithic binary
B) An application decomposed into small, independently deployable services that communicate via APIs
C) A serverless function that scales to zero
D) A virtual machine running multiple applications

### Q16
What is the NodePort Service port range in Kubernetes?

A) 80-443
B) 1024-65535
C) 30000-32767
D) 8080-9090

### Q17
Which component of the Kubernetes control plane is responsible for reconciliation loops?

A) kube-apiserver
B) etcd
C) kube-scheduler
D) kube-controller-manager

### Q18
What does the `maxSurge` parameter in a Deployment rolling update strategy control?

A) The maximum number of pods that can be unavailable
B) The maximum number of extra pods that can exist above the desired count
C) The maximum time a pod can take to start
D) The maximum number of rollback revisions stored

### Q19
Which CNCF project provides distributed tracing for microservices?

A) Prometheus
B) Fluentd
C) Jaeger
D) CoreDNS

### Q20
A pod specification includes `restartPolicy: Never`. What happens when the container exits with a non-zero exit code?

A) The container is restarted immediately
B) The container is restarted after a backoff delay
C) The container is NOT restarted and the pod enters Failed state
D) The pod is rescheduled to another node

### Q21
What is the function of an Ingress resource in Kubernetes?

A) It provides persistent storage for pods
B) It manages HTTP/HTTPS routing from outside the cluster to internal Services
C) It provides DNS resolution within the cluster
D) It manages secrets and certificates

### Q22
Which Helm concept represents a running instance of a chart in a cluster?

A) Repository
B) Template
C) Release
D) Values

### Q23
How are containers within the same pod isolated from each other?

A) They are fully isolated with separate network namespaces
B) They share the network namespace but have separate file systems (by default)
C) They share everything including file systems
D) They cannot communicate with each other

### Q24
What is Knative?

A) A Kubernetes distribution for edge computing
B) A Kubernetes-based platform for deploying serverless workloads with auto-scaling to zero
C) A container runtime that replaces containerd
D) A monitoring tool for Kubernetes clusters

### Q25
Which CNCF project is a lightweight service mesh written in Rust?

A) Istio
B) Envoy
C) Linkerd
D) Consul

### Q26
What is the purpose of a PersistentVolumeClaim (PVC)?

A) To define storage capacity on a node
B) To request storage resources that can be fulfilled by a PersistentVolume
C) To encrypt data at rest in a volume
D) To mount a host directory into a container

### Q27
A developer wants to store database connection strings for different environments. Which Kubernetes resource should they use?

A) Secret
B) ConfigMap
C) Annotation
D) Label

### Q28
In the CNCF project maturity model, which level indicates a project is experimental and early-stage?

A) Graduated
B) Incubating
C) Sandbox
D) Alpha

### Q29
What does Horizontal Pod Autoscaler (HPA) scale?

A) The amount of CPU allocated to each pod
B) The number of pod replicas
C) The number of nodes in the cluster
D) The size of persistent volumes

### Q30
Which protocol does Kubernetes use for internal DNS resolution?

A) mDNS
B) LLMNR
C) CoreDNS implements standard DNS protocol
D) gRPC

### Q31
What is the key difference between labels and annotations in Kubernetes?

A) Labels are encrypted; annotations are not
B) Labels can be used in selectors; annotations cannot
C) Annotations can be used in selectors; labels cannot
D) There is no difference

### Q32
Which statement about Kubernetes namespaces is correct?

A) Namespaces provide network isolation by default
B) All Kubernetes resources are namespaced
C) Namespaces provide a scope for names but do NOT provide network isolation by default
D) A cluster can have a maximum of 10 namespaces

### Q33
What is the primary function of Envoy in the cloud native ecosystem?

A) Container orchestration
B) High-performance proxy and communication bus for service mesh data planes
C) Container image building
D) Kubernetes cluster provisioning

### Q34
Which Kubernetes resource creates pods that run to completion for batch workloads?

A) Deployment
B) ReplicaSet
C) Job
D) DaemonSet

### Q35
In Helm, where are default configuration values for a chart defined?

A) Chart.yaml
B) values.yaml
C) templates/deployment.yaml
D) kustomization.yaml

### Q36
What is the Cluster Autoscaler responsible for?

A) Scaling the number of pod replicas
B) Scaling the CPU and memory of individual pods
C) Scaling the number of nodes in the cluster
D) Scaling the number of namespaces

### Q37
Which Kubernetes component runs on every node and ensures containers are running as specified?

A) kube-scheduler
B) kube-controller-manager
C) kubelet
D) kube-apiserver

### Q38
What does the acronym OCI stand for in the container ecosystem?

A) Open Container Initiative
B) Orchestration Container Interface
C) Open Cloud Infrastructure
D) Operating Container Instance

### Q39
A NetworkPolicy is applied to pods with the label `app=web`. What happens to pods without this label?

A) They are also affected by the NetworkPolicy
B) They are not affected — the NetworkPolicy only applies to pods matching the selector
C) They lose all network connectivity
D) They are automatically labeled

### Q40
Which cloud native approach uses Git as the single source of truth and employs pull-based reconciliation?

A) CI/CD
B) Infrastructure as Code
C) GitOps
D) DevOps

### Q41
What is the purpose of a startup probe in Kubernetes?

A) To check if a container is ready to receive traffic
B) To kill a container that is no longer functioning
C) To delay liveness and readiness probes until the container has started successfully
D) To verify the container image before pulling

### Q42
Which of the following is NOT a valid Kubernetes Service type?

A) ClusterIP
B) NodePort
C) InternalLB
D) LoadBalancer

### Q43
What does the `kubectl rollout undo` command do?

A) Deletes a Deployment
B) Rolls back a Deployment to a previous revision
C) Pauses a rolling update
D) Restarts all pods in a Deployment

### Q44
In a microservices architecture, how should each service manage its data?

A) All services share a single database
B) Each service owns its own data store
C) Data is stored only in memory
D) Services do not need data storage

### Q45
Which Kubernetes object would you use to run a task every hour?

A) Deployment with a timer
B) DaemonSet
C) CronJob
D) ReplicaSet

### Q46
What is the primary purpose of a Container Network Interface (CNI) plugin?

A) Building container images
B) Providing network connectivity to pods, including IP address assignment
C) Managing container storage
D) Authenticating containers

### Q47
How does Argo CD implement the GitOps pattern?

A) By pushing cluster state to a Git repository
B) By running as an agent in the cluster that watches a Git repo and reconciles cluster state
C) By replacing kubectl with a custom CLI
D) By storing Kubernetes manifests in a container registry

### Q48
Which reclaim policy for a PersistentVolume means the PV is automatically deleted when the PVC is deleted?

A) Retain
B) Recycle
C) Delete
D) Archive

### Q49
What is mutual TLS (mTLS) in the context of a service mesh?

A) TLS encryption for external client connections only
B) Both client and server authenticate each other using TLS certificates
C) A backup TLS certificate for failover
D) TLS termination at the load balancer

### Q50
Which command creates a Deployment named "web" with the nginx image?

A) `kubectl run web --image=nginx`
B) `kubectl create deployment web --image=nginx`
C) `kubectl deploy web --image=nginx`
D) `kubectl start deployment web --image=nginx`

### Q51
What is the function of admission controllers in Kubernetes?

A) They authenticate users
B) They intercept requests to the API server after auth but before persistence, and can validate or mutate them
C) They manage pod scheduling
D) They handle DNS resolution

### Q52
Which storage access mode allows a volume to be mounted by a single node in read-write mode?

A) ReadWriteMany
B) ReadOnlyMany
C) ReadWriteOnce
D) ReadWriteAll

### Q53
In the Kubernetes architecture, what is the relationship between Deployments and ReplicaSets?

A) They are the same resource with different names
B) A Deployment creates and manages ReplicaSets, which in turn manage Pods
C) A ReplicaSet creates and manages Deployments
D) They are independent and unrelated resources

### Q54
What is OpenTelemetry?

A) A container runtime for Kubernetes
B) A CNCF project providing a unified standard for collecting metrics, logs, and traces
C) A service mesh implementation
D) A Kubernetes package manager

### Q55
Which taint effect evicts existing pods from a node (not just prevents new scheduling)?

A) NoSchedule
B) PreferNoSchedule
C) NoExecute
D) Evict

### Q56
What is the purpose of the kube-public namespace?

A) To store cluster administration tools
B) To contain publicly readable data, accessible even by unauthenticated users
C) To run public-facing applications
D) To store public container images

### Q57
Which pattern involves running a helper container alongside the main application container in the same pod?

A) Ambassador pattern
B) Sidecar pattern
C) Adapter pattern
D) All of the above are multi-container pod patterns

### Q58
What is the minimum number of etcd members recommended for high availability?

A) 1
B) 2
C) 3
D) 5

### Q59
Which Kubernetes resource allows you to define CPU and memory limits for a namespace?

A) LimitRange
B) ResourceQuota
C) PodDisruptionBudget
D) PriorityClass

### Q60
What does "immutable infrastructure" mean?

A) Infrastructure that cannot be updated
B) Infrastructure that is never modified after deployment — changes require replacement
C) Infrastructure protected by encryption
D) Infrastructure managed by a single administrator

---

# Answer Key — Mock Exam 1

**Quick Score Reference:**
45/60 = 75% (Pass) | 48/60 = 80% | 54/60 = 90%

### Q1 — Answer: C
**kube-scheduler.** The scheduler watches for unassigned pods and selects the best node. A) controller-manager handles reconciliation, not scheduling. B) kubelet runs containers on a node, it does not choose the node. D) API server receives requests but does not make scheduling decisions.

### Q2 — Answer: C
**ClusterIP.** When no type is specified, Kubernetes creates a ClusterIP Service with an internal-only virtual IP. A) NodePort must be explicitly specified. B) LoadBalancer must be explicitly specified. D) ExternalName must be explicitly specified.

### Q3 — Answer: C
**Prometheus.** Prometheus is a CNCF graduated project for metrics collection. A) Istio is not a CNCF project. B) Docker is not a CNCF project (containerd is). D) Ansible is a Red Hat project, not CNCF.

### Q4 — Answer: D
**It depends on readiness probe configuration.** If readiness probes are configured, a pod in CrashLoopBackOff will fail readiness and be removed from endpoints — 4 pods serve traffic. Without readiness probes, Kubernetes may still route traffic to the failing pod intermittently. The key insight is that CrashLoopBackOff and traffic serving are controlled by different mechanisms.

### Q5 — Answer: B
**Resource limits.** cgroups (control groups) limit CPU, memory, and I/O usage. A) Process isolation (what a process can see) is provided by namespaces, not cgroups. C) File system encryption is handled by OS-level encryption. D) Network firewall rules are handled by iptables/nftables.

### Q6 — Answer: B
**Kustomize.** It is integrated into kubectl via `kubectl apply -k`. A) Helm is a separate tool, not built into kubectl. C) Jsonnet is a third-party templating language. D) Skaffold is a development workflow tool.

### Q7 — Answer: B
**How the kubelet communicates with container runtimes.** CRI is the interface between the kubelet and any compatible runtime (containerd, CRI-O). A) Container networking is CNI. C) Image storage in registries is OCI Distribution Spec. D) Pod scheduling is the scheduler's job.

### Q8 — Answer: C
**Treated as event streams, written to stdout/stderr.** Factor 11 (Logs) says apps should not manage log files — they write to stdout and let the platform handle collection. A) Writing to disk files violates Factor 11. B) Direct database storage couples the app to a specific storage backend. D) Sending to a monitoring API couples the app to a specific service.

### Q9 — Answer: D
**PersistentVolume.** PVs are cluster-scoped and not bound to any namespace. A) Pods are namespaced. B) Deployments are namespaced. C) Services are namespaced.

### Q10 — Answer: B
**DaemonSet.** It ensures exactly one pod runs on every node (or selected nodes). A) A Deployment with replicas equal to node count does not guarantee one per node and does not auto-adjust when nodes are added/removed. C) StatefulSet is for stateful apps, not per-node agents. D) Job runs to completion, not continuously.

### Q11 — Answer: B
**The pod is removed from Service endpoints.** It stops receiving traffic but continues running. A) That is what a liveness probe failure causes. C) The pod does not enter Failed state — it stays Running but unready. D) Readiness probes affect pod traffic, not node health.

### Q12 — Answer: C
**A Git repository.** GitOps defines the desired state in Git, and agents reconcile the cluster to match. A) The API server holds actual state, not the source of truth. B) A container registry holds images, not desired state definitions. D) The pipeline is the mechanism, not the source of truth.

### Q13 — Answer: B
**RoleBinding.** It binds a Role to a subject (user, group, or service account) within a namespace. A) ClusterRoleBinding grants permissions cluster-wide, not within a specific namespace. C) ServiceAccount is an identity, not a binding. D) NetworkPolicy controls network traffic, not RBAC.

### Q14 — Answer: B
**containerd is lighter.** It does not include Docker CLI, Docker daemon, Docker Compose, or other Docker-specific components. A) Both support OCI images — same format. C) containerd does not build images. D) Neither provides a web UI.

### Q15 — Answer: B
**An application decomposed into small, independently deployable services.** Each service has a single responsibility and communicates via APIs. A) That describes a monolith. C) That describes serverless/FaaS, which is a deployment model, not an architectural style. D) That describes a traditional VM deployment.

### Q16 — Answer: C
**30000-32767.** This is the default NodePort range. A) 80/443 are standard HTTP/HTTPS ports. B) 1024-65535 is the ephemeral port range. D) 8080-9090 are common application ports but not the NodePort range.

### Q17 — Answer: D
**kube-controller-manager.** It runs controllers that implement reconciliation loops (watch actual state, compare to desired state, take corrective action). A) API server serves the API but does not reconcile. B) etcd stores data but does not act on it. C) scheduler assigns pods to nodes but does not run general reconciliation loops.

### Q18 — Answer: B
**The maximum number of extra pods above the desired count.** With replicas=5 and maxSurge=2, up to 7 pods can exist during an update. A) That is maxUnavailable. C) There is no such parameter for pod start time in rolling update strategy. D) Revision history is controlled by revisionHistoryLimit.

### Q19 — Answer: C
**Jaeger.** A CNCF graduated project for distributed tracing. A) Prometheus is for metrics. B) Fluentd is for logs. D) CoreDNS is for DNS resolution.

### Q20 — Answer: C
**The container is NOT restarted.** With `restartPolicy: Never`, containers are never restarted regardless of exit code. The pod enters Failed state. A/B) These would happen with `Always` or `OnFailure` restart policies. D) Pods are not rescheduled — they are replaced by controllers if applicable.

### Q21 — Answer: B
**Manages HTTP/HTTPS routing from outside the cluster to internal Services.** Ingress defines routing rules (host-based, path-based) for external HTTP traffic. A) Storage is handled by PV/PVC. C) DNS is handled by CoreDNS. D) Secrets/certs management is handled by Secrets or cert-manager.

### Q22 — Answer: C
**Release.** A release is an instance of a chart installed in a cluster. You can have multiple releases of the same chart with different configurations. A) Repository stores charts. B) Template is a file within a chart. D) Values are configuration parameters.

### Q23 — Answer: B
**They share the network namespace but have separate file systems by default.** Each container has its own filesystem (from its image layers), but they share network (same IP, same ports) and can share volumes. A) They share the network namespace, not separate. C) File systems are separate by default unless volumes are shared. D) They can communicate via localhost.

### Q24 — Answer: B
**A Kubernetes-based platform for deploying serverless workloads with auto-scaling to zero.** Knative enables serverless on Kubernetes with event-driven autoscaling. A) Edge computing platforms include k3s, KubeEdge. C) Container runtimes are containerd, CRI-O. D) Monitoring is Prometheus, Grafana.

### Q25 — Answer: C
**Linkerd.** Linkerd is a CNCF graduated service mesh that uses a Rust-based micro-proxy (linkerd2-proxy). A) Istio uses Envoy (C++) and is not a CNCF project. B) Envoy is a proxy, not a full service mesh, and is written in C++. D) Consul is a HashiCorp product.

### Q26 — Answer: B
**Request storage resources.** A PVC is a user's request for storage. Kubernetes binds it to a PV that satisfies the request. A) Storage capacity on a node is not what PVCs define. C) Encryption is not a PVC function. D) Mounting host directories is a hostPath volume, not a PVC.

### Q27 — Answer: B
**ConfigMap.** Database connection strings are configuration data, not sensitive credentials. ConfigMaps are appropriate for non-sensitive config. A) Secrets are for sensitive data (passwords, tokens). If the connection string contains a password, use a Secret instead. C) Annotations are metadata on objects. D) Labels are for selection, not configuration storage.

### Q28 — Answer: C
**Sandbox.** Sandbox is the entry-level maturity stage for experimental, early-stage projects. A) Graduated is the highest maturity. B) Incubating is mid-level. D) Alpha is not a CNCF maturity level (it is a Kubernetes API versioning term).

### Q29 — Answer: B
**The number of pod replicas.** HPA scales horizontally — adds or removes pods. A) Adjusting CPU/memory per pod is Vertical Pod Autoscaler (VPA). C) Scaling nodes is the Cluster Autoscaler. D) Volume size is not managed by HPA.

### Q30 — Answer: C
**CoreDNS implements standard DNS protocol.** CoreDNS is the default DNS server in Kubernetes and implements the standard DNS protocol. A) mDNS is for local network discovery. B) LLMNR is a Windows protocol. D) gRPC is used for some internal Kubernetes communication but not DNS.

### Q31 — Answer: B
**Labels can be used in selectors; annotations cannot.** Labels are used by Services, Deployments, and other controllers to select target objects. Annotations store arbitrary metadata. A) Neither is encrypted. C) This is backwards. D) There are significant differences.

### Q32 — Answer: C
**Namespaces provide scope for names but NOT network isolation by default.** NetworkPolicies are needed for network isolation. A) Namespaces do NOT provide network isolation by default. B) Not all resources are namespaced (Nodes, PVs, ClusterRoles are cluster-scoped). D) There is no hard limit on namespace count.

### Q33 — Answer: B
**High-performance proxy for service mesh data planes.** Envoy is a CNCF graduated proxy used by Istio, AWS App Mesh, and others as their data plane. A) Orchestration is Kubernetes. C) Image building is Docker/Buildah/kaniko. D) Cluster provisioning is kubeadm/kops/Terraform.

### Q34 — Answer: C
**Job.** Jobs create pods that run to completion. Successful completion terminates the pod. A) Deployments run indefinitely. B) ReplicaSets maintain running pods. D) DaemonSets run per-node, not to completion.

### Q35 — Answer: B
**values.yaml.** This file contains default configuration values that can be overridden during installation. A) Chart.yaml contains chart metadata (name, version). C) templates/ contains manifest templates. D) kustomization.yaml is for Kustomize, not Helm.

### Q36 — Answer: C
**Scaling the number of nodes in the cluster.** When pods cannot be scheduled due to resource constraints, the Cluster Autoscaler adds nodes. A) Pod replica scaling is HPA. B) Pod CPU/memory scaling is VPA. D) Namespace scaling is not a thing.

### Q37 — Answer: C
**kubelet.** The kubelet runs on every node and ensures containers described in pod specs are running and healthy. A) Scheduler runs on control plane only. B) Controller manager runs on control plane only. D) API server runs on control plane only.

### Q38 — Answer: A
**Open Container Initiative.** OCI defines standards for container image formats, runtimes, and distribution.

### Q39 — Answer: B
**Not affected.** NetworkPolicies use pod selectors. Only pods matching the selector are subject to the policy. Unselected pods remain unrestricted. A) Only matching pods are affected. C) Unmatched pods retain full connectivity. D) Labels are never automatically applied.

### Q40 — Answer: C
**GitOps.** GitOps specifically uses Git as the source of truth with pull-based reconciliation. A) CI/CD is a broader practice that may not use Git as the source of truth for cluster state. B) IaC uses code to define infrastructure but does not require Git-based pull reconciliation. D) DevOps is a culture/practice, not a specific pattern.

### Q41 — Answer: C
**Delay liveness and readiness probes until startup completes.** Startup probes give slow-starting containers time to initialize without being killed by liveness probes. A) That is the readiness probe. B) That is the liveness probe. D) Image verification is not done by probes.

### Q42 — Answer: C
**InternalLB.** This is not a valid Kubernetes Service type. The valid types are ClusterIP, NodePort, LoadBalancer, and ExternalName.

### Q43 — Answer: B
**Rolls back a Deployment to a previous revision.** It reverts to the previous ReplicaSet. A) Deletion is `kubectl delete`. C) Pausing is `kubectl rollout pause`. D) Restarting all pods is `kubectl rollout restart`.

### Q44 — Answer: B
**Each service owns its own data store.** This is the "database per service" pattern, enabling independent deployment and scaling. A) Shared databases create tight coupling. C) In-memory only means data loss on restart. D) Most services need data.

### Q45 — Answer: C
**CronJob.** CronJobs run Jobs on a cron schedule. A) Deployments do not have timers. B) DaemonSets run continuously on all nodes. D) ReplicaSets maintain running pods.

### Q46 — Answer: B
**Providing network connectivity to pods, including IP address assignment.** CNI plugins configure networking for pods — assigning IPs, setting up routes, and implementing NetworkPolicies. A) Image building is not a CNI function. C) Storage management is CSI, not CNI. D) Authentication is handled by the API server.

### Q47 — Answer: B
**Running as an agent in the cluster that watches a Git repo and reconciles cluster state.** Argo CD runs in the cluster, monitors a Git repo, and ensures the cluster matches the desired state in Git. A) GitOps agents do not push cluster state to Git. C) Argo CD supplements kubectl, does not replace it. D) Manifests are stored in Git, not container registries.

### Q48 — Answer: C
**Delete.** The Delete reclaim policy causes the PV to be automatically deleted when the PVC is released. A) Retain keeps the PV for manual reclamation. B) Recycle is deprecated. D) Archive is not a valid reclaim policy.

### Q49 — Answer: B
**Both client and server authenticate each other using TLS certificates.** In mTLS, both sides present certificates — enabling identity verification and encrypted communication between services. A) Regular TLS is one-way (server only). C) mTLS is not about backup certificates. D) TLS termination is a different concept.

### Q50 — Answer: B
**`kubectl create deployment web --image=nginx`.** This creates a Deployment named "web" with the nginx image. A) `kubectl run` creates a pod, not a Deployment (in recent Kubernetes versions). C/D) `kubectl deploy` and `kubectl start` are not valid commands.

### Q51 — Answer: B
**Intercept requests after auth but before persistence, validating or mutating them.** Admission controllers can reject invalid requests or modify requests before they are stored in etcd. A) Authentication is handled earlier in the API request pipeline. C) Scheduling is the scheduler's job. D) DNS is CoreDNS.

### Q52 — Answer: C
**ReadWriteOnce (RWO).** RWO allows read-write access from a single node. A) ReadWriteMany allows multiple nodes. B) ReadOnlyMany allows read-only from multiple nodes. D) ReadWriteAll is not a valid access mode.

### Q53 — Answer: B
**A Deployment manages ReplicaSets, which manage Pods.** When you update a Deployment, it creates a new ReplicaSet and migrates pods. A) They are different resources with different purposes. C) The relationship is Deployment -> ReplicaSet, not the reverse. D) They are closely related.

### Q54 — Answer: B
**A CNCF project for unified telemetry collection.** OpenTelemetry provides vendor-neutral APIs, SDKs, and tools for collecting metrics, logs, and traces. A) Not a container runtime. C) Not a service mesh. D) Helm is the Kubernetes package manager.

### Q55 — Answer: C
**NoExecute.** NoExecute evicts existing pods that do not tolerate the taint AND prevents new pods from scheduling. A) NoSchedule only prevents new pods; existing pods are not affected. B) PreferNoSchedule is a soft preference. D) Evict is not a valid taint effect.

### Q56 — Answer: B
**Contain publicly readable data.** The kube-public namespace holds data accessible to all users, including unauthenticated ones (e.g., cluster-info ConfigMap for bootstrapping). A) Admin tools run in kube-system. C) Public-facing apps run in user namespaces. D) Images are stored in registries, not namespaces.

### Q57 — Answer: D
**All of the above.** Sidecar, Ambassador, and Adapter are all multi-container pod patterns. Sidecar adds helper functionality, Ambassador proxies network connections, Adapter transforms output.

### Q58 — Answer: C
**3.** etcd uses the Raft consensus algorithm, which requires a majority (quorum). 3 members tolerate 1 failure (quorum = 2). A) 1 member has no fault tolerance. B) 2 members cannot form a majority if one fails. D) 5 works but 3 is the minimum for HA.

### Q59 — Answer: B
**ResourceQuota.** It sets aggregate resource limits for an entire namespace (total CPU, memory, object counts). A) LimitRange sets per-pod or per-container defaults and limits, not namespace-wide totals. C) PodDisruptionBudget controls voluntary disruptions. D) PriorityClass defines scheduling priority.

### Q60 — Answer: B
**Never modified after deployment — changes require replacement.** Immutable infrastructure means you deploy new versions rather than patching existing ones. Containers exemplify this principle. A) "Cannot be updated" implies it is static forever — immutable infrastructure IS updated by replacement. C) Encryption is a separate concern. D) Single administrator is not related.

---

## Scoring Guide

| Score | Percentage | Assessment |
|---|---|---|
| 54-60 | 90-100% | Excellent — you are very well prepared |
| 48-53 | 80-88% | Strong — you will likely pass comfortably |
| 45-47 | 75-78% | Passing — but review your weak areas before the real exam |
| 38-44 | 63-73% | Close — focus study on domains where you made the most errors |
| Below 38 | Below 63% | Needs more preparation — revisit 01_Exam_Topics_Deep_Dive.md |

**Domain Analysis:** After scoring, categorize your wrong answers by domain. If more than half your mistakes are in one domain, dedicate extra study time there before taking Mock Exam 2.
