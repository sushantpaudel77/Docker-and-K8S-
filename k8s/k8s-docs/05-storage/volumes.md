# Volumes

> Kubernetes volumes solve two problems: data persistence beyond container lifetime, and data sharing between containers in a Pod.

---

## Volume Types

### emptyDir

Temporary storage shared between containers. Deleted when Pod is deleted.

```yaml
volumes:
  - name: shared-data
    emptyDir: {}         # Default: node disk
    # emptyDir:
    #   medium: Memory   # RAM-backed (faster, uses node RAM)
    #   sizeLimit: 500Mi

containers:
  - name: writer
    volumeMounts:
      - name: shared-data
        mountPath: /data/out

  - name: reader
    volumeMounts:
      - name: shared-data
        mountPath: /data/in
```

**Use cases:** Cache, temp files, sidecar data exchange, scratch space.

---

### hostPath

Mounts a file or directory from the **host node**. Use with extreme care.

```yaml
volumes:
  - name: host-logs
    hostPath:
      path: /var/log
      type: Directory     # Directory | File | DirectoryOrCreate | FileOrCreate

  - name: docker-sock
    hostPath:
      path: /var/run/docker.sock
      type: Socket
```

> ⚠️ **Security risk**: Pods with hostPath can access the node filesystem. Restrict with PodSecurityAdmission. Avoid in production unless absolutely necessary (log agents, node monitoring).

---

### configMap Volume

Mount ConfigMap data as files:

```yaml
volumes:
  - name: app-config
    configMap:
      name: my-config
      items:
        - key: config.yaml
          path: config.yaml      # Filename in the mounted directory
        - key: nginx.conf
          path: nginx/nginx.conf

volumeMounts:
  - name: app-config
    mountPath: /etc/app
    readOnly: true
```

---

### secret Volume

Mount Secrets as files:

```yaml
volumes:
  - name: tls-certs
    secret:
      secretName: my-tls-secret
      defaultMode: 0400   # File permissions (owner read-only)

volumeMounts:
  - name: tls-certs
    mountPath: /etc/tls
    readOnly: true

# Files created:
# /etc/tls/tls.crt
# /etc/tls/tls.key
```

---

### projected Volume

Combine multiple sources into one mount:

```yaml
volumes:
  - name: combined
    projected:
      sources:
        - configMap:
            name: app-config
        - secret:
            name: app-secret
        - serviceAccountToken:
            path: token
            expirationSeconds: 3600
        - downwardAPI:
            items:
              - path: "namespace"
                fieldRef:
                  fieldPath: metadata.namespace
```

---

*Back to [Main README](../README.md)*
