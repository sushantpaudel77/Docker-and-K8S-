# Persistent Volumes (PV & PVC)

> **PersistentVolumes (PV)** are cluster-level storage resources. **PersistentVolumeClaims (PVC)** are requests for storage by a user. They decouple storage provisioning from consumption.

---

## 📖 Table of Contents

- [PV & PVC Lifecycle](#pv--pvc-lifecycle)
- [PersistentVolume](#persistentvolume)
- [PersistentVolumeClaim](#persistentvolumeclaim)
- [Access Modes](#access-modes)
- [Reclaim Policies](#reclaim-policies)
- [Static vs Dynamic Provisioning](#static-vs-dynamic-provisioning)
- [Using PVCs in Pods](#using-pvcs-in-pods)
- [Volume Expansion](#volume-expansion)

---

## PV & PVC Lifecycle

```
Admin creates PV (or cloud provisions dynamically)
        │
        ▼
PV Available
        │
        ▼ (PVC created with matching spec)
PV Bound ←→ PVC Bound
        │
        ▼ (Pod uses PVC)
PV In Use
        │
        ▼ (PVC deleted)
PV Released → (Reclaim policy applies)
        │
        ├── Retain  → PV stays, manual cleanup
        ├── Delete  → PV and storage deleted
        └── Recycle → (deprecated) data wiped, PV reused
```

---

## PersistentVolume

Created by admins (or cloud controllers dynamically).

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-fast-ssd-100gi
  labels:
    type: ssd
    environment: production

spec:
  capacity:
    storage: 100Gi

  accessModes:
    - ReadWriteOnce      # Can be mounted read-write by a single node

  persistentVolumeReclaimPolicy: Retain

  storageClassName: fast-ssd  # Must match PVC's storageClassName

  # Cloud provider specific storage
  # AWS EBS
  awsElasticBlockStore:
    volumeID: vol-0a1b2c3d4e5f
    fsType: ext4

  # GCE Persistent Disk
  # gcePersistentDisk:
  #   pdName: my-disk
  #   fsType: ext4

  # Azure Disk
  # azureDisk:
  #   diskName: my-disk
  #   diskURI: /subscriptions/.../disks/my-disk

  # NFS
  # nfs:
  #   server: nfs-server.example.com
  #   path: /exports/data

  # Local storage
  # local:
  #   path: /mnt/disks/ssd1
  # nodeAffinity:
  #   required:
  #     nodeSelectorTerms:
  #       - matchExpressions:
  #           - key: kubernetes.io/hostname
  #             operator: In
  #             values:
  #               - worker-node-1
```

---

## PersistentVolumeClaim

Created by developers to request storage.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data
  namespace: production

spec:
  accessModes:
    - ReadWriteOnce

  storageClassName: fast-ssd   # Must match available PV or StorageClass

  resources:
    requests:
      storage: 50Gi            # At least 50Gi

  # Optional: bind to a specific PV by label
  selector:
    matchLabels:
      type: ssd
      environment: production
```

```bash
# Check PVC status
kubectl get pvc -n production
# NAME            STATUS   VOLUME                CAPACITY   ACCESS MODES   STORAGECLASS
# postgres-data   Bound    pv-fast-ssd-100gi     100Gi      RWO            fast-ssd

# Describe to see binding details
kubectl describe pvc postgres-data
```

---

## Access Modes

| Mode | Short | Description |
|------|-------|-------------|
| `ReadWriteOnce` | RWO | Read-write by one node at a time |
| `ReadOnlyMany` | ROX | Read-only by many nodes |
| `ReadWriteMany` | RWX | Read-write by many nodes |
| `ReadWriteOncePod` | RWOP | Read-write by exactly one pod (k8s 1.22+) |

```
RWO  → Block storage (EBS, Azure Disk, GCE PD) — most common for databases
RWX  → File storage (NFS, EFS, Azure Files) — shared storage
ROX  → Shared read-only data
RWOP → Strictest, one pod only
```

> ⚠️ Access modes describe node-level capability, not automatic enforcement. Multiple pods on the SAME node with RWO is allowed.

---

## Reclaim Policies

| Policy | Behavior |
|--------|---------|
| `Retain` | PV kept, data intact. Admin must manually reclaim. |
| `Delete` | PV and underlying storage (EBS, GCE PD) deleted automatically |
| `Recycle` | (deprecated) Runs `rm -rf`, reuses PV |

```yaml
# Change reclaim policy
kubectl patch pv my-pv -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

**Best practices:**
- Use `Retain` for production databases — prevents accidental data loss
- Use `Delete` for ephemeral, auto-provisioned volumes
- Never use `Recycle` (deprecated)

---

## Static vs Dynamic Provisioning

### Static Provisioning

Admin pre-creates PVs. User creates PVC, k8s binds to matching PV.

```
Admin → kubectl apply pv.yaml
User  → kubectl apply pvc.yaml → k8s binds to matching PV
```

### Dynamic Provisioning (preferred)

PVs created automatically when a PVC is created, using a StorageClass.

```
User → kubectl apply pvc.yaml → StorageClass → Cloud API → PV created → Bound
```

```yaml
# PVC with dynamic provisioning (no pre-created PV needed)
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-storage
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp3   # Points to a StorageClass
  resources:
    requests:
      storage: 20Gi
```

---

## Using PVCs in Pods

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: postgres
spec:
  containers:
    - name: postgres
      image: postgres:16
      volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
          subPath: postgres    # Use subdirectory (avoids permissions issues)

  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: postgres-data   # Reference PVC by name
        readOnly: false
```

**subPath** prevents the PVC root from being mounted directly (important for postgres which requires an empty directory):

```
PVC root/
└── postgres/           ← subPath mounts here
    ├── PG_VERSION
    ├── base/
    └── global/
```

---

## Volume Expansion

Resize a PVC without downtime (if StorageClass supports it):

```bash
# Check if StorageClass supports expansion
kubectl get storageclass gp3 -o jsonpath='{.allowVolumeExpansion}'
# true

# Expand PVC (edit the storage request)
kubectl patch pvc postgres-data -p '{"spec":{"resources":{"requests":{"storage":"200Gi"}}}}'

# Watch expansion
kubectl get pvc postgres-data -w
```

```yaml
# StorageClass must have:
allowVolumeExpansion: true
```

> ℹ️ For block storage (EBS, GCE PD), expansion usually requires pod restart on some providers. File storage (EFS, NFS) can expand online.

---

## Troubleshooting

```bash
# PVC stuck in Pending
kubectl describe pvc my-pvc
# Look for: "no persistent volumes available for this claim"
# → No matching PV or StorageClass issue

# Check available PVs
kubectl get pv

# Check StorageClass
kubectl get storageclass

# Events
kubectl get events -n production --sort-by='.lastTimestamp'
```

---

## Next Steps

- [Storage Classes →](./storage-classes.md)
- [StatefulSets with PVCs →](../03-workloads/statefulsets.md)

---

*Back to [Main README](../README.md)*
