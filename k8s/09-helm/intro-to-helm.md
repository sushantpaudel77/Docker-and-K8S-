# Intro to Helm

> **Helm** is the package manager for Kubernetes. Charts bundle k8s manifests into reusable, versioned packages.

---

## 📖 Table of Contents

- [Core Concepts](#core-concepts)
- [Install Helm](#install-helm)
- [Essential Commands](#essential-commands)
- [Working with Charts](#working-with-charts)
- [Values & Overrides](#values--overrides)

---

## Core Concepts

| Term | Description |
|------|-------------|
| **Chart** | Package of k8s manifests + templates |
| **Release** | A deployed instance of a chart |
| **Repository** | Collection of charts |
| **Values** | Configuration variables for a chart |
| **Template** | Go-template manifest with variables |

```
helm install my-release my-chart --values values.yaml
   │              │          │
   │              │          └── Chart name or path
   │              └───────────── Release name (unique in namespace)
   └──────────────────────────── Helm command
```

---

## Install Helm

```bash
# macOS
brew install helm

# Linux
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Windows
winget install Helm.Helm

# Verify
helm version
```

---

## Essential Commands

```bash
# Repository management
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update                          # Refresh chart index
helm repo list                            # Show added repos
helm search repo nginx                    # Search charts
helm search hub wordpress                 # Search Artifact Hub

# Installation
helm install my-release bitnami/nginx             # Install with release name
helm install my-release ./my-chart               # Install local chart
helm install my-release bitnami/nginx \
  --namespace production \
  --create-namespace \
  --values values.yaml \
  --set image.tag=1.25 \
  --set replicaCount=3 \
  --version 15.0.0                               # Pin chart version

# Dry run (preview without applying)
helm install my-release bitnami/nginx --dry-run --debug

# Upgrade
helm upgrade my-release bitnami/nginx --values values.yaml
helm upgrade --install my-release bitnami/nginx  # Install if not exists

# Rollback
helm history my-release                          # View revision history
helm rollback my-release 2                       # Rollback to revision 2

# Status & Info
helm list                                        # All releases
helm list -A                                     # All namespaces
helm status my-release
helm get values my-release                       # Current values
helm get manifest my-release                     # Rendered manifests
helm get notes my-release                        # Post-install notes

# Uninstall
helm uninstall my-release                        # Delete release
helm uninstall my-release --keep-history         # Keep history for rollback
```

---

## Working with Charts

```bash
# Inspect a chart before installing
helm show chart bitnami/postgresql
helm show values bitnami/postgresql              # All available values
helm show readme bitnami/postgresql

# Download chart locally
helm pull bitnami/postgresql
helm pull bitnami/postgresql --untar            # Extract

# Template rendering (debug)
helm template my-release bitnami/postgresql \
  --values values.yaml > rendered.yaml
```

---

## Values & Overrides

```bash
# Multiple values files (last wins)
helm install my-release my-chart \
  -f base-values.yaml \
  -f production-values.yaml

# Override on command line
helm install my-release my-chart \
  --set image.repository=my-registry/my-app \
  --set image.tag=2.0 \
  --set replicaCount=5 \
  --set "env[0].name=LOG_LEVEL" \
  --set "env[0].value=debug"

# Set from file
helm install my-release my-chart \
  --set-file config=./config.yaml \
  --set-string image.tag=latest
```

---

*Back to [Main README](../README.md)*
