# StatefulSets

> **StatefulSets** manage stateful applications — databases, message queues, and anything that needs stable identity, ordered deployment, and persistent storage.

---

## 📖 Table of Contents

- [StatefulSet vs Deployment](#statefulset-vs-deployment)
- [StatefulSet Anatomy](#statefulset-anatomy)
- [Stable Network Identity](#stable-network-identity)
- [Ordered Operations](#ordered-operations)
- [VolumeClaimTemplates](#volumeclaimtemplates)
- [Update Strategies](#update-strategies)
- [Common Use Cases](#common-use-cases)

---

## StatefulSet vs Deployment

| Feature | Deployment | StatefulSet |
|---------|-----------|-------------|
| Pod names | Random (`my-app-7d4b9c-xkj2p`) | Ordinal (`my-app-0`, `my-app-1`) |
| Pod identity | Interchangeable | Unique, stable |
| Scaling order | Parallel | Sequential |
| Delete order | Any order | Reverse order (N-1, N-2...) |
| Storage | Shared or none | Dedicated per pod |
| DNS | Single service | Per-pod DNS |
| Use case | Stateless apps | Databases, queues |

---

## StatefulSet Anatomy

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: production

spec:
  serviceName: postgres-headless  # REQUIRED: Must match headless service name
  replicas: 3

  selector:
    matchLabels:
      app: postgres

  # Ordered pod management (default)
  podManagementPolicy: OrderedReady  # or Parallel

  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 0  # Only update pods with ordinal >= partition

  template:
    metadata:
      labels:
        app: postgres
    spec:
      terminationGracePeriodSeconds: 60

      containers:
        - name: postgres
          image: postgres:16
          ports:
            - containerPort: 5432
              name: postgres

          env:
            - name: POSTGRES_DB
              value: mydb
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: username
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: password
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name

          resources:
            requests:
              cpu: "500m"
              memory: "1Gi"
            limits:
              cpu: "2"
              memory: "4Gi"

          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data

          livenessProbe:
            exec:
              command:
                - pg_isready
                - -U
                - postgres
            initialDelaySeconds: 30
            periodSeconds: 10

  # Each pod gets its own PVC — persists through pod rescheduling
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: fast-ssd
        resources:
          requests:
            storage: 100Gi
```

---

## Stable Network Identity

StatefulSets require a **Headless Service** for stable DNS.

```yaml
# Headless Service (clusterIP: None)
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
spec:
  clusterIP: None  # Makes it headless
  selector:
    app: postgres
  ports:
    - port: 5432
      name: postgres
```

**DNS records created:**

```
# Pod DNS format:
<pod-name>.<service-name>.<namespace>.svc.cluster.local

postgres-0.postgres-headless.production.svc.cluster.local
postgres-1.postgres-headless.production.svc.cluster.local
postgres-2.postgres-headless.production.svc.cluster.local
```

Each pod gets a **permanent, predictable DNS name** that survives restarts and rescheduling.

```yaml
# Use stable DNS in app config
env:
  - name: DB_PRIMARY
    value: "postgres-0.postgres-headless.production.svc.cluster.local"
  - name: DB_REPLICA_1
    value: "postgres-1.postgres-headless.production.svc.cluster.local"
```

---

## Ordered Operations

### Deployment (Scale Up)

```
Pod 0 starts → Pod 0 Ready → Pod 1 starts → Pod 1 Ready → Pod 2 starts
```

### Deletion (Scale Down)

```
Pod 2 deleted → Pod 2 gone → Pod 1 deleted → Pod 1 gone → Pod 0 deleted
```

### Why ordering matters for databases

```
postgres-0 → Primary (starts first, initializes cluster)
postgres-1 → Replica (joins existing primary)
postgres-2 → Replica (joins existing primary)

Scale down removes replicas first, never deletes primary
```

---

## VolumeClaimTemplates

Each pod gets its own PVC. The PVC persists even if the pod is deleted.

```
postgres-0  →  data-postgres-0  (PVC, 100Gi)
postgres-1  →  data-postgres-1  (PVC, 100Gi)
postgres-2  →  data-postgres-2  (PVC, 100Gi)
```

```bash
# PVCs are NOT deleted when StatefulSet is deleted
kubectl delete statefulset postgres
kubectl get pvc  # PVCs still exist!

# Must delete manually
kubectl delete pvc data-postgres-0 data-postgres-1 data-postgres-2
```

> ⚠️ This is intentional data protection. Clean up PVCs explicitly when decommissioning.

---

## Update Strategies

### RollingUpdate with Partition (staged rollouts)

```yaml
updateStrategy:
  type: RollingUpdate
  rollingUpdate:
    partition: 2  # Only update pods with ordinal >= 2
```

```
partition: 2 → only postgres-2 updated (canary)
partition: 1 → postgres-1 and postgres-2 updated
partition: 0 → all pods updated (full rollout)
```

**Staged rollout workflow:**

```bash
# Step 1: Update only replica (partition=2)
kubectl patch statefulset postgres -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":2}}}}'
kubectl set image statefulset/postgres postgres=postgres:17

# Step 2: Validate postgres-2 is healthy
kubectl exec postgres-2 -- psql -U postgres -c "SELECT version();"

# Step 3: Roll out to all replicas
kubectl patch statefulset postgres -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":0}}}}'
```

---

## Common Use Cases

### MySQL with Replication

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      initContainers:
        # Set server-id based on pod ordinal
        - name: init-mysql
          image: mysql:8.0
          command:
            - bash
            - -c
            - |
              ORDINAL=${HOSTNAME##*-}
              echo [mysqld] > /mnt/conf.d/server-id.cnf
              echo server-id=$((100 + $ORDINAL)) >> /mnt/conf.d/server-id.cnf
              if [[ $ORDINAL -eq 0 ]]; then
                cp /mnt/config-map/primary.cnf /mnt/conf.d/
              else
                cp /mnt/config-map/replica.cnf /mnt/conf.d/
              fi
          volumeMounts:
            - name: conf
              mountPath: /mnt/conf.d
      containers:
        - name: mysql
          image: mysql:8.0
          ports:
            - containerPort: 3306
          volumeMounts:
            - name: data
              mountPath: /var/lib/mysql
            - name: conf
              mountPath: /etc/mysql/conf.d
      volumes:
        - name: conf
          emptyDir: {}
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 100Gi
```

---

## Essential Commands

```bash
# View StatefulSet
kubectl get statefulset
kubectl describe statefulset postgres

# Check pod ordinals
kubectl get pods -l app=postgres

# Scale
kubectl scale statefulset postgres --replicas=5

# Watch ordered scaling
kubectl get pods -l app=postgres -w

# Check rollout status
kubectl rollout status statefulset/postgres

# Rollback
kubectl rollout undo statefulset/postgres

# Access specific pod
kubectl exec -it postgres-0 -- psql -U postgres

# Check PVCs
kubectl get pvc -l app=postgres
```

---

## Next Steps

- [DaemonSets →](./daemonsets.md)
- [Persistent Volumes →](../05-storage/persistent-volumes.md)
- [Storage Classes →](../05-storage/storage-classes.md)

---

*Back to [Main README](../README.md)*
