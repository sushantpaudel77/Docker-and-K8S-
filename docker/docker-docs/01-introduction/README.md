# 01 — Introduction to Docker

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-green)

> Understand what Docker is, why it exists, and how it fundamentally changed the way we build and ship software.

---

## 📋 Table of Contents

- [What is Docker?](#what-is-docker)
- [Why Docker?](#why-docker)
- [Containers vs Virtual Machines](#containers-vs-virtual-machines)
- [Docker Architecture](#docker-architecture)
- [Core Concepts](#core-concepts)
- [Docker Engine Components](#docker-engine-components)
- [The Docker Workflow](#the-docker-workflow)
- [OCI Standards](#oci-standards)

---

## What is Docker?

Docker is an **open-source platform** that automates the deployment, scaling, and management of applications using **containerization**.

A container packages your application code together with its dependencies, libraries, and runtime — everything it needs to run — into a single, portable unit.

```
┌─────────────────────────────────────────┐
│              Your Application           │
├─────────────────────────────────────────┤
│         Dependencies + Libraries        │
├─────────────────────────────────────────┤
│              Docker Engine              │
├─────────────────────────────────────────┤
│            Host OS / Kernel             │
├─────────────────────────────────────────┤
│              Infrastructure             │
└─────────────────────────────────────────┘
```

> **"It works on my machine"** — Docker eliminates this problem forever.

---

## Why Docker?

| Problem (Before Docker) | Solution (With Docker) |
|--------------------------|------------------------|
| Dependency conflicts between apps | Each container has its own isolated deps |
| "Works on my machine" issues | Identical environment everywhere |
| Heavy VMs consuming lots of RAM | Lightweight containers share the host kernel |
| Slow deployment & scaling | Containers start in milliseconds |
| Complex environment setup | Single `docker run` command |
| Inconsistent dev/prod environments | Same image used in dev, staging, prod |

---

## Containers vs Virtual Machines

### Virtual Machine Architecture
```
┌──────────┐ ┌──────────┐ ┌──────────┐
│  App A   │ │  App B   │ │  App C   │
├──────────┤ ├──────────┤ ├──────────┤
│Guest OS  │ │Guest OS  │ │Guest OS  │
│(2GB RAM) │ │(2GB RAM) │ │(2GB RAM) │
├──────────┴─┴──────────┴─┴──────────┤
│           Hypervisor                │
├─────────────────────────────────────┤
│           Host OS                   │
├─────────────────────────────────────┤
│           Hardware                  │
└─────────────────────────────────────┘
```

### Container Architecture
```
┌──────────┐ ┌──────────┐ ┌──────────┐
│  App A   │ │  App B   │ │  App C   │
├──────────┤ ├──────────┤ ├──────────┤
│ Libs/Deps│ │ Libs/Deps│ │ Libs/Deps│
├──────────┴─┴──────────┴─┴──────────┤
│           Docker Engine             │
├─────────────────────────────────────┤
│           Host OS                   │
├─────────────────────────────────────┤
│           Hardware                  │
└─────────────────────────────────────┘
```

### Comparison Table

| Feature | Container | Virtual Machine |
|---------|-----------|-----------------|
| Startup Time | Milliseconds | Minutes |
| Size | MBs | GBs |
| Performance | Near-native | Overhead |
| Isolation | Process-level | Full OS-level |
| Portability | Excellent | Limited |
| OS | Shares host kernel | Full OS per VM |
| Use Case | Microservices, apps | Full OS isolation needed |

---

## Docker Architecture

Docker uses a **client-server architecture**.

```
┌─────────────────────────────────────────────────────────┐
│                     Docker Host                         │
│                                                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │               Docker Daemon (dockerd)             │  │
│  │                                                   │  │
│  │   ┌─────────┐  ┌─────────┐  ┌───────────────┐   │  │
│  │   │Containers│  │ Images  │  │   Networks/   │   │  │
│  │   │         │  │         │  │   Volumes      │   │  │
│  │   └─────────┘  └─────────┘  └───────────────┘   │  │
│  └──────────────────────────────────────────────────┘  │
│                         ▲                               │
│                         │ REST API                      │
└─────────────────────────┼───────────────────────────────┘
                          │
              ┌───────────┴────────────┐
              │                        │
     ┌────────┴───────┐    ┌───────────┴──────┐
     │  Docker Client │    │  Docker Registry  │
     │  (docker CLI)  │    │  (Docker Hub etc) │
     └────────────────┘    └──────────────────┘
```

### Components

- **Docker Client** (`docker`) — CLI tool you interact with
- **Docker Daemon** (`dockerd`) — Background service that manages containers
- **Docker Registry** — Stores Docker images (Docker Hub, ECR, GCR, etc.)
- **REST API** — Interface between client and daemon

---

## Core Concepts

### 🖼️ Image
A **read-only template** with instructions for creating a container. Think of it as a blueprint or a snapshot.

```bash
# An image is like a class in OOP
docker pull nginx:latest
docker images
```

### 📦 Container
A **runnable instance** of an image. You can create, start, stop, move, or delete containers.

```bash
# A container is like an object/instance of a class
docker run nginx
docker ps
```

### 📄 Dockerfile
A **text file** with instructions to build a Docker image, layer by layer.

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN npm install
CMD ["node", "server.js"]
```

### 💾 Volume
**Persistent storage** for containers. Data survives container restarts and removal.

```bash
docker volume create mydata
docker run -v mydata:/app/data nginx
```

### 🌐 Network
Enables containers to communicate with each other and the outside world.

```bash
docker network create mynet
docker run --network mynet nginx
```

---

## Docker Engine Components

| Component | Role |
|-----------|------|
| `dockerd` | Docker daemon — manages Docker objects |
| `containerd` | Container runtime — manages container lifecycle |
| `runc` | Low-level container runtime (OCI compliant) |
| `docker-proxy` | Handles port forwarding |
| `docker-init` | PID 1 init process for containers |

---

## The Docker Workflow

```
Write Code  →  Write Dockerfile  →  Build Image  →  Push to Registry
                                                           │
                                                           ▼
Run Tests   ←   Pull Image       ←   CI/CD Pipeline ──────┘
    │
    ▼
Deploy to Production (as containers)
```

```bash
# Full workflow example
echo "1. Build"
docker build -t myapp:1.0 .

echo "2. Test"
docker run myapp:1.0 npm test

echo "3. Push"
docker tag myapp:1.0 myusername/myapp:1.0
docker push myusername/myapp:1.0

echo "4. Deploy"
docker pull myusername/myapp:1.0
docker run -d -p 3000:3000 myusername/myapp:1.0
```

---

## OCI Standards

Docker follows **Open Container Initiative (OCI)** standards:

- **OCI Image Spec** — Defines what a container image looks like
- **OCI Runtime Spec** — Defines how a container is run
- **OCI Distribution Spec** — Defines how images are distributed

This means Docker images can run on any OCI-compliant runtime (Podman, containerd, CRI-O, etc.)

---

## 🔑 Key Takeaways

> - Docker packages apps + dependencies into portable containers
> - Containers are lightweight, fast, and share the host OS kernel
> - Docker uses a client-server model (CLI → daemon → registry)
> - Core objects: Images, Containers, Volumes, Networks
> - Docker follows OCI standards for portability

---

## ➡️ Next

[02 — Installation →](../02-installation/README.md)

---

*[← Back to Main Index](../README.md)*
