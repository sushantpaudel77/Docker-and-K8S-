# 10 — Multi-Stage Builds

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Level](https://img.shields.io/badge/Level-Advanced-red)

> Dramatically reduce image sizes and attack surfaces by separating build-time tools from runtime images. Essential for production-grade Docker images.

---

## 📋 Table of Contents

- [What Are Multi-Stage Builds?](#what-are-multi-stage-builds)
- [Basic Syntax](#basic-syntax)
- [Targeting Specific Stages](#targeting-specific-stages)
- [Language-Specific Examples](#language-specific-examples)
- [Advanced Patterns](#advanced-patterns)
- [Image Size Comparison](#image-size-comparison)
- [Best Practices](#best-practices)

---

## What Are Multi-Stage Builds?

Before multi-stage builds, you had to choose between:

- **Fat images** — include build tools (compilers, npm, etc.) in prod ❌
- **Builder pattern** — two separate Dockerfiles, complex shell scripts ❌

Multi-stage builds let you use **multiple FROM statements** in one Dockerfile. Each `FROM` starts a new stage, and you can **selectively copy artifacts** from earlier stages.

```
Stage 1: Build        Stage 2: Test         Stage 3: Production
─────────────────     ─────────────────     ──────────────────────
FROM node:18          FROM node:18           FROM node:18-alpine
Install all deps      Copy from build        Copy ONLY dist/ files
Compile TypeScript    Run tests             ~20MB final image ✅
npm run build
~400MB
```

---

## Basic Syntax

```dockerfile
# Stage 1: Builder
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production (starts fresh from a clean base)
FROM node:18-alpine AS production
WORKDIR /app

# Copy ONLY what's needed from the builder stage
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./

USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

### Key Syntax

```dockerfile
FROM image:tag AS stage_name       # Name a stage (optional but recommended)
COPY --from=stage_name /src /dest  # Copy from a named stage
COPY --from=0 /src /dest           # Copy from stage by index (0 = first)
COPY --from=nginx:alpine /etc/nginx /etc/nginx  # Copy from a public image!
```

---

## Targeting Specific Stages

```bash
# Build only up to a specific stage (useful in CI)
docker build --target builder -t myapp:builder .
docker build --target test -t myapp:test .
docker build --target production -t myapp:latest .
```

---

## Language-Specific Examples

### Node.js / TypeScript

```dockerfile
# ── Stage 1: Dependencies ──────────────────────────────
FROM node:18-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production && \
    cp -r node_modules prod_node_modules
RUN npm ci  # Install all (including devDeps for building)

# ── Stage 2: Build ──────────────────────────────────────
FROM node:18-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# ── Stage 3: Test ───────────────────────────────────────
FROM builder AS test
RUN npm run test

# ── Stage 4: Production ─────────────────────────────────
FROM node:18-alpine AS production
ENV NODE_ENV=production
RUN addgroup -S app && adduser -S app -G app
WORKDIR /app
COPY --from=deps /app/prod_node_modules ./node_modules
COPY --from=builder /app/dist ./dist
COPY package.json ./
USER app
EXPOSE 3000
HEALTHCHECK --interval=30s CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "dist/server.js"]
```

### Python

```dockerfile
# ── Stage 1: Build wheels ────────────────────────────────
FROM python:3.11-slim AS builder
WORKDIR /app

RUN apt-get update && apt-get install -y gcc && \
    rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip wheel --no-cache-dir --wheel-dir /wheels -r requirements.txt

# ── Stage 2: Production ──────────────────────────────────
FROM python:3.11-slim AS production
WORKDIR /app

COPY --from=builder /wheels /wheels
COPY requirements.txt .
RUN pip install --no-cache /wheels/* && rm -rf /wheels

RUN useradd -m -u 1001 appuser
COPY --chown=appuser:appuser . .
USER appuser
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Go (Produces Tiny Images)

```dockerfile
# ── Stage 1: Build ──────────────────────────────────────
FROM golang:1.21-alpine AS builder
WORKDIR /app

# Download dependencies (cached layer)
COPY go.mod go.sum ./
RUN go mod download

# Build a statically linked binary
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build \
    -ldflags="-w -s" \           # Strip debug symbols
    -o server ./cmd/server

# ── Stage 2: Production (from SCRATCH!) ─────────────────
FROM scratch AS production
# scratch = completely empty image (no OS, no shell)

COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=builder /app/server /server

EXPOSE 8080
ENTRYPOINT ["/server"]
# Final image: ~7MB (vs 300MB+ with Go image)
```

### Java (Spring Boot)

```dockerfile
# ── Stage 1: Build ──────────────────────────────────────
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /app
COPY pom.xml .
# Download dependencies separately for caching
RUN mvn dependency:go-offline -B
COPY src ./src
RUN mvn package -DskipTests

# ── Stage 2: Extract layers (Spring Boot optimization) ───
FROM eclipse-temurin:17-jre-alpine AS extractor
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
RUN java -Djarmode=layertools -jar app.jar extract

# ── Stage 3: Production ──────────────────────────────────
FROM eclipse-temurin:17-jre-alpine AS production
WORKDIR /app
RUN addgroup -S spring && adduser -S spring -G spring

COPY --from=extractor /app/dependencies/ ./
COPY --from=extractor /app/spring-boot-loader/ ./
COPY --from=extractor /app/snapshot-dependencies/ ./
COPY --from=extractor /app/application/ ./

USER spring
EXPOSE 8080
ENTRYPOINT ["java", "org.springframework.boot.loader.JarLauncher"]
```

### Rust

```dockerfile
# ── Stage 1: Cache dependencies ─────────────────────────
FROM rust:1.75-alpine AS deps
WORKDIR /app
RUN apk add --no-cache musl-dev

# Trick: Create dummy main.rs to cache cargo dependencies
COPY Cargo.toml Cargo.lock ./
RUN mkdir src && echo "fn main() {}" > src/main.rs
RUN cargo build --release
RUN rm -f target/release/deps/myapp*

# ── Stage 2: Build ──────────────────────────────────────
FROM deps AS builder
COPY src ./src
RUN cargo build --release

# ── Stage 3: Production ──────────────────────────────────
FROM alpine:3.19 AS production
RUN apk add --no-cache ca-certificates
COPY --from=builder /app/target/release/myapp /usr/local/bin/
EXPOSE 8080
CMD ["myapp"]
# Final image: ~10MB
```

### Nginx + React Build

```dockerfile
# ── Stage 1: Build React ─────────────────────────────────
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
ARG REACT_APP_API_URL
ENV REACT_APP_API_URL=$REACT_APP_API_URL
RUN npm run build

# ── Stage 2: Serve with Nginx ────────────────────────────
FROM nginx:alpine AS production
# Copy built assets
COPY --from=builder /app/build /usr/share/nginx/html
# Copy nginx config
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
HEALTHCHECK CMD curl -f http://localhost/ || exit 1
```

---

## Advanced Patterns

### Copy from External Images

```dockerfile
FROM alpine:3.19 AS production

# Copy binaries directly from public Docker images!
COPY --from=hairyhenderson/gomplate:stable /gomplate /usr/local/bin/
COPY --from=aquasec/trivy:latest /usr/local/bin/trivy /usr/local/bin/
COPY --from=bitnami/kubectl:latest /opt/bitnami/kubectl/bin/kubectl /usr/local/bin/
```

### Conditional Builds with ARG

```dockerfile
ARG BUILD_TARGET=production

FROM node:18-alpine AS base
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM base AS development
RUN npm install --only=dev
COPY . .
CMD ["npm", "run", "dev"]

FROM base AS production
COPY . .
RUN npm run build
CMD ["node", "dist/server.js"]

# Build: docker build --build-arg BUILD_TARGET=development --target development .
```

### Shared Base Stage

```dockerfile
# Common base — used by multiple stages
FROM ubuntu:22.04 AS base
RUN apt-get update && apt-get install -y curl && \
    rm -rf /var/lib/apt/lists/*
ENV APP_HOME=/app
WORKDIR $APP_HOME

FROM base AS dev
RUN apt-get update && apt-get install -y git vim
CMD ["/bin/bash"]

FROM base AS production
COPY . .
CMD ["./start.sh"]
```

---

## Image Size Comparison

```
Application: Node.js TypeScript API

Without multi-stage:
FROM node:18
COPY . .
RUN npm install
RUN npm run build
───────────────────────────────────
Image size: ~1.2 GB ❌

With multi-stage:
FROM node:18-alpine AS builder → build
FROM node:18-alpine AS production → copy dist only
───────────────────────────────────
Image size: ~85 MB ✅ (93% reduction!)

Go application:
FROM golang:1.21 → build
FROM scratch → copy binary
───────────────────────────────────
Image size: ~7 MB ✅ (98% reduction!)
```

---

## Best Practices

| ✅ Do | ❌ Don't |
|-------|---------|
| Name all stages with `AS` | Use index numbers (`--from=0`) |
| Use `scratch` or `distroless` for Go/Rust | Use full OS images for static binaries |
| Separate deps, build, test, production stages | Combine build and prod in one stage |
| Use `--target` in CI to cache test stage | Skip test stage in CI |
| Copy only necessary artifacts to final stage | Copy entire `/app` directory |
| Use `--from` with pinned external images | Pull tools as RUN wget in final stage |
| Strip binary symbols (`-ldflags="-w -s"`) | Ship debug binaries |

---

## 🔑 Key Takeaways

> - Multi-stage builds dramatically reduce final image size and attack surface
> - Use `COPY --from=stage_name` to bring artifacts between stages
> - You can copy from public images too: `COPY --from=nginx /etc/nginx ./`
> - Use `--target stage_name` to build only to a specific stage (great for testing in CI)
> - Go and Rust apps can build to `scratch` — images under 10MB
> - Always have a separate test stage that can be run in CI

---

[← 09 Docker Registry](../09-docker-registry/README.md) | [11 Security →](../11-security/README.md)

---

*[← Back to Main Index](../README.md)*
