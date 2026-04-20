# Jenkins on Kubernetes

> Run Jenkins as a Kubernetes-native CI/CD tool, using dynamic pod-based agents.

---

## Install Jenkins on Kubernetes

```bash
helm repo add jenkins https://charts.jenkins.io
helm repo update

helm install jenkins jenkins/jenkins \
  --namespace jenkins \
  --create-namespace \
  --set controller.serviceType=LoadBalancer \
  --set controller.resources.requests.cpu=500m \
  --set controller.resources.requests.memory=1Gi \
  --set controller.resources.limits.cpu=2 \
  --set controller.resources.limits.memory=4Gi \
  --set persistence.enabled=true \
  --set persistence.size=20Gi

# Get admin password
kubectl exec --namespace jenkins -it svc/jenkins \
  -c jenkins -- /bin/cat /run/secrets/additional/chart-admin-password
```

---

## Kubernetes Plugin Configuration

Jenkins dynamically creates pod agents for each build:

```yaml
# jenkins-values.yaml
controller:
  installPlugins:
    - kubernetes:latest
    - workflow-aggregator:latest
    - git:latest
    - configuration-as-code:latest
    - slack:latest

  JCasC:
    configScripts:
      k8s-cloud: |
        jenkins:
          clouds:
            - kubernetes:
                name: kubernetes
                serverUrl: https://kubernetes.default.svc
                namespace: jenkins
                jenkinsTunnel: jenkins-agent:50000
                jenkinsUrl: http://jenkins:8080
                maxRequestsPerHost: 32
                podLabels:
                  - key: app
                    value: jenkins-agent
                templates:
                  - name: default
                    namespace: jenkins
                    containers:
                      - name: jnlp
                        image: jenkins/inbound-agent:latest
                        resourceRequestCpu: 100m
                        resourceRequestMemory: 256Mi
                        resourceLimitCpu: 500m
                        resourceLimitMemory: 512Mi
```

---

## Jenkins RBAC

```yaml
# Give Jenkins access to deploy
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: jenkins-deployer
rules:
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets", "statefulsets"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  - apiGroups: [""]
    resources: ["pods", "services", "configmaps", "namespaces"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: jenkins-deployer-binding
subjects:
  - kind: ServiceAccount
    name: jenkins
    namespace: jenkins
roleRef:
  kind: ClusterRole
  name: jenkins-deployer
  apiGroup: rbac.authorization.k8s.io
```

---

## See also

- [GitHub Actions →](./github-actions.md) — Full pipeline examples with Helm
- [GitOps with ArgoCD →](./gitops-argocd.md) — Pull-based deployments

---

*Back to [Main README](../README.md)*
