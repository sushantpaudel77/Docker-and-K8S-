# Distributed Tracing

> Tracing follows a request as it travels through multiple services. Essential for debugging latency and errors in microservices.

---

## Concepts

```
Request: POST /api/order

Trace (end-to-end):
┌────────────────────────────────────────────────────────┐
│  api-gateway          [████████████████████████]  450ms │
│    └─ order-service     [████████████]  300ms           │
│         ├─ inventory-svc  [████]  100ms                 │
│         └─ payment-svc    [██████]  150ms               │
└────────────────────────────────────────────────────────┘

Each box is a "Span". All spans share one "Trace ID".
```

---

## OpenTelemetry (OTel)

The standard for instrumentation — vendor-neutral, supported by all tracing backends.

```bash
# Install OpenTelemetry Operator
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts

helm install opentelemetry-operator open-telemetry/opentelemetry-operator \
  --namespace observability \
  --create-namespace \
  --set "manager.collectorImage.repository=otel/opentelemetry-collector-contrib"
```

```yaml
# OpenTelemetry Collector
apiVersion: opentelemetry.io/v1alpha1
kind: OpenTelemetryCollector
metadata:
  name: otel-collector
  namespace: observability
spec:
  config: |
    receivers:
      otlp:
        protocols:
          grpc:
            endpoint: 0.0.0.0:4317
          http:
            endpoint: 0.0.0.0:4318

    processors:
      batch:
        timeout: 1s
        send_batch_size: 1024
      memory_limiter:
        limit_mib: 400

    exporters:
      jaeger:
        endpoint: jaeger-collector:14250
        tls:
          insecure: true
      # Also export to Tempo (Grafana)
      otlp/tempo:
        endpoint: tempo:4317
        tls:
          insecure: true

    service:
      pipelines:
        traces:
          receivers: [otlp]
          processors: [memory_limiter, batch]
          exporters: [jaeger, otlp/tempo]
```

---

## Jaeger Setup

```bash
helm repo add jaegertracing https://jaegertracing.github.io/helm-charts

# All-in-one for dev (not HA)
helm install jaeger jaegertracing/jaeger \
  --namespace observability \
  --set allInOne.enabled=true \
  --set storage.type=memory

# Production with Elasticsearch
helm install jaeger jaegertracing/jaeger \
  --namespace observability \
  --set storage.type=elasticsearch \
  --set storage.elasticsearch.host=elasticsearch.logging.svc.cluster.local

# Access UI
kubectl port-forward -n observability svc/jaeger-query 16686:16686
```

---

## Instrument Your App

### Go

```go
import (
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc"
    "go.opentelemetry.io/otel/sdk/trace"
)

// Initialize tracer
exporter, _ := otlptracegrpc.New(ctx,
    otlptracegrpc.WithEndpoint("otel-collector:4317"),
    otlptracegrpc.WithInsecure(),
)
tp := trace.NewTracerProvider(trace.WithBatcher(exporter))
otel.SetTracerProvider(tp)

// Use in code
tracer := otel.Tracer("my-service")
ctx, span := tracer.Start(ctx, "process-order")
defer span.End()
span.SetAttributes(attribute.String("order.id", orderID))
```

### Python

```python
from opentelemetry import trace
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

# Setup
provider = TracerProvider()
exporter = OTLPSpanExporter(endpoint="http://otel-collector:4317", insecure=True)
provider.add_span_processor(BatchSpanProcessor(exporter))
trace.set_tracer_provider(provider)

# Use
tracer = trace.get_tracer(__name__)
with tracer.start_as_current_span("process-payment") as span:
    span.set_attribute("payment.amount", 99.99)
    result = process_payment(amount)
```

---

## Auto-Instrumentation (No Code Changes)

OTel Operator can inject instrumentation automatically:

```yaml
apiVersion: opentelemetry.io/v1alpha1
kind: Instrumentation
metadata:
  name: auto-instrumentation
  namespace: production
spec:
  exporter:
    endpoint: http://otel-collector:4318
  propagators:
    - tracecontext
    - baggage
  python:
    image: ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-python:latest
  java:
    image: ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-java:latest
  nodejs:
    image: ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-nodejs:latest
```

```yaml
# Annotate your deployment to enable auto-instrumentation
metadata:
  annotations:
    instrumentation.opentelemetry.io/inject-python: "true"
    # instrumentation.opentelemetry.io/inject-java: "true"
    # instrumentation.opentelemetry.io/inject-nodejs: "true"
```

---

*Back to [Main README](../README.md)*
