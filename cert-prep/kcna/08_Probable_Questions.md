# KCNA Probable Exam Questions

55 questions sourced from recent candidate reports, practice exam platforms, exam experience blogs, GitHub repositories, and community forums. Each includes a source citation, confidence level, and detailed explanation.

> **Disclaimer:** These are reported/probable questions, not guaranteed to appear. The KCNA exam draws from a question bank of 60 MCQs (90 minutes, 75% to pass), so exact questions vary between sittings. Focus on the patterns, not memorizing specific questions.
>
> **Confidence levels:**
> - **Verbatim** — exact question text from practice platforms or candidate reports with high fidelity
> - **Paraphrased** — question described by candidates or found on practice sites with enough detail to reconstruct
> - **Inferred** — question type consistently mentioned across multiple sources without specific wording

---

## Domain 1: Kubernetes Fundamentals (46%)

### Question 1: Smallest Deployable Unit
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [VMExam KCNA Sample Questions](https://www.vmexam.com/linux-foundation/linux-foundation-kcna-certification-exam-sample-questions), [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

What is the smallest deployable unit of computing that you can create and manage in Kubernetes?

A) Container
B) Deployment
C) Pod
D) Image

<details>
<summary>Answer</summary>

**Correct Answer: C)**
A Pod is the smallest deployable unit in Kubernetes. It represents a single instance of a running process and can contain one or more containers that share storage and networking. Containers (A) run inside Pods but are not standalone deployable units in Kubernetes. Deployments (B) manage Pods but are a higher-level abstraction. Images (D) are templates used to create containers, not deployable units themselves.
</details>

---

### Question 2: Control Plane Component — kube-proxy
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

Which of the following is NOT part of the Kubernetes Control Plane?

A) etcd
B) kube-API server
C) kube-scheduler
D) kube-proxy

<details>
<summary>Answer</summary>

**Correct Answer: D)**
kube-proxy runs on every worker node, not on the control plane. It maintains network rules that allow communication to Pods from inside or outside the cluster. The control plane components are: kube-apiserver (B), etcd (A), kube-scheduler (C), kube-controller-manager, and cloud-controller-manager.
</details>

---

### Question 3: Worker Node Agent
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

Which agent runs on each worker node in a Kubernetes cluster?

A) etcd
B) kube-API server
C) kube-proxy
D) kubelet

<details>
<summary>Answer</summary>

**Correct Answer: D)**
The kubelet is the primary node agent that runs on each worker node. It ensures that containers described in PodSpecs are running and healthy. etcd (A) and kube-API server (B) are control plane components. kube-proxy (C) also runs on nodes but is a network proxy, not the primary node agent.
</details>

---

### Question 4: Scheduling Pods
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

Which control plane component is responsible for scheduling Pods to nodes?

A) kubelet
B) kube-controller-manager
C) kube-scheduler
D) kube-proxy

<details>
<summary>Answer</summary>

**Correct Answer: C)**
The kube-scheduler watches for newly created Pods that have no node assigned and selects a node for them to run on based on resource requirements, constraints, and other factors. kubelet (A) runs on worker nodes. kube-controller-manager (B) runs controllers that regulate the state of the cluster. kube-proxy (D) maintains network rules on nodes.
</details>

---

### Question 5: Listing API Resources
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [Exams4Sure KCNA Practice Questions](https://www.exams4sure.com/kcna-practice-questions.html), [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

Which command will list the resource types that exist within a Kubernetes cluster?

A) kubectl api-resources
B) kubectl get namespaces
C) kubectl api-versions
D) curl https://kubectrl/namespaces

<details>
<summary>Answer</summary>

**Correct Answer: A)**
`kubectl api-resources` prints the supported API resources on the server, showing their names, short names, API group, whether they are namespaced, and their kind. `kubectl get namespaces` (B) lists namespaces only. `kubectl api-versions` (C) lists available API versions, not resource types. Option D is not a valid kubectl command.
</details>

---

### Question 6: Headless Service
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [Exams4Sure KCNA Practice Questions](https://www.exams4sure.com/kcna-practice-questions.html)

What is a Kubernetes Service with no cluster IP address called?

A) Headless Service
B) Nodeless Service
C) IPLess Service
D) Specless Service

<details>
<summary>Answer</summary>

**Correct Answer: A)**
A Headless Service is created by setting `.spec.clusterIP: None`. It does not allocate a cluster IP and instead returns the IP addresses of the associated Pods directly via DNS. This is useful for stateful workloads and custom service discovery. The other options (B, C, D) are not real Kubernetes concepts.
</details>

---

### Question 7: Creating a Headless Service
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [Exams4Sure KCNA Practice Questions](https://www.exams4sure.com/kcna-practice-questions.html)

How do you create a Headless Service in Kubernetes?

A) By specifying `.spec.clusterIP: headless`
B) By specifying `.spec.clusterIP: None`
C) By specifying `.spec.clusterIP: 0.0.0.0`
D) By specifying `.spec.clusterIP: localhost`

<details>
<summary>Answer</summary>

**Correct Answer: B)**
To create a Headless Service, you set `.spec.clusterIP` to `None` in the Service manifest. This tells Kubernetes not to allocate a cluster IP. Instead, DNS queries return the Pod IPs directly. The other options are invalid values for the clusterIP field.
</details>

---

### Question 8: StatefulSet Required Service
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

Which type of Service does a StatefulSet require for Pod network identity?

A) ClusterIP
B) NodePort
C) LoadBalancer
D) Headless Service

<details>
<summary>Answer</summary>

**Correct Answer: D)**
StatefulSets require a Headless Service to provide network identity to each Pod. The Headless Service enables stable DNS names for each Pod (e.g., `pod-0.service-name.namespace.svc.cluster.local`). While ClusterIP (A), NodePort (B), and LoadBalancer (C) are valid service types, they do not provide the stable per-Pod DNS identity that StatefulSets need.
</details>

---

### Question 9: Service Types
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

Which of the following is NOT a Service type in Kubernetes?

A) ClusterIP
B) NodePort
C) Ingress
D) LoadBalancer

<details>
<summary>Answer</summary>

**Correct Answer: C)**
Ingress is not a Service type. It is a separate API object that manages external access to services, typically HTTP/HTTPS, and provides load balancing, SSL termination, and name-based virtual hosting. The four Service types in Kubernetes are: ClusterIP, NodePort, LoadBalancer, and ExternalName.
</details>

---

### Question 10: Kubernetes Resource Specification Language
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

Which language is most commonly used for specifying Kubernetes resource manifests?

A) JavaScript
B) Python
C) YAML
D) JSON

<details>
<summary>Answer</summary>

**Correct Answer: C)**
YAML (YAML Ain't Markup Language) is the most commonly used format for Kubernetes resource manifests. While JSON (D) is also supported and technically valid, YAML is preferred because it is more human-readable and supports comments. JavaScript (A) and Python (B) are programming languages and not used for Kubernetes manifests directly.
</details>

---

### Question 11: Required Fields in Kubernetes Manifests
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

Which of the following is NOT a required field for Kubernetes resource manifests?

A) kind
B) apiVersion
C) container
D) metadata

<details>
<summary>Answer</summary>

**Correct Answer: C)**
Every Kubernetes resource manifest requires `apiVersion` (B), `kind` (A), and `metadata` (D) as top-level required fields. `container` (C) is not a top-level required field — containers are specified within the `spec` section of Pod-related resources. The `spec` field itself is also typically required but `container` by itself is not a valid top-level field name.
</details>

---

### Question 12: Listing Pods in All Namespaces
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

Which TWO commands will list Pods in all namespaces? (Select two)

A) kubectl get pods
B) kubectl get pods -n --all
C) kubectl get pods -A
D) kubectl get pods --all-namespaces

<details>
<summary>Answer</summary>

**Correct Answers: C) and D)**
Both `kubectl get pods -A` and `kubectl get pods --all-namespaces` list Pods across all namespaces. `-A` is the shorthand for `--all-namespaces`. Option A lists Pods only in the current namespace. Option B uses invalid flag syntax (`-n` requires a namespace argument).
</details>

---

### Question 13: Pod Failure on Node Crash
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [Exams4Sure KCNA Practice Questions](https://www.exams4sure.com/kcna-practice-questions.html)

What happens with a regular Pod (not managed by a controller) running in Kubernetes when a node fails?

A) A new Pod with the same UID is scheduled to another node after a while.
B) A new, near-identical Pod but with a different UID is scheduled to another node.
C) By default, a Pod can only be scheduled to the same node when the node fails.
D) A new Pod is scheduled on a different node only if configured explicitly.

<details>
<summary>Answer</summary>

**Correct Answer: B)**
When a node fails, Kubernetes creates a new Pod with a new UID on a different node (if the Pod is managed by a controller like a Deployment or ReplicaSet). A bare Pod without a controller would actually be lost. The key point is that Pod UIDs are never reused — a replacement Pod always gets a new UID. Option A is wrong because UIDs are never preserved. Options C and D describe behaviors that do not reflect Kubernetes default scheduling.
</details>

---

### Question 14: etcd Minimum Members for HA
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [Exams4Sure KCNA Practice Questions](https://www.exams4sure.com/kcna-practice-questions.html)

What is the minimum number of etcd members required for a highly available Kubernetes cluster?

A) Two etcd members
B) Five etcd members
C) Six etcd members
D) Three etcd members

<details>
<summary>Answer</summary>

**Correct Answer: D)**
A minimum of three etcd members is required for high availability. etcd uses the Raft consensus algorithm, which requires a quorum (majority) of members to agree on updates. With three members, the cluster can tolerate the failure of one member while maintaining quorum (2 out of 3). Two members (A) cannot tolerate any failure. Five (B) and six (C) provide more redundancy but are not the minimum.
</details>

---

### Question 15: Kubernetes Origin
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

Who originally developed Kubernetes?

A) Amazon
B) Google
C) Microsoft
D) Facebook

<details>
<summary>Answer</summary>

**Correct Answer: B)**
Kubernetes was originally designed and developed by Google, based on their internal Borg system. Google open-sourced Kubernetes in 2014 and later donated the project to the Cloud Native Computing Foundation (CNCF). Amazon (A), Microsoft (C), and Facebook (D) are major contributors to the cloud-native ecosystem but did not originate Kubernetes.
</details>

---

### Question 16: Types of Kubernetes Nodes
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

What are the TWO types of nodes in a Kubernetes cluster? (Select two)

A) Worker Node
B) Internal Node
C) Control Plane Node
D) Data Plane Node

<details>
<summary>Answer</summary>

**Correct Answers: A) and C)**
A Kubernetes cluster consists of Control Plane Nodes (formerly called master nodes) that run the control plane components (API server, scheduler, controller manager, etcd) and Worker Nodes that run the application workloads (Pods). Internal Node (B) and Data Plane Node (D) are not standard Kubernetes node types.
</details>

---

### Question 17: RoleBinding Function
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [Exams4Sure KCNA Practice Questions](https://www.exams4sure.com/kcna-practice-questions.html)

In Kubernetes, what is the primary function of a RoleBinding?

A) To provide a user or group with permissions across all resources at the cluster level.
B) To assign the permissions of a Role to a user, group, or service account within a namespace.
C) To enforce namespace network rules by binding policies to Pods running in the namespace.
D) To create and define a new Role object that contains a specific set of permissions.

<details>
<summary>Answer</summary>

**Correct Answer: B)**
A RoleBinding grants the permissions defined in a Role to a user, group, or service account within a specific namespace. Option A describes a ClusterRoleBinding, which operates at the cluster level. Option C describes NetworkPolicies-like behavior, which is unrelated. Option D describes the creation of a Role, not a RoleBinding.
</details>

---

### Question 18: Sidecar Containers
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [VMExam KCNA Sample Questions](https://www.vmexam.com/linux-foundation/linux-foundation-kcna-certification-exam-sample-questions)

What are secondary containers running in a Pod called?

A) Flatcars
B) Sidecars
C) Podcars
D) Helpcars

<details>
<summary>Answer</summary>

**Correct Answer: B)**
Sidecar containers are secondary containers that run alongside the main application container in a Pod. They extend or enhance the main container's functionality — common use cases include log collection, monitoring proxies, and configuration reloading. The other options (A, C, D) are not real Kubernetes concepts.
</details>

---

### Question 19: Shared Resources in Pods
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [VMExam KCNA Sample Questions](https://www.vmexam.com/linux-foundation/linux-foundation-kcna-certification-exam-sample-questions)

Containers running in the same Pod share which of the following? (Select two)

A) Name
B) Storage
C) Networking
D) Memory limits

<details>
<summary>Answer</summary>

**Correct Answers: B) and C)**
Containers within the same Pod share the same network namespace (including IP address and port space) and can share storage volumes defined at the Pod level. Each container has its own name (A) and its own resource limits including memory limits (D), though they can be set independently for each container in the Pod spec.
</details>

---

### Question 20: Deprecated Container Runtime
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

Which container runtime was deprecated by Kubernetes (removed in v1.24)?

A) gVisor
B) Docker (dockershim)
C) containerd
D) CRI-O

<details>
<summary>Answer</summary>

**Correct Answer: B)**
Kubernetes deprecated the Docker runtime (dockershim) in v1.20 and removed it in v1.24. This does not mean Docker images no longer work — it means Kubernetes no longer uses Docker as its container runtime interface. containerd (C) and CRI-O (D) are the recommended CRI-compliant runtimes. gVisor (A) is a sandboxed container runtime, not deprecated.
</details>

---

### Question 21: OCI Compliant Runtime
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [Exams4Sure KCNA Practice Questions](https://www.exams4sure.com/kcna-practice-questions.html)

What native runtime is Open Container Initiative (OCI) compliant?

A) runC
B) runV
C) kata-containers
D) gVisor

<details>
<summary>Answer</summary>

**Correct Answer: A)**
runC is the reference implementation of the OCI runtime specification. It is a lightweight, portable container runtime that forms the low-level foundation used by higher-level container runtimes like containerd and CRI-O. kata-containers (C) and gVisor (D) provide additional isolation but are not the native OCI reference implementation. runV (B) is an older hypervisor-based runtime.
</details>

---

### Question 22: Horizontal Pod Autoscaler
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [VMExam KCNA Sample Questions](https://www.vmexam.com/linux-foundation/linux-foundation-kcna-certification-exam-sample-questions)

You have been asked to implement automatic scaling based on load for an application running in Kubernetes. Which of the following tools will be helpful?

A) Cluster Autoscaler (CA)
B) Deployment Autoscaler (DA)
C) Horizontal Node Autoscaler (HNA)
D) Horizontal Pod Autoscaler (HPA)

<details>
<summary>Answer</summary>

**Correct Answer: D)**
The Horizontal Pod Autoscaler (HPA) automatically scales the number of Pod replicas in a Deployment, ReplicaSet, or StatefulSet based on observed CPU utilization or custom metrics. Cluster Autoscaler (A) scales the number of nodes, not Pods. Deployment Autoscaler (B) and Horizontal Node Autoscaler (C) are not real Kubernetes components.
</details>

---

### Question 23: Autoscaling Strategies
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [VMExam KCNA Sample Questions](https://www.vmexam.com/linux-foundation/linux-foundation-kcna-certification-exam-sample-questions)

Which of the following is NOT a Kubernetes autoscaling strategy?

A) Horizontal Pod Autoscaler
B) Cluster Autoscaler
C) Vertical Pod Autoscaler
D) Load Balancing Autoscaler

<details>
<summary>Answer</summary>

**Correct Answer: D)**
Kubernetes has three autoscaling strategies: Horizontal Pod Autoscaler (HPA) scales Pod replicas, Vertical Pod Autoscaler (VPA) adjusts CPU/memory requests and limits, and Cluster Autoscaler (CA) scales the number of nodes. "Load Balancing Autoscaler" is not a Kubernetes autoscaling strategy — load balancing is handled by Services and Ingress controllers.
</details>

---

### Question 24: Kubernetes Namespace Partitioning
**Domain:** Kubernetes Fundamentals
**Confidence:** Verbatim
**Source:** [VMExam KCNA Sample Questions](https://www.vmexam.com/linux-foundation/linux-foundation-kcna-certification-exam-sample-questions)

Several departments have requested a partition with their own users and quotas on the corporate Kubernetes cluster. Which of the following can help?

A) Namespaced runtime
B) Shared runtime
C) Pod quota policy
D) Kubernetes namespaces

<details>
<summary>Answer</summary>

**Correct Answer: D)**
Kubernetes namespaces provide a mechanism to partition a single cluster into virtual sub-clusters. Each namespace can have its own resource quotas (ResourceQuota), RBAC policies, and network policies, making it ideal for multi-tenant environments. Namespaced runtime (A) and Shared runtime (B) are not Kubernetes concepts. Pod quota policy (C) is not a specific Kubernetes object — resource quotas are applied at the namespace level.
</details>

---

## Domain 2: Container Orchestration (22%)

### Question 25: Container Security — Shared Kernel
**Domain:** Container Orchestration
**Confidence:** Verbatim
**Source:** [VMExam KCNA Sample Questions](https://www.vmexam.com/linux-foundation/linux-foundation-kcna-certification-exam-sample-questions)

Why are namespaced containers considered less secure than virtual machines?

A) They use old kernel features
B) They need Kubernetes to run
C) They share a host kernel
D) They share a host network

<details>
<summary>Answer</summary>

**Correct Answer: C)**
Namespaced containers share the host operating system kernel, which means a kernel vulnerability could potentially affect all containers on the host. Virtual machines, by contrast, each run their own kernel with a hypervisor providing isolation. Containers do not inherently share the host network (D) — they can have their own network namespaces. Options A and B are not the primary security concern.
</details>

---

### Question 26: 4Cs of Cloud Native Security
**Domain:** Container Orchestration
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

What are the 4Cs of Cloud Native Security?

A) Cluster, Cloud, Containers, Compute
B) Compute, Cloud, Code, Containers
C) Code, Container, Cluster, Cloud
D) Code, Containers, Computer, Computing

<details>
<summary>Answer</summary>

**Correct Answer: C)**
The 4Cs of Cloud Native Security are Code, Container, Cluster, and Cloud. This layered security model represents defense in depth: security starts at the Code level (application vulnerabilities), extends to the Container (image scanning, runtime security), then the Cluster (RBAC, network policies, admission controllers), and finally the Cloud (infrastructure-level security, IAM, network segmentation).
</details>

---

### Question 27: RBAC Authorization Component
**Domain:** Container Orchestration
**Confidence:** Paraphrased
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

Which Kubernetes component is responsible for authorization and Role-Based Access Control (RBAC)?

A) ConfigMaps
B) Service Account
C) Admission Controller
D) RBAC (built into the API server)

<details>
<summary>Answer</summary>

**Correct Answer: D)**
RBAC is built into the Kubernetes API server and controls access to cluster resources based on the roles assigned to users, groups, or service accounts. ConfigMaps (A) store configuration data, not authorization. Service Accounts (B) provide identities for Pods but do not implement authorization. Admission Controllers (C) validate or mutate requests after authentication and authorization.
</details>

---

### Question 28: OCI Standards
**Domain:** Container Orchestration
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

The Open Container Initiative (OCI) provides standards for which of the following?

A) Runtime, Image, and Distribution
B) Image, Build, and Distribution
C) Container, Image, and Build
D) Container, Image, and Distribution

<details>
<summary>Answer</summary>

**Correct Answer: A)**
The OCI defines three specifications: the Runtime Specification (how to run a container), the Image Specification (the format for container images), and the Distribution Specification (how to distribute container images). The OCI does not define a Build specification — building images is handled by tools like Docker, Buildah, or Kaniko.
</details>

---

### Question 29: Service Mesh Components
**Domain:** Container Orchestration
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

What are the two main components of a Service Mesh?

A) Master plane and worker node
B) Kube-scheduler and controller manager
C) Data plane and control plane
D) Discovery plane and data plane

<details>
<summary>Answer</summary>

**Correct Answer: C)**
A service mesh consists of a Data Plane and a Control Plane. The data plane is composed of lightweight network proxies (sidecars like Envoy) deployed alongside application services to handle inter-service communication. The control plane manages and configures the proxies, handling service discovery, routing rules, and policy enforcement. The other options mix Kubernetes components or use non-existent terms.
</details>

---

### Question 30: Service Mesh Data Plane Component
**Domain:** Container Orchestration
**Confidence:** Verbatim
**Source:** [VMExam KCNA Sample Questions](https://www.vmexam.com/linux-foundation/linux-foundation-kcna-certification-exam-sample-questions)

Which component does the service mesh data plane include?

A) Lightweight web server
B) Lightweight load balancer
C) Lightweight network proxy
D) Lightweight network firewall

<details>
<summary>Answer</summary>

**Correct Answer: C)**
The service mesh data plane consists of lightweight network proxies (typically Envoy) deployed as sidecars alongside each service instance. These proxies intercept and manage all network traffic between services, providing features like load balancing, service discovery, encryption, and observability. While proxies perform some load balancing (B), the primary component is described as a network proxy.
</details>

---

### Question 31: Service Mesh Architecture Scenario
**Domain:** Container Orchestration
**Confidence:** Verbatim
**Source:** [Exams4Sure KCNA Practice Questions](https://www.exams4sure.com/kcna-practice-questions.html)

Which of the following scenarios would benefit the most from a service mesh architecture?

A) A few applications with hundreds of Pod replicas running in multiple clusters, each providing multiple services.
B) Thousands of distributed applications running in a single cluster, each providing multiple services.
C) Tens of distributed applications running in multiple clusters, each providing multiple services.
D) Thousands of distributed applications running in multiple clusters, each providing multiple services.

<details>
<summary>Answer</summary>

**Correct Answer: D)**
A service mesh provides the most value in highly complex environments with many distributed services across multiple clusters. The overhead of deploying and managing a service mesh is justified when there are thousands of applications across multiple clusters, where manual management of inter-service communication, security, and observability would be impractical. Smaller environments (A, B, C) may not justify the complexity overhead of a full service mesh.
</details>

---

### Question 32: Open Standards — CNI, CRI, CSI
**Domain:** Container Orchestration
**Confidence:** Paraphrased
**Source:** [moabukar GitHub KCNA](https://github.com/moabukar/Kubernetes-and-Cloud-Native-Associate-KCNA), [CNCF KCNA Curriculum](https://www.cncf.io/training/certification/kcna/)

Which open standard defines how container runtimes interface with Kubernetes?

A) CNI (Container Network Interface)
B) CRI (Container Runtime Interface)
C) CSI (Container Storage Interface)
D) SMI (Service Mesh Interface)

<details>
<summary>Answer</summary>

**Correct Answer: B)**
CRI (Container Runtime Interface) is the plugin interface that enables the kubelet to use a wide variety of container runtimes without needing to recompile cluster components. CNI (A) defines networking plugins. CSI (C) defines storage plugins. SMI (D) defines service mesh interfaces. Each of these is an important open standard in the cloud-native ecosystem, but CRI specifically addresses container runtime integration.
</details>

---

### Question 33: Network Policy
**Domain:** Container Orchestration
**Confidence:** Inferred from pattern
**Source:** [Pluralsight KCNA Impressions](https://www.pluralsight.com/resources/blog/cloud/impressions-of-the-kubernetes-and-cloud-native-associate-kcna-certification-exam), [DevOpsCube KCNA Study Guide](https://devopscube.com/kcna-study-guide/)

What is the purpose of a NetworkPolicy in Kubernetes?

A) To define CPU and memory limits for Pods
B) To control traffic flow between Pods at the IP address or port level
C) To configure DNS resolution within the cluster
D) To manage container image pull policies

<details>
<summary>Answer</summary>

**Correct Answer: B)**
NetworkPolicies specify how groups of Pods are allowed to communicate with each other and with other network endpoints. They operate at the IP address and port level (OSI layer 3 or 4) to control ingress and egress traffic. Resource limits (A) are defined in Pod specs. DNS resolution (C) is handled by CoreDNS. Image pull policies (D) are configured in container specs.
</details>

---

### Question 34: Persistent Storage
**Domain:** Container Orchestration
**Confidence:** Inferred from pattern
**Source:** [moabukar GitHub KCNA](https://github.com/moabukar/Kubernetes-and-Cloud-Native-Associate-KCNA), [DevOpsCube KCNA Study Guide](https://devopscube.com/kcna-study-guide/)

Which Kubernetes object allows a Pod to request persistent storage that survives Pod restarts?

A) ConfigMap
B) Secret
C) PersistentVolumeClaim (PVC)
D) EmptyDir Volume

<details>
<summary>Answer</summary>

**Correct Answer: C)**
A PersistentVolumeClaim (PVC) is a request for storage by a user. It binds to a PersistentVolume (PV) that provides durable storage surviving Pod restarts and rescheduling. ConfigMaps (A) and Secrets (B) store configuration data and sensitive information, not general persistent storage. EmptyDir (D) is a temporary volume that is deleted when the Pod is removed from the node.
</details>

---

### Question 35: Workload Controllers — DaemonSet
**Domain:** Container Orchestration
**Confidence:** Paraphrased
**Source:** [Pluralsight KCNA Impressions](https://www.pluralsight.com/resources/blog/cloud/impressions-of-the-kubernetes-and-cloud-native-associate-kcna-certification-exam)

Which Kubernetes workload resource ensures that a copy of a Pod runs on every node in the cluster?

A) Deployment
B) StatefulSet
C) DaemonSet
D) ReplicaSet

<details>
<summary>Answer</summary>

**Correct Answer: C)**
A DaemonSet ensures that all (or some) nodes run a copy of a Pod. Common use cases include running a log collector (like Fluentd), monitoring agent, or storage daemon on every node. Deployments (A) and ReplicaSets (D) manage a specified number of replicas across available nodes but do not guarantee one per node. StatefulSets (B) manage stateful applications with stable identities.
</details>

---

### Question 36: Workload Controllers — StatefulSet vs Deployment
**Domain:** Container Orchestration
**Confidence:** Paraphrased
**Source:** [TheServerSide KCNA Study Guide](https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/KCNA-Study-Guide-and-Certification-Questions)

Which Kubernetes controller is designed for workloads that need stable network identities and durable storage?

A) Deployment
B) StatefulSet
C) Job
D) ReplicaSet

<details>
<summary>Answer</summary>

**Correct Answer: B)**
A StatefulSet is designed for stateful workloads that require stable, unique network identities (e.g., `pod-0`, `pod-1`) and persistent storage that follows the Pod across restarts and rescheduling. Deployments (A) and ReplicaSets (D) are for stateless workloads and treat Pods as interchangeable. Jobs (C) are for batch processing tasks.
</details>

---

## Domain 3: Cloud Native Application Delivery (8%)

### Question 37: GitOps Definition
**Domain:** Cloud Native Application Delivery
**Confidence:** Paraphrased
**Source:** [CNCF KCNA Curriculum](https://www.cncf.io/training/certification/kcna/), [DevOpsCube KCNA Study Guide](https://devopscube.com/kcna-study-guide/)

What is the core principle of GitOps?

A) Using Git as the single source of truth for declarative infrastructure and application configuration
B) Using GitHub Actions for all CI/CD pipelines
C) Storing application logs in Git repositories
D) Using Git branches for feature flags in production

<details>
<summary>Answer</summary>

**Correct Answer: A)**
GitOps uses Git repositories as the single source of truth for both infrastructure and application configuration. Changes are made via Git commits and pull requests, and automated operators (like ArgoCD or Flux) ensure the live system state matches the desired state in Git. Option B confuses GitOps with a specific CI tool. Options C and D describe incorrect uses of Git.
</details>

---

### Question 38: GitOps Tool — ArgoCD
**Domain:** Cloud Native Application Delivery
**Confidence:** Paraphrased
**Source:** [CNCF Blog — How to Ace KCNA](https://www.cncf.io/blog/2024/10/23/how-to-ace-kcna-kubernetes-and-cloud-native-associate-exam/), [DevOpsCube KCNA Study Guide](https://devopscube.com/kcna-study-guide/)

Which CNCF project is a declarative, GitOps continuous delivery tool for Kubernetes?

A) Jenkins
B) ArgoCD
C) Terraform
D) Ansible

<details>
<summary>Answer</summary>

**Correct Answer: B)**
ArgoCD is a CNCF graduated project that implements GitOps patterns for Kubernetes. It continuously monitors running applications and compares the live state against the desired state defined in Git, automatically or manually syncing differences. Jenkins (A) is a CI/CD server but not GitOps-native. Terraform (C) is for infrastructure provisioning. Ansible (D) is a configuration management tool.
</details>

---

### Question 39: Helm Package Manager
**Domain:** Cloud Native Application Delivery
**Confidence:** Paraphrased
**Source:** [CNCF Blog — How to Ace KCNA](https://www.cncf.io/blog/2024/10/23/how-to-ace-kcna-kubernetes-and-cloud-native-associate-exam/), [PassItExams KCNA Study Guide](https://passitexams.com/study-guide/kcna/)

What is Helm in the Kubernetes ecosystem?

A) A container runtime for Kubernetes
B) A package manager for Kubernetes that uses charts to define, install, and upgrade applications
C) A monitoring tool for Kubernetes clusters
D) A networking plugin for inter-pod communication

<details>
<summary>Answer</summary>

**Correct Answer: B)**
Helm is the package manager for Kubernetes. It uses a packaging format called "charts" — collections of files that describe related Kubernetes resources. Helm simplifies deploying complex applications by templating manifests and managing releases. It is a CNCF graduated project. Options A, C, and D describe other tools (container runtimes, monitoring tools, and CNI plugins respectively).
</details>

---

### Question 40: CI/CD Concepts
**Domain:** Cloud Native Application Delivery
**Confidence:** Inferred from pattern
**Source:** [DevOpsCube KCNA Study Guide](https://devopscube.com/kcna-study-guide/), [moabukar GitHub KCNA](https://github.com/moabukar/Kubernetes-and-Cloud-Native-Associate-KCNA)

What is the primary difference between Continuous Delivery and Continuous Deployment?

A) Continuous Delivery requires manual approval before deploying to production; Continuous Deployment does not
B) Continuous Deployment includes testing; Continuous Delivery does not
C) Continuous Delivery only applies to containerized workloads
D) There is no difference; they are the same concept

<details>
<summary>Answer</summary>

**Correct Answer: A)**
Continuous Delivery ensures that code changes are automatically built, tested, and prepared for a release to production, but requires manual approval for the final deployment step. Continuous Deployment automates the entire pipeline including production deployment — every change that passes all stages is deployed automatically. Both include testing (B is wrong), both apply to any workload type (C is wrong), and they are distinct concepts (D is wrong).
</details>

---

### Question 41: Deployment Strategies — Canary
**Domain:** Cloud Native Application Delivery
**Confidence:** Paraphrased
**Source:** [CNCF Blog — How to Ace KCNA](https://www.cncf.io/blog/2024/10/23/how-to-ace-kcna-kubernetes-and-cloud-native-associate-exam/), [DevOpsCube KCNA Study Guide](https://devopscube.com/kcna-study-guide/)

Which deployment strategy gradually shifts traffic from the old version to a new version while monitoring metrics?

A) Blue-Green Deployment
B) Rolling Update
C) Canary Deployment
D) Recreate Deployment

<details>
<summary>Answer</summary>

**Correct Answer: C)**
A Canary Deployment routes a small percentage of traffic to the new version while the majority continues to use the old version. Metrics are monitored, and if the canary performs well, traffic is gradually shifted. Blue-Green (A) maintains two identical environments and switches all traffic at once. Rolling Update (B) gradually replaces old Pods with new ones but does not use percentage-based traffic shifting. Recreate (D) terminates all old Pods before starting new ones.
</details>

---

### Question 42: Blue-Green Deployment
**Domain:** Cloud Native Application Delivery
**Confidence:** Inferred from pattern
**Source:** [CNCF Blog — How to Ace KCNA](https://www.cncf.io/blog/2024/10/23/how-to-ace-kcna-kubernetes-and-cloud-native-associate-exam/)

In a Blue-Green deployment strategy, what happens when the new (green) version is verified?

A) Traffic is gradually shifted from blue to green over time
B) All traffic is switched from the blue environment to the green environment at once
C) Both environments continue to serve traffic simultaneously
D) The blue environment is scaled down while green scales up

<details>
<summary>Answer</summary>

**Correct Answer: B)**
In Blue-Green deployment, two identical production environments exist. The current version runs in the "blue" environment. The new version is deployed to the "green" environment and tested. Once verified, all traffic is switched from blue to green at once (typically by updating a load balancer or DNS). This allows instant rollback by switching back to blue if issues arise. Gradual shifting (A) describes canary deployments.
</details>

---

### Question 43: Infrastructure as Code
**Domain:** Cloud Native Application Delivery
**Confidence:** Inferred from pattern
**Source:** [CertifHub KCNA Study Guide 2026](https://blog.certifhub.com/kcna-kubernetes-and-cloud-native-associate-study-guide-2026/)

What is the primary benefit of Infrastructure as Code (IaC) in cloud-native environments?

A) Eliminating the need for any testing
B) Enabling version-controlled, repeatable, and automated infrastructure provisioning
C) Reducing the number of servers needed
D) Replacing containers with virtual machines

<details>
<summary>Answer</summary>

**Correct Answer: B)**
Infrastructure as Code allows infrastructure to be defined in code files that can be version-controlled, reviewed, tested, and automated. This ensures repeatable and consistent provisioning across environments. IaC does not eliminate testing (A) — it enables more testing. It does not inherently reduce servers (C) or replace containers (D).
</details>

---

## Domain 4: Cloud Native Architecture (16%)

### Question 44: CNCF Meaning
**Domain:** Cloud Native Architecture
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

What does CNCF stand for?

A) Cloud Native Container Foundation
B) Cloud Native Computing Federation
C) Cloud Native Computing Foundation
D) Cloud Native Cloud Federation

<details>
<summary>Answer</summary>

**Correct Answer: C)**
CNCF stands for Cloud Native Computing Foundation. It is a Linux Foundation project founded in 2015 to help advance container technology and align the tech industry around its evolution. CNCF hosts many critical open-source projects including Kubernetes, Prometheus, Envoy, and others.
</details>

---

### Question 45: Cloud Native Cost Efficiency
**Domain:** Cloud Native Architecture
**Confidence:** Verbatim
**Source:** [Exams4Sure KCNA Practice Questions](https://www.exams4sure.com/kcna-practice-questions.html)

Which of the following is a good habit for cloud-native cost efficiency?

A) Follow an automated approach to cost optimization, including visibility and forecasting.
B) Follow manual processes for cost analysis, including visibility and forecasting.
C) Use only one cloud provider to simplify the cost analysis.
D) Keep your legacy workloads unchanged to avoid cloud costs.

<details>
<summary>Answer</summary>

**Correct Answer: A)**
Cloud-native cost efficiency requires automated approaches including cost visibility tools, forecasting, right-sizing, and automated scaling. Manual processes (B) are error-prone and not scalable. Using only one provider (C) may miss cost optimization opportunities. Keeping legacy workloads unchanged (D) does not address cost efficiency and misses the benefits of cloud-native transformation.
</details>

---

### Question 46: Open Source Governance Board
**Domain:** Cloud Native Architecture
**Confidence:** Verbatim
**Source:** [Exams4Sure KCNA Practice Questions](https://www.exams4sure.com/kcna-practice-questions.html)

Which of the following is a responsibility of the governance board of an open-source project?

A) Decide about the marketing strategy of the project.
B) Review the pull requests in the main branch.
C) Outline the project's "terms of engagement".
D) Define the license to be used in the project.

<details>
<summary>Answer</summary>

**Correct Answer: C)**
The governance board of an open-source project is responsible for outlining the project's "terms of engagement" — how contributors, maintainers, and users interact with the project. This includes codes of conduct, contribution guidelines, and decision-making processes. Marketing strategy (A) is typically handled by marketing teams. Pull request reviews (B) are done by maintainers. License selection (D) is usually decided at project inception, not an ongoing governance board responsibility.
</details>

---

### Question 47: DevSecOps Role
**Domain:** Cloud Native Architecture
**Confidence:** Verbatim
**Source:** [VMExam KCNA Sample Questions](https://www.vmexam.com/linux-foundation/linux-foundation-kcna-certification-exam-sample-questions)

A company is looking to hire a professional who understands the entire application lifecycle and makes security an essential part of it. Which job role should they look for?

A) System Administrator
B) DevSecOps Engineer
C) Cloud Solution Architect
D) Data Scientist

<details>
<summary>Answer</summary>

**Correct Answer: B)**
A DevSecOps Engineer integrates security practices throughout the entire software development lifecycle (SDLC), from design through deployment and operations. This role combines Development, Security, and Operations expertise. System Administrators (A) focus on infrastructure management. Cloud Solution Architects (C) design cloud solutions but do not focus specifically on security integration throughout the lifecycle. Data Scientists (D) work with data analysis and machine learning.
</details>

---

### Question 48: Cloud Engineers vs DevOps Engineers
**Domain:** Cloud Native Architecture
**Confidence:** Verbatim
**Source:** [VMExam KCNA Sample Questions](https://www.vmexam.com/linux-foundation/linux-foundation-kcna-certification-exam-sample-questions)

How are Cloud Engineers different from DevOps Engineers? (Select two)

A) DevOps Engineers know nothing about the cloud
B) Cloud Engineers have deeper cloud services knowledge
C) DevOps Engineers often have broader skill sets
D) DevOps Engineers need on-call duty while Cloud Engineers do not

<details>
<summary>Answer</summary>

**Correct Answers: B) and C)**
Cloud Engineers specialize deeply in cloud platform services (AWS, Azure, GCP), while DevOps Engineers typically have broader skill sets spanning development, operations, CI/CD, and infrastructure automation. Option A is incorrect because DevOps Engineers often work extensively with cloud services. Option D is incorrect because on-call duties depend on the organization, not the role title.
</details>

---

### Question 49: Microservices vs Monolithic Architecture
**Domain:** Cloud Native Architecture
**Confidence:** Inferred from pattern
**Source:** [DevOpsCube KCNA Study Guide](https://devopscube.com/kcna-study-guide/), [moabukar GitHub KCNA](https://github.com/moabukar/Kubernetes-and-Cloud-Native-Associate-KCNA)

Which of the following is a key advantage of microservices architecture over monolithic architecture?

A) Simpler deployment process with a single deployable unit
B) Each service can be independently developed, deployed, and scaled
C) Lower network overhead between components
D) Easier debugging due to a single codebase

<details>
<summary>Answer</summary>

**Correct Answer: B)**
The key advantage of microservices is independent development, deployment, and scaling of individual services. This enables teams to work autonomously on different services using different technologies. Options A, C, and D are actually advantages of monolithic architecture — monoliths have simpler deployment (A), lower network overhead since components communicate in-process (C), and potentially easier debugging with a single codebase (D).
</details>

---

### Question 50: Serverless Computing
**Domain:** Cloud Native Architecture
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

What does serverless computing NOT require from the developer?

A) Cloud provider
B) Servers
C) Infrastructure provisioning and management
D) Application code

<details>
<summary>Answer</summary>

**Correct Answer: C)**
Serverless computing abstracts away infrastructure management — developers do not need to provision, manage, or scale servers. The cloud provider handles all infrastructure concerns. Developers still need a cloud provider (A) to run the serverless functions, servers still exist (B) but are managed by the provider, and developers must write application code (D). The key benefit is eliminating infrastructure provisioning responsibilities.
</details>

---

### Question 51: SRE Metrics
**Domain:** Cloud Native Architecture
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

Which of the following is NOT a fundamental Site Reliability Engineering (SRE) metric?

A) SLO (Service Level Objective)
B) SLI (Service Level Indicator)
C) SLD (Service Level Demand)
D) SLA (Service Level Agreement)

<details>
<summary>Answer</summary>

**Correct Answer: C)**
The three fundamental SRE metrics are SLI (Service Level Indicator) — a quantitative measure of service performance; SLO (Service Level Objective) — a target value or range for an SLI; and SLA (Service Level Agreement) — a contract defining consequences when SLOs are not met. SLD (Service Level Demand) is not a standard SRE metric.
</details>

---

### Question 52: Cloud Native Autoscaling
**Domain:** Cloud Native Architecture
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

What is the most common autoscaling method in cloud-native environments?

A) Horizontal Scaling
B) Upward Scaling
C) Vertical Scaling
D) Downward Scaling

<details>
<summary>Answer</summary>

**Correct Answer: A)**
Horizontal Scaling (scaling out/in) — adding or removing instances — is the most common autoscaling method in cloud-native environments. It aligns with the cloud-native principle of stateless, disposable instances. Vertical Scaling (C) — adding more resources to existing instances — is less common because it has physical limits and often requires downtime. Upward Scaling (B) and Downward Scaling (D) are not standard autoscaling terms.
</details>

---

### Question 53: Twelve-Factor App
**Domain:** Cloud Native Architecture
**Confidence:** Inferred from pattern
**Source:** [moabukar GitHub KCNA](https://github.com/moabukar/Kubernetes-and-Cloud-Native-Associate-KCNA), [DevOpsCube KCNA Study Guide](https://devopscube.com/kcna-study-guide/)

According to the Twelve-Factor App methodology, how should application configuration be stored?

A) Hardcoded in the application source code
B) In the environment (environment variables)
C) In a shared database accessible by all services
D) In a local configuration file bundled with the application

<details>
<summary>Answer</summary>

**Correct Answer: B)**
The Twelve-Factor App methodology (Factor III: Config) states that configuration should be stored in the environment, typically as environment variables. This ensures strict separation of config from code — the same codebase can run in different environments (dev, staging, production) without modification. Hardcoding (A) violates separation of concerns. Shared databases (C) add unnecessary coupling. Local config files (D) must be excluded from version control and do not support easy environment switching.
</details>

---

## Domain 5: Cloud Native Observability (8%)

### Question 54: Distributed Tracing — Span
**Domain:** Cloud Native Observability
**Confidence:** Verbatim
**Source:** [VMExam KCNA Sample Questions](https://www.vmexam.com/linux-foundation/linux-foundation-kcna-certification-exam-sample-questions)

In distributed system tracing, what term refers to a request as it passes through a single component of the distributed system?

A) Log
B) Span
C) Trace
D) Bucket

<details>
<summary>Answer</summary>

**Correct Answer: B)**
A Span represents a single unit of work within a distributed trace. Each span has a name, start time, duration, and metadata. Multiple spans form a Trace (C), which represents the complete journey of a request through all services. A Log (A) is a timestamped text record. A Bucket (D) is a storage or aggregation concept, not a tracing term.
</details>

---

### Question 55: Prometheus Monitoring
**Domain:** Cloud Native Observability
**Confidence:** Paraphrased
**Source:** [CNCF Blog — How to Ace KCNA](https://www.cncf.io/blog/2024/10/23/how-to-ace-kcna-kubernetes-and-cloud-native-associate-exam/), [PassItExams KCNA Study Guide](https://passitexams.com/study-guide/kcna/)

How does Prometheus collect metrics from applications?

A) Applications push metrics directly to the Prometheus server
B) Prometheus scrapes (pulls) metrics from application HTTP endpoints
C) A central message queue delivers metrics to Prometheus
D) Prometheus reads metrics from application log files

<details>
<summary>Answer</summary>

**Correct Answer: B)**
Prometheus uses a pull-based model where it scrapes (pulls) metrics from instrumented application endpoints that expose metrics over HTTP (typically at `/metrics`). This is a key architectural distinction — Prometheus actively pulls data rather than waiting for pushes. While a Pushgateway exists for short-lived jobs (partial A), the primary model is pull-based. Prometheus does not use message queues (C) or parse log files (D).
</details>

---

### Question 56: Three Pillars of Observability
**Domain:** Cloud Native Observability
**Confidence:** Paraphrased
**Source:** [DevOpsCube KCNA Study Guide](https://devopscube.com/kcna-study-guide/), [moabukar GitHub KCNA](https://github.com/moabukar/Kubernetes-and-Cloud-Native-Associate-KCNA)

What are the three pillars of observability in cloud-native systems?

A) Monitoring, Alerting, and Dashboards
B) Logs, Metrics, and Traces
C) CPU, Memory, and Disk usage
D) Availability, Latency, and Throughput

<details>
<summary>Answer</summary>

**Correct Answer: B)**
The three pillars of observability are Logs (event records), Metrics (numerical measurements over time), and Traces (request paths through distributed systems). Together they provide comprehensive visibility into system behavior. Monitoring, Alerting, and Dashboards (A) are tools built on top of observability data. CPU, Memory, and Disk (C) are specific resource metrics. Availability, Latency, and Throughput (D) are performance indicators, not observability pillars.
</details>

---

### Question 57: OpenTelemetry
**Domain:** Cloud Native Observability
**Confidence:** Inferred from pattern
**Source:** [CNCF KCNA Curriculum](https://www.cncf.io/training/certification/kcna/), [moabukar GitHub KCNA](https://github.com/moabukar/Kubernetes-and-Cloud-Native-Associate-KCNA)

What is OpenTelemetry?

A) A monitoring dashboard for Kubernetes clusters
B) A vendor-neutral observability framework for generating, collecting, and exporting telemetry data
C) A container runtime for running observability tools
D) A Kubernetes operator for deploying Prometheus

<details>
<summary>Answer</summary>

**Correct Answer: B)**
OpenTelemetry is a CNCF project that provides a vendor-neutral set of APIs, SDKs, and tools for instrumenting, generating, collecting, and exporting telemetry data (metrics, logs, and traces). It is not a dashboard (A), container runtime (C), or Kubernetes operator (D). OpenTelemetry enables consistent observability across different backends and vendors.
</details>

---

### Question 58: Prometheus Federation
**Domain:** Cloud Native Observability
**Confidence:** Paraphrased
**Source:** [PassItExams KCNA Study Guide](https://passitexams.com/study-guide/kcna/), [CNCF Blog — How to Ace KCNA](https://www.cncf.io/blog/2024/10/23/how-to-ace-kcna-kubernetes-and-cloud-native-associate-exam/)

What is Prometheus federation used for?

A) Combining metrics from multiple Prometheus servers into a single view
B) Deploying Prometheus across multiple cloud providers
C) Replacing Grafana as a visualization tool
D) Storing Prometheus data in a relational database

<details>
<summary>Answer</summary>

**Correct Answer: A)**
Prometheus federation allows one Prometheus server to scrape selected time series from another Prometheus server. This is useful for creating hierarchical monitoring setups — for example, a global Prometheus instance aggregating metrics from multiple cluster-level Prometheus instances. It does not relate to multi-cloud deployment (B), replace Grafana (C), or involve relational databases (D).
</details>

---

### Question 59: Kubernetes DNS
**Domain:** Cloud Native Observability
**Confidence:** Inferred from pattern
**Source:** [CNCF Blog — How to Ace KCNA](https://www.cncf.io/blog/2024/10/23/how-to-ace-kcna-kubernetes-and-cloud-native-associate-exam/), [DevOpsCube KCNA Study Guide](https://devopscube.com/kcna-study-guide/)

Which CNCF graduated project provides DNS-based service discovery within a Kubernetes cluster?

A) Envoy
B) CoreDNS
C) Linkerd
D) Fluentd

<details>
<summary>Answer</summary>

**Correct Answer: B)**
CoreDNS is the default DNS server in Kubernetes clusters and a CNCF graduated project. It enables Pods and Services to be discoverable via DNS names within the cluster. Envoy (A) is a proxy used in service meshes. Linkerd (C) is a service mesh. Fluentd (D) is a log collection and forwarding tool.
</details>

---

## Bonus: CNCF Ecosystem & Cross-Domain Questions

### Question 60: CNCF Project Maturity Levels
**Domain:** Cloud Native Architecture
**Confidence:** Paraphrased
**Source:** [Kristina Devochko — Passing KCNA](https://www.kristhecodingunicorn.com/post/passing-kcna-certification-exam/), [DevOpsCube KCNA Study Guide](https://devopscube.com/kcna-study-guide/)

What are the three maturity levels of CNCF projects?

A) Alpha, Beta, Stable
B) Sandbox, Incubating, Graduated
C) Experimental, Testing, Production
D) Draft, Review, Published

<details>
<summary>Answer</summary>

**Correct Answer: B)**
CNCF projects progress through three maturity levels: Sandbox (early-stage projects), Incubating (growing adoption and community), and Graduated (proven production readiness and strong governance). Note: While knowing the maturity levels is important, one exam candidate specifically noted that memorizing which projects are in which stage has a "very very low" probability of being tested.
</details>

---

### Question 61: CNCF Graduated Projects
**Domain:** Cloud Native Architecture
**Confidence:** Paraphrased
**Source:** [CNCF Blog — How to Ace KCNA](https://www.cncf.io/blog/2024/10/23/how-to-ace-kcna-kubernetes-and-cloud-native-associate-exam/)

Which of the following is a CNCF graduated project?

A) Docker
B) Terraform
C) Prometheus
D) Jenkins

<details>
<summary>Answer</summary>

**Correct Answer: C)**
Prometheus is a CNCF graduated project (the second project to graduate after Kubernetes). Docker (A) is not a CNCF project — containerd (which Docker donated) is. Terraform (B) is a HashiCorp project. Jenkins (D) is a Linux Foundation project but not part of CNCF. Other CNCF graduated projects include Kubernetes, Envoy, Fluentd, Helm, etcd, CoreDNS, containerd, and ArgoCD.
</details>

---

### Question 62: Knative and Serverless
**Domain:** Cloud Native Architecture
**Confidence:** Inferred from pattern
**Source:** [moabukar GitHub KCNA](https://github.com/moabukar/Kubernetes-and-Cloud-Native-Associate-KCNA), [CNCF Blog — How to Ace KCNA](https://www.cncf.io/blog/2024/10/23/how-to-ace-kcna-kubernetes-and-cloud-native-associate-exam/)

Which project provides serverless capabilities on top of Kubernetes?

A) Istio
B) Knative
C) Linkerd
D) Calico

<details>
<summary>Answer</summary>

**Correct Answer: B)**
Knative is a Kubernetes-based platform for building, deploying, and managing modern serverless workloads. It provides components for serving (request-driven auto-scaling, including scale-to-zero) and eventing (event-driven architectures). Istio (A) is a service mesh. Linkerd (C) is also a service mesh. Calico (D) is a networking and network security solution for Kubernetes.
</details>

---

### Question 63: Envoy Proxy
**Domain:** Container Orchestration
**Confidence:** Inferred from pattern
**Source:** [CNCF Blog — How to Ace KCNA](https://www.cncf.io/blog/2024/10/23/how-to-ace-kcna-kubernetes-and-cloud-native-associate-exam/)

What is Envoy in the cloud-native ecosystem?

A) A container image registry
B) A high-performance edge and service proxy
C) A Kubernetes scheduler plugin
D) A log aggregation tool

<details>
<summary>Answer</summary>

**Correct Answer: B)**
Envoy is a CNCF graduated project that serves as a high-performance, programmable L3/L4 and L7 proxy. It is widely used as the data plane proxy in service meshes like Istio. Envoy handles traffic management, load balancing, observability, and security at the network level. It is not an image registry (A), scheduler plugin (C), or log aggregation tool (D).
</details>

---

### Question 64: Fluentd and Logging
**Domain:** Cloud Native Observability
**Confidence:** Inferred from pattern
**Source:** [moabukar GitHub KCNA](https://github.com/moabukar/Kubernetes-and-Cloud-Native-Associate-KCNA), [DevOpsCube KCNA Study Guide](https://devopscube.com/kcna-study-guide/)

Which CNCF graduated project is commonly used for unified log collection and forwarding in Kubernetes?

A) Prometheus
B) Jaeger
C) Fluentd
D) Grafana

<details>
<summary>Answer</summary>

**Correct Answer: C)**
Fluentd is a CNCF graduated project that provides a unified logging layer. It collects logs from various sources, processes them, and forwards them to multiple destinations (Elasticsearch, S3, Kafka, etc.). Prometheus (A) is for metrics, not logs. Jaeger (B) is for distributed tracing. Grafana (D) is a visualization/dashboard tool, not a log collector.
</details>

---

### Question 65: Serverless Computing Model
**Domain:** Cloud Native Architecture
**Confidence:** Verbatim
**Source:** [moabukar GitHub KCNA](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)

Which computing model does NOT require infrastructure provisioning by the user?

A) EC2 instances
B) Infrastructure as a Service (IaaS)
C) Serverless
D) Bare Metal servers

<details>
<summary>Answer</summary>

**Correct Answer: C)**
Serverless computing abstracts all infrastructure management away from the user. The cloud provider dynamically manages the allocation and provisioning of servers. EC2 (A) requires selecting instance types and managing instances. IaaS (B) provides infrastructure but users still manage VMs and networking. Bare Metal (D) requires full hardware management.
</details>

---

---

## Patterns: Recurring Question Themes

Based on analysis of multiple sources — candidate reports, practice platforms, exam experience blogs, and GitHub study repositories — the following themes consistently appear across KCNA exam questions:

### High-Frequency Topics (appear in 4+ sources)

1. **Kubernetes Architecture (Control Plane vs Worker Node components)** — Questions about which components run where (API server, etcd, scheduler on control plane; kubelet, kube-proxy on worker nodes). This is the single most frequently tested area.

2. **Pod fundamentals** — Smallest deployable unit, multi-container Pods, sidecar pattern, shared resources (network and storage).

3. **Service types and Headless Services** — ClusterIP, NodePort, LoadBalancer, ExternalName, and Headless Services. Know the differences and how to create each type.

4. **Workload resources differentiation** — Deployments vs StatefulSets vs DaemonSets vs Jobs/CronJobs. Candidates must identify the correct controller for a given scenario.

5. **Container runtime evolution** — Docker deprecation, containerd, CRI-O, OCI compliance, runC.

6. **RBAC and Security** — RoleBindings, ClusterRoleBindings, 4Cs of Cloud Native Security, Service Accounts.

7. **Autoscaling** — HPA, VPA, Cluster Autoscaler. Know all three and when to use each.

8. **GitOps and ArgoCD** — Core GitOps principles, ArgoCD as the declarative GitOps tool, Git as single source of truth.

9. **Deployment strategies** — Canary, Blue-Green, Rolling Update, Recreate. Differentiate between them.

10. **Observability pillars** — Logs, Metrics, Traces. Prometheus pull model. OpenTelemetry. Span vs Trace.

### Medium-Frequency Topics (appear in 2-3 sources)

11. **CNCF project ecosystem** — Know graduated projects (Kubernetes, Prometheus, Envoy, Helm, ArgoCD, Fluentd, etcd, CoreDNS, containerd). Maturity levels (Sandbox/Incubating/Graduated).

12. **Service Mesh** — Data plane vs control plane, Envoy as proxy, Istio and Linkerd as implementations.

13. **kubectl commands** — `api-resources`, `get pods -A`, `get pods --all-namespaces`. Focus on what commands accomplish rather than exact syntax.

14. **Namespaces** — Logical partitioning, resource quotas, multi-tenancy.

15. **Twelve-Factor App** — Especially config stored in environment variables and stateless processes.

16. **Serverless computing** — Knative on Kubernetes, no infrastructure provisioning.

17. **Open standards** — OCI, CRI, CNI, CSI. Know what each standard covers.

### Lower-Frequency but Reported Topics

18. **SRE concepts** — SLI, SLO, SLA definitions.
19. **Cloud-native cost management** — Automated approaches, visibility, forecasting.
20. **CI/CD** — Continuous Delivery vs Continuous Deployment distinction.
21. **Open source governance** — Governance board responsibilities, community roles.
22. **etcd** — Minimum members for HA (3), Raft consensus.

---

## Heat Map: Domain Coverage by Reported Questions

```
Domain                              | Weight | Est. Questions | Source Coverage
------------------------------------|--------|----------------|----------------
Kubernetes Fundamentals             |   46%  |  ~27 of 60     | ██████████ HIGH
Container Orchestration             |   22%  |  ~13 of 60     | ████████   HIGH
Cloud Native Architecture           |   16%  |  ~10 of 60     | ██████     MEDIUM
Cloud Native Observability          |    8%  |   ~5 of 60     | ████       MEDIUM
Cloud Native Application Delivery   |    8%  |   ~5 of 60     | ████       MEDIUM
```

### Analysis

- **Kubernetes Fundamentals (46%)** dominates both the exam weight and reported questions. Candidates consistently report heavy coverage of architecture components, Pod basics, Services, workload controllers, and kubectl commands. This is where the most "free points" are — master this domain first.

- **Container Orchestration (22%)** is the second heaviest domain. Security (4Cs, RBAC), service mesh concepts, OCI/CRI/CNI/CSI standards, and networking are frequently reported.

- **Cloud Native Architecture (16%)** covers broader ecosystem knowledge — CNCF projects, microservices vs monolithic, serverless, autoscaling strategies, and the Twelve-Factor App methodology.

- **Cloud Native Observability (8%)** and **Cloud Native Application Delivery (8%)** have lower weights but are still critical for passing. Observability focuses on Prometheus, the three pillars (logs/metrics/traces), and OpenTelemetry. Application Delivery covers GitOps, Helm, deployment strategies, and CI/CD.

### Key Insight from Candidate Reports

Multiple candidates emphasize that the KCNA extends **beyond Kubernetes-specific knowledge**. As noted by William Boyd (Pluralsight): "Don't assume that topics from the curriculum like serverless, autoscaling, and telemetry are viewed purely from the perspective of Kubernetes." The exam tests broad cloud-native understanding, including CNCF ecosystem awareness, open standards, and DevOps/SRE practices.

---

## Sources Consulted

- [VMExam KCNA Sample Questions](https://www.vmexam.com/linux-foundation/linux-foundation-kcna-certification-exam-sample-questions)
- [Exams4Sure KCNA Practice Questions](https://www.exams4sure.com/kcna-practice-questions.html)
- [moabukar GitHub KCNA Questions](https://moabukar.github.io/Kubernetes-and-Cloud-Native-Associate-KCNA/kcna/questions/)
- [moabukar GitHub KCNA Study Notes](https://github.com/moabukar/Kubernetes-and-Cloud-Native-Associate-KCNA)
- [Pluralsight — KCNA Impressions by William Boyd](https://www.pluralsight.com/resources/blog/cloud/impressions-of-the-kubernetes-and-cloud-native-associate-kcna-certification-exam)
- [Kristina Devochko — Passing KCNA](https://www.kristhecodingunicorn.com/post/passing-kcna-certification-exam/)
- [DevOpsCube KCNA Study Guide](https://devopscube.com/kcna-study-guide/)
- [CNCF Blog — How to Ace KCNA](https://www.cncf.io/blog/2024/10/23/how-to-ace-kcna-kubernetes-and-cloud-native-associate-exam/)
- [CNCF KCNA Certification Page](https://www.cncf.io/training/certification/kcna/)
- [PassItExams KCNA Study Guide 2026](https://passitexams.com/study-guide/kcna/)
- [CertifHub KCNA Study Guide 2026](https://blog.certifhub.com/kcna-kubernetes-and-cloud-native-associate-study-guide-2026/)
- [Medium — Adebola Williams KCNA 100% Score](https://medium.com/@williamsadebolah/how-i-aced-the-kcna-exam-with-100-perfect-score-without-losing-my-mind-mostly-3855ab3fb754)
- [GitHub bakavets — How I Passed KCNA/CKAD/CKA/CKS](https://gist.github.com/bakavets/05681473ca617579156de033ba40ee7a)
- [Dev.to — KCNA Exam Guide](https://dev.to/borhanitrash/kubernetes-and-cloud-native-associate-kcna-exam-guide-2e6c)
- [Jayendra Patil — KCNA Learning Path](https://jayendrapatil.com/kubernetes-and-cloud-native-associate-kcna-exam-learning-path/)
