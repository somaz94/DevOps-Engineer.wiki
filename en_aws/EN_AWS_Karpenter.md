# AWS Karpenter on EKS (Terraform + Helm, 2 layers)

> Real-world setup replacing Cluster Autoscaler with Karpenter on production EKS. Interview-friendly Q&A format.

---

### Q1. Why Karpenter instead of Cluster Autoscaler?

> One-line answer: **CA only bumps an ASG (node group) desired count, so you must pre-shard node groups; Karpenter looks at pending Pods directly and launches a right-sized node via EC2 Fleet, so node groups aren't needed at all.**

- **CA**: pre-build ASGs with fixed instance types; on a pending Pod, raise ASG desired → node groups get sharded by shape/taint/AZ, with the burden of keeping them balanced.
- **Karpenter**: reads the pending Pod's requests/affinity/tolerations and provisions the optimal node via EC2 Fleet API in seconds. Bin-packs onto fewer nodes, reclaims idle nodes via consolidation, and pre-drains nodes on spot interruption warnings.

---

### Q2. How did you split ownership?

> The **contract between the two layers is just 2 strings** — node IAM role name and interruption queue name.

| Layer | Tool | Owns |
|-------|------|------|
| Layer 1 (AWS infra) | Terraform | controller/node IAM roles, SQS interruption queue, EventBridge rules, discovery tags, EKS access entry |
| Layer 2 (in-cluster) | Helm/helmfile | Karpenter controller chart + EC2NodeClass/NodePool custom resources |

- A tiny interface lets AWS changes and in-cluster changes be **reviewed in separate PRs**.
- Always-on workloads (the Karpenter controller itself, core add-ons, monitoring) stay on **managed node groups** — never on Karpenter-managed nodes, to avoid the controller draining the node it runs on. Only ephemeral/bursty workloads (CI, game sessions) go to Karpenter.

---

### Q3. IRSA vs Pod Identity for Karpenter?

> **Pod Identity** — the single biggest simplification.

- **IRSA**: needs an OIDC provider + trust policy JSON pinning issuer/sub + the SA `role-arn` annotation.
- **Pod Identity**: just one `aws_eks_pod_identity_association`. The trust policy is a single static principal `pods.eks.amazonaws.com`, so **no OIDC issuer is baked in and the same role is reusable across clusters**. The controller SA needs no annotation.
- Module flags: `create_pod_identity_association = true`, `node_iam_role_use_name_prefix = false` (drops the random suffix → `Karpenter-<cluster_name>`).
- `enable_inline_policy = true` — the controller's permission set exceeds the managed-policy limit (6,144 chars), so it's attached as an inline policy (10,240 chars).

---

### Q4. How do you handle spot interruptions?

> Receive AWS's ~2-min spot reclaim warning via **SQS + EventBridge** and graceful-drain ahead of time.

- `aws_sqs_queue "Karpenter-<cluster>"` polled by the controller. Queue policy allows SendMessage from `events/sqs.amazonaws.com` and denies non-TLS (`aws:SecureTransport=false`).
- 5 EventBridge rules → queue: Spot Interruption Warning / Rebalance Recommendation / Instance State-change / AWS Health Event / Capacity Reservation Interruption.
- On any event the controller cordons + drains the doomed node → moves Pods to healthy nodes. This is what makes running CI on spot safe.

---

### Q5. How do NodePool strategies differ per workload?

> Key: **pick the capacity type by how much disruption the workload can tolerate.**

| | build (CI) | game (live session) |
|---|---|---|
| capacity-type | SPOT | ON_DEMAND |
| instance-family | c7g/c6g/m7g/m6g (multi-family) | c7g |
| consolidationPolicy | WhenEmptyOrUnderutilized (default) | WhenEmpty |
| protection | dedicated `dedicated=build` taint | Pod `karpenter.sh/do-not-disrupt: "true"` |
| limit | cpu 24 | cpu 12 |

- **build**: one-off, restart-safe → 100% spot. Multi-family lets Karpenter fall back to another ARM pool when one spot pool drains → builds don't stall. Scales back to 0 when done.
- **game**: a mid-session spot reclaim = kicking a live user, so on-demand. `WhenEmpty` never evicts a node with a live session + `do-not-disrupt` excludes it from voluntary disruption. Trade-off is a 1–2 min cold start from 0.
- Adding a pool is data-driven: append one entry to the `nodePools` list, no template changes.

---

### Q6. `WhenEmpty` vs `WhenEmptyOrUnderutilized` consolidation?

| | WhenEmpty | WhenEmptyOrUnderutilized |
|---|---|---|
| Reclaims | only nodes with 0 Pods | empty + underutilized nodes |
| Actions | delete empty nodes only | delete empty + multi-node consolidation + replace big node with smaller one |
| Running Pods | never touched | occasionally relocated (disruption event) |
| Spare nodes | may persist forever | actively reclaimed |

- `WhenEmpty` is passive (only clears nodes that happen to be empty); `WhenEmptyOrUnderutilized` is active (merges away unneeded nodes) → the right answer for "keep nodes optimal."
- Tame its "occasional relocation" with `consolidateAfter: 5m` (a node becomes a consolidation candidate only after 5 minutes with no pod added or removed). Live workloads minimize disruption with `replica 2 + PDB minAvailable:1`.

---

### Q7. EC2NodeClass/NodePool CRD bootstrap problem and operations?

- **Chicken-and-egg**: the CR release deploys EC2NodeClass/NodePool, but `helmfile diff` asks the API server about those kinds → if the CRDs aren't installed, diff fails.
- **Fix**: a helmfile `prepare` hook server-side-applies the `karpenter-crd` OCI chart first. CI lint skips the hook with `HELMFILE_SKIP_CLUSTER_HOOKS=1`; the CR release pins ordering with `needs: [karpenter]`. CRDs sync to the controller version on every apply, so no separate upgrade step.
- **Debugging hinges on `nodeclaim`**: Karpenter's record of "I requested one EC2 node with these requirements." No NodeClaim → the Pod matched no NodePool; NodeClaim stuck before Ready → an AWS launch issue (capacity/subnet/IAM).
- Daily workflow: `helmfile -e prod {lint,diff,apply}` + `kubectl get nodepool/ec2nodeclass/nodeclaim`.

---

<br/>

→ [Back to List](EN_AWS)
