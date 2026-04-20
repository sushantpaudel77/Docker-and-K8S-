# 14 — CI/CD Integration

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=github-actions&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat&logo=gitlab&logoColor=white)
![Level](https://img.shields.io/badge/Level-Advanced-red)

> Automate building, testing, scanning, and deploying Docker images. Complete pipelines for GitHub Actions, GitLab CI, and Jenkins.

---

## 📋 Table of Contents

- [CI/CD Docker Pipeline Overview](#cicd-docker-pipeline-overview)
- [GitHub Actions](#github-actions)
- [GitLab CI/CD](#gitlab-cicd)
- [Jenkins](#jenkins)
- [Caching Strategies](#caching-strategies)
- [Multi-Platform Builds](#multi-platform-builds)
- [Image Tagging Strategies](#image-tagging-strategies)
- [Security Scanning in CI](#security-scanning-in-ci)

---

## CI/CD Docker Pipeline Overview

```
Code Push / PR
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│                     CI/CD Pipeline                          │
│                                                             │
│  1. Lint & Test     2. Build Image    3. Scan Image        │
│  ─────────────      ──────────────    ────────────         │
│  Unit tests         docker build      Trivy CVE scan       │
│  Lint code          Multi-platform    Config lint          │
│  Type check         Cache layers      SBOM generation      │
│                                                             │
│  4. Push Image      5. Deploy          6. Notify           │
│  ─────────────      ──────────         ────────            │
│  Tag with SHA       Dev/Staging        Slack/Teams         │
│  Tag with version   Production         Email               │
│  Push to registry   Rollback?          Status check        │
└─────────────────────────────────────────────────────────────┘
```

---

## GitHub Actions

### Complete Docker Build & Push Pipeline

```yaml
# .github/workflows/docker.yml
name: Docker Build & Push

on:
  push:
    branches: [main, develop]
    tags: ['v*.*.*']
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      security-events: write  # For Trivy SARIF upload

    outputs:
      image-digest: ${{ steps.build.outputs.digest }}

    steps:
      # 1. Checkout
      - name: Checkout
        uses: actions/checkout@v4

      # 2. Set up Docker Buildx (for multi-platform + cache)
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      # 3. Login to registry
      - name: Login to GitHub Container Registry
        if: github.event_name != 'pull_request'
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      # 4. Extract metadata for tags and labels
      - name: Extract Docker metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix=sha-,format=short
            type=raw,value=latest,enable={{is_default_branch}}

      # 5. Build and push
      - name: Build and push
        id: build
        uses: docker/build-push-action@v5
        with:
          context: .
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          platforms: linux/amd64,linux/arm64
          cache-from: type=gha
          cache-to: type=gha,mode=max
          build-args: |
            BUILD_DATE=${{ github.event.head_commit.timestamp }}
            GIT_COMMIT=${{ github.sha }}

      # 6. Scan with Trivy
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:sha-${{ github.sha }}
          format: sarif
          output: trivy-results.sarif
          severity: CRITICAL,HIGH
          exit-code: '1'  # Fail pipeline on critical CVEs

      # 7. Upload Trivy results to GitHub Security tab
      - name: Upload Trivy scan results
        uses: github/codeql-action/upload-sarif@v2
        if: always()
        with:
          sarif_file: trivy-results.sarif

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    if: github.ref == 'refs/heads/develop'

    steps:
      - name: Deploy to staging
        run: |
          # SSH deploy / kubectl apply / docker stack deploy
          echo "Deploying ${{ needs.build.outputs.image-digest }} to staging"

  deploy-production:
    needs: build
    runs-on: ubuntu-latest
    environment: production
    if: startsWith(github.ref, 'refs/tags/v')

    steps:
      - name: Deploy to production
        run: |
          echo "Deploying ${{ needs.build.outputs.image-digest }} to production"
```

### Run Tests in Docker

```yaml
# .github/workflows/test.yml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run tests in Docker
        run: |
          docker build --target test -t myapp:test .
          docker run --rm myapp:test

      # Or with docker compose
      - name: Test with docker compose
        run: |
          docker compose -f docker-compose.test.yml up \
            --build \
            --abort-on-container-exit \
            --exit-code-from tests
          docker compose -f docker-compose.test.yml down -v
```

### Docker Compose Test File

```yaml
# docker-compose.test.yml
version: "3.9"

services:
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_PASSWORD: test
      POSTGRES_DB: testdb
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 5

  tests:
    build:
      context: .
      target: test
    environment:
      DB_HOST: db
      DB_NAME: testdb
      DB_PASSWORD: test
    depends_on:
      db:
        condition: service_healthy
    command: npm test
```

---

## GitLab CI/CD

```yaml
# .gitlab-ci.yml
variables:
  DOCKER_BUILDKIT: "1"
  IMAGE: $CI_REGISTRY_IMAGE
  TAG: $CI_COMMIT_SHA

stages:
  - test
  - build
  - scan
  - deploy

# ── Test ───────────────────────────────────────────────────
test:
  stage: test
  image: docker:24
  services:
    - docker:24-dind
  variables:
    DOCKER_HOST: tcp://docker:2376
    DOCKER_TLS_CERTDIR: "/certs"
  before_script:
    - docker info
  script:
    - docker build --target test -t myapp:test .
    - docker run --rm myapp:test npm test

# ── Build ──────────────────────────────────────────────────
build:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  variables:
    DOCKER_HOST: tcp://docker:2376
    DOCKER_TLS_CERTDIR: "/certs"
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
  script:
    - |
      docker buildx build \
        --platform linux/amd64,linux/arm64 \
        --cache-from type=registry,ref=$IMAGE:cache \
        --cache-to type=registry,ref=$IMAGE:cache,mode=max \
        --tag $IMAGE:$TAG \
        --tag $IMAGE:$CI_COMMIT_REF_SLUG \
        --push \
        --build-arg BUILD_DATE=$(date -u +%Y-%m-%dT%H:%M:%SZ) \
        --build-arg GIT_COMMIT=$CI_COMMIT_SHA \
        .
  only:
    - main
    - tags
    - merge_requests

# ── Security Scan ──────────────────────────────────────────
trivy-scan:
  stage: scan
  image: aquasec/trivy:latest
  script:
    - trivy image --exit-code 0 --severity HIGH $IMAGE:$TAG
    - trivy image --exit-code 1 --severity CRITICAL $IMAGE:$TAG
  allow_failure: false
  only:
    - main
    - tags

container_scanning:
  stage: scan
  image: registry.gitlab.com/security-products/container-scanning:6
  variables:
    GIT_STRATEGY: fetch
    CI_APPLICATION_REPOSITORY: $IMAGE
    CI_APPLICATION_TAG: $TAG
  artifacts:
    reports:
      container_scanning: gl-container-scanning-report.json
  only:
    - main

# ── Deploy ─────────────────────────────────────────────────
deploy-staging:
  stage: deploy
  environment:
    name: staging
    url: https://staging.myapp.com
  script:
    - echo "Deploy $IMAGE:$TAG to staging"
    - ssh deploy@staging "docker pull $IMAGE:$TAG && docker service update --image $IMAGE:$TAG myapp_api"
  only:
    - main

deploy-production:
  stage: deploy
  environment:
    name: production
    url: https://myapp.com
  when: manual   # Require manual approval
  script:
    - echo "Deploy $IMAGE:$TAG to production"
  only:
    - tags
```

---

## Jenkins

### Declarative Jenkinsfile

```groovy
// Jenkinsfile
pipeline {
    agent any

    environment {
        REGISTRY     = 'myregistry.io'
        IMAGE        = "${REGISTRY}/myorg/myapp"
        CREDENTIALS  = 'registry-credentials'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh '''
                    docker build --target test -t myapp:test .
                    docker run --rm myapp:test npm test
                '''
            }
        }

        stage('Build') {
            steps {
                script {
                    def tag = env.BUILD_NUMBER
                    def gitSha = sh(returnStdout: true, script: 'git rev-parse --short HEAD').trim()

                    docker.withRegistry("https://${REGISTRY}", CREDENTIALS) {
                        def image = docker.build("${IMAGE}:${tag}", "--build-arg GIT_COMMIT=${gitSha} .")
                        image.push()
                        image.push('latest')
                    }
                }
            }
        }

        stage('Security Scan') {
            steps {
                sh """
                    docker run --rm \
                        -v /var/run/docker.sock:/var/run/docker.sock \
                        aquasec/trivy image \
                        --exit-code 1 \
                        --severity CRITICAL \
                        ${IMAGE}:${BUILD_NUMBER}
                """
            }
        }

        stage('Deploy Staging') {
            when {
                branch 'main'
            }
            steps {
                sshagent(['deploy-key']) {
                    sh """
                        ssh deploy@staging.myapp.com \
                            "docker pull ${IMAGE}:${BUILD_NUMBER} && \
                             docker service update --image ${IMAGE}:${BUILD_NUMBER} app_api"
                    """
                }
            }
        }

        stage('Deploy Production') {
            when {
                tag pattern: 'v\\d+\\.\\d+\\.\\d+', comparator: 'REGEXP'
            }
            input {
                message 'Deploy to production?'
                ok 'Deploy'
            }
            steps {
                sh "echo Deploying ${IMAGE}:${TAG_NAME} to production"
            }
        }
    }

    post {
        always {
            sh 'docker system prune -f'
        }
        success {
            slackSend color: 'good', message: "✅ Build ${BUILD_NUMBER} deployed!"
        }
        failure {
            slackSend color: 'danger', message: "❌ Build ${BUILD_NUMBER} failed!"
        }
    }
}
```

---

## Caching Strategies

### GitHub Actions — GHA Cache

```yaml
- name: Build with layer caching
  uses: docker/build-push-action@v5
  with:
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

### Registry Cache

```yaml
- name: Build with registry cache
  uses: docker/build-push-action@v5
  with:
    cache-from: type=registry,ref=${{ env.REGISTRY }}/${{ env.IMAGE }}:buildcache
    cache-to: type=registry,ref=${{ env.REGISTRY }}/${{ env.IMAGE }}:buildcache,mode=max
```

### Local Cache in CI

```bash
# Pull cache layer, build, push cache back
docker pull myregistry.io/myapp:cache || true
docker build \
  --cache-from myregistry.io/myapp:cache \
  --tag myregistry.io/myapp:$CI_COMMIT_SHA \
  --tag myregistry.io/myapp:cache \
  .
docker push myregistry.io/myapp:cache
```

---

## Multi-Platform Builds

```yaml
- name: Set up QEMU (for ARM emulation)
  uses: docker/setup-qemu-action@v3

- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3

- name: Build multi-platform image
  uses: docker/build-push-action@v5
  with:
    platforms: linux/amd64,linux/arm64,linux/arm/v7
    push: true
    tags: myapp:latest
```

---

## Image Tagging Strategies

| Event | Tag Applied | Example |
|-------|------------|---------|
| Any commit | Git SHA | `myapp:a1b2c3d` |
| Branch push | Branch name | `myapp:develop` |
| Default branch | `latest` | `myapp:latest` |
| Tag `v1.2.3` | Full semver | `myapp:1.2.3` |
| Tag `v1.2.3` | Minor | `myapp:1.2` |
| Tag `v1.2.3` | Major | `myapp:1` |

```yaml
# docker/metadata-action handles all this automatically
- uses: docker/metadata-action@v5
  with:
    tags: |
      type=sha
      type=ref,event=branch
      type=ref,event=pr
      type=semver,pattern={{version}}
      type=semver,pattern={{major}}.{{minor}}
      type=raw,value=latest,enable={{is_default_branch}}
```

---

## Security Scanning in CI

```yaml
# Trivy in GitHub Actions
- name: Scan image
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: myapp:${{ github.sha }}
    format: table        # table, json, sarif, template
    severity: CRITICAL,HIGH
    exit-code: '1'       # Fail on critical/high
    ignore-unfixed: true # Skip vulns with no fix yet

# Upload to GitHub Security Advisory
- name: Upload SARIF
  uses: github/codeql-action/upload-sarif@v2
  with:
    sarif_file: trivy-results.sarif
```

---

## 🔑 Key Takeaways

> - Use **docker/build-push-action** for GitHub Actions — handles everything
> - Always **cache build layers** in CI to save time and cost
> - **Scan images** with Trivy before pushing — fail the pipeline on critical CVEs
> - Use **Git SHA** as the image tag for traceability in production
> - Use **semver tags** for release deployments
> - Require **manual approval** for production deployments
> - Multi-platform builds (`linux/amd64,linux/arm64`) with QEMU + Buildx

---

[← 13 Monitoring & Logging](../13-monitoring-logging/README.md) | [15 Best Practices →](../15-best-practices/README.md)

---

*[← Back to Main Index](../README.md)*
