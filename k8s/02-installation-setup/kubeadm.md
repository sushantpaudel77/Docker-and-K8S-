# kubeadm — Production Cluster Setup

> kubeadm is the official tool to bootstrap production-grade Kubernetes clusters. It handles the hard parts of setting up a secure, conformant cluster.

---

## 📖 Table of Contents

- [Architecture Planning](#architecture-planning)
- [Prerequisites](#prerequisites)
- [Install Dependencies](#install-dependencies)
- [Initialize Control Plane](#initialize-control-plane)
- [Install CNI Plugin](#install-cni-plugin)
- [Join Worker Nodes](#join-worker-nodes)
- [HA Control Plane Setup](#ha-control-plane-setup)
- [Upgrade Cluster](#upgrade-cluster)

---

## Architecture Planning

```
┌────────────────────────────────────────────────────────┐
│                  HA PRODUCTION SETUP                   │
│                                                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │              Load Balancer (HAProxy/NLB)         │  │
│  └──────────────┬──────────────────┬───────────────┘  │
│                 │                  │                   │
│   ┌─────────────▼──┐  ┌────────────▼──┐               │
│   │ Control Plane 1│  │Control Plane 2│  ...           │
│   │   (+ etcd)     │  │  (+ etcd)     │               │
│   └────────────────┘  └───────────────┘               │
│                                                        │
│   ┌────────────┐  ┌────────────┐  ┌────────────┐      │
│   │  Worker 1  │  │  Worker 2  │  │  Worker 3  │      │
│   └────────────┘  └────────────┘  └────────────┘      │
└────────────────────────────────────────────────────────┘
```

**Minimum node requirements:**

| Role | CPU | RAM | Storage |
|------|-----|-----|---------|
| Control Plane | 2 vCPU | 2GB | 50GB SSD |
| etcd (dedicated) | 2 vCPU | 8GB | 100GB SSD |
| Worker | 2 vCPU | 2GB | 100GB |

---

## Prerequisites

Run on **all nodes** (control plane + workers):

```bash
# 1. Disable swap (required by kubelet)
swapoff -a
sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

# 2. Load required kernel modules
cat <<EOF | tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

modprobe overlay
modprobe br_netfilter

# 3. Set kernel parameters
cat <<EOF | tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sysctl --system

# 4. Verify
lsmod | grep br_netfilter
lsmod | grep overlay
sysctl net.bridge.bridge-nf-call-iptables
```

---

## Install Dependencies

### Install containerd (all nodes)

```bash
# Install containerd
apt-get update
apt-get install -y containerd

# Configure containerd
mkdir -p /etc/containerd
containerd config default | tee /etc/containerd/config.toml

# Enable SystemdCgroup (CRITICAL)
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

# Restart and enable
systemctl restart containerd
systemctl enable containerd
```

### Install kubeadm, kubelet, kubectl (all nodes)

```bash
# Add Kubernetes apt repository
apt-get install -y apt-transport-https ca-certificates curl gpg

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | \
  gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
  https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | \
  tee /etc/apt/sources.list.d/kubernetes.list

# Install
apt-get update
apt-get install -y kubelet kubeadm kubectl

# Pin versions (prevent accidental upgrades)
apt-mark hold kubelet kubeadm kubectl

# Enable kubelet
systemctl enable kubelet
```

---

## Initialize Control Plane

Run **only on the first control plane node**:

```bash
# Initialize with kubeadm
kubeadm init \
  --control-plane-endpoint="LOAD_BALANCER_DNS:6443" \
  --upload-certs \
  --pod-network-cidr=192.168.0.0/16 \
  --kubernetes-version=v1.30.0

# Save the output! You'll need the join tokens.
```

**Configure kubectl:**

```bash
mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config

# Verify
kubectl get nodes
# NAME              STATUS     ROLES           AGE   VERSION
# control-plane-1   NotReady   control-plane   1m    v1.30.0
# (NotReady until CNI is installed)
```

---

## Install CNI Plugin

The cluster won't be ready until a CNI (Container Network Interface) plugin is installed.

### Option 1: Calico (recommended for production)

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/tigera-operator.yaml

kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/custom-resources.yaml

# Watch until ready
watch kubectl get pods -n calico-system
```

### Option 2: Flannel (simpler)

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

### Option 3: Cilium (eBPF-based, best performance)

```bash
# Install Cilium CLI
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
curl -L --fail --remote-name-all \
  https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-amd64.tar.gz
tar xzvf cilium-linux-amd64.tar.gz
mv cilium /usr/local/bin

# Install Cilium
cilium install --version 1.15.0
cilium status --wait
```

**Verify CNI:**

```bash
kubectl get nodes
# NAME              STATUS   ROLES           AGE   VERSION
# control-plane-1   Ready    control-plane   5m    v1.30.0
```

---

## Join Worker Nodes

```bash
# From kubeadm init output, run on each worker:
kubeadm join LOAD_BALANCER_DNS:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>

# If token expired (valid for 24 hours), generate a new one:
kubeadm token create --print-join-command

# Verify workers joined
kubectl get nodes
```

---

## HA Control Plane Setup

Join additional control plane nodes:

```bash
# From kubeadm init output (--control-plane flag)
kubeadm join LOAD_BALANCER_DNS:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane \
  --certificate-key <cert-key>

# cert-key expires in 2 hours, regenerate if needed:
kubeadm init phase upload-certs --upload-certs
```

---

## Upgrade Cluster

Always upgrade **one minor version at a time** (1.28 → 1.29 → 1.30).

```bash
# 1. Upgrade kubeadm on control plane
apt-mark unhold kubeadm
apt-get update && apt-get install -y kubeadm=1.30.0-1.1
apt-mark hold kubeadm

# 2. Check upgrade plan
kubeadm upgrade plan

# 3. Apply upgrade
kubeadm upgrade apply v1.30.0

# 4. Drain control plane node
kubectl drain control-plane-1 --ignore-daemonsets

# 5. Upgrade kubelet and kubectl
apt-mark unhold kubelet kubectl
apt-get update && apt-get install -y kubelet=1.30.0-1.1 kubectl=1.30.0-1.1
apt-mark hold kubelet kubectl

# 6. Restart kubelet
systemctl daemon-reload
systemctl restart kubelet

# 7. Uncordon node
kubectl uncordon control-plane-1

# 8. Repeat for each worker node
```

---

## Post-Installation Checklist

```bash
# ✅ All nodes Ready
kubectl get nodes

# ✅ System pods running
kubectl get pods -n kube-system

# ✅ DNS working
kubectl run test --image=busybox --rm -it --restart=Never -- nslookup kubernetes.default

# ✅ Install Metrics Server (for HPA)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# ✅ Verify metrics
kubectl top nodes
kubectl top pods -A
```

---

## Next Steps

- [Managed Clusters →](./managed-clusters.md)
- [RBAC Setup →](../07-security/rbac.md)
- [Ingress Controller →](../04-networking/ingress.md)

---

*Back to [Main README](../README.md)*
