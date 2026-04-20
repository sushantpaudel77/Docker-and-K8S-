# 09 — Docker Registry

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Level](https://img.shields.io/badge/Level-Intermediate-yellow)

> Store, manage, and distribute Docker images. Master Docker Hub, private registries, cloud registries (ECR, GCR, ACR), and Harbor.

---

## 📋 Table of Contents

- [What is a Docker Registry?](#what-is-a-docker-registry)
- [Docker Hub](#docker-hub)
- [Private Registry (Self-Hosted)](#private-registry-self-hosted)
- [AWS ECR](#aws-ecr)
- [Google Artifact Registry (GCR)](#google-artifact-registry)
- [Azure Container Registry (ACR)](#azure-container-registry)
- [GitHub Container Registry (GHCR)](#github-container-registry)
- [Harbor](#harbor)
- [Registry Authentication](#registry-authentication)
- [Image Naming Conventions](#image-naming-conventions)

---

## What is a Docker Registry?

A Docker Registry is a **storage and distribution system** for Docker images.

```
Developer
    │
    │  docker push myimage:1.0
    ▼
┌──────────────────────────────┐
│       Docker Registry        │
│  ┌─────────────────────────┐ │
│  │  Repository: myimage    │ │
│  │  Tags: 1.0, 1.1, latest │ │
│  └─────────────────────────┘ │
└──────────────────────────────┘
    │
    │  docker pull myimage:1.0
    ▼
Production Server / CI/CD Pipeline
```

| Registry | Type | Best For |
|----------|------|---------|
| Docker Hub | Public/Private | Open source, small teams |
| AWS ECR | Cloud | AWS workloads |
| GCP Artifact Registry | Cloud | GCP workloads |
| Azure ACR | Cloud | Azure workloads |
| GitHub GHCR | Cloud | GitHub-integrated projects |
| Harbor | Self-hosted | Enterprise, on-prem |
| Docker Registry v2 | Self-hosted | Simple private registry |

---

## Docker Hub

The default public registry at `hub.docker.com`.

```bash
# Login
docker login
docker login -u myusername

# Pull a public image
docker pull nginx:alpine
docker pull myusername/myapp:1.0

# Tag and push
docker tag myapp:latest myusername/myapp:1.0
docker push myusername/myapp:1.0

# Logout
docker logout
```

### Docker Hub Image Naming

```
myusername/myapp:1.0
───────────────────────────────
^          ^     ^
Namespace  Repo  Tag

# Official images (no namespace)
nginx:alpine
postgres:15
node:18-alpine
```

### Docker Hub Rate Limits

| Account | Pull Limit |
|---------|-----------|
| Anonymous | 100 pulls/6hr (per IP) |
| Free | 200 pulls/6hr |
| Pro/Team | Unlimited |

```bash
# Authenticate to increase rate limits
docker login
docker pull nginx:alpine  # Authenticated pull
```

---

## Private Registry (Self-Hosted)

Run the official Docker Registry V2 image.

### Quick Start

```bash
# Start a basic local registry
docker run -d \
  --name registry \
  --restart unless-stopped \
  -p 5000:5000 \
  -v registry-data:/var/lib/registry \
  registry:2
```

### Secure Registry with TLS

```bash
# Generate self-signed cert (or use Let's Encrypt)
mkdir -p /certs
openssl req -newkey rsa:4096 -nodes -sha256 \
  -keyout /certs/domain.key \
  -x509 -days 365 \
  -out /certs/domain.crt \
  -subj "/CN=myregistry.local"

# Run with TLS
docker run -d \
  --name registry \
  --restart unless-stopped \
  -p 443:5000 \
  -v /certs:/certs:ro \
  -v registry-data:/var/lib/registry \
  -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/domain.crt \
  -e REGISTRY_HTTP_TLS_KEY=/certs/domain.key \
  registry:2
```

### Registry with Authentication

```bash
# Create htpasswd file
docker run --rm \
  --entrypoint htpasswd \
  httpd:2 -Bbn myuser mypassword > /auth/htpasswd

# Run registry with auth
docker run -d \
  --name registry \
  -p 5000:5000 \
  -v /auth:/auth:ro \
  -v registry-data:/var/lib/registry \
  -e REGISTRY_AUTH=htpasswd \
  -e REGISTRY_AUTH_HTPASSWD_REALM="Registry Realm" \
  -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd \
  registry:2
```

### Using the Private Registry

```bash
# Tag for private registry
docker tag myapp:latest localhost:5000/myapp:1.0

# Push
docker push localhost:5000/myapp:1.0

# Pull
docker pull localhost:5000/myapp:1.0

# List repositories (API)
curl http://localhost:5000/v2/_catalog

# List tags for a repo
curl http://localhost:5000/v2/myapp/tags/list
```

---

## AWS ECR

Amazon Elastic Container Registry — integrated with AWS IAM.

```bash
# Authenticate (requires AWS CLI configured)
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  123456789012.dkr.ecr.us-east-1.amazonaws.com

# Create a repository
aws ecr create-repository \
  --repository-name myapp \
  --image-scanning-configuration scanOnPush=true \
  --region us-east-1

# Tag image for ECR
docker tag myapp:latest \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0

# Push
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0

# Pull
docker pull 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:1.0
```

### ECR Lifecycle Policy

```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Keep last 10 images",
      "selection": {
        "tagStatus": "tagged",
        "tagPrefixList": ["v"],
        "countType": "imageCountMoreThan",
        "countNumber": 10
      },
      "action": {
        "type": "expire"
      }
    }
  ]
}
```

---

## Google Artifact Registry

```bash
# Configure Docker to authenticate with GCR
gcloud auth configure-docker us-central1-docker.pkg.dev

# Tag image
docker tag myapp:latest \
  us-central1-docker.pkg.dev/my-project/my-repo/myapp:1.0

# Push
docker push us-central1-docker.pkg.dev/my-project/my-repo/myapp:1.0

# Pull
docker pull us-central1-docker.pkg.dev/my-project/my-repo/myapp:1.0
```

---

## Azure Container Registry (ACR)

```bash
# Login to ACR
az acr login --name myregistry

# Or with Docker
docker login myregistry.azurecr.io \
  -u $(az acr credential show -n myregistry --query username -o tsv) \
  -p $(az acr credential show -n myregistry --query passwords[0].value -o tsv)

# Tag and push
docker tag myapp:latest myregistry.azurecr.io/myapp:1.0
docker push myregistry.azurecr.io/myapp:1.0

# Build directly in ACR (no local Docker needed!)
az acr build --registry myregistry --image myapp:1.0 .
```

---

## GitHub Container Registry (GHCR)

```bash
# Create a Personal Access Token (PAT) with write:packages scope
# Settings → Developer settings → Personal access tokens

# Login
echo $GITHUB_TOKEN | docker login ghcr.io -u $GITHUB_USERNAME --password-stdin

# Tag and push
docker tag myapp:latest ghcr.io/myusername/myapp:1.0
docker push ghcr.io/myusername/myapp:1.0

# Pull (public images don't need auth)
docker pull ghcr.io/myusername/myapp:1.0
```

### GitHub Actions Integration

```yaml
# .github/workflows/docker.yml
- name: Login to GHCR
  uses: docker/login-action@v3
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}

- name: Build and push
  uses: docker/build-push-action@v5
  with:
    push: true
    tags: ghcr.io/${{ github.repository }}:${{ github.sha }}
```

---

## Harbor

Enterprise-grade self-hosted registry with security scanning, RBAC, and replication.

### Deploy Harbor with Docker Compose

```bash
# Download Harbor installer
wget https://github.com/goharbor/harbor/releases/download/v2.9.0/harbor-online-installer-v2.9.0.tgz
tar xzvf harbor-online-installer-v2.9.0.tgz

# Configure
cd harbor
cp harbor.yml.tmpl harbor.yml
vim harbor.yml  # Set hostname, TLS, DB password, etc.

# Install
sudo ./install.sh --with-trivy  # Trivy = vulnerability scanner
```

### Harbor Features

| Feature | Description |
|---------|-------------|
| RBAC | Role-based access control |
| Vulnerability Scanning | CVE scanning via Trivy/Clair |
| Image Signing | Notary/Cosign integration |
| Replication | Sync with other registries |
| Proxy Cache | Cache images from public registries |
| Quota Management | Storage quotas per project |
| Audit Logs | Complete audit trail |

```bash
# Using Harbor
docker login harbor.company.com
docker tag myapp:1.0 harbor.company.com/myproject/myapp:1.0
docker push harbor.company.com/myproject/myapp:1.0
```

---

## Registry Authentication

### Credential Helpers

```bash
# macOS — Keychain
brew install docker-credential-helper
# Credentials stored in macOS Keychain

# AWS ECR — Auto-refreshes tokens
pip install amazon-ecr-credential-helper
# ~/.docker/config.json:
# { "credHelpers": { "123456789.dkr.ecr.us-east-1.amazonaws.com": "ecr-login" } }

# GCR
gcloud components install docker-credential-gcr
docker-credential-gcr configure-docker
```

### `~/.docker/config.json`

```json
{
  "auths": {
    "https://index.docker.io/v1/": {
      "auth": "base64encodeduser:pass"
    },
    "myregistry.io": {}
  },
  "credHelpers": {
    "123456789.dkr.ecr.us-east-1.amazonaws.com": "ecr-login",
    "gcr.io": "gcloud",
    "ghcr.io": "gh"
  }
}
```

### Kubernetes Pull Secrets

```bash
# Create a pull secret for Kubernetes
kubectl create secret docker-registry regcred \
  --docker-server=myregistry.io \
  --docker-username=myuser \
  --docker-password=mypassword \
  --docker-email=me@company.com

# Reference in Pod spec
# spec:
#   imagePullSecrets:
#   - name: regcred
```

---

## Image Naming Conventions

```bash
# Pattern:
# [registry/][namespace/]repository[:tag][@digest]

# Docker Hub (official)
nginx:1.25-alpine

# Docker Hub (user image)
myusername/myapp:1.0.0

# Private registry
myregistry.company.com:5000/team/myapp:1.0.0

# With digest (immutable)
nginx@sha256:abc123def456...

# Tag conventions
myapp:latest          # ⚠️ Avoid in production
myapp:1               # Major version
myapp:1.2             # Major.minor
myapp:1.2.3           # Exact version ✅
myapp:1.2.3-alpine    # Version + variant ✅
myapp:abc1234         # Git commit SHA ✅ (CI/CD)
myapp:2024-01-15      # Date-based ✅
```

---

## 🔑 Key Takeaways

> - Use cloud registries (ECR/GCR/ACR) if you're already on that cloud platform
> - Use GHCR for GitHub-based projects — free and seamlessly integrated
> - Harbor is the best self-hosted option for enterprises needing RBAC + scanning
> - Always use credential helpers — never store plain passwords in `config.json`
> - Pin to digest (`@sha256:...`) for truly immutable image references in production
> - Set lifecycle policies on your registry to clean up old images automatically

---

[← 08 Docker Compose](../08-docker-compose/README.md) | [10 Multi-Stage Builds →](../10-multi-stage-builds/README.md)

---

*[← Back to Main Index](../README.md)*
