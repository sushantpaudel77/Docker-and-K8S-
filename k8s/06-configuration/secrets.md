# Secrets

> **Secrets** store sensitive data like passwords, tokens, and certificates. They're similar to ConfigMaps but designed for confidential data.

---

## 📖 Table of Contents

- [Secret Types](#secret-types)
- [Creating Secrets](#creating-secrets)
- [Using Secrets](#using-secrets)
- [Security Considerations](#security-considerations)
- [External Secret Management](#external-secret-management)

---

## Secret Types

| Type | Use Case |
|------|---------|
| `Opaque` | Default. Arbitrary key-value data |
| `kubernetes.io/tls` | TLS certificate + private key |
| `kubernetes.io/dockerconfigjson` | Docker registry credentials |
| `kubernetes.io/service-account-token` | Service account token |
| `kubernetes.io/ssh-auth` | SSH authentication |
| `kubernetes.io/basic-auth` | Basic authentication credentials |

---

## Creating Secrets

### Opaque Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
  namespace: production
type: Opaque
# Values MUST be base64 encoded
data:
  username: cG9zdGdyZXM=      # echo -n 'postgres' | base64
  password: c3VwZXJzZWNyZXQ=  # echo -n 'supersecret' | base64
  host: cG9zdGdyZXMtc3Zj      # echo -n 'postgres-svc' | base64

# OR use stringData (plaintext, auto-encoded)
stringData:
  username: postgres            # k8s encodes this automatically
  password: supersecret
  database-url: "postgresql://postgres:supersecret@postgres:5432/mydb"
```

```bash
# Create from literal (recommended — no base64 needed)
kubectl create secret generic db-credentials \
  --from-literal=username=postgres \
  --from-literal=password=supersecret \
  -n production

# Create from file
kubectl create secret generic app-tls \
  --from-file=tls.crt=./cert.pem \
  --from-file=tls.key=./key.pem

# View (base64 encoded)
kubectl get secret db-credentials -o yaml

# Decode a value
kubectl get secret db-credentials \
  -o jsonpath='{.data.password}' | base64 -d
```

### TLS Secret

```bash
# From files
kubectl create secret tls my-tls-secret \
  --cert=tls.crt \
  --key=tls.key

# From cert-manager (automatic, recommended)
# See: ../04-networking/ingress.md
```

### Docker Registry Secret

```bash
# For pulling private images
kubectl create secret docker-registry my-registry-secret \
  --docker-server=ghcr.io \
  --docker-username=my-user \
  --docker-password=ghp_mytoken \
  --docker-email=me@example.com
```

```yaml
# Use in Pod spec
spec:
  imagePullSecrets:
    - name: my-registry-secret
  containers:
    - name: app
      image: ghcr.io/my-org/my-app:latest
```

---

## Using Secrets

### As Environment Variables

```yaml
containers:
  - name: app
    env:
      # Single key
      - name: DB_PASSWORD
        valueFrom:
          secretKeyRef:
            name: db-credentials
            key: password
            optional: false   # Pod fails to start if secret missing

      # All keys from secret
    envFrom:
      - secretRef:
          name: db-credentials
```

### As Volume (Files)

```yaml
volumes:
  - name: db-creds
    secret:
      secretName: db-credentials
      defaultMode: 0400   # Read-only by owner

containers:
  - name: app
    volumeMounts:
      - name: db-creds
        mountPath: /run/secrets/db
        readOnly: true

# Files created:
# /run/secrets/db/username
# /run/secrets/db/password
# /run/secrets/db/database-url
```

**Reading secret files in app code:**

```python
# Python example
with open('/run/secrets/db/password', 'r') as f:
    db_password = f.read().strip()
```

```go
// Go example
data, _ := os.ReadFile("/run/secrets/db/password")
dbPassword := strings.TrimSpace(string(data))
```

---

## Security Considerations

### Secrets are NOT encrypted by default

By default, k8s Secrets are base64-encoded (not encrypted) in etcd.

**Enable encryption at rest:**

```yaml
# /etc/kubernetes/encryption-config.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: <base64-encoded-32-byte-key>
      - identity: {}  # Fallback for unencrypted secrets
```

```bash
# Apply to kube-apiserver
# Add to /etc/kubernetes/manifests/kube-apiserver.yaml:
# --encryption-provider-config=/etc/kubernetes/encryption-config.yaml

# Encrypt existing secrets
kubectl get secrets -A -o json | kubectl replace -f -
```

### RBAC for Secrets

```yaml
# Restrict who can read secrets
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: secret-reader
  namespace: production
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get"]
    resourceNames: ["db-credentials"]  # Only specific secrets
```

---

## External Secret Management

For production, use external secret managers — not raw k8s Secrets:

### External Secrets Operator (recommended)

```bash
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets -n external-secrets --create-namespace
```

```yaml
# Pull secret from AWS Secrets Manager
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-credentials
  namespace: production
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: db-credentials   # k8s Secret created/updated
    creationPolicy: Owner
  data:
    - secretKey: password
      remoteRef:
        key: production/db-credentials
        property: password
```

### HashiCorp Vault

```yaml
# Vault Agent Injector — inject secrets as sidecar
annotations:
  vault.hashicorp.com/agent-inject: "true"
  vault.hashicorp.com/role: "my-app"
  vault.hashicorp.com/agent-inject-secret-db-creds: "secret/data/db/credentials"
  vault.hashicorp.com/agent-inject-template-db-creds: |
    {{- with secret "secret/data/db/credentials" -}}
    DB_PASSWORD={{ .Data.data.password }}
    {{- end -}}
```

---

## Immutable Secrets

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
immutable: true   # Cannot be updated, must delete + recreate
data:
  password: c3VwZXJzZWNyZXQ=
```

Benefits:
- Prevents accidental overwrites
- Better performance (no watches needed)
- Forces deliberate rotation process

---

*Back to [Main README](../README.md)*
