# ReplicaSets

> A **ReplicaSet** ensures a specified number of pod replicas are running at any time. In practice, you rarely create ReplicaSets directly — Deployments manage them for you.

---

## What is a ReplicaSet?

```
ReplicaSet (desired: 3)
   ├── Pod 1  ✅ Running
   ├── Pod 2  ✅ Running
   └── Pod 3  ✅ Running

Pod 2 crashes →
ReplicaSet (desired: 3)
   ├── Pod 1  ✅ Running
   ├── Pod 2  ❌ Deleted
   ├── Pod 3  ✅ Running
   └── Pod 4  🔄 Creating  ← ReplicaSet creates replacement
```

---

## ReplicaSet Anatomy

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: my-app-rs
  labels:
    app: my-app

spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: app
          image: my-app:1.0
          ports:
            - containerPort: 8080
```

---

## ReplicaSet vs Deployment

| Feature | ReplicaSet | Deployment |
|---------|-----------|-----------|
| Maintains replicas | ✅ Yes | ✅ Yes (via RS) |
| Rolling updates | ❌ No | ✅ Yes |
| Rollback history | ❌ No | ✅ Yes |
| When to use | Rarely directly | Always preferred |

> **Rule of thumb**: Always use Deployments. ReplicaSets are an implementation detail.

---

## When to Use ReplicaSets Directly

Only useful when you need replica guarantees **without rolling update semantics**. For example, a custom controller that manages its own rollout logic.

---

## Commands

```bash
# View ReplicaSets created by a Deployment
kubectl get replicasets -l app=my-app

# See which RS is current (DESIRED > 0)
kubectl get rs -l app=my-app

# Describe
kubectl describe rs my-app-7d4b9c

# Scale (prefer scaling the parent Deployment)
kubectl scale rs my-app-7d4b9c --replicas=5
```

---

*Back to [Main README](../README.md)*
