# Q10 & Q11: Cloud-Native Patterns and Synchronous/Asynchronous Processing

**Question**: Explain cloud-native 3-Tier communication patterns on AWS and GCP. Also explain the difference between synchronous and asynchronous processing.

<br/>

## Key Terms

| Term | Description |
|------|-------------|
| **VPC** | Virtual Private Cloud — isolated virtual network in the cloud |
| **PrivateLink** | Private connectivity to AWS services without traversing the internet |
| **VPC Peering** | Direct connection between VPCs |
| **Private Access** | Connecting inside GCP without the internet |
| **Synchronous** | Tasks processed sequentially — the next starts after the previous completes |
| **Asynchronous** | Tasks processed independently in the background |
| **Blocking** | Execution waits until the task completes |
| **Non-blocking** | Execution continues immediately without waiting |

<br/>

## Cloud-Native 3-Tier: AWS

```
User → Route 53 (DNS) → ALB / EKS Ingress → EKS Pod (App Server)
                                                      ↓
                                          VPC Networking (PrivateLink / VPC Peering)
                                                      ↓
                                          Amazon RDS/Aurora + ElastiCache (Redis)
```

| Layer | AWS Service | Role |
|-------|-------------|------|
| **Presentation** | Amazon Route 53 | Resolves the domain to the ELB/EKS Ingress IP |
| **Application** | Amazon EKS + ELB | Routes requests to Pods, handles business logic |
| **Data** | Amazon RDS/Aurora, ElastiCache | DB and Redis on a private network |

- DB and Redis sit in private subnets and are reached only inside the VPC — when they live in another VPC, connect via VPC Peering or PrivateLink; not exposed to the internet
- EKS Pods connect to DB and Redis over the VPC's internal network

<br/>

## Cloud-Native 3-Tier: GCP

```
User → Cloud DNS → GKE Load Balancer / Ingress → GKE Pod (App Server)
                                                          ↓
                                                VPC Private Access
                                                          ↓
                                            Cloud SQL + Memorystore (Redis)
```

| Layer | GCP Service | Role |
|-------|-------------|------|
| **Presentation** | Cloud DNS | Resolves the domain to the GKE Ingress IP |
| **Application** | GKE + Cloud Load Balancer | Routes and processes requests |
| **Data** | Cloud SQL, Memorystore | DB and Redis on a private network |

- Services are placed on a private network via GCP Private Access
- Accessible only from inside the cloud or through a VPN

<br/>

## Synchronous vs Asynchronous Processing

### Synchronous Processing

Tasks execute in order — each task must complete before the next one starts.

| Characteristic | Description |
|----------------|-------------|
| **Blocking** | Each task blocks the next until it completes |
| **Linear Execution** | Runs exactly in code order |
| **Simplicity** | Easy to program and debug |
| **Use Cases** | DB transactions, order-dependent file I/O |

### Asynchronous Processing

Tasks execute independently — the program continues without waiting for completion.

| Characteristic | Description |
|----------------|-------------|
| **Non-blocking** | Tasks start and complete independently |
| **Concurrent Execution** | Multiple tasks in progress at once (parallel execution is a separate concept) |
| **Complexity** | Risk of Race Conditions and Deadlocks |
| **Use Cases** | API requests, file uploads, long-running I/O |

### When to Use Each?

| Use Synchronous | Use Asynchronous |
|-----------------|-----------------|
| When task order matters | When tasks are independent |
| When the previous result is needed by the next task | When throughput and responsiveness matter |
| Simple sequential flows | When background processing is needed |

<br/>

→ [Back to List](EN_CS_Knowledge)
