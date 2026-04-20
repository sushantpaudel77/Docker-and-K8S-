# Pods

> A **Pod** is the smallest deployable unit in Kubernetes. It wraps one or more containers that share network and storage.

---

## 📖 Table of Contents

- [What is a Pod?](#what-is-a-pod)
- [Pod Anatomy](#pod-anatomy)
- [Pod Lifecycle](#pod-lifecycle)
- [Init Containers](#init-containers)
- [Sidecar Containers](#sidecar-containers)
- [Resource Requests & Limits](#resource-requests--limits)
- [Health Probes](#health-probes)
- [Pod QoS Classes](#pod-qos-classes)
- [Common Patterns](#common-patterns)

---

## What is a Pod?

```
┌──────────────────────────────────────┐
│              POD                     │
│                                      │
│   ┌────────────┐  ┌──────────────┐   │
│   │ Container 1│  │  Container 2 │   │
│   │  (app)     │  │  (sidecar)   │   │
│   └────────────┘  └──────────────┘   │
│                                      │
│   Shared:                            │
│   • Network namespace (same IP)      │
│   • localhost communication          │
│   • Volumes                          │
└──────────────────────────────────────┘
         │
         │ one IP per Pod
         ▼
   10.244.1.42
```

- Containers in a Pod share the **same network namespace** — they can communicate via `localhost`
- Containers in a Pod share **volumes**
- A Pod is **ephemeral** — never restarted in-place, always replaced
- In practice, you rarely create Pods directly — use Deployments, StatefulSets, etc.

---

## Pod Anatomy

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  namespace: production
  labels:
    app: my-app
    version: "2.0"
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "8080"

spec:
  # Scheduling
  nodeSelector:
    kubernetes.io/os: linux
  tolerations:
    - key: "spot"
      operator: "Equal"
      value: "true"
      effect: "NoSchedule"

  # Security
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 2000

  # Init containers run before app containers
  initContainers:
    - name: wait-for-db
      image: busybox:1.36
      command: ['sh', '-c', 'until nc -z db-service 5432; do sleep 2; done']

  containers:
    - name: app
      image: my-app:2.0
      ports:
        - containerPort: 8080
          protocol: TCP

      # Environment variables
      env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: url
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: log_level
        - name: POD_NAME          # Downward API
          valueFrom:
            fieldRef:
              fieldPath: metadata.name

      # Resource management
      resources:
        requests:
          cpu: "250m"
          memory: "256Mi"
        limits:
          cpu: "500m"
          memory: "512Mi"

      # Health checks
      livenessProbe:
        httpGet:
          path: /health
          port: 8080
        initialDelaySeconds: 30
        periodSeconds: 10
        failureThreshold: 3

      readinessProbe:
        httpGet:
          path: /ready
          port: 8080
        initialDelaySeconds: 5
        periodSeconds: 5

      startupProbe:
        httpGet:
          path: /health
          port: 8080
        failureThreshold: 30
        periodSeconds: 10

      # Volume mounts
      volumeMounts:
        - name: config-volume
          mountPath: /etc/config
          readOnly: true
        - name: data-volume
          mountPath: /data

      # Container security
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]

  volumes:
    - name: config-volume
      configMap:
        name: app-config
    - name: data-volume
      emptyDir: {}

  # Restart policy
  restartPolicy: Always   # Always | OnFailure | Never

  # Service account
  serviceAccountName: my-app-sa

  # Grace period for shutdown
  terminationGracePeriodSeconds: 60

  # DNS config
  dnsPolicy: ClusterFirst
```

---

## Pod Lifecycle

```
                    ┌─────────────────────────────────┐
                    │           POD PHASES             │
                    │                                  │
   Created ──► Pending ──► Running ──► Succeeded       │
                    │         │                        │
                    │         └──► Failed              │
                    │                                  │
                    │ Pending:  Scheduled, pulling img  │
                    │ Running:  At least 1 container OK │
                    │ Succeeded: All containers done    │
                    │ Failed:   At least 1 container ≠0│
                    │ Unknown:  Node unreachable        │
                    └─────────────────────────────────┘
```

**Container states:**

| State | Description |
|-------|-------------|
| `Waiting` | Pulling image, waiting for secrets |
| `Running` | Executing |
| `Terminated` | Finished (with exit code) |

```bash
# Check pod phase
kubectl get pod my-app -o jsonpath='{.status.phase}'

# Check container state
kubectl get pod my-app -o jsonpath='{.status.containerStatuses[0].state}'

# Full status
kubectl describe pod my-app
```

### Pod Termination Flow

```
kubectl delete pod my-app
         │
         ├─ 1. Pod enters Terminating state
         ├─ 2. preStop hook executes (if defined)
         ├─ 3. SIGTERM sent to containers
         ├─ 4. Wait terminationGracePeriodSeconds (default 30s)
         ├─ 5. SIGKILL if still running
         └─ 6. Pod removed from API
```

```yaml
# preStop hook example — drain connections gracefully
lifecycle:
  preStop:
    exec:
      command: ["/bin/sh", "-c", "sleep 5"]
```

---

## Init Containers

Init containers run **sequentially before app containers** start. Perfect for setup tasks.

```yaml
initContainers:
  # Wait for dependencies
  - name: wait-for-postgres
    image: postgres:15
    command:
      - sh
      - -c
      - until pg_isready -h postgres-service -p 5432; do sleep 2; done

  # Run database migrations
  - name: run-migrations
    image: my-app:2.0
    command: ["./migrate", "--up"]
    env:
      - name: DATABASE_URL
        valueFrom:
          secretKeyRef:
            name: db-secret
            key: url

  # Download config from S3
  - name: fetch-config
    image: amazon/aws-cli:latest
    command:
      - aws
      - s3
      - cp
      - s3://my-bucket/config.yaml
      - /config/config.yaml
    volumeMounts:
      - name: config
        mountPath: /config
```

---

## Sidecar Containers

Sidecars run **alongside the main container** to augment its functionality.

```yaml
containers:
  # Main app
  - name: app
    image: my-app:2.0
    ports:
      - containerPort: 8080

  # Log shipper sidecar
  - name: log-shipper
    image: fluent/fluent-bit:2.2
    volumeMounts:
      - name: logs
        mountPath: /var/log/app

  # Envoy proxy sidecar (service mesh)
  - name: envoy-proxy
    image: envoyproxy/envoy:v1.28
    ports:
      - containerPort: 9901  # admin
      - containerPort: 10000 # proxy

volumes:
  - name: logs
    emptyDir: {}
```

---

## Resource Requests & Limits

```yaml
resources:
  requests:
    cpu: "250m"      # 0.25 cores — scheduler uses this for placement
    memory: "256Mi"  # guaranteed memory
  limits:
    cpu: "1000m"     # 1 core — hard cap (throttled if exceeded)
    memory: "512Mi"  # hard cap (OOMKilled if exceeded)
```

**CPU units:**
- `1` = 1 vCPU/core
- `500m` = 0.5 vCPU (milliCPU)
- `100m` = 0.1 vCPU

**Memory units:**
- `Mi` = mebibytes (2^20 bytes) ← use this
- `Gi` = gibibytes
- `M` = megabytes (10^6) ← avoid confusion

> ⚠️ CPU limits throttle the container. Memory limits OOMKill it. Always set requests. Consider omitting CPU limits in latency-sensitive apps.

---

## Health Probes

Three types of probes:

| Probe | Purpose | Failure Action |
|-------|---------|---------------|
| `livenessProbe` | Is the app alive? | Restart container |
| `readinessProbe` | Is the app ready for traffic? | Remove from Service endpoints |
| `startupProbe` | Has the app finished starting? | Override liveness during startup |

```yaml
# HTTP probe
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
    httpHeaders:
      - name: X-Custom-Header
        value: Awesome
  initialDelaySeconds: 30
  periodSeconds: 10
  timeoutSeconds: 5
  successThreshold: 1
  failureThreshold: 3

# TCP probe
readinessProbe:
  tcpSocket:
    port: 5432
  initialDelaySeconds: 5
  periodSeconds: 10

# Exec probe
livenessProbe:
  exec:
    command:
      - cat
      - /tmp/healthy
  initialDelaySeconds: 5
  periodSeconds: 5
```

---

## Pod QoS Classes

Kubernetes assigns a QoS class based on resource configuration:

| Class | Condition | Eviction Priority |
|-------|-----------|-----------------|
| **Guaranteed** | requests == limits for all containers | Last to be evicted |
| **Burstable** | requests < limits | Middle |
| **BestEffort** | No requests or limits | First to be evicted |

```bash
kubectl get pod my-app -o jsonpath='{.status.qosClass}'
```

---

## Common Patterns

```bash
# Run a temporary debug pod
kubectl run debug --image=busybox --rm -it --restart=Never -- sh

# Run a pod on a specific node
kubectl run my-pod --image=nginx --overrides='{"spec":{"nodeName":"worker-1"}}'

# Copy files to/from pod
kubectl cp my-pod:/app/logs/error.log ./error.log
kubectl cp ./config.yaml my-pod:/etc/config.yaml

# Execute command in running pod
kubectl exec -it my-pod -- /bin/bash
kubectl exec my-pod -- env
kubectl exec my-pod -c sidecar-container -- ls /var/log

# Port forward to pod
kubectl port-forward pod/my-pod 8080:8080
```

---

## Next Steps

- [Deployments →](./deployments.md)
- [Resource Management →](../06-configuration/env-variables.md)
- [Security Context →](../07-security/pod-security.md)

---

*Back to [Main README](../README.md)*
