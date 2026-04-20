# RBAC — Role-Based Access Control

> RBAC controls **who** (subjects) can do **what** (verbs) to **which resources** in Kubernetes. It's the primary security mechanism for cluster access control.

---

## 📖 Table of Contents

- [RBAC Concepts](#rbac-concepts)
- [Roles & ClusterRoles](#roles--clusterroles)
- [RoleBindings & ClusterRoleBindings](#rolebindings--clusterrolebindings)
- [Common Patterns](#common-patterns)
- [Aggregated ClusterRoles](#aggregated-clusterroles)
- [Audit & Troubleshoot](#audit--troubleshoot)

---

## RBAC Concepts

```
SUBJECT         VERB         RESOURCE
(who)           (action)     (what)
   │               │              │
   ▼               ▼              ▼
User/Group     get/list/     pods/services/
ServiceAccount watch/create  deployments/secrets
               update/patch
               delete

Combined into → Role / ClusterRole
Assigned via  → RoleBinding / ClusterRoleBinding
```

**4 RBAC objects:**

| Object | Scope | Description |
|--------|-------|-------------|
| `Role` | Namespace | Permissions within one namespace |
| `ClusterRole` | Cluster-wide | Permissions across all namespaces or non-namespaced resources |
| `RoleBinding` | Namespace | Grants Role or ClusterRole to a subject within a namespace |
| `ClusterRoleBinding` | Cluster-wide | Grants ClusterRole to a subject cluster-wide |

---

## Roles & ClusterRoles

### Role (Namespace-scoped)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: production    # Only applies in this namespace
rules:
  - apiGroups: [""]        # "" = core API group (pods, services, etc.)
    resources: ["pods", "pods/log", "pods/exec"]
    verbs: ["get", "list", "watch"]

  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch", "update", "patch"]

  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list"]
    resourceNames: ["app-config", "nginx-config"]  # Restrict to specific objects
```

**Available verbs:**

```
get       → Read a specific resource
list      → List all resources
watch     → Stream changes (kubectl get -w)
create    → Create new resource
update    → Full replace (PUT)
patch     → Partial update (PATCH)
delete    → Delete resource
deletecollection → Delete multiple
exec      → kubectl exec into pod
portforward → kubectl port-forward
```

**Common API groups:**

```
""                              → core (pods, services, endpoints, configmaps, secrets, pv, pvc)
apps                            → deployments, statefulsets, daemonsets, replicasets
batch                           → jobs, cronjobs
networking.k8s.io               → ingresses, networkpolicies
rbac.authorization.k8s.io       → roles, rolebindings, clusterroles
storage.k8s.io                  → storageclasses, volumeattachments
autoscaling                     → horizontalpodautoscalers
cert-manager.io                 → certificates, issuers
```

### ClusterRole (Cluster-wide)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-reader
rules:
  # Non-namespaced resources
  - apiGroups: [""]
    resources: ["nodes", "persistentvolumes"]
    verbs: ["get", "list", "watch"]

  # Namespaced resources — applies across ALL namespaces when bound via ClusterRoleBinding
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch"]

  # Non-resource URLs (health endpoints)
  - nonResourceURLs: ["/healthz", "/metrics"]
    verbs: ["get"]
```

---

## RoleBindings & ClusterRoleBindings

### RoleBinding

Grants a Role or ClusterRole **within a namespace** to subjects.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: production       # Only effective in this namespace

subjects:
  # Bind to a User
  - kind: User
    name: jane@example.com    # Must match the user in kubeconfig/OIDC
    apiGroup: rbac.authorization.k8s.io

  # Bind to a Group
  - kind: Group
    name: backend-developers
    apiGroup: rbac.authorization.k8s.io

  # Bind to a ServiceAccount
  - kind: ServiceAccount
    name: my-app-sa
    namespace: production

roleRef:
  kind: Role             # Role or ClusterRole
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

> 💡 You can bind a **ClusterRole** via a **RoleBinding** — it restricts the ClusterRole's permissions to just that namespace. Very useful pattern!

### ClusterRoleBinding

Grants a ClusterRole **cluster-wide** to subjects.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cluster-admin-binding
subjects:
  - kind: User
    name: admin@example.com
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: cluster-admin       # Built-in superuser role
  apiGroup: rbac.authorization.k8s.io
```

---

## Built-in ClusterRoles

| ClusterRole | Description |
|-------------|-------------|
| `cluster-admin` | Full superuser access |
| `admin` | Full namespace admin |
| `edit` | Read/write most resources, no RBAC |
| `view` | Read-only most resources, no secrets |

```bash
# Grant namespace admin to a user
kubectl create rolebinding jane-admin \
  --clusterrole=admin \
  --user=jane@example.com \
  --namespace=production

# Grant view across all namespaces
kubectl create clusterrolebinding viewer-binding \
  --clusterrole=view \
  --user=observer@example.com
```

---

## Common Patterns

### CI/CD Service Account

```yaml
# Minimal permissions for a deploy pipeline
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ci-deployer
  namespace: production
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployer-role
  namespace: production
rules:
  - apiGroups: ["apps"]
    resources: ["deployments", "statefulsets"]
    verbs: ["get", "list", "update", "patch"]
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list", "update", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ci-deployer-binding
  namespace: production
subjects:
  - kind: ServiceAccount
    name: ci-deployer
    namespace: production
roleRef:
  kind: Role
  name: deployer-role
  apiGroup: rbac.authorization.k8s.io
```

### Read-Only Namespace Access for Developers

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dev-read-only
  namespace: production
subjects:
  - kind: Group
    name: developers       # OIDC/LDAP group
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: view               # Built-in view role
  apiGroup: rbac.authorization.k8s.io
```

### Monitoring (Prometheus) Access

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prometheus-reader
rules:
  - apiGroups: [""]
    resources: ["nodes", "pods", "services", "endpoints"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["extensions", "networking.k8s.io"]
    resources: ["ingresses"]
    verbs: ["get", "list", "watch"]
  - nonResourceURLs: ["/metrics"]
    verbs: ["get"]
```

---

## Aggregated ClusterRoles

Compose ClusterRoles using label selectors — additions automatically aggregate:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: monitoring-aggregate
aggregationRule:
  clusterRoleSelectors:
    - matchLabels:
        rbac.example.com/aggregate-to-monitoring: "true"
rules: []  # Filled automatically by aggregation
---
# This role is automatically included in monitoring-aggregate
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cert-manager-monitoring
  labels:
    rbac.example.com/aggregate-to-monitoring: "true"
rules:
  - apiGroups: ["cert-manager.io"]
    resources: ["certificates"]
    verbs: ["get", "list", "watch"]
```

---

## Audit & Troubleshoot

```bash
# Check what you can do
kubectl auth can-i --list
kubectl auth can-i --list -n production

# Check what a specific user can do
kubectl auth can-i get pods --as=jane@example.com -n production
kubectl auth can-i create deployments --as=system:serviceaccount:production:my-app-sa

# Who can do what (kubectl-who-can plugin)
kubectl who-can get secrets -n production
kubectl who-can create pods

# View all roles in namespace
kubectl get roles,rolebindings -n production
kubectl get clusterroles,clusterrolebindings

# Describe a role
kubectl describe role pod-reader -n production
kubectl describe clusterrole cluster-admin

# Common mistake: check if serviceaccount exists
kubectl get serviceaccount -n production
```

---

## Next Steps

- [Service Accounts →](./service-accounts.md)
- [Pod Security →](./pod-security.md)
- [Network Policies →](./network-policies-security.md)

---

*Back to [Main README](../README.md)*
