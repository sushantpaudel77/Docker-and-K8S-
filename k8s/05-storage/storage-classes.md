# Storage Classes

> **StorageClasses** define the types of storage available in a cluster. They enable dynamic provisioning — PVs are created automatically when a PVC requests them.

---

## 📖 Table of Contents

- [StorageClass Anatomy](#storageclass-anatomy)
- [Default StorageClass](#default-storageclass)
- [Cloud Provider Storage Classes](#cloud-provider-storage-classes)
- [Local Storage Class](#local-storage-class)
- [Volume Binding Modes](#volume-binding-modes)

---

## StorageClass Anatomy

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
  annotations:
    storageclass.kubernetes.io/is-default-class: "false"

# Which provisioner creates the storage
provisioner: ebs.csi.aws.com    # AWS EBS CSI driver

# Provisioner-specific parameters
parameters:
  type: gp3
  iops: "3000"
  throughput: "125"
  encrypted: "true"
  kmsKeyId: "arn:aws:kms:us-east-1:123:key/abc"

# What happens to PV when PVC is deleted
reclaimPolicy: Delete           # Delete | Retain

# Allow users to expand PVCs
allowVolumeExpansion: true

# Delay PV creation until Pod is scheduled (topology-aware)
volumeBindingMode: WaitForFirstConsumer   # Immediate | WaitForFirstConsumer

# Restrict to specific topologies
allowedTopologies:
  - matchLabelExpressions:
      - key: topology.kubernetes.io/zone
        values:
          - us-east-1a
          - us-east-1b
```

---

## Default StorageClass

When a PVC doesn't specify a StorageClass, the default is used.

```bash
# Check which StorageClass is default
kubectl get storageclass
# NAME            PROVISIONER             DEFAULT
# standard        kubernetes.io/gce-pd    
# gp2             ebs.csi.aws.com         ✓  ← default (marked with *)
# gp3             ebs.csi.aws.com

# Set a StorageClass as default
kubectl patch storageclass gp3 \
  -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'

# Remove default from another
kubectl patch storageclass gp2 \
  -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"false"}}}'
```

---

## Cloud Provider Storage Classes

### AWS EBS (using EBS CSI Driver)

```yaml
# gp3 (recommended — better performance, lower cost than gp2)
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iops: "3000"
  throughput: "125"
  encrypted: "true"
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
---
# io2 — high-performance for demanding databases
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: io2-high-perf
provisioner: ebs.csi.aws.com
parameters:
  type: io2
  iops: "64000"
  encrypted: "true"
reclaimPolicy: Retain
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

### AWS EFS (ReadWriteMany shared storage)

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: efs-shared
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap
  fileSystemId: fs-0abc123def
  directoryPerms: "700"
  uid: "1000"
  gid: "1000"
reclaimPolicy: Retain
```

### GKE (Google Kubernetes Engine)

```yaml
# Standard persistent disk
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: standard-rwo
provisioner: pd.csi.storage.gke.io
parameters:
  type: pd-standard
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
---
# SSD persistent disk
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: premium-rwo
provisioner: pd.csi.storage.gke.io
parameters:
  type: pd-ssd
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

### AKS (Azure Kubernetes Service)

```yaml
# Azure managed premium SSD
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: azure-premium
provisioner: disk.csi.azure.com
parameters:
  skuName: Premium_LRS
  kind: Managed
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
---
# Azure Files (ReadWriteMany)
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: azure-files
provisioner: file.csi.azure.com
parameters:
  skuName: Standard_LRS
reclaimPolicy: Retain
allowVolumeExpansion: true
```

---

## Local Storage Class

For high-performance local NVMe/SSD on bare metal:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-storage
provisioner: kubernetes.io/no-provisioner  # No dynamic provisioning
volumeBindingMode: WaitForFirstConsumer    # REQUIRED for local
reclaimPolicy: Delete
```

```yaml
# Local PV (created manually per node)
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv-node1
spec:
  capacity:
    storage: 500Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Delete
  storageClassName: local-storage
  local:
    path: /mnt/nvme/disk1
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - worker-node-1
```

---

## Volume Binding Modes

| Mode | Behavior | Use Case |
|------|---------|---------|
| `Immediate` | PV created when PVC is created | Cloud storage, NFS |
| `WaitForFirstConsumer` | PV created when Pod is scheduled | Local storage, zone-aware cloud storage |

**Why WaitForFirstConsumer matters:**

```
Problem with Immediate:
  PV created in us-east-1a
  Pod scheduled on node in us-east-1b
  → Pod can't attach volume! (EBS is zone-specific)

With WaitForFirstConsumer:
  Pod scheduled on node in us-east-1b
  PV created in us-east-1b
  → Perfect match!
```

---

## Choosing the Right StorageClass

```
Stateless app caching?     → emptyDir (no StorageClass needed)
Single-pod database?       → gp3/premium-ssd (RWO)
High-IOPS database?        → io2/premium-ssd with high IOPS params
Shared file storage?       → EFS/Azure Files/NFS (RWX)
Bare metal, max perf?      → local-storage (NVMe)
Backups / archives?        → standard HDD (lower cost)
```

---

*Back to [Main README](../README.md)*
