# KCNA Mock Exam 2

## Exam Simulation Instructions

- **Total Questions:** 60
- **Time Limit:** 90 minutes
- **Passing Score:** 75% (45 out of 60)
- **Difficulty:** Slightly harder than Mock Exam 1. If you pass this, you are ready for the real exam.
- **Rules:** No external resources. No searching. Simulate real exam conditions.

Set a 90-minute timer before starting. Answer ALL questions before checking the answer key at the bottom.

---

## Questions

### Q1
A pod has three containers. Container A runs the main application, Container B collects logs and forwards them to a central logging service, and Container C runs before A and B to initialize a configuration file. Which multi-container patterns are represented by Containers B and C respectively?

A) Ambassador and Init container
B) Adapter and Sidecar
C) Sidecar and Init container
D) Init container and Sidecar

### Q2
Which Kubernetes component is the ONLY component that directly communicates with etcd?

A) kubelet
B) kube-scheduler
C) kube-controller-manager
D) kube-apiserver

### Q3
A team deploys a StatefulSet named `mysql` with 3 replicas. What will the pod names be?

A) mysql-random1, mysql-random2, mysql-random3
B) mysql-0, mysql-1, mysql-2
C) mysql-a, mysql-b, mysql-c
D) mysql-1, mysql-2, mysql-3

### Q4
Which statement correctly describes the relationship between CRI, containerd, and runc?

A) CRI is a low-level runtime, containerd is a high-level runtime, runc is an interface
B) The kubelet uses CRI to communicate with containerd, which uses runc to create container processes
C) runc uses CRI to communicate with containerd
D) All three are interchangeable container runtimes

### Q5
A Kubernetes cluster has 3 nodes. A DaemonSet is deployed. Later, a 4th node is added. What happens?

A) Nothing — the DaemonSet only runs on nodes present at creation time
B) The DaemonSet automatically schedules a pod on the new node
C) An administrator must manually add the pod to the new node
D) The DaemonSet restarts all existing pods and redistributes them

### Q6
Which of the following is NOT a core principle of GitOps as defined by OpenGitOps?

A) Declarative desired state
B) Versioned and immutable state storage
C) Push-based deployment from CI pipelines
D) Continuously reconciled actual state

### Q7
What is the primary reason Docker was deprecated as a Kubernetes container runtime?

A) Docker images are incompatible with Kubernetes
B) Docker is too slow to run containers
C) Kubernetes had to maintain a shim (dockershim) because Docker does not implement CRI natively
D) Docker cannot run on Linux

### Q8
A Service of type LoadBalancer is created in a cluster running on-premises (bare metal) with no cloud provider integration. What happens?

A) The Service is created but remains in Pending state for the external IP indefinitely
B) Kubernetes automatically assigns a public IP
C) The cluster crashes
D) The Service is automatically converted to ClusterIP

### Q9
Which CNCF project is the default DNS server in Kubernetes?

A) Bind9
B) CoreDNS
C) PowerDNS
D) kube-dns

### Q10
A developer creates a ConfigMap and mounts it as a volume in a pod. The developer then updates the ConfigMap. What happens to the mounted data?

A) The mounted data is immediately updated in the running pod
B) The mounted data is eventually updated (after a brief delay) without restarting the pod
C) The pod must be restarted for the changes to take effect
D) The ConfigMap cannot be updated while a pod is using it

### Q11
In Kubernetes RBAC, a ClusterRole can be bound to a specific namespace using which object?

A) ClusterRoleBinding
B) RoleBinding
C) ServiceAccount
D) It cannot — ClusterRoles are always cluster-wide

### Q12
What is the function of the cloud-controller-manager?

A) Managing container runtimes on cloud VMs
B) Separating cloud-provider-specific logic from core Kubernetes, handling load balancers, node lifecycle, and routes
C) Providing a web dashboard for cloud-based clusters
D) Encrypting communication between the cluster and cloud APIs

### Q13
Which Helm component was removed in Helm 3 due to security concerns related to its elevated cluster privileges?

A) Helm CLI
B) Chart Museum
C) Tiller
D) Helm Hub

### Q14
A pod spec includes `resources: { requests: { cpu: "250m", memory: "128Mi" }, limits: { cpu: "500m", memory: "256Mi" } }`. What does `250m` CPU mean?

A) 250 megahertz of CPU
B) 250 millicores (0.25 of a CPU core)
C) 250 megabytes of CPU cache
D) 250 minutes of CPU time

### Q15
Which observability pillar shows the end-to-end path of a request as it flows through multiple microservices?

A) Metrics
B) Logs
C) Traces
D) Alerts

### Q16
What is the correct order of Kubernetes components involved when a new Deployment is created via kubectl?

A) kubectl -> kubelet -> scheduler -> API server -> etcd
B) kubectl -> API server -> etcd -> scheduler -> kubelet -> container runtime
C) kubectl -> scheduler -> API server -> kubelet -> etcd
D) kubectl -> etcd -> API server -> scheduler -> kubelet

### Q17
Which scaling mechanism adjusts the CPU and memory allocated to existing pods rather than changing the number of pods?

A) Horizontal Pod Autoscaler (HPA)
B) Vertical Pod Autoscaler (VPA)
C) Cluster Autoscaler
D) ReplicaSet scaling

### Q18
A PersistentVolume has the reclaim policy set to `Retain`. A user deletes the PersistentVolumeClaim. What happens to the PersistentVolume?

A) The PV is automatically deleted
B) The PV is wiped and made available for new claims
C) The PV remains with its data intact, requiring manual reclamation by an administrator
D) The PV is archived to object storage

### Q19
What is the CNCF Trail Map?

A) A debugging guide for Kubernetes cluster issues
B) A recommended path for cloud native adoption, from containerization to service meshes and beyond
C) A geographic map of CNCF member organizations
D) A CI/CD pipeline template

### Q20
Which Kubernetes object should you use to store a TLS certificate private key?

A) ConfigMap
B) Secret
C) Annotation
D) Label

### Q21
In a service mesh, what is the sidecar proxy pattern?

A) A separate pod running alongside the application pod
B) A proxy container injected into the same pod as the application container, intercepting all network traffic
C) A central proxy that all traffic passes through
D) A proxy running on the Kubernetes control plane

### Q22
What distinguishes a Kubernetes Namespace from a simple folder or label?

A) Namespaces encrypt all resources within them
B) Namespaces provide a scope for names, resource quotas, and RBAC policies
C) Namespaces are physical partitions of the cluster hardware
D) Namespaces are just labels with no functional impact

### Q23
Which container runtime is designed specifically for Kubernetes and is the default in Red Hat OpenShift?

A) containerd
B) Docker
C) CRI-O
D) runc

### Q24
A Deployment with 4 replicas uses the RollingUpdate strategy with `maxUnavailable: 0` and `maxSurge: 1`. During an update, what is guaranteed?

A) All 4 old pods are terminated before new pods start
B) At least 4 pods are always available, with a 5th pod running during the transition
C) Only 3 pods are available during the transition
D) The update happens instantly

### Q25
Which of these correctly describes Flux in the GitOps ecosystem?

A) A CI pipeline tool for building container images
B) A CNCF graduated GitOps toolkit that watches Git repositories and reconciles cluster state
C) A container registry for storing Helm charts
D) A service mesh for traffic management

### Q26
What is the key benefit of using declarative configuration over imperative commands in Kubernetes?

A) Declarative configuration runs faster
B) Declarative configuration can be version-controlled, reviewed, and applied repeatedly to achieve the same result
C) Imperative commands are deprecated in Kubernetes
D) Declarative configuration uses less memory

### Q27
Which Kubernetes feature allows a pod to run on a tainted node?

A) Node affinity
B) Node selector
C) Toleration
D) Priority class

### Q28
A CronJob is configured with schedule `0 */6 * * *`. When does it run?

A) Every 6 minutes
B) Every 6 hours at minute 0 (00:00, 06:00, 12:00, 18:00)
C) Every 6 days
D) On the 6th of every month

### Q29
Which cloud native pattern means that servers or containers are never patched in place but are replaced entirely?

A) Continuous Integration
B) Immutable Infrastructure
C) Blue-Green Deployment
D) Canary Release

### Q30
What does the Kubernetes Metrics Server provide?

A) Long-term metric storage and visualization
B) Real-time resource usage metrics (CPU, memory) from kubelets for use by HPA and kubectl top
C) Application-level metrics and distributed tracing
D) Log aggregation across all pods

### Q31
A Service uses the selector `app: frontend`. Which pods receive traffic from this Service?

A) All pods in the cluster
B) Only pods with the label `app: frontend`
C) Pods in the same namespace with any label
D) Pods on the same node as the Service

### Q32
What is a Helm chart repository?

A) A Git repository containing Kubernetes manifests
B) A server that hosts packaged Helm charts for download and installation
C) A container registry for storing images
D) A Kubernetes namespace for Helm releases

### Q33
Which CNCF graduated project is a high-performance proxy commonly used as the data plane in service meshes?

A) Linkerd
B) Envoy
C) HAProxy
D) Traefik

### Q34
In Kubernetes, what is an init container?

A) A container that initializes the Kubernetes cluster
B) A container that runs before the main containers in a pod and must complete successfully before they start
C) The first container listed in a pod spec
D) A container that monitors the health of other containers

### Q35
Which Kubernetes API group does a Deployment belong to?

A) v1
B) apps/v1
C) batch/v1
D) networking.k8s.io/v1

### Q36
What is the primary security concern with Kubernetes Secrets in their default configuration?

A) Secrets are transmitted over unencrypted connections
B) Secrets are stored as base64-encoded data in etcd, which is encoding, not encryption
C) Secrets can only be accessed by cluster administrators
D) Secrets expire after 24 hours

### Q37
Which tool would you use to manage different Kubernetes configurations for dev, staging, and production environments using overlays without templates?

A) Helm
B) Kustomize
C) Terraform
D) Ansible

### Q38
A pod has a liveness probe configured as an HTTP GET to path /health on port 8080. The application starts returning HTTP 500 on that endpoint. What happens?

A) The pod is removed from Service endpoints
B) The kubelet kills the container and restarts it according to the restart policy
C) The scheduler moves the pod to a different node
D) Nothing — liveness probes only check TCP connectivity

### Q39
What is the purpose of a StorageClass in Kubernetes?

A) To define pod scheduling priorities
B) To classify nodes by their storage capabilities
C) To enable dynamic provisioning of PersistentVolumes and define storage parameters
D) To encrypt data stored in volumes

### Q40
Which Kubernetes resource defines ingress and egress network rules for pods based on label selectors?

A) Service
B) Ingress
C) NetworkPolicy
D) SecurityContext

### Q41
In the context of the 12-Factor App, what does "treat backing services as attached resources" mean?

A) All services must run on the same server
B) Databases, caches, and message queues should be swappable via configuration without code changes
C) Applications should directly manage database schemas
D) Backing services must be containerized

### Q42
What is the minimum percentage score required to pass the KCNA exam?

A) 66%
B) 70%
C) 75%
D) 80%

### Q43
A Kubernetes cluster uses Calico as its CNI plugin. What capability does this provide over using Flannel?

A) Faster container startup
B) Support for NetworkPolicy enforcement
C) Better container image caching
D) Automatic TLS encryption

### Q44
Which type of Kubernetes probe checks if a container is ready to accept traffic but does NOT cause a restart on failure?

A) Liveness probe
B) Readiness probe
C) Startup probe
D) Traffic probe

### Q45
What is the relationship between a Kubernetes Service and Endpoints?

A) Services replace Endpoints in newer Kubernetes versions
B) Endpoints are automatically created to track the IP addresses of pods selected by a Service
C) Endpoints must be manually created for each Service
D) Services and Endpoints are unrelated

### Q46
A developer specifies `imagePullPolicy: Always` in a pod spec. What is the effect?

A) The image is cached and never re-pulled
B) The container runtime always pulls the image from the registry, even if it exists locally
C) The image is pulled only if it does not exist locally
D) The image is pulled only during cluster upgrades

### Q47
Which CNCF project provides a standard for container image storage and distribution (registries)?

A) Docker Hub
B) Harbor
C) Quay
D) Amazon ECR

### Q48
What is the function of a PodDisruptionBudget (PDB)?

A) Setting CPU and memory limits for pods
B) Ensuring a minimum number of pods remain available during voluntary disruptions like node drains
C) Preventing pods from crashing
D) Limiting the number of pods per namespace

### Q49
In the Raft consensus algorithm used by etcd, what is a "quorum"?

A) A backup copy of all data
B) A majority of cluster members that must agree for operations to succeed
C) A single designated leader node
D) The encryption key for cluster data

### Q50
Which Kubernetes workload resource would you choose for a database that needs stable storage and predictable network identities?

A) Deployment
B) DaemonSet
C) StatefulSet
D) Job

### Q51
What does "scale to zero" mean in the context of serverless platforms like Knative?

A) Deleting all cluster nodes
B) Reducing the number of running instances to zero when there is no traffic, consuming no compute resources
C) Removing all Kubernetes namespaces
D) Disabling autoscaling

### Q52
A ClusterRoleBinding grants a ClusterRole to a service account. What is the scope of the permissions?

A) Limited to the service account's namespace
B) Cluster-wide across all namespaces
C) Limited to the kube-system namespace
D) Only for read operations

### Q53
Which statement about Kubernetes labels is FALSE?

A) Labels are key-value pairs attached to objects
B) Labels are used by Services to select pods
C) Labels are stored encrypted in etcd
D) Labels can be added, modified, or removed at any time

### Q54
What does the acronym CNI stand for in the Kubernetes ecosystem?

A) Container Network Interface
B) Cloud Native Infrastructure
C) Container Namespace Isolation
D) Cluster Node Integration

### Q55
A developer creates a Service with `clusterIP: None`. What type of Service is this?

A) NodePort Service
B) Headless Service
C) LoadBalancer Service
D) ExternalName Service

### Q56
Which cloud native pattern deploys a new version of an application alongside the old version, directing a small percentage of traffic to the new version for testing?

A) Blue-green deployment
B) Canary deployment
C) Rolling update
D) Recreate deployment

### Q57
In Helm, what command would install a chart named `bitnami/postgresql` with the release name `my-db`?

A) `helm deploy my-db bitnami/postgresql`
B) `helm install my-db bitnami/postgresql`
C) `helm create my-db bitnami/postgresql`
D) `helm run my-db bitnami/postgresql`

### Q58
What does the Kubernetes API server do when it receives a request to create a pod?

A) It directly starts the container on a node
B) It authenticates the request, authorizes it, runs admission controllers, and stores the pod object in etcd
C) It sends the request directly to the kubelet
D) It forwards the request to the scheduler immediately

### Q59
Which of the following is a valid use case for pod anti-affinity?

A) Ensuring all replicas of a Deployment run on the same node for performance
B) Spreading replicas of a Deployment across different nodes for high availability
C) Preventing any pods from running on specific nodes
D) Scheduling pods only during off-peak hours

### Q60
What is the difference between Continuous Delivery and Continuous Deployment?

A) They are the same thing
B) Continuous Delivery deploys to staging automatically; Continuous Deployment includes automated production deployment
C) Continuous Delivery requires manual approval before production; Continuous Deployment automatically deploys every passing change to production
D) Continuous Delivery is for containers; Continuous Deployment is for VMs

---

# Answer Key — Mock Exam 2

**Quick Score Reference:**
45/60 = 75% (Pass) | 48/60 = 80% | 54/60 = 90%

### Q1 — Answer: C
**Sidecar and Init container.** Container B (log collector running alongside the main app) is a sidecar pattern. Container C (runs before others to set up configuration) is an init container. A) Ambassador proxies connections — that is not what a log collector does. B) Adapter transforms output format — close, but a log forwarder is the classic sidecar example. D) The order is reversed.

### Q2 — Answer: D
**kube-apiserver.** The API server is the sole component that reads from and writes to etcd. All other components interact with etcd indirectly through the API server. A) kubelet communicates with the API server, not etcd. B) kube-scheduler queries the API server for unscheduled pods. C) kube-controller-manager watches the API server for state changes.

### Q3 — Answer: B
**mysql-0, mysql-1, mysql-2.** StatefulSets use ordinal indices starting from 0. Pod names are `<statefulset-name>-<ordinal>`. A) StatefulSets do not use random suffixes — that is Deployments/ReplicaSets. C) Letters are not used. D) Ordinals start at 0, not 1.

### Q4 — Answer: B
**The kubelet uses CRI to communicate with containerd, which uses runc to create container processes.** This is the correct runtime stack: kubelet -> CRI -> containerd (high-level) -> runc (low-level OCI runtime). A) The layers are scrambled. C) runc does not use CRI. D) They operate at different layers and are not interchangeable.

### Q5 — Answer: B
**The DaemonSet automatically schedules a pod on the new node.** DaemonSets watch for new nodes and ensure a pod runs on each one. A) DaemonSets are dynamic — they respond to node additions and removals. C) No manual intervention is needed. D) Existing pods are not restarted.

### Q6 — Answer: C
**Push-based deployment from CI pipelines.** GitOps uses a pull-based model where agents in the cluster pull desired state from Git. Push-based CI/CD is the traditional model, not GitOps. A) Declarative state is a core principle. B) Versioned/immutable storage is a core principle. D) Continuous reconciliation is a core principle.

### Q7 — Answer: C
**Kubernetes had to maintain dockershim because Docker does not implement CRI.** Docker predated CRI and required a compatibility shim. Maintaining dockershim was an engineering burden. Removing it pushed users to CRI-native runtimes (containerd, CRI-O). A) Docker images are OCI-compliant and still work. B) Performance was not the issue. D) Docker runs on Linux.

### Q8 — Answer: A
**The Service remains in Pending state for the external IP.** Without a cloud provider or a bare-metal LB solution (like MetalLB), no external IP can be assigned. The Service works as a NodePort underneath, but the LoadBalancer external IP stays Pending. B) Kubernetes cannot assign public IPs without a provider. C) The cluster does not crash. D) It is not auto-converted.

### Q9 — Answer: B
**CoreDNS.** It replaced kube-dns as the default DNS server in Kubernetes (starting from 1.13). A) Bind9 is a general-purpose DNS server, not the Kubernetes default. C) PowerDNS is not used in Kubernetes. D) kube-dns was the predecessor, now replaced by CoreDNS.

### Q10 — Answer: B
**The mounted data is eventually updated without restarting the pod.** Kubernetes periodically syncs ConfigMap volumes (typically within a minute). The update is not instant. A) It is not immediate — there is a propagation delay. C) Restart is not required for volume-mounted ConfigMaps. D) ConfigMaps can be updated while pods are using them. Note: ConfigMaps consumed as environment variables DO require a pod restart.

### Q11 — Answer: B
**RoleBinding.** You can use a RoleBinding to bind a ClusterRole to a specific namespace, limiting its scope. A) ClusterRoleBinding applies the ClusterRole cluster-wide. C) ServiceAccount is an identity, not a binding. D) This is incorrect — ClusterRoles CAN be scoped to a namespace via RoleBinding.

### Q12 — Answer: B
**Separating cloud-provider-specific logic from core Kubernetes.** It handles cloud-specific tasks: provisioning load balancers, managing node lifecycle (detecting when cloud VMs are terminated), configuring routes. A) Container runtime management is the kubelet's job. C) Web dashboards are separate projects. D) API encryption is handled by TLS configuration.

### Q13 — Answer: C
**Tiller.** It ran in the cluster with broad permissions, creating a security risk. Helm 3 removed it entirely. A) Helm CLI is the client tool and still exists. B) Chart Museum is a chart hosting solution, not a Helm component. D) Helm Hub was renamed to Artifact Hub.

### Q14 — Answer: B
**250 millicores (0.25 of a CPU core).** In Kubernetes, `1000m` = 1 CPU core. `250m` = 25% of a core. A) CPU is not measured in megahertz in Kubernetes. C) CPU cache is not a Kubernetes resource concept. D) CPU time is not how resource requests work.

### Q15 — Answer: C
**Traces.** Distributed tracing follows a request across service boundaries, showing latency, dependencies, and bottlenecks. Tools: Jaeger, Zipkin. A) Metrics are numerical measurements over time. B) Logs are discrete event records. D) Alerts are notifications triggered by conditions, not an observability pillar.

### Q16 — Answer: B
**kubectl -> API server -> etcd -> scheduler -> kubelet -> container runtime.** kubectl sends the request to the API server. The API server validates and stores it in etcd. The scheduler watches for unassigned pods and assigns a node. The kubelet on that node pulls the image and starts containers via the runtime. All other options have the order wrong.

### Q17 — Answer: B
**Vertical Pod Autoscaler (VPA).** VPA adjusts resource requests and limits for containers. A) HPA adjusts replica count. C) Cluster Autoscaler adjusts node count. D) ReplicaSet scaling changes replica count.

### Q18 — Answer: C
**The PV remains with data intact, requiring manual reclamation.** Retain means the PV is not automatically deleted or recycled. An admin must manually clean up the data and either delete or make the PV available again. A) Automatic deletion is the Delete policy. B) Automatic wiping was the Recycle policy (deprecated). D) Archival is not a Kubernetes feature.

### Q19 — Answer: B
**A recommended path for cloud native adoption.** The Trail Map guides organizations from containerization through CI/CD, orchestration, observability, service mesh, and beyond. A) Debugging guides are separate. C) It is not geographic. D) It is not a pipeline template.

### Q20 — Answer: B
**Secret.** TLS private keys are sensitive data and should be stored as Secrets (specifically `kubernetes.io/tls` type). A) ConfigMaps are for non-sensitive data. C) Annotations are metadata, not secure storage. D) Labels are for selection, not data storage.

### Q21 — Answer: B
**A proxy container injected into the same pod as the application container.** The sidecar proxy intercepts all inbound and outbound traffic for the application container. A) It is in the SAME pod, not a separate pod. C) A central proxy is a different architecture (API gateway). D) Service mesh proxies run in application pods, not on the control plane.

### Q22 — Answer: B
**Namespaces provide scope for names, resource quotas, and RBAC policies.** They are organizational boundaries with functional impact — resource names must be unique within a namespace, quotas can be applied per namespace, and RBAC policies can target specific namespaces. A) Namespaces do not encrypt resources. C) They are logical, not physical partitions. D) They have significant functional impact.

### Q23 — Answer: C
**CRI-O.** Built specifically for Kubernetes, CRI-O implements CRI directly and is the default runtime in OpenShift. A) containerd is more widely used overall but is not OpenShift's default. B) Docker's dockershim was removed. D) runc is a low-level OCI runtime, not a complete Kubernetes runtime.

### Q24 — Answer: B
**At least 4 pods are always available, with a 5th pod during transition.** With `maxUnavailable: 0`, no pods can be removed before new ones are ready. With `maxSurge: 1`, one extra pod is created first. So during the update: 4 old + 1 new = 5 pods, then an old pod is removed. A) Recreate strategy terminates all old first, not RollingUpdate with maxUnavailable=0. C) maxUnavailable=0 means all 4 must remain available. D) Rolling updates are gradual by design.

### Q25 — Answer: B
**A CNCF graduated GitOps toolkit.** Flux watches Git repos and reconciles cluster state automatically. A) Flux does not build images. C) Flux is not a registry. D) Flux is not a service mesh.

### Q26 — Answer: B
**Version-controlled, reviewable, and idempotent.** Declarative manifests can be stored in Git, code-reviewed, and applied multiple times to achieve the same state (idempotency). A) Execution speed is not the primary benefit. C) Imperative commands are not deprecated — they are just less manageable at scale. D) Memory usage is not the differentiator.

### Q27 — Answer: C
**Toleration.** Tolerations allow pods to be scheduled on nodes with matching taints. A) Node affinity matches labels, not taints. B) Node selectors match labels, not taints. D) Priority classes affect scheduling priority, not taint tolerance.

### Q28 — Answer: B
**Every 6 hours at minute 0.** Cron format: `minute hour day-of-month month day-of-week`. `0 */6 * * *` = minute 0, every 6th hour = 00:00, 06:00, 12:00, 18:00. A) Every 6 minutes would be `*/6 * * * *`. C) Every 6 days would be `0 0 */6 * *`. D) The 6th of every month would be `0 0 6 * *`.

### Q29 — Answer: B
**Immutable Infrastructure.** Servers and containers are never modified after deployment. Changes are made by deploying new versions and destroying old ones. A) CI is about integrating and testing code. C) Blue-green is a specific deployment strategy. D) Canary is a gradual rollout strategy.

### Q30 — Answer: B
**Real-time resource usage metrics from kubelets for HPA and kubectl top.** The Metrics Server collects CPU and memory usage from kubelets via the Summary API and exposes them via the Metrics API. A) Prometheus provides long-term storage. C) Application metrics require additional instrumentation. D) Log aggregation is Fluentd/Fluent Bit.

### Q31 — Answer: B
**Only pods with the label `app: frontend`.** Services use label selectors to identify their target pods. Only matching pods are added to the Service's Endpoints. A) Not all pods — only those matching the selector. C) The selector specifies exact labels, not any label. D) Services are not node-bound.

### Q32 — Answer: B
**A server that hosts packaged Helm charts.** Chart repositories serve chart archives that can be searched, downloaded, and installed via Helm. A) A Git repo with manifests is a Kustomize or GitOps pattern. C) Container registries store images (though OCI registries can also host Helm charts). D) Helm releases are tracked as Secrets/ConfigMaps in the cluster, not in a namespace.

### Q33 — Answer: B
**Envoy.** A CNCF graduated high-performance L4/L7 proxy used as the data plane by Istio, AWS App Mesh, and others. A) Linkerd is a full service mesh (control + data plane). C) HAProxy is not a CNCF project. D) Traefik is not a CNCF graduated project.

### Q34 — Answer: B
**A container that runs before main containers and must complete successfully.** Init containers handle setup tasks (configuration, data migration, waiting for dependencies). If an init container fails, the pod does not start. A) Cluster initialization is kubeadm's job. C) Order in the spec does not define init containers — they have a separate `initContainers` section. D) Health monitoring is done by probes.

### Q35 — Answer: B
**apps/v1.** Deployments, ReplicaSets, StatefulSets, and DaemonSets belong to the apps API group. A) v1 (core) includes Pods, Services, ConfigMaps, Secrets. C) batch/v1 includes Jobs and CronJobs. D) networking.k8s.io/v1 includes NetworkPolicies and Ingress.

### Q36 — Answer: B
**Base64-encoded, not encrypted.** Anyone with API access can decode Secrets. Encryption at rest requires explicit EncryptionConfiguration. A) Secrets are transmitted over TLS-encrypted API server connections. C) Any user/SA with appropriate RBAC can access Secrets. D) Secrets do not expire.

### Q37 — Answer: B
**Kustomize.** It uses bases and overlays to manage environment-specific configurations without templates. A) Helm uses templates, not overlays. C) Terraform manages infrastructure, not Kubernetes manifests typically. D) Ansible is a configuration management tool.

### Q38 — Answer: B
**The kubelet kills the container and restarts it.** A liveness probe failure (HTTP 500 is not a success response) triggers a container restart. A) Removing from Service endpoints is what readiness probe failure does. C) The scheduler does not move running pods. D) HTTP GET liveness probes check the response code — 500 is a failure.

### Q39 — Answer: C
**Enable dynamic provisioning of PersistentVolumes.** StorageClasses define provisioners and parameters. When a PVC references a StorageClass, the PV is created automatically. A) Scheduling priorities are PriorityClasses. B) Node classification is done via labels. D) Encryption is configured separately.

### Q40 — Answer: C
**NetworkPolicy.** It uses pod selectors to define allowed ingress and egress traffic rules. A) Services route traffic but do not define network restrictions. B) Ingress handles external HTTP routing. D) SecurityContext defines pod/container security settings, not network rules.

### Q41 — Answer: B
**Databases, caches, and queues should be swappable via configuration.** Factor 4 says backing services should be treated as attached resources that can be changed by configuration alone (e.g., swap a local PostgreSQL for Amazon RDS without code changes). A) Co-locating services defeats the purpose. C) Direct schema management creates tight coupling. D) Containerization is a separate concern.

### Q42 — Answer: C
**75%.** The passing score for KCNA is 75% (approximately 45 out of 60 questions). A) 66% is the passing score for CKA/CKAD/CKS. B) 70% is not used by any CNCF certification. D) 80% is not a KCNA passing threshold.

### Q43 — Answer: B
**Support for NetworkPolicy enforcement.** Calico implements the Kubernetes NetworkPolicy API. Flannel is a simple overlay network that does not support NetworkPolicies. A) Container startup speed is not affected by CNI choice. C) Image caching is unrelated to CNI. D) TLS encryption is a service mesh feature, not a CNI feature.

### Q44 — Answer: B
**Readiness probe.** When a readiness probe fails, the pod is removed from Service endpoints (stops receiving traffic) but is NOT restarted. A) Liveness probe failure causes a restart. C) Startup probe failure eventually causes a restart (and delays other probes). D) "Traffic probe" is not a real Kubernetes probe type.

### Q45 — Answer: B
**Endpoints are automatically created to track pod IPs.** When you create a Service with a selector, Kubernetes creates an Endpoints object that lists the IP addresses of all matching pods. When pods are added or removed, Endpoints are updated. A) Endpoints still exist (EndpointSlices are the newer alternative). C) They are created automatically, not manually. D) They are directly related.

### Q46 — Answer: B
**Always pulls the image from the registry.** Even if the image exists locally, the runtime will pull it to check for updates. A) That is the `IfNotPresent` policy. C) That is also `IfNotPresent`. D) Image pulls are per-pod creation, not tied to upgrades.

### Q47 — Answer: B
**Harbor.** Harbor is a CNCF graduated project for container image registry with security features (vulnerability scanning, content signing, RBAC). A) Docker Hub is a commercial service, not a CNCF project. C) Quay is a Red Hat product. D) Amazon ECR is an AWS service.

### Q48 — Answer: B
**Ensuring minimum pod availability during voluntary disruptions.** PDBs define `minAvailable` or `maxUnavailable` to prevent too many pods from being down during maintenance operations like node drains. A) Resource limits are set in pod specs. C) PDBs do not prevent crashes — they control disruption budget. D) Namespace pod limits are set by ResourceQuota.

### Q49 — Answer: B
**A majority of cluster members that must agree.** In a 3-member etcd cluster, quorum = 2 (can tolerate 1 failure). In a 5-member cluster, quorum = 3 (can tolerate 2 failures). A) Backup copies are snapshots. C) A leader is elected through Raft, but quorum refers to the majority requirement. D) Encryption keys are unrelated.

### Q50 — Answer: C
**StatefulSet.** Provides stable persistent storage (per-pod PVCs), stable network identities (pod-0, pod-1), and ordered operations — exactly what databases need. A) Deployments do not provide stable storage or identifiers. B) DaemonSets run per-node, not for databases. D) Jobs run to completion.

### Q51 — Answer: B
**Reducing running instances to zero when there is no traffic.** Scale to zero means no pods run when idle, saving resources and cost. When traffic arrives, pods are created on demand. A) Deleting nodes is not scale to zero. C) Namespace removal is not related. D) Disabling autoscaling is the opposite.

### Q52 — Answer: B
**Cluster-wide across all namespaces.** A ClusterRoleBinding grants the ClusterRole's permissions across the entire cluster, not limited to any namespace. A) Namespace-scoped binding would require a RoleBinding. C) It is not limited to kube-system. D) ClusterRoles can include write operations.

### Q53 — Answer: C
**Labels are stored encrypted in etcd — FALSE.** Labels are stored in etcd but are NOT encrypted by default (just like all other data in etcd). A) True — labels are key-value pairs. B) True — Services use selectors on labels. D) True — labels can be modified at any time.

### Q54 — Answer: A
**Container Network Interface.** CNI defines how network plugins provide connectivity to containers in orchestration systems like Kubernetes. B) Cloud Native Infrastructure is not what CNI stands for. C) Not Container Namespace Isolation. D) Not Cluster Node Integration.

### Q55 — Answer: B
**Headless Service.** Setting `clusterIP: None` creates a headless Service that does not allocate a virtual IP. DNS returns the individual pod IPs instead, useful for service discovery with StatefulSets. A) NodePort allocates a ClusterIP plus a node port. C) LoadBalancer allocates a ClusterIP plus external IP. D) ExternalName maps to a CNAME record.

### Q56 — Answer: B
**Canary deployment.** A small percentage of traffic goes to the new version while the majority stays on the old version. If the canary performs well, traffic is gradually shifted. A) Blue-green deploys two full environments and switches all traffic at once. C) Rolling updates gradually replace pods but all serve traffic equally. D) Recreate terminates all old pods before starting new ones.

### Q57 — Answer: B
**`helm install my-db bitnami/postgresql`.** The syntax is `helm install <release-name> <chart>`. A) `helm deploy` is not a valid command. C) `helm create` creates a new chart template directory. D) `helm run` is not a valid command.

### Q58 — Answer: B
**Authenticates, authorizes, runs admission controllers, and stores in etcd.** The API server's request pipeline is: authentication -> authorization -> admission control -> validation -> persistence to etcd. A) The API server does not start containers — the kubelet does. C) The request goes to etcd first, not directly to the kubelet. D) The scheduler watches etcd (via the API server) for unassigned pods — the API server does not forward to the scheduler.

### Q59 — Answer: B
**Spreading replicas across nodes for high availability.** Pod anti-affinity says "do not schedule this pod on the same node as another pod with a matching label." This spreads replicas across nodes. A) Co-location is pod affinity, not anti-affinity. C) Preventing pods on specific nodes is done via taints or node affinity with NotIn. D) Time-based scheduling is not a Kubernetes feature.

### Q60 — Answer: C
**Continuous Delivery requires manual approval; Continuous Deployment is fully automated to production.** In Continuous Delivery, the pipeline CAN deploy to production but waits for human approval. In Continuous Deployment, every change that passes tests goes to production automatically. A) They are distinct concepts. B) Both deploy to staging automatically — the difference is the production gate. D) Neither is specific to containers or VMs.

---

## Scoring Guide

| Score | Percentage | Assessment |
|---|---|---|
| 54-60 | 90-100% | Excellent — you are ready to take the exam with confidence |
| 48-53 | 80-88% | Strong — you will likely pass. Review any mistakes for edge cases. |
| 45-47 | 75-78% | Passing — review weak areas. Consider retaking Mock Exam 1 as a refresher. |
| 38-44 | 63-73% | Close — dedicate focused study to your weakest domain before scheduling the exam |
| Below 38 | Below 63% | Needs more preparation — revisit 01_Exam_Topics_Deep_Dive.md and 07_Common_Mistakes.md |

**Domain Analysis:** After scoring, categorize your wrong answers by domain. Compare your performance against Mock Exam 1 — you should see improvement in areas you studied. If a domain is still weak, do targeted review before exam day.

**Note on difficulty:** This mock exam is intentionally harder than Mock Exam 1 and likely harder than the real exam. If you score 75%+ here, you are well-prepared.
