# Kubernetes Storage

### 7. What Are PV, PVC, StorageClass, and CSI, and How Do They Connect?

> One-line answer: **A PV is a cluster-level storage resource and a PVC is a user's storage request; the two bind together. A StorageClass defines the dynamic provisioning method, and CSI is the plugin spec that connects external storage vendors through a standard interface.**

```mermaid
graph TD
    PV("Persistent Volume (PV)")
    PVC("Persistent Volume Claim (PVC)")
    Pod("Pod")
    Retain("Retain Policy")
    Delete("Delete Policy")
    Recycle("Recycle Policy")
    Provisioning("Provisioning")
    Binding("Binding")
    Using("Using")
    Releasing("Releasing")
    Reclaiming("Reclaiming")
    SC("Storage Class")
    Dynamic("Dynamic Provisioning")
    Static("Static Provisioning")
    CSI("CSI-Driver")
    Block("Block Storage")
    File("File Storage")
    Object("Object Storage")

    PV -- "Bound by" --> PVC
    PVC -- "Referenced by" --> Pod

    PV -- "Retain" --> Retain
    PV -- "Delete" --> Delete
    PV -- "Recycle" --> Recycle

    Provisioning -- "leads to" --> Binding
    Binding -- "leads to" --> Using
    Using -- "leads to" --> Releasing
    Releasing -- "leads to" --> Reclaiming

    SC -- "creates" --> PV
    SC -- "Defines provisioning" --> Dynamic
    SC -- "Defines provisioning" --> Static

    CSI -- "Manages" --> Block
    CSI -- "Manages" --> File
    CSI -- "Manages" --> Object

    PVC -- "Can specify" --> SC
    PV -- "Managed by" --> CSI
```

#### Persistent Volumes (PV)

- Persistent Volumes (PV) are storage resources within a cluster, provisioned by an administrator or dynamically using a storage class.
- PVs exist as cluster resources, similar to nodes, and can be claimed by users.

- Key Features:
  - **Life Cycle Independent of Pod**: PVs are independent of the life cycle of individual pods that use them.
  - **Storage Abstraction**: Abstracts the specifics of storage provisioning and usage.
  - **Supports Various Access Modes**: Includes modes like `ReadWriteOnce, ReadOnlyMany, and ReadWriteMany`.
    - `ReadWriteOnce`: Mountable as read-write by a single node.
    - `ReadOnlyMany`: Mountable as read-only by multiple nodes.
    - `ReadWriteMany`: Mountable as read-write by multiple nodes.
    - `ReadWriteOncePod`: Mountable as read-write by a single Pod across the whole cluster (GA in 1.29).

#### Persistent Volume Claims (PVC)

- PVCs are requests for storage made by users, similar to how pods use node resources.
- Key Features:

  - **Storage Request**: Users request specific sizes and access modes.
  - **Binding**: Automatically binds to an appropriate PV in the cluster.
  - **Usage in Pods**: Used as a volume within a pod, referenced by name.

- **persistentVolumeReclaimPolicy**:
  - This field in the PV specifies the action on the volume post-release from the claim.
  - Policies:
    - **Retain**: Default policy for manually created PVs; keeps the volume and preserves data after release.
    - **Delete**: For dynamically provisioned PVs, deletes the volume from the underlying storage upon PVC deletion.
    - **Recycle**: Deprecated. Used to scrub the volume data so it could be reused by a new claim.

##### PV and PVC Lifecycle

- **Provisioning**: PVs can be dynamically provisioned through storage classes or pre-provisioned manually.
- **Binding**: Users create PVCs requesting specific sizes and access modes, which then bind to available PVs.
- **Using**: Once bound, the PVC is used by pods, referencing and mounting the PV as a volume.
- **Releasing**: Users can delete the PVC after use. Depending on the reclaim policy, the PV either becomes available again or is deleted.
- **Reclaiming**: With `Retain` policy, PV remains in the cluster post-PVC deletion. With `Delete`, both PV and related external storage assets are deleted.

#### StorageClass

StorageClass allows administrators to define different "classes" of storage.

- Key Aspects:
  - **Provisioning**: Can be dynamic or static, defining how storage is allocated.
  - **Parameters**: Various parameters depending on the storage provider.
  - **Binding**: PVCs can specify a StorageClass. Only PVs of the same class can bind to a PVC.

##### Container Storage Interface (CSI)

CSI standardizes the exposure of block and file storage systems to workloads in COS like Kubernetes.

- Key Goal: Provide a consistent API for storage solutions, facilitating integration in cloud-native ecosystems.

##### Volume Types in CSI

CSI supports various volume types:

- **Block Storage**: Basic block-level storage, used mainly in performance-critical applications.
- **File Storage**: Shared or dedicated file access, often in shared storage systems.
- **Object Storage**: Stores each object separately, used mainly for unstructured data. Some CSI drivers (e.g., Mountpoint for Amazon S3) can mount it like a file system, but the standard for provisioning buckets is the separate COSI (Container Object Storage Interface).

##### Volume Types Available in Pods

In addition to CSI volume types, pods can use other volume types:

- **hostPath**: Mounts a file/directory from the host node's filesystem into the pod.
- **emptyDir**: A temporary directory shared with the pod's lifespan.

---

<br/>

## Reference

- [← Back to EN_Kubernetes](EN_Kubernetes)
