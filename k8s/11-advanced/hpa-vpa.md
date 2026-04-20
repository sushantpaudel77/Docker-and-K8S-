# HPA & VPA — Auto-Scaling Workloads

> **HPA** scales the number of pods horizontally. **VPA** adjusts pod resource requests vertically. Together they ensure your apps are right-sized.

---

## 📖 Table of Contents

- [Horizontal Pod Autoscaler (HPA)](#horizontal-pod-autoscaler-hpa)
- [Vertical Pod Autoscaler (VPA)](#vertical-pod-autoscaler-vpa)
- [KEDA — Event-Driven Autoscaling](#keda--event-driven-autoscaling)
- [HPA vs VPA vs KEDA](#hpa-vs-vpa-vs-keda)

---

## Horizontal Pod Autoscaler (HPA)

Scales **replicas** based on metrics.

### Prerequisites

```bash
# Metrics Server must be installed
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Verify
kubectl top nodes
kubectl top pods
```

### CPU & Memory HPA

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app

  minReplicas: 2
  maxReplicas: 20

  metrics:
    # CPU-based scaling
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70   # Scale up when avg CPU > 70%

    # Memory-based scaling
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80

    # Absolute value (AverageValue)
    - type: Resource
      resource:
        name: cpu
        target:
          type: AverageValue
          averageValue: 500m        # 500m CPU per pod

  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60   # Wait 60s before scaling up again
      policies:
        - type: Pods
          value: 4                     # Add max 4 pods at once
          periodSeconds: 60
        - type: Percent
          value: 100                   # Or double the count
          periodSeconds: 60
      selectPolicy: Max                # Use the policy that adds most pods

    scaleDown:
      stabilizationWindowSeconds: 300  # Wait 5min before scaling down
      policies:
        - type: Pods
          value: 1                     # Remove max 1 pod at a time
          periodSeconds: 60
```

### Custom Metrics HPA (Prometheus Adapter)

```bash
# Install Prometheus Adapter
helm install prometheus-adapter prometheus-community/prometheus-adapter \
  --namespace monitoring \
  --set prometheus.url=http://kube-prometheus-stack-prometheus.monitoring.svc \
  --set prometheus.port=9090
```

```yaml
# Custom metric from Prometheus
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa-custom
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 50
  metrics:
    # Custom metric: requests per second
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second   # Defined in Prometheus Adapter config
        target:
          type: AverageValue
          averageValue: "100"              # 100 req/s per pod

    # External metric (e.g., SQS queue length)
    - type: External
      external:
        metric:
          name: sqs_queue_depth
          selector:
            matchLabels:
              queue: my-queue
        target:
          type: AverageValue
          averageValue: "30"               # 30 messages per pod
```

```bash
# HPA commands
kubectl get hpa -n production
kubectl describe hpa my-app-hpa -n production

# Watch HPA in action
kubectl get hpa my-app-hpa -w

# Generate load (for testing)
kubectl run load-gen --image=busybox --rm -it --restart=Never \
  -- sh -c "while true; do wget -q -O- http://my-app; done"
```

---

## Vertical Pod Autoscaler (VPA)

Automatically adjusts **CPU and memory requests** based on usage patterns.

```bash
# Install VPA
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler
./hack/vpa-up.sh

# Or with Helm
helm repo add fairwinds-stable https://charts.fairwinds.com/stable
helm install vpa fairwinds-stable/vpa -n vpa --create-namespace
```

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: my-app-vpa
  namespace: production
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app

  updatePolicy:
    updateMode: "Auto"      # Auto | Recreate | Initial | Off

  resourcePolicy:
    containerPolicies:
      - containerName: app
        minAllowed:
          cpu: 100m
          memory: 128Mi
        maxAllowed:
          cpu: 4
          memory: 8Gi
        controlledResources: ["cpu", "memory"]
        controlledValues: RequestsAndLimits  # RequestsAndLimits | RequestsOnly
```

**VPA Update Modes:**

| Mode | Behavior |
|------|---------|
| `Off` | Only provides recommendations, no changes |
| `Initial` | Sets resources at pod creation only |
| `Recreate` | Evicts and recreates pods to apply new resources |
| `Auto` | Currently same as Recreate |

```bash
# View VPA recommendations
kubectl describe vpa my-app-vpa -n production

# Example output:
# Recommendation:
#   Container Recommendations:
#     Container Name: app
#       Lower Bound:
#         Cpu:     100m
#         Memory:  256Mi
#       Target:
#         Cpu:     300m       ← Use this
#         Memory:  512Mi
#       Upper Bound:
#         Cpu:     1
#         Memory:  2Gi
```

> ⚠️ **HPA + VPA conflict**: Don't use both on CPU/memory for the same deployment. Use VPA in `Off` mode for recommendations only, or use VPA only for memory + HPA only for custom metrics.

---

## KEDA — Event-Driven Autoscaling

Scale to zero and based on external event sources (queues, streams, databases).

```bash
helm repo add kedacore https://kedacore.github.io/charts
helm install keda kedacore/keda -n keda --create-namespace
```

```yaml
# Scale based on AWS SQS queue depth
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: my-app-scaler
  namespace: production
spec:
  scaleTargetRef:
    name: my-app
  pollingInterval: 30      # Check every 30 seconds
  cooldownPeriod: 300      # Wait 5 minutes before scaling to zero
  minReplicaCount: 0       # Scale to ZERO when queue is empty
  maxReplicaCount: 100
  triggers:
    - type: aws-sqs-queue
      metadata:
        queueURL: https://sqs.us-east-1.amazonaws.com/123/my-queue
        queueLength: "10"  # 1 pod per 10 messages
        awsRegion: us-east-1
      authenticationRef:
        name: aws-trigger-auth

    # Kafka
    - type: kafka
      metadata:
        bootstrapServers: kafka:9092
        consumerGroup: my-app-group
        topic: my-topic
        lagThreshold: "100"

    # Redis list length
    - type: redis
      metadata:
        listName: job-queue
        listLength: "20"
        address: redis:6379

    # Cron-based (scale up during business hours)
    - type: cron
      metadata:
        timezone: America/New_York
        start: "0 8 * * 1-5"   # 8 AM weekdays
        end: "0 20 * * 1-5"    # 8 PM weekdays
        desiredReplicas: "10"
```

---

## HPA vs VPA vs KEDA

| | HPA | VPA | KEDA |
|-|-----|-----|------|
| Scales | Replicas | Pod resources | Replicas |
| Based on | CPU/memory/custom | Historical usage | External events |
| Scale to zero | ❌ | N/A | ✅ |
| Best for | Stateless web apps | Resource optimization | Queue workers, batch |
| Works with HPA | — | Carefully | ✅ |

---

*Back to [Main README](../README.md)*
