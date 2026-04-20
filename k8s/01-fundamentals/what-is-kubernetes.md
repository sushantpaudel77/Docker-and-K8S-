# What is Kubernetes?

> **Kubernetes** (also known as **k8s**) is an open-source container orchestration platform that automates deployment, scaling, and management of containerized applications.

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

---

## 📖 Table of Contents

- [Origin & History](#origin--history)
- [Why Kubernetes?](#why-kubernetes)
- [Key Problems It Solves](#key-problems-it-solves)
- [Kubernetes vs Docker](#kubernetes-vs-docker)
- [Core Use Cases](#core-use-cases)
- [What Kubernetes Is NOT](#what-kubernetes-is-not)

---

## Origin & History

Kubernetes was born inside **Google**, inspired by an internal system called **Borg** — Google's own container orchestrator that ran billions of containers per week. In **2014**, Google open-sourced Kubernetes, and it was donated to the **Cloud Native Computing Foundation (CNCF)** in 2016.

The name "Kubernetes" comes from Greek, meaning **helmsman** or **pilot** — hence the ship wheel logo ⚓.

```
Timeline:
  2003 → Google builds Borg (internal)
  2013 → Docker popularizes containers
  2014 → Google open-sources Kubernetes
  2016 → Kubernetes donated to CNCF
  2018 → CNCF graduates Kubernetes (first project to graduate)
  2024 → Industry standard for container orchestration
```

---

## Why Kubernetes?

Before Kubernetes, running containerized apps at scale was painful:

| Problem | Without k8s | With k8s |
|---------|------------|---------|
| App crashes | Manual restart | Automatic self-healing |
| Traffic spikes | Manual scaling | Auto-scaling |
| Deployments | Downtime | Rolling zero-downtime deploys |
| Config management | SSH into servers | Declarative YAML |
| Service discovery | Manual DNS/IPs | Built-in DNS |
| Resource usage | Over-provisioned VMs | Bin-packing on nodes |

---

## Key Problems It Solves

### 1. 🔄 Self-Healing
If a container crashes, Kubernetes restarts it automatically. If a node dies, pods are rescheduled on healthy nodes.

```
Pod crashes → Kubernetes detects → Restarts pod → Health check passes → Traffic restored
```

### 2. 📈 Auto-Scaling
Scale your application horizontally based on CPU, memory, or custom metrics.

```yaml
# Scale from 2 → 10 replicas based on CPU
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          averageUtilization: 70
```

### 3. 🚀 Zero-Downtime Deployments
Rolling updates replace old pods gradually while keeping your app running.

```
v1 v1 v1 v1   →   v2 v1 v1 v1   →   v2 v2 v1 v1   →   v2 v2 v2 v2
```

### 4. 🔧 Declarative Configuration
Define the **desired state** in YAML. Kubernetes continuously reconciles to match it.

```yaml
# "I want 3 replicas of nginx running" — Kubernetes makes it happen
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
```

### 5. 🌐 Service Discovery & Load Balancing
Every service gets a stable DNS name. Kubernetes automatically load-balances traffic.

```
my-service.my-namespace.svc.cluster.local → Pod 1
                                           → Pod 2
                                           → Pod 3
```

---

## Kubernetes vs Docker

> A common misconception: "Kubernetes replaces Docker." It doesn't — they work together.

| Feature | Docker | Kubernetes |
|---------|--------|------------|
| Purpose | Build & run containers | Orchestrate containers at scale |
| Scope | Single host | Multi-node cluster |
| Scaling | Manual (`docker run`) | Automatic (HPA) |
| Self-healing | No | Yes |
| Networking | Basic | Advanced (CNI plugins) |
| Load balancing | Manual | Built-in |

```
Docker  →  builds the container image
Kubernetes  →  decides WHERE, WHEN, and HOW MANY containers run
```

---

## Core Use Cases

- **Microservices architectures** — Deploy hundreds of services independently
- **CI/CD pipelines** — Canary, blue/green, rolling deployments
- **Machine learning** — GPU workloads with resource scheduling
- **Multi-tenant platforms** — Namespace-based isolation
- **Edge computing** — Lightweight k8s (k3s) on edge nodes
- **Stateful apps** — Databases with StatefulSets + PersistentVolumes

---

## What Kubernetes Is NOT

Understanding the boundaries of Kubernetes helps avoid misuse:

- ❌ **Not a CI/CD system** — use ArgoCD, GitHub Actions, Jenkins alongside it
- ❌ **Not a container runtime** — it uses Docker, containerd, CRI-O as runtimes
- ❌ **Not a service mesh** — use Istio, Linkerd for advanced traffic management
- ❌ **Not a monitoring solution** — use Prometheus, Grafana, Datadog
- ❌ **Not a secret management system** — use Vault, AWS Secrets Manager

---

## Next Steps

- [Kubernetes Architecture →](./architecture.md)
- [Core Concepts →](./core-concepts.md)
- [Installation Guide →](../02-installation-setup/minikube.md)

---

*Back to [Main README](../README.md)*
