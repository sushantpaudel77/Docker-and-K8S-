# 06 — Docker Volumes

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Level](https://img.shields.io/badge/Level-Intermediate-yellow)

> Persist data beyond the container lifecycle. Master named volumes, bind mounts, tmpfs, and storage drivers for production workloads.

---

## 📋 Table of Contents

- [Why Volumes?](#why-volumes)
- [Types of Storage](#types-of-storage)
- [Named Volumes](#named-volumes)
- [Bind Mounts](#bind-mounts)
- [tmpfs Mounts](#tmpfs-mounts)
- [Volume Commands](#volume-commands)
- [Volume Drivers & Plugins](#volume-drivers--plugins)
- [Backup & Restore](#backup--restore)
- [Real-World Patterns](#real-world-patterns)

---

## Why Volumes?

By default, all data written inside a container lives in its **writable layer**, which:

- Is deleted when the container is removed
- Is tied to the host machine — hard to share between containers
- Is slow compared to host filesystem (uses Union FS overhead)

**Volumes solve this** by storing data outside the container's writable layer.

```
Without volumes:
  Container ──► writable layer ──► GONE when container removed ❌

With volumes:
  Container ──► /data ──► Docker Volume ──► persists ✅
  Container ──► /app  ──► Bind Mount   ──► persists ✅
```

---

## Types of Storage

```
┌─────────────────────────────────────────────────────┐
│                    Container                        │
│                                                     │
│  /app       /data         /tmp                      │
│    │           │            │                       │
└────┼───────────┼────────────┼────────────────────────┘
     │           │            │
     ▼           ▼            ▼
  Bind Mount  Named Volume  tmpfs
  (host dir)  (docker mgd)  (in-memory)
```

| Type | Managed By | Persists | Use Case |
|------|-----------|---------|---------|
| Named Volume | Docker | ✅ Yes | Databases, app data |
| Bind Mount | You | ✅ Yes | Dev hot-reload, configs |
| tmpfs | Docker | ❌ No | Sensitive data, tmp files |
| Anonymous Volume | Docker | ✅ Yes (orphaned) | Avoid |

---

## Named Volumes

Docker manages the storage location (`/var/lib/docker/volumes/`). This is the **recommended approach** for persistent data.

```bash
# Create a volume
docker volume create mydata

# Use a volume with a container
docker run -d \
  --name postgres \
  -v mydata:/var/lib/postgresql/data \
  postgres:15

# Alternative --mount syntax (more explicit, recommended)
docker run -d \
  --name postgres \
  --mount type=volume,source=mydata,target=/var/lib/postgresql/data \
  postgres:15

# Mount as read-only
docker run -d \
  -v mydata:/data:ro \
  nginx
```

### Volume Mount Syntax

```bash
# -v shorthand
-v volume_name:/container/path
-v volume_name:/container/path:ro

# --mount (preferred, more explicit)
--mount type=volume,source=vol_name,target=/container/path
--mount type=volume,source=vol_name,target=/path,readonly
```

---

## Bind Mounts

Maps a **specific path on the host** into the container. Great for development.

```bash
# Mount current directory
docker run -d \
  -v $(pwd)/src:/app/src \
  -p 3000:3000 \
  myapp:dev

# Read-only bind mount (for configs)
docker run -d \
  -v $(pwd)/nginx.conf:/etc/nginx/nginx.conf:ro \
  nginx

# Using --mount syntax
docker run -d \
  --mount type=bind,source=$(pwd)/config,target=/app/config \
  myapp

# Read-only with --mount
docker run -d \
  --mount type=bind,source=$(pwd)/config,target=/app/config,readonly \
  myapp
```

### Bind Mount vs Named Volume

| Feature | Named Volume | Bind Mount |
|---------|-------------|------------|
| Managed by Docker | ✅ | ❌ |
| Works on all platforms | ✅ | ⚠️ Path differences |
| Optimal for prod | ✅ | ❌ |
| Good for dev hot-reload | ❌ | ✅ |
| Preconfigure data | ✅ | ✅ |
| Portable | ✅ | ❌ (host path) |

---

## tmpfs Mounts

Stored in **host memory only**. Never written to disk. Data lost when container stops.

```bash
# Create a tmpfs mount
docker run -d \
  --mount type=tmpfs,target=/tmp \
  myapp

# With options
docker run -d \
  --mount type=tmpfs,target=/tmp,tmpfs-size=100m,tmpfs-mode=1777 \
  myapp

# Shorthand
docker run -d \
  --tmpfs /tmp:rw,size=100m \
  myapp
```

**Use cases for tmpfs:**
- Session tokens and sensitive in-memory data
- Temporary scratch space during processing
- High-performance temporary file operations

---

## Volume Commands

```bash
# Create
docker volume create mydata
docker volume create --driver local \
  --opt type=nfs \
  --opt o=addr=192.168.1.100,rw \
  --opt device=:/path/to/share \
  nfs-volume

# List volumes
docker volume ls
docker volume ls --filter "dangling=true"
docker volume ls --format "{{.Name}}\t{{.Driver}}"

# Inspect a volume
docker volume inspect mydata

# Remove a volume
docker volume rm mydata

# Remove all unused volumes
docker volume prune

# Remove with filter
docker volume prune --filter "label=env=dev"

# Remove named volume while removing container
docker rm -v mycontainer
```

### Inspect Output

```bash
docker volume inspect mydata
# Output:
# [
#   {
#     "Name": "mydata",
#     "Driver": "local",
#     "Mountpoint": "/var/lib/docker/volumes/mydata/_data",
#     "Labels": {},
#     "Scope": "local"
#   }
# ]
```

---

## Volume Drivers & Plugins

The default `local` driver stores data on the host. Volume plugins extend this to cloud storage.

```bash
# List available drivers
docker info | grep "Volume"

# NFS volume
docker volume create --driver local \
  --opt type=nfs \
  --opt o=addr=nfs-server.local,rw \
  --opt device=:/exports/data \
  nfs-data

# AWS EBS (with rexray plugin)
docker volume create --driver rexray/ebs \
  --opt size=10 \
  --opt volumeType=gp3 \
  ebs-volume
```

### Popular Volume Plugins

| Plugin | Backend | Use Case |
|--------|---------|---------|
| `local` | Host filesystem | Default, single host |
| `rexray/ebs` | AWS EBS | AWS persistent volumes |
| `azure-file` | Azure File Share | Azure deployments |
| `convoy` | NFS, EBS | Multi-host |
| `flocker` | Multi-backend | Container data migration |

---

## Backup & Restore

### Backup a Volume

```bash
# Method 1: Using a temp container
docker run --rm \
  -v mydata:/source:ro \
  -v $(pwd)/backups:/backup \
  alpine \
  tar czf /backup/mydata-$(date +%Y%m%d).tar.gz -C /source .

# Method 2: Backup while container is running (hot backup)
docker run --rm \
  --volumes-from my-postgres \
  -v $(pwd)/backups:/backup \
  alpine \
  tar czf /backup/postgres-$(date +%Y%m%d).tar.gz /var/lib/postgresql/data
```

### Restore a Volume

```bash
# Create new volume
docker volume create mydata-restored

# Restore from backup
docker run --rm \
  -v mydata-restored:/target \
  -v $(pwd)/backups:/backup:ro \
  alpine \
  sh -c "tar xzf /backup/mydata-20240115.tar.gz -C /target"
```

### Copy Volume Data Between Hosts

```bash
# On source host
docker run --rm \
  -v mydata:/source:ro \
  alpine tar czf - -C /source . | \
  ssh user@target-host "docker run --rm -i \
    -v mydata:/target \
    alpine tar xzf - -C /target"
```

---

## Real-World Patterns

### Database with Named Volume

```bash
docker run -d \
  --name postgres \
  --restart unless-stopped \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=myapp \
  -v postgres-data:/var/lib/postgresql/data \
  -v $(pwd)/init.sql:/docker-entrypoint-initdb.d/init.sql:ro \
  postgres:15-alpine
```

### Development Hot-Reload Setup

```bash
docker run -d \
  --name dev-server \
  -p 3000:3000 \
  -v $(pwd):/app \           # Bind mount for hot-reload
  -v /app/node_modules \     # Anonymous vol to prevent overwriting node_modules
  -e NODE_ENV=development \
  node:18-alpine \
  npm run dev
```

> 💡 The `-v /app/node_modules` trick (anonymous volume) prevents the host's `node_modules` (or its absence) from overriding the container's installed modules.

### Shared Config Volume

```bash
# Create and populate config volume
docker volume create shared-config
docker run --rm \
  -v shared-config:/config \
  -v $(pwd)/configs:/src:ro \
  alpine cp -r /src/. /config/

# Multiple containers share same config
docker run -d --name app1 -v shared-config:/app/config:ro myapp
docker run -d --name app2 -v shared-config:/app/config:ro myapp
```

### Logs Volume

```bash
docker run -d \
  --name myapp \
  -v app-logs:/var/log/app \
  myapp:latest

# Tail logs from volume
docker run --rm \
  -v app-logs:/logs:ro \
  alpine tail -f /logs/app.log
```

---

## 🔑 Key Takeaways

> - Use **named volumes** for databases and persistent app data in production
> - Use **bind mounts** for development (hot-reload, config injection)
> - Use **tmpfs** for sensitive in-memory data
> - Never rely on the container's writable layer for important data
> - Run `docker volume prune` regularly to clean up orphaned volumes
> - Always back up volumes before major updates

---

[← 05 Dockerfile](../05-dockerfile/README.md) | [07 Networking →](../07-networking/README.md)

---

*[← Back to Main Index](../README.md)*
