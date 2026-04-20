# Kubernetes Architecture

> Understanding the architecture is the foundation of mastering Kubernetes. Every component has a specific role — knowing them helps you debug, scale, and design better.

---

## 📖 Table of Contents

- [High-Level Overview](#high-level-overview)
- [Control Plane Components](#control-plane-components)
- [Worker Node Components](#worker-node-components)
- [Add-ons](#add-ons)
- [How It All Works Together](#how-it-all-works-together)
- [etcd Deep Dive](#etcd-deep-dive)

---

## High-Level Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        KUBERNETES CLUSTER                       │
│                                                                 │
│   ┌─────────────────────────────────────┐                       │
│   │           CONTROL PLANE             │                       │
│   │                                     │                       │
│   │  ┌──────────┐  ┌─────────────────┐  │                       │
│   │  │  API     │  │   Scheduler     │  │                       │
│   │  │  Server  │  │                 │  │                       │
│   │  └──────────┘  └─────────────────┘  │                       │
│   │                                     │                       │
│   │  ┌──────────┐  ┌─────────────────┐  │                       │
│   │  │Controller│  │      etcd       │  │                       │
│   │  │ Manager  │  │  (cluster DB)   │  │                       │
│   │  └──────────┘  └─────────────────┘  │                       │
│   └─────────────────────────────────────┘                       │
│                                                                 │
│   ┌───────────────┐   ┌───────────────┐   ┌───────────────┐    │
│   │  WORKER NODE  │   │  WORKER NODE  │   │  WORKER NODE  │    │
│   │               │   │               │   │               │    │
│   │  ┌─────────┐  │   │  ┌─────────┐  │   │  ┌─────────┐  │    │
│   │  │ kubelet │  │   │  │ kubelet │  │   │  │ kubelet │  │    │
│   │  └─────────┘  │   │  └─────────┘  │   │  └─────────┘  │    │
│   │  ┌─────────┐  │   │  ┌─────────┐  │   │  ┌─────────┐  │    │
│   │  │kube-    │  │   │  │kube-    │  │   │  │kube-    │  │    │
│   │  │proxy    │  │   │  │proxy    │  │   │  │proxy    │  │    │
│   │  └─────────┘  │   │  └─────────┘  │   │  └─────────┘  │    │
│   │  ┌─────────┐  │   │  ┌─────────┐  │   │  ┌─────────┐  │    │
│   │  │Container│  │   │  │Container│  │   │  │Container│  │    │
│   │  │Runtime  │  │   │  │Runtime  │  │   │  │Runtime  │  │    │
│   │  └─────────┘  │   │  └─────────┘  │   │  └─────────┘  │    │
│   │  [Pod][Pod]   │   │  [Pod][Pod]   │   │  [Pod][Pod]   │    │
│   └───────────────┘   └───────────────┘   └───────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

---

## Control Plane Components

The control plane is the **brain** of Kubernetes. It makes global decisions about the cluster.

### 🔷 kube-apiserver

The **front door** to Kubernetes. Every operation goes through it.

- Exposes the Kubernetes REST API
- Handles authentication, authorization, and admission control
- The only component that communicates directly with etcd
- Horizontally scalable (run multiple instances)

```bash
# All these go through the API server:
kubectl get pods          # GET /api/v1/namespaces/default/pods
kubectl apply -f app.yaml # POST/PATCH objects
kubectl logs my-pod       # GET /api/v1/.../pods/my-pod/log
```

**Authentication flow:**
```
Request → TLS → Authentication → Authorization (RBAC) → Admission Control → etcd
```

---

### 🔷 etcd

A distributed, consistent **key-value store** that is the source of truth for all cluster state.

- Every object in k8s (pods, services, deployments) is stored here
- Uses the Raft consensus algorithm for high availability
- **Critical: always back up etcd in production**

```bash
# etcd stores data like:
/registry/pods/default/my-pod
/registry/services/default/my-service
/registry/deployments/default/my-deployment

# Backup etcd
ETCDCTL_API=3 etcdctl snapshot save snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

> ⚠️ **Production Rule**: Run etcd on dedicated nodes with fast SSDs. Never share with workloads.

---

### 🔷 kube-scheduler

Decides **which node** a new pod should run on.

**Scheduling process:**
```
New Pod → Filtering → Scoring → Binding

Filtering: Remove nodes that can't run the pod
  - Not enough CPU/memory
  - Node affinity/taints don't match
  - Port conflicts

Scoring: Rank remaining nodes
  - Spread pods evenly
  - Prefer nodes with the image already pulled
  - Node affinity preferences

Binding: Assign pod to the winning node
```

```yaml
# Influence scheduling with node affinity
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values:
                  - us-east-1a
```

---

### 🔷 kube-controller-manager

Runs a collection of **controller loops** — each watches the desired state and reconciles with actual state.

Key controllers:

| Controller | Responsibility |
|-----------|---------------|
| Node Controller | Detects node failures, updates node status |
| Replication Controller | Maintains correct number of pod replicas |
| Endpoints Controller | Populates Endpoints objects (Services → Pods) |
| Service Account Controller | Creates default service accounts in namespaces |
| Job Controller | Tracks completion of Job objects |

```
Desired State (YAML) ←→ Controller Loop ←→ Actual State (running pods)
```

---

### 🔷 cloud-controller-manager

Separates cloud-specific logic from the core k8s code.

- Manages cloud provider Load Balancers
- Routes for NodePort services
- Storage provisioning from cloud providers (EBS, GCS disks)

Only runs when k8s is on a cloud provider (EKS, GKE, AKS, etc.)

---

## Worker Node Components

Worker nodes run the actual application workloads.

### 🔶 kubelet

The **node agent** — runs on every worker node.

- Communicates with the API server
- Ensures containers described in PodSpecs are running and healthy
- Reports node and pod status back to control plane
- Runs liveness/readiness probes

```bash
# kubelet config location
/var/lib/kubelet/config.yaml

# Check kubelet status
systemctl status kubelet
journalctl -u kubelet -f
```

---

### 🔶 kube-proxy

Manages **network rules** on each node. Enables the Service abstraction.

- Watches the API server for new Services/Endpoints
- Configures iptables (or ipvs) rules to route traffic to correct pods
- Handles load balancing for ClusterIP services

```
Client → Service IP:Port → iptables/ipvs → Pod IP:Port
```

**kube-proxy modes:**
| Mode | Description |
|------|-------------|
| `iptables` | Default. Uses kernel netfilter. Good up to ~5k services |
| `ipvs` | High performance. Better for large clusters (10k+ services) |

---

### 🔶 Container Runtime

The software that actually **runs containers** on a node.

Kubernetes supports any runtime implementing the **CRI (Container Runtime Interface)**:

| Runtime | Notes |
|---------|-------|
| **containerd** | Default in most managed k8s (EKS, GKE) |
| **CRI-O** | Lightweight, OpenShift default |
| **Docker Engine** | Via cri-dockerd shim (deprecated in k8s 1.24+) |

```bash
# Check which runtime your node uses
kubectl get node <node-name> -o jsonpath='{.status.nodeInfo.containerRuntimeVersion}'
# Output: containerd://1.7.0
```

---

## Add-ons

Optional but essential components:

| Add-on | Purpose |
|--------|---------|
| **CoreDNS** | Cluster DNS — service discovery |
| **Metrics Server** | CPU/memory metrics for HPA |
| **CNI Plugin** | Pod networking (Calico, Flannel, Cilium) |
| **Dashboard** | Web UI for cluster management |
| **Ingress Controller** | HTTP routing (nginx, Traefik, ALB) |

---

## How It All Works Together

**Scenario: `kubectl apply -f deployment.yaml`**

```
1. kubectl → API Server (authenticated, authorized)
2. API Server → validates, stores in etcd
3. Deployment Controller detects new Deployment → creates ReplicaSet
4. ReplicaSet Controller detects → creates 3 Pods (Pending state)
5. Scheduler detects unscheduled Pods → picks nodes → binds
6. kubelet on each node detects bound Pods → pulls image → starts container
7. kubelet reports status back → API Server → etcd
8. Endpoints Controller updates Service endpoints
9. kube-proxy updates iptables rules
10. App is serving traffic ✅
```

---

## etcd Deep Dive

```
┌─────────────────────────────────────────┐
│              etcd Cluster               │
│                                         │
│   ┌─────────┐  ┌─────────┐  ┌────────┐ │
│   │  Leader │  │Follower │  │Follower│ │
│   │         │◄─│         │  │        │ │
│   │ Writes  │  │ Reads   │  │ Reads  │ │
│   └─────────┘  └─────────┘  └────────┘ │
│                                         │
│  Raft Consensus: need (n/2)+1 quorum    │
│  3 nodes → tolerates 1 failure          │
│  5 nodes → tolerates 2 failures         │
└─────────────────────────────────────────┘
```

**Recommended etcd cluster sizes:**

| Cluster Size | etcd Nodes | Failures Tolerated |
|-------------|-----------|------------------|
| Small | 3 | 1 |
| Medium | 5 | 2 |
| Large | 7 | 3 |

> Even numbers (4, 6) give no extra fault tolerance — always use odd numbers.

---

## Next Steps

- [Core Concepts →](./core-concepts.md)
- [Installation with kubeadm →](../02-installation-setup/kubeadm.md)

---

*Back to [Main README](../README.md)*
