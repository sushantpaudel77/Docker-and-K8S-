# Deployments

> A **Deployment** manages a ReplicaSet which manages Pods. It's how you run stateless applications with rolling updates, rollbacks, and scaling.

---

## 📖 Table of Contents

- [Deployment Anatomy](#deployment-anatomy)
- [Update Strategies](#update-strategies)
- [Scaling](#scaling)
- [Rollback](#rollback)
- [Canary Deployments](#canary-deployments)
- [Blue-Green Deployments](#blue-green-deployments)

---

## Deployment Anatomy

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: production
  labels:
    app: my-app

spec:
  replicas: 3

  # IMMUTABLE after creation — choose carefully
  selector:
    matchLabels:
      app: my-app

  # Rolling update strategy
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1         # Extra pods during update (absolute or %)
      maxUnavailable: 0   # Zero downtime: never take pods down before new ones ready

  # How long to wait before considering rollout stuck
  progressDeadlineSeconds: 600

  # Number of old ReplicaSets to retain for rollback
  revisionHistoryLimit: 10

  template:
    metadata:
      labels:
        app: my-app        # Must match spec.selector
        version: "2.0"
    spec:
      containers:
        - name: app
          image: my-app:2.0
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
```

---

## Update Strategies

### RollingUpdate (default)

Replaces pods gradually with zero downtime.

```
Initial:   [v1][v1][v1]
Step 1:    [v2][v1][v1][v1]  (maxSurge=1: extra pod created)
Step 2:    [v2][v2][v1]      (old pod removed)
Step 3:    [v2][v2][v2][v1]  (another new pod)
Final:     [v2][v2][v2]
```

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 25%        # 25% extra pods at a time
    maxUnavailable: 25%  # 25% can be down at a time
```

**Tuning for zero downtime:**
```yaml
rollingUpdate:
  maxSurge: 1
  maxUnavailable: 0  # Never remove old pod until new one is Ready
```

### Recreate Strategy

All old pods killed before new ones start. Causes downtime — use only when you must.

```yaml
strategy:
  type: Recreate

# Use when:
# - New version is incompatible with old (DB schema changes)
# - App can't run multiple versions simultaneously
```

---

## Scaling

```bash
# Scale manually
kubectl scale deployment my-app --replicas=10

# Scale via patch
kubectl patch deployment my-app -p '{"spec":{"replicas":5}}'

# Auto-scale based on CPU (HPA)
kubectl autoscale deployment my-app --min=2 --max=20 --cpu-percent=70
```

```yaml
# HPA manifest
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
```

---

## Rollback

```bash
# View rollout history
kubectl rollout history deployment/my-app

# View specific revision
kubectl rollout history deployment/my-app --revision=2

# Rollback to previous version
kubectl rollout undo deployment/my-app

# Rollback to specific revision
kubectl rollout undo deployment/my-app --to-revision=3

# Watch rollout progress
kubectl rollout status deployment/my-app

# Pause a rollout mid-way
kubectl rollout pause deployment/my-app

# Resume paused rollout
kubectl rollout resume deployment/my-app
```

**Annotate deployments for history:**

```bash
# Tag deployments with change-cause (shows in rollout history)
kubectl annotate deployment my-app \
  kubernetes.io/change-cause="Updated image to v2.1, fixed login bug"
```

---

## Canary Deployments

Run a small percentage of traffic on the new version before full rollout.

```yaml
# Production deployment — stable (90% traffic)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-stable
spec:
  replicas: 9
  selector:
    matchLabels:
      app: my-app
      track: stable
  template:
    metadata:
      labels:
        app: my-app
        track: stable
    spec:
      containers:
        - name: app
          image: my-app:1.0
---
# Canary deployment — new version (10% traffic)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-canary
spec:
  replicas: 1      # 1 out of 10 total = 10% traffic
  selector:
    matchLabels:
      app: my-app
      track: canary
  template:
    metadata:
      labels:
        app: my-app
        track: canary
    spec:
      containers:
        - name: app
          image: my-app:2.0
---
# Service selects BOTH deployments via shared label
apiVersion: v1
kind: Service
metadata:
  name: my-app
spec:
  selector:
    app: my-app   # Matches both stable and canary pods
  ports:
    - port: 80
      targetPort: 8080
```

---

## Blue-Green Deployments

Run two full environments, switch traffic instantly.

```yaml
# Blue deployment (current live)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
      slot: blue
  template:
    metadata:
      labels:
        app: my-app
        slot: blue
    spec:
      containers:
        - name: app
          image: my-app:1.0
---
# Green deployment (new version)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
      slot: green
  template:
    metadata:
      labels:
        app: my-app
        slot: green
    spec:
      containers:
        - name: app
          image: my-app:2.0
---
# Service — switch by changing selector
apiVersion: v1
kind: Service
metadata:
  name: my-app
spec:
  selector:
    app: my-app
    slot: blue  # Change to "green" to switch traffic instantly
  ports:
    - port: 80
      targetPort: 8080
```

```bash
# Switch traffic to green (instant, zero downtime)
kubectl patch service my-app -p '{"spec":{"selector":{"slot":"green"}}}'

# Rollback instantly
kubectl patch service my-app -p '{"spec":{"selector":{"slot":"blue"}}}'
```

---

## Essential Commands

```bash
# View deployment
kubectl get deployment my-app
kubectl get deployment my-app -o yaml
kubectl describe deployment my-app

# Watch pods rolling
kubectl get pods -l app=my-app -w

# Force pod restart (no image change)
kubectl rollout restart deployment/my-app

# Update image
kubectl set image deployment/my-app app=my-app:3.0

# Check ReplicaSets (tracks revisions)
kubectl get replicasets -l app=my-app
```

---

## Next Steps

- [StatefulSets →](./statefulsets.md)
- [Services →](../04-networking/services.md)
- [HPA & VPA →](../11-advanced/hpa-vpa.md)

---

*Back to [Main README](../README.md)*
