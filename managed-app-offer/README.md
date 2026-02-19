# Azure Voting App - Managed Application Offer

This directory contains an **Azure Managed Application** offer that deploys the complete infrastructure for the Azure Voting App, including:

- **AKS cluster** – Kubernetes cluster with Azure CNI networking
- **Azure Cache for Redis** – Managed Redis with TLS enforcement, private endpoint only (no public access)
- **Virtual Network** – VNet with AKS subnet and private endpoint subnet
- **Private Endpoint & DNS** – Private link for Redis with automatic DNS registration
- **Managed Identity** – User-assigned identity for AKS with Network Contributor role
- **Container Offer Extension** – Installs the voting app Helm chart on AKS

## Directory Structure

```
managed-app-offer/
├── arm-template/
│   ├── mainTemplate.json         # Full infrastructure ARM template
│   ├── createUiDefinition.json   # Marketplace UI wizard
│   └── viewDefinition.json       # Managed app dashboard views
└── scripts/
    ├── deploy.sh                 # Test deployment script
    ├── cleanup.sh                # Resource cleanup script
    ├── parameters.json           # Test parameters
    └── infra-only-template.json  # Template without extension (for testing)
```

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│  Managed Resource Group                                      │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  Virtual Network (10.0.0.0/16)                         │  │
│  │                                                        │  │
│  │  ┌──────────────────────────────────────────────────┐  │  │
│  │  │  AKS Subnet (10.0.0.0/22)                       │  │  │
│  │  │  ┌────────────────────────────────────────────┐  │  │  │
│  │  │  │  AKS Cluster                               │  │  │  │
│  │  │  │  ┌────────────┐ ┌─────────────┐            │  │  │  │
│  │  │  │  │ vote-front │ │ Extension   │            │  │  │  │
│  │  │  │  │ (Pod)      │ │ (Helm)      │            │  │  │  │
│  │  │  │  └─────┬──────┘ └─────────────┘            │  │  │  │
│  │  │  │        │                                   │  │  │  │
│  │  │  └────────│───────────────────────────────────┘  │  │  │
│  │  └───────────│──────────────────────────────────────┘  │  │
│  │              │ TLS (port 6380)                         │  │
│  │  ┌───────────│──────────────────────────────────────┐  │  │
│  │  │  PE Subnet (10.0.4.0/24)                        │  │  │
│  │  │  ┌────────▼─────────────────────────────────┐   │  │  │
│  │  │  │  Private Endpoint (pe-redis-*)            │   │  │  │
│  │  │  └────────┬─────────────────────────────────┘   │  │  │
│  │  └───────────│──────────────────────────────────────┘  │  │
│  └──────────────│─────────────────────────────────────────┘  │
│                 │ Private Link                               │
│  ┌──────────────▼─────────────────────────────────────────┐  │
│  │  Azure Cache for Redis (TLS-only, public access off)   │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  Private DNS Zone (privatelink.redis.cache.windows.net)│  │
│  │  → Linked to VNet, auto-registers PE private IP        │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  User-Assigned Managed Identity                        │  │
│  │  (Network Contributor on AKS subnet)                   │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

## Testing the Deployment

### Prerequisites

- Azure CLI (`az`) installed and logged in
- An Azure subscription with permissions to create resources

### Deploy Infrastructure

```bash
cd managed-app-offer/scripts

# Deploy with default settings (infrastructure only, no extension)
./deploy.sh

# Deploy with custom resource group and location
./deploy.sh -g my-test-rg -l westus2

# Deploy with the container offer extension (requires published offer)
./deploy.sh --with-extension
```

The default deployment creates:
- Resource group: `rg-voting-app-test`  
- Region: `centralus`
- AKS: 3x Standard_D4ds_v5 nodes
- Redis: Basic C0 (private endpoint, no public access)
- Private DNS zone: `privatelink.redis.cache.windows.net`

### After Deployment

```bash
# Get AKS credentials
az aks get-credentials -g rg-voting-app-test -n aks-voting-test

# Verify the cluster is running
kubectl get nodes

# If using --with-extension, check the extension status
az k8s-extension show \
  --cluster-name aks-voting-test \
  --resource-group rg-voting-app-test \
  --cluster-type managedClusters \
  --name azure-vote

# Get the voting app external IP
kubectl get svc -l app=azure-vote-front
```

### Verify Private Endpoint Connectivity

After deployment, verify that Redis is accessible only via private endpoint:

```bash
# Confirm Redis public access is disabled
az redis show -n redis-voting-test -g rg-voting-app-test --query publicNetworkAccess -o tsv
# Expected: Disabled

# List private endpoints
az network private-endpoint list -g rg-voting-app-test -o table

# Check the private DNS A record
az network private-dns record-set a list \
  -g rg-voting-app-test \
  -z privatelink.redis.cache.windows.net -o table

# Verify DNS resolution from inside AKS (should resolve to 10.0.4.x)
kubectl run dns-test --rm -it --image=busybox --restart=Never -- \
  nslookup redis-voting-test.redis.cache.windows.net

# Test Redis connectivity from a pod
REDIS_KEY=$(az redis list-keys -n redis-voting-test -g rg-voting-app-test --query primaryKey -o tsv)
kubectl run redis-test --rm -it --image=redis:7 --restart=Never -- \
  redis-cli -h redis-voting-test.redis.cache.windows.net -p 6380 --tls -a "$REDIS_KEY" PING
# Expected: PONG
```

### Deploy the Voting App Manually (Without Extension)

If you deployed infrastructure-only, you can install the Helm chart directly:

```bash
# Get Redis credentials
REDIS_HOST=$(az redis show -n redis-voting-test -g rg-voting-app-test --query hostName -o tsv)
REDIS_KEY=$(az redis list-keys -n redis-voting-test -g rg-voting-app-test --query primaryKey -o tsv)

# Install via Helm
helm install azure-vote ../container-offer/helm-chart/azure-vote/ \
  --set redis.host=$REDIS_HOST \
  --set redis.port=6380 \
  --set redis.ssl=true \
  --set redis.password=$REDIS_KEY
```

### Cleanup

```bash
# Interactive cleanup (with confirmation)
./cleanup.sh

# Auto-confirm cleanup
./cleanup.sh -y

# Cleanup a specific resource group
./cleanup.sh -g my-test-rg -y
```

## Publishing to Azure Marketplace

### 1. Prepare the Package

Package the ARM template files into a ZIP for Partner Center:

```bash
cd arm-template
zip managed-app-package.zip mainTemplate.json createUiDefinition.json viewDefinition.json
```

### 2. Update Template Placeholders

Edit `mainTemplate.json` and replace:
- `YOUR_PUBLISHER_ID` – Your Partner Center publisher ID (appears in `plan` and `extensionType`)

### 3. Create the Offer

1. Go to [Partner Center](https://partner.microsoft.com/dashboard)
2. Create a new **Azure Application** offer (Managed Application type)
3. Upload the `managed-app-package.zip`
4. Configure authorization policies, pricing, and legal terms
5. Publish

## Cost Estimate

| Resource | SKU | Estimated Monthly Cost |
|---|---|---|
| AKS (3 nodes) | Standard_D4ds_v5 | ~$460 |
| Azure Cache for Redis | Basic C0 | ~$16 |
| Private Endpoint | – | ~$7 |
| Private DNS Zone | – | ~$0.50 |
| VNet | Standard | Free |
| Managed Identity | – | Free |
| **Total** | | **~$484/month** |

*Costs vary by region and may change. Use the [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/) for current estimates.*

## References

- [Azure Managed Application docs](https://learn.microsoft.com/azure/azure-resource-manager/managed-applications/overview)
- [Create UI Definition](https://learn.microsoft.com/azure/azure-resource-manager/managed-applications/create-uidefinition-overview)
- [View Definition](https://learn.microsoft.com/azure/azure-resource-manager/managed-applications/concepts-view-definition)
