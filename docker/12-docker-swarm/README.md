# 12 — Docker Swarm

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Level](https://img.shields.io/badge/Level-Advanced-red)

> Run distributed, highly-available containerized applications across multiple hosts with Docker's built-in orchestration platform.

---

## 📋 Table of Contents

- [What is Docker Swarm?](#what-is-docker-swarm)
- [Swarm Architecture](#swarm-architecture)
- [Initialize a Swarm](#initialize-a-swarm)
- [Node Management](#node-management)
- [Services](#services)
- [Scaling Services](#scaling-services)
- [Rolling Updates](#rolling-updates)
- [Secrets in Swarm](#secrets-in-swarm)
- [Configs in Swarm](#configs-in-swarm)
- [Stacks (Swarm Compose)](#stacks-swarm-compose)
- [Swarm Networking](#swarm-networking)
- [High Availability](#high-availability)
- [Swarm vs Kubernetes](#swarm-vs-kubernetes)

---

## What is Docker Swarm?

Docker Swarm is Docker's native **cluster management and orchestration** solution — built into Docker Engine with zero additional installation.

```
Traditional Docker: one host, one Docker daemon
Docker Swarm:       N hosts → one unified cluster → deploy as one unit
```

**Key Features:**
- Declarative service model
- Built-in load balancing
- Automatic service discovery
- Rolling updates with rollback
- Secret and config management
- TLS mutual authentication between nodes

---

## Swarm Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                        Docker Swarm Cluster                  │
│                                                              │
│   ┌─────────────────────────────────────────────────────┐   │
│   │                   Manager Nodes                      │   │
│   │                                                      │   │
│   │  ┌──────────────┐  ┌──────────────┐  ┌──────────┐  │   │
│   │  │  Manager 1   │  │  Manager 2   │  │Manager 3 │  │   │
│   │  │   (Leader)   │  │  (Standby)   │  │(Standby) │  │   │
│   │  │  Raft: 1/3   │  │  Raft: 2/3  │  │Raft: 3/3 │  │   │
│   │  └──────────────┘  └──────────────┘  └──────────┘  │   │
│   └─────────────────────────────────────────────────────┘   │
│                            │ Dispatch tasks                  │
│   ┌─────────────────────────────────────────────────────┐   │
│   │                    Worker Nodes                      │   │
│   │                                                      │   │
│   │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │   │
│   │  │ Worker 1 │  │ Worker 2 │  │     Worker 3     │  │   │
│   │  │[container│  │[container│  │[container]       │  │   │
│   │  │ replica] │  │ replica] │  │[container]       │  │   │
│   │  └──────────┘  └──────────┘  └──────────────────┘  │   │
│   └─────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

### Manager vs Worker Nodes

| Feature | Manager | Worker |
|---------|---------|--------|
| Raft consensus | ✅ | ❌ |
| Schedule tasks | ✅ | ❌ |
| Run containers | ✅ (by default) | ✅ |
| Cluster management | ✅ | ❌ |
| API endpoints | ✅ | ❌ |

---

## Initialize a Swarm

```bash
# Initialize swarm on the first manager
docker swarm init --advertise-addr 192.168.1.100

# Output:
# Swarm initialized: current node (xyz) is now a manager.
# To add a worker to this swarm, run:
#   docker swarm join --token SWMTKN-1-xxx 192.168.1.100:2377

# Get join tokens (if you need them later)
docker swarm join-token worker
docker swarm join-token manager

# Leave a swarm
docker swarm leave
docker swarm leave --force  # On manager nodes
```

---

## Node Management

```bash
# List nodes
docker node ls
# ID       HOSTNAME  STATUS  AVAILABILITY  MANAGER STATUS
# xyz *    manager1  Ready   Active        Leader
# abc      worker1   Ready   Active
# def      worker2   Ready   Active

# Inspect a node
docker node inspect worker1
docker node inspect --pretty worker1

# Update node availability
docker node update --availability drain manager1   # Remove from scheduling
docker node update --availability active worker1   # Re-add to scheduling
docker node update --availability pause worker1    # Pause (no new tasks)

# Promote worker to manager
docker node promote worker1

# Demote manager to worker
docker node demote manager2

# Add labels to nodes
docker node update --label-add type=gpu worker2
docker node update --label-add region=us-east worker1

# Remove a node
docker node rm worker3   # Node must have left swarm first
```

---

## Services

Services are the primary abstraction in Swarm — they define the desired state.

```bash
# Create a service
docker service create \
  --name web \
  --replicas 3 \
  --publish published=80,target=80 \
  nginx:alpine

# List services
docker service ls

# Inspect service
docker service inspect web
docker service inspect --pretty web

# See where tasks are running
docker service ps web

# View logs
docker service logs web
docker service logs -f web
docker service logs --tail=50 web
```

### Service Creation Options

```bash
docker service create \
  --name myapp \
  --image myapp:1.0 \
  --replicas 3 \
  \
  # Networking
  --publish published=8080,target=8080 \
  --network my-overlay \
  \
  # Environment
  --env NODE_ENV=production \
  --env-file .env \
  \
  # Resource limits
  --limit-cpu 1.0 \
  --limit-memory 512MB \
  --reserve-cpu 0.5 \
  --reserve-memory 256MB \
  \
  # Placement constraints
  --constraint 'node.role==worker' \
  --constraint 'node.labels.region==us-east' \
  \
  # Restart policy
  --restart-condition any \
  --restart-delay 5s \
  --restart-max-attempts 3 \
  \
  # Update config
  --update-parallelism 1 \
  --update-delay 10s \
  --update-failure-action rollback \
  \
  # Health check
  --health-cmd "curl -f http://localhost:8080/health || exit 1" \
  --health-interval 30s \
  --health-retries 3 \
  \
  # Secrets
  --secret db_password \
  \
  # Mounts
  --mount type=volume,source=app-data,target=/data \
  myapp:1.0
```

---

## Scaling Services

```bash
# Scale a service
docker service scale web=5
docker service scale web=5 api=3   # Scale multiple services at once

# Update replicas via service update
docker service update --replicas 10 web

# Verify
docker service ls
docker service ps web
```

---

## Rolling Updates

Swarm supports zero-downtime rolling updates.

```bash
# Update service image
docker service update \
  --image myapp:2.0 \
  --update-parallelism 2 \    # Update 2 replicas at a time
  --update-delay 10s \        # Wait 10s between batches
  --update-failure-action rollback \  # Auto-rollback on failure
  myapp

# Monitor update progress
docker service ps myapp
docker service inspect --pretty myapp

# Rollback to previous version
docker service rollback myapp

# Force update (restarts all replicas)
docker service update --force myapp
```

### Update Configuration Explained

```bash
--update-parallelism N    # How many replicas update simultaneously
--update-delay Xs         # Pause between update batches
--update-order            # stop-first (default) or start-first
--update-failure-action   # pause, continue, or rollback
--update-monitor Xs       # Time to monitor before considering update done
--update-max-failure-ratio # Max failure ratio before rollback (0-1)
```

---

## Secrets in Swarm

Swarm secrets are encrypted at rest and in transit, mounted as files in containers.

```bash
# Create secrets
echo "mypassword" | docker secret create db_password -
docker secret create ssl_cert ./cert.pem

# From file
docker secret create my_secret ./secret.txt

# List secrets
docker secret ls

# Inspect (metadata only — values are never shown)
docker secret inspect db_password

# Use in a service
docker service create \
  --name myapp \
  --secret db_password \
  --secret source=ssl_cert,target=cert.pem,mode=0400 \
  myapp:latest

# Inside container: secrets at /run/secrets/<name>
# cat /run/secrets/db_password → mypassword

# Remove secret (only if no service is using it)
docker secret rm db_password
```

---

## Configs in Swarm

Like secrets, but for non-sensitive configuration files (mounted as plain text).

```bash
# Create config from file
docker config create nginx_conf ./nginx.conf
docker config create prometheus_yml ./prometheus.yml

# List configs
docker config ls

# Use in a service
docker service create \
  --name nginx \
  --config source=nginx_conf,target=/etc/nginx/nginx.conf \
  nginx:alpine

# Update a config (create new version, update service)
docker config create nginx_conf_v2 ./nginx.conf.new
docker service update \
  --config-rm nginx_conf \
  --config-add source=nginx_conf_v2,target=/etc/nginx/nginx.conf \
  nginx
```

---

## Stacks (Swarm Compose)

Stacks deploy an entire Compose-based application to a Swarm.

```yaml
# docker-stack.yml
version: "3.9"

services:
  web:
    image: nginx:alpine
    ports:
      - "80:80"
    networks:
      - frontend
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
        failure_action: rollback
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
      placement:
        constraints:
          - node.role == worker
      resources:
        limits:
          cpus: "0.5"
          memory: 256M

  api:
    image: myapi:1.0
    networks:
      - frontend
      - backend
    secrets:
      - db_password
    configs:
      - source: api_config
        target: /app/config.json
    deploy:
      replicas: 2
      endpoint_mode: vip

  db:
    image: postgres:15
    networks:
      - backend
    volumes:
      - db-data:/var/lib/postgresql/data
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.labels.db == true   # Pin to specific labeled node

networks:
  frontend:
    driver: overlay
  backend:
    driver: overlay
    internal: true

volumes:
  db-data:

secrets:
  db_password:
    external: true

configs:
  api_config:
    external: true
```

```bash
# Deploy a stack
docker stack deploy -c docker-stack.yml myapp

# List stacks
docker stack ls

# List stack services
docker stack services myapp

# List stack tasks
docker stack ps myapp

# View logs
docker service logs myapp_web

# Update (re-deploy with new compose file)
docker stack deploy -c docker-stack.yml myapp

# Remove stack
docker stack rm myapp
```

---

## Swarm Networking

```bash
# Swarm services get automatic load balancing via VIP (Virtual IP)
# All replicas share a single VIP — requests are distributed

# Ingress network (automatic): handles published ports
# - Requests to ANY node on port 80 reach the service
# - Even if that node has no replica running! (routing mesh)

# Create an overlay network for service communication
docker network create --driver overlay --attachable my-overlay

# Internal network (no external access)
docker network create --driver overlay --internal backend-overlay
```

### Routing Mesh

```
Client → port 80 → ANY Swarm Node (even without replica)
                           │
                    Ingress Network
                           │
                  Load Balanced to replica
                  (on whichever node has it)
```

---

## High Availability

### Manager Quorum

Swarm uses **Raft consensus** — majority of managers must be healthy.

| Managers | Fault Tolerance |
|----------|----------------|
| 1 | 0 (no HA) |
| 3 | 1 |
| 5 | 2 |
| 7 | 3 |

```bash
# Best practice: 3 or 5 managers for production
# Never have an even number (split-brain risk)

# Check cluster health
docker node ls
docker info | grep -A5 Swarm
```

---

## Swarm vs Kubernetes

| Feature | Docker Swarm | Kubernetes |
|---------|-------------|------------|
| Setup complexity | Simple (minutes) | Complex (hours/days) |
| Learning curve | Low | High |
| Scaling | Good | Excellent |
| Ecosystem | Limited | Massive |
| Auto-scaling | ❌ | ✅ (HPA) |
| Advanced scheduling | Limited | Rich |
| Stateful apps | Basic | Advanced (StatefulSets) |
| Production adoption | Declining | Dominant |
| Managed services | Limited | EKS, GKE, AKS |
| Multi-tenancy | Basic | Advanced |

> **When to use Swarm:** Simple deployments, small teams, already know Docker, migrating from single-host Docker. For new production clusters at scale, Kubernetes is industry standard.

---

## 🔑 Key Takeaways

> - Swarm is built into Docker — zero extra installation
> - Use **3 or 5 manager nodes** for production high availability
> - `docker stack deploy` deploys Compose files to Swarm clusters
> - Secrets are encrypted at rest and in transit — use them for passwords
> - Rolling updates with auto-rollback make zero-downtime deployments easy
> - The routing mesh routes traffic to services from ANY node in the cluster

---

[← 11 Security](../11-security/README.md) | [13 Monitoring & Logging →](../13-monitoring-logging/README.md)

---

*[← Back to Main Index](../README.md)*
