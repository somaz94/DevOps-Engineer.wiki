# Kubernetes Basics

A practical introduction to Kubernetes — why it exists, its core components, and how a Pod is created from `kubectl` to a running container.

### Why Use Kubernetes?

> One-line answer: **It is a container orchestration platform that automates deployment, scaling, and recovery — providing self-healing, autoscaling, load balancing, declarative configuration, and zero-downtime rollouts/rollbacks to remove the burden of operating containers at scale.**

Kubernetes is an open-source container orchestration platform designed to automate the deployment, scaling, and operation of application containers. Developed by Google and now maintained by the Cloud Native Computing Foundation, Kubernetes offers several key advantages:

- **Container Orchestration**:
  - Efficiently manages the lifecycle of containers, handling deployment, scaling, and termination across machine clusters. This simplifies running applications in containers that are isolated and bundle their own dependencies.
- **Scalability**:
  - Enables automatic scaling of applications up and down using simple commands, UI, or automatically based on CPU usage.
- **Load Balancing**:
  - Distributes network traffic to ensure stable deployment, preventing single points of failure in your application.
- **High Availability**:
  - Ensures application availability through features like automatic bin packing, self-healing, replication, and horizontal scaling.
- **Automated Rollouts and Rollbacks**:
  - Allows you to define a desired state for deployed containers and change the actual state to the desired state at a controlled rate, including creating new containers, removing existing ones, and replacing all resources.
- **Service Discovery and Load Balancing**:
  - Exposes containers using DNS names or their IP addresses. If traffic to containers is high, Kubernetes can load balance and distribute network traffic.
- **Storage Orchestration**:
  - Automatically mounts any storage system, including local storages and public cloud providers.
- **Secret and Configuration Management**:
  - Manages sensitive information like passwords, OAuth tokens, and SSH keys, allowing you to deploy and update secrets and application configurations without rebuilding container images or exposing secrets in stack configurations.

#### What is Container Orchestration?

Container orchestration is the automatic management of the container lifecycle, encompassing a variety of activities such as deployment, scaling, networking, and lifecycle management of containers.
In other words, container orchestration refers to the process of constructing tasks of individual components and application layers.

##### Importance of Container Orchestration

- **Efficiency**: Manages and scales a large number of containers efficiently.
- **Load Balancing**: Automatically distributes load and traffic among containers.
- **High Availability**: Prevents downtime by managing container replicas and replacements.

##### Key Components in Container Orchestration

- **Container**: A lightweight, standalone executable package that includes everything needed to run software.
- **Pod**: The smallest deployable unit in Kubernetes that can host one or more containers.
- **Node**: A worker machine in Kubernetes, which could be either a VM or a physical machine, depending on the cluster.
- **Cluster**: A set of nodes running containerized applications managed by Kubernetes.

##### Other Container Orchestration Tools

In addition to Kubernetes, there are tools like Docker Swarm and Apache Mesos that also provide orchestration capabilities.

#### Reference

- [Kubernetes components and Pod creation flow](https://somaz.tistory.com/263)

---

### 2. What are Kubernetes components?

> One-line answer: **The Control Plane (kube-apiserver, etcd, kube-scheduler, kube-controller-manager) acts as the cluster's brain, while each node's kubelet, kube-proxy, and container runtime actually run and connect the Pods.**

Kubernetes is a system for managing containerized applications across clusters of machines.
It uses a variety of resources and components to handle various aspects of application deployment and management.
Within Kubernetes, the `kube-system` namespace contains several important system Pods that play important roles in a Kubernetes cluster.

#### Control Plane Components

##### kube-apiserver

- Responsible for central control of the entire Kubernetes cluster.
- It provides Kubernetes APIs for use by internal system components as well as external users.
- When a Pod is created, `kube-apiserver` processes requests and stores Pod information in the etcd database.

##### etcd

- A consistent, highly available key-value store that serves as Kubernetes' backing store for all cluster data.
- When a Pod is created, its configuration and state are stored in `etcd`, so the cluster state is maintained and can be recovered in the event of a failure.

##### kube-scheduler

- It watches for newly created Pods that do not have assigned nodes and selects which nodes to run based on various scheduling criteria, including resource requirements, affinity specifications, data locality, and workload-to-workload.
- After a Pod is created, `kube-scheduler` assigns it to the appropriate node.

##### kube-controller-manager

- Runs a controller process with background threads that handle routine tasks in the cluster.
- When creating a Pod, the relevant controller in `kube-controller-manager` checks whether the actual state of the Pod matches the desired state specified by the user.

#### Node component

##### kubelet

- The kubelet running on each node in the cluster is responsible for ensuring that containers are running in Pods.
- When a Pod is scheduled on a node, the kubelet on that node receives a request from `kube-apiserver` and starts the container specified in the Pod.

##### kube-proxy

- It runs on each node and is a network proxy, maintaining network rules that allow network communication to Pods from network sessions inside or outside the cluster.
- When a Pod is created, `kube-proxy` updates the node's network rules to allow IP forwarding to the Pod's IP address.

##### DNS service (ex: CoreDNS)

- Provides a DNS service for your Kubernetes cluster, translating service and pod names into IP addresses.
- When a Pod is created, it gets an IP address and DNS name. `CoreDNS` updates records to make Pods accessible via their DNS names within the cluster.

##### Container Runtime

- Container runtime is software responsible for running containers.
- Supports CRI-compliant container runtimes such as containerd and CRI-O.

##### Addon

- `Addon` implements cluster functions using Kubernetes resources (daemonset, deployment, etc.).
- Because it provides cluster-level functionality, the namespace resource for the add-on belongs to the kube-system namespace.

#### Reference

- [Kubernetes components and Pod creation flow](https://somaz.tistory.com/263)

---

### 3. How Does Kubernetes Create a Pod? (End-to-End Flow)

> One-line answer: **kubectl apply → kube-apiserver receives it and stores it in etcd → controller-manager creates Pods per the replica count → scheduler selects a node → kubelet runs the container via CRI → the Pod phase becomes Running once containers start, and Ready once the readiness probe passes.**

1. **kubectl (Execute)**:

   - User executes `kubectl apply -f k8s-deployment.yml`.
   - Converts YAML to JSON and sends to kube-apiserver.

2. **kube-apiserver (Processing)**:

   - Receives deployment request.
   - Stores deployment details in Kubernetes database.

3. **etcd (Data Storage)**:

   - Stores configuration and state information.
   - Notifies kube-controller-manager when deployment resources are updated.

4. **kube-controller-manager (Resource Creation)**:

   - Creates Pod resources based on deployment's replica count.

5. **kube-scheduler (Scheduling)**:

   - Monitors unscheduled pods; assesses node health.
   - Selects optimal node and updates `nodeName` in Pod spec.

6. **kubelet (Node-Level Execution)**:

   - Running on each worker node.
   - Checks for and runs containers in assigned pods.
   - Executes tasks per control plane instructions.

7. **Container Runtime Interface (CRI) Daemon (Container Creation)**:

   - Invoked by kubelet to create containers in the pod.

8. **kubelet (Status Update)**:
   - Performs readiness and liveness probes.
   - Once the readiness check passes, the Pod's `Ready` condition becomes `True` (the phase is already `Running` when containers start).

#### Reference

- [Kubernetes components and Pod creation flow](https://somaz.tistory.com/263)

---

<br/>

## Core Concepts Q&A (Q1-Q10)

### Q1. Explain the main Kubernetes components and the full Pod creation flow.
- It consists of the Control Plane (kube-apiserver, etcd, kube-scheduler, kube-controller-manager) and Node components (kubelet, kube-proxy, Container Runtime, CoreDNS).

#### Pod creation flow:
- kubectl request →
- kube-apiserver stores it in etcd →
- kube-controller-manager creates the Pod resource →
- kube-scheduler selects a suitable node →
- the node's kubelet calls the CRI daemon →
- the container is created →
- kubelet updates the status to kube-apiserver →
- the final state is stored in etcd.


### Q2. Explain the relationship between RBAC and API Groups, and how does a ServiceAccount work?
- RBAC provides fine-grained access control per API Group (Core Group, Named Group).
- A Role defines verbs (get, list, create, etc.) on resources of a specific API Group, and a RoleBinding assigns it to a ServiceAccount.
- A ServiceAccount is the authentication credential for a Pod to communicate with the API server, containing a Token (JWT), ca.crt (CA certificate), and Namespace. Since K8s 1.24, Secret-based long-lived tokens are no longer auto-created; Pods automatically receive short-lived tokens from the TokenRequest API via a projected volume.


### Q3. How do you strengthen Secret management, and what is the role of the External Secrets Operator?
- Since Secrets are base64-encoded (not encrypted), enabling etcd encryption, minimizing RBAC permissions, and mounting into Pods only when necessary are essential.
- The External Secrets Operator integrates with external secret stores like AWS Secrets Manager, HashiCorp Vault, and GCP Secret Manager to synchronize K8s Secrets, supporting centralized management and automatic rotation.


### Q4. What is the difference between a Service's ExternalTrafficPolicy and InternalTrafficPolicy, and their use scenarios?
- ExternalTrafficPolicy controls external traffic routing. Cluster (default) distributes across all nodes but loses the source IP, while Local routes only to nodes with a Pod, preserving the source IP but causing imbalance.
- InternalTrafficPolicy (K8s 1.22+) applies the same policy to in-cluster traffic; when set to Local, it sends traffic only to Pods on the same node, reducing network hops.


### Q5. Explain the PV Reclaim Policy and the Storage Class Volume Binding Mode.
- The `Reclaim Policy` is how a PV is handled after its PVC is deleted.
- `Retain` (manual cleanup, data preserved), Delete (automatic deletion, the default for dynamic provisioning), Recycle (Deprecated, basic scrub-and-reuse).
- The `Volume Binding Mode` has Immediate (binds as soon as the PVC is created) and WaitForFirstConsumer (binds after Pod scheduling, considering topology constraints).
- `WaitForFirstConsumer` optimizes performance in multi-AZ environments by creating the volume in the same AZ as the Pod.


### Q6. Explain HPA's metric types and scaling algorithm.
- HPA supports Resource Metrics (CPU/Memory), Custom Metrics (Prometheus, etc.), and External Metrics (external systems).

#### Scaling algorithm:
- desiredReplicas = ceil[currentReplicas * (currentMetricValue / targetMetricValue)].
- stabilizationWindowSeconds prevents flapping, the behavior setting controls scale up/down speed, and when multiple metrics are used, the largest replica count is chosen.

- KEDA (Kubernetes Event-Driven Autoscaling) supports event-driven 0→N scaling.


### Q7. What is the optimal configuration strategy for Liveness, Readiness, and Startup Probes?
- The Startup Probe is for slow-starting applications; instead of a long initialDelaySeconds, set failureThreshold × periodSeconds above the startup time; it disables the Liveness probe until it succeeds.
- The Liveness Probe detects application deadlocks; set failureThreshold to 3 or more to prevent false positives.
- The Readiness Probe checks readiness to receive traffic; treat failure immediately (failureThreshold=1) so traffic does not reach unhealthy Pods.
- For all probes, set timeoutSeconds longer than the application's response time.

#### Handler Types
- **HTTP GET**: An HTTP request to a specified path. Success on a 200–399 response.
- **TCP Socket**: Attempts a TCP connection to a specified port. Passes on a successful connection.
- **Exec**: Runs a command inside the container. Success on exit code 0.
- **gRPC** (K8s 1.24+ GA): Health check via the `grpc.health.v1.Health` protocol. Usable by gRPC-native services without a separate HTTP endpoint.

#### Probe Failure Behavior

| Probe | Failure Action | Scope | Recovery |
|-------|---------------|-------|----------|
| Startup | Container restart (restartPolicy) | Container | kubelet kill → restart |
| Liveness | Container restart | Container | kubelet kill → restart |
| Readiness | Remove Pod IP from Endpoint | Service traffic | Auto-restored on success |

> **Key difference**: Liveness failure → container restart, Readiness failure → traffic blocked only.

#### Configuration Parameters
- **initialDelaySeconds**: Wait time after container start before the first probe. Too short causes false positives.
- **timeoutSeconds**: Maximum wait for a probe response. Allow enough for slow I/O operations.
- **failureThreshold**: Number of consecutive failures. The key to tuning sensitivity.
- **periodSeconds**: Probe execution interval. Too short increases system load.

#### Framework-specific Recommended Values

| Framework | initialDelaySeconds | periodSeconds | timeoutSeconds | failureThreshold |
|-----------|-------------------|--------------|---------------|-----------------|
| Spring Boot | 30~60 | 10 | 5 | 3 |
| Node.js | 5~10 | 5~10 | 3 | 3 |
| Go | 3~5 | 10 | 3 | 3 |
| Python (Django, FastAPI) | 10~20 | 10 | 5 | 3 |

#### Best Practices
- Separate the `/healthz` (process liveness) and `/ready` (including external dependencies) endpoints.
- Do not put external dependencies (DB, Redis) in the Liveness Probe — an external outage would cause unnecessary restarts.
- The Startup Probe's `failureThreshold × periodSeconds` must exceed the app's maximum startup time.
- On Liveness failure, kubelet processes SIGTERM → waits `terminationGracePeriodSeconds` → SIGKILL.


### Q8. How do you use Node Affinity's requiredDuringSchedulingIgnoredDuringExecution vs preferredDuringSchedulingIgnoredDuringExecution in practice?
- required is a hard constraint; if the condition is unmet, the Pod stays Pending. Use it for GPU nodes, specific instance types, and regulatory compliance.
- preferred is a soft constraint; even if unmet, the Pod is scheduled to another node, with priority set by weight.
- Use it for cost optimization (prefer Spot instances), performance optimization (prefer SSD nodes), and regional preference.
- Combine it with Pod Anti-Affinity to ensure high availability.


### Q9. What are the optimal maxUnavailable and maxSurge values in a Deployment's RollingUpdate strategy?
maxUnavailable is the ratio of Pods that can be unavailable during an update, and maxSurge is the ratio of extra Pods that can be created. The defaults (25%, 25%) suit typical situations.

Fast deploy: maxSurge=100%, maxUnavailable=0 (needs 2× resources, zero downtime). Resource-constrained: maxSurge=0, maxUnavailable=1 (slow but no extra resources).
- Blue-Green-like: maxSurge=100%, maxUnavailable=0, then terminate the old version once complete.
- Canary: adjust the replica count and exceeding progressDeadlineSeconds only marks the Deployment Progressing=False — Kubernetes does not roll back automatically, so roll back manually (or with Argo Rollouts).


### Q10. What is the relationship between the preStop Hook and terminationGracePeriodSeconds in a Graceful Shutdown?

#### Pod termination flow:
- ① preStop Hook runs (blocking) →
- ② SIGTERM is sent →
- ③ waits terminationGracePeriodSeconds (default 30s) →
- ④ SIGKILL force-kill on timeout. The preStop Hook is used for load balancer deregistration, waiting for in-flight requests to complete, and connection cleanup.

Since the preStop execution time is also counted within terminationGracePeriodSeconds, set it to 60 seconds or more considering the total cleanup time. Add a sleep to allow time for Endpoint update propagation.

---

<br/>

## Reference

- [← Back to EN_Kubernetes](EN_Kubernetes)
