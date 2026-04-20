# 05 — Dockerfile

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Level](https://img.shields.io/badge/Level-Intermediate-yellow)

> Write production-grade Dockerfiles. Learn every instruction, understand layer caching, and master best practices that make the difference between amateur and pro images.

---

## 📋 Table of Contents

- [What is a Dockerfile?](#what-is-a-dockerfile)
- [All Dockerfile Instructions](#all-dockerfile-instructions)
- [FROM](#from)
- [RUN](#run)
- [COPY vs ADD](#copy-vs-add)
- [WORKDIR](#workdir)
- [ENV](#env)
- [ARG](#arg)
- [EXPOSE](#expose)
- [CMD vs ENTRYPOINT](#cmd-vs-entrypoint)
- [VOLUME](#volume)
- [USER](#user)
- [LABEL](#label)
- [HEALTHCHECK](#healthcheck)
- [ONBUILD](#onbuild)
- [STOPSIGNAL](#stopsignal)
- [Layer Caching](#layer-caching)
- [.dockerignore](#dockerignore)
- [Real-World Examples](#real-world-examples)
- [Best Practices](#best-practices)

---

## What is a Dockerfile?

A `Dockerfile` is a plain text file containing a series of instructions that Docker reads to automatically build an image. Each instruction creates a layer in the image.

```
Dockerfile ──► docker build ──► Image ──► docker run ──► Container
```

---

## All Dockerfile Instructions

| Instruction | Purpose |
|-------------|---------|
| `FROM` | Set base image |
| `RUN` | Execute commands during build |
| `COPY` | Copy files from host to image |
| `ADD` | Copy files (with extra features) |
| `WORKDIR` | Set working directory |
| `ENV` | Set environment variables |
| `ARG` | Build-time variables |
| `EXPOSE` | Document exposed ports |
| `CMD` | Default command |
| `ENTRYPOINT` | Container executable |
| `VOLUME` | Declare mount points |
| `USER` | Set user/group |
| `LABEL` | Add metadata |
| `HEALTHCHECK` | Container health check |
| `ONBUILD` | Trigger for child images |
| `STOPSIGNAL` | Signal to stop container |
| `SHELL` | Override default shell |

---

## FROM

Sets the **base image** for the build. Must be the first instruction (except ARG).

```dockerfile
# Official image
FROM ubuntu:22.04

# Specific digest (most secure, immutable)
FROM nginx@sha256:abc123...

# As a named build stage
FROM node:18-alpine AS builder

# Scratch (empty base for static binaries)
FROM scratch
```

---

## RUN

Executes commands in a new layer on top of the current image.

```dockerfile
# Shell form (default shell: /bin/sh -c)
RUN apt-get update && apt-get install -y curl

# Exec form (no shell, no variable expansion)
RUN ["apt-get", "install", "-y", "curl"]

# Best practice: chain commands to reduce layers
RUN apt-get update \
    && apt-get install -y \
        curl \
        git \
        vim \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
```

> ⚠️ Always chain `apt-get update` and `apt-get install` in the same RUN instruction. Otherwise the update layer gets cached and packages become stale.

---

## COPY vs ADD

Both copy files into the image, but with key differences:

```dockerfile
# COPY — Simple, explicit, preferred
COPY ./src /app/src
COPY package*.json ./
COPY --chown=node:node . .

# ADD — Has extra features (but less predictable)
ADD ./src /app/src
ADD https://example.com/file.tar.gz /app/   # Can download URLs
ADD archive.tar.gz /app/                    # Auto-extracts tar archives
```

### COPY vs ADD Decision

| Use Case | Use |
|----------|-----|
| Copying local files/dirs | `COPY` ✅ |
| Copying with chown | `COPY --chown` ✅ |
| Downloading remote files | `RUN curl` + `COPY` ✅ |
| Auto-extracting tar archives | `ADD` (cautiously) |

> **Rule:** Always prefer `COPY` over `ADD` unless you specifically need `ADD`'s extra features.

---

## WORKDIR

Sets the working directory for subsequent `RUN`, `CMD`, `ENTRYPOINT`, `COPY`, and `ADD` instructions.

```dockerfile
WORKDIR /app

# Creates directory if it doesn't exist
# All subsequent instructions run from /app

COPY package*.json ./     # Copies to /app/package.json
RUN npm install           # Runs in /app
COPY . .                  # Copies everything to /app
```

> 💡 Always use `WORKDIR` instead of `RUN cd /path`. It's clearer and more maintainable.

---

## ENV

Sets **runtime** environment variables (persisted in the image and available in containers).

```dockerfile
# Single variable
ENV APP_ENV=production

# Multiple variables (modern syntax)
ENV APP_PORT=3000 \
    APP_ENV=production \
    LOG_LEVEL=info

# Access in subsequent instructions
RUN echo "Starting $APP_ENV environment"
```

---

## ARG

Defines **build-time** variables (only available during `docker build`, not in running containers).

```dockerfile
ARG NODE_VERSION=18
FROM node:${NODE_VERSION}-alpine

ARG BUILD_DATE
ARG GIT_COMMIT

LABEL build.date=$BUILD_DATE
LABEL git.commit=$GIT_COMMIT
```

```bash
# Pass ARGs at build time
docker build \
  --build-arg BUILD_DATE=$(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --build-arg GIT_COMMIT=$(git rev-parse --short HEAD) \
  -t myapp:latest .
```

### ENV vs ARG

| Feature | ENV | ARG |
|---------|-----|-----|
| Available at build time | ✅ | ✅ |
| Available at runtime | ✅ | ❌ |
| Shows in `docker inspect` | ✅ | ❌ |
| Can override with `--build-arg` | ❌ | ✅ |
| Can override with `-e` | ✅ | ❌ |

> ⚠️ **Never pass secrets via ARG or ENV.** They are visible in the image history. Use Docker secrets or runtime injection instead.

---

## EXPOSE

Documents which ports the container listens on. It's **metadata only** — it does NOT actually publish the port.

```dockerfile
# Single port
EXPOSE 3000

# Multiple ports
EXPOSE 80 443

# UDP port
EXPOSE 514/udp

# TCP + UDP
EXPOSE 8080/tcp
EXPOSE 8080/udp
```

> The actual port publishing happens with `docker run -p 8080:3000`.

---

## CMD vs ENTRYPOINT

This is one of the most misunderstood parts of Docker.

### CMD — Default Arguments

Provides default command/arguments. **Easily overridden** at `docker run`.

```dockerfile
CMD ["node", "server.js"]
CMD ["nginx", "-g", "daemon off;"]

# Shell form (spawns a shell)
CMD echo "Hello World"
```

### ENTRYPOINT — Container Executable

Defines the **executable** that always runs. CMD becomes its default arguments.

```dockerfile
ENTRYPOINT ["node"]
CMD ["server.js"]
# → Runs: node server.js
# Can override: docker run myapp other-script.js → node other-script.js
```

### Interaction Table

| | No CMD | CMD ["arg1"] | CMD echo "hi" |
|--|--------|-------------|---------------|
| **No ENTRYPOINT** | Error | `/bin/sh -c arg1` | `/bin/sh -c echo hi` |
| **ENTRYPOINT ["exec"]** | `exec` | `exec arg1` | `exec /bin/sh -c echo hi` |
| **ENTRYPOINT exec** | `/bin/sh -c exec` | `/bin/sh -c exec` | `/bin/sh -c exec` |

### Best Practice Pattern

```dockerfile
# Use ENTRYPOINT for the command, CMD for default args
ENTRYPOINT ["python3", "-m", "gunicorn"]
CMD ["--bind", "0.0.0.0:8000", "app:application"]

# Override at runtime:
docker run myapp --bind 0.0.0.0:9000 app:application
```

### Docker-Entrypoint Script Pattern

```dockerfile
COPY docker-entrypoint.sh /usr/local/bin/
RUN chmod +x /usr/local/bin/docker-entrypoint.sh

ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["nginx", "-g", "daemon off;"]
```

```bash
#!/bin/sh
# docker-entrypoint.sh
set -e

# Do setup tasks (run migrations, wait for DB, etc.)
echo "Running setup..."

# Then execute the CMD
exec "$@"
```

---

## VOLUME

Declares mount points for persistent or shared data.

```dockerfile
VOLUME /data
VOLUME ["/var/lib/mysql", "/var/log/mysql"]
```

> 💡 `VOLUME` in Dockerfile creates an anonymous volume automatically if no volume is mounted at runtime. Prefer explicit volume management with `docker run -v`.

---

## USER

Sets the user and optional group for subsequent `RUN`, `CMD`, and `ENTRYPOINT` instructions.

```dockerfile
# Create a non-root user (best practice)
RUN groupadd -r appgroup && useradd -r -g appgroup appuser

# Switch to that user
USER appuser

# Or using UID/GID
USER 1001:1001
```

> 🔐 **Always run containers as a non-root user in production.**  
> Running as root gives the process unnecessary privileges and is a security risk.

---

## LABEL

Adds metadata to an image as key-value pairs.

```dockerfile
LABEL maintainer="team@company.com"
LABEL version="1.0.0"
LABEL description="Production API server"

# OCI standard labels
LABEL org.opencontainers.image.title="My App"
LABEL org.opencontainers.image.description="My application"
LABEL org.opencontainers.image.version="1.0.0"
LABEL org.opencontainers.image.created="2024-01-15T10:00:00Z"
LABEL org.opencontainers.image.source="https://github.com/org/repo"
LABEL org.opencontainers.image.licenses="MIT"
```

---

## HEALTHCHECK

Tells Docker how to test if a container is healthy.

```dockerfile
# HTTP health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1

# Command health check
HEALTHCHECK --interval=10s --timeout=5s --retries=3 \
  CMD pg_isready -U postgres || exit 1

# Disable inherited healthcheck
HEALTHCHECK NONE
```

| Option | Default | Description |
|--------|---------|-------------|
| `--interval` | 30s | Time between checks |
| `--timeout` | 30s | Timeout per check |
| `--start-period` | 0s | Grace period at startup |
| `--retries` | 3 | Failures before unhealthy |

```bash
# Check health status
docker inspect --format='{{.State.Health.Status}}' my-container
```

---

## ONBUILD

Triggers a command when the image is used as a base image in another Dockerfile.

```dockerfile
# In a base image
ONBUILD COPY . /app
ONBUILD RUN npm install

# When another image uses FROM this-base-image:
# COPY . /app and RUN npm install will execute automatically
```

---

## STOPSIGNAL

Sets the system call signal to stop the container (default: SIGTERM).

```dockerfile
STOPSIGNAL SIGQUIT
STOPSIGNAL 9
```

---

## Layer Caching

Docker caches each layer. If a layer hasn't changed, it reuses the cache. Once a layer is invalidated, all subsequent layers rebuild.

```
Instruction       Cache Hit?
──────────────────────────────
FROM node:18      ✅ Cached
WORKDIR /app      ✅ Cached
COPY pkg*.json .  ✅ Cached (package.json unchanged)
RUN npm install   ✅ Cached (saved minutes!)
COPY . .          ❌ Cache MISS (code changed)
RUN npm run build ❌ Rebuilds
CMD node server   ❌ Rebuilds
```

### Cache Optimization Order

```dockerfile
# ✅ OPTIMAL ORDER — least-changing → most-changing
FROM node:18-alpine

# 1. System deps (change rarely)
RUN apk add --no-cache curl

# 2. App deps (change when package.json changes)
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# 3. App code (changes frequently)
COPY . .

RUN npm run build
CMD ["node", "dist/server.js"]
```

---

## .dockerignore

Like `.gitignore` — prevents files from being sent to the Docker build context.

```
# .dockerignore
node_modules
npm-debug.log
.git
.gitignore
.env
.env.*
*.md
dist
build
coverage
.DS_Store
**/*.test.js
**/__tests__
Dockerfile
docker-compose*.yml
```

> 🚀 A good `.dockerignore` file can dramatically speed up builds by reducing the build context size.

---

## Real-World Examples

### Node.js Application

```dockerfile
FROM node:18-alpine AS base
WORKDIR /app

FROM base AS deps
COPY package*.json ./
RUN npm ci

FROM base AS builder
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM base AS production
ENV NODE_ENV=production
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
COPY --from=deps /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
USER appuser
EXPOSE 3000
HEALTHCHECK --interval=30s CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "dist/server.js"]
```

### Python / FastAPI

```dockerfile
FROM python:3.11-slim AS base
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
WORKDIR /app

FROM base AS deps
COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade -r requirements.txt

FROM base AS production
COPY --from=deps /usr/local/lib/python3.11/site-packages /usr/local/lib/python3.11/site-packages
COPY --from=deps /usr/local/bin /usr/local/bin
RUN useradd -m -u 1001 appuser
COPY --chown=appuser:appuser . .
USER appuser
EXPOSE 8000
HEALTHCHECK --interval=30s CMD curl -f http://localhost:8000/health || exit 1
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Nginx Static Site

```dockerfile
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine AS production
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
HEALTHCHECK CMD curl -f http://localhost/ || exit 1
```

---

## Best Practices

| ✅ Do | ❌ Don't |
|-------|---------|
| Use specific image tags | Use `:latest` tag |
| Run as non-root user | Run as root |
| Use multi-stage builds | Install build tools in final image |
| Order layers: stable → changing | Put frequently changed files early |
| Chain RUN commands | Create a RUN per command |
| Clean up in same RUN layer | Clean up in separate RUN |
| Use .dockerignore | Send entire project as build context |
| Use HEALTHCHECK | Leave health undefined |
| Use exec form for CMD/ENTRYPOINT | Use shell form for CMD (PID 1 issues) |
| Use COPY over ADD | Use ADD for local files |
| Set resource limits | Let containers run unconstrained |

---

## 🔑 Key Takeaways

> - Order instructions from least-changing to most-changing for optimal caching
> - Always use exec form `["cmd", "arg"]` for CMD and ENTRYPOINT
> - Use `USER` to run as non-root in production
> - Always create a `.dockerignore` file
> - Use multi-stage builds to keep final images small
> - Use `HEALTHCHECK` so orchestrators know your app's status

---

[← 04 Containers](../04-containers/README.md) | [06 Volumes →](../06-volumes/README.md)

---

*[← Back to Main Index](../README.md)*
