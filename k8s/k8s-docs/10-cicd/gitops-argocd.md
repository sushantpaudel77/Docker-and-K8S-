# GitOps with ArgoCD

> **ArgoCD** implements GitOps for Kubernetes — your Git repository is the source of truth. Every change goes through Git, ArgoCD reconciles the cluster to match.

---

## 📖 Table of Contents

- [GitOps Principles](#gitops-principles)
- [Install ArgoCD](#install-argocd)
- [Application CRD](#application-crd)
- [App of Apps Pattern](#app-of-apps-pattern)
- [Sync Policies](#sync-policies)
- [ApplicationSets](#applicationsets)
- [RBAC & SSO](#rbac--sso)

---

## GitOps Principles

```
Developer → Git commit → Git repo (source of truth)
                              │
                    ArgoCD watches repo
                              │
                    Detects drift (desired ≠ actual)
                              │
                    Auto-syncs to cluster
                              ↓
                    Kubernetes Cluster (actual state)
```

**Benefits:**
- Complete audit trail (every change in Git history)
- Pull-based (no credentials in CI/CD pipelines)
- Easy rollback (git revert)
- Disaster recovery (recreate cluster from Git)

---

## Install ArgoCD

```bash
kubectl create namespace argocd

kubectl apply -n argocd -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for pods
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=300s

# Get initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d && echo

# Access UI
kubectl port-forward svc/argocd-server -n argocd 8080:443
# URL: https://localhost:8080  admin / <password>
```

```bash
# Install ArgoCD CLI
# macOS
brew install argocd

# Linux
curl -sSL -o argocd \
  https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x argocd && mv argocd /usr/local/bin

# Login
argocd login localhost:8080 --username admin --password <password> --insecure
```

---

## Application CRD

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io  # Delete resources on app deletion

spec:
  project: default

  source:
    repoURL: https://github.com/my-org/my-app.git
    targetRevision: main          # Branch, tag, or commit SHA
    path: k8s/production          # Path within repo

    # For Helm charts
    # chart: my-app               # Chart name (when using chart repo)
    helm:
      valueFiles:
        - values.yaml
        - values-production.yaml
      values: |
        replicaCount: 3
        image:
          tag: "2.0.0"

    # For Kustomize
    # kustomize:
    #   version: v5.0.0

  destination:
    server: https://kubernetes.default.svc   # In-cluster
    # server: https://my-remote-cluster:6443  # Remote cluster
    namespace: production

  syncPolicy:
    automated:
      prune: true          # Delete resources removed from Git
      selfHeal: true       # Revert manual changes
      allowEmpty: false    # Don't sync empty repo path

    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
      - PruneLast=true              # Prune after other resources
      - ApplyOutOfSyncOnly=true     # Only sync changed resources
      - ServerSideApply=true        # Use SSA for large objects

    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m

  # Health check ignorance
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas  # Ignore replica count (managed by HPA)
```

---

## App of Apps Pattern

Manage many applications with a single root Application:

```
repo/
├── apps/
│   ├── root-app.yaml           ← ArgoCD manages this one
│   ├── frontend-app.yaml
│   ├── api-app.yaml
│   ├── database-app.yaml
│   └── monitoring-app.yaml
```

```yaml
# root-app.yaml — the App of Apps
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root
  namespace: argocd
spec:
  source:
    repoURL: https://github.com/my-org/gitops-repo.git
    targetRevision: main
    path: apps             # Points to directory with other Application yamls
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd      # Other apps live in argocd namespace
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

---

## Sync Policies

```yaml
# Manual sync (UI or CLI)
syncPolicy: {}

# Automatic sync — reconcile every 3 minutes by default
syncPolicy:
  automated:
    prune: true
    selfHeal: true

# Sync via CLI
argocd app sync my-app
argocd app sync my-app --prune        # Also delete removed resources
argocd app sync my-app --revision v2.1.0  # Sync specific version

# Force replace (last resort — destructive)
argocd app sync my-app --force
```

---

## ApplicationSets

Generate multiple Applications from a template — great for multi-env, multi-cluster:

```yaml
# Deploy to multiple clusters
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: my-app-clusters
  namespace: argocd
spec:
  generators:
    # List generator — explicit list of clusters
    - list:
        elements:
          - cluster: staging
            url: https://staging-cluster:6443
            env: staging
          - cluster: production
            url: https://prod-cluster:6443
            env: production

  template:
    metadata:
      name: "my-app-{{cluster}}"
    spec:
      project: default
      source:
        repoURL: https://github.com/my-org/my-app.git
        targetRevision: main
        path: "k8s/{{env}}"
      destination:
        server: "{{url}}"
        namespace: production
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

```yaml
# Git directory generator — one app per directory
spec:
  generators:
    - git:
        repoURL: https://github.com/my-org/apps.git
        revision: main
        directories:
          - path: "apps/*"
  template:
    metadata:
      name: "{{path.basename}}"
    spec:
      source:
        path: "{{path}}"
        ...
```

---

## RBAC & SSO

```yaml
# argocd-rbac-cm ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
data:
  policy.default: role:readonly
  policy.csv: |
    # Admins can do everything
    g, platform-team, role:admin

    # Developers can sync but not delete apps
    p, role:developer, applications, get, */*, allow
    p, role:developer, applications, sync, */*, allow
    g, developer-team, role:developer

    # View-only for external team
    g, external-team, role:readonly
```

```yaml
# SSO with GitHub OIDC (argocd-cm ConfigMap)
data:
  url: https://argocd.example.com
  dex.config: |
    connectors:
      - type: github
        id: github
        name: GitHub
        config:
          clientID: $dex.github.clientID
          clientSecret: $dex.github.clientSecret
          orgs:
            - name: my-github-org
```

---

## ArgoCD CLI Reference

```bash
# App management
argocd app list
argocd app get my-app
argocd app diff my-app        # Show what would change
argocd app sync my-app
argocd app history my-app
argocd app rollback my-app 3  # Rollback to revision 3
argocd app delete my-app

# Cluster management
argocd cluster list
argocd cluster add my-remote-cluster  # Add kubeconfig context

# Repo management
argocd repo list
argocd repo add https://github.com/my-org/private-repo.git \
  --username my-user \
  --password ghp_token

# Project management
argocd proj list
argocd proj create my-project

# Admin
argocd admin initial-password -n argocd
argocd account update-password
```

---

*Back to [Main README](../README.md)*
