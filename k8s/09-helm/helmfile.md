# Helmfile

> **Helmfile** is a declarative spec for deploying multiple Helm charts. Manage your entire stack as code.

---

## Install Helmfile

```bash
# macOS
brew install helmfile

# Linux
wget https://github.com/helmfile/helmfile/releases/latest/download/helmfile_linux_amd64.tar.gz
tar -xf helmfile_linux_amd64.tar.gz && sudo mv helmfile /usr/local/bin

# Requires helm-diff plugin
helm plugin install https://github.com/databus23/helm-diff
```

---

## helmfile.yaml

```yaml
# helmfile.yaml
repositories:
  - name: ingress-nginx
    url: https://kubernetes.github.io/ingress-nginx
  - name: prometheus-community
    url: https://prometheus-community.github.io/helm-charts
  - name: grafana
    url: https://grafana.github.io/helm-charts
  - name: cert-manager
    url: https://charts.jetstack.io
  - name: bitnami
    url: https://charts.bitnami.com/bitnami

# Global values applied to all releases
helmDefaults:
  timeout: 600
  wait: true
  waitForJobs: true
  cleanupOnFail: true

# Environment-specific values
environments:
  staging:
    values:
      - envs/staging.yaml
  production:
    values:
      - envs/production.yaml

releases:
  # NGINX Ingress Controller
  - name: ingress-nginx
    namespace: ingress-nginx
    createNamespace: true
    chart: ingress-nginx/ingress-nginx
    version: ~4.9.0
    values:
      - charts/ingress-nginx/values.yaml
      - charts/ingress-nginx/values-{{ .Environment.Name }}.yaml

  # Cert Manager
  - name: cert-manager
    namespace: cert-manager
    createNamespace: true
    chart: cert-manager/cert-manager
    version: ~1.14.0
    set:
      - name: installCRDs
        value: true
    needs:
      - ingress-nginx/ingress-nginx   # Deploy after ingress

  # Prometheus Stack
  - name: kube-prometheus-stack
    namespace: monitoring
    createNamespace: true
    chart: prometheus-community/kube-prometheus-stack
    version: ~57.0.0
    values:
      - charts/prometheus/values.yaml
      - charts/prometheus/values-{{ .Environment.Name }}.yaml

  # Loki
  - name: loki-stack
    namespace: logging
    createNamespace: true
    chart: grafana/loki-stack
    version: ~2.10.0
    values:
      - charts/loki/values.yaml

  # My Application
  - name: my-app
    namespace: production
    createNamespace: true
    chart: ./charts/my-app           # Local chart
    version: 1.2.3
    values:
      - charts/my-app/values.yaml
      - charts/my-app/values-{{ .Environment.Name }}.yaml
    secrets:                          # Encrypted secrets (helm-secrets)
      - charts/my-app/secrets.yaml
    needs:
      - cert-manager/cert-manager
      - monitoring/kube-prometheus-stack
```

---

## Environment Values

```yaml
# envs/production.yaml
replicaCount: 3
domain: app.example.com
resources:
  limits:
    cpu: "1"
    memory: 1Gi
```

```yaml
# envs/staging.yaml
replicaCount: 1
domain: staging.app.example.com
resources:
  limits:
    cpu: "500m"
    memory: 512Mi
```

---

## Helmfile Commands

```bash
# Preview what will change (diff)
helmfile diff

# Apply all releases
helmfile apply

# Sync specific release
helmfile sync -l name=my-app

# Sync specific environment
helmfile -e production apply

# Destroy all
helmfile destroy

# List releases
helmfile list

# Template (render manifests)
helmfile template

# Lint
helmfile lint
```

---

*Back to [Main README](../README.md)*
