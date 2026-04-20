# 🐳 Docker — The Complete DevOps Guide

> **A to Z Docker documentation** for DevOps engineers, SREs, and Cloud professionals.  
> Production-grade knowledge from fundamentals to advanced patterns.

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge)
![Maintained](https://img.shields.io/badge/Maintained-Yes-blue?style=for-the-badge)

---

## 📚 Table of Contents

| # | Topic | Description |
|---|-------|-------------|
| 01 | [Introduction](./01-introduction/README.md) | What is Docker, architecture, core concepts |
| 02 | [Installation](./02-installation/README.md) | Linux, macOS, Windows, post-install setup |
| 03 | [Images](./03-images/README.md) | Pull, build, tag, push, inspect, prune |
| 04 | [Containers](./04-containers/README.md) | Run, stop, exec, logs, lifecycle management |
| 05 | [Dockerfile](./05-dockerfile/README.md) | All instructions, layering, best practices |
| 06 | [Volumes](./06-volumes/README.md) | Named volumes, bind mounts, tmpfs |
| 07 | [Networking](./07-networking/README.md) | Bridge, host, overlay, DNS, port mapping |
| 08 | [Docker Compose](./08-docker-compose/README.md) | Compose files, multi-service apps, scaling |
| 09 | [Docker Registry](./09-docker-registry/README.md) | Docker Hub, private registry, Harbor |
| 10 | [Multi-Stage Builds](./10-multi-stage-builds/README.md) | Optimize image size, production patterns |
| 11 | [Security](./11-security/README.md) | Rootless, secrets, scanning, hardening |
| 12 | [Docker Swarm](./12-docker-swarm/README.md) | Swarm mode, services, stacks, HA |
| 13 | [Monitoring & Logging](./13-monitoring-logging/README.md) | Logs, stats, Prometheus, Grafana |
| 14 | [CI/CD Integration](./14-ci-cd-integration/README.md) | GitHub Actions, GitLab CI, Jenkins |
| 15 | [Best Practices](./15-best-practices/README.md) | Production tips, patterns, anti-patterns |

---

## 🚀 Quick Start

```bash
# Verify Docker installation
docker --version
docker info

# Run your first container
docker run hello-world

# Run an interactive Ubuntu container
docker run -it ubuntu bash

# Run nginx in the background
docker run -d -p 8080:80 --name my-nginx nginx
```

---

## 🗺️ Learning Path

```
Beginner        →   Intermediate      →   Advanced
─────────────────────────────────────────────────────
Introduction        Images                Security
Installation        Volumes               Swarm
Containers          Networking            Multi-Stage Builds
Dockerfile          Docker Compose        CI/CD Integration
                    Registry              Monitoring & Logging
                                          Best Practices
```

---

## 💡 Prerequisites

- Basic Linux command line knowledge
- Understanding of networking fundamentals (ports, TCP/IP)
- Familiarity with application deployment concepts

---

## 🤝 Contributing

1. Fork the repository
2. Create your branch: `git checkout -b feature/add-topic`
3. Commit your changes: `git commit -m 'Add: new topic'`
4. Push: `git push origin feature/add-topic`
5. Open a Pull Request

---

## 📖 Resources

- [Official Docker Documentation](https://docs.docker.com)
- [Docker Hub](https://hub.docker.com)
- [Play with Docker](https://labs.play-with-docker.com)
- [Docker GitHub](https://github.com/docker)

---

> ⭐ Star this repo if it helped you — it keeps the motivation going!
