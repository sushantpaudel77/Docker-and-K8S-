# Logging in Kubernetes

> Centralized logging is essential for debugging distributed systems. Kubernetes logs flow from containers → node → log aggregator → storage → visualization.

---

## 📖 Table of Contents

- [Log Levels](#log-levels)
- [kubectl Logging](#kubectl-logging)
- [Cluster-Level Logging Architecture](#cluster-level-logging-architecture)
- [EFK Stack](#efk-stack-elasticsearch--fluentd--kibana)
- [Loki + Grafana Stack](#loki--grafana-stack-recommended)
- [Fluent Bit Configuration](#fluent-bit-configuration)

---

## kubectl Logging

```bash
# Basic logs
kubectl logs my-pod
kubectl logs my-pod -c container-name    # Specific container in multi-container pod
kubectl logs my-pod --previous           # Previous container instance (after crash)

# Stream logs live
kubectl logs my-pod -f
kubectl logs my-pod -f --tail=100        # Last 100 lines + follow

# Time-based
kubectl logs my-pod --since=1h           # Last 1 hour
kubectl logs my-pod --since-time='2024-01-15T10:00:00Z'

# All pods with a label
kubectl logs -l app=my-app -f --max-log-requests=10

# All containers in a pod
kubectl logs my-pod --all-containers=true

# Previous crash logs
kubectl logs my-pod --previous --tail=200
```

---

## Cluster-Level Logging Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        NODE                             │
│                                                         │
│  Pod → container stdout/stderr                          │
│           │                                             │
│           ▼                                             │
│  /var/log/containers/<pod>_<ns>_<container>.log         │
│  (symlink to /var/log/pods/...)                         │
│           │                                             │
│           ▼                                             │
│  ┌─────────────────────────────┐                        │
│  │  Log Agent (DaemonSet)      │                        │
│  │  Fluent Bit / Fluentd       │                        │
│  └──────────────┬──────────────┘                        │
└─────────────────┼───────────────────────────────────────┘
                  │
                  ▼
         Log Aggregator
     (Elasticsearch / Loki)
                  │
                  ▼
           Visualization
          (Kibana / Grafana)
```

---

## EFK Stack (Elasticsearch + Fluentd + Kibana)

```bash
# Deploy with Helm
helm repo add elastic https://helm.elastic.co

# Elasticsearch
helm install elasticsearch elastic/elasticsearch \
  --namespace logging \
  --create-namespace \
  --set replicas=3 \
  --set minimumMasterNodes=2 \
  --set resources.requests.memory=2Gi \
  --set resources.limits.memory=4Gi

# Kibana
helm install kibana elastic/kibana \
  --namespace logging \
  --set service.type=LoadBalancer

# Fluentd (DaemonSet)
helm install fluentd bitnami/fluentd \
  --namespace logging \
  --set aggregator.enabled=true \
  --set forwarder.enabled=true
```

---

## Loki + Grafana Stack (Recommended)

More cost-effective than EFK — indexes metadata only, not full text.

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

# Install Loki Stack (Loki + Promtail + Grafana)
helm install loki-stack grafana/loki-stack \
  --namespace logging \
  --create-namespace \
  --set grafana.enabled=true \
  --set promtail.enabled=true \
  --set loki.persistence.enabled=true \
  --set loki.persistence.size=50Gi

# Get Grafana admin password
kubectl get secret loki-stack-grafana -n logging \
  -o jsonpath='{.data.admin-password}' | base64 -d

# Access Grafana
kubectl port-forward -n logging svc/loki-stack-grafana 3000:80
```

**LogQL queries in Grafana:**

```logql
# All logs from a namespace
{namespace="production"}

# Logs from a specific app
{namespace="production", app="api-server"}

# Filter by log level
{app="api-server"} |= "ERROR"

# Parse JSON logs
{app="api-server"} | json | level="error"

# Rate of errors
rate({app="api-server"} |= "ERROR" [5m])

# Count by pod
sum by (pod) (count_over_time({namespace="production"} |= "ERROR" [1h]))
```

---

## Fluent Bit Configuration

Fluent Bit is lightweight (recommended over Fluentd for DaemonSet):

```yaml
# fluent-bit-config ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluent-bit-config
  namespace: logging
data:
  fluent-bit.conf: |
    [SERVICE]
        Flush         1
        Log_Level     info
        Parsers_File  parsers.conf

    [INPUT]
        Name              tail
        Path              /var/log/containers/*.log
        Parser            docker
        Tag               kube.*
        Refresh_Interval  5
        Mem_Buf_Limit     5MB
        Skip_Long_Lines   On

    [FILTER]
        Name                kubernetes
        Match               kube.*
        Kube_URL            https://kubernetes.default.svc:443
        Kube_CA_File        /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
        Kube_Token_File     /var/run/secrets/kubernetes.io/serviceaccount/token
        Merge_Log           On
        Keep_Log            Off
        K8S-Logging.Parser  On
        K8S-Logging.Exclude On

    [OUTPUT]
        Name            loki
        Match           kube.*
        Host            loki.logging.svc.cluster.local
        Port            3100
        Labels          job=fluent-bit,namespace=$kubernetes['namespace_name'],pod=$kubernetes['pod_name'],app=$kubernetes['labels']['app']
        Line_Format     json

  parsers.conf: |
    [PARSER]
        Name        docker
        Format      json
        Time_Key    time
        Time_Format %Y-%m-%dT%H:%M:%S.%L
        Time_Keep   On

    [PARSER]
        Name        cri
        Format      regex
        Regex       ^(?<time>[^ ]+) (?<stream>stdout|stderr) (?<logtag>[^ ]*) (?<log>.*)$
        Time_Key    time
        Time_Format %Y-%m-%dT%H:%M:%S.%L%z
```

---

## Structured Logging Best Practices

```json
// Log in JSON format for easy parsing
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "error",
  "message": "Database connection failed",
  "service": "api-server",
  "pod": "api-server-7d4b9c-xkj2p",
  "trace_id": "abc123",
  "error": "connection refused",
  "duration_ms": 5000,
  "user_id": "usr_123"
}
```

---

*Back to [Main README](../README.md)*
