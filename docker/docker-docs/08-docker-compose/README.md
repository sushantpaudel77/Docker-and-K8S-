# 08 — Docker Compose

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Compose](https://img.shields.io/badge/Compose-v2-blue)
![Level](https://img.shields.io/badge/Level-Intermediate-yellow)

> Define and run multi-container applications with a single YAML file. From simple local dev stacks to production-grade configurations.

---

## 📋 Table of Contents

- [What is Docker Compose?](#what-is-docker-compose)
- [Installation](#installation)
- [The Compose File](#the-compose-file)
- [Services](#services)
- [Networks in Compose](#networks-in-compose)
- [Volumes in Compose](#volumes-in-compose)
- [Environment Variables](#environment-variables)
- [Depends On & Health Checks](#depends-on--health-checks)
- [Scaling Services](#scaling-services)
- [Profiles](#profiles)
- [Compose CLI Commands](#compose-cli-commands)
- [Override Files](#override-files)
- [Real-World Examples](#real-world-examples)

---

## What is Docker Compose?

Docker Compose lets you define a **multi-container application** in a single YAML file and manage it with simple commands.

```bash
docker compose up     # Start everything
docker compose down   # Stop and remove everything
```

Instead of running:
```bash
docker network create app-net
docker volume create postgres-data
docker run -d --name postgres --network app-net -v postgres-data:/var/lib/postgresql/data postgres
docker run -d --name redis --network app-net redis
docker run -d --name api --network app-net -p 8080:8080 -e DB_HOST=postgres myapi
docker run -d --name nginx --network app-net -p 80:80 nginx
```

You write one `docker-compose.yml` and run `docker compose up`.

---

## Installation

Docker Compose V2 is bundled with Docker Engine as a plugin:

```bash
# Verify
docker compose version
# Docker Compose version v2.24.0

# Legacy v1 (deprecated) — uses docker-compose (hyphen)
docker-compose version
```

> ✅ Use `docker compose` (V2, space, no hyphen). The old `docker-compose` (V1, hyphen) is deprecated.

---

## The Compose File

```yaml
# docker-compose.yml
version: "3.9"   # Compose file format version

services:        # Define containers
  web:
    image: nginx:alpine
    ports:
      - "80:80"

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_PASSWORD: secret

networks:        # Define networks (optional)
  default:
    driver: bridge

volumes:         # Define volumes (optional)
  db-data:
```

### Top-Level Keys

| Key | Description |
|-----|-------------|
| `services` | Container definitions |
| `networks` | Network definitions |
| `volumes` | Volume definitions |
| `configs` | Configuration objects (Swarm) |
| `secrets` | Secret management |

---

## Services

Every service = one container (or multiple when scaled).

```yaml
services:
  api:
    # Image or build
    image: node:18-alpine            # Use existing image
    build: .                         # Build from ./Dockerfile
    build:
      context: ./backend
      dockerfile: Dockerfile.prod
      args:
        NODE_ENV: production
      target: production             # Multi-stage build target

    # Container config
    container_name: my-api           # Custom container name
    hostname: api                    # Container hostname
    restart: unless-stopped          # Restart policy
    working_dir: /app                # Working directory
    user: "1001:1001"                # Run as user

    # Ports
    ports:
      - "8080:8080"                  # host:container
      - "127.0.0.1:9229:9229"        # Bind to localhost only

    # Expose without publishing
    expose:
      - "8080"

    # Environment
    environment:
      NODE_ENV: production
      DB_HOST: postgres
    env_file:
      - .env
      - .env.production

    # Volumes
    volumes:
      - ./src:/app/src               # Bind mount
      - node_modules:/app/node_modules  # Named volume
      - type: bind
        source: ./config
        target: /app/config
        read_only: true

    # Networking
    networks:
      - frontend
      - backend
    network_mode: host               # Use host network

    # Resource limits
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          cpus: "0.25"
          memory: 128M

    # Health check
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

    # Logging
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

    # Labels
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.api.rule=Host(`api.example.com`)"

    # Security
    security_opt:
      - no-new-privileges:true
    read_only: true
    tmpfs:
      - /tmp

    # Capabilities
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
```

---

## Networks in Compose

```yaml
services:
  web:
    networks:
      - frontend

  api:
    networks:
      - frontend
      - backend

  db:
    networks:
      - backend

networks:
  frontend:
    driver: bridge
    ipam:
      config:
        - subnet: "172.20.0.0/24"

  backend:
    driver: bridge
    internal: true     # No external access
    labels:
      - "com.example.description=Backend network"

  external-net:
    external: true     # Use an already-existing network
    name: my-existing-network
```

---

## Volumes in Compose

```yaml
services:
  db:
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro

  redis:
    volumes:
      - redis-data:/data

volumes:
  postgres-data:
    driver: local
    labels:
      - "env=production"

  redis-data:
    driver: local

  external-vol:
    external: true      # Use an existing volume
    name: my-existing-volume
```

---

## Environment Variables

```yaml
# Method 1: Inline
services:
  api:
    environment:
      NODE_ENV: production
      PORT: 8080

# Method 2: List format
services:
  api:
    environment:
      - NODE_ENV=production
      - PORT=8080

# Method 3: .env file
services:
  api:
    env_file:
      - .env
      - .env.local

# Method 4: Variable substitution from shell or .env
services:
  api:
    image: myapp:${APP_VERSION:-latest}
    environment:
      DB_PASSWORD: ${DB_PASSWORD}
```

### `.env` File (auto-loaded)

```bash
# .env  (auto-loaded by Compose from project directory)
APP_VERSION=1.2.3
DB_PASSWORD=mysecretpassword
POSTGRES_USER=admin
```

---

## Depends On & Health Checks

```yaml
services:
  api:
    image: myapi
    depends_on:
      postgres:
        condition: service_healthy   # Wait until healthy
      redis:
        condition: service_started   # Just wait for start

  postgres:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: secret
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s

  redis:
    image: redis:alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      retries: 3
```

> ⚠️ `depends_on` only controls **start order**, not whether the service is ready. Always use `condition: service_healthy` with proper healthchecks.

---

## Scaling Services

```bash
# Scale a service to N replicas
docker compose up -d --scale api=3

# In the compose file (Compose V3+)
services:
  api:
    image: myapi
    deploy:
      replicas: 3
```

---

## Profiles

Profiles let you **conditionally enable services** (e.g., only in dev, only for debugging).

```yaml
services:
  api:
    image: myapi
    # No profile = always runs

  postgres:
    image: postgres
    # No profile = always runs

  adminer:
    image: adminer
    profiles: ["debug", "dev"]   # Only with --profile debug or --profile dev
    ports:
      - "8081:8080"

  prometheus:
    image: prom/prometheus
    profiles: ["monitoring"]
```

```bash
# Start only default services
docker compose up

# Start with debug profile (includes adminer)
docker compose --profile debug up

# Start with multiple profiles
docker compose --profile debug --profile monitoring up
```

---

## Compose CLI Commands

```bash
# Start all services (build if needed)
docker compose up
docker compose up -d              # Detached
docker compose up --build         # Force rebuild
docker compose up --no-deps api   # Start only 'api' without dependencies

# Stop and remove containers, networks
docker compose down
docker compose down -v            # Also remove volumes
docker compose down --rmi all     # Also remove images

# Stop (without removing)
docker compose stop
docker compose stop api           # Stop specific service

# Start stopped services
docker compose start

# Restart
docker compose restart
docker compose restart api

# View running services
docker compose ps
docker compose ps --format json

# View logs
docker compose logs
docker compose logs -f            # Follow
docker compose logs -f api        # Follow specific service
docker compose logs --tail=50 api

# Execute command in a service container
docker compose exec api bash
docker compose exec -it db psql -U postgres

# Run a one-off command (new container)
docker compose run --rm api npm run migrate
docker compose run --rm api sh

# Pull latest images
docker compose pull

# Build images
docker compose build
docker compose build --no-cache api

# List images used by services
docker compose images

# Show service ports
docker compose port api 8080

# Config validation
docker compose config         # Validate and print resolved config
docker compose config --quiet # Only validate (exit 0/1)
```

---

## Override Files

Docker Compose automatically merges multiple files.

```bash
# Default behavior: merges these files
docker compose up
# Reads: docker-compose.yml + docker-compose.override.yml

# Explicit file selection
docker compose -f docker-compose.yml -f docker-compose.prod.yml up

# Just validate the merged config
docker compose -f docker-compose.yml -f docker-compose.prod.yml config
```

### File Structure Pattern

```
docker-compose.yml          # Base config (shared)
docker-compose.override.yml # Dev overrides (auto-loaded locally)
docker-compose.prod.yml     # Production overrides
docker-compose.test.yml     # CI/test overrides
```

```yaml
# docker-compose.yml (base)
services:
  api:
    image: myapi:${VERSION:-latest}
    environment:
      NODE_ENV: production
    ports:
      - "8080:8080"

# docker-compose.override.yml (dev, auto-loaded)
services:
  api:
    build: .
    volumes:
      - ./src:/app/src
    environment:
      NODE_ENV: development
      DEBUG: "true"
    command: npm run dev

# docker-compose.prod.yml
services:
  api:
    restart: always
    deploy:
      resources:
        limits:
          memory: 512M
```

---

## Real-World Examples

### Full-Stack App (Node + Postgres + Redis + Nginx)

```yaml
version: "3.9"

services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/certs:/etc/nginx/certs:ro
    depends_on:
      - api
    networks:
      - frontend
    restart: unless-stopped

  api:
    build:
      context: ./backend
      target: production
    environment:
      NODE_ENV: production
      DB_HOST: postgres
      REDIS_HOST: redis
    env_file: .env
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - frontend
      - backend
    restart: unless-stopped
    deploy:
      resources:
        limits:
          memory: 512M
          cpus: "1.0"

  postgres:
    image: postgres:15-alpine
    env_file: .env
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./db/init:/docker-entrypoint-initdb.d:ro
    networks:
      - backend
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASSWORD}
    volumes:
      - redis-data:/data
    networks:
      - backend
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "--no-auth-warning", "-a", "${REDIS_PASSWORD}", "ping"]
      interval: 10s
      retries: 3

networks:
  frontend:
  backend:
    internal: true

volumes:
  postgres-data:
  redis-data:
```

---

## 🔑 Key Takeaways

> - Use `docker compose` (V2) not `docker-compose` (deprecated V1)
> - Use `depends_on` with `condition: service_healthy` and proper healthchecks
> - Separate concerns with override files (base / dev / prod)
> - Use `.env` files for secrets — never hardcode in `docker-compose.yml`
> - `docker compose down -v` removes volumes — **this deletes your data!**
> - Use `profiles` to keep dev-only tools (adminer, mailhog) out of production

---

[← 07 Networking](../07-networking/README.md) | [09 Docker Registry →](../09-docker-registry/README.md)

---

*[← Back to Main Index](../README.md)*
