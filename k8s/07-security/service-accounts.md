# Service Accounts

> **ServiceAccounts** are identities for processes running in Pods. They control what Kubernetes API actions your pods can perform.

---

## How Service Accounts Work

```
Pod → ServiceAccount → RBAC Role → API Server permissions

Every Pod has a service account (default if not specified).
The token is auto-mounted at:
/var/run/secrets/kubernetes.io/serviceaccount/token
```

---

## Creating Service Accounts

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app-sa
  namespace: production
  annotations:
    # AWS IRSA
    eks.amazonaws.com/role-arn: arn:aws:iam::123:role/my-app-role
    # GKE Workload Identity
    # iam.gke.io/gcp-service-account: my-sa@project.iam.gserviceaccount.com

# Disable auto-mounting of API token (security best practice)
automountServiceAccountToken: false
```

```bash
kubectl create serviceaccount my-app-sa -n production
kubectl get serviceaccount -n production
kubectl describe serviceaccount my-app-sa -n production
```

---

## Using Service Accounts in Pods

```yaml
spec:
  serviceAccountName: my-app-sa
  automountServiceAccountToken: false  # Override at Pod level

  containers:
    - name: app
      image: my-app:1.0
```

---

## Token Projection (Bound Tokens)

Modern, short-lived tokens (preferred over long-lived secrets):

```yaml
volumes:
  - name: api-token
    projected:
      sources:
        - serviceAccountToken:
            path: token
            expirationSeconds: 3600   # 1 hour
            audience: my-api-service  # Only valid for this audience
```

---

## RBAC for Service Accounts

```yaml
# Bind a Role to a ServiceAccount
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: my-app-binding
  namespace: production
subjects:
  - kind: ServiceAccount
    name: my-app-sa
    namespace: production
roleRef:
  kind: Role
  name: my-app-role
  apiGroup: rbac.authorization.k8s.io
```

---

*Back to [Main README](../README.md)*
