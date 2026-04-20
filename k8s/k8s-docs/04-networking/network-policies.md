# Network Policies

> **Network Policies** act as pod-level firewalls. By default, all pods can talk to all other pods. Network Policies let you lock this down.

---

## 📖 Table of Contents

- [Default Behavior](#default-behavior)
- [Policy Anatomy](#policy-anatomy)
- [Ingress Rules](#ingress-rules)
- [Egress Rules](#egress-rules)
- [Common Patterns](#common-patterns)
- [CNI Requirement](#cni-requirement)

---

## Default Behavior

```
Without Network Policies:
Pod A ←→ Pod B ←→ Pod C ←→ External   # Everything talks to everything

With Network Policies:
Pod A → Pod B (allowed)
Pod A ✗ Pod C (denied)
Pod B ✗ External (denied)
```

> ⚠️ Network Policies require a CNI plugin that supports them (Calico, Cilium, Weave). **Flannel does NOT support Network Policies.**

---

## Policy Anatomy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-network-policy
  namespace: production

spec:
  # Which pods this policy applies TO
  podSelector:
    matchLabels:
      app: api-server

  # Which traffic directions to control
  policyTypes:
    - Ingress
    - Egress

  # Allowed INBOUND traffic
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend        # From frontend pods
        - namespaceSelector:
            matchLabels:
              name: monitoring     # From monitoring namespace
      ports:
        - protocol: TCP
          port: 8080

  # Allowed OUTBOUND traffic
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgres        # To database pods
      ports:
        - protocol: TCP
          port: 5432
    - to:
        - namespaceSelector: {}    # DNS (kube-system)
      ports:
        - protocol: UDP
          port: 53
```

---

## Ingress Rules

```yaml
# Allow from specific pods
ingress:
  - from:
      - podSelector:
          matchLabels:
            role: frontend

# Allow from specific namespace
ingress:
  - from:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: staging

# Allow from specific pod IN specific namespace
ingress:
  - from:
      - namespaceSelector:
          matchLabels:
            name: monitoring
        podSelector:         # AND (both must match)
          matchLabels:
            app: prometheus

# Allow from external IP range
ingress:
  - from:
      - ipBlock:
          cidr: 10.0.0.0/8
          except:
            - 10.0.0.1/32   # Exclude specific IP

# Allow all (open ingress)
ingress:
  - {}

# Deny all ingress (empty ingress array)
spec:
  podSelector: {}
  policyTypes:
    - Ingress
  # No ingress rules = deny all
```

---

## Egress Rules

```yaml
# Allow DNS + HTTPS outbound only
egress:
  # DNS
  - to:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: kube-system
    ports:
      - protocol: UDP
        port: 53
      - protocol: TCP
        port: 53

  # HTTPS to internet
  - to:
      - ipBlock:
          cidr: 0.0.0.0/0
          except:
            - 10.0.0.0/8     # Except internal IPs
    ports:
      - protocol: TCP
        port: 443

# Deny all egress
spec:
  podSelector: {}
  policyTypes:
    - Egress
  # No egress rules = deny all
```

---

## Common Patterns

### Zero-Trust Default Deny

```yaml
# Apply to entire namespace — deny all traffic
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}  # Applies to ALL pods
  policyTypes:
    - Ingress
    - Egress
  # No rules = deny all
```

### Allow Only from Ingress Controller

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-controller
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: frontend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
          podSelector:
            matchLabels:
              app.kubernetes.io/name: ingress-nginx
```

### Database Isolation

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-isolation
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes:
    - Ingress
    - Egress
  ingress:
    # Only API pods can connect to DB
    - from:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - port: 5432
  egress:
    # DB can only respond (no outbound except DNS)
    - ports:
        - port: 53
          protocol: UDP
```

---

## CNI Requirement

| CNI | Network Policy Support |
|-----|----------------------|
| Calico | ✅ Full support |
| Cilium | ✅ Full support + extended policies |
| Weave Net | ✅ Supported |
| Flannel | ❌ Not supported |
| kubenet | ❌ Not supported |

```bash
# Test if network policies work
kubectl apply -f https://raw.githubusercontent.com/ahmetb/kubernetes-network-policy-recipes/master/01-deny-all-traffic-to-an-application.yaml
```

---

*Back to [Main README](../README.md)*
