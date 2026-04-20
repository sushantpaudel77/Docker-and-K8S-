# DNS in Kubernetes

> Kubernetes runs **CoreDNS** as the cluster DNS server. Every service and pod gets a DNS name automatically.

---

## DNS Records

### Service DNS

```
<service-name>.<namespace>.svc.cluster.local

Examples:
my-api.production.svc.cluster.local    → ClusterIP of my-api service
postgres.production.svc.cluster.local  → ClusterIP of postgres service
```

**Shorthand within same namespace:**

```bash
# From a pod in 'production' namespace:
curl http://my-api          # Works (same namespace)
curl http://my-api.production  # Works
curl http://my-api.production.svc.cluster.local  # Works (FQDN)

# Cross-namespace:
curl http://my-api.staging      # From production → staging
```

### Pod DNS

```
<pod-ip-dashes>.<namespace>.pod.cluster.local
10-244-1-5.production.pod.cluster.local
```

### StatefulSet Pod DNS

```
<pod-name>.<service-name>.<namespace>.svc.cluster.local
postgres-0.postgres-headless.production.svc.cluster.local
postgres-1.postgres-headless.production.svc.cluster.local
```

---

## CoreDNS

CoreDNS is the cluster DNS server (replaced kube-dns in k8s 1.13+).

```bash
# Check CoreDNS
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl get configmap coredns -n kube-system -o yaml
```

**Default Corefile:**

```
.:53 {
    errors
    health {
       lameduck 5s
    }
    ready
    kubernetes cluster.local in-addr.arpa ip6.arpa {
       pods insecure
       fallthrough in-addr.arpa ip6.arpa
       ttl 30
    }
    prometheus :9153
    forward . /etc/resolv.conf {
       max_concurrent 1000
    }
    cache 30
    loop
    reload
    loadbalance
}
```

### Custom DNS with ConfigMap

```yaml
# Add custom DNS entries or forward specific domains
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  Corefile: |
    .:53 {
        errors
        health
        kubernetes cluster.local in-addr.arpa ip6.arpa {
           pods insecure
           fallthrough in-addr.arpa ip6.arpa
        }
        # Forward internal domain to corporate DNS
        internal.company.com:53 {
            forward . 10.0.0.10
        }
        prometheus :9153
        forward . 8.8.8.8 8.8.4.4
        cache 30
        loop
        reload
        loadbalance
    }
```

---

## Pod DNS Config

```yaml
spec:
  dnsPolicy: ClusterFirst   # Default: use cluster DNS, fallback to node
  # Other options:
  # None          → use dnsConfig only
  # Default       → inherit node's DNS
  # ClusterFirstWithHostNet → use with hostNetwork: true

  dnsConfig:
    nameservers:
      - 8.8.8.8
      - 1.1.1.1
    searches:
      - production.svc.cluster.local
      - svc.cluster.local
    options:
      - name: ndots
        value: "5"
      - name: timeout
        value: "3"
```

---

## Debugging DNS

```bash
# Test DNS from inside a pod
kubectl run dns-test --image=busybox:1.36 --rm -it --restart=Never \
  -- nslookup kubernetes.default

# Check /etc/resolv.conf in a pod
kubectl exec my-pod -- cat /etc/resolv.conf
# nameserver 10.96.0.10    ← CoreDNS cluster IP
# search default.svc.cluster.local svc.cluster.local cluster.local

# Test specific service
kubectl run dns-test --image=busybox:1.36 --rm -it --restart=Never \
  -- nslookup my-service.production.svc.cluster.local

# CoreDNS logs
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50

# Check CoreDNS metrics
kubectl port-forward -n kube-system svc/kube-dns 9153:9153
curl http://localhost:9153/metrics
```

---

*Back to [Main README](../README.md)*
