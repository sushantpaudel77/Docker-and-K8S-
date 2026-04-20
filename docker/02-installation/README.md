# 02 — Docker Installation

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-green)

> Install Docker on Linux, macOS, and Windows — and configure it properly for production use.

---

## 📋 Table of Contents

- [Linux Installation](#linux-installation)
- [macOS Installation](#macos-installation)
- [Windows Installation](#windows-installation)
- [Post-Install Configuration](#post-install-configuration)
- [Docker Daemon Configuration](#docker-daemon-configuration)
- [Verify Installation](#verify-installation)
- [Uninstall Docker](#uninstall-docker)

---

## Linux Installation

### Ubuntu / Debian

```bash
# 1. Update apt and install prerequisites
sudo apt-get update
sudo apt-get install -y \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

# 2. Add Docker's official GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# 3. Set up the repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 4. Install Docker Engine
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 5. Start and enable Docker
sudo systemctl start docker
sudo systemctl enable docker
```

### CentOS / RHEL / Rocky Linux

```bash
# 1. Install required packages
sudo yum install -y yum-utils

# 2. Add Docker repo
sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo

# 3. Install Docker
sudo yum install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 4. Start and enable
sudo systemctl start docker
sudo systemctl enable docker
```

### Amazon Linux 2

```bash
sudo yum update -y
sudo amazon-linux-extras install docker -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ec2-user
```

### One-liner (Convenience Script — Not for Production)

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
```

> ⚠️ **Warning:** Convenience scripts are not recommended for production environments. Use the manual method above.

---

## macOS Installation

### Option 1: Docker Desktop (Recommended)

1. Download from [https://docs.docker.com/desktop/install/mac-install/](https://docs.docker.com/desktop/install/mac-install/)
2. Choose **Apple Silicon** or **Intel** based on your Mac
3. Open the `.dmg` file and drag Docker to Applications
4. Launch Docker Desktop from Applications
5. Follow the onboarding wizard

### Option 2: Homebrew

```bash
brew install --cask docker
open /Applications/Docker.app
```

### Option 3: Colima (Lightweight Alternative)

```bash
# Install Colima + Docker CLI
brew install colima docker

# Start Colima
colima start

# Verify
docker ps
```

> 💡 Colima is preferred for developers who want a lightweight, resource-efficient Docker runtime on macOS without the Docker Desktop GUI.

---

## Windows Installation

### Prerequisites

- Windows 10 64-bit (Version 1903+) or Windows 11
- WSL 2 enabled
- Virtualization enabled in BIOS

### Enable WSL 2

```powershell
# Run as Administrator in PowerShell
wsl --install
wsl --set-default-version 2
```

### Docker Desktop for Windows

1. Download from [https://docs.docker.com/desktop/install/windows-install/](https://docs.docker.com/desktop/install/windows-install/)
2. Run the installer
3. Ensure **"Use WSL 2 instead of Hyper-V"** is checked
4. Restart your machine
5. Launch Docker Desktop

### Verify in WSL2 Terminal

```bash
docker --version
docker run hello-world
```

---

## Post-Install Configuration

### Add User to Docker Group (Linux)

Without this, you need `sudo` for every docker command.

```bash
# Add current user to docker group
sudo usermod -aG docker $USER

# Apply changes (logout/login OR run this)
newgrp docker

# Verify
docker ps  # Should work without sudo
```

> ⚠️ Adding a user to the `docker` group grants root-equivalent privileges. Only do this for trusted users.

### Enable Docker to Start on Boot

```bash
sudo systemctl enable docker.service
sudo systemctl enable containerd.service
```

### Configure Log Rotation

```bash
sudo tee /etc/docker/daemon.json <<EOF
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
EOF

sudo systemctl restart docker
```

---

## Docker Daemon Configuration

The daemon config file lives at `/etc/docker/daemon.json`.

### Full Production-Ready daemon.json

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "default-ulimits": {
    "nofile": {
      "Name": "nofile",
      "Hard": 64000,
      "Soft": 64000
    }
  },
  "live-restore": true,
  "storage-driver": "overlay2",
  "dns": ["8.8.8.8", "8.8.4.4"],
  "experimental": false,
  "metrics-addr": "127.0.0.1:9323",
  "max-concurrent-downloads": 10,
  "max-concurrent-uploads": 5
}
```

| Option | Description |
|--------|-------------|
| `live-restore` | Containers keep running when daemon restarts |
| `storage-driver` | `overlay2` is recommended for modern kernels |
| `log-driver` | Controls log format and rotation |
| `metrics-addr` | Exposes Prometheus metrics |
| `dns` | Custom DNS servers for containers |

### Apply Daemon Config

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
```

---

## Verify Installation

```bash
# Check Docker version
docker --version
# Output: Docker version 25.x.x

# Check Docker Compose version
docker compose version

# Check daemon status
sudo systemctl status docker

# Run hello-world
docker run hello-world

# System info
docker info

# Check all components
docker version
```

### Expected `docker version` Output

```
Client: Docker Engine - Community
 Version:           25.0.3
 API version:       1.44
 Go version:        go1.21.6
 OS/Arch:           linux/amd64

Server: Docker Engine - Community
 Engine:
  Version:          25.0.3
  API version:      1.44 (minimum version 1.24)
```

---

## Uninstall Docker

### Ubuntu / Debian

```bash
# Stop Docker
sudo systemctl stop docker

# Remove packages
sudo apt-get purge -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin

# Remove data (WARNING: this deletes all images, containers, volumes!)
sudo rm -rf /var/lib/docker
sudo rm -rf /var/lib/containerd

# Remove the Docker group
sudo groupdel docker
```

### macOS

```bash
# Docker Desktop: use the Troubleshoot menu → "Uninstall"
# Or via Homebrew:
brew uninstall --cask docker
```

---

## 🔑 Key Takeaways

> - Always use the official Docker repository, not distro defaults (outdated)
> - Add your user to the `docker` group to avoid using `sudo`
> - Configure log rotation in `daemon.json` before running workloads
> - Use `overlay2` as your storage driver on modern Linux kernels
> - `live-restore: true` prevents container downtime during daemon restarts

---

[← 01 Introduction](../01-introduction/README.md) | [03 Images →](../03-images/README.md)

---

*[← Back to Main Index](../README.md)*
