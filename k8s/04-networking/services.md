# Services

> A **Service** gives your pods a stable IP address and DNS name. Pods come and go — Services stay. They're the backbone of k8s networking.

---

## 📖 Table of Contents

- [Why Services?](#why-services)
- [Service Types](#service-types)
- [ClusterIP](#clusterip)
- [NodePort](#nodeport)
- [LoadBalancer](#loadbalancer)
- [ExternalName](#externalname)
- [Headless Services](#headless-services)
- [Endpoints & EndpointSlices](#endpoints--endpointslices)
- [Session Affinity](#session-affinity)

---

## Why Services?

Pods are ephemeral — they get new IPs every time they restart. Services solve this:

```
Without Service:          With Service:
                          
Pod 10.1.1.1 (dies)       Service: my-app (10.96.45.12) ← stable IP
Pod 10.1.1.2 (new)             ↓ load balances
Pod 10.1.1.3              Pod 10.1.1.2
                          Pod 10.1.1.3
```

---

## Service Types

| Type | Scope | Use Case |
|------|-------|---------|
| `ClusterIP` | Cluster-internal only | Default, microservice communication |
| `NodePort` | External via node IP | Dev/testing, non-cloud environments |
| `LoadBalancer` | External via cloud LB | Production on cloud providers |
| `ExternalName` | DNS alias | Pointing to external services |

---

## ClusterIP

Default service type. Only reachable within the cluster.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
  namespace: production
spec:
  type: ClusterIP    # Default — can omit this line
  selector:
    app: backend     # Routes to pods with this label
  ports:
    - name: http
      port: 80           # Port the Service listens on
      targetPort: 8080   # Port on the Pod containers
      protocol: TCP
    - name: metrics
      port: 9090
      targetPort: 9090
```

**Accessing ClusterIP services:**

```bash
# From within the cluster
curl http://backend-service                        # Same namespace
curl http://backend-service.production             # Cross-namespace short
curl http://backend-service.production.svc.cluster.local  # FQDN

# DNS resolution
kubectl exec -it my-pod -- nslookup backend-service
```

---

## NodePort

Exposes service on a port on every node's IP.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-nodeport
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
    - port: 80           # ClusterIP port (internal)
      targetPort: 8080   # Pod port
      nodePort: 30080    # External port (30000-32767)
                         # Omit to auto-assign
```

```
External client → NodeIP:30080 → Service:80 → Pod:8080
```

```bash
# Access
curl http://<any-node-ip>:30080

# Get node IP on minikube
minikube ip
curl http://$(minikube ip):30080
```

> ⚠️ NodePort has a limited range (30000-32767) and requires knowing node IPs. Use LoadBalancer or Ingress for production.

---

## LoadBalancer

Creates a cloud provider load balancer. Best for production external traffic.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-lb
  annotations:
    # AWS NLB (Network Load Balancer)
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-scheme: "internet-facing"
    
    # Or ALB (Application Load Balancer via AWS Load Balancer Controller)
    # service.beta.kubernetes.io/aws-load-balancer-type: "external"
    
    # GKE: specify backend config
    # cloud.google.com/backend-config: '{"default": "my-backend-config"}'

spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
    - port: 443
      targetPort: 8443
  loadBalancerSourceRanges:   # Restrict access to specific IPs
    - "10.0.0.0/8"
    - "203.0.113.0/24"
```

```bash
# Watch for External IP assignment
kubectl get svc my-app-lb -w

# NAME         TYPE           CLUSTER-IP     EXTERNAL-IP    PORT(S)
# my-app-lb    LoadBalancer   10.96.45.12    203.0.113.5    443:30443/TCP
```

**Internal Load Balancer (within VPC only):**

```yaml
metadata:
  annotations:
    # AWS
    service.beta.kubernetes.io/aws-load-balancer-internal: "true"
    # GKE
    cloud.google.com/load-balancer-type: "Internal"
    # Azure
    service.beta.kubernetes.io/azure-load-balancer-internal: "true"
```

---

## ExternalName

Maps a Service to an external DNS name (no proxying, just CNAME).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
  namespace: production
spec:
  type: ExternalName
  externalName: mydb.rds.amazonaws.com
```

```bash
# In-cluster code can use:
postgresql://external-db:5432/mydb
# Resolves to: mydb.rds.amazonaws.com
```

Use cases:
- Migrate from external to in-cluster DB with zero code changes
- Abstract cloud service DNS behind k8s service name

---

## Headless Services

No cluster IP — returns pod IPs directly. Required by StatefulSets.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
spec:
  clusterIP: None    # Makes it headless
  selector:
    app: postgres
  ports:
    - port: 5432
```

```bash
# DNS lookup returns ALL pod IPs
nslookup postgres-headless.default.svc.cluster.local
# 10.244.1.5
# 10.244.2.8
# 10.244.3.11

# Individual pod DNS
nslookup postgres-0.postgres-headless.default.svc.cluster.local
# 10.244.1.5
```

---

## Endpoints & EndpointSlices

Services route traffic to Endpoints. You can create manual Endpoints for external services.

```yaml
# Manual endpoint for external service
apiVersion: v1
kind: Service
metadata:
  name: external-api
spec:
  ports:
    - port: 443
---
apiVersion: v1
kind: Endpoints
metadata:
  name: external-api   # Must match Service name
subsets:
  - addresses:
      - ip: 192.168.1.100  # External server IP
      - ip: 192.168.1.101
    ports:
      - port: 443
```

```bash
# Check endpoints for a service
kubectl get endpoints my-app
kubectl describe endpoints my-app

# EndpointSlices (newer, scalable replacement)
kubectl get endpointslices -l kubernetes.io/service-name=my-app
```

---

## Session Affinity

Route all requests from the same client to the same pod:

```yaml
spec:
  sessionAffinity: ClientIP    # None (default) | ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 3600     # 1 hour sticky session
```

---

## Multi-Port Services

```yaml
spec:
  ports:
    - name: http        # name REQUIRED when multiple ports
      port: 80
      targetPort: 8080
    - name: https
      port: 443
      targetPort: 8443
    - name: grpc
      port: 9090
      targetPort: 9090
      protocol: TCP
```

---

## Troubleshooting Services

```bash
# Service not reaching pods?
kubectl get endpoints my-service  # Should show pod IPs
# If empty → selector doesn't match any pods

# Verify selector matches
kubectl get pods -l app=my-app    # Must match spec.selector

# Test service from inside cluster
kubectl run test --image=curlimages/curl --rm -it --restart=Never \
  -- curl http://my-service:80

# Check kube-proxy rules
kubectl get pods -n kube-system -l k8s-app=kube-proxy
```

---

## Next Steps

- [Ingress →](./ingress.md)
- [Network Policies →](./network-policies.md)
- [DNS →](./dns.md)

---

*Back to [Main README](../README.md)*
