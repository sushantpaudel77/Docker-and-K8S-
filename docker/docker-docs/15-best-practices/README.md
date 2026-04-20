# 15 — Docker Best Practices

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Level](https://img.shields.io/badge/Level-All_Levels-blue)

> The definitive production-ready guide. Every pattern, anti-pattern, optimization, and pro tip distilled into one reference document.

---

## 📋 Table of Contents

- [Image Best Practices](#image-best-practices)
- [Dockerfile Best Practices](#dockerfile-best-practices)
- [Container Runtime Best Practices](#container-runtime-best-practices)
- [Security Best Practices](#security-best-practices)
- [Networking Best Practices](#networking-best-practices)
- [Storage Best Practices](#storage-best-practices)
- [Performance Optimization](#performance-optimization)
- [Production Checklist](#production-checklist)
- [Common Anti-Patterns](#common-anti-patterns)
- [Useful Aliases & Scripts](#useful-aliases--scripts)

---

## Image Best Practices

### Use Minimal Base Images

```dockerfile
# ❌ Avoid fat base images for production
FROM ubuntu:22.04
FROM node:18

# ✅ Use slim/alpine variants
FROM node:18-alpine
FROM python:3.11-slim
FROM debian:bookworm-slim

# ✅ For static binaries, use distroless or scratch
FROM gcr.io/distroless/static-debian12
FROM scratch
```

### Image Size Comparison

| Base Image | Compressed Size |
|-----------|----------------|
| `ubuntu:22.04` | ~30MB |
| `debian:slim` | ~30MB |
| `alpine:3.19` | ~3.5MB |
| `distroless/static` | ~1.5MB |
| `scratch` | 0MB |
| `node:18` | ~340MB |
| `node:18-alpine` | ~55MB |
| `node:18-slim` | ~190MB |

### Pin Exact Versions

```dockerfile
# ❌ Non-deterministic — changes without warning
FROM node:18
FROM node:latest
FROM node:18-alpine

# ✅ Pinned — guaranteed reproducibility
FROM node:18.19.0-alpine3.19
FROM postgres:15.4-alpine3.18

# ✅ Gold standard — pin by digest (immutable)
FROM node@sha256:a3b4c5d6e7f8a9b0...
```

---

## Dockerfile Best Practices

### Layer Cache Optimization

```dockerfile
# ❌ BAD — COPY . before installing deps busts cache on every code change
FROM node:18-alpine
WORKDIR /app
COPY . .                # Cache busted on ANY file change
RUN npm install         # Reinstalls ALL deps every time

# ✅ GOOD — Install deps first, copy code last
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./   # Only changes when deps change
RUN npm ci              # Cached unless package.json changes
COPY . .                # Code changes here only
```

### Minimize Layers

```dockerfile
# ❌ Creates 4 layers
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y git
RUN apt-get clean

# ✅ Creates 1 layer + cleans up in same RUN
RUN apt-get update \
    && apt-get install -y \
        curl \
        git \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
```

### Non-Root User

```dockerfile
# ✅ Always use non-root user
FROM node:18-alpine

RUN addgroup -S app && adduser -S app -G app
WORKDIR /app
COPY --chown=app:app package*.json ./
RUN npm ci
COPY --chown=app:app . .

USER app   # ALWAYS before CMD
CMD ["node", "server.js"]
```

### Use COPY, Not ADD

```dockerfile
# ❌ ADD has surprising behavior
ADD . /app

# ✅ COPY is explicit and predictable
COPY . /app

# ✅ COPY with ownership
COPY --chown=user:group . /app
```

### Exec Form for CMD/ENTRYPOINT

```dockerfile
# ❌ Shell form — spawns sh, doesn't receive signals properly
CMD node server.js
ENTRYPOINT /start.sh

# ✅ Exec form — direct process, handles signals correctly (PID 1)
CMD ["node", "server.js"]
ENTRYPOINT ["/start.sh"]
```

### Use HEALTHCHECK

```dockerfile
# ✅ Always add health checks
HEALTHCHECK --interval=30s --timeout=10s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1
```

### Use .dockerignore

```
# .dockerignore
.git
.gitignore
node_modules
npm-debug.log
.env
.env.*
*.md
dist
build
coverage
.nyc_output
.DS_Store
Thumbs.db
*.test.js
__tests__
docs
Dockerfile*
docker-compose*.yml
.dockerignore
```

---

## Container Runtime Best Practices

### Always Set Resource Limits

```bash
# ❌ No limits — one container can starve all others
docker run myapp

# ✅ Always constrain memory and CPU
docker run \
  --memory="512m" \
  --memory-swap="512m" \
  --cpus="1.0" \
  --pids-limit=200 \
  myapp
```

### Use Restart Policies

```bash
# ✅ Use unless-stopped for persistent services
docker run -d --restart=unless-stopped myapp

# ✅ Use on-failure for one-off tasks
docker run --restart=on-failure:3 myapp
```

### Name Your Containers

```bash
# ❌ Unnamed — Docker generates random names
docker run -d nginx

# ✅ Named — easy to reference and manage
docker run -d --name web-server nginx
```

### Use Read-Only Filesystems

```bash
# ✅ Immutable container filesystem
docker run \
  --read-only \
  --tmpfs /tmp:rw,size=100m \
  myapp
```

---

## Security Best Practices

```bash
# ✅ Drop all capabilities
docker run \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \
  --security-opt no-new-privileges \
  myapp

# ✅ Don't use --privileged (almost never needed)
# ❌ docker run --privileged myapp  ← gives full host access!

# ✅ Bind ports to localhost only
docker run -p 127.0.0.1:8080:80 myapp

# ✅ Scan before pushing
trivy image myapp:latest
```

### Secrets Management

```bash
# ❌ Secrets in environment variables
docker run -e DB_PASSWORD=supersecret myapp

# ❌ Secrets in Dockerfile
ENV API_KEY=abc123

# ✅ Secrets via files (Docker Secrets)
docker secret create db_password - <<< "mysecret"
docker service create --secret db_password myapp

# ✅ Secrets injected at runtime from vault
DB_PASS=$(vault kv get -field=password secret/myapp)
docker run -e DB_PASSWORD="$DB_PASS" myapp
```

---

## Networking Best Practices

```bash
# ❌ Use default bridge network
docker run myapp   # Gets default bridge — no DNS

# ✅ Create and use custom networks
docker network create app-network
docker run --network app-network myapp

# ✅ Use internal networks for backend services
docker network create --internal backend

# ✅ Separate frontend and backend
docker network create frontend
docker network create --internal backend
docker run --network frontend --network backend api     # Bridge
docker run --network frontend nginx                     # Frontend only
docker run --network backend postgres                   # Backend only
```

---

## Storage Best Practices

```bash
# ❌ Writing important data to container layer
docker run myapp   # Data lives in writable layer → gone on rm

# ✅ Use named volumes for persistent data
docker run -v postgres-data:/var/lib/postgresql/data postgres

# ✅ Use bind mounts for development
docker run -v $(pwd)/src:/app/src myapp:dev

# ✅ Use tmpfs for sensitive temp data
docker run --tmpfs /tmp:rw,size=100m myapp

# ✅ Backup volumes regularly
docker run --rm \
  -v postgres-data:/data:ro \
  -v $(pwd)/backups:/backup \
  alpine tar czf /backup/pg-$(date +%Y%m%d).tar.gz -C /data .
```

---

## Performance Optimization

### Build Performance

```bash
# ✅ Enable BuildKit
export DOCKER_BUILDKIT=1
docker build -t myapp .

# ✅ Use Buildx for advanced caching
docker buildx build \
  --cache-from type=registry,ref=myapp:cache \
  --cache-to type=registry,ref=myapp:cache,mode=max \
  -t myapp:latest .

# ✅ Use .dockerignore to reduce build context
# Build context size should be under 100MB ideally
```

### Runtime Performance

```bash
# ✅ Use host network for high-throughput apps
docker run --network host myapp

# ✅ Use appropriate storage driver
# Check: docker info | grep "Storage Driver"
# overlay2 is optimal for modern Linux kernels

# ✅ Use tmpfs for heavy temp I/O
docker run --tmpfs /tmp:rw,size=500m myapp

# ✅ Set OOM kill priority
docker run --oom-score-adj=-500 critical-service  # Less likely to be OOM killed
```

---

## Production Checklist

```
Images
──────────────────────────────────────────────────
☐ Non-root user defined (USER instruction)
☐ Specific version tag (not :latest)
☐ Minimal base image (alpine/slim/distroless)
☐ Multi-stage build (no build tools in prod)
☐ .dockerignore file present
☐ HEALTHCHECK defined
☐ OCI labels added
☐ Image scanned with Trivy (no critical CVEs)
☐ No secrets in image layers

Containers
──────────────────────────────────────────────────
☐ Memory limit set (--memory)
☐ CPU limit set (--cpus)
☐ PID limit set (--pids-limit)
☐ Restart policy set (unless-stopped)
☐ Read-only filesystem (--read-only) where possible
☐ All capabilities dropped (--cap-drop ALL)
☐ no-new-privileges set
☐ Named container or service

Networking
──────────────────────────────────────────────────
☐ Custom bridge network (not default)
☐ Ports bound to 127.0.0.1 if not public
☐ Internal network for backend services
☐ No unnecessary ports exposed

Storage
──────────────────────────────────────────────────
☐ Named volumes for persistent data
☐ Volume backup strategy in place
☐ Logs configured with rotation (max-size, max-file)
☐ No sensitive data in writable container layer

Operations
──────────────────────────────────────────────────
☐ Monitoring set up (Prometheus/Grafana or equivalent)
☐ Log aggregation configured (Loki/ELK/CloudWatch)
☐ Alerts defined (container down, high CPU/mem)
☐ CI/CD pipeline with automated scanning
☐ Image cleanup policy configured (docker image prune)
☐ Registry lifecycle policy set (delete old images)
☐ Rollback strategy defined and tested
```

---

## Common Anti-Patterns

### ❌ Anti-Pattern 1: Running Multiple Services in One Container

```dockerfile
# ❌ BAD — violates "one concern per container"
CMD nginx & postgres & node server.js

# ✅ GOOD — separate containers, use Compose
```

### ❌ Anti-Pattern 2: Using `latest` in Production

```bash
# ❌ Non-deterministic, breaks reproducibility
docker pull myapp:latest

# ✅ Pin your versions
docker pull myapp:1.2.3
```

### ❌ Anti-Pattern 3: Storing Secrets in Images

```dockerfile
# ❌ Secret baked into image layer
ENV DB_PASSWORD=hunter2
RUN echo "$API_KEY" >> /app/.env
```

### ❌ Anti-Pattern 4: Running as Root

```dockerfile
# ❌ Default is root if you don't specify USER
FROM node:18
CMD ["node", "server.js"]  # Runs as root!
```

### ❌ Anti-Pattern 5: Not Cleaning Build Artifacts

```dockerfile
# ❌ Build tools stay in the image
FROM node:18
RUN npm install     # Includes devDependencies
RUN npm run build
# devDeps + build cache bloat the image

# ✅ Multi-stage removes them
FROM node:18 AS builder
RUN npm install && npm run build

FROM node:18-alpine AS production
COPY --from=builder /app/dist ./dist
```

### ❌ Anti-Pattern 6: Ignoring Log Rotation

```bash
# ❌ Logs grow unbounded, fill disk
docker run myapp

# ✅ Always configure rotation
docker run --log-opt max-size=10m --log-opt max-file=3 myapp
```

---

## Useful Aliases & Scripts

```bash
# Add to ~/.bashrc or ~/.zshrc

# Docker cleanup
alias dprune='docker system prune -af --volumes'
alias dclean='docker container prune -f && docker image prune -f && docker volume prune -f'

# Quick container shell
dsh() { docker exec -it "$1" sh; }
dbash() { docker exec -it "$1" bash; }

# Kill all running containers
alias dkill='docker kill $(docker ps -q)'

# Remove all stopped containers
alias drm='docker rm $(docker ps -aq -f status=exited)'

# Remove all dangling images
alias drmi='docker rmi $(docker images -f "dangling=true" -q)'

# Quick logs
dlogs() { docker logs -f --tail=50 "$1"; }

# Stats snapshot
alias dstats='docker stats --no-stream --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"'

# Show container IPs
dips() {
  docker ps -q | xargs -I{} docker inspect {} \
    --format='{{.Name}} → {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
}

# Docker disk usage
alias ddf='docker system df'
```

### Cleanup Script

```bash
#!/bin/bash
# docker-cleanup.sh

echo "🐳 Docker cleanup starting..."

# Remove stopped containers
echo "Removing stopped containers..."
docker container prune -f

# Remove dangling images
echo "Removing dangling images..."
docker image prune -f

# Remove unused volumes
echo "Removing unused volumes..."
docker volume prune -f

# Remove unused networks
echo "Removing unused networks..."
docker network prune -f

echo "✅ Cleanup complete!"
docker system df
```

---

## 🔑 The Golden Rules

> 1. **One process per container** — keeps things simple and debuggable
> 2. **Non-root user always** — single biggest security win
> 3. **Pin your versions** — latest is not a version
> 4. **Multi-stage builds** — keep production images lean
> 5. **Resource limits always** — protect the host from noisy containers
> 6. **Scan before you ship** — CVEs caught early are cheap to fix
> 7. **Logs to stdout/stderr** — let the platform handle aggregation
> 8. **Named volumes for data** — container filesystems are ephemeral
> 9. **Custom networks** — get DNS, lose the default bridge
> 10. **Healthchecks** — because orchestrators need to know if you're healthy

---

[← 14 CI/CD Integration](../14-ci-cd-integration/README.md)

---

*[← Back to Main Index](../README.md)*
