# Pod Security

> Restrict what pods can do at the OS level using **SecurityContext** and **Pod Security Admission (PSA)**.

---

## 📖 Table of Contents

- [SecurityContext](#securitycontext)
- [Pod Security Admission](#pod-security-admission)
- [Security Best Practices](#security-best-practices)

---

## SecurityContext

Apply security settings at Pod or container level.

```yaml
spec:
  # Pod-level security (applies to all containers)
  securityContext:
    runAsNonRoot: true        # Reject root containers
    runAsUser: 1000           # UID to run as
    runAsGroup: 3000          # GID to run as
    fsGroup: 2000             # Group for volume ownership
    fsGroupChangePolicy: OnRootMismatch  # Only change if needed (faster)
    seccompProfile:
      type: RuntimeDefault    # Enable seccomp filtering
    supplementalGroups: [4000]

  containers:
    - name: app
      image: my-app:1.0

      # Container-level security (overrides pod-level for this container)
      securityContext:
        allowPrivilegeEscalation: false  # Prevent sudo / setuid
        readOnlyRootFilesystem: true     # Immutable container filesystem
        runAsNonRoot: true
        runAsUser: 1000
        capabilities:
          drop: ["ALL"]          # Drop all Linux capabilities
          add: ["NET_BIND_SERVICE"]  # Add back only what's needed

      # Required when readOnlyRootFilesystem: true
      volumeMounts:
        - name: tmp
          mountPath: /tmp
        - name: cache
          mountPath: /var/cache/app

  volumes:
    - name: tmp
      emptyDir: {}
    - name: cache
      emptyDir: {}
```

### Linux Capabilities

```yaml
capabilities:
  drop:
    - ALL              # Drop everything first
  add:
    - NET_BIND_SERVICE  # Bind ports < 1024 (e.g., port 80 without root)
    - CHOWN            # Change file ownership
    - DAC_OVERRIDE     # Override file permission checks
    - SETUID           # Change process UID
    - SETGID           # Change process GID
```

> **Rule**: Drop ALL capabilities, add back only what your app needs.

---

## Pod Security Admission

**PSA** (replaces PodSecurityPolicies in k8s 1.25+) enforces security standards at the namespace level.

### Security Levels

| Level | Restrictions |
|-------|-------------|
| `privileged` | Unrestricted (avoid in production) |
| `baseline` | Minimal restrictions, prevents known escalations |
| `restricted` | Heavily restricted, security best practices |

### Modes

| Mode | Action |
|------|--------|
| `enforce` | Reject violating pods |
| `audit` | Allow but log to audit log |
| `warn` | Allow but warn in kubectl output |

### Enable PSA on Namespace

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    # Enforce restricted — reject non-compliant pods
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest

    # Warn for baseline violations
    pod-security.kubernetes.io/warn: baseline
    pod-security.kubernetes.io/warn-version: latest

    # Audit for all non-privileged
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/audit-version: latest
```

```bash
# Apply to existing namespace
kubectl label namespace production \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest

# Test: dry-run a pod against PSA
kubectl apply --dry-run=server -f pod.yaml -n production
```

### Compliant Pod for "restricted" level

```yaml
# This pod satisfies restricted PSA
apiVersion: v1
kind: Pod
metadata:
  name: restricted-pod
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: my-app:1.0
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        runAsNonRoot: true
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: tmp
      emptyDir: {}
```

---

## Security Best Practices

```yaml
# Hardened pod template
spec:
  automountServiceAccountToken: false  # Unless needed
  hostNetwork: false                   # Don't use host network
  hostPID: false                       # Don't share host PID namespace
  hostIPC: false                       # Don't share host IPC
  securityContext:
    runAsNonRoot: true
    runAsUser: 10000
    runAsGroup: 10000
    fsGroup: 10000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: my-app:1.0@sha256:abc123  # Pin image with digest
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      resources:                       # Always set resources
        requests:
          cpu: "100m"
          memory: "128Mi"
        limits:
          cpu: "500m"
          memory: "256Mi"
```

**Security checklist:**
- [ ] `runAsNonRoot: true`
- [ ] `allowPrivilegeEscalation: false`
- [ ] `readOnlyRootFilesystem: true`
- [ ] `capabilities.drop: [ALL]`
- [ ] `seccompProfile: RuntimeDefault`
- [ ] `automountServiceAccountToken: false` (if not needed)
- [ ] `hostNetwork/hostPID/hostIPC: false`
- [ ] Resource limits set
- [ ] Image pinned to digest

---

*Back to [Main README](../README.md)*
