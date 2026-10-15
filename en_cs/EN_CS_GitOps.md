# Q7: GitOps Concepts and Using ArgoCD

**Question**: Explain the core principles and mechanics of GitOps, and describe how Kubernetes deployments are automated with ArgoCD. Focus on the role of the Declarative approach and the Reconciliation Loop.

<br/>

## Key Terms

| Term | Description |
|------|-------------|
| **GitOps** | Operating model that uses Git as the Single Source of Truth (SSOT) |
| **Declarative** | Declaring the desired state of the system (What) |
| **Imperative** | Instructing the system which commands to run (How) |
| **Reconciliation** | Process of making the actual state match the declared state |
| **ArgoCD** | GitOps CD tool for Kubernetes |
| **Flux** | CNCF Graduated GitOps tool |
| **Sync** | Synchronizing the cluster state with the Git state |
| **Self-healing** | Detecting manual changes and automatically restoring the Git state |

<br/>

## GitOps 4 Core Principles

| Principle | Description |
|-----------|-------------|
| **Declarative** | The desired state of the system is defined declaratively |
| **Versioned & Immutable** | Every change history stays in Git, so it can be tracked and rolled back |
| **Pulled Automatically** | The Git repository is continuously monitored and changes are deployed automatically when detected |
| **Continuously Reconciled** | Actual and declared state are compared, then corrected automatically |

<br/>

## Traditional CI/CD vs GitOps

```
Traditional CI/CD:
Git Commit → CI Build → kubectl apply → Kubernetes
Problem: requires kubectl access, Git and actual state can diverge

GitOps (ArgoCD):
Git Commit → CI Build → Container Registry
     ↓
Git Manifest Repo ← ArgoCD polling → Kubernetes auto Sync
Benefit: only Git access needed, the cluster is kept converging on Git (with automated sync, selfHeal and prune on)
```

<br/>

## How the Reconciliation Loop Works

```
1. Observe  → Check Desired State in Git (spec.replicas: 3)
     ↓
2. Diff     → Compare with the live Object (someone ran kubectl scale to 2)
             Desired ≠ Live → OutOfSync
     ↓
3. Act      → Sync (automated sync + selfHeal): set spec.replicas back to 3
             The ReplicaSet controller is what creates the extra Pod
     ↓
4. Verify   → Compare again → Synced, Healthy once the new Pod is up
     ↓
     Repeat from step 1 (120s + up to 60s jitter by default, 3 minutes at most)
```

If a Pod dies and only two are running, the spec still matches Git, so the Application stays Synced; the ReplicaSet controller replaces the Pod (Health shows Progressing meanwhile).

<br/>

## ArgoCD Application Definition

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  source:
    repoURL: https://github.com/example/my-app.git
    targetRevision: main
    path: k8s/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true       # Automatically remove resources deleted from Git
      selfHeal: true    # Automatically revert manual changes
    syncOptions:
    - CreateNamespace=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

<br/>

## Deployment Scenario (Image Update)

```bash
# 1. Commit the image tag change to Git
git commit -m "Update app to v2.0.0"
git push origin main

# 2. ArgoCD detects the change (polling or Webhook)
# 3. Check the Diff
argocd app diff my-app

# 4. Auto Sync or manual Sync
argocd app sync my-app

# 5. Rollback (if needed, Git revert → ArgoCD auto-restores)
git revert HEAD && git push origin main
```

<br/>

## Per-Environment Management (Kustomize)

```
my-app/
├── base/
│   ├── deployment.yaml
│   └── service.yaml
└── overlays/
    ├── dev/        # replicas: 1
    ├── staging/    # replicas: 2
    └── production/ # replicas: 5 + HPA
```

Each environment is managed as a separate ArgoCD Application.

<br/>

## ArgoCD vs Flux Comparison

| Feature | ArgoCD | Flux |
|---------|--------|------|
| **UI** | Powerful Web UI | CLI-centric |
| **Sync Method** | Pull (3 minutes by default) | Pull (can be triggered immediately via Webhook Receiver) |
| **Helm Support** | Native support | Helm Controller |
| **Image Auto-update** | Image Updater (separate) | Built-in (Image Automation) |
| **CNCF Status** | Graduated | Graduated |

<br/>

## GitOps Benefits Summary

| Area | Details |
|------|---------|
| **Security** | No direct Kubernetes access needed, controlled only through Git permissions |
| **Reliability** | Guaranteed declarative state consistency, Self-healing, easy rollback |
| **Visibility** | Full state in the Web UI, Diff preview, Health monitoring |
| **Collaboration** | Git-based code review, deployment approval via PR, automatic change history tracking |

<br/>

## References

- [ArgoCD Official Documentation](https://argo-cd.readthedocs.io/)
- [GitOps Principles](https://opengitops.dev/)

<br/>

→ [Back to List](EN_CS_Knowledge)
