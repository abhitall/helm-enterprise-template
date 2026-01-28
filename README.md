# Enterprise Helm Chart Template for Mainframe Modernization

[![Helm](https://img.shields.io/badge/Helm-3.14%2B-blue)](https://helm.sh)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.26%2B-blue)](https://kubernetes.io)
[![OpenShift](https://img.shields.io/badge/OpenShift-4.14%2B-red)](https://www.openshift.com)
[![IBM Z](https://img.shields.io/badge/IBM%20Z-s390x-green)](https://www.ibm.com/z)
[![Istio](https://img.shields.io/badge/Istio-1.20%2B-blue)](https://istio.io)
[![Argo Rollouts](https://img.shields.io/badge/Argo%20Rollouts-1.6%2B-blue)](https://argoproj.github.io/argo-rollouts/)

🚀 **Deploy your modernized mainframe applications to Kubernetes and OpenShift in minutes!**

This enterprise-grade Helm chart template and reusable GitHub Action makes it easy to deploy containerized applications with advanced deployment strategies, service mesh integration, and production-ready configurations.

**Supports:**
- ✅ Kubernetes (any distribution)
- ✅ Red Hat OpenShift (4.14+)
- ✅ IBM Z and LinuxONE (s390x architecture)
- ✅ OpenShift on IBM Z (mainframe modernization)
- ✅ Multi-architecture deployments (amd64, arm64, s390x)

---

## 🎯 For Customers: Quick Start

Getting started is **simple**. You only need to do **two things**:

1. **Create a values file** in your repository
2. **Add our workflow** to your CI/CD pipeline

That's it! We handle all the complexity of Kubernetes deployments for you.

---

## 📋 Table of Contents

- [Quick Start (5 Minutes)](#-quick-start-5-minutes)
- [Platform Support](#-platform-support)
- [Usage Options](#-usage-options)
- [OpenShift Configuration](#-openshift-configuration)
- [IBM Z / Mainframe Deployment](#-ibm-z--mainframe-deployment)
- [Configuration](#-configuration)
- [Deployment Strategies](#-deployment-strategies)
- [Advanced Features](#-advanced-features)
- [Examples](#-examples)
- [Full Configuration Reference](#-full-configuration-reference)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)

---

## 🚀 Quick Start (5 Minutes)

### Step 1: Create Your Values File

Create a file called `values.yaml` in your repository:

```yaml
# values.yaml - Your application configuration
image:
  repository: ghcr.io/REPLACE_WITH_YOUR_ORG/your-app
  tag: latest

replicaCount: 2

containerPorts:
  - name: http
    port: 8080

resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi

livenessProbe:
  enabled: true
  httpGet:
    path: /health
    port: http

readinessProbe:
  enabled: true
  httpGet:
    path: /ready
    port: http

service:
  type: ClusterIP
  port: 80
```

### Step 2: Add the Deployment Workflow

Create `.github/workflows/deploy.yml` in your repository:

```yaml
name: Deploy

on:
  push:
    branches: [main, develop]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Deploy to Kubernetes
        uses: REPLACE_WITH_YOUR_ORG/REPLACE_WITH_REPO_NAME@v1
        with:
          environment: ${{ github.ref == 'refs/heads/main' && 'production' || 'development' }}
          values-file: ./values.yaml
          kubeconfig: ${{ secrets.KUBECONFIG }}
          release-name: my-app
          namespace: my-app
```

### Step 3: Add Your Kubeconfig Secret

1. Go to your repository → Settings → Secrets and Variables → Actions
2. Click "New repository secret"
3. Name: `KUBECONFIG`
4. Value: Your base64-encoded kubeconfig
   ```bash
   cat ~/.kube/config | base64 -w 0
   ```

### Step 4: Push and Deploy! 🎉

```bash
git add .
git commit -m "Add Kubernetes deployment"
git push
```

Your application will be deployed automatically!

---

## �️ Platform Support

This chart is designed to work on multiple platforms:

| Platform | Architecture | Status | Notes |
|----------|-------------|--------|-------|
| Kubernetes | amd64 | ✅ Supported | Any Kubernetes 1.26+ |
| Kubernetes | arm64 | ✅ Supported | Any Kubernetes 1.26+ |
| OpenShift | amd64 | ✅ Supported | OpenShift 4.14+ |
| OpenShift on IBM Z | s390x | ✅ Supported | OpenShift 4.14+ on IBM Z/LinuxONE |

### Security Compliance

This chart is designed to be compliant with **OpenShift's restricted-v2 Security Context Constraint (SCC)**, which is the most restrictive default SCC. This means:

- ✅ Runs as non-root user by default
- ✅ No privilege escalation allowed
- ✅ All capabilities dropped
- ✅ Seccomp profile set to RuntimeDefault
- ✅ Read-only root filesystem (optional)

---

## 🔴 OpenShift Configuration

### Using OpenShift Routes

OpenShift has its own native routing mechanism called **Routes**. To use Routes instead of Kubernetes Ingress:

```yaml
# In your values.yaml
route:
  enabled: true
  host: myapp.apps.cluster.example.com
  tls:
    enabled: true
    termination: edge  # edge, reencrypt, or passthrough
    insecureEdgeTerminationPolicy: Redirect
```

### Using the GitHub Action with OpenShift

```yaml
- uses: REPLACE_WITH_YOUR_ORG/REPLACE_WITH_REPO_NAME@v1
  with:
    environment: production
    values-file: ./values.yaml
    kubeconfig: ${{ secrets.KUBECONFIG }}
    platform: openshift
    enable-openshift-route: 'true'
```

### OpenShift Security Context

The chart automatically configures security contexts to be compatible with OpenShift's `restricted-v2` SCC:

```yaml
# These are the defaults in values.yaml
podSecurityContext:
  runAsNonRoot: true
  seccompProfile:
    type: RuntimeDefault

securityContext:
  allowPrivilegeEscalation: false
  runAsNonRoot: true
  readOnlyRootFilesystem: true
  capabilities:
    drop:
      - ALL
  seccompProfile:
    type: RuntimeDefault
```

---

## 🖥️ IBM Z / Mainframe Deployment

### Building Multi-Architecture Images

For deploying on IBM Z (s390x), your container images must be built for the s390x architecture. We recommend using multi-architecture (manifest list) images:

```dockerfile
# Build for multiple architectures
# Use buildx for multi-arch builds
docker buildx build --platform linux/amd64,linux/arm64,linux/s390x \
  -t ghcr.io/REPLACE_WITH_YOUR_ORG/myapp:v1.0.0 \
  --push .
```

### OpenShift on IBM Z Values Example

```yaml
# values-ibmz.yaml
image:
  repository: ghcr.io/REPLACE_WITH_YOUR_ORG/myapp
  tag: v1.0.0

# IBM Z specific node selector (if running mixed architecture cluster)
nodeSelector:
  kubernetes.io/arch: s390x

# Tolerations for IBM Z nodes (if applicable)
tolerations:
  - key: "architecture"
    operator: "Equal"
    value: "s390x"
    effect: "NoSchedule"

# Resource requests optimized for IBM Z
resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: 1000m
    memory: 1Gi
```

---

## �🔧 Usage Options

### Option 1: Composite Action (Simplest)

Use this in any workflow step:

```yaml
steps:
  - uses: REPLACE_WITH_YOUR_ORG/REPLACE_WITH_REPO_NAME@v1
    with:
      environment: production
      values-file: ./values.yaml
      kubeconfig: ${{ secrets.KUBECONFIG }}
```

### Option 2: Reusable Workflow (Full Featured)

Use this for complete CI/CD pipelines with build and deploy:

```yaml
jobs:
  deploy:
    uses: REPLACE_WITH_YOUR_ORG/REPLACE_WITH_REPO_NAME/.github/workflows/deploy-reusable.yml@v1
    with:
      environment: production
      values-file: ./helm/values.yaml
      release-name: my-app
      namespace: production
      deployment-strategy: blueGreen
    secrets:
      kubeconfig: ${{ secrets.KUBECONFIG }}
```

### Option 3: Direct Helm Install

For advanced users who want to use Helm directly:

```bash
# Pull and install the chart
helm install my-app oci://ghcr.io/REPLACE_WITH_YOUR_ORG/charts/enterprise-app-template \
  -f values.yaml \
  --namespace my-app \
  --create-namespace
```

---

## ⚙️ Action/Workflow Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `environment` | Yes | `development` | Target environment (development, staging, production) |
| `values-file` | Yes | `values.yaml` | Path to your values file |
| `kubeconfig` | Yes | - | Base64-encoded kubeconfig |
| `release-name` | No | `app` | Helm release name |
| `namespace` | No | `default` | Kubernetes namespace |
| `image-registry` | No | `ghcr.io` | Container registry |
| `image-repository` | No | - | Image repository |
| `image-tag` | No | `latest` | Image tag |
| `deployment-strategy` | No | `rolling` | Strategy: rolling, blueGreen, canary |
| `helm-timeout` | No | `10m` | Deployment timeout |
| `dry-run` | No | `false` | Perform dry-run only |
| `enable-istio` | No | `true` | Enable Istio features |
| `domain` | No | - | Domain for ingress |

---

## 🔄 Deployment Strategies

### Rolling Update (Default)

Standard Kubernetes rolling updates. Best for development and applications tolerant of brief inconsistencies.

```yaml
deployment-strategy: rolling
```

### Blue-Green Deployment

Zero-downtime deployments with instant rollback. Best for production and critical applications.

```yaml
deployment-strategy: blueGreen
```

**Requires:** Argo Rollouts installed in your cluster

### Canary Deployment

Gradual traffic shifting with analysis. Best for production and risk-averse deployments.

```yaml
deployment-strategy: canary
```

**Requires:** Argo Rollouts + Istio installed in your cluster

---

## 🌟 Advanced Features

### Multi-Environment Setup

```yaml
jobs:
  deploy-dev:
    uses: REPLACE_WITH_YOUR_ORG/REPLACE_WITH_REPO_NAME/.github/workflows/deploy-reusable.yml@v1
    with:
      environment: development
      values-file: ./helm/values.yaml
      extra-values-files: ./helm/values-dev.yaml
    secrets:
      kubeconfig: ${{ secrets.KUBECONFIG_DEV }}

  deploy-prod:
    needs: deploy-dev
    uses: REPLACE_WITH_YOUR_ORG/REPLACE_WITH_REPO_NAME/.github/workflows/deploy-reusable.yml@v1
    with:
      environment: production
      values-file: ./helm/values.yaml
      extra-values-files: ./helm/values-prod.yaml
    secrets:
      kubeconfig: ${{ secrets.KUBECONFIG_PROD }}
```

### Secrets Management

```yaml
secrets:
  kubeconfig: ${{ secrets.KUBECONFIG }}
  additional-secrets: |
    {
      "databaseUrl": "${{ secrets.DATABASE_URL }}",
      "apiKey": "${{ secrets.API_KEY }}"
    }
```

---

## 📁 Examples

Complete examples are available in the [examples/](examples/) directory:

| File | Description |
|------|-------------|
| [customer-values.yaml](examples/customer-values.yaml) | Minimal values file template |
| [values-development.yaml](examples/values-development.yaml) | Development environment overrides |
| [values-production.yaml](examples/values-production.yaml) | Production environment overrides |
| [simple-workflow.yml](examples/simple-workflow.yml) | Simple deployment workflow |
| [customer-workflow.yml](examples/customer-workflow.yml) | Full multi-environment workflow |

---

## 📖 Full Configuration Reference

### Values File Configuration

#### Minimal Configuration

```yaml
image:
  repository: your-registry/your-app
  tag: v1.0.0

containerPorts:
  - name: http
    port: 8080
```

#### Full Configuration Example

```yaml
# Application
image:
  repository: ghcr.io/your-org/your-app
  tag: v1.0.0
  pullPolicy: IfNotPresent

replicaCount: 3

# Container settings
containerPorts:
  - name: http
    port: 8080

resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi

# Health checks
livenessProbe:
  enabled: true
  httpGet:
    path: /health
    port: http
  initialDelaySeconds: 30

readinessProbe:
  enabled: true
  httpGet:
    path: /ready
    port: http
  initialDelaySeconds: 10

# Service
service:
  type: ClusterIP
  port: 80
  targetPort: http

# Autoscaling
autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80

# Deployment strategy
deploymentStrategy:
  type: rolling  # or blueGreen, canary
  rolling:
    maxSurge: 25%
    maxUnavailable: 25%

# Environment variables
env:
  - name: APP_ENV
    value: production
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef:
        name: app-secrets
        key: database-url

# Istio (optional)
istio:
  enabled: true
  virtualService:
    enabled: true
    timeout: 30s
    retries:
      attempts: 3
```

### Key Configuration Sections

| Section | Description |
|---------|-------------|
| `image` | Container image configuration |
| `deploymentStrategy` | Deployment type and strategy settings |
| `resources` | CPU/memory requests and limits |
| `livenessProbe` / `readinessProbe` | Health check configuration |
| `autoscaling` | HPA configuration |
| `service` | Kubernetes Service configuration |
| `istio` | Istio service mesh configuration |
| `networkPolicy` | Network policy rules |
| `podDisruptionBudget` | PDB settings |

---

## 🔍 Troubleshooting

### Common Issues

#### "Values file not found"

Ensure your values file path is correct relative to your repository root:

```yaml
values-file: ./helm/values.yaml  # ✅ Relative to repo root
values-file: /helm/values.yaml   # ❌ Don't use absolute paths
```

#### "Kubeconfig invalid"

Make sure your kubeconfig is properly base64-encoded:

```bash
# Encode properly (without line breaks)
cat ~/.kube/config | base64 -w 0
```

#### "Argo Rollouts not found"

For blue-green or canary deployments, install Argo Rollouts:

```bash
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
```

### Debug Mode

Enable verbose output for debugging:

```yaml
- uses: REPLACE_WITH_YOUR_ORG/REPLACE_WITH_REPO_NAME@v1
  with:
    dry-run: true  # Shows what would be deployed
```

---

## 📦 Prerequisites

| Component | Version | Required | Notes |
|-----------|---------|----------|-------|
| Kubernetes | 1.26+ | ✅ | Any managed Kubernetes works |
| OpenShift | 4.14+ | ⚪ | Alternative to standard Kubernetes |
| Helm | 3.14+ | ✅ | Installed automatically by action |
| Argo Rollouts | 1.6+ | ⚪ | Only for blue-green/canary |
| Istio | 1.20+ | ⚪ | Only for service mesh features |
| oc CLI | 4.14+ | ⚪ | Only for OpenShift deployments |

### Supported Architectures

| Architecture | Platform | Notes |
|-------------|----------|-------|
| amd64 (x86_64) | All | Standard server architecture |
| arm64 (aarch64) | All | ARM-based servers |
| s390x | OpenShift on IBM Z | IBM Z and LinuxONE mainframes |

---

## 🤝 Contributing

We welcome contributions! Please see our contributing guidelines for details.

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

Made with ❤️ for mainframe modernization teams
