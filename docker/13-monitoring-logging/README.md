# 13 — Monitoring & Logging

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![Level](https://img.shields.io/badge/Level-Advanced-red)

> Gain full visibility into your Docker containers. Master logging drivers, `docker stats`, and set up Prometheus + Grafana for production observability.

---

## 📋 Table of Contents

- [Docker Logging Basics](#docker-logging-basics)
- [Logging Drivers](#logging-drivers)
- [Log Management Best Practices](#log-management-best-practices)
- [Container Stats & Metrics](#container-stats--metrics)
- [Prometheus + cAdvisor Setup](#prometheus--cadvisor-setup)
- [Grafana Dashboards](#grafana-dashboards)
- [Docker Daemon Metrics](#docker-daemon-metrics)
- [Centralized Logging (ELK / Loki)](#centralized-logging-elk--loki)
- [Health Checks & Alerting](#health-checks--alerting)

---

## Docker Logging Basics

```bash
# View container logs
docker logs my-container

# Follow logs in real-time
docker logs -f my-container

# Last 100 lines
docker logs --tail 100 my-container

# With timestamps
docker logs -t my-container

# Logs since a time
docker logs --since 30m my-container
docker logs --since 2024-01-15T10:00:00 my-container

# Combine: last 50 lines + follow + timestamps
docker logs -f --tail 50 -t my-container
```

### How Docker Logging Works

```
Container stdout/stderr
        │
        ▼
  Logging Driver
  ┌─────────────────────────────────────────┐
  │  json-file (default)                    │
  │  journald                               │
  │  syslog                                 │
  │  fluentd                                │
  │  awslogs                                │
  │  gcplogs                                │
  │  splunk                                 │
  └─────────────────────────────────────────┘
        │
        ▼
  Log Destination
```

---

## Logging Drivers

### json-file (Default)

Writes logs as JSON to files on the host.

```bash
# With log rotation (always configure this!)
docker run -d \
  --log-driver json-file \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  nginx

# Log files location
ls /var/lib/docker/containers/<container-id>/
# <container-id>-json.log
```

### Configure Default Logging in daemon.json

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3",
    "compress": "true"
  }
}
```

### journald

```bash
# Write to systemd journal
docker run -d \
  --log-driver journald \
  --log-opt tag="{{.Name}}/{{.ID}}" \
  nginx

# Read with journalctl
journalctl CONTAINER_NAME=nginx -f
journalctl -u docker.service -f
```

### syslog

```bash
docker run -d \
  --log-driver syslog \
  --log-opt syslog-address=tcp://logserver:514 \
  --log-opt tag="myapp" \
  nginx
```

### AWS CloudWatch Logs

```bash
docker run -d \
  --log-driver awslogs \
  --log-opt awslogs-region=us-east-1 \
  --log-opt awslogs-group=/myapp/production \
  --log-opt awslogs-stream=api-server \
  myapp
```

### Fluentd

```bash
docker run -d \
  --log-driver fluentd \
  --log-opt fluentd-address=localhost:24224 \
  --log-opt tag="myapp.{{.Name}}" \
  myapp
```

### Available Logging Drivers

| Driver | Description |
|--------|-------------|
| `json-file` | Default — JSON files on host |
| `journald` | systemd journal |
| `syslog` | syslog/rsyslog |
| `fluentd` | Fluentd / Fluent Bit |
| `awslogs` | AWS CloudWatch |
| `gcplogs` | Google Cloud Logging |
| `splunk` | Splunk HTTP Event Collector |
| `gelf` | Graylog Extended Log Format |
| `logentries` | Logentries |
| `none` | Disable logging |

---

## Log Management Best Practices

```bash
# ✅ Always configure log rotation
docker run -d \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  nginx

# ✅ Log to stdout/stderr (let Docker handle it)
# Your app should NOT write to files inside the container

# ✅ Use structured logging (JSON)
# Your app should output JSON logs for easy parsing

# ✅ Include correlation IDs in logs
# { "level": "info", "msg": "Request processed", "trace_id": "abc123", "duration_ms": 45 }

# ✅ Use labels for log routing
docker run -d \
  --label app=myapp \
  --label env=production \
  --label service=api \
  myapp
```

---

## Container Stats & Metrics

```bash
# Live stats (like top, for containers)
docker stats

# Stats for specific containers
docker stats container1 container2

# Single snapshot (no follow)
docker stats --no-stream

# Custom format
docker stats --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.NetIO}}\t{{.BlockIO}}"

# All containers including stopped
docker stats --all --no-stream
```

### Stats Output Explained

```
CONTAINER   CPU %   MEM USAGE / LIMIT    MEM %   NET I/O         BLOCK I/O
nginx       0.1%    12.5MiB / 512MiB     2.44%   648B / 4.58kB   0B / 0B
api         2.3%    128.4MiB / 512MiB    25.1%   1.2MB / 890kB   8MB / 0B
```

---

## Prometheus + cAdvisor Setup

Complete monitoring stack with Prometheus, cAdvisor, and Grafana.

```yaml
# docker-compose.monitoring.yml
version: "3.9"

services:
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:v0.47.2
    container_name: cadvisor
    privileged: true
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
      - /dev/disk/:/dev/disk:ro
    ports:
      - "8080:8080"
    networks:
      - monitoring
    restart: unless-stopped

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=15d'
      - '--web.enable-lifecycle'
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    ports:
      - "9090:9090"
    networks:
      - monitoring
    restart: unless-stopped
    depends_on:
      - cadvisor

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin123
      GF_USERS_ALLOW_SIGN_UP: "false"
      GF_SERVER_DOMAIN: localhost
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/dashboards:/etc/grafana/provisioning/dashboards:ro
      - ./grafana/datasources:/etc/grafana/provisioning/datasources:ro
    ports:
      - "3000:3000"
    networks:
      - monitoring
    restart: unless-stopped
    depends_on:
      - prometheus

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.ignored-mount-points=^/(sys|proc|dev|host|etc)($$|/)'
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    networks:
      - monitoring
    restart: unless-stopped

networks:
  monitoring:
    driver: bridge

volumes:
  prometheus-data:
  grafana-data:
```

### Prometheus Configuration

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  # Prometheus self-monitoring
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Docker container metrics via cAdvisor
  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']
    metrics_path: '/metrics'

  # Host metrics via node-exporter
  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']

  # Docker daemon metrics
  - job_name: 'docker'
    static_configs:
      - targets: ['172.17.0.1:9323']

  # Your application metrics
  - job_name: 'myapp'
    static_configs:
      - targets: ['api:8080']
    metrics_path: '/metrics'
```

---

## Grafana Dashboards

Import popular pre-built dashboards from grafana.com:

| Dashboard ID | Name |
|-------------|------|
| `193` | Docker & System Monitoring |
| `1860` | Node Exporter Full |
| `14282` | Cadvisor Exporter |
| `15120` | Docker Container & Host Overview |

```bash
# Start the stack
docker compose -f docker-compose.monitoring.yml up -d

# Access:
# Prometheus: http://localhost:9090
# Grafana:    http://localhost:3000 (admin/admin123)
# cAdvisor:   http://localhost:8080
```

### Key cAdvisor Metrics

```promql
# CPU usage per container
rate(container_cpu_usage_seconds_total{name!=""}[1m]) * 100

# Memory usage per container
container_memory_usage_bytes{name!=""} / 1024 / 1024

# Network I/O per container
rate(container_network_receive_bytes_total{name!=""}[1m])
rate(container_network_transmit_bytes_total{name!=""}[1m])

# Container restarts
increase(container_last_seen{name!=""}[5m])

# Running containers
count(container_last_seen{name!=""})
```

---

## Docker Daemon Metrics

```json
// /etc/docker/daemon.json
{
  "metrics-addr": "127.0.0.1:9323",
  "experimental": true
}
```

```bash
# Verify metrics endpoint
curl http://localhost:9323/metrics | grep docker_

# Key daemon metrics
# docker_engine_container_states_containers  — running/stopped/paused counts
# docker_engine_image_pulls_bytes_total      — bytes pulled
# docker_engine_daemon_engine_info           — daemon info
```

---

## Centralized Logging (ELK / Loki)

### Grafana Loki Stack (Lightweight)

```yaml
# loki-stack.yml
version: "3.9"

services:
  loki:
    image: grafana/loki:2.9.3
    ports:
      - "3100:3100"
    command: -config.file=/etc/loki/local-config.yaml
    volumes:
      - loki-data:/loki
    networks:
      - logging

  promtail:
    image: grafana/promtail:2.9.3
    volumes:
      - /var/log:/var/log:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - ./promtail-config.yml:/etc/promtail/config.yml:ro
    command: -config.file=/etc/promtail/config.yml
    networks:
      - logging
    depends_on:
      - loki

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - grafana-data:/var/lib/grafana
    networks:
      - logging

networks:
  logging:

volumes:
  loki-data:
  grafana-data:
```

```yaml
# promtail-config.yml
server:
  http_listen_port: 9080

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: docker
    static_configs:
      - targets:
          - localhost
        labels:
          job: docker
          __path__: /var/lib/docker/containers/*/*-json.log
    pipeline_stages:
      - json:
          expressions:
            output: log
            stream: stream
            timestamp: time
      - labels:
          stream:
      - output:
          source: output
```

---

## Health Checks & Alerting

### Prometheus Alerting Rules

```yaml
# alerts.yml
groups:
  - name: containers
    rules:
      - alert: ContainerDown
        expr: absent(container_last_seen{name="myapp"})
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Container myapp is down"

      - alert: HighCPU
        expr: rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100 > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU in {{ $labels.name }}: {{ $value }}%"

      - alert: HighMemory
        expr: (container_memory_usage_bytes{name!=""} / container_spec_memory_limit_bytes{name!=""}) * 100 > 90
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "High memory in {{ $labels.name }}: {{ $value }}%"

      - alert: ContainerRestarting
        expr: increase(kube_pod_container_status_restarts_total[15m]) > 3
        for: 0m
        labels:
          severity: warning
        annotations:
          summary: "Container restarting frequently"
```

---

## 🔑 Key Takeaways

> - Always configure **log rotation** — unmanaged logs will fill your disk
> - Use `docker stats` for quick resource checks — Prometheus for long-term trends
> - **cAdvisor** is the standard for container metrics — pair with Prometheus
> - **Loki** is lightweight and great for log aggregation without Elasticsearch
> - Never write logs to files inside containers — always use stdout/stderr
> - Set up **alerting** on container down, high CPU/memory, and frequent restarts

---

[← 12 Docker Swarm](../12-docker-swarm/README.md) | [14 CI/CD →](../14-ci-cd-integration/README.md)

---

*[← Back to Main Index](../README.md)*
