# Core Concepts

> Kubernetes has its own language. Master these building blocks and everything else clicks into place.

---

## 📖 Table of Contents

- [Kubernetes Objects](#kubernetes-objects)
- [Namespaces](#namespaces)
- [Labels & Selectors](#labels--selectors)
- [Annotations](#annotations)
- [The Spec & Status Pattern](#the-spec--status-pattern)
- [Ownership & Garbage Collection](#ownership--garbage-collection)
- [Finalizers](#finalizers)

---

## Kubernetes Objects

Every resource in Kubernetes is an **object** — a persistent entity that represents the desired state of your cluster.

Every object has these required fields:

```yaml
apiVersion: apps/v1        # API group + version
kind: Deployment           # Object type
metadata:
  name: my-app             # Unique name within namespace
  namespace: production    # Logical isolation boundary
  labels:                  # Key-value tags
    app: my-app
    env: production
spec:                      # DESIRED state (you write this)
  replicas: 3
status:                    # ACTUAL state (k8s writes this)
  readyReplicas: 3
```

**API Groups:**

| Group | apiVersion | Examples |
|-------|-----------|---------|
| Core | `v1` | Pod, Service, ConfigMap, Secret |
| Apps | `apps/v1` | Deployment, StatefulSet, DaemonSet |
| Batch | `batch/v1` | Job, CronJob |
| Networking | `networking.k8s.io/v1` | Ingress, NetworkPolicy |
| RBAC | `rbac.authorization.k8s.io/v1` | Role, ClusterRole |
| Autoscaling | `autoscaling/v2` | HorizontalPodAutoscaler |

---

## Namespaces

Namespaces provide **logical isolation** within a cluster. Think of them as virtual sub-clusters.

```bash
# List all namespaces
kubectl get namespaces

# Default namespaces created by k8s:
# - default          → where your objects go without specifying
# - kube-system      → system components (CoreDNS, kube-proxy)
# - kube-public      → publicly readable, rarely used
# - kube-node-lease  → node heartbeat objects
```

**Creating namespaces:**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    env: production
    team: backend
```

```bash
kubectl create namespace staging
```

**Namespace scope:**

| Namespaced Resources | Cluster-Scoped Resources |
|---------------------|------------------------|
| Pods, Deployments | Nodes |
| Services, Ingresses | PersistentVolumes |
| ConfigMaps, Secrets | StorageClasses |
| ServiceAccounts | ClusterRoles |
| RoleBindings | Namespaces themselves |

**Resource Quotas per namespace:**

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: production-quota
  namespace: production
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "50"
    services: "10"
```

**Cross-namespace DNS:**

```
# Within same namespace
http://my-service

# Cross-namespace
http://my-service.other-namespace

# Fully qualified
http://my-service.other-namespace.svc.cluster.local
```

---

## Labels & Selectors

Labels are **key-value pairs** attached to objects. They are the primary mechanism for grouping and selecting resources.

```yaml
metadata:
  labels:
    app: frontend          # Application name
    version: "2.1.0"       # Version
    env: production        # Environment
    team: platform         # Owning team
    tier: web              # Architecture tier
```

**Label key conventions:**

```
# Recommended format: prefix/name
app.kubernetes.io/name: my-app
app.kubernetes.io/version: "1.0"
app.kubernetes.io/component: frontend
app.kubernetes.io/part-of: my-platform
app.kubernetes.io/managed-by: helm
```

**Selectors:**

```bash
# Equality-based
kubectl get pods -l app=frontend
kubectl get pods -l app=frontend,env=production

# Set-based
kubectl get pods -l 'env in (production, staging)'
kubectl get pods -l 'env notin (development)'
kubectl get pods -l '!deprecated'
```

**Selectors in manifests:**

```yaml
# Deployment selector — IMMUTABLE after creation
spec:
  selector:
    matchLabels:
      app: frontend
      env: production
  template:
    metadata:
      labels:
        app: frontend      # Must match selector
        env: production
        version: "2.0"     # Extra labels OK
```

> ⚠️ **Critical**: `spec.selector` in Deployments/StatefulSets is **immutable** — you can't change it without deleting the resource.

---

## Annotations

Annotations are also key-value pairs but for **non-identifying metadata**. They're not used for selection.

```yaml
metadata:
  annotations:
    # Documentation
    description: "Main frontend service for the e-commerce platform"
    
    # Tool-specific config
    prometheus.io/scrape: "true"
    prometheus.io/port: "8080"
    prometheus.io/path: "/metrics"
    
    # Ingress controller config
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    
    # Git info for traceability
    git-commit: "abc123def"
    build-date: "2024-01-15T10:30:00Z"
    owner: "platform-team@company.com"
```

**Labels vs Annotations:**

| | Labels | Annotations |
|-|--------|------------|
| Used for selection | ✅ Yes | ❌ No |
| Queryable | ✅ Yes | ❌ No |
| Size limit | Small | Large (256KB) |
| Use case | Grouping, routing | Metadata, tool config |

---

## The Spec & Status Pattern

This is the **reconciliation model** — the heart of how Kubernetes works.

```
         YOU write this              K8s writes this
              ↓                            ↓
┌─────────────────────┐    ┌──────────────────────────┐
│        SPEC         │    │         STATUS           │
│                     │    │                          │
│  replicas: 3        │    │  availableReplicas: 3    │
│  image: nginx:1.25  │    │  readyReplicas: 3        │
│  port: 80           │    │  conditions:             │
│                     │    │   - Available: True      │
│                     │    │   - Progressing: False   │
└─────────────────────┘    └──────────────────────────┘
          ↑                            ↑
          └──────── Controller ────────┘
                   continuously
                   reconciles
```

```bash
# See full status of a deployment
kubectl get deployment my-app -o yaml | grep -A 20 "status:"

# Describe shows events and status
kubectl describe deployment my-app
```

---

## Ownership & Garbage Collection

Kubernetes uses **owner references** to track parent-child relationships.

```
Deployment
    └── ReplicaSet (owned by Deployment)
            └── Pod (owned by ReplicaSet)
                    └── Container
```

When a parent is deleted, Kubernetes garbage-collects all owned resources.

```yaml
# Ownership is stored in ownerReferences
metadata:
  ownerReferences:
    - apiVersion: apps/v1
      kind: ReplicaSet
      name: my-app-7d4b9c
      uid: abc-123-def
      controller: true
      blockOwnerDeletion: true
```

**Deletion propagation:**

```bash
# Default: delete owner and all children (Foreground)
kubectl delete deployment my-app

# Orphan children (don't delete pods)
kubectl delete deployment my-app --cascade=orphan

# Background: delete owner immediately, GC handles children
kubectl delete deployment my-app --cascade=background
```

---

## Finalizers

Finalizers are **pre-deletion hooks** — they prevent an object from being deleted until certain conditions are met.

```yaml
metadata:
  finalizers:
    - kubernetes.io/pvc-protection      # Don't delete PVC while pod uses it
    - foregroundDeletion                # Wait for children to be deleted
    - my-operator.io/cleanup-resources  # Custom cleanup logic
```

**How finalizers work:**

```
1. User runs: kubectl delete pod my-pod
2. API Server sets deletionTimestamp (soft delete)
3. Object enters "Terminating" state
4. Controllers process and remove finalizers one by one
5. When finalizers list is empty → object is actually deleted
```

```bash
# If a resource is stuck "Terminating" — a finalizer isn't being cleared
# Last resort: manually remove finalizers (use with caution)
kubectl patch pod stuck-pod -p '{"metadata":{"finalizers":[]}}' --type=merge
```

---

## Common Object Quick Reference

```bash
# Get any object
kubectl get <kind> [-n namespace] [-o yaml|json|wide]

# Describe (human-readable with events)
kubectl describe <kind> <name>

# Edit live object
kubectl edit <kind> <name>

# Delete
kubectl delete <kind> <name>

# Apply from file (create or update)
kubectl apply -f file.yaml

# Diff what would change
kubectl diff -f file.yaml
```

---

## Next Steps

- [Pods →](../03-workloads/pods.md)
- [Deployments →](../03-workloads/deployments.md)
- [Namespaces & RBAC →](../07-security/rbac.md)

---

*Back to [Main README](../README.md)*
