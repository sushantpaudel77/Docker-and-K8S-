# GitHub Actions — Deploy to Kubernetes

> Automate building, testing, and deploying containerized applications to Kubernetes using GitHub Actions.

---

## Build & Push + Deploy Workflow

```yaml
# .github/workflows/deploy.yaml
name: Build and Deploy

on:
  push:
    branches: [main]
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

    outputs:
      image-tag: ${{ steps.meta.outputs.tags }}
      image-digest: ${{ steps.build.outputs.digest }}

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix={{branch}}-
            type=ref,event=branch
            type=semver,pattern={{version}}
            type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}

      - name: Build and push
        id: build
        uses: docker/build-push-action@v5
        with:
          context: .
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          platforms: linux/amd64,linux/arm64

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    if: github.ref == 'refs/heads/main'

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Update kubeconfig for EKS
        run: |
          aws eks update-kubeconfig \
            --region us-east-1 \
            --name my-staging-cluster

      - name: Deploy to staging
        run: |
          IMAGE_TAG="${{ needs.build.outputs.image-tag }}"
          
          # Update image in deployment
          kubectl set image deployment/my-app \
            app=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:main-${{ github.sha }} \
            -n staging
          
          # Wait for rollout
          kubectl rollout status deployment/my-app -n staging --timeout=300s

      - name: Run smoke tests
        run: |
          # Wait for service to be ready
          kubectl wait --for=condition=available deployment/my-app \
            -n staging --timeout=120s
          
          # Run tests
          STAGING_URL=$(kubectl get svc my-app -n staging \
            -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
          curl -f http://$STAGING_URL/health

  deploy-production:
    needs: [build, deploy-staging]
    runs-on: ubuntu-latest
    environment: production     # Requires manual approval in GitHub
    if: github.ref == 'refs/heads/main'

    steps:
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID_PROD }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY_PROD }}
          aws-region: us-east-1

      - name: Update kubeconfig for EKS
        run: |
          aws eks update-kubeconfig \
            --region us-east-1 \
            --name my-production-cluster

      - name: Deploy to production
        run: |
          kubectl set image deployment/my-app \
            app=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:main-${{ github.sha }} \
            -n production
          
          kubectl rollout status deployment/my-app -n production --timeout=600s

      - name: Tag release
        uses: softprops/action-gh-release@v1
        with:
          tag_name: ${{ github.sha }}
          name: Production ${{ github.sha }}
```

---

## Helm Deploy Workflow

```yaml
# .github/workflows/helm-deploy.yaml
name: Helm Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Helm
        uses: azure/setup-helm@v3
        with:
          version: '3.13.0'

      - name: Configure kubectl
        uses: azure/k8s-set-context@v3
        with:
          method: kubeconfig
          kubeconfig: ${{ secrets.KUBECONFIG }}

      - name: Deploy with Helm
        run: |
          helm upgrade --install my-app ./charts/my-app \
            --namespace production \
            --create-namespace \
            --values charts/my-app/values.yaml \
            --values charts/my-app/values-production.yaml \
            --set image.tag=${{ github.sha }} \
            --set image.repository=ghcr.io/${{ github.repository }} \
            --atomic \
            --timeout 10m \
            --wait
```

---

# Jenkins Pipeline for Kubernetes

---

## Declarative Jenkinsfile

```groovy
// Jenkinsfile
pipeline {
    agent {
        kubernetes {
            yaml '''
                apiVersion: v1
                kind: Pod
                spec:
                  containers:
                  - name: docker
                    image: docker:24-dind
                    securityContext:
                      privileged: true
                  - name: kubectl
                    image: bitnami/kubectl:latest
                    command: [sleep, infinity]
                  - name: helm
                    image: alpine/helm:3.13.0
                    command: [sleep, infinity]
            '''
        }
    }

    environment {
        REGISTRY = 'ghcr.io'
        IMAGE = "${REGISTRY}/my-org/my-app"
        KUBECONFIG = credentials('kubeconfig-production')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh 'docker build --target test -t my-app:test .'
                sh 'docker run --rm my-app:test npm test'
            }
        }

        stage('Build & Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'ghcr-credentials',
                    usernameVariable: 'REGISTRY_USER',
                    passwordVariable: 'REGISTRY_PASS'
                )]) {
                    sh '''
                        docker login ${REGISTRY} -u ${REGISTRY_USER} -p ${REGISTRY_PASS}
                        docker build -t ${IMAGE}:${BUILD_NUMBER} -t ${IMAGE}:latest .
                        docker push ${IMAGE}:${BUILD_NUMBER}
                        docker push ${IMAGE}:latest
                    '''
                }
            }
        }

        stage('Deploy Staging') {
            steps {
                container('helm') {
                    sh """
                        helm upgrade --install my-app ./charts/my-app \
                          --namespace staging \
                          --create-namespace \
                          --set image.tag=${BUILD_NUMBER} \
                          --wait --timeout 5m
                    """
                }
            }
        }

        stage('Integration Tests') {
            steps {
                container('kubectl') {
                    sh '''
                        # Wait for deployment
                        kubectl rollout status deployment/my-app -n staging
                        
                        # Run tests
                        kubectl run test-pod --image=my-app:test \
                          --restart=Never --rm \
                          -n staging \
                          -- npm run integration-test
                    '''
                }
            }
        }

        stage('Deploy Production') {
            when {
                branch 'main'
            }
            input {
                message 'Deploy to production?'
                ok 'Deploy'
            }
            steps {
                container('helm') {
                    sh """
                        helm upgrade --install my-app ./charts/my-app \
                          --namespace production \
                          --create-namespace \
                          -f charts/my-app/values-production.yaml \
                          --set image.tag=${BUILD_NUMBER} \
                          --atomic --timeout 10m
                    """
                }
            }
        }
    }

    post {
        failure {
            slackSend(
                channel: '#deployments',
                color: 'danger',
                message: "Deploy FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
            )
        }
        success {
            slackSend(
                channel: '#deployments',
                color: 'good',
                message: "Deploy SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
            )
        }
    }
}
```

---

*Back to [Main README](../README.md)*
