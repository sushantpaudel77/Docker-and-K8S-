# 04 — Docker Containers

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-green)

> Master the full container lifecycle — from running your first container to advanced exec, debugging, resource limits, and cleanup.

---

## 📋 Table of Contents

- [Container Lifecycle](#container-lifecycle)
- [Running Containers](#running-containers)
- [Listing Containers](#listing-containers)
- [Starting, Stopping, Restarting](#starting-stopping-restarting)
- [Executing Commands](#executing-commands)
- [Logs](#logs)
- [Inspecting Containers](#inspecting-containers)
- [Copying Files](#copying-files)
- [Resource Limits](#resource-limits)
- [Environment Variables](#environment-variables)
- [Restart Policies](#restart-policies)
- [Removing Containers](#removing-containers)
- [Container Debugging](#container-debugging)

---

## Container Lifecycle

```
           docker run
create ──────────────────► running
  ▲                           │
  │       docker stop         │  docker pause
  │    ◄──────────────── running ──────────────► paused
  │                           │
  │       docker kill         │  docker unpause
  │    ◄──────────────────────┼◄───────────────── paused
  │                           │
  └───────────────────────────▼
                           stopped / exited
                               │
                         docker rm ──► deleted
```

---

## Running Containers

```bash
# Basic run
docker run nginx

# Run in detached (background) mode
docker run -d nginx

# Run with a name
docker run -d --name my-nginx nginx

# Run interactively with a terminal
docker run -it ubuntu bash
docker run -it --rm alpine sh  # --rm removes container on exit

# Run with port mapping (host:container)
docker run -d -p 8080:80 nginx          # Map port 80 → localhost:8080
docker run -d -p 127.0.0.1:8080:80 nginx  # Bind to loopback only

# Run with volume mount
docker run -d -v /host/path:/container/path nginx

# Run with environment variables
docker run -d -e APP_ENV=production -e DB_HOST=localhost nginx

# Run with resource limits
docker run -d --memory="512m" --cpus="1.0" nginx

# Run with a custom entrypoint
docker run --entrypoint /bin/sh nginx

# Run and automatically remove on exit
docker run --rm nginx echo "hello"

# Run as a specific user
docker run --user 1000:1000 nginx

# Run with a hostname
docker run -d --hostname my-container nginx
```

### `docker run` Flag Reference

| Flag | Short | Description |
|------|-------|-------------|
| `--detach` | `-d` | Run in background |
| `--interactive` | `-i` | Keep STDIN open |
| `--tty` | `-t` | Allocate pseudo-TTY |
| `--name` | | Assign a name |
| `--publish` | `-p` | Map ports |
| `--volume` | `-v` | Mount volumes |
| `--env` | `-e` | Set environment variable |
| `--rm` | | Remove on exit |
| `--network` | | Connect to network |
| `--memory` | `-m` | Memory limit |
| `--cpus` | | CPU limit |
| `--restart` | | Restart policy |
| `--user` | `-u` | Username/UID |
| `--workdir` | `-w` | Working directory |
| `--entrypoint` | | Override entrypoint |
| `--read-only` | | Read-only filesystem |
| `--privileged` | | Grant extended privileges |

---

## Listing Containers

```bash
# List running containers
docker ps

# List ALL containers (including stopped)
docker ps -a
docker ps --all

# Show only container IDs
docker ps -q

# Show latest created container
docker ps -l

# Custom format output
docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Status}}\t{{.Ports}}"

# Filter by status
docker ps --filter "status=exited"
docker ps --filter "status=running"
docker ps --filter "name=nginx"
docker ps --filter "ancestor=nginx"    # Containers from specific image
```

---

## Starting, Stopping, Restarting

```bash
# Start a stopped container
docker start my-nginx
docker start -a my-nginx   # -a = attach to output

# Stop a running container (sends SIGTERM, waits 10s, then SIGKILL)
docker stop my-nginx

# Stop with custom timeout
docker stop --time 30 my-nginx   # Wait 30 seconds before killing

# Kill immediately (SIGKILL)
docker kill my-nginx

# Send a specific signal
docker kill --signal SIGHUP my-nginx

# Restart a container
docker restart my-nginx
docker restart --time 5 my-nginx  # Wait 5s on stop before starting

# Pause / Unpause
docker pause my-nginx
docker unpause my-nginx

# Stop all running containers
docker stop $(docker ps -q)
```

---

## Executing Commands

```bash
# Run a command in a running container
docker exec my-nginx ls /etc/nginx

# Open an interactive shell
docker exec -it my-nginx bash
docker exec -it my-nginx sh    # For Alpine/minimal images

# Run as a specific user
docker exec -it -u root my-nginx bash

# Set environment variable for exec session
docker exec -e DEBUG=true -it my-nginx bash

# Run in a specific working directory
docker exec -w /tmp my-nginx ls

# Detached exec (background)
docker exec -d my-nginx touch /tmp/test.txt
```

---

## Logs

```bash
# View container logs
docker logs my-nginx

# Follow logs in real-time (like tail -f)
docker logs -f my-nginx
docker logs --follow my-nginx

# Show last N lines
docker logs --tail 50 my-nginx
docker logs -n 100 my-nginx

# Show logs with timestamps
docker logs -t my-nginx

# Combine: follow last 20 lines with timestamps
docker logs -f --tail 20 -t my-nginx

# Show logs since a specific time
docker logs --since 2024-01-15T10:00:00 my-nginx
docker logs --since 30m my-nginx   # Last 30 minutes
docker logs --until 2024-01-15T12:00:00 my-nginx
```

---

## Inspecting Containers

```bash
# Full JSON inspect
docker inspect my-nginx

# Get container IP address
docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' my-nginx

# Get mounted volumes
docker inspect --format='{{json .Mounts}}' my-nginx | python3 -m json.tool

# Get environment variables
docker inspect --format='{{json .Config.Env}}' my-nginx

# Get restart count
docker inspect --format='{{.RestartCount}}' my-nginx

# Get container start time
docker inspect --format='{{.State.StartedAt}}' my-nginx

# Container stats (real-time CPU, memory)
docker stats my-nginx
docker stats --no-stream my-nginx   # Single snapshot
docker stats --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"

# Top processes in a container
docker top my-nginx
docker top my-nginx aux
```

---

## Copying Files

```bash
# Copy from container to host
docker cp my-nginx:/etc/nginx/nginx.conf ./nginx.conf

# Copy from host to container
docker cp ./nginx.conf my-nginx:/etc/nginx/nginx.conf

# Copy a directory
docker cp my-nginx:/var/log/nginx ./logs

# Copy to running container
docker cp ./config/ my-nginx:/app/config
```

---

## Resource Limits

Always set resource limits in production to prevent containers from starving other workloads.

```bash
# Memory limits
docker run -d --memory="256m" nginx              # Hard limit: 256MB
docker run -d --memory="512m" --memory-swap="1g" nginx  # + 512MB swap

# CPU limits
docker run -d --cpus="0.5" nginx        # Half a CPU core
docker run -d --cpus="2" nginx          # 2 CPU cores
docker run -d --cpu-shares=512 nginx    # Relative weight (default: 1024)
docker run -d --cpuset-cpus="0,1" nginx # Use only CPU 0 and 1

# Combine memory + CPU
docker run -d \
  --name myapp \
  --memory="512m" \
  --memory-reservation="256m" \
  --cpus="1.0" \
  --pids-limit 200 \
  myapp:latest

# Update limits on running container
docker update --memory="1g" --cpus="2" my-nginx
```

---

## Environment Variables

```bash
# Set at run time
docker run -e APP_ENV=prod -e DB_HOST=postgres myapp

# Load from .env file
docker run --env-file ./prod.env myapp

# .env file format:
# APP_ENV=production
# DB_HOST=postgres
# DB_PORT=5432
# SECRET_KEY=supersecret
```

---

## Restart Policies

| Policy | Description |
|--------|-------------|
| `no` | Never restart (default) |
| `always` | Always restart, even on Docker daemon restart |
| `unless-stopped` | Restart unless manually stopped |
| `on-failure` | Restart only on non-zero exit code |
| `on-failure:3` | Restart on failure, max 3 times |

```bash
# Set restart policy
docker run -d --restart=always nginx
docker run -d --restart=unless-stopped nginx
docker run -d --restart=on-failure:5 nginx

# Update restart policy on running container
docker update --restart=always my-nginx
```

---

## Removing Containers

```bash
# Remove a stopped container
docker rm my-nginx

# Force remove a running container
docker rm -f my-nginx

# Remove multiple containers
docker rm container1 container2 container3

# Remove all stopped containers
docker container prune

# Remove all containers (running + stopped)
docker rm -f $(docker ps -aq)

# Remove containers with a filter
docker container prune --filter "until=24h"
docker container prune --filter "label=env=dev"
```

---

## Container Debugging

### Debug a Crashed Container

```bash
# See why it exited
docker ps -a
docker logs crashed-container
docker inspect --format='{{.State}}' crashed-container

# Start with a shell override (bypass entrypoint)
docker run -it --entrypoint /bin/sh myapp:latest
```

### Debug a Running Container

```bash
# Attach to running process output
docker attach my-container   # Ctrl+P, Ctrl+Q to detach without stopping

# Open a shell
docker exec -it my-container sh

# Check processes
docker top my-container

# Check resource usage
docker stats my-container --no-stream
```

### Network Debugging

```bash
# Run a network tools container
docker run --rm --network container:my-nginx nicolaka/netshoot

# DNS lookup inside container
docker exec my-nginx nslookup google.com

# Check open ports
docker exec my-nginx ss -tlnp
```

---

## 🔑 Key Takeaways

> - Use `-d` for background containers, `-it` for interactive sessions
> - Always name your containers with `--name` for easier management
> - Set memory and CPU limits in production (`--memory`, `--cpus`)
> - Use `--restart=unless-stopped` for persistent services
> - `docker logs -f` is your best friend for debugging
> - Use `docker exec -it <name> sh` to get a shell in any container

---

[← 03 Images](../03-images/README.md) | [05 Dockerfile →](../05-dockerfile/README.md)

---

*[← Back to Main Index](../README.md)*
