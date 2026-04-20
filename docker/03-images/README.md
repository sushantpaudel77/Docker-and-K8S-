# 03 — Docker Images

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-green)

> Master Docker images — the building blocks of every container. Learn to pull, build, tag, inspect, and manage images like a pro.

---

## 📋 Table of Contents

- [What is a Docker Image?](#what-is-a-docker-image)
- [Image Naming & Tags](#image-naming--tags)
- [Pulling Images](#pulling-images)
- [Building Images](#building-images)
- [Listing & Inspecting Images](#listing--inspecting-images)
- [Tagging Images](#tagging-images)
- [Pushing Images](#pushing-images)
- [Image Layers](#image-layers)
- [Removing Images](#removing-images)
- [Image Export & Import](#image-export--import)
- [Common Base Images](#common-base-images)

---

## What is a Docker Image?

A Docker image is a **read-only, layered filesystem** that contains everything needed to run an application:

- Application code
- Runtime (Node.js, Python, Java, etc.)
- Libraries and dependencies
- Environment variables
- Configuration files

```
┌────────────────────────────┐  ← Layer 4: App code (COPY . .)
├────────────────────────────┤  ← Layer 3: npm install (RUN npm install)
├────────────────────────────┤  ← Layer 2: Set workdir (WORKDIR /app)
├────────────────────────────┤  ← Layer 1: Base OS (FROM node:18-alpine)
└────────────────────────────┘
         Read-only layers
```

> Each instruction in a Dockerfile creates a new read-only layer. Layers are cached and shared between images.

---

## Image Naming & Tags

```
docker.io / library / nginx : 1.25-alpine
──────────┬─────────┬───────────┬──────────
  Registry  Namespace  Image name   Tag
```

| Part | Example | Meaning |
|------|---------|---------|
| Registry | `docker.io` | Where the image is stored (default: Docker Hub) |
| Namespace | `myusername` | User or organization |
| Image name | `nginx` | Name of the image |
| Tag | `1.25-alpine` | Version or variant |

### Common Tags

```bash
nginx:latest       # Latest stable (avoid in production)
nginx:1.25         # Specific major.minor
nginx:1.25.3       # Exact version (best for prod)
nginx:alpine       # Alpine-based (small)
nginx:1.25-alpine  # Specific version + Alpine
```

> ⚠️ **Never use `:latest` in production.** Pin to a specific version for reproducibility.

---

## Pulling Images

```bash
# Pull latest tag (not recommended for prod)
docker pull nginx

# Pull specific version
docker pull nginx:1.25.3

# Pull from a specific registry
docker pull ghcr.io/owner/image:tag
docker pull public.ecr.aws/nginx/nginx:latest
docker pull registry.k8s.io/pause:3.9

# Pull for a specific platform (e.g., on M1 Mac pulling amd64)
docker pull --platform linux/amd64 nginx:latest

# Pull all tags of an image
docker pull --all-tags nginx
```

---

## Building Images

```bash
# Build from Dockerfile in current directory
docker build -t myapp:1.0 .

# Build from a different Dockerfile path
docker build -f ./docker/Dockerfile.prod -t myapp:prod .

# Build with build arguments
docker build --build-arg NODE_ENV=production -t myapp:1.0 .

# Build without using cache
docker build --no-cache -t myapp:1.0 .

# Build for multiple platforms (requires buildx)
docker buildx build --platform linux/amd64,linux/arm64 -t myapp:1.0 --push .

# Build and show detailed output
docker build --progress=plain -t myapp:1.0 .
```

### BuildKit (Recommended)

BuildKit is the modern, faster build backend:

```bash
# Enable BuildKit (set in .bashrc/.zshrc)
export DOCKER_BUILDKIT=1

# Or use docker buildx directly
docker buildx build -t myapp:1.0 .
```

---

## Listing & Inspecting Images

```bash
# List all local images
docker images
docker image ls

# List with filters
docker images --filter "dangling=true"       # Untagged images
docker images --filter "label=env=prod"      # By label
docker images --filter "before=nginx:1.25"   # Before certain image

# Show image sizes formatted
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"

# Inspect image metadata (JSON output)
docker inspect nginx:latest

# Show image history (layers)
docker history nginx:latest
docker history --no-trunc nginx:latest

# Show image digest (sha256 hash)
docker images --digests nginx
```

### Useful inspect queries

```bash
# Get image OS
docker inspect --format='{{.Os}}' nginx

# Get exposed ports
docker inspect --format='{{json .Config.ExposedPorts}}' nginx

# Get environment variables
docker inspect --format='{{json .Config.Env}}' nginx
```

---

## Tagging Images

```bash
# Tag an existing image
docker tag nginx:latest myrepo/nginx:custom

# Tag a built image
docker build -t myapp .
docker tag myapp myregistry.io/myorg/myapp:v1.2.3
docker tag myapp myregistry.io/myorg/myapp:latest

# Tag with commit SHA (great for CI/CD)
docker tag myapp myrepo/myapp:$(git rev-parse --short HEAD)
```

---

## Pushing Images

```bash
# Login to Docker Hub
docker login

# Login to a private registry
docker login myregistry.io
docker login -u $USERNAME -p $PASSWORD myregistry.io

# Push to Docker Hub
docker push myusername/myapp:1.0

# Push to private registry
docker push myregistry.io/myorg/myapp:1.0

# Push all tags
docker push --all-tags myusername/myapp
```

> 🔐 **Never use `-p` flag in scripts with plain text passwords.** Use `docker login` with stdin:
> ```bash
> echo $REGISTRY_PASSWORD | docker login -u $REGISTRY_USER --password-stdin
> ```

---

## Image Layers

Understanding layers is critical for optimizing images.

```bash
# View layer history
docker history myapp:1.0

# Output example:
# IMAGE         CREATED      SIZE    COMMENT
# abc123        1 min ago    2.3kB   COPY . .
# def456        2 min ago    45MB    RUN npm install
# ghi789        3 min ago    0B      WORKDIR /app
# jkl012        1 week ago   128MB   FROM node:18-alpine
```

### Layer Caching Rules

```dockerfile
# ❌ BAD — Dependencies reinstall every time code changes
FROM node:18-alpine
COPY . .
RUN npm install

# ✅ GOOD — Dependencies cached unless package.json changes
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./   # Copy only package files first
RUN npm install          # This layer is cached
COPY . .                 # Code changes don't bust npm cache
```

---

## Removing Images

```bash
# Remove a specific image
docker rmi nginx:latest
docker image rm nginx:latest

# Remove multiple images
docker rmi nginx:latest redis:alpine

# Force remove (even if container uses it)
docker rmi -f nginx:latest

# Remove all dangling (untagged) images
docker image prune

# Remove all unused images (not just dangling)
docker image prune -a

# Remove all images (nuclear option)
docker rmi $(docker images -q)

# Remove images older than 24h
docker image prune --filter "until=24h"
```

---

## Image Export & Import

Useful for air-gapped environments or transferring images without a registry.

```bash
# Save image to a tar file
docker save nginx:latest -o nginx.tar
docker save nginx:latest | gzip > nginx.tar.gz

# Load image from tar file
docker load -i nginx.tar
docker load < nginx.tar.gz

# Export a container filesystem (different from save!)
docker export mycontainer -o container.tar

# Import as image from tar
docker import container.tar myimage:latest
```

> 💡 `docker save/load` preserves layers and metadata. `docker export/import` creates a flat image without layer history.

---

## Common Base Images

| Image | Size | Use Case |
|-------|------|----------|
| `alpine:3.19` | ~7MB | Minimal base, great for small images |
| `debian:bookworm-slim` | ~75MB | Debian-based, good compatibility |
| `ubuntu:22.04` | ~80MB | Ubuntu base |
| `node:18-alpine` | ~50MB | Node.js apps |
| `python:3.11-slim` | ~130MB | Python apps |
| `golang:1.21-alpine` | ~250MB | Go build stage |
| `nginx:alpine` | ~20MB | Web server |
| `redis:7-alpine` | ~30MB | Redis cache |
| `postgres:15-alpine` | ~230MB | PostgreSQL |
| `gcr.io/distroless/static` | ~2MB | No shell, ultra-secure |

---

## 🔑 Key Takeaways

> - Images are read-only layered filesystems
> - Always pin image versions in production — never use `:latest`
> - Order Dockerfile instructions to maximize layer cache hits
> - Use `docker history` to debug image size issues
> - Use `docker image prune -a` to reclaim disk space
> - Enable BuildKit for faster, more efficient builds

---

[← 02 Installation](../02-installation/README.md) | [04 Containers →](../04-containers/README.md)

---

*[← Back to Main Index](../README.md)*
