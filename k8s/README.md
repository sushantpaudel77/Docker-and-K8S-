# ☸️ Kubernetes A-to-Z Documentation

> **The complete Kubernetes reference for DevOps & Cloud engineers.**  
> From fundamentals to production-grade advanced topics — everything you need to know.

![Kubernetes](https://img.shields.io/badge/Kubernetes-1.30+-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge)
![Maintained](https://img.shields.io/badge/Maintained-Yes-blue?style=for-the-badge)

---

## 📚 Table of Contents

| # | Section | Topics |
|---|---------|--------|
| 01 | [Fundamentals](#01-fundamentals) | Architecture, Core Concepts |
| 02 | [Installation & Setup](#02-installation--setup) | Minikube, kubeadm, EKS/GKE/AKS |
| 03 | [Workloads](#03-workloads) | Pods, Deployments, StatefulSets, Jobs |
| 04 | [Networking](#04-networking) | Services, Ingress, DNS, Network Policies |
| 05 | [Storage](#05-storage) | PV, PVC, StorageClasses |
| 06 | [Configuration](#06-configuration) | ConfigMaps, Secrets, Env Vars |
| 07 | [Security](#07-security) | RBAC, Pod Security, Service Accounts |
| 08 | [Observability](#08-observability) | Logging, Metrics, Tracing |
| 09 | [Helm](#09-helm) | Charts, Releases, Helmfile |
| 10 | [CI/CD](#10-cicd) | ArgoCD, GitHub Actions, Jenkins |
| 11 | [Advanced](#11-advanced) | HPA/VPA, CRDs, Operators, Autoscaler |
| 12 | [Cheatsheets](#12-cheatsheets) | kubectl commands, Troubleshooting |

---

## 01. Fundamentals

| File | Description |
|------|-------------|
| [What is Kubernetes?](./01-fundamentals/what-is-kubernetes.md) | Origin, use cases, why it matters |
| [Architecture](./01-fundamentals/architecture.md) | Control plane, nodes, components deep-dive |
| [Core Concepts](./01-fundamentals/core-concepts.md) | Objects, namespaces, labels, annotations |

## 02. Installation & Setup

| File | Description |
|------|-------------|
| [Minikube](./02-installation-setup/minikube.md) | Local cluster for development |
| [kubeadm](./02-installation-setup/kubeadm.md) | Production cluster bootstrapping |
| [Managed Clusters](./02-installation-setup/managed-clusters.md) | EKS, GKE, AKS setup guides |

## 03. Workloads

| File | Description |
|------|-------------|
| [Pods](./03-workloads/pods.md) | The atomic unit of k8s |
| [ReplicaSets](./03-workloads/replicasets.md) | Maintaining desired pod count |
| [Deployments](./03-workloads/deployments.md) | Rolling updates, rollbacks |
| [StatefulSets](./03-workloads/statefulsets.md) | Stateful applications |
| [DaemonSets](./03-workloads/daemonsets.md) | Node-level workloads |
| [Jobs & CronJobs](./03-workloads/jobs-cronjobs.md) | Batch and scheduled tasks |

## 04. Networking

| File | Description |
|------|-------------|
| [Services](./04-networking/services.md) | ClusterIP, NodePort, LoadBalancer |
| [Ingress](./04-networking/ingress.md) | HTTP routing and TLS termination |
| [Network Policies](./04-networking/network-policies.md) | Pod-level firewall rules |
| [DNS](./04-networking/dns.md) | CoreDNS, service discovery |

## 05. Storage

| File | Description |
|------|-------------|
| [Volumes](./05-storage/volumes.md) | emptyDir, hostPath, configMap volumes |
| [Persistent Volumes](./05-storage/persistent-volumes.md) | PV, PVC lifecycle |
| [Storage Classes](./05-storage/storage-classes.md) | Dynamic provisioning |

## 06. Configuration

| File | Description |
|------|-------------|
| [ConfigMaps](./06-configuration/configmaps.md) | Non-sensitive configuration |
| [Secrets](./06-configuration/secrets.md) | Sensitive data management |
| [Environment Variables](./06-configuration/env-variables.md) | Env injection patterns |

## 07. Security

| File | Description |
|------|-------------|
| [RBAC](./07-security/rbac.md) | Roles, ClusterRoles, Bindings |
| [Service Accounts](./07-security/service-accounts.md) | Pod identity and permissions |
| [Pod Security](./07-security/pod-security.md) | SecurityContext, PSA |
| [Network Policies](./07-security/network-policies-security.md) | Zero-trust networking |

## 08. Observability

| File | Description |
|------|-------------|
| [Logging](./08-observability/logging.md) | Fluentd, Loki, EFK stack |
| [Metrics & Prometheus](./08-observability/metrics-prometheus.md) | Prometheus + Grafana setup |
| [Tracing](./08-observability/tracing.md) | Jaeger, OpenTelemetry |

## 09. Helm

| File | Description |
|------|-------------|
| [Intro to Helm](./09-helm/intro-to-helm.md) | Package manager for k8s |
| [Writing Charts](./09-helm/writing-charts.md) | Templates, values, helpers |
| [Helmfile](./09-helm/helmfile.md) | Declarative Helm management |

## 10. CI/CD

| File | Description |
|------|-------------|
| [GitOps with ArgoCD](./10-cicd/gitops-argocd.md) | GitOps pattern + ArgoCD setup |
| [GitHub Actions](./10-cicd/github-actions.md) | Deploy to k8s via GHA |
| [Jenkins](./10-cicd/jenkins.md) | Jenkins pipelines for k8s |

## 11. Advanced

| File | Description |
|------|-------------|
| [HPA & VPA](./11-advanced/hpa-vpa.md) | Auto-scaling workloads |
| [Custom Resources & CRDs](./11-advanced/custom-resources-crds.md) | Extending the k8s API |
| [Operators](./11-advanced/operators.md) | Building k8s operators |
| [Cluster Autoscaler](./11-advanced/cluster-autoscaler.md) | Node-level auto-scaling |

## 12. Cheatsheets

| File | Description |
|------|-------------|
| [kubectl Commands](./12-cheatsheets/kubectl-commands.md) | Every kubectl command you need |
| [Troubleshooting](./12-cheatsheets/troubleshooting.md) | Debug pods, nodes, networking |

---

## 🛠️ Prerequisites

- Basic understanding of Linux/containers
- Docker installed
- `kubectl` CLI installed — [Install Guide](https://kubernetes.io/docs/tasks/tools/)

## 🤝 Contributing

PRs are welcome! Please open an issue first to discuss major changes.

## 📄 License

MIT © — Free to use, share, and modify.
