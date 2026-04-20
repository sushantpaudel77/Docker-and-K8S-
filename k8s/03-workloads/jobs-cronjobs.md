# Jobs & CronJobs

> **Jobs** run a task to completion. **CronJobs** schedule Jobs on a recurring basis. Perfect for batch processing, database migrations, backups, and reports.

---

## Jobs

### Job Anatomy

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
  namespace: production

spec:
  completions: 1         # How many successful pods needed
  parallelism: 1         # How many pods to run in parallel
  backoffLimit: 4        # Retry count before marking as failed
  activeDeadlineSeconds: 600  # Kill job after 10 minutes

  # Automatic cleanup after completion
  ttlSecondsAfterFinished: 3600  # Delete job 1 hour after completion

  template:
    metadata:
      labels:
        job: db-migration
    spec:
      restartPolicy: OnFailure  # Never | OnFailure (not Always)

      containers:
        - name: migrate
          image: my-app:2.0
          command: ["./migrate", "--direction=up"]
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: url
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
```

### Parallel Jobs

```yaml
# Process 10 items, 3 at a time
spec:
  completions: 10    # Need 10 successful completions
  parallelism: 3     # Run 3 pods at a time

# Fixed completion count with work queue
spec:
  completions: 5
  parallelism: 5     # All 5 in parallel
  completionMode: Indexed  # Each pod gets an index (JOB_COMPLETION_INDEX env var)
```

```bash
# Commands
kubectl apply -f job.yaml
kubectl get jobs
kubectl describe job db-migration
kubectl logs job/db-migration          # Logs from job pods
kubectl wait --for=condition=complete job/db-migration --timeout=300s
kubectl delete job db-migration
```

---

## CronJobs

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup-job
  namespace: production

spec:
  schedule: "0 2 * * *"          # Daily at 2:00 AM UTC
  timeZone: "America/New_York"   # Timezone (k8s 1.27+)

  concurrencyPolicy: Forbid      # Allow | Forbid | Replace
  successfulJobsHistoryLimit: 3  # Keep last 3 successful jobs
  failedJobsHistoryLimit: 1      # Keep last 1 failed job

  startingDeadlineSeconds: 300   # Miss window by >5min → skip this run

  jobTemplate:
    spec:
      backoffLimit: 2
      activeDeadlineSeconds: 3600
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: backup
              image: my-backup-tool:1.0
              command: ["/scripts/backup.sh"]
              env:
                - name: S3_BUCKET
                  value: "my-backups-bucket"
              resources:
                requests:
                  cpu: "200m"
                  memory: "256Mi"
```

### Cron Schedule Reference

```
┌─────────── minute (0-59)
│ ┌───────── hour (0-23)
│ │ ┌─────── day of month (1-31)
│ │ │ ┌───── month (1-12)
│ │ │ │ ┌─── day of week (0-6, Sunday=0)
│ │ │ │ │
* * * * *

Examples:
"*/15 * * * *"     → Every 15 minutes
"0 * * * *"        → Every hour
"0 9 * * 1-5"      → Weekdays at 9 AM
"0 0 1 * *"        → 1st of every month
"0 0 * * 0"        → Every Sunday at midnight
"@daily"           → Alias for "0 0 * * *"
"@weekly"          → Alias for "0 0 * * 0"
"@hourly"          → Alias for "0 * * * *"
```

### ConcurrencyPolicy

| Policy | Behavior |
|--------|---------|
| `Allow` | Multiple jobs can run simultaneously |
| `Forbid` | Skip new run if previous is still running |
| `Replace` | Cancel running job, start new one |

```bash
# Commands
kubectl get cronjob
kubectl describe cronjob backup-job
kubectl get jobs --watch    # Watch triggered jobs

# Manually trigger a CronJob
kubectl create job manual-backup --from=cronjob/backup-job

# Suspend CronJob (pause scheduling)
kubectl patch cronjob backup-job -p '{"spec":{"suspend":true}}'

# Resume
kubectl patch cronjob backup-job -p '{"spec":{"suspend":false}}'
```

---

*Back to [Main README](../README.md)*
