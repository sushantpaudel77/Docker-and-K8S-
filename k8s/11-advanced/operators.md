# Kubernetes Operators

> An **Operator** is a controller that uses CRDs to manage complex stateful applications. It encodes operational knowledge — backups, failover, upgrades — into automated software.

---

## 📖 Table of Contents

- [Operator Pattern](#operator-pattern)
- [Operator Maturity Model](#operator-maturity-model)
- [Building an Operator with Operator SDK](#building-an-operator-with-operator-sdk)
- [Controller Reconcile Loop](#controller-reconcile-loop)
- [Popular Operators](#popular-operators)

---

## Operator Pattern

```
Operator = CRD + Custom Controller

User defines:        Controller watches:      Controller acts:
  Database CR    →   Database CR events   →   Creates/manages:
  (desired state)    Pod health events         - StatefulSet
                     PVC events                - Services
                     Backup schedule           - Secrets
                                              - PVCs
                                              - Runs backups
                                              - Handles failover
```

The controller loop:

```
Watch events (CRs, Pods, etc.)
       │
       ▼
Event triggers Reconcile()
       │
       ▼
Compare desired (spec) vs actual (cluster state)
       │
       ▼
Take actions to close the gap
       │
       ▼
Update .status field
       │
       └──────────► Repeat
```

---

## Operator Maturity Model

| Level | Capability |
|-------|-----------|
| 1 - Basic Install | Automated install via OLM |
| 2 - Seamless Upgrades | Patch and minor version upgrades |
| 3 - Full Lifecycle | App lifecycle, storage lifecycle |
| 4 - Deep Insights | Metrics, alerts, log processing, workload analysis |
| 5 - Auto Pilot | Horizontal/vertical scaling, auto config tuning, abnormality detection |

---

## Building an Operator with Operator SDK

### Setup

```bash
# Install operator-sdk
# macOS
brew install operator-sdk

# Linux
export ARCH=$(case $(uname -m) in x86_64) echo -n amd64 ;; aarch64) echo -n arm64 ;; *) echo -n $(uname -m) ;; esac)
export OS=$(uname | awk '{print tolower($0)}')
export OPERATOR_SDK_DL_URL=https://github.com/operator-framework/operator-sdk/releases/download/v1.34.1
curl -LO ${OPERATOR_SDK_DL_URL}/operator-sdk_${OS}_${ARCH}
chmod +x operator-sdk_${OS}_${ARCH} && sudo mv operator-sdk_${OS}_${ARCH} /usr/local/bin/operator-sdk

# Initialize project
mkdir database-operator && cd database-operator
operator-sdk init \
  --domain mycompany.com \
  --repo github.com/my-org/database-operator \
  --plugins go/v4

# Create API (CRD + Controller)
operator-sdk create api \
  --group db \
  --version v1 \
  --kind Database \
  --resource \
  --controller
```

### Project Structure

```
database-operator/
├── api/
│   └── v1/
│       ├── database_types.go     # CRD spec/status types
│       └── groupversion_info.go
├── config/
│   ├── crd/                      # Generated CRD YAML
│   ├── rbac/                     # Generated RBAC
│   └── manager/                  # Operator deployment
├── controllers/
│   └── database_controller.go    # Reconcile logic
├── main.go
└── Makefile
```

### Define Types (api/v1/database_types.go)

```go
package v1

import metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"

// DatabaseSpec defines the desired state
type DatabaseSpec struct {
    // +kubebuilder:validation:Enum=postgres;mysql;redis
    Engine string `json:"engine"`

    // +kubebuilder:validation:Pattern=`^\d+\.\d+$`
    Version string `json:"version"`

    Storage string `json:"storage"`

    // +kubebuilder:default=1
    // +kubebuilder:validation:Minimum=1
    // +kubebuilder:validation:Maximum=5
    Replicas int32 `json:"replicas,omitempty"`

    BackupEnabled bool `json:"backupEnabled,omitempty"`
}

// DatabaseStatus defines the observed state
type DatabaseStatus struct {
    // +kubebuilder:validation:Enum=Pending;Running;Failed
    Phase string `json:"phase,omitempty"`

    Endpoint      string `json:"endpoint,omitempty"`
    ReadyReplicas int32  `json:"readyReplicas,omitempty"`

    // Standard k8s conditions
    Conditions []metav1.Condition `json:"conditions,omitempty"`
}

// +kubebuilder:object:root=true
// +kubebuilder:subresource:status
// +kubebuilder:printcolumn:name="Engine",type=string,JSONPath=`.spec.engine`
// +kubebuilder:printcolumn:name="Phase",type=string,JSONPath=`.status.phase`
// +kubebuilder:printcolumn:name="Age",type=date,JSONPath=`.metadata.creationTimestamp`
type Database struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`
    Spec   DatabaseSpec   `json:"spec,omitempty"`
    Status DatabaseStatus `json:"status,omitempty"`
}

// +kubebuilder:object:root=true
type DatabaseList struct {
    metav1.TypeMeta `json:",inline"`
    metav1.ListMeta `json:"metadata,omitempty"`
    Items           []Database `json:"items"`
}

func init() {
    SchemeBuilder.Register(&Database{}, &DatabaseList{})
}
```

### Controller Reconcile Loop (controllers/database_controller.go)

```go
package controllers

import (
    "context"
    "fmt"

    appsv1 "k8s.io/api/apps/v1"
    corev1 "k8s.io/api/core/v1"
    "k8s.io/apimachinery/pkg/api/errors"
    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
    "k8s.io/apimachinery/pkg/runtime"
    ctrl "sigs.k8s.io/controller-runtime"
    "sigs.k8s.io/controller-runtime/pkg/client"
    "sigs.k8s.io/controller-runtime/pkg/log"

    dbv1 "github.com/my-org/database-operator/api/v1"
)

type DatabaseReconciler struct {
    client.Client
    Scheme *runtime.Scheme
}

// +kubebuilder:rbac:groups=db.mycompany.com,resources=databases,verbs=get;list;watch;create;update;patch;delete
// +kubebuilder:rbac:groups=db.mycompany.com,resources=databases/status,verbs=get;update;patch
// +kubebuilder:rbac:groups=apps,resources=statefulsets,verbs=get;list;watch;create;update;patch;delete
// +kubebuilder:rbac:groups=core,resources=services,verbs=get;list;watch;create;update;patch;delete

func (r *DatabaseReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    log := log.FromContext(ctx)

    // 1. Fetch the Database resource
    db := &dbv1.Database{}
    if err := r.Get(ctx, req.NamespacedName, db); err != nil {
        if errors.IsNotFound(err) {
            // Object deleted — nothing to do
            return ctrl.Result{}, nil
        }
        return ctrl.Result{}, err
    }

    // 2. Check if StatefulSet exists
    sts := &appsv1.StatefulSet{}
    err := r.Get(ctx, req.NamespacedName, sts)
    if errors.IsNotFound(err) {
        // 3. Create StatefulSet
        log.Info("Creating StatefulSet", "name", db.Name)
        newSts := r.buildStatefulSet(db)
        if err := ctrl.SetControllerReference(db, newSts, r.Scheme); err != nil {
            return ctrl.Result{}, err
        }
        if err := r.Create(ctx, newSts); err != nil {
            return ctrl.Result{}, err
        }
    } else if err != nil {
        return ctrl.Result{}, err
    } else {
        // 4. Update StatefulSet if needed
        if *sts.Spec.Replicas != db.Spec.Replicas {
            sts.Spec.Replicas = &db.Spec.Replicas
            if err := r.Update(ctx, sts); err != nil {
                return ctrl.Result{}, err
            }
        }
    }

    // 5. Update status
    db.Status.Phase = "Running"
    db.Status.ReadyReplicas = sts.Status.ReadyReplicas
    db.Status.Endpoint = fmt.Sprintf("%s.%s.svc.cluster.local:5432", db.Name, db.Namespace)
    if err := r.Status().Update(ctx, db); err != nil {
        return ctrl.Result{}, err
    }

    // 6. Requeue after 30s (periodic reconciliation)
    return ctrl.Result{RequeueAfter: 30 * time.Second}, nil
}

func (r *DatabaseReconciler) buildStatefulSet(db *dbv1.Database) *appsv1.StatefulSet {
    replicas := db.Spec.Replicas
    image := fmt.Sprintf("%s:%s", db.Spec.Engine, db.Spec.Version)

    return &appsv1.StatefulSet{
        ObjectMeta: metav1.ObjectMeta{
            Name:      db.Name,
            Namespace: db.Namespace,
        },
        Spec: appsv1.StatefulSetSpec{
            Replicas:    &replicas,
            ServiceName: db.Name,
            Selector: &metav1.LabelSelector{
                MatchLabels: map[string]string{"db": db.Name},
            },
            Template: corev1.PodTemplateSpec{
                ObjectMeta: metav1.ObjectMeta{
                    Labels: map[string]string{"db": db.Name},
                },
                Spec: corev1.PodSpec{
                    Containers: []corev1.Container{
                        {
                            Name:  "database",
                            Image: image,
                        },
                    },
                },
            },
        },
    }
}

func (r *DatabaseReconciler) SetupWithManager(mgr ctrl.Manager) error {
    return ctrl.NewControllerManagedBy(mgr).
        For(&dbv1.Database{}).
        Owns(&appsv1.StatefulSet{}).  // Watch owned StatefulSets
        Owns(&corev1.Service{}).
        Complete(r)
}
```

### Build and Deploy

```bash
# Generate CRD manifests
make generate
make manifests

# Run locally (against current kubeconfig)
make run

# Build and push image
make docker-build docker-push IMG=my-registry/database-operator:v0.1.0

# Deploy to cluster
make deploy IMG=my-registry/database-operator:v0.1.0

# Install CRDs only
make install
```

---

## Popular Operators

| Operator | Use Case | Link |
|----------|---------|------|
| **Prometheus Operator** | Prometheus/AlertManager management | prometheus-operator/prometheus-operator |
| **ArgoCD** | GitOps CD | argoproj/argo-cd |
| **cert-manager** | TLS certificate management | cert-manager/cert-manager |
| **External Secrets Operator** | External secret sync | external-secrets/external-secrets |
| **Strimzi** | Apache Kafka on k8s | strimzi/strimzi-kafka-operator |
| **CloudNativePG** | PostgreSQL | cloudnative-pg/cloudnative-pg |
| **Rook-Ceph** | Distributed storage | rook/rook |
| **Tekton** | CI/CD pipelines | tektoncd/pipeline |
| **Crossplane** | Cloud infrastructure as CRDs | crossplane/crossplane |
| **KEDA** | Event-driven autoscaling | kedacore/keda |

---

## Next Steps

- [Cluster Autoscaler →](./cluster-autoscaler.md)
- [CRDs →](./custom-resources-crds.md)
- [HPA & VPA →](./hpa-vpa.md)

---

*Back to [Main README](../README.md)*
