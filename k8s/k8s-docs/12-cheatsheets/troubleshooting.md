# Troubleshooting Kubernetes

> A systematic guide to diagnosing and fixing the most common Kubernetes issues. When things break, this is your playbook.

---

## 📖 Table of Contents

- [Troubleshooting Framework](#troubleshooting-framework)
- [Pod Issues](#pod-issues)
- [Deployment Issues](#deployment-issues)
- [Service & Networking Issues](#service--networking-issues)
- [Node Issues](#node-issues)
- [Storage Issues](#storage-issues)
- [RBAC Issues](#rbac-issues)
- [Resource Issues](#resource-issues)
- [Control Plane Issues](#control-plane-issues)
- [Quick Diagnostic Commands](#quick-diagnostic-commands)

---

## Troubleshooting Framework

Always follow this order:

```
1. kubectl get <resource>          → Check STATUS
2. kubectl describe <resource>     → Check EVENTS
3. kubectl logs <pod>              → Check APPLICATION logs
4. kubectl exec -it <pod> -- sh    → Debug from INSIDE
5. Check related resources         → Services, ConfigMaps, Secrets
```

---

## Pod Issues

### CrashLoopBackOff

Pod starts, crashes, Kubernetes restarts it — and the cycle repeats.

```bash
# Step 1: Check why it's crashing
kubectl describe pod my-pod
# Look at: "Last State" and "Exit Code"

# Step 2: Get logs from the crashed container
kubectl logs my-pod --previous

# Step 3: Get logs during the crash
kubectl logs my-pod -f

# Common Exit Codes:
# 0   → Success (shouldn't loop)
# 1   → General error (check app logs)
# 137 → SIGKILL — OOMKilled (out of memory)
# 139 → Segfault
# 143 → SIGTERM (graceful shutdown, usually during rolling update)
# 255 → Exit status out of range
```

**Common causes & fixes:**

| Cause | Symptom | Fix |
|-------|---------|-----|
| OOMKilled | `Exit Code: 137`, `OOMKilled: true` | Increase memory limits |
| Bad command | `Exit Code: 127` "command not found" | Fix `command`/`args` |
| Missing env var | App panics on startup | Check env/configmap/secret |
| Failed health check | liveness probe kills container | Adjust `initialDelaySeconds` |
| App bug | Non-zero exit code | Fix the application |
| Missing secret/configmap | Pod fails to start | Create the missing resource |

```bash
# Check if OOMKilled
kubectl get pod my-pod -o jsonpath='{.status.containerStatuses[0].state.terminated.reason}'
# Output: OOMKilled → Increase memory limit

# Fix: increase memory limits
kubectl set resources deployment my-app -c=app --limits=memory=1Gi
```

---

### ImagePullBackOff / ErrImagePull

```bash
kubectl describe pod my-pod
# Look for: "Failed to pull image" in Events

# Common causes:
# 1. Wrong image name/tag
# 2. Private registry — missing imagePullSecrets
# 3. Rate limit (Docker Hub: 100 pulls/6hr anonymous)
# 4. Registry down
```

**Fixes:**

```bash
# Verify the image exists
docker pull my-registry/my-app:v2.0

# Check imagePullSecrets
kubectl get pod my-pod -o jsonpath='{.spec.imagePullSecrets}'

# Create registry secret
kubectl create secret docker-registry my-registry-secret \
  --docker-server=ghcr.io \
  --docker-username=user \
  --docker-password=token

# Add to pod spec
kubectl patch deployment my-app -p \
  '{"spec":{"template":{"spec":{"imagePullSecrets":[{"name":"my-registry-secret"}]}}}}'
```

---

### Pending — Not Scheduling

```bash
kubectl describe pod my-pod
# Look for: "Events" section — scheduler messages

# Common messages and fixes:
```

| Message | Cause | Fix |
|---------|-------|-----|
| `0/3 nodes available: Insufficient cpu` | Resource requests too high | Lower requests or add nodes |
| `0/3 nodes available: Insufficient memory` | Memory requests too high | Same as above |
| `0/3 nodes available: node(s) had untolerated taint` | Nodes tainted | Add tolerations to pod |
| `0/3 nodes available: node(s) didn't match Pod's node affinity` | Affinity mismatch | Fix nodeAffinity or label nodes |
| `0/3 nodes available: pod has unbound PersistentVolumeClaims` | PVC not bound | Check PVC status |

```bash
# Check available resources on nodes
kubectl describe nodes | grep -A 5 "Allocated resources"

# Check what's consuming resources
kubectl top pods -A --sort-by=cpu
kubectl top pods -A --sort-by=memory

# Check node taints
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints

# Check PVC status
kubectl get pvc -n production
```

---

### OOMKilled

```bash
# Confirm OOM
kubectl get pod my-pod -o jsonpath='{.status.containerStatuses[0].state.terminated}'
# {"exitCode":137,"reason":"OOMKilled",...}

# Check memory usage before OOM
kubectl top pod my-pod --containers

# Fix: increase memory limit
kubectl patch deployment my-app \
  -p '{"spec":{"template":{"spec":{"containers":[{"name":"app","resources":{"limits":{"memory":"1Gi"}}}]}}}}'
```

---

### Init Container Not Starting

```bash
kubectl describe pod my-pod
# Check "Init Containers" section and "Events"

# Check init container logs
kubectl logs my-pod -c init-container-name
kubectl logs my-pod -c init-container-name --previous

# Common: waiting for dependency
# Init container: "until nc -z postgres 5432; do sleep 2; done"
# Fix: ensure the dependency is running

kubectl get svc postgres    # Check service exists
kubectl get pods -l app=postgres  # Check pods are running
```

---

## Deployment Issues

### Rollout Stuck

```bash
kubectl rollout status deployment/my-deployment
# Waiting for deployment "my-deployment" rollout to finish: 1 out of 3 new replicas...

# Check why new pods aren't becoming ready
kubectl get pods -l app=my-app
kubectl describe pod <new-pod-name>

# Check if readinessProbe is failing
kubectl logs <new-pod>

# Rollback if needed
kubectl rollout undo deployment/my-deployment
```

### Deployment Shows 0 Available

```bash
kubectl get deployment my-deployment
# READY: 0/3

# Check pods
kubectl get pods -l app=my-deployment

# All are Pending?
kubectl describe pod <pending-pod>
# → Resource issues or scheduling constraints

# All are CrashLoopBackOff?
kubectl logs <crashing-pod> --previous
# → Application issue
```

---

## Service & Networking Issues

### Service Not Routing to Pods

```bash
# Step 1: Check endpoints
kubectl get endpoints my-service
# If empty → selector doesn't match any pods

# Step 2: Compare service selector with pod labels
kubectl get svc my-service -o jsonpath='{.spec.selector}'
kubectl get pods -l <key>=<value>  # Use the selector values

# Step 3: Test from inside the cluster
kubectl run test --image=busybox --rm -it --restart=Never \
  -- wget -O- http://my-service:80

# Step 4: Verify service DNS
kubectl exec my-pod -- nslookup my-service

# Step 5: Check kube-proxy
kubectl get pods -n kube-system -l k8s-app=kube-proxy
kubectl logs -n kube-system -l k8s-app=kube-proxy
```

### Cannot Connect to Service Across Namespaces

```bash
# Use FQDN for cross-namespace
# servicename.namespace.svc.cluster.local

kubectl exec my-pod -- curl http://my-service.other-namespace.svc.cluster.local:8080

# Check NetworkPolicy blocking traffic
kubectl get networkpolicy -A
kubectl describe networkpolicy -n other-namespace
```

### Ingress Not Working

```bash
# Check Ingress resource
kubectl describe ingress my-ingress

# Check Ingress Controller is running
kubectl get pods -n ingress-nginx
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx --tail=100

# Check backend service exists
kubectl get svc my-backend-service

# Check endpoints for backend
kubectl get endpoints my-backend-service

# Test with Host header
INGRESS_IP=$(kubectl get svc ingress-nginx-controller -n ingress-nginx -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
curl -H "Host: my-app.example.com" http://$INGRESS_IP

# Check TLS cert
kubectl get certificate -A
kubectl describe certificate my-cert
```

---

## Node Issues

### Node NotReady

```bash
# Check node status
kubectl describe node my-node
# Look for: "Conditions" section

# Check kubelet
ssh my-node
systemctl status kubelet
journalctl -u kubelet -f --no-pager | tail -50

# Common kubelet issues:
# - Disk pressure: df -h, du -sh /var/lib/containerd
# - Memory pressure: free -m
# - PID pressure: cat /proc/sys/kernel/pid_max
# - Certificate expired: check /etc/kubernetes/kubelet.conf

# Check container runtime
systemctl status containerd
crictl ps  # List running containers
crictl images  # Disk usage from images

# Clean up
crictl rmi --prune  # Remove unused images
docker system prune  # If using docker
```

### Node Disk Pressure

```bash
kubectl describe node my-node | grep -A 10 "Conditions"
# DiskPressure: True

# SSH to node and check
df -h
du -sh /var/lib/containerd  # Containerd data
du -sh /var/log              # Log files
du -sh /tmp                  # Temp files

# Clean up images
crictl rmi --prune
kubectl delete pod --field-selector=status.phase=Failed -A  # Clean failed pods

# Configure eviction thresholds (kubelet config)
# evictionHard:
#   memory.available: "200Mi"
#   nodefs.available: "10%"
#   imagefs.available: "15%"
```

---

## Storage Issues

### PVC Stuck in Pending

```bash
kubectl describe pvc my-pvc
# Look for events

# Common causes:
# 1. No matching PV or StorageClass
kubectl get pv
kubectl get storageclass

# 2. StorageClass doesn't exist
kubectl get storageclass <name>

# 3. WaitForFirstConsumer mode — need pod to be scheduled first
# → Create pod that uses the PVC

# 4. Dynamic provisioner error
kubectl get events -n production | grep pvc

# 5. Quota exceeded
kubectl describe resourcequota -n production
```

### PVC Stuck in Terminating

```bash
# Finalizer blocking deletion
kubectl patch pvc my-pvc -p '{"metadata":{"finalizers":[]}}' --type=merge
```

---

## RBAC Issues

### Forbidden — Access Denied

```bash
# Check what the error says
kubectl get pods -n production
# Error from server (Forbidden): pods is forbidden: User "jane" cannot list resource "pods"

# Check permissions
kubectl auth can-i list pods -n production --as=jane@example.com

# Check what role/binding exists
kubectl get rolebinding -n production
kubectl describe rolebinding my-binding -n production

# Check ClusterRoleBindings
kubectl get clusterrolebinding | grep jane

# Fix: create missing binding
kubectl create rolebinding jane-reader \
  --clusterrole=view \
  --user=jane@example.com \
  -n production
```

### ServiceAccount Can't Access API

```bash
# Test from inside pod
kubectl exec my-pod -- sh
# Inside pod:
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
curl -k -H "Authorization: Bearer $TOKEN" \
  https://kubernetes.default.svc/api/v1/namespaces/default/pods

# Check serviceaccount
kubectl get serviceaccount my-sa -n production
kubectl get rolebinding -n production | grep my-sa
```

---

## Resource Issues

### CPU Throttling

```bash
# Check if pod is being throttled
kubectl top pod my-pod --containers

# Metric: container_cpu_cfs_throttled_seconds_total
# In Prometheus:
# rate(container_cpu_cfs_throttled_seconds_total{pod="my-pod"}[5m])

# Fix: increase CPU limits or remove them for latency-sensitive apps
kubectl set resources deployment my-app -c=app --limits=cpu=2
```

### Memory Leak Detection

```bash
# Watch memory over time
watch kubectl top pod my-pod --containers

# Check container memory from metrics
kubectl exec my-pod -- cat /sys/fs/cgroup/memory/memory.usage_in_bytes
kubectl exec my-pod -- cat /sys/fs/cgroup/memory/memory.limit_in_bytes

# Check for OOM events
kubectl get events --field-selector reason=OOMKilling -A
```

---

## Control Plane Issues

```bash
# Check control plane pods
kubectl get pods -n kube-system

# API Server not responding
# Check on control plane node:
kubectl get componentstatuses

# Check etcd health
ETCDCTL_API=3 etcdctl endpoint health \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Check certificate expiry (common cause of cluster failure)
kubeadm certs check-expiration

# Renew certificates
kubeadm certs renew all
```

---

## Quick Diagnostic Commands

```bash
# Cluster health overview
kubectl get nodes
kubectl get pods -A | grep -v Running | grep -v Completed

# All failing pods across all namespaces
kubectl get pods -A --field-selector=status.phase=Failed
kubectl get pods -A --field-selector=status.phase=Pending

# Pods with high restart count
kubectl get pods -A --sort-by='.status.containerStatuses[0].restartCount' | tail -20

# Recent events (errors first)
kubectl get events -A --sort-by='.lastTimestamp' | tail -30
kubectl get events -A --field-selector type=Warning

# Resource usage
kubectl top nodes
kubectl top pods -A --sort-by=cpu | head -20
kubectl top pods -A --sort-by=memory | head -20

# Check all deployments not at desired replicas
kubectl get deployments -A | awk 'NR>1 && $3 != $4 {print}'

# Services with no endpoints
kubectl get endpoints -A | awk 'NR>1 && $3 == "<none>" {print}'

# Full cluster snapshot for debugging
kubectl cluster-info dump --output-directory=/tmp/cluster-dump
```

---

## Useful Debug Images

```bash
# Network debugging
kubectl run netshoot --image=nicolaka/netshoot --rm -it --restart=Never -- bash
# Has: curl, dig, nslookup, netstat, tcpdump, ping, traceroute, iperf3

# General debugging
kubectl run busybox --image=busybox:1.36 --rm -it --restart=Never -- sh

# DNS debugging
kubectl run dnsutils --image=tutum/dnsutils --rm -it --restart=Never -- bash

# curl only
kubectl run curl --image=curlimages/curl --rm -it --restart=Never \
  -- curl http://my-service:8080

# PostgreSQL client
kubectl run psql --image=postgres:16 --rm -it --restart=Never \
  --env=PGPASSWORD=secret \
  -- psql -h postgres-service -U postgres -d mydb
```

---

*Back to [Main README](../README.md)*
