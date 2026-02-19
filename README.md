# Azure Managed App + Container Offer

This repository contains two Azure Marketplace offers based on the [Azure Voting App Redis](https://github.com/Azure-Samples/azure-voting-app-redis) sample application.

## Offers

### [`container-offer/`](container-offer/) — Azure Container Offer

A **Kubernetes Application** offer that installs the voting app Helm chart onto an existing AKS cluster via the `Microsoft.KubernetesConfiguration/extensions` API. The ARM template contains only the extension resource.

### [`managed-app-offer/`](managed-app-offer/) — Azure Managed Application

A **Managed Application** offer that deploys the complete infrastructure stack:

- AKS cluster with Azure CNI networking
- Azure Cache for Redis (TLS-only, private endpoint)
- Virtual Network with AKS and private endpoint subnets
- Private DNS zone for Redis private link
- User-assigned Managed Identity
- The voting app Container Offer extension

## Quick Start — Test the Infrastructure

```bash
# Deploy infrastructure (AKS + Redis + VNet + Identity)
RESOURCE_GROUP="rg-voting-app-test"
LOCATION="centralus"
DEPLOYMENT_NAME="voting-app-$(date +%Y%m%d%H%M%S)"
WITH_EXTENSION=false
AKS_NAME=aks-voting-test
./managed-app-offer/scripts/deploy.sh

# After deployment, get AKS credentials
az aks get-credentials -g $RESOURCE_GROUP -n $AKS_NAME
```

### Build and Push the Container Image

Create an ACR, build the voting app image, and attach the ACR to AKS so it can pull images:

```bash
# Create an Azure Container Registry
ACR_NAME="acrvotingtest${RANDOM}"
az acr create -g $RESOURCE_GROUP -n $ACR_NAME --sku Basic

# Build the image using ACR Tasks (no local Docker needed)
az acr build \
  -r $ACR_NAME \
  -t azure-vote-front:v1 \
  container-offer/app/

# Attach ACR to AKS so the cluster can pull images
az aks update -g $RESOURCE_GROUP -n $AKS_NAME --attach-acr $ACR_NAME
```

### Install the Voting App via Helm

```bash
# Get Redis credentials
REDIS_HOST=$(az redis show -n redis-voting-test -g $RESOURCE_GROUP --query hostName -o tsv)
REDIS_KEY=$(az redis list-keys -n redis-voting-test -g $RESOURCE_GROUP --query primaryKey -o tsv)

# Install using your ACR image
helm install azure-vote container-offer/helm-chart/azure-vote/ \
  --set image.repository=${ACR_NAME}.azurecr.io/azure-vote-front \
  --set image.tag=v1 \
  --set redis.host=$REDIS_HOST \
  --set redis.port=6380 \
  --set redis.ssl=true \
  --set redis.password=$REDIS_KEY

# Get the app's external IP
kubectl get svc -l app=azure-vote-front -w

# Cleanup when done
./managed-app-offer/scripts/cleanup.sh -y
```

## Repository Structure

```
├── container-offer/              # Azure Container Offer (extension only)
│   ├── app/                      #   Application source + Dockerfile
│   ├── helm-chart/               #   Helm chart for Kubernetes
│   ├── arm-template/             #   ARM template (extension resource only)
│   └── manifest.yaml             #   CNAB packaging instructions
│
├── managed-app-offer/            # Azure Managed Application (full stack)
│   ├── arm-template/             #   ARM template (all infrastructure)
│   └── scripts/                  #   Test deployment & cleanup scripts
│
└── README.md
```

## Prerequisites

- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) v2.50+
- [Helm](https://helm.sh/docs/intro/install/) v3+
- [Docker](https://docs.docker.com/get-docker/) (for building images)
- [kubectl](https://kubernetes.io/docs/tasks/tools/) (for cluster interaction)
- An Azure subscription with Contributor access
