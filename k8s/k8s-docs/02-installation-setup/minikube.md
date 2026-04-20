# Minikube — Local Kubernetes for Development

> Minikube runs a single-node Kubernetes cluster on your local machine. Perfect for learning, development, and testing.

![Minikube](https://img.shields.io/badge/Minikube-v1.32+-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

---

## 📖 Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [First Cluster](#first-cluster)
- [Essential Commands](#essential-commands)
- [Addons](#addons)
- [Profiles (Multiple Clusters)](#profiles-multiple-clusters)
- [Tips & Tricks](#tips--tricks)

---

## Prerequisites

| Requirement | Minimum |
|------------|---------|
| CPU | 2 cores |
| RAM | 2GB free |
| Disk | 20GB free |
| OS | macOS, Linux, Windows |
| Hypervisor | Docker, VirtualBox, HyperKit, Hyper-V |

---

## Installation

### macOS

```bash
# Using Homebrew (recommended)
brew install minikube

# Using curl
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-amd64
sudo install minikube-darwin-amd64 /usr/local/bin/minikube
```

### Linux

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

### Windows

```powershell
# Using winget
winget install Kubernetes.minikube

# Using Chocolatey
choco install minikube
```

### Install kubectl (if not already installed)

```bash
# macOS
brew install kubectl

# Linux
curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install kubectl /usr/local/bin/kubectl

# Windows
winget install Kubernetes.kubectl
```

---

## First Cluster

```bash
# Start with Docker driver (recommended)
minikube start --driver=docker

# Start with specific k8s version
minikube start --kubernetes-version=v1.30.0

# Start with more resources
minikube start \
  --cpus=4 \
  --memory=8192 \
  --disk-size=50g \
  --driver=docker

# Verify cluster is running
kubectl get nodes
# NAME       STATUS   ROLES           AGE   VERSION
# minikube   Ready    control-plane   1m    v1.30.0

# Check cluster info
kubectl cluster-info
```

---

## Essential Commands

```bash
# Cluster lifecycle
minikube start          # Start cluster
minikube stop           # Stop (preserves state)
minikube pause          # Pause (free resources, preserve state)
minikube unpause        # Resume
minikube delete         # Delete cluster
minikube delete --all   # Delete all clusters

# Status & info
minikube status         # Current status
minikube ip             # Get cluster IP
minikube version        # Minikube version
minikube kubectl --     # Use minikube's built-in kubectl

# Access services
minikube service <svc-name>              # Open in browser
minikube service <svc-name> --url        # Print URL only
minikube tunnel                          # Create tunnel for LoadBalancer IPs

# SSH into the node
minikube ssh

# Copy files to/from node
minikube cp ./local-file /path/on/node

# Logs
minikube logs           # Minikube logs
minikube logs --follow  # Stream logs
```

---

## Addons

Minikube ships with built-in addons:

```bash
# List all addons
minikube addons list

# Enable addons
minikube addons enable ingress          # NGINX Ingress Controller
minikube addons enable metrics-server   # For HPA to work
minikube addons enable dashboard        # Web UI
minikube addons enable registry         # Local container registry
minikube addons enable storage-provisioner  # Dynamic PVC provisioning

# Open dashboard
minikube dashboard

# Disable addon
minikube addons disable ingress
```

**Most useful addon combos:**

```bash
# For full local development stack
minikube addons enable ingress
minikube addons enable metrics-server
minikube addons enable dashboard
minikube addons enable storage-provisioner
```

---

## Profiles (Multiple Clusters)

Run multiple isolated clusters on the same machine:

```bash
# Create clusters with different profiles
minikube start -p dev --kubernetes-version=v1.28.0
minikube start -p staging --kubernetes-version=v1.30.0

# List profiles
minikube profile list

# Switch active profile
minikube profile dev

# Delete specific profile
minikube delete -p staging
```

---

## Tips & Tricks

### Use local Docker images without registry

```bash
# Point your shell to minikube's Docker daemon
eval $(minikube docker-env)

# Now build images — they're immediately available in minikube
docker build -t my-app:dev .

# Use in Pod spec (never pull)
image: my-app:dev
imagePullPolicy: Never
```

### Mount local directory

```bash
# Mount local directory into minikube
minikube mount /local/path:/mnt/host-data

# Use in a Pod
volumes:
  - name: host-data
    hostPath:
      path: /mnt/host-data
```

### Resource profiles

```bash
# Minimum (CI/CD, very constrained)
minikube start --cpus=2 --memory=2048

# Developer workstation
minikube start --cpus=4 --memory=8192

# Power user
minikube start --cpus=8 --memory=16384
```

### Useful aliases

```bash
# Add to ~/.bashrc or ~/.zshrc
alias mk='minikube'
alias mkk='minikube kubectl --'
alias mkstart='minikube start --driver=docker --cpus=4 --memory=8192'
alias mkstop='minikube stop'
```

---

## Troubleshooting

```bash
# Cluster won't start
minikube delete && minikube start  # Fresh start

# Out of space
minikube delete
docker system prune -a  # Clean Docker cache

# kubectl can't connect
minikube update-context

# Check component status
minikube status
kubectl get componentstatuses
```

---

## Next Steps

- [kubeadm for production clusters →](./kubeadm.md)
- [Managed Clusters (EKS/GKE/AKS) →](./managed-clusters.md)
- [Deploy your first app →](../03-workloads/deployments.md)

---

*Back to [Main README](../README.md)*
