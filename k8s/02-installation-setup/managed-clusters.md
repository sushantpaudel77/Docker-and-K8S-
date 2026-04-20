# Managed Kubernetes Clusters

> EKS, GKE, and AKS handle the control plane for you. Focus on workloads, not infrastructure.

---

## 📖 Table of Contents

- [Comparison](#comparison)
- [Amazon EKS](#amazon-eks)
- [Google GKE](#google-gke)
- [Azure AKS](#azure-aks)
- [Multi-Cloud Tips](#multi-cloud-tips)

---

## Comparison

| Feature | EKS (AWS) | GKE (Google) | AKS (Azure) |
|---------|-----------|--------------|-------------|
| Control plane cost | ~$0.10/hr | Free (Standard) / $0.10/hr (Enterprise) | Free |
| Managed node upgrades | Yes | Yes (Autopilot) | Yes |
| Autopilot/Serverless nodes | Fargate | Autopilot | Virtual Nodes |
| Best for | AWS-heavy shops | Pure k8s experience | Microsoft/Azure shops |
| RBAC with cloud IAM | IAM Roles | Workload Identity | AAD Pod Identity |
| Ingress | ALB Controller | GCE Ingress | AGIC |

---

## Amazon EKS

### Setup with eksctl (recommended)

```bash
# Install eksctl
curl --silent --location \
  "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" \
  | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin

# Create cluster (simplest)
eksctl create cluster \
  --name my-cluster \
  --region us-east-1 \
  --nodegroup-name workers \
  --node-type t3.medium \
  --nodes 3 \
  --nodes-min 2 \
  --nodes-max 5 \
  --managed

# Configure kubectl
aws eks update-kubeconfig --region us-east-1 --name my-cluster
```

### EKS Cluster Config File

```yaml
# cluster.yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: production
  region: us-east-1
  version: "1.30"

availabilityZones: ["us-east-1a", "us-east-1b", "us-east-1c"]

managedNodeGroups:
  - name: general
    instanceType: m5.xlarge
    minSize: 2
    maxSize: 10
    desiredCapacity: 3
    volumeSize: 100
    ssh:
      allow: false
    labels:
      role: general
    tags:
      Environment: production

  - name: spot-workers
    instanceTypes: ["m5.xlarge", "m5a.xlarge", "m4.xlarge"]
    spot: true
    minSize: 0
    maxSize: 20
    labels:
      role: spot

addons:
  - name: vpc-cni
    version: latest
  - name: coredns
    version: latest
  - name: kube-proxy
    version: latest
  - name: aws-ebs-csi-driver
    version: latest

iam:
  withOIDC: true  # Required for IAM Roles for Service Accounts (IRSA)
```

```bash
# Apply config
eksctl create cluster -f cluster.yaml
```

### IAM Roles for Service Accounts (IRSA)

```bash
# Create IAM policy
aws iam create-policy \
  --policy-name S3ReadPolicy \
  --policy-document file://s3-policy.json

# Create service account with IAM role
eksctl create iamserviceaccount \
  --name my-app-sa \
  --namespace production \
  --cluster my-cluster \
  --attach-policy-arn arn:aws:iam::123456789:policy/S3ReadPolicy \
  --approve
```

```yaml
# Use the service account in your Pod
spec:
  serviceAccountName: my-app-sa
  # Pod can now access S3 without static credentials
```

---

## Google GKE

### Setup

```bash
# Install gcloud CLI
# https://cloud.google.com/sdk/docs/install

# Authenticate
gcloud auth login
gcloud config set project my-project-id

# Create standard cluster
gcloud container clusters create my-cluster \
  --region us-central1 \
  --num-nodes 3 \
  --machine-type e2-standard-4 \
  --enable-autoscaling \
  --min-nodes 1 \
  --max-nodes 10

# Configure kubectl
gcloud container clusters get-credentials my-cluster --region us-central1
```

### GKE Autopilot (Fully Managed Nodes)

```bash
# Create Autopilot cluster — Google manages nodes entirely
gcloud container clusters create-auto autopilot-cluster \
  --region us-central1

# Just deploy workloads — GKE handles node provisioning automatically
kubectl apply -f deployment.yaml
```

### Workload Identity (recommended IAM approach)

```bash
# Enable Workload Identity
gcloud container clusters update my-cluster \
  --region us-central1 \
  --workload-pool=my-project.svc.id.goog

# Create Google Service Account
gcloud iam service-accounts create my-app-gsa

# Grant permissions
gcloud projects add-iam-policy-binding my-project \
  --member="serviceAccount:my-app-gsa@my-project.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"

# Link to Kubernetes Service Account
gcloud iam service-accounts add-iam-policy-binding \
  my-app-gsa@my-project.iam.gserviceaccount.com \
  --role roles/iam.workloadIdentityUser \
  --member "serviceAccount:my-project.svc.id.goog[default/my-ksa]"
```

```yaml
# Kubernetes Service Account with annotation
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-ksa
  annotations:
    iam.gke.io/gcp-service-account: my-app-gsa@my-project.iam.gserviceaccount.com
```

---

## Azure AKS

### Setup

```bash
# Install Azure CLI
# https://docs.microsoft.com/en-us/cli/azure/install-azure-cli

# Login
az login
az account set --subscription "My Subscription"

# Create resource group
az group create --name myResourceGroup --location eastus

# Create AKS cluster
az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --node-count 3 \
  --node-vm-size Standard_D4s_v3 \
  --enable-cluster-autoscaler \
  --min-count 1 \
  --max-count 10 \
  --generate-ssh-keys \
  --enable-managed-identity \
  --network-plugin azure

# Configure kubectl
az aks get-credentials --resource-group myResourceGroup --name myAKSCluster
```

### AKS with AAD Integration

```bash
az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --enable-aad \
  --enable-azure-rbac \
  --node-count 3
```

### Node Pools

```bash
# Add a spot node pool
az aks nodepool add \
  --resource-group myResourceGroup \
  --cluster-name myAKSCluster \
  --name spotnodes \
  --priority Spot \
  --eviction-policy Delete \
  --spot-max-price -1 \
  --node-count 3 \
  --node-vm-size Standard_D4s_v3

# Add GPU node pool
az aks nodepool add \
  --resource-group myResourceGroup \
  --cluster-name myAKSCluster \
  --name gpupool \
  --node-count 1 \
  --node-vm-size Standard_NC6s_v3
```

---

## Multi-Cloud Tips

### Managing multiple clusters with contexts

```bash
# List all contexts
kubectl config get-contexts

# Switch context
kubectl config use-context my-eks-cluster
kubectl config use-context gke_project_region_cluster

# Shorthand with kubectx (install: brew install kubectx)
kubectx          # list contexts
kubectx eks      # switch to eks context
kubectx -        # switch back to previous

# Set namespace shorthand with kubens
kubens production
```

### Cluster-agnostic manifests

```yaml
# Use node selectors for cloud-specific scheduling
nodeSelector:
  kubernetes.io/os: linux
  node.kubernetes.io/instance-type: t3.medium   # AWS
  # cloud.google.com/gke-nodepool: general       # GKE
  # agentpool: general                           # AKS
```

---

## Next Steps

- [Pods & Workloads →](../03-workloads/pods.md)
- [Ingress Setup →](../04-networking/ingress.md)
- [RBAC →](../07-security/rbac.md)

---

*Back to [Main README](../README.md)*
