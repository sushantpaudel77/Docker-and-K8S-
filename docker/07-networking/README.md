# 07 — Docker Networking

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Level](https://img.shields.io/badge/Level-Intermediate-yellow)

> Understand how containers communicate — with each other, with the host, and with the outside world. Master bridge, host, overlay networks, DNS, and port publishing.

---

## 📋 Table of Contents

- [Docker Network Architecture](#docker-network-architecture)
- [Network Drivers](#network-drivers)
- [Default Networks](#default-networks)
- [Bridge Networks](#bridge-networks)
- [Host Network](#host-network)
- [None Network](#none-network)
- [Overlay Networks](#overlay-networks)
- [Macvlan Network](#macvlan-network)
- [DNS & Service Discovery](#dns--service-discovery)
- [Port Publishing](#port-publishing)
- [Network Commands](#network-commands)
- [Container Communication Patterns](#container-communication-patterns)

---

## Docker Network Architecture

```
Internet
    │
    │  (iptables NAT rules)
    ▼
┌──────────────────────────────────────────┐
│              Docker Host                 │
│                                          │
│  eth0 ── docker0 (172.17.0.1/16)        │
│           ├── container1 (172.17.0.2)   │
│           └── container2 (172.17.0.3)   │
│                                          │
│  custom-net (172.20.0.0/16)             │
│           ├── web   (172.20.0.2)        │
│           └── redis (172.20.0.3)        │
└──────────────────────────────────────────┘
```

---

## Network Drivers

| Driver | Use Case | Container-to-Container | DNS |
|--------|---------|----------------------|-----|
| `bridge` | Default, single-host | ✅ | ✅ (custom nets) |
| `host` | Performance-critical | N/A (shares host) | N/A |
| `none` | No networking | ❌ | ❌ |
| `overlay` | Multi-host (Swarm) | ✅ | ✅ |
| `macvlan` | Appear as physical devices | ✅ | Manual |
| `ipvlan` | Like macvlan, L3 mode | ✅ | Manual |

---

## Default Networks

Docker creates three networks by default:

```bash
docker network ls
# NETWORK ID     NAME      DRIVER    SCOPE
# abc123         bridge    bridge    local
# def456         host      host      local
# ghi789         none      null      local
```

### Default Bridge (`docker0`)

- All containers join this if no network is specified
- Containers communicate via IP only (no DNS!)
- Legacy links feature for name resolution
- **Avoid for new projects** — use custom bridge networks instead

```bash
# Container on default bridge — no DNS
docker run -d --name c1 nginx
docker run -d --name c2 alpine sleep 3600
docker exec c2 ping c1    # ❌ FAILS — no DNS on default bridge
docker exec c2 ping 172.17.0.2  # ✅ Works (if you know the IP)
```

---

## Bridge Networks

Create **custom bridge networks** for DNS-based container discovery.

```bash
# Create a custom bridge network
docker network create my-network

# Create with custom subnet and gateway
docker network create \
  --driver bridge \
  --subnet 172.20.0.0/16 \
  --ip-range 172.20.240.0/20 \
  --gateway 172.20.0.1 \
  my-network

# Create with labels
docker network create \
  --label env=production \
  --label project=myapp \
  prod-network

# Connect container to network at run time
docker run -d --name web --network my-network nginx
docker run -d --name db --network my-network postgres

# Connect/disconnect running containers
docker network connect my-network existing-container
docker network disconnect my-network existing-container

# Connect to multiple networks
docker run -d --name proxy \
  --network frontend-net \
  nginx
docker network connect backend-net proxy
```

### DNS on Custom Bridge

```bash
# Containers on the same custom network can reach each other by name!
docker network create app-net

docker run -d --name redis --network app-net redis:alpine
docker run -d --name web --network app-net myapp

# Inside 'web' container:
docker exec web ping redis   # ✅ Works! DNS resolves 'redis'
docker exec web curl redis:6379  # ✅ Works!
```

---

## Host Network

Container shares the **host's network namespace** directly. No isolation, no NAT.

```bash
# Container uses host network
docker run -d --network host nginx

# The container's port 80 IS port 80 on the host
# No -p flag needed (or possible)
curl localhost:80  # ✅ Reaches the container directly
```

**When to use host networking:**
- Performance-critical apps (no NAT overhead)
- Apps that need to bind to specific host interfaces
- Network monitoring tools
- When using `--network host` in Docker Compose for tools like Prometheus node exporter

> ⚠️ **Host network is Linux-only.** On macOS and Windows, it behaves differently (connects to the VM, not the actual host).

---

## None Network

Completely disables networking for the container.

```bash
docker run -d --network none myapp
# Container has only loopback (lo) interface
# Cannot make or receive any network connections
```

**Use cases:**
- Batch processing jobs with no network needs
- Security-sensitive isolated workloads
- Testing container behavior without network

---

## Overlay Networks

Enables **multi-host networking** for Docker Swarm. Containers on different hosts communicate as if on the same network.

```bash
# Requires Swarm mode
docker swarm init

# Create an overlay network
docker network create \
  --driver overlay \
  --subnet 10.0.9.0/24 \
  my-overlay

# Create an overlay network accessible from non-Swarm containers
docker network create \
  --driver overlay \
  --attachable \
  my-overlay

# Deploy a service on the overlay network
docker service create \
  --name web \
  --network my-overlay \
  --replicas 3 \
  nginx
```

---

## Macvlan Network

Makes containers appear as **physical devices** on the network with their own MAC addresses. Useful for legacy apps that need to be directly on the LAN.

```bash
docker network create \
  --driver macvlan \
  --subnet 192.168.1.0/24 \
  --gateway 192.168.1.1 \
  --opt parent=eth0 \
  macvlan-net

docker run -d \
  --network macvlan-net \
  --ip 192.168.1.50 \
  nginx
```

---

## DNS & Service Discovery

### Built-in DNS (Custom Bridge Networks)

Docker has an **embedded DNS server** at `127.0.0.11` for custom networks.

```bash
# Containers resolve each other by container name
docker network create app-net
docker run -d --name postgres --network app-net postgres
docker run -d --name redis --network app-net redis

# Inside any container on app-net:
# postgres resolves to postgres container's IP
# redis    resolves to redis container's IP
```

### Network Aliases

```bash
# Multiple names for the same container
docker run -d \
  --name my-postgres \
  --network app-net \
  --network-alias db \
  --network-alias primary \
  postgres

# Other containers can use 'db' or 'primary' to reach it
docker exec myapp ping db       # ✅
docker exec myapp ping primary  # ✅
```

### Custom DNS Settings

```bash
# Set custom DNS servers
docker run --dns 8.8.8.8 --dns 1.1.1.1 nginx

# Set DNS search domain
docker run --dns-search company.internal nginx

# Global DNS in daemon.json
# {
#   "dns": ["8.8.8.8", "8.8.4.4"],
#   "dns-search": ["company.internal"]
# }
```

---

## Port Publishing

```bash
# Publish a specific port (host:container)
docker run -p 8080:80 nginx          # TCP by default
docker run -p 8080:80/tcp nginx      # Explicit TCP
docker run -p 514:514/udp syslog     # UDP port

# Bind to specific interface
docker run -p 127.0.0.1:8080:80 nginx     # Loopback only (secure)
docker run -p 192.168.1.100:8080:80 nginx  # Specific interface

# Publish all exposed ports to random host ports
docker run -P nginx   # -P = publish ALL EXPOSE'd ports

# Check port mappings
docker port my-container
docker port my-container 80

# See port bindings
docker inspect --format='{{json .NetworkSettings.Ports}}' my-container
```

### Port Mapping Table

| Flag | Result |
|------|--------|
| `-p 8080:80` | Host 8080 → Container 80 (all interfaces) |
| `-p 127.0.0.1:8080:80` | Host loopback 8080 → Container 80 |
| `-p 80` | Random host port → Container 80 |
| `-P` | All EXPOSE'd ports → random host ports |

---

## Network Commands

```bash
# List networks
docker network ls
docker network ls --filter driver=bridge

# Create
docker network create my-net
docker network create --driver overlay --attachable my-overlay

# Inspect
docker network inspect my-net
docker network inspect --format='{{json .Containers}}' my-net

# Connect/Disconnect
docker network connect my-net my-container
docker network disconnect my-net my-container

# Remove
docker network rm my-net

# Remove all unused networks
docker network prune
docker network prune --filter "until=24h"
```

---

## Container Communication Patterns

### Pattern 1: Backend Services (Isolated)

```bash
docker network create frontend
docker network create backend

# Database — only on backend network
docker run -d --name db --network backend postgres

# API — connected to both networks
docker run -d --name api --network backend myapi
docker network connect frontend api

# Nginx — only on frontend, proxies to API
docker run -d --name nginx --network frontend nginx
```

### Pattern 2: Service Mesh (Alias-Based)

```bash
docker network create services

# Primary DB
docker run -d --name postgres-primary \
  --network services \
  --network-alias db \
  postgres

# If primary fails, start replica and give it the same alias
docker run -d --name postgres-replica \
  --network services \
  --network-alias db \
  postgres
```

### Pattern 3: Debugging with Netshoot

```bash
# Attach network debugging tools to a running container's network
docker run -it --rm \
  --network container:my-app \
  nicolaka/netshoot

# Inside netshoot:
nslookup db
curl http://api:8080/health
tcpdump -i eth0 port 80
ss -tlnp
```

---

## 🔑 Key Takeaways

> - Always create **custom bridge networks** — never rely on the default bridge
> - Custom bridge networks provide **automatic DNS** resolution by container name
> - Use **host network** for high-performance apps that don't need isolation
> - Use **overlay** for multi-host Swarm communication
> - Bind ports to `127.0.0.1` in production to avoid exposing services publicly
> - Use `network aliases` for transparent failover between containers

---

[← 06 Volumes](../06-volumes/README.md) | [08 Docker Compose →](../08-docker-compose/README.md)

---

*[← Back to Main Index](../README.md)*
