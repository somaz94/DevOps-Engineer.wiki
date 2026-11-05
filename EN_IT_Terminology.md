# IT Terminology

Essential IT terms for DevOps engineers. Click each link for full details.

<br/>

## Glossary

### Web & Version Control

- **Web 1.0**: Read-only web — information retrieval focused (1990s)
- **Web 2.0**: Participative social web — user-generated content and collaboration (2000s~)
- **Web 3.0**: Decentralized, blockchain-based web — read, write, and execute
- **Git**: Distributed version control system — manage collaboration with branches, merges, and staging
- **Git Flow**: Branch strategy: feature → develop → release → main
- **Trunk-Based Development**: Merge frequently into a single main branch with short-lived feature branches

### Development Methodologies

- **Agile**: Iterative and incremental software development methodology (Scrum, Kanban)
- **Scrum**: Agile framework based on Sprints (Product Owner, Scrum Master, Dev Team)
- **Sprint**: Scrum's iterative development cycle (typically 1–4 weeks)
- **Kanban**: Agile methodology that visualizes workflow on a board

### DevOps Core Concepts

- **API (Application Programming Interface)**: Interface for communication between software components
- **REST API**: Stateless API design based on HTTP methods
- **SSO (Single Sign-On)**: Authenticate once to access multiple systems
- **JWT (JSON Web Token)**: Self-validating auth token with Header.Payload.Signature structure
- **IaC (Infrastructure as Code)**: Define and manage infrastructure as code (Terraform, Ansible)
- **CI (Continuous Integration)**: Automatically build and test on every code change
- **CD (Continuous Delivery/Deployment)**: Automatically deploy to staging/production
- **APM (Application Performance Monitoring)**: Real-time monitoring of app performance and availability (Datadog, New Relic)

### SRE & Incident Response

- **MTTR (Mean Time To Recovery)**: Average time from failure start to full recovery
- **MTTD (Mean Time To Detect)**: Average time from failure occurrence to detection
- **MTBF (Mean Time Between Failures)**: Average uptime between failures — a reliability indicator
- **Postmortem**: Post-incident analysis document — timeline, root cause, and prevention actions
- **RCA (Root Cause Analysis)**: 5 Whys, Fishbone, Fault Tree
- **Blameless Postmortem**: Culture of finding system flaws, not blaming people
- **SLI / SLO / SLA**: Service level indicator / objective / agreement — measured / internal target / external promise
- **Error Budget**: 100% − SLO — the allowed downtime
- **SPOF (Single Point of Failure)**: A component whose failure brings down the whole system
- **Runbook**: Operations manual — step-by-step incident response procedures
- **Toil**: Repetitive operational burden — manual work that could be automated
- **Observability**: Infer internal state by cross-referencing Logs + Metrics + Traces
- **OpenTelemetry (OTel)**: CNCF standard for unified observability data collection

### Security

- **Zero Trust**: "Never trust, always verify" — authenticate and authorize every request regardless of network location
- **DevSecOps**: Shift-left security culture integrating security across the whole pipeline
- **Least Privilege**: Grant only the minimum permissions needed for a task
- **RBAC (Role-Based Access Control)**: Assign permissions to roles, not individual users
- **mTLS (Mutual TLS)**: Two-way certificate verification between client and server
- **OAuth 2.0 / OIDC**: Delegated authorization (OAuth) / authentication layer on top (OIDC) — the standard basis for SSO and JWT
- **Secret Management**: Securely store and inject tokens, keys, and passwords (Vault, Sealed Secrets)
- **SBOM (Software Bill of Materials)**: Inventory of software components — supply-chain vulnerability tracking
- **Supply Chain Security**: Build, signing, and verification integrity (SLSA, Sigstore/cosign)
- **SAST / DAST**: Static code analysis / dynamic runtime analysis
- **CVE / CVSS**: Public vulnerability identifier / severity score (0–10)

### Deployment Strategies

- **Blue-Green Deployment**: Maintain two environments (Blue/Green) and switch traffic at once
- **Canary Deployment**: Deploy to a small slice of traffic first, then expand gradually
- **Rolling Update**: Replace instances in batches for zero-downtime deployment (Kubernetes Deployment default: maxSurge and maxUnavailable of 25% each)
- **Feature Flag**: Decouple deploy from release — control exposure with a runtime toggle after deploying code
- **GitOps**: Declarative deployment with Git as the single source of truth (ArgoCD, Flux)
- **Progressive Delivery**: Metric-driven automated analysis with gradual rollout and auto-rollback

### Reliability Patterns

- **Circuit Breaker**: Stop cascading failures — block calls once a failure threshold is exceeded
- **Rate Limiting**: Cap requests per unit time (Token Bucket, Leaky Bucket)
- **Idempotency**: Sending the same request multiple times yields the same result
- **Graceful Shutdown**: Finish in-flight requests before terminating safely (handle SIGTERM)
- **Retry & Backoff**: Retry with exponential backoff and jitter to avoid thundering herd
- **Chaos Engineering**: Inject failures deliberately to surface weaknesses ahead of time

### Architecture

- **Monolith vs Microservices**: A single deployment unit vs a set of small, independently deployable services
- **Serverless / FaaS**: Run per-event without managing servers (Lambda, Cloud Run functions)
- **12-Factor App**: Twelve design principles for cloud-native apps
- **API Gateway**: Single client entry point — unified routing, auth, and rate limiting
- **Service Mesh**: Infrastructure layer for service-to-service communication (Istio, Linkerd)
- **Event-Driven Architecture**: Asynchronous, event-based communication (Kafka, RabbitMQ)
- **Appliance**: Hardware/software integrated device optimized for a specific purpose

<br/>

## Q&A List

### Q1-Q2: Web Evolution & Git

Covers the progression from Web 1.0 (read-only) → Web 2.0 (participative) → Web 3.0 (decentralized), and Git's distributed architecture, key commands (commit, branch, merge, rebase), and branching strategies like Git Flow.

→ [Details](EN_IT_Web_Git)

---

### Q3-Q5: Development Methodologies

Explains the Appliance concept, core principles of the Agile framework, and Scrum components (Sprint, Product Backlog, Retrospective) with practical application examples.

→ [Details](EN_IT_Dev_Methods)

---

### Q6-Q11: DevOps Core Concepts

Covers how APIs work and REST design principles, SSO authentication flow, JWT token structure and security considerations, IaC tool comparison (Terraform, Ansible, Pulumi), CI/CD pipeline setup, and APM monitoring strategies.

→ [Details](EN_IT_DevOps)

---

### Q12-Q16: SRE & Incident Response

Covers core incident metrics (MTTR, MTTD, MTBF) and the availability formula, Postmortem / RCA / Blameless culture, SLO/SLI/SLA and Error Budget, SPOF (single point of failure) removal / Runbook / Toil, and the three pillars of Observability (Logs, Metrics, Traces) with the OpenTelemetry standard.

→ [Details](EN_IT_SRE)

---

### Q17-Q22: Security

Covers Zero Trust core principles and application, RBAC / Least Privilege / IAM, mTLS / PKI-based encrypted communication, OAuth 2.0 / OIDC authentication and authorization flows, Secret Management (Vault) strategies, supply-chain security (SBOM, SLSA, Sigstore) with SAST/DAST and CVE/CVSS, and the DevSecOps shift-left culture.

→ [Details](EN_IT_Security)

---

### Q23-Q26: Deployment Strategies

Covers the trade-offs of Blue-Green, Canary, and Rolling Update strategies, decoupling deploy from release with Feature Flags, the declarative deployment model of GitOps (ArgoCD, Flux), and metric-driven automated analysis and rollback in Progressive Delivery.

→ [Details](EN_IT_Deploy)

---

### Q27-Q30: Reliability Patterns

Covers stopping cascading failures with Circuit Breakers and preventing overload with Rate Limiting, ensuring Idempotency and retry safety, Graceful Shutdown / Retry-Backoff / jitter, and surfacing weaknesses ahead of time with Chaos Engineering.

→ [Details](EN_IT_Reliability)

---

### Q31-Q35: Architecture

Covers the trade-offs between Monolith and Microservices, the execution model and limits of Serverless/FaaS, the twelve principles of the 12-Factor App, the division of roles between API Gateway and Service Mesh, and the asynchronous communication patterns of Event-Driven Architecture.

→ [Details](EN_IT_Architecture)

<br/>

## Reference

- [Git Official Docs](https://git-scm.com/doc)
- [Agile Manifesto](https://agilemanifesto.org/)
- [Terraform Official Docs](https://developer.hashicorp.com/terraform/docs)
- [Google SRE Book (free)](https://sre.google/sre-book/table-of-contents/)
- [OpenTelemetry Official Docs](https://opentelemetry.io/docs/)
- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [The Twelve-Factor App](https://12factor.net/)
- [OpenGitOps Principles](https://opengitops.dev/)
