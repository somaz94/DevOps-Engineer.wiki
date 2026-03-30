# EN CS Knowledge

A summary of Computer Science concepts for DevOps engineers. Click each link for full details.

<br/>

## Glossary

| Term | Description |
|------|-------------|
| **DOM** | Document Object Model — tree representation of HTML |
| **MSA** | Microservice Architecture — loosely coupled independent services |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **Process** | Running instance of a program with its own memory space |
| **Thread** | Lightweight execution unit within a process, sharing memory |
| **Stack** | LIFO data structure — last in, first out |
| **Queue** | FIFO data structure — first in, first out |
| **StatefulSet** | Kubernetes object for stateful apps with stable identity and storage |
| **GitOps** | Operational model using Git as the Single Source of Truth |
| **Clean Architecture** | Design separating business logic from external interfaces |
| **3-Tier Architecture** | Presentation, Application, and Data layers |
| **Synchronous** | Tasks execute sequentially; each waits for the previous |
| **Asynchronous** | Tasks run independently in the background |

<br/>

## Q&A Summary

**Q1. How Web Browsers Work**

Browser resolves DNS → TCP 3-Way Handshake → HTTP Request/Response → parse HTML/CSS/JS → build DOM + CSSOM → Render Tree → Layout → Paint → Composite.
→ [Details](EN_CS_Browser)

<br/>

**Q2. What is Microservice Architecture (MSA)?**

Applications split into small, independently deployable services. Each service owns its data and logic. Supports independent scaling, tech flexibility, and resilience.
→ [Details](EN_CS_MSA)

<br/>

**Q3. What is DNS?**

DNS converts domain names to IP addresses via a hierarchy: Root → TLD → Authoritative DNS server. Results are cached locally for performance.
→ [Details](EN_CS_DNS)

<br/>

**Q4 & Q5. Program, Process, and Thread**

Program = static code. Process = running instance with isolated memory. Thread = lightweight unit within a process sharing memory. Key words: Isolation (Process), Concurrency (Thread).
→ [Details](EN_CS_Process_Thread)

<br/>

**Q6. Stack and Queue**

Stack = LIFO — used for call stack, DFS, undo. Queue = FIFO — used for BFS, scheduling, message queues. Both support O(1) push/pop and enqueue/dequeue.
→ [Details](EN_CS_Stack_Queue)

<br/>

**Q7. StatefulSets and Stateless Applications**

StatefulSet gives each Pod a stable name, DNS, and dedicated PVC. Stateless Deployments use random Pod names and shared/no storage. Use StatefulSet for DBs and messaging systems.
→ [Details](EN_CS_StatefulSet)

<br/>

**Q8. What is GitOps?**

GitOps uses Git as the single source of truth. ArgoCD polls Git, diffs against cluster state, and auto-applies changes (Reconciliation Loop). Supports self-healing and rollback via `git revert`.
→ [Details](EN_CS_GitOps)

<br/>

**Q9 & Q12. Clean Architecture and 3-Tier Architecture**

Clean Architecture layers: Entities → Use Cases → Interface Adapters → Frameworks & Drivers. 3-Tier: Presentation → Application → Data. Modern frameworks (Spring Boot, Django) embed the app server.
→ [Details](EN_CS_Architecture)

<br/>

**Q10 & Q11. Cloud-Native Patterns and Sync vs Async**

AWS 3-tier: Route 53 → ALB/EKS → RDS/ElastiCache via PrivateLink. GCP: Cloud DNS → GKE LB → Cloud SQL/Memorystore via Private Access. Sync = blocking/sequential; Async = non-blocking/concurrent.
→ [Details](EN_CS_Cloud_Native)

<br/>

## Reference

- [← Back to Home](Home)
