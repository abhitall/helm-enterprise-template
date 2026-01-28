# Customer Examples

This directory contains example files that customers can copy to their repositories to get started quickly with the Enterprise Helm Chart for Mainframe Modernization.

## Quick Start

### 1. Copy Required Files

Copy these files to your repository:

```bash
# Create helm directory in your repo
mkdir -p helm

# Copy the base values file
cp customer-values.yaml helm/values.yaml

# (Optional) Copy environment-specific overrides
cp values-development.yaml helm/values-development.yaml
cp values-production.yaml helm/values-production.yaml

# Create workflows directory
mkdir -p .github/workflows

# Copy the deployment workflow (choose one):
# Option A: Simple workflow (recommended for getting started)
cp simple-workflow.yml .github/workflows/deploy.yml

# Option B: Full multi-environment workflow
cp customer-workflow.yml .github/workflows/deploy.yml
```

### 2. Update Organization References

**⚠️ IMPORTANT:** After copying the files, you need to update the organization references:

In the workflow files, replace `your-org` with the actual organization hosting the chart:
- `REPLACE_WITH_YOUR_ORG/REPLACE_WITH_REPO_NAME` → The GitHub action repository
- `ghcr.io/your-org/charts/enterprise-app` → The OCI chart registry

### 3. Configure Your Application

Edit `helm/values.yaml` with your application settings:

```yaml
image:
  repository: ghcr.io/your-org/your-app
  tag: latest

containerPorts:
  - name: http
    port: 8080

resources:
  requests:
    cpu: 100m
    memory: 256Mi
```

### 4. Add Repository Secrets

Add the following secrets to your GitHub repository:

| Secret Name | Description |
|-------------|-------------|
| `KUBECONFIG` | Base64-encoded kubeconfig for your cluster |
| `KUBECONFIG_DEV` | (Optional) Dev cluster kubeconfig |
| `KUBECONFIG_STAGING` | (Optional) Staging cluster kubeconfig |
| `KUBECONFIG_PROD` | (Optional) Production cluster kubeconfig |

To create a base64-encoded kubeconfig:
```bash
cat ~/.kube/config | base64 -w 0
```

### 5. Push and Deploy

```bash
git add .
git commit -m "Add deployment configuration"
git push
```

Your application will be deployed automatically when you push to the configured branches.

## File Descriptions

| File | Description |
|------|-------------|
| `customer-values.yaml` | Minimal values file with all essential settings |
| `values-development.yaml` | Development environment overrides |
| `values-production.yaml` | Production environment overrides |
| `simple-workflow.yml` | Simple deployment workflow using composite action |
| `customer-workflow.yml` | Full multi-environment workflow using reusable workflow |

## Deployment Strategies

### Rolling Update (Default)
Best for: Development environments, applications that can handle brief inconsistencies

```yaml
deploymentStrategy:
  type: rolling
```

### Blue-Green
Best for: Production environments, zero-downtime deployments with instant rollback

```yaml
deploymentStrategy:
  type: blueGreen
```

Requires: Argo Rollouts installed in your cluster

### Canary
Best for: Production environments, gradual rollouts with traffic shifting

```yaml
deploymentStrategy:
  type: canary
```

Requires: Argo Rollouts and Istio installed in your cluster

## Need Help?

- See the [main README](../README.md) for full documentation
- Check the [templates](../templates/) directory for Kubernetes resource definitions
- Review environment-specific values files: [values-dev.yaml](../values-dev.yaml), [values-staging.yaml](../values-staging.yaml), [values-production.yaml](../values-production.yaml)

