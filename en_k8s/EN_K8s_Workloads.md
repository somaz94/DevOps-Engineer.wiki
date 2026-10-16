# Kubernetes Workloads & Scheduling

### 8. How Do Kubernetes Autoscalers (HPA/VPA/CA) Differ?

> One-line answer: **HPA adjusts the number of Pods based on metrics (CPU, memory, custom), VPA adjusts a Pod's requests/limits, and Cluster Autoscaler/Karpenter adjust the number of nodes — scaling Pod count, Pod size, and nodes respectively.**

Kubernetes Auto Scaling refers to the ability of a Kubernetes cluster to automatically adjust capacity according to workload. It helps ensure that pods have enough resources to run efficiently while optimizing resource usage to prevent waste.

#### Kubernetes Autoscaler

In general, it is appropriate for stateless servers to use HPA. This is because VPA may have to recreate the pod to change its resources, and there is a limit to the resources (CPU, memory) that one node can have. In-place resize, which changes a pod's resources without recreating it, became stable in Kubernetes 1.35, and VPA uses it in the `InPlaceOrRecreate` mode, but it still recreates the pod when a change cannot be applied in place.

- **HPA (Horizontal Pod Autoscaler)**: Automatically adjusts the number of pods in `Replication Controller, Deployment, ReplicaSet, StatefulSet` based on CPU utilization or metrics. Check the metrics periodically and adjust the number of replicas if the observed metric values deviate from the set target. It is an autoscaler that scales out.
- **VPA (Vertical Pod Autoscaler)**: Automatically adjusts the CPU and memory reservation of Pods to ensure resource efficiency. Updates the container's values based on request resource usage history to ensure that each pod has only enough resources to run effectively. You can recommend changes or configure them to automatically apply these changes. It is an autoscaler that scales up.
- **CA (Cluster Autoscaler)**: Automatically adjusts the size of the Kubernetes cluster itself. If you have pods in your cluster that fail to run due to insufficient resources, you can add more nodes. If node utilization is low and its pods can be scheduled on other nodes, these nodes can be removed.

#### Scale up vs Scale out

Scale up (vertical scaling) and Scale out (horizontal scaling) are strategies used in computing to increase system capacity to handle greater load or demand. Scale up involves increasing the capacity of existing hardware or software, typically by adding more resources like CPU or memory to an existing server. In contrast, Scale out involves adding more nodes or instances to a system, effectively distributing the load across multiple servers or instances. While scale up focuses on making individual components more powerful, scale out emphasizes distributing workloads across a larger infrastructure. These concepts are particularly relevant in cloud computing and data center management.
![Scale UP and Scale Out](./img/Scale_up_out.png)

- Image Reference : https://tecoble.techcourse.co.kr/post/2021-10-12-scale-up-scale-out/

#### Reference

- [Cluster Autoscaler vs Karpenter: Running on ASGs or Replacing Them](https://somaz.tistory.com/530)

---

### 9. What's the Difference Between Liveness, Readiness, and Startup Probes?

> One-line answer: **Liveness restarts the container on failure, Readiness removes the Pod from Service endpoints (cutting traffic) on failure, and Startup delays the Liveness/Readiness checks until a slow-starting app finishes booting.**

Kubernetes probes are a critical component for managing and ensuring the health of Pods within a Kubernetes cluster. This allows Kubernetes to perform regular checks on running containers to determine their health and take appropriate action based on the state of the application.

There are three main probe types that Kubernetes uses:

- **Liveness Probes**: Liveness Probes check whether the container is running properly. If a Liveness Probe fails, Kubernetes terminates the container and starts a new container according to the pod's restart policy. It is used to catch and handle situations where an application is running but cannot proceed (e.g., a deadlock).
- **Readiness Probes**: Readiness Probes check whether the container is ready to start receiving traffic. Containers that fail Readiness Probes do not receive traffic from the Kubernetes Service. This is important to ensure that traffic is only sent to pods that are actually ready to handle traffic, which is especially useful during startup or after a version upgrade.
- **Startup Probes**: Startup Probes are used to determine when a container application has been started. If your pods take a long time to start (e.g. due to a long initialization process), you can use startup probes to prevent the pods from being terminated by the active probe during the startup phase. After the Startup Probe is successful for the first time, it disables itself and the Liveness Probe takes over for subsequent probes.

#### Configuring Probes

Probes can be configured from Ford specifications.

Each probe type supports several ways to perform inspection.

- **HTTP GET**: Kubernetes performs an HTTP GET request to the container. A response code in the range 200 to 399 indicates success. If the connection fails with any other response code or within the time limit, it is treated as a failure.
- **TCP Socket**: Kubernetes attempts to open a TCP socket to the container. Success is indicated by the ability to establish a connection, failure is indicated by the inability to open the socket within the timeout period.
- **exec**: Kubernetes executes commands inside the container. Success is indicated by a return code of 0, and any other return code indicates failure.
- **gRPC** (Kubernetes 1.24+ GA): Performs a gRPC Health Check using the `grpc.health.v1.Health` protocol. Useful for gRPC-native services (game servers, microservices) without needing a separate HTTP `/healthz` endpoint.

```yaml
livenessProbe:
  grpc:
    port: 50051
    service: my-service  # Optional. Omit to check overall server health.
  initialDelaySeconds: 10
  periodSeconds: 10
```

#### Probe Failure Behavior Comparison

| Probe | On Failure | Scope | Recovery |
|-------|-----------|-------|----------|
| Startup Probe | Restart container (per restartPolicy) | Container | kubelet kills and restarts |
| Liveness Probe | Restart container | Container | kubelet kills and restarts |
| Readiness Probe | Remove Pod IP from Endpoint | Service traffic | Auto-restored on probe success |

> **Key difference**: Liveness failure kills the container, Readiness failure only blocks traffic.

#### Configuration Parameters

- **initialDelaySeconds**: Wait time after container start before first probe. Too short → false positives.
- **timeoutSeconds**: Max wait for probe response. Increase for slow I/O operations.
- **failureThreshold**: Consecutive failures before marking as failed. Controls sensitivity.
- **periodSeconds**: Interval between probes. Too short → increased system load.

#### Framework-specific Recommended Values

| Framework | initialDelaySeconds | periodSeconds | timeoutSeconds | failureThreshold |
|-----------|-------------------|--------------|---------------|-----------------|
| Spring Boot | 30~60 | 10 | 5 | 3 |
| Node.js (NestJS, Express) | 5~10 | 5~10 | 3 | 3 |
| Go (net/http) | 3~5 | 10 | 3 | 3 |
| Python (Django, FastAPI) | 10~20 | 10 | 5 | 3 |

> For apps with unpredictable startup times, use a Startup Probe instead of increasing `initialDelaySeconds`.

#### Probe Sequence

Kubernetes probes are configured in a Pod's specification, typically under the .spec.containers[] field. Let's take a look at how each probe type can be configured within a Pod's YAML file and discuss the sequence in which these probes operate.

Here's how the probes might be set up in a Kubernetes deployment manifest:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-application
spec:
  containers:
    - name: my-container
      image: my-image
      ports:
        - containerPort: 8080
      livenessProbe:
        httpGet:
          path: /healthz
          port: 8080
        initialDelaySeconds: 15
        timeoutSeconds: 2
        periodSeconds: 5
        failureThreshold: 3
      readinessProbe:
        httpGet:
          path: /ready
          port: 8080
        initialDelaySeconds: 5
        timeoutSeconds: 1
        periodSeconds: 5
        failureThreshold: 1
      startupProbe:
        exec:
          command:
            - cat
            - /app/initialized
        initialDelaySeconds: 5
        periodSeconds: 5
        failureThreshold: 30
```

- **1. Startup Probe**: When a Pod starts, the Startup Probe begins to check the defined conditions. Until the Startup Probe succeeds, the Liveness and Readiness Probes are disabled. If the Startup Probe does not succeed within the configured timeout and failure thresholds, the container is killed and restarted according to the Pod's restart policy (restartPolicy).
- **2. Readiness Probe**: Once the Startup Probe succeeds, the Readiness Probe starts. The Readiness Probe determines if the container is ready to receive requests. If it fails, the container is removed from the service's load balancer until it passes the readiness check.
- **3. Liveness Probe**: Alongside the Readiness Probe, the Liveness Probe is checking if the container is still running as expected. If the Liveness Probe fails (after the initial delay and within the failure threshold), the container will be restarted.

#### terminationGracePeriodSeconds and Probes

When a Liveness Probe fails, kubelet sends SIGTERM to the container and waits for `terminationGracePeriodSeconds` (default: 30s) before sending SIGKILL.

```
Liveness Probe failure (failureThreshold reached)
    │
    ▼
kubelet → SIGTERM
    │
    ▼
terminationGracePeriodSeconds wait (default 30s)
    │
    ├── App terminates → Clean shutdown
    └── Timeout → SIGKILL forced termination
```

- For apps with in-flight sessions (e.g., game servers), increase `terminationGracePeriodSeconds`.
- Use `preStop` hook to perform connection draining before SIGTERM handling.

#### Best Practices

- **Separate `/healthz` and `/ready` endpoints**: `/healthz` checks process liveness only; `/ready` checks external dependencies (DB, cache).
- **Do not add external dependencies to Liveness Probe**: If DB goes down, Liveness failure would restart all pods — making the situation worse.
- **Startup Probe `failureThreshold × periodSeconds`** must exceed the app's maximum startup time.
- **Readiness-only without Liveness**: Container may stay Running but broken — it is never restarted to recover.
- **Liveness-only without Readiness**: Temporary slowdowns trigger unnecessary restarts instead of traffic rerouting.

#### Reference

- [Kubernetes Probe (Liveness, Readiness, Startup)](https://somaz.tistory.com/110)

---

### 10. How Do You Control Pod Placement in Kubernetes? (Affinity · Taint · Topology)

> One-line answer: **nodeSelector/Node Affinity select nodes, Pod Affinity/Anti-Affinity control placement relative to other Pods, Taint/Toleration isolate nodes, and Topology Spread Constraints distribute Pods evenly across domains.**

Kubernetes allows you to control where pods are deployed within your cluster through several mechanisms:

- NodeSelector
- Affinity
- Taints & Toleration
- Cordon
- Drain

#### 1. **NodeSelector**:

- This is the simplest scheduling constraint in Kubernetes.
- Select nodes using key-value pairs.
- Example:
  ```yaml
  apiVersion: v1
  kind: Pod
  metadata:
    name: nginx
  spec:
    containers:
      - name: nginx
        image: nginx
    nodeSelector:
      disktype: ssd
  ```

#### 2. **Affinity**:

- More advanced than NodeSelector, Affinity sets rules for the placement of specific pods.
- Main types: Node Affinity and Pod Affinity.
- Node Affinity:

  - Can be set as `requiredDuringSchedulingIgnoredDuringExecution` or `preferredDuringSchedulingIgnoredDuringExecution`.
  - Example:
    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: nginx
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: disktype
                    operator: In
                    values:
                      - ssd
      containers:
        - name: nginx
          image: nginx
    ```
  - **requiredDuringSchedulingIgnoredDuringExecution**

    - Defines requirements that must be met for a pod to be scheduled on a node. A pod can only be scheduled on nodes that satisfy these rules.
    - Used when a pod must be placed on specific nodes. For example, if you want to place pods only on nodes with a certain label, you can use this rule.
    - If no node satisfies these rules, the pod will not be scheduled.

  - **preferredDuringSchedulingIgnoredDuringExecution**
    - Informs the scheduler about preferences (but not requirements) for pod scheduling. The scheduler tries to fulfill these preferences as much as possible, but the pod can be scheduled on other nodes if no node meets the criteria.
    - Used to provide more flexibility in pod placement. For example, if you prefer to place a pod on certain nodes, but those nodes are unavailable or not present, you can use this rule to allow the pod to be placed on other nodes as well.
    - If there are nodes that satisfy these preferences, the pod is more likely to be scheduled on those nodes, but it can still be scheduled on other nodes if no preferred nodes are available.
  - In summary, `requiredDuringSchedulingIgnoredDuringExecution` defines strict requirements that must be met for pod scheduling, whereas `preferredDuringSchedulingIgnoredDuringExecution` defines preferred conditions but allows for flexibility in pod scheduling even if these conditions are not met.

- Node Anti-Affinity:

  - Used to distance a pod from nodes with certain attributes or labels.
  - Not a separate API field; implemented with the `NotIn`/`DoesNotExist` operators in `nodeAffinity`.
  - Operates similarly to node affinity but with the opposite goal.
  - Example: In this example, `requiredDuringSchedulingIgnoredDuringExecution` requires the pod to be placed on nodes where disktype is not hdd, meaning only nodes with SSD or other types of disks can host the pod. Additionally, `preferredDuringSchedulingIgnoredDuringExecution` indicates a preference for nodes where cpu is not high, though this is not mandatory. weight signifies the importance of this preference.
    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: mypod
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: disktype
                    operator: NotIn
                    values:
                      - hdd
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 1
              preference:
                matchExpressions:
                  - key: cpu
                    operator: NotIn
                    values:
                      - high
      containers:
        - name: mycontainer
          image: myimage
    ```

- Pod Affinity:

  - Sets rules based on the labels of other pods.
  - Allows for defining both hard affinity and soft affinity rules.
  - Used to place a pod close to other pods.
  - Example: In the `requiredDuringSchedulingIgnoredDuringExecution` example, `mypod` must be placed on the same host (kubernetes.io/hostname) as other pods labeled `app=database`.

  ```yaml
  apiVersion: v1
  kind: Pod
  metadata:
    name: mypod
  spec:
    affinity:
      podAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
                - key: app
                  operator: In
                  values:
                    - database
            topologyKey: "kubernetes.io/hostname"
      containers:
        - name: mycontainer
          image: myimage
  ```

- Pod Anti-Affinity:
  - Used to keep a pod away from other pods with specific labels.
  - Example: In the `requiredDuringSchedulingIgnoredDuringExecution` example, `mypod` must be placed on a different host (kubernetes.io/hostname) than other pods labeled `app=webserver`.
  ```yaml
  apiVersion: v1
  kind: Pod
  metadata:
    name: mypod
  spec:
    affinity:
      podAntiAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
                - key: app
                  operator: In
                  values:
                    - webserver
            topologyKey: "kubernetes.io/hostname"
      containers:
        - name: mycontainer
          image: myimage
  ```

3. **Taints & Toleration**:

   - Taints are applied to specific nodes and reject pods that do not have tolerations.
   - Toleration is set on the pod to allow it to be scheduled on the tainted node.
   - Example of applying a taint:
     ```
     kubectl taint nodes nodeName key=value:effect
     ```
   - Example of setting tolerations:
     ```yaml
     tolerations:
       - key: "key"
         operator: "Equal"
         value: "value"
         effect: "NoSchedule"
     ```

4. **Cordon**:

   - Used to mark a specific node as unschedulable, preventing new pods from being scheduled onto it.
   - Example command:
     ```
     kubectl cordon nodeName
     ```

5. **Drain**:
   - Used for maintenance or decommissioning of a node by removing all pods from it.
   - Respects PodDisruptionBudgets. DaemonSet-managed pods are never evicted; if any exist, the drain does not proceed without `--ignore-daemonsets`.
   - Example command:
     ```
     kubectl drain nodeName
     ```

#### Reference

- [Kubernetes Affinity and Scheduling](https://somaz.tistory.com/84)

---

### 12. What is an Operator? (With Kubernetes)

> One-line answer: **An Operator codifies an application's operational knowledge (install, upgrade, backup, recovery) using a CRD plus a custom controller, automating the Day-2 operations a human used to perform.**

In the Kubernetes ecosystem, an Operator is a method to package, deploy, and manage Kubernetes applications. Kubernetes applications are deployed on Kubernetes and managed using the Kubernetes API and the `kubectl` tooling. Operators adhere to the Kubernetes principle of controllers, which are loops that monitor the state of the cluster and then make or request changes when necessary. An Operator extends Kubernetes to automate the entire lifecycle management of specific applications.

#### Concept and How It Works

Operators are essentially custom controllers with domain-specific knowledge built-in. They know how to deploy, upgrade, configure, recover, and scale specific applications. The Operator pattern aims to encapsulate operational knowledge about how to manage applications in software, automate common tasks, and provide a Kubernetes-native method of application management.

Operators are implemented as a set of custom resources and custom controllers for those resources. A custom resource acts as a configuration schema for the application, and the controller works to ensure that the application's state matches the desired state described by the custom resource.

- **Custom Resource**: Extends the Kubernetes API to allow the creation of new resource types. Custom resources define the desired state of the application.
- **Custom Controllers**: Watch custom resources and, if they detect that the actual state of the application differs from the desired state defined in the custom resource, they take action to reconcile the differences.

#### Lifecycle Management

Operators use Kubernetes' `control loop` concept to manage applications. They continuously monitor the application's state and take application-specific actions to correct any discrepancies with the desired state.

- Automatically deploy applications and potentially backing services.
- Seamlessly handle upgrades and downgrades, including complex stateful applications.
- Manage application configurations and secrets.
- Automatically scale based on load or other metrics.
- Recover from errors, automatically replacing or reconfiguring unhealthy instances.
- Perform backups and restorations.

#### Developing an Operator

There are frameworks and tools available to help develop Operators, such as the Operator Framework, which includes:

- **Operator SDK**: Helps you develop, test, and package Operators.
- **Operator Lifecycle Manager (OLM)**: Manages the Operators on a Kubernetes cluster, taking care of installing, updating, and management of the Operator lifecycle.
- **Operator Metering**: For reporting on the resources an Operator uses.

---

### 14. What is Kubernetes Custom Resource Definitions (CRDs)

> One-line answer: **A CRD extends the Kubernetes API to register custom resource types, letting you manage them like built-in resources via kubectl/API — and it is the foundation for Operators.**

Kubernetes Custom Resource Definitions (CRDs) are a powerful feature that allows you to extend Kubernetes capabilities with custom resources. CRDs enable you to create your own specific resources within a Kubernetes cluster in a manner similar to how standard Kubernetes resources like Pods, Deployments, or Services are handled. This can be incredibly useful for developing custom applications or integrations on top of the Kubernetes platform.

#### What is a Custom Resource?

A custom resource is an extension of the Kubernetes API that is not necessarily available in a default Kubernetes installation. It is a way for you to customize Kubernetes to meet your needs by adding new resources beyond what is provided by default.

#### Why Use CRDs?

CRDs are used for several reasons:

- **Extensibility**: They allow you to extend Kubernetes with your own APIs that can be used with kubectl and other Kubernetes API clients.
- **Flexibility**: You can define new resources that behave like native Kubernetes resources.
- **Integration**: CRDs are useful for building operators which are custom controllers that manage applications and their components based on the custom resource.

#### How Do CRDs Work?

To implement a CRD, you define it using YAML, similar to other Kubernetes resources. This definition specifies a new kind of resource, its name, and its schema. The schema is used to validate the configuration of instances of the CRD (known as custom resources).

Here's a basic structure of a CRD definition:

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  # Name of the CRD
  name: crdtype.mycompany.com
spec:
  # Group name to which the CRD belongs
  group: mycompany.com
  # List of versions
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                myField:
                  type: string
  # Scope of the CRD (Namespaced or Cluster)
  scope: Namespaced
  names:
    # Plural name used in the URL
    plural: crdtypes
    # Singular name used as an alias
    singular: crdtype
    # Kind is the serialized kind of the resource
    kind: CrdType
    # ShortNames allow shorter string to match your resource on kubectl
    shortNames:
      - ct
```

#### Lifecycle and Controllers

After you've defined and applied a CRD in your cluster, you can create and manage its instances like any other resource in Kubernetes. Here's a basic example of a custom resource:

```yaml
apiVersion: mycompany.com/v1
kind: CrdType
metadata:
  name: example-crdtype
spec:
  myField: "Hello, world!"
```

- Typically, a CRD is part of an operator which consists of the CRD itself and a custom controller.
- The controller watches for events related to its custom resources and reacts by creating, updating, deleting, or adjusting the resources accordingly.

#### Best Practices and Considerations

- **Versioning**: It's crucial to version your CRDs carefully and handle upgrades and deprecations thoughtfully to avoid disrupting existing resources.
- **Validation**: Use the OpenAPI schema specifications in your CRD definitions to validate custom resources and ensure they meet your expectations before they are stored in the Kubernetes API.
- **Performance**: Keep an eye on the performance impact of your custom controllers, especially in large-scale clusters.

---

### 15. What is Kubernetes Garbage Collection (GC)?

> One-line answer: **Based on Owner References, when an owner is deleted its dependent objects are cleaned up too — via three cascade policies: Foreground (dependents first), Background (owner first), and Orphan (leave dependents behind).**

The Kubernetes Garbage Collection (GC) is a system that automatically manages resource cleanups, primarily with an emphasis on removing unused objects, such as pods, containers, images, and other Kubernetes resources. There are three main types of Garbage Collection in Kubernetes.

- Garbage Collection of Pods and Controllers
- Container Image Garbage Collection
- Resource Finalizers

#### Kubernetes Garbage Collection Workflow

```mermaid
flowchart TB
    api["API Server"] -- "Receives Updates and Watches" --> ct["Controller"]
    ct -- "Manages Resources" --> rs["ReplicaSet, Deployments, etc."]
    rs -- "Owns" --> pods["Pods"]

    ct -- "Detects Deletions & Updates" --> gc["Garbage Collector"]
    gc -- "Removes Orphans" --> pods

    kubelet["Kubelet"] -- "Manages Pod Lifecycle" --> node["Node"]
    kubelet -- "Performs Image GC" --> img["Container Images"]
```

---

<br/>

## Workload Operations Q&A (StatefulSet / CronJob / DaemonSet)

### Q26. How do you manage a StatefulSet's Headless Service and Persistent Volumes?
- A Headless Service (clusterIP: None) provides per-Pod DNS (pod-0.service.namespace.svc.cluster.local) to access StatefulSet Pods directly.
- volumeClaimTemplates automatically create an independent PVC per Pod and reconnect the same PVC on Pod restart.
- On Pod deletion the PVC is preserved, and by default it also remains after the StatefulSet is deleted (automatic deletion can be configured with `persistentVolumeClaimRetentionPolicy`).
- Ordering guarantee: created sequentially from pod-0, deleted in reverse. podManagementPolicy: OrderedReady (sequential) vs Parallel. Canary updates are possible using partition.


### Q27. What are CronJob's time-zone issues and failure-handling strategy?
- Without `timeZone`, a CronJob follows the time zone of kube-controller-manager (UTC on most managed clusters), so Korea time (KST, UTC+9) must be considered. It can be set explicitly with the `timeZone` field (GA in K8s 1.27).
- concurrencyPolicy: Allow (permit overlap), Forbid (skip until the previous Job finishes), Replace (replace the running Job with the new one).
- startingDeadlineSeconds is the deadline for still starting a Job whose schedule was missed. Failure handling: limit retries with backoffLimit,
- restartPolicy: OnFailure to restart the Pod. Ensuring idempotency is important, and use a distributed lock (Redis, etcd) to prevent duplicate execution.


### Q28. What is a DaemonSet's update strategy and node selection method?
- A DaemonSet runs exactly one Pod on all (or specific) nodes.
- updateStrategy: RollingUpdate (sequential update, controlled by maxUnavailable) vs OnDelete (update on manual deletion).
- RollingUpdate is safe as it updates one at a time.
- Node selection: combine nodeSelector (simple), nodeAffinity (advanced), and tolerations (allow Taints).
- Exclude specific nodes with the `NotIn` operator in `nodeAffinity` (e.g., `kubernetes.io/hostname`).
- Monitoring Agents (node-exporter), CNI, and kube-proxy are deployed as DaemonSets; to include control-plane nodes too, add a Toleration.

---

<br/>

## Reference

- [← Back to EN_Kubernetes](EN_Kubernetes)
