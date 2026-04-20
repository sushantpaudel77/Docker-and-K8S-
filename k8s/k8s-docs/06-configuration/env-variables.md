# Environment Variables

> Injecting configuration into pods via environment variables — the most common way to configure containerized apps.

---

## All Injection Methods

```yaml
containers:
  - name: app
    image: my-app:1.0

    env:
      # 1. Literal value
      - name: APP_ENV
        value: "production"

      # 2. From ConfigMap key
      - name: LOG_LEVEL
        valueFrom:
          configMapKeyRef:
            name: app-config
            key: LOG_LEVEL

      # 3. From Secret key
      - name: DB_PASSWORD
        valueFrom:
          secretKeyRef:
            name: db-secret
            key: password

      # 4. From Pod metadata (Downward API)
      - name: POD_NAME
        valueFrom:
          fieldRef:
            fieldPath: metadata.name
      - name: POD_NAMESPACE
        valueFrom:
          fieldRef:
            fieldPath: metadata.namespace
      - name: POD_IP
        valueFrom:
          fieldRef:
            fieldPath: status.podIP
      - name: NODE_NAME
        valueFrom:
          fieldRef:
            fieldPath: spec.nodeName

      # 5. From resource limits (Downward API)
      - name: CPU_REQUEST
        valueFrom:
          resourceFieldRef:
            containerName: app
            resource: requests.cpu
      - name: MEMORY_LIMIT
        valueFrom:
          resourceFieldRef:
            containerName: app
            resource: limits.memory

    # 6. All keys from ConfigMap
    envFrom:
      - configMapRef:
          name: app-config

    # 7. All keys from Secret
      - secretRef:
          name: db-secret

    # 8. With prefix
      - prefix: "FEATURE_"
        configMapRef:
          name: feature-flags
```

---

## Downward API Reference

Expose Pod metadata to containers:

```yaml
env:
  - name: POD_NAME
    valueFrom:
      fieldRef:
        fieldPath: metadata.name
  - name: POD_NAMESPACE
    valueFrom:
      fieldRef:
        fieldPath: metadata.namespace
  - name: POD_UID
    valueFrom:
      fieldRef:
        fieldPath: metadata.uid
  - name: POD_IP
    valueFrom:
      fieldRef:
        fieldPath: status.podIP
  - name: NODE_NAME
    valueFrom:
      fieldRef:
        fieldPath: spec.nodeName
  - name: SERVICE_ACCOUNT
    valueFrom:
      fieldRef:
        fieldPath: spec.serviceAccountName
```

---

## Variable Substitution

Reference other env vars using `$(VAR_NAME)`:

```yaml
env:
  - name: DB_HOST
    value: "postgres-svc"
  - name: DB_PORT
    value: "5432"
  - name: DB_NAME
    value: "myapp"
  - name: DB_USER
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: username
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: password

  # Combine multiple vars
  - name: DATABASE_URL
    value: "postgresql://$(DB_USER):$(DB_PASSWORD)@$(DB_HOST):$(DB_PORT)/$(DB_NAME)"
```

---

## Verify Environment Variables

```bash
# List all env vars in a running container
kubectl exec my-pod -- env | sort

# Check specific var
kubectl exec my-pod -- printenv DATABASE_URL

# From outside (without exec)
kubectl get pod my-pod -o jsonpath='{.spec.containers[0].env}'
```

---

*Back to [Main README](../README.md)*
