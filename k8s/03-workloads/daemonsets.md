# DaemonSets

> A **DaemonSet** ensures that **every node** (or a subset of nodes) runs a copy of a Pod. Perfect for node-level infrastructure components.

---

## 📖 Table of Contents

- [What is a DaemonSet?](#what-is-a-daemonset)
- [DaemonSet Anatomy](#daemonset-anatomy)
- [Node Selection](#node-selection)
- [Common Use Cases](#common-use-cases)
- [DaemonSet vs Deployment](#daemonset-vs-deployment)

---

## What is a DaemonSet?

```
Node 1  →  [DaemonSet Pod]
Node 2  →  [DaemonSet Pod]
Node 3  →  [DaemonSet Pod]
Node 4  →  [DaemonSet Pod]  ← automatically added when node joins

When a node is removed, the DaemonSet Pod is garbage collected.
```

**Key behaviors:**
- One pod per node (by default)
- Pods are automatically added to new nodes
- Pods are garbage collected when nodes are removed
- Bypass the scheduler — pods are placed by the DaemonSet controller

---

## DaemonSet Anatomy

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
  labels:
    app: node-exporter

spec:
  selector:
    matchLabels:
      app: node-exporter

  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1  # Update 1 node at a time

  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      # Run on control plane nodes too
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule

      hostNetwork: true   # Use host network namespace
      hostPID: true       # Access host process IDs

      containers:
        - name: node-exporter
          image: prom/node-exporter:v1.7.0
          ports:
            - containerPort: 9100
              hostPort: 9100  # Bind to host port
          args:
            - '--path.rootfs=/host'
          securityContext:
            privileged: true  # Node-level access
          volumeMounts:
            - name: host-root
              mountPath: /host
              readOnly: true
            - name: host-sys
              mountPath: /host/sys
              readOnly: true

      volumes:
        - name: host-root
          hostPath:
            path: /
        - name: host-sys
          hostPath:
            path: /sys

      # Ensure scheduling on all nodes
      priorityClassName: system-node-critical
```

---

## Node Selection

Run DaemonSet pods only on specific nodes:

```yaml
# Using nodeSelector
spec:
  template:
    spec:
      nodeSelector:
        node-type: worker          # Only on worker nodes
        kubernetes.io/os: linux    # Only on Linux nodes

# Using nodeAffinity (more expressive)
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: node-type
                    operator: In
                    values:
                      - gpu
                      - high-memory
```

**Tolerations for control plane:**

```yaml
tolerations:
  # Run on control plane nodes (tainted by default)
  - key: node-role.kubernetes.io/control-plane
    operator: Exists
    effect: NoSchedule

  # Run on nodes marked as not-ready
  - key: node.kubernetes.io/not-ready
    operator: Exists
    effect: NoExecute
    tolerationSeconds: 300

  # Run on nodes being drained
  - key: node.kubernetes.io/unreachable
    operator: Exists
    effect: NoExecute
    tolerationSeconds: 300
```

---

## Common Use Cases

| Use Case | Example |
|----------|---------|
| Log collection | Fluentd, Fluent Bit, Filebeat |
| Metrics collection | Prometheus Node Exporter, Datadog Agent |
| Network plugins | Calico, Cilium, Flannel |
| Storage plugins | Ceph, GlusterFS agents |
| Security agents | Falco, Sysdig, CrowdStrike |
| GPU drivers | NVIDIA device plugin |

### Fluent Bit log shipper example

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluent-bit
  namespace: logging
spec:
  selector:
    matchLabels:
      app: fluent-bit
  template:
    metadata:
      labels:
        app: fluent-bit
    spec:
      tolerations:
        - operator: Exists  # Run on ALL nodes including control-plane
      containers:
        - name: fluent-bit
          image: fluent/fluent-bit:2.2
          volumeMounts:
            - name: varlog
              mountPath: /var/log
            - name: varlibdockercontainers
              mountPath: /var/lib/docker/containers
              readOnly: true
            - name: fluent-bit-config
              mountPath: /fluent-bit/etc/
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
        - name: varlibdockercontainers
          hostPath:
            path: /var/lib/docker/containers
        - name: fluent-bit-config
          configMap:
            name: fluent-bit-config
```

---

## DaemonSet vs Deployment

| | DaemonSet | Deployment |
|-|-----------|-----------|
| Replicas | 1 per node | Specified count |
| Node scope | All (or selected) nodes | Scheduler chooses |
| Scale | Add/remove nodes | Change replicas |
| Use case | Infrastructure agents | Applications |

---

## Essential Commands

```bash
kubectl get daemonset -n monitoring
kubectl describe daemonset node-exporter -n monitoring
kubectl rollout status daemonset/node-exporter -n monitoring
kubectl rollout undo daemonset/node-exporter -n monitoring

# Check which nodes have the pod
kubectl get pods -l app=node-exporter -o wide
```

---

*Back to [Main README](../README.md)*
