# Custom Resources & CRDs

> **Custom Resource Definitions (CRDs)** extend the Kubernetes API with your own resource types. Build domain-specific abstractions on top of k8s.

---

## CRD Anatomy

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: databases.mycompany.com   # Must be: plural.group

spec:
  group: mycompany.com
  names:
    kind: Database               # CamelCase singular
    listKind: DatabaseList
    plural: databases            # lowercase plural (used in URLs)
    singular: database
    shortNames: [db]             # kubectl get db

  scope: Namespaced              # Namespaced | Cluster

  versions:
    - name: v1
      served: true               # API serves this version
      storage: true              # Stored in etcd (only one version can be true)

      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: [engine, version, storage]
              properties:
                engine:
                  type: string
                  enum: [postgres, mysql, redis]
                version:
                  type: string
                  pattern: '^\d+\.\d+$'
                storage:
                  type: string
                  pattern: '^\d+(Gi|Mi)$'
                replicas:
                  type: integer
                  minimum: 1
                  maximum: 5
                  default: 1
                backupEnabled:
                  type: boolean
                  default: false
            status:
              type: object
              properties:
                phase:
                  type: string
                  enum: [Pending, Running, Failed]
                endpoint:
                  type: string
                readyReplicas:
                  type: integer

      additionalPrinterColumns:
        - name: Engine
          type: string
          jsonPath: .spec.engine
        - name: Version
          type: string
          jsonPath: .spec.version
        - name: Phase
          type: string
          jsonPath: .status.phase
        - name: Age
          type: date
          jsonPath: .metadata.creationTimestamp

      subresources:
        status: {}               # Enable /status subresource
        scale:                   # Enable /scale subresource (for HPA)
          specReplicasPath: .spec.replicas
          statusReplicasPath: .status.readyReplicas
```

### Using the Custom Resource

```yaml
apiVersion: mycompany.com/v1
kind: Database
metadata:
  name: my-postgres
  namespace: production
spec:
  engine: postgres
  version: "16.1"
  storage: 100Gi
  replicas: 3
  backupEnabled: true
```

```bash
kubectl get databases -n production
kubectl get db  # Short name
kubectl describe database my-postgres -n production
```

---

*Back to [Main README](../README.md)*
