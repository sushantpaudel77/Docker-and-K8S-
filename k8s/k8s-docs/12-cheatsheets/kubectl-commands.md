# kubectl Commands Cheatsheet

> Every kubectl command you'll ever need. Bookmark this.

![kubectl](https://img.shields.io/badge/kubectl-v1.30+-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

---

## ⚡ Context & Config

```bash
# View and switch contexts
kubectl config get-contexts                          # List all contexts
kubectl config current-context                       # Show current context
kubectl config use-context <context-name>            # Switch context
kubectl config delete-context <context-name>         # Delete context

# With kubectx (faster)
kubectx                    # List contexts
kubectx <context-name>     # Switch
kubectx -                  # Switch to previous

# Set default namespace
kubectl config set-context --current --namespace=production

# With kubens (faster)
kubens production

# View kubeconfig
kubectl config view
kubectl config view --minify                         # Current context only
cat ~/.kube/config

# Merge multiple kubeconfigs
KUBECONFIG=~/.kube/config:~/.kube/other-config kubectl config view --merge --flatten > ~/.kube/merged

# Cluster info
kubectl cluster-info
kubectl cluster-info dump                            # Full cluster debug info
kubectl version --client
kubectl api-resources                                # All resource types
kubectl api-versions                                 # All API versions
kubectl explain pod.spec.containers                  # Docs for any field
kubectl explain deployment.spec.strategy
```

---

## 📦 Get Resources

```bash
# Basic get
kubectl get pods
kubectl get pods -n production                       # Specific namespace
kubectl get pods -A                                  # All namespaces
kubectl get pods -o wide                             # Extra columns (node, IP)
kubectl get pods -o yaml                             # Full YAML
kubectl get pods -o json                             # JSON
kubectl get pods -o name                             # Names only
kubectl get pods --show-labels                       # Show labels
kubectl get pods --sort-by=.metadata.creationTimestamp  # Sort by time
kubectl get pods --sort-by='.status.containerStatuses[0].restartCount'  # Sort by restarts

# Watch for changes
kubectl get pods -w
kubectl get pods -w --no-headers

# Custom output columns
kubectl get pods -o custom-columns=\
NAME:.metadata.name,\
STATUS:.status.phase,\
NODE:.spec.nodeName,\
IP:.status.podIP

# JSONPath
kubectl get pod my-pod -o jsonpath='{.spec.nodeName}'
kubectl get pod my-pod -o jsonpath='{.status.containerStatuses[0].restartCount}'
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="ExternalIP")].address}'

# Filter by label
kubectl get pods -l app=nginx
kubectl get pods -l app=nginx,env=production
kubectl get pods -l 'env in (production, staging)'
kubectl get pods -l 'env notin (development)'

# All resource types at once
kubectl get all -n production
kubectl get all -A

# Specific resources
kubectl get pods,services,deployments -n production
```

---

## 🔍 Describe & Inspect

```bash
kubectl describe pod my-pod
kubectl describe deployment my-deployment -n production
kubectl describe node my-node
kubectl describe service my-service
kubectl describe ingress my-ingress

# Get events
kubectl get events -n production
kubectl get events -n production --sort-by='.lastTimestamp'
kubectl get events -n production --field-selector reason=BackOff

# Get specific fields
kubectl get pod my-pod -o jsonpath='{.spec.containers[*].image}'
kubectl get deployment my-deploy -o jsonpath='{.spec.replicas}'
kubectl get svc my-svc -o jsonpath='{.spec.clusterIP}'
kubectl get node my-node -o jsonpath='{.status.capacity}'
```

---

## 📝 Create, Apply & Delete

```bash
# Apply (create or update)
kubectl apply -f manifest.yaml
kubectl apply -f ./directory/                        # All YAMLs in directory
kubectl apply -f https://example.com/manifest.yaml  # From URL
kubectl apply -k ./kustomize/                        # Kustomize directory

# Diff before applying
kubectl diff -f manifest.yaml

# Create (fails if exists)
kubectl create -f manifest.yaml
kubectl create namespace staging
kubectl create configmap my-config --from-literal=key=value
kubectl create secret generic my-secret --from-literal=password=secret
kubectl create serviceaccount my-sa

# Delete
kubectl delete -f manifest.yaml
kubectl delete pod my-pod
kubectl delete pods -l app=nginx                     # By label
kubectl delete pods --all -n staging                 # All pods in namespace
kubectl delete namespace staging                     # Delete namespace (and all contents)

# Force delete (use carefully)
kubectl delete pod my-pod --grace-period=0 --force

# Dry run
kubectl apply -f manifest.yaml --dry-run=client      # Client-side validation
kubectl apply -f manifest.yaml --dry-run=server      # Server-side validation
```

---

## ✏️ Edit & Patch

```bash
# Interactive edit
kubectl edit deployment my-deployment
kubectl edit configmap my-config
KUBE_EDITOR="code --wait" kubectl edit pod my-pod   # Use VS Code

# Patch (non-interactive)
# Merge patch
kubectl patch deployment my-deployment -p '{"spec":{"replicas":5}}'
kubectl patch svc my-svc -p '{"spec":{"type":"LoadBalancer"}}'

# JSON patch
kubectl patch deployment my-deployment --type='json' \
  -p='[{"op": "replace", "path": "/spec/replicas", "value":3}]'

# Strategic merge patch
kubectl patch deployment my-deployment --type='strategic' \
  -p='{"spec":{"template":{"spec":{"containers":[{"name":"app","image":"nginx:1.25"}]}}}}'

# Scale
kubectl scale deployment my-deployment --replicas=10
kubectl scale statefulset my-sts --replicas=3
kubectl scale deployment my-deployment --current-replicas=2 --replicas=5  # Conditional

# Set image
kubectl set image deployment/my-deployment app=nginx:1.25
kubectl set image deployment/my-deployment app=nginx:1.25 --record

# Set resources
kubectl set resources deployment my-deployment \
  -c=app \
  --limits=cpu=500m,memory=512Mi \
  --requests=cpu=100m,memory=128Mi

# Set environment variable
kubectl set env deployment/my-deployment LOG_LEVEL=debug
kubectl set env deployment/my-deployment LOG_LEVEL-         # Remove env var
```

---

## 🔄 Rollouts

```bash
# Status
kubectl rollout status deployment/my-deployment
kubectl rollout status daemonset/my-ds -w

# History
kubectl rollout history deployment/my-deployment
kubectl rollout history deployment/my-deployment --revision=3

# Rollback
kubectl rollout undo deployment/my-deployment
kubectl rollout undo deployment/my-deployment --to-revision=2

# Pause/resume
kubectl rollout pause deployment/my-deployment
kubectl rollout resume deployment/my-deployment

# Restart (rolling restart, no image change)
kubectl rollout restart deployment/my-deployment
kubectl rollout restart daemonset/my-ds
kubectl rollout restart statefulset/my-sts
```

---

## 🖥️ Exec & Port-Forward

```bash
# Execute commands
kubectl exec my-pod -- ls /app
kubectl exec my-pod -- env
kubectl exec my-pod -c sidecar -- cat /var/log/app.log   # Specific container

# Interactive shell
kubectl exec -it my-pod -- /bin/bash
kubectl exec -it my-pod -- /bin/sh                       # If no bash

# Port forward
kubectl port-forward pod/my-pod 8080:8080
kubectl port-forward svc/my-service 8080:80
kubectl port-forward deployment/my-deployment 8080:8080
kubectl port-forward -n monitoring svc/grafana 3000:80 &  # Background

# Copy files
kubectl cp my-pod:/app/logs/error.log ./error.log
kubectl cp ./config.yaml my-pod:/etc/config.yaml
kubectl cp my-pod:/app/data ./data -c init-container       # Specific container
```

---

## 📋 Logs

```bash
# Basic logs
kubectl logs my-pod
kubectl logs my-pod -c container-name                    # Multi-container pod
kubectl logs my-pod --previous                           # Previous container (after crash)
kubectl logs my-pod --all-containers                     # All containers

# Streaming
kubectl logs my-pod -f
kubectl logs my-pod -f --tail=50

# Time filtering
kubectl logs my-pod --since=1h
kubectl logs my-pod --since-time='2024-01-15T10:00:00Z'

# Multiple pods by label
kubectl logs -l app=nginx -f --max-log-requests=10

# Save logs to file
kubectl logs my-pod > my-pod.log
kubectl logs my-pod --previous > crash.log
```

---

## 🔐 Auth & RBAC

```bash
# Check permissions
kubectl auth can-i --list                                # All your permissions
kubectl auth can-i --list -n production
kubectl auth can-i get pods
kubectl auth can-i create deployments -n production

# Check permissions as another user
kubectl auth can-i get secrets --as=jane@example.com -n production
kubectl auth can-i create pods \
  --as=system:serviceaccount:production:my-sa

# View RBAC
kubectl get roles,rolebindings -n production
kubectl get clusterroles,clusterrolebindings
kubectl describe clusterrole cluster-admin
kubectl describe rolebinding my-binding -n production

# Impersonate
kubectl get pods --as=jane@example.com
kubectl get pods --as=system:serviceaccount:default:my-sa
```

---

## 🏥 Node Management

```bash
# Node info
kubectl get nodes
kubectl get nodes -o wide
kubectl describe node my-node
kubectl top nodes                                        # CPU/memory usage

# Cordon (prevent new pods)
kubectl cordon my-node                                   # Mark unschedulable
kubectl uncordon my-node                                 # Mark schedulable

# Drain (safely evict pods)
kubectl drain my-node \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --grace-period=60

# Label nodes
kubectl label node my-node node-type=gpu
kubectl label node my-node node-type-                    # Remove label

# Taint nodes
kubectl taint node my-node dedicated=gpu:NoSchedule
kubectl taint node my-node dedicated-                    # Remove taint
```

---

## 🔧 Debugging

```bash
# Run debug pod
kubectl run debug --image=busybox:1.36 --rm -it --restart=Never -- sh
kubectl run debug --image=nicolaka/netshoot --rm -it --restart=Never -- bash
kubectl run debug --image=curlimages/curl --rm -it --restart=Never \
  -- curl http://my-service:8080/health

# Debug a specific node
kubectl debug node/my-node -it --image=ubuntu

# Copy a pod with extra tools
kubectl debug my-pod --copy-to=debug-pod --image=ubuntu -it -- bash

# Ephemeral debug containers (k8s 1.23+)
kubectl debug -it my-pod --image=busybox --target=app-container

# Check resource usage
kubectl top pods -n production
kubectl top pods -n production --sort-by=cpu
kubectl top pods -n production --sort-by=memory
kubectl top nodes

# Check pending pods
kubectl get pods -A --field-selector=status.phase=Pending

# Check failed pods
kubectl get pods -A --field-selector=status.phase=Failed

# Check pods with high restart count
kubectl get pods -A --sort-by='.status.containerStatuses[0].restartCount'
```

---

## 💡 Power User Tips

```bash
# Watch specific field change
kubectl get deployment my-app -o jsonpath='{.spec.replicas}' -w

# Delete all evicted pods
kubectl get pods -A | grep Evicted | \
  awk '{print $2 " -n " $1}' | xargs kubectl delete pod

# Get all images running in cluster
kubectl get pods -A -o jsonpath='{.items[*].spec.containers[*].image}' | \
  tr -s ' ' '\n' | sort -u

# Find all pods on a specific node
kubectl get pods -A -o wide --field-selector=spec.nodeName=my-node

# Export resource without cluster-specific fields
kubectl get deployment my-deploy -o yaml | \
  kubectl neat > clean-deploy.yaml    # requires kubectl-neat plugin

# Aliases (add to ~/.bashrc or ~/.zshrc)
alias k='kubectl'
alias kgp='kubectl get pods'
alias kgpa='kubectl get pods -A'
alias kgd='kubectl get deployments'
alias kgs='kubectl get services'
alias kgn='kubectl get nodes'
alias kaf='kubectl apply -f'
alias kdel='kubectl delete'
alias klog='kubectl logs'
alias kexec='kubectl exec -it'
alias kctx='kubectx'
alias kns='kubens'

# Useful tools to install
# kubectx/kubens: context and namespace switching
# brew install kubectx

# k9s: terminal UI for Kubernetes
# brew install derailed/k9s/k9s

# kubectl-neat: clean kubectl output
# kubectl krew install neat

# kubectl-who-can: show who has RBAC access
# kubectl krew install who-can

# stern: multi-pod log tailing
# brew install stern
```

---

*Back to [Main README](../README.md)*
