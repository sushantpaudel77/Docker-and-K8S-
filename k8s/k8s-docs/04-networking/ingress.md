# Ingress

> **Ingress** exposes HTTP/HTTPS routes from outside the cluster to Services inside. One load balancer, many services — with path-based and host-based routing.

---

## 📖 Table of Contents

- [How Ingress Works](#how-ingress-works)
- [Install Ingress Controller](#install-ingress-controller)
- [Basic Ingress](#basic-ingress)
- [Host-Based Routing](#host-based-routing)
- [Path-Based Routing](#path-based-routing)
- [TLS/HTTPS](#tlshttps)
- [Annotations](#annotations)
- [AWS ALB Ingress](#aws-alb-ingress)

---

## How Ingress Works

```
Internet
    │
    ▼
Load Balancer (cloud or NodePort)
    │
    ▼
Ingress Controller (nginx, traefik, ALB...)
    │    reads Ingress resources
    │
    ├── api.example.com → api-service:80
    ├── app.example.com/admin → admin-service:8080
    └── app.example.com/ → frontend-service:3000
```

**Ingress ≠ Ingress Controller**

| | Description |
|-|-------------|
| **Ingress resource** | YAML rules for routing (what you write) |
| **Ingress Controller** | Software that reads rules and routes traffic (nginx, traefik, ALB) |

---

## Install Ingress Controller

### NGINX Ingress Controller (most common)

```bash
# Using Helm
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.replicaCount=2 \
  --set controller.service.type=LoadBalancer

# Wait for external IP
kubectl get svc ingress-nginx-controller -n ingress-nginx -w
```

```bash
# Minikube — enable addon instead
minikube addons enable ingress
```

### Traefik (popular with k3s)

```bash
helm repo add traefik https://helm.traefik.io/traefik
helm install traefik traefik/traefik -n traefik --create-namespace
```

---

## Basic Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  namespace: production
  annotations:
    kubernetes.io/ingress.class: "nginx"  # or use spec.ingressClassName

spec:
  ingressClassName: nginx   # Modern way (k8s 1.18+)

  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

**pathType values:**

| Type | Behavior |
|------|---------|
| `Prefix` | `/api` matches `/api`, `/api/v1`, `/api/anything` |
| `Exact` | `/api` matches only `/api` exactly |
| `ImplementationSpecific` | Controller decides |

---

## Host-Based Routing

Different domains → different services:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: multi-host-ingress
spec:
  ingressClassName: nginx
  rules:
    # api.example.com → api service
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 80

    # app.example.com → frontend service
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 3000

    # admin.example.com → admin service
    - host: admin.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: admin-service
                port:
                  number: 8080
```

---

## Path-Based Routing

Single domain, multiple paths → different services:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: path-based-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  ingressClassName: nginx
  rules:
    - host: example.com
      http:
        paths:
          # / → frontend
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80

          # /api → API service
          - path: /api(/|$)(.*)
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 8080

          # /static → static file server
          - path: /static
            pathType: Prefix
            backend:
              service:
                name: static-files
                port:
                  number: 80
```

---

## TLS/HTTPS

### Using cert-manager (recommended)

```bash
# Install cert-manager
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set installCRDs=true
```

```yaml
# ClusterIssuer for Let's Encrypt
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@example.com
    privateKeySecretRef:
      name: letsencrypt-prod-key
    solvers:
      - http01:
          ingress:
            class: nginx
```

```yaml
# Ingress with automatic TLS
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-tls
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - app.example.com
        - api.example.com
      secretName: my-app-tls-cert  # cert-manager creates this Secret
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
```

### Manual TLS secret

```bash
# Create TLS secret from certificate files
kubectl create secret tls my-tls-secret \
  --cert=path/to/tls.crt \
  --key=path/to/tls.key \
  -n production
```

---

## Annotations

NGINX Ingress controller annotations for advanced features:

```yaml
metadata:
  annotations:
    # Redirects
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
    nginx.ingress.kubernetes.io/permanent-redirect: "https://new-url.com"

    # Rate limiting
    nginx.ingress.kubernetes.io/limit-rps: "10"
    nginx.ingress.kubernetes.io/limit-connections: "5"

    # Timeouts
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "60"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "60"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"

    # Body size
    nginx.ingress.kubernetes.io/proxy-body-size: "50m"

    # Auth
    nginx.ingress.kubernetes.io/auth-type: basic
    nginx.ingress.kubernetes.io/auth-secret: basic-auth
    nginx.ingress.kubernetes.io/auth-realm: "Protected Area"

    # CORS
    nginx.ingress.kubernetes.io/enable-cors: "true"
    nginx.ingress.kubernetes.io/cors-allow-origin: "https://app.example.com"

    # Whitelist IPs
    nginx.ingress.kubernetes.io/whitelist-source-range: "10.0.0.0/8,203.0.113.0/24"

    # Canary
    nginx.ingress.kubernetes.io/canary: "true"
    nginx.ingress.kubernetes.io/canary-weight: "10"  # 10% traffic
```

---

## AWS ALB Ingress

Using the AWS Load Balancer Controller:

```bash
# Install AWS Load Balancer Controller
helm repo add eks https://aws.github.io/eks-charts
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=my-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-alb
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
    alb.ingress.kubernetes.io/ssl-redirect: "443"
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:123:certificate/abc
    alb.ingress.kubernetes.io/healthcheck-path: /health
spec:
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
```

---

## Troubleshooting

```bash
# Check ingress
kubectl get ingress -A
kubectl describe ingress my-ingress

# Check ingress controller logs
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx --tail=100

# Check if backend service exists
kubectl get svc frontend-service

# Test routing
curl -H "Host: app.example.com" http://<ingress-ip>/

# Check TLS cert
kubectl get certificate -A
kubectl describe certificate my-app-tls-cert
```

---

## Next Steps

- [Network Policies →](./network-policies.md)
- [DNS →](./dns.md)
- [TLS with cert-manager →](../07-security/pod-security.md)

---

*Back to [Main README](../README.md)*
