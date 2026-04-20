# Cluster Autoscaler

> **Cluster Autoscaler (CA)** automatically adjusts the **number of nodes** in a cluster. When pods can't be scheduled due to insufficient resources, CA adds nodes. When nodes are underutilized, CA removes them.

---

## 📖 Table of Contents

- [How It Works](#how-it-works)
- [Install on AWS EKS](#install-on-aws-eks)
- [Install on GKE](#install-on-gke)
- [Install on AKS](#install-on-aks)
- [Configuration](#configuration)
- [Node Groups & Labels](#node-groups--labels)
- [Troubleshooting](#troubleshooting)

---

## How It Works

```
Scale Up:
  Pod created → Unschedulable (Pending) → CA detects → Adds node → Pod scheduled

Scale Down:
  Node underutilized for 10min → CA checks if pods can move → Drains node → Removes node

Scale Up trigger:  Pod in Pending state due to insufficient resources
Scale Down trigger: Node CPU + Memory < 50% for 10 minutes (default)
```

**What CA does NOT scale:**
- DaemonSet pods (they run on every node regardless)
- Pods with local storage (hostPath, emptyDir can't move)
- Pods with PodDisruptionBudget violations

---

## Install on AWS EKS

### 1. IAM Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "autoscaling:DescribeAutoScalingGroups",
        "autoscaling:DescribeAutoScalingInstances",
        "autoscaling:DescribeLaunchConfigurations",
        "autoscaling:DescribeScalingActivities",
        "autoscaling:DescribeTags",
        "ec2:DescribeImages",
        "ec2:DescribeInstanceTypes",
        "ec2:DescribeLaunchTemplateVersions",
        "ec2:GetInstanceTypesFromInstanceRequirements",
        "eks:DescribeNodegroup",
        "autoscaling:SetDesiredCapacity",
        "autoscaling:TerminateInstanceInAutoScalingGroup"
      ],
      "Resource": "*"
    }
  ]
}
```

### 2. IRSA for Cluster Autoscaler

```bash
# Create IAM policy
aws iam create-policy \
  --policy-name ClusterAutoscalerPolicy \
  --policy-document file://cluster-autoscaler-policy.json

# Create IRSA service account
eksctl create iamserviceaccount \
  --cluster=my-cluster \
  --namespace=kube-system \
  --name=cluster-autoscaler \
  --attach-policy-arn=arn:aws:iam::123456789:policy/ClusterAutoscalerPolicy \
  --override-existing-serviceaccounts \
  --approve
```

### 3. Deploy Cluster Autoscaler

```bash
# Install via Helm
helm repo add autoscaler https://kubernetes.github.io/autoscaler
helm install cluster-autoscaler autoscaler/cluster-autoscaler \
  --namespace kube-system \
  --set autoDiscovery.clusterName=my-cluster \
  --set awsRegion=us-east-1 \
  --set rbac.serviceAccount.create=false \
  --set rbac.serviceAccount.name=cluster-autoscaler \
  --set extraArgs.balance-similar-node-groups=true \
  --set extraArgs.skip-nodes-with-system-pods=false \
  --set extraArgs.scale-down-delay-after-add=10m \
  --set extraArgs.scale-down-unneeded-time=10m
```

### 4. Tag your Auto Scaling Groups

```bash
# Required tags so CA discovers your ASGs
aws autoscaling create-or-update-tags \
  --tags \
    ResourceId=my-node-group-asg,ResourceType=auto-scaling-group,Key=k8s.io/cluster-autoscaler/enabled,Value=true,PropagateAtLaunch=true \
    ResourceId=my-node-group-asg,ResourceType=auto-scaling-group,Key=k8s.io/cluster-autoscaler/my-cluster,Value=owned,PropagateAtLaunch=true
```

---

## Install on GKE

GKE has native cluster autoscaling — no separate install needed:

```bash
# Enable at cluster creation
gcloud container clusters create my-cluster \
  --enable-autoscaling \
  --min-nodes=1 \
  --max-nodes=10 \
  --region us-central1

# Enable on existing cluster
gcloud container clusters update my-cluster \
  --enable-autoscaling \
  --min-nodes=1 \
  --max-nodes=10 \
  --region us-central1

# Per node pool
gcloud container node-pools update default-pool \
  --cluster=my-cluster \
  --enable-autoscaling \
  --min-nodes=2 \
  --max-nodes=20 \
  --region us-central1
```

---

## Install on AKS

```bash
# Enable at cluster creation
az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --enable-cluster-autoscaler \
  --min-count 1 \
  --max-count 10

# Enable on existing cluster
az aks update \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --enable-cluster-autoscaler \
  --min-count 1 \
  --max-count 10

# Per node pool
az aks nodepool update \
  --resource-group myResourceGroup \
  --cluster-name myAKSCluster \
  --name nodepool1 \
  --enable-cluster-autoscaler \
  --min-count 1 \
  --max-count 20
```

---

## Configuration

Key flags for tuning CA behavior:

```yaml
# cluster-autoscaler deployment args
extraArgs:
  # Scale down settings
  scale-down-enabled: "true"
  scale-down-delay-after-add: "10m"          # Wait after scale-up before scaling down
  scale-down-unneeded-time: "10m"            # How long a node must be unneeded before removal
  scale-down-utilization-threshold: "0.5"    # Below 50% utilization = candidate for removal

  # Scale up settings
  max-node-provision-time: "15m"             # Give up if node not ready in 15min
  scan-interval: "10s"                       # How often CA checks for changes

  # Safety
  skip-nodes-with-local-storage: "false"     # Allow removing nodes with emptyDir
  skip-nodes-with-system-pods: "false"       # Allow removing nodes with system pods
  balance-similar-node-groups: "true"        # Balance multiple ASGs of same type

  # Multi-AZ
  expander: "least-waste"                    # How to choose node group:
                                             # least-waste | random | most-pods | priority

  # Limits
  max-total-unready-percentage: "45"
  ok-total-unready-count: "3"
  max-nodes-total: "100"                     # Cluster-wide node limit
```

---

## Node Groups & Labels

Use node groups (ASGs) for different workload types:

```yaml
# General workloads ASG: t3.medium, 2-20 nodes
# GPU workloads ASG: g4dn.xlarge, 0-10 nodes
# Spot instances ASG: m5.xlarge spot, 0-50 nodes

# Force workloads onto specific node group
spec:
  nodeSelector:
    node-type: gpu
  tolerations:
    - key: nvidia.com/gpu
      operator: Exists
      effect: NoSchedule
```

```yaml
# PodDisruptionBudget — protect critical apps from CA drain
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
spec:
  minAvailable: 2       # Always keep 2 pods running during node drain
  # maxUnavailable: 1   # Or: allow at most 1 unavailable
  selector:
    matchLabels:
      app: my-app
```

### Prevent specific pods from being evicted

```yaml
# Annotation to prevent CA from removing this node
metadata:
  annotations:
    cluster-autoscaler.kubernetes.io/safe-to-evict: "false"
```

---

## Troubleshooting

```bash
# Check CA logs
kubectl logs -n kube-system -l app.kubernetes.io/name=cluster-autoscaler -f

# Check why a pod is pending
kubectl describe pod <pending-pod>
# Look for: "0/3 nodes are available: 3 Insufficient cpu"

# Check CA status
kubectl get configmap cluster-autoscaler-status -n kube-system -o yaml

# Check node annotations (CA sets these)
kubectl get node my-node -o jsonpath='{.metadata.annotations}'

# Common issues:
# 1. Pod stuck Pending: resource requests too high for any node type
# 2. Node not scaling down: PDB, system pods, or local storage blocking
# 3. CA not discovering ASG: missing/wrong tags
# 4. Slow scale-up: max-node-provision-time exceeded
```

---

## Karpenter (AWS Alternative)

Karpenter is AWS's next-gen node provisioner — faster and more flexible than Cluster Autoscaler:

```bash
helm repo add karpenter https://charts.karpenter.sh
helm install karpenter karpenter/karpenter \
  --namespace kube-system \
  --set settings.aws.clusterName=my-cluster \
  --set settings.aws.clusterEndpoint=$(aws eks describe-cluster --name my-cluster --query cluster.endpoint --output text)
```

```yaml
# Karpenter NodePool — provision any instance type that fits
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: default
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
        - key: node.kubernetes.io/instance-type
          operator: In
          values: ["m5.large", "m5.xlarge", "m5.2xlarge", "c5.large", "c5.xlarge"]
        - key: topology.kubernetes.io/zone
          operator: In
          values: ["us-east-1a", "us-east-1b", "us-east-1c"]
  limits:
    cpu: 1000
    memory: 1000Gi
  disruption:
    consolidationPolicy: WhenUnderutilized
    consolidateAfter: 1m
```

---

*Back to [Main README](../README.md)*
