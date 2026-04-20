# Metrics & Prometheus

> **Prometheus** scrapes metrics from your apps and cluster. **Grafana** visualizes them. Together they're the industry standard for Kubernetes observability.

---

## 📖 Table of Contents

- [Prometheus Architecture](#prometheus-architecture)
- [Install kube-prometheus-stack](#install-kube-prometheus-stack)
- [ServiceMonitor & PodMonitor](#servicemonitor--podmonitor)
- [Alerting with AlertManager](#alerting-with-alertmanager)
- [Key Metrics to Monitor](#key-metrics-to-monitor)
- [Grafana Dashboards](#grafana-dashboards)
- [PromQL Essentials](#promql-essentials)

---

## Prometheus Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    PROMETHEUS STACK                         │
│                                                             │
│  ┌──────────────┐    scrapes     ┌──────────────────────┐   │
│  │  Prometheus  │───────────────►│  Apps with /metrics  │   │
│  │              │                └──────────────────────┘   │
│  │  Time Series │    scrapes     ┌──────────────────────┐   │
│  │  Database    │───────────────►│  Node Exporter       │   │
│  └──────┬───────┘                └──────────────────────┘   │
│         │                                                   │
│         │ queries    ┌───────────────┐                       │
│         └───────────►│   Grafana     │◄── User dashboards    │
│                      └───────────────┘                       │
│                                                             │
│  ┌──────────────┐                                           │
│  │ AlertManager │◄── Prometheus fires alerts                │
│  │              │──► Slack/PagerDuty/Email                  │
│  └──────────────┘                                           │
└─────────────────────────────────────────────────────────────┘
```

---

## Install kube-prometheus-stack

The all-in-one Helm chart: Prometheus + Grafana + AlertManager + exporters.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set grafana.adminPassword=admin123 \
  --set prometheus.prometheusSpec.retention=15d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.storageClassName=gp3 \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=50Gi
```

```bash
# Access Grafana
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80
# URL: http://localhost:3000  admin / admin123

# Access Prometheus
kubectl port-forward -n monitoring svc/kube-prometheus-stack-prometheus 9090:9090
# URL: http://localhost:9090

# Access AlertManager
kubectl port-forward -n monitoring svc/kube-prometheus-stack-alertmanager 9093:9093
```

---

## Expose App Metrics

### Add /metrics to your app

```python
# Python (prometheus-client)
from prometheus_client import Counter, Histogram, start_http_server

REQUEST_COUNT = Counter('http_requests_total', 'Total requests', ['method', 'endpoint', 'status'])
REQUEST_LATENCY = Histogram('http_request_duration_seconds', 'Request latency', ['endpoint'])

@app.route('/metrics')
def metrics():
    return generate_latest()
```

```go
// Go (prometheus/client_golang)
import "github.com/prometheus/client_golang/prometheus"
import "github.com/prometheus/client_golang/prometheus/promhttp"

var requestCount = prometheus.NewCounterVec(
    prometheus.CounterOpts{Name: "http_requests_total"},
    []string{"method", "status"},
)

http.Handle("/metrics", promhttp.Handler())
```

### Annotate Pod for scraping

```yaml
metadata:
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "8080"
    prometheus.io/path: "/metrics"
```

---

## ServiceMonitor & PodMonitor

The recommended way to configure scraping in kube-prometheus-stack:

```yaml
# ServiceMonitor — scrape via Service
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app-monitor
  namespace: monitoring
  labels:
    release: kube-prometheus-stack  # Must match Prometheus operator selector
spec:
  namespaceSelector:
    matchNames:
      - production
  selector:
    matchLabels:
      app: my-app
  endpoints:
    - port: metrics          # Port name in the Service
      path: /metrics
      interval: 30s          # Scrape every 30 seconds
      scrapeTimeout: 10s
      scheme: http
      # For HTTPS:
      # scheme: https
      # tlsConfig:
      #   caFile: /etc/prom-certs/ca.crt
```

```yaml
# PodMonitor — scrape pods directly (no Service needed)
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: my-app-pod-monitor
  namespace: monitoring
spec:
  namespaceSelector:
    matchNames:
      - production
  selector:
    matchLabels:
      app: my-app
  podMetricsEndpoints:
    - port: metrics
      path: /metrics
      interval: 30s
```

---

## Alerting with AlertManager

### PrometheusRule

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: my-app-alerts
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  groups:
    - name: my-app
      interval: 1m
      rules:
        # Alert when pod is down
        - alert: PodDown
          expr: kube_pod_status_ready{namespace="production",condition="true"} == 0
          for: 5m
          labels:
            severity: critical
            team: backend
          annotations:
            summary: "Pod {{ $labels.pod }} is not ready"
            description: "Pod {{ $labels.pod }} in namespace {{ $labels.namespace }} has been not ready for more than 5 minutes."
            runbook: "https://wiki.company.com/runbooks/pod-down"

        # Alert on high error rate
        - alert: HighErrorRate
          expr: |
            rate(http_requests_total{status=~"5.."}[5m]) /
            rate(http_requests_total[5m]) > 0.05
          for: 2m
          labels:
            severity: warning
          annotations:
            summary: "High error rate on {{ $labels.service }}"
            description: "Error rate is {{ $value | humanizePercentage }}"

        # Alert on high memory usage
        - alert: HighMemoryUsage
          expr: |
            container_memory_working_set_bytes{namespace="production"}
            / container_spec_memory_limit_bytes{namespace="production"} > 0.9
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Memory usage > 90% for {{ $labels.pod }}"

        # Recording rule (pre-computed for performance)
        - record: job:http_requests:rate5m
          expr: rate(http_requests_total[5m])
```

### AlertManager Config

```yaml
# alertmanager-config secret
apiVersion: v1
kind: Secret
metadata:
  name: alertmanager-kube-prometheus-stack-alertmanager
  namespace: monitoring
stringData:
  alertmanager.yaml: |
    global:
      resolve_timeout: 5m
      slack_api_url: 'https://hooks.slack.com/services/T.../B.../...'

    route:
      group_by: ['alertname', 'namespace']
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 12h
      receiver: 'slack-notifications'
      routes:
        - match:
            severity: critical
          receiver: 'pagerduty-critical'
        - match:
            severity: warning
          receiver: 'slack-notifications'

    receivers:
      - name: 'slack-notifications'
        slack_configs:
          - channel: '#alerts'
            title: '{{ .GroupLabels.alertname }}'
            text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
            send_resolved: true

      - name: 'pagerduty-critical'
        pagerduty_configs:
          - routing_key: 'your-pagerduty-key'
            description: '{{ .GroupLabels.alertname }}'
```

---

## Key Metrics to Monitor

### Node Metrics

```promql
# CPU usage per node
100 - (avg by(node) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage per node
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100

# Disk usage
(node_filesystem_size_bytes - node_filesystem_free_bytes) / node_filesystem_size_bytes * 100
```

### Pod Metrics

```promql
# CPU usage per pod
rate(container_cpu_usage_seconds_total{namespace="production", container!=""}[5m])

# Memory usage per pod
container_memory_working_set_bytes{namespace="production", container!=""}

# Pod restarts
increase(kube_pod_container_status_restarts_total[1h])

# Pods not ready
kube_pod_status_ready{condition="true"} == 0
```

### Application Metrics (RED Method)

```promql
# Rate: requests per second
rate(http_requests_total[5m])

# Errors: error percentage
rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) * 100

# Duration: p95 latency
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
```

---

## PromQL Essentials

```promql
# Instant vector (current value)
up

# Range vector (over time)
rate(http_requests_total[5m])

# Aggregation
sum(rate(http_requests_total[5m]))
sum by (namespace) (rate(http_requests_total[5m]))
avg by (pod) (container_memory_working_set_bytes)

# Filters
http_requests_total{status="200", method="GET"}
http_requests_total{status=~"5.."}      # Regex match
http_requests_total{namespace!="kube-system"}  # Not equal

# Math
rate(http_errors[5m]) / rate(http_requests[5m]) * 100

# Functions
increase(http_requests_total[1h])       # Absolute increase
irate(http_requests_total[5m])          # Instant rate (spiky)
rate(http_requests_total[5m])           # Avg rate (smooth)
histogram_quantile(0.99, ...)           # p99 latency
topk(5, rate(http_requests_total[5m]))  # Top 5
predict_linear(disk_free[1h], 4*3600)   # Predict in 4 hours
```

---

## Grafana Dashboards

```bash
# Pre-built dashboards (import by ID in Grafana UI)
# Kubernetes Cluster Overview:   315
# Node Exporter:                 1860
# Kubernetes Pods:               6417
# Nginx Ingress:                 9614
# PostgreSQL:                    9628
# Redis:                         763
```

---

*Back to [Main README](../README.md)*
