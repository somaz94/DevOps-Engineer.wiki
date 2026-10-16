# Kubernetes RBAC, Security & Service Account

### 4. How Do Kubernetes API Groups and RBAC Work?

> One-line answer: **The API is split into the Core (`''`) and Named API Groups, and RBAC binds a Role/ClusterRole (a set of permissions) to subjects (User, Group, ServiceAccount) via a RoleBinding/ClusterRoleBinding to control "who can do what."**

#### API Group

The Kubernetes API Group is a way to organize Kubernetes API resources. API groups categorize related resources and allow for efficient version management.

Kubernetes API is broadly divided into Core Group and Named Group.
![Kubernetes API Group](./img/Kubernetes_API_Group.png)

- Image Reference : https://cloud.redhat.com/blog/kubernetes-deep-dive-api-server-part-1

##### 1. Core Group

The Core Group contains basic Kubernetes resources and is identified with an empty string ("") as the API group name. This group includes essential Kubernetes resources like Pods, Services, ReplicationControllers, Nodes, and Namespaces.

For example, to set permissions for the `pods` resource in the Core Group, use:

```yaml
apiGroups: [""]
resources: ["pods"]
```

##### 2. Named Group

The Named Group consists of API groups with specific names other than the Core Group. This group includes resources related to applications, security, configuration, and various extensions. Examples of Named Groups are apps, networking.k8s.io, rbac.authorization.k8s.io, etc. (`extensions` is a removed legacy group).

For instance, to set permissions for the deployments resource in the apps API group, use:

```yaml
apiGroups: ["apps"]
resources: ["deployments"]
```

<br/>

#### RBAC (Role Based Access Control)

Kubernetes RBAC (Role-Based Access Control) is a security mechanism(Authorization) that provides access to resources in a Kubernetes cluster to users or groups. RBAC ensures secure protection of cluster resources by assigning minimal necessary permissions to specific users.

In Kubernetes, RBAC is implemented using four elements: `Role, ClusterRole, RoleBinding, and ClusterRoleBinding.`

##### 1. Role

A Role defines access rights to resources within a specific namespace in Kubernetes. It specifies the types of resources to set permissions for and the operations (e.g., get, list, create, update, etc.) included in those permissions.

Example Role definition:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: gitlab-runner-role
rules:
  - apiGroups: ["extensions", "apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: [""]
    resources: ["pods", "services", "secrets", "pods/exec", "serviceaccounts"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
```

Permissions for the deployments resource in the extensions and apps API groups include operations like get, list, watch, create, update, patch, and delete.
For resources in the core API group, similar operations are granted, including pods/exec for executing commands in containers within a pod.

##### 2. RoleBinding

RoleBinding links the permissions defined in a Role to a user, group, or service account. It essentially assigns the permissions of a Role to specific users or groups. RoleBinding is namespace-specific.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: gitlab-runner-role-binding
subjects:
  - kind: ServiceAccount
    name: default
roleRef:
  kind: Role
  name: gitlab-runner-role
  apiGroup: rbac.authorization.k8s.io
```

#### Reference

- [What is the Kubernetes API Server, Group / RBAC?](https://somaz.tistory.com/199)

---

### 5. What Is a Kubernetes Secret and How Do You Manage It Securely?

> One-line answer: **A Secret stores sensitive data (passwords, tokens, certificates) separately from application code and mounts it as files or env vars — but it is base64-encoded (not encrypted) by default, so it needs etcd encryption at rest, RBAC access restriction, and External Secrets integration.**

Kubernetes secrets are utilized to securely store sensitive data like passwords, API keys, tokens, or certificates within a Kubernetes cluster. They aid in isolating sensitive information from application code and configuration files. Secrets can be mounted as files or environment variables for use by pods and containers in your cluster.

Kubernetes Secret types:

- Opaque Secrets
- Service account token Secrets
- Docker config Secrets
- Basic authentication Secret
- SSH authentication secrets
- TLS secrets
- External Secrets (not a built-in type; created by External Secrets Operator syncing from an external store)

#### Reference

- [What is a Kubernetes Secret?](https://somaz.tistory.com/220)

---

### 11. What Layers Does Kubernetes Security Defend?

> One-line answer: **It combines Security Context (runAsNonRoot, readOnlyRootFilesystem, capability drop), Pod Security Standards, NetworkPolicy, and least-privilege RBAC to defend the container, Pod, network, and authentication layers in depth.**

Kubernetes is an open-source platform for managing container-based applications and services.

#### Cluster Security

- **API Server Security**: The API server is the core of the Kubernetes cluster and must be protected through appropriate authentication, authorization, and authorization.
- **Node Security**: Nodes are part of a cluster, and access to them must be strictly controlled.
- **Network Policy**: Implementing a network policy is necessary to control communication between pods.

#### Container Security

- **Image Security**: Insecure container images may contain vulnerabilities; therefore, security must be maintained through image scanning and signing.
- **Container Isolation**: Each container must be isolated and use resource limitations to prevent affecting other containers and services.
- **Security Context**: Use the security context to control the permissions and capabilities of containers.

#### Access Control

Access control in Kubernetes is divided into authentication and authorization for API access.

##### Authentication

- **X.509 Client Certs**: Authentication using CA crt (Certificate Authority certificate), Client crt (client certificate), and Client key (client private key) in kubeconfig.
- **kubectl**: Manages multiple clusters (kubeconfig) - refers to clusters, users, and certificates/keys in contexts.
- **ServiceAccount**: each namespace has a `default` ServiceAccount; Pods get the CA crt and token through a projected volume (no auto-created Secret since 1.24).

##### Authorization

- **Authorization Methods**: RBAC (Role, RoleBinding), ABAC, Webhook, Node Authorization.
- **RBAC**: Role-based permission management, separate declaration of users and roles, binding them together, assigning permissions to users, and managing through kubectl or API.
  - Namespace/Cluster - Role/ClusterRole, RoleBinding/ClusterRoleBinding, Service Account.
  - Role - (RoleBinding role binding) - Service Account: RoleBinding connects the role and service account.
  - Role (privileges of resources within the namespace) vs. ClusterRole (privileges of resources at the cluster level).

#### Auditing and Logging

- **Audit Log**: Important activities should be recorded in audit logs for investigation of security incidents.
- **Logging**: System and application logs provide essential information for security incident response and troubleshooting.

#### Example 1: Applying Network Policy

This example demonstrates how to apply a Network Policy:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: example-network-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: frontend
      ports:
        - protocol: TCP
          port: 3306
```

- This policy limits incoming traffic to the database pod (role: db) so that only the frontend pod (role: frontend) can access it on TCP port 3306.

#### Example 2: Role-Based Access Control (RBAC)

This example shows how to create a role that grants read-only access to Pods in a specific namespace:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "watch", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
  - kind: User
    name: "example-user"
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

#### Example 3: Pod Security Admission

PodSecurityPolicy (PSP) was removed in 1.25. This example uses namespace labels to enforce the Pod Security Admission `restricted` standard, which rejects Pods that run as root, allow privilege escalation, or keep unneeded capabilities:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: my-app
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
```

#### Reference

- [EKS Security](https://somaz.tistory.com/239)

---

### 13. What is Kubernetes Service Account?

> One-line answer: **A User Account is for people; a Service Account is a credential that a process inside a Pod uses to authenticate to the API server. Its token is auto-mounted into the Pod, and permissions are granted via RBAC.**

First, let's briefly explain User Account and Service Account. User accounts are for people. Service accounts are for processes running in pods.

A Kubernetes Service Account is a credential used to authorize pods running within a Kubernetes cluster to interact with the API server. A service account belongs to a specific namespace and can be created automatically or by the user. And when creating a namespace, a default service account is created.

> **Caution**
>
> - Prior to Kubernetes version 1.24, a service account token was automatically created when a service account was first created.
> - After Kubernetes version 1.24, to enhance security, a service account token is not created even when a service account is created.

#### Service Account Key Elements

- **ServiceAccount admission controller**: The ServiceAccount admission controller is responsible for assigning the default Service account to an unspecified Pod. Included in `api-server`.
- **ServiceAccount Token Controller**: The Token controller is responsible for creating and managing tokens for each ServiceAccount in the cluster. Included in `controller-manager`.
- **ServiceAccount Controller**: The ServiceAccount controller manages the creation and deletion of ServiceAccount and related Secrets. Included in `controller-manager`.

#### Service Account Secret Key Elements

- **Token**: A token is a JSON web token (JWT) that can be used to authenticate requests to the Kubernetes API server on behalf of a service account. This token is signed with the service-account signing key and verified by the API server with the matching public key (ca.crt is unrelated). The token contains information about the service account, such as its name and the namespace it belongs to.
- **ca.crt**: The ca.crt file contains the certificate authority (CA) certificate for the Kubernetes cluster. It is used to establish trust between the client and the API server when making a request. The client can use this CA certificate to verify that the API server's certificate is valid and signed by the same CA. This ensures that the client is communicating with an authenticated API server and not a malicious actor.
- **Namespace**: Namespace is a key component of Kubernetes' multi-tenant architecture. Namespaces are used to logically separate resources within a cluster, allowing multiple teams or projects to share the same cluster without interfering with each other.

#### Reference

- [What is a Kubernetes Service Account?](https://somaz.tistory.com/221)

---

<br/>

## Advanced Security Q&A (Q36-Q40)

### Q36. What is the difference between Pod Security Standards (PSS) and the PSA enforce/audit/warn modes?
Pod Security Standards provide three policy levels:
- **Privileged** (unrestricted), **Baseline** (prevents known privilege escalations), **Restricted** (strong security).

Pod Security Admission (PSA) is applied at the namespace level and has three modes:
- **enforce** (rejects Pod creation on violation), **audit** (logs violations, allows creation), **warn** (warns the user, allows creation).

In practice, use warn for development, audit for staging, and enforce for production.

Start with Baseline and gradually move to Restricted, setting the `pod-security.kubernetes.io/enforce: restricted` label on the namespace.


### Q37. What are the Egress rules of a Network Policy and the DNS allow pattern?
A NetworkPolicy's Egress controls traffic leaving a Pod.

A whitelist approach is recommended: a default deny-all policy, then allowing only the necessary traffic.

#### Required DNS allow pattern:
```yaml
egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
```

#### Allow only specific external APIs:
- Use CIDR-based restrictions and Pod/Namespace Selector combinations.
- Calico GlobalNetworkPolicy supports cluster-wide policies, and Cilium provides L7 (HTTP) level filtering and FQDN-based Egress.


### Q38. How does IRSA (IAM Roles for Service Accounts) work, and how do you implement it?
IRSA is a mechanism that lets a Pod use an IAM Role when accessing AWS resources.

#### How it works:
- ① Create an OIDC Provider on the EKS cluster →
- ② Set a Trust Relationship on the IAM Role (OIDC Provider + ServiceAccount condition) →
- ③ Add the `eks.amazonaws.com/role-arn` annotation to the ServiceAccount →
- ④ On Pod creation, a Webhook injects the AWS_ROLE_ARN and AWS_WEB_IDENTITY_TOKEN_FILE environment variables →
- ⑤ The AWS SDK automatically calls STS AssumeRoleWithWebIdentity.

Advantages: finer-grained permission control than a Node IAM Role, per-Pod permission separation, and stronger security.

It can be automated with eksctl or Terraform, and is mainly used to scope S3, DynamoDB, and RDS permissions per Pod.


### Q39. What is the strategy for integrating container security scanning with Admission Controllers?
Container image security scanning should be performed both in the CI/CD pipeline and at runtime.

#### CI/CD stage:
- Scan for vulnerabilities at build time with Trivy, Clair, or Anchore, failing the build based on severity (Critical/High).

#### Runtime stage:
- Validate before deployment with Admission Webhooks (Kyverno, OPA Gatekeeper), and block unsigned images (Sigstore/Cosign).

#### Policy examples:
- Allow only specific registries, ban the latest tag, forbid running as root, block privileged containers.

Use Falco for runtime anomaly detection, and Aqua Security/Sysdig for integrated security management.


### Q40. What is Secrets encryption, and how do Sealed Secrets and the External Secrets Operator compare?
A Kubernetes Secret is stored in etcd in plaintext by default, so encryption is essential.

#### Option comparison:

**etcd encryption (EncryptionConfiguration)**:
- Encrypts on etcd storage via kube-apiserver configuration, integrates with KMS (AWS/GCP), but key rotation is complex.

**Sealed Secrets (Bitnami)**:
- A SealedSecret encrypted with a public key can be stored in Git; the controller decrypts and creates the Secret. GitOps-friendly, but tied to a single cluster.

**External Secrets Operator**:
- Synchronizes with AWS Secrets Manager, Vault, and GCP Secret Manager. Centralized management, automatic rotation, multi-cluster support, but adds an external dependency.

Selection criteria: Sealed Secrets for GitOps environments, External Secrets Operator for multi-cluster/enterprise, etcd encryption for simple environments.

---

<br/>

## Reference

- [← Back to EN_Kubernetes](EN_Kubernetes)
