# 11 — Docker Security

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Level](https://img.shields.io/badge/Level-Advanced-red)
![Security](https://img.shields.io/badge/Security-Critical-red)

> Harden your Docker setup against real-world attacks. Non-root users, read-only filesystems, secrets management, image scanning, and runtime security.

---

## 📋 Table of Contents

- [Docker Security Threat Model](#docker-security-threat-model)
- [Non-Root Users](#non-root-users)
- [Read-Only Filesystems](#read-only-filesystems)
- [Linux Capabilities](#linux-capabilities)
- [Seccomp Profiles](#seccomp-profiles)
- [AppArmor & SELinux](#apparmor--selinux)
- [Secrets Management](#secrets-management)
- [Image Scanning](#image-scanning)
- [Image Signing](#image-signing)
- [Network Security](#network-security)
- [Resource Limits](#resource-limits)
- [Rootless Docker](#rootless-docker)
- [Security Checklist](#security-checklist)

---

## Docker Security Threat Model

```
Attack Vectors:
────────────────────────────────────────────
1. Vulnerable base image (CVEs)
2. Running as root in container
3. Container escape → host compromise
4. Secret leakage (env vars, build args)
5. Supply chain attack (malicious image)
6. Network exposure (unnecessary ports)
7. Privilege escalation via capabilities
8. Resource exhaustion (DoS)
```

---

## Non-Root Users

**The single most impactful security improvement** you can make.

```dockerfile
# ✅ Create and use a non-root user
FROM node:18-alpine

# Create app user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app
COPY --chown=appuser:appgroup package*.json ./
RUN npm ci --only=production
COPY --chown=appuser:appgroup . .

# Switch to non-root user
USER appuser

EXPOSE 3000
CMD ["node", "server.js"]
```

```bash
# Verify your container doesn't run as root
docker run myapp whoami
# Should output: appuser (NOT root)

# Check at runtime
docker inspect --format='{{.Config.User}}' mycontainer

# Force non-root (fail if image tries to run as root)
docker run --user 1001:1001 myapp
```

### Ubuntu/Debian Style

```dockerfile
FROM debian:bookworm-slim
RUN groupadd -r appgroup --gid=999 && \
    useradd -r -g appgroup --uid=999 --home-dir=/app --shell=/bin/bash appuser
WORKDIR /app
COPY --chown=appuser:appgroup . .
USER appuser
```

---

## Read-Only Filesystems

Prevent attackers from modifying the container filesystem.

```bash
# Run with read-only root filesystem
docker run --read-only myapp

# But some apps need to write — use tmpfs for specific paths
docker run \
  --read-only \
  --tmpfs /tmp:rw,size=100m \
  --tmpfs /var/run:rw,size=10m \
  --mount type=volume,source=app-data,target=/data \
  myapp
```

```yaml
# docker-compose.yml
services:
  api:
    image: myapp
    read_only: true
    tmpfs:
      - /tmp
      - /var/run
```

---

## Linux Capabilities

Docker gives containers a limited set of capabilities by default. **Drop all, add only what's needed.**

```bash
# Drop ALL capabilities (most restrictive)
docker run \
  --cap-drop ALL \
  myapp

# Drop all, add only what's needed
docker run \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \
  nginx
```

### Common Capabilities

| Capability | What it allows | Drop? |
|-----------|---------------|-------|
| `CHOWN` | Change file ownership | Usually yes |
| `DAC_OVERRIDE` | Bypass file permissions | Yes |
| `FOWNER` | Bypass ownership checks | Yes |
| `NET_BIND_SERVICE` | Bind to ports < 1024 | Keep if needed |
| `NET_ADMIN` | Network configuration | Yes |
| `SYS_ADMIN` | Many system operations | Yes |
| `SYS_PTRACE` | Process tracing | Yes |
| `SETUID` / `SETGID` | Change user/group ID | Yes |

```dockerfile
# In Docker Compose
services:
  api:
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
    security_opt:
      - no-new-privileges:true
```

> `no-new-privileges` prevents the process from gaining additional privileges via setuid binaries.

---

## Seccomp Profiles

Seccomp filters system calls. Docker has a default profile blocking ~44 syscalls.

```bash
# Default seccomp profile is applied automatically
docker run myapp   # Already has default seccomp

# Disable seccomp (not recommended)
docker run --security-opt seccomp=unconfined myapp

# Apply custom seccomp profile
docker run --security-opt seccomp=./my-seccomp.json myapp
```

### Custom Seccomp Profile

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": ["SCMP_ARCH_X86_64"],
  "syscalls": [
    {
      "names": [
        "read", "write", "open", "close", "stat", "fstat",
        "mmap", "mprotect", "munmap", "brk", "rt_sigaction",
        "rt_sigprocmask", "rt_sigreturn", "ioctl", "access",
        "pipe", "select", "sched_yield", "mremap", "madvise",
        "dup", "dup2", "nanosleep", "getpid", "socket", "connect",
        "accept", "sendto", "recvfrom", "bind", "listen",
        "getsockname", "getpeername", "socketpair", "setsockopt",
        "getsockopt", "clone", "fork", "vfork", "execve", "exit",
        "wait4", "kill", "uname", "fcntl", "flock", "fsync",
        "getdents", "getcwd", "chdir", "rename", "mkdir", "rmdir",
        "unlink", "readlink", "chmod", "chown", "umask", "gettimeofday",
        "getrlimit", "getrusage", "sysinfo", "times", "getuid",
        "getgid", "getegid", "geteuid", "setgid", "setuid",
        "getgroups", "prctl", "arch_prctl", "futex", "set_tid_address",
        "exit_group", "epoll_create", "epoll_ctl", "epoll_wait",
        "set_robust_list", "openat", "accept4", "epoll_create1",
        "dup3", "pipe2", "pread64", "getrandom"
      ],
      "action": "SCMP_ACT_ALLOW"
    }
  ]
}
```

---

## AppArmor & SELinux

```bash
# Check if AppArmor is enabled
sudo apparmor_status

# Run with AppArmor profile
docker run --security-opt apparmor=docker-default nginx

# Run with custom profile
docker run --security-opt apparmor=my-nginx-profile nginx

# SELinux label
docker run --security-opt label=type:svirt_apache_t nginx
```

---

## Secrets Management

### ❌ Wrong: Secrets in Dockerfile or Environment

```dockerfile
# ❌ NEVER DO THIS
ENV DB_PASSWORD=supersecret
ARG API_KEY=abc123         # Visible in docker history!
RUN curl -H "Authorization: $API_KEY" https://api.example.com
```

### ✅ Method 1: Docker Secrets (Swarm)

```bash
# Create a secret
echo "mysecretpassword" | docker secret create db_password -

# Use in service
docker service create \
  --name myapp \
  --secret db_password \
  myapp:latest
# Secret available at /run/secrets/db_password
```

### ✅ Method 2: Docker Build Secrets (BuildKit)

```bash
# Build with a secret (not embedded in image)
docker buildx build \
  --secret id=npmrc,src=$HOME/.npmrc \
  -t myapp .
```

```dockerfile
# In Dockerfile
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm install
```

### ✅ Method 3: Runtime Environment Injection

```bash
# Pass secrets at runtime (from a secrets manager)
DB_PASSWORD=$(aws secretsmanager get-secret-value --secret-id myapp/db --query SecretString --output text)
docker run -e DB_PASSWORD=$DB_PASSWORD myapp
```

### ✅ Method 4: External Secrets Managers

```bash
# HashiCorp Vault
vault agent -config=/etc/vault-agent.hcl   # Inject secrets as files

# AWS Secrets Manager (via ECS task role)
# GCP Secret Manager
# Azure Key Vault
```

---

## Image Scanning

Scan images for known CVEs before pushing to production.

### Trivy (Most Popular)

```bash
# Install
brew install trivy   # macOS
# Or: docker pull aquasec/trivy

# Scan a local image
trivy image myapp:latest

# Scan and fail on critical/high CVEs
trivy image --severity CRITICAL,HIGH --exit-code 1 myapp:latest

# Scan a remote image
trivy image nginx:latest

# Scan in CI (JSON output)
trivy image --format json --output results.json myapp:latest

# Scan a Dockerfile for misconfigurations
trivy config ./Dockerfile

# Scan docker-compose.yml
trivy config ./docker-compose.yml
```

### Docker Scout

```bash
# Built into Docker Desktop and Docker Hub
docker scout cves myapp:latest
docker scout recommendations myapp:latest
docker scout compare myapp:v1.0 --to myapp:v2.0
```

### Snyk

```bash
# Install
npm install -g snyk
snyk auth

# Scan
snyk container test myapp:latest
snyk container monitor myapp:latest  # Continuous monitoring
```

---

## Image Signing

### Cosign (sigstore)

```bash
# Install cosign
brew install cosign

# Generate key pair
cosign generate-key-pair

# Sign an image (after pushing)
cosign sign --key cosign.key myregistry.io/myapp:1.0

# Verify
cosign verify --key cosign.pub myregistry.io/myapp:1.0

# Sign with keyless (OIDC-based, no key management)
cosign sign myregistry.io/myapp:1.0
```

---

## Network Security

```bash
# Restrict port binding to localhost only
docker run -p 127.0.0.1:8080:80 nginx    # ✅ Only local access
docker run -p 8080:80 nginx               # ⚠️ Exposes to all interfaces

# Disable inter-container communication on default bridge
# /etc/docker/daemon.json:
# { "icc": false }

# Use internal networks (no external access)
docker network create --internal backend-net

# Limit iptables manipulation
# { "iptables": false }   # ⚠️ Requires manual iptables rules
```

---

## Resource Limits

Prevent containers from being used for denial-of-service attacks.

```bash
docker run \
  --memory="512m" \
  --memory-swap="512m" \        # Disable swap (same as memory)
  --cpus="1.0" \
  --pids-limit=200 \             # Limit process count (prevents fork bombs)
  --ulimit nofile=1024:1024 \    # Limit open file descriptors
  --ulimit nproc=100:100 \       # Limit processes
  myapp
```

---

## Rootless Docker

Run the Docker daemon itself as a non-root user.

```bash
# Install rootless Docker
dockerd-rootless-setuptool.sh install

# Start rootless daemon
systemctl --user start docker

# Set environment
export DOCKER_HOST=unix://$XDG_RUNTIME_DIR/docker.sock

# Use normally
docker run hello-world
```

---

## Security Checklist

```
Image Security
──────────────
☐ Use minimal base images (Alpine, Distroless, Scratch)
☐ Pin image versions (never :latest in production)
☐ Run as non-root user (USER instruction)
☐ Scan images with Trivy before pushing
☐ Sign images with Cosign
☐ Never put secrets in Dockerfile or image layers
☐ Use multi-stage builds (no build tools in production)
☐ Use .dockerignore to exclude sensitive files

Container Runtime Security
──────────────────────────
☐ Read-only filesystem (--read-only)
☐ Drop all capabilities (--cap-drop ALL)
☐ Add only required capabilities (--cap-add X)
☐ Set no-new-privileges (--security-opt no-new-privileges)
☐ Set resource limits (--memory, --cpus, --pids-limit)
☐ Don't use --privileged
☐ Use seccomp profiles

Network Security
────────────────
☐ Bind ports to 127.0.0.1 (not 0.0.0.0)
☐ Use custom bridge networks (not default bridge)
☐ Use internal networks for backend services
☐ Disable ICC if not needed

Secrets
───────
☐ Use Docker Secrets or external secret manager
☐ Never use ENV for secrets in Dockerfiles
☐ Never pass secrets as build ARGs
☐ Rotate credentials regularly
```

---

## 🔑 Key Takeaways

> - **Run as non-root** — most impactful single security improvement
> - **Scan every image** with Trivy before pushing to production
> - **Drop all capabilities** and add back only what's needed
> - **Never put secrets** in Dockerfiles, images, or env vars in compose files
> - **Read-only filesystems** prevent attackers from modifying your container
> - **Resource limits** protect the host from noisy/malicious containers
> - **Pin image digests** for truly immutable references in production

---

[← 10 Multi-Stage Builds](../10-multi-stage-builds/README.md) | [12 Docker Swarm →](../12-docker-swarm/README.md)

---

*[← Back to Main Index](../README.md)*
