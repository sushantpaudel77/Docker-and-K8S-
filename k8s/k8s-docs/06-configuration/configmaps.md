# ConfigMaps

> **ConfigMaps** store non-sensitive configuration data as key-value pairs. Decouple configuration from container images.

---

## 📖 Table of Contents

- [Creating ConfigMaps](#creating-configmaps)
- [Using ConfigMaps](#using-configmaps)
- [Live Updates](#live-updates)
- [Best Practices](#best-practices)

---

## Creating ConfigMaps

### From YAML

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: production

data:
  # Simple key-value
  LOG_LEVEL: "info"
  APP_PORT: "8080"
  FEATURE_FLAG_NEW_UI: "true"
  DB_MAX_CONNECTIONS: "20"

  # File-like content (multiline)
  config.yaml: |
    server:
      port: 8080
      timeout: 30s
    database:
      max_connections: 20
      idle_timeout: 600s
    logging:
      level: info
      format: json

  nginx.conf: |
    server {
      listen 80;
      location / {
        proxy_pass http://backend:8080;
        proxy_set_header Host $host;
      }
    }
```

### From CLI

```bash
# From literal values
kubectl create configmap app-config \
  --from-literal=LOG_LEVEL=info \
  --from-literal=APP_PORT=8080

# From a file (filename becomes the key)
kubectl create configmap nginx-config \
  --from-file=nginx.conf

# From a file with custom key
kubectl create configmap app-config \
  --from-file=config.yaml=./config/production.yaml

# From a directory (all files become keys)
kubectl create configmap app-configs \
  --from-file=./configs/

# View result
kubectl get configmap app-config -o yaml
```

---

## Using ConfigMaps

### As Environment Variables

```yaml
containers:
  - name: app
    image: my-app:1.0

    # Import specific keys
    env:
      - name: LOG_LEVEL
        valueFrom:
          configMapKeyRef:
            name: app-config
            key: LOG_LEVEL
      - name: APP_PORT
        valueFrom:
          configMapKeyRef:
            name: app-config
            key: APP_PORT
            optional: true   # Don't fail if key missing

    # Import ALL keys as env vars
    envFrom:
      - configMapRef:
          name: app-config
          optional: false
      - prefix: APP_     # Optional: prefix all keys
        configMapRef:
          name: feature-flags
```

### As Volume (Files)

```yaml
volumes:
  - name: config-vol
    configMap:
      name: app-config
      # Mount only specific keys
      items:
        - key: config.yaml
          path: config.yaml
          mode: 0444       # File permissions
        - key: nginx.conf
          path: nginx/nginx.conf

containers:
  - name: app
    volumeMounts:
      - name: config-vol
        mountPath: /etc/app
        readOnly: true

# Files created:
# /etc/app/config.yaml
# /etc/app/nginx/nginx.conf
```

### Default mount (all keys as files)

```yaml
volumes:
  - name: config-vol
    configMap:
      name: app-config
      defaultMode: 0444

containers:
  - name: app
    volumeMounts:
      - name: config-vol
        mountPath: /etc/config
# Every key in ConfigMap becomes a file
```

---

## Live Updates

ConfigMap volume mounts update automatically (with delay ~1 minute based on kubelet sync period).

Environment variables from ConfigMaps do **NOT** update — require Pod restart.

```bash
# Update ConfigMap
kubectl edit configmap app-config

# Or apply updated YAML
kubectl apply -f app-config.yaml

# For env vars — trigger rolling restart
kubectl rollout restart deployment/my-app
```

---

## Best Practices

```yaml
# ✅ Use namespaced ConfigMaps per environment
metadata:
  name: app-config
  namespace: production   # Separate from staging ConfigMap

# ✅ Version your configs in Git
# ✅ Use immutable ConfigMaps for critical config (k8s 1.21+)
data:
  ...
immutable: true   # Can't be updated — must delete and recreate
                  # Scales better (no watches needed on immutable configs)

# ✅ Separate concerns
# app-config      → application configuration
# nginx-config    → nginx configuration
# feature-flags   → feature toggles
```

```bash
# Check what's in a ConfigMap
kubectl get configmap app-config -o jsonpath='{.data}'
kubectl describe configmap app-config

# Watch for changes
kubectl get configmap app-config -w
```

---

*Back to [Main README](../README.md)*
