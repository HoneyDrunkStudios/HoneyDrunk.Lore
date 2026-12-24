---
source: "https://learn.microsoft.com/en-us/azure/container-apps/github-actions"
title: "Deploy to Azure Container Apps with GitHub Actions"
author: "craigshoemaker"
date_published: "2025-05-14"
date_clipped: "2026-12-24"
category: "Azure & Cloud"
source_type: "web"
additional_categories: ["DevOps & CI/CD"]
---

# Deploy to Azure Container Apps with GitHub Actions

Azure Container Apps allows you to use GitHub Actions to publish [revisions](https://learn.microsoft.com/en-us/azure/container-apps/revisions) to your container app. As commits are pushed to your GitHub repository, a workflow is triggered which updates the container image in the container registry. Azure Container Apps creates a new revision based on the updated container image.

![Changes to a GitHub repo trigger an action to create a new revision.](https://learn.microsoft.com/en-us/azure/container-apps/media/github-actions/azure-container-apps-github-actions.png)

The GitHub Actions workflow triggers when you commit to a specific branch in your repository. When creating the workflow, you decide which branch triggers the workflow.

This article shows you how to create a fully customizable workflow. To generate a starter GitHub Actions workflow with Azure CLI, see [Generate GitHub Actions workflow with Azure CLI](https://learn.microsoft.com/en-us/azure/container-apps/github-actions-cli).

## Azure Container Apps GitHub action

To build and deploy your container app, you add the [`azure/container-apps-deploy-action`](https://github.com/marketplace/actions/azure-container-apps-build-and-deploy) action to your GitHub Actions workflow.

The action supports the following scenarios:

- Build from a Dockerfile and deploy to Container Apps
- Build from source code without a Dockerfile and deploy to Container Apps. Supported languages include .NET, Java, Node.js, PHP, and Python
- Deploy an existing container image to Container Apps

### Usage examples

Here are some common scenarios for using the action. For more information, see the [action's GitHub Marketplace page](https://github.com/marketplace/actions/azure-container-apps-build-and-deploy).

#### Build and deploy to Container Apps

The following snippet shows how to build a container image from source code and deploy it to Container Apps.

```yaml
steps:

  - name: Log in to Azure
    uses: azure/login@v1
    with:
      creds: ${{ secrets.AZURE_CREDENTIALS }}

  - name: Build and deploy Container App
    uses: azure/container-apps-deploy-action@v1
    with:
      appSourcePath: ${{ github.workspace }}/src
      acrName: myregistry
      containerAppName: my-container-app
      resourceGroup: my-rg
```

The action uses the Dockerfile in `appSourcePath` to build the container image. If no Dockerfile is found, the action attempts to build the container image from source code in `appSourcePath`.

#### Deploy an existing container image to Container Apps

The following snippet shows how to deploy an existing container image to Container Apps.

```yaml
steps:

  - name: Log in to Azure
    uses: azure/login@v1
    with:
      creds: ${{ secrets.AZURE_CREDENTIALS }}

  - name: Build and deploy Container App
    uses: azure/container-apps-deploy-action@v1
    with:
      acrName: myregistry
      containerAppName: my-container-app
      resourceGroup: my-rg
      imageToDeploy: myregistry.azurecr.io/app:${{ github.sha }}
```

Important

If you're building a container image in a separate step, make sure you use a unique tag such as the commit SHA instead of a stable tag like `latest`. For more information, see [Image tag best practices](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-image-tag-version).

### Authenticate with Azure Container Registry

The Azure Container Apps action needs to authenticate with your Azure Container Registry to push the container image. The container app also needs to authenticate with your Azure Container Registry to pull the container image.

To push images, the action automatically authenticates with the container registry specified in `acrName` using the credentials provided to the `azure/login` action.

To pull images, Azure Container Apps uses either managed identity (recommended) or admin credentials to authenticate with the Azure Container Registry. To use managed identity, the container app the action is deploying must be [configured to use managed identity](https://learn.microsoft.com/en-us/azure/container-apps/managed-identity-image-pull). To authenticate with the registry's admin credentials, set the action's `acrUsername` and `acrPassword` inputs.

## Deploy images from non-ACR registries

In addition to Azure Container Registry (ACR), Azure Container Apps supports container images hosted in other registries, such as GitHub Container Registry (GHCR). This section shows how to deploy container images from GHCR, including public and private images.

Note

When using a non-ACR registry such as GHCR, you must configure your container app to authenticate with the registry even if the image is public.

### Deploy a public image from GHCR

If the container image is public, you can deploy it without specifying authentication credentials. The following example shows how to deploy a public image from GHCR using the deploy action.

Before you run this command, replace `<YOUR-GITHUB-USERNAME>` with your actual GitHub username.

```yaml
- name: Deploy public GHCR image to Container App
  uses: azure/container-apps-deploy-action@v1
  with:
    containerAppName: my-container-app
    resourceGroup: my-container-app-rg
    imageToDeploy: ghcr.io/<YOUR-GITHUB-USERNAME>/myimage:latest
    registryUrl: ghcr.io
```

Before deploying, configure your container app to pull from GHCR:

```bash
az containerapp registry set \
  --name my-container-app \
  --resource-group my-container-app-rg \
  --server ghcr.io
```

### Deploy a private image from GHCR

If the image is private, you must provide authentication credentials in your GitHub Actions workflow. Use a GitHub personal access token (PAT) with the `read:packages` scope. Store the token and username as secrets in your GitHub repository.

```yaml
- name: Deploy private GHCR image to Container App
  uses: azure/container-apps-deploy-action@v1
  with:
    containerAppName: my-container-app
    resourceGroup: my-container-app-rg
    imageToDeploy: ghcr.io/<YOUR-GITHUB-USERNAME>/myimage:${{ github.sha }}
    registryUrl: ghcr.io
    registryUsername: ${{ secrets.GHCR_USERNAME }}
    registryPassword: ${{ secrets.GHCR_TOKEN }}
```

Configure the container app to pull the image using your GHCR credentials:

```bash
az containerapp registry set \
  --name my-container-app \
  --resource-group my-container-app-rg \
  --server ghcr.io \
  --username <GHCR_USERNAME> \
  --password <GHCR_TOKEN>
```

Replace `<GHCR_USERNAME>` and `<GHCR_TOKEN>` with your GitHub username and personal access token, respectively.

Note

Use a unique tag such as the Git commit SHA (${{ github.sha }}) instead of a generic tag like latest. This helps avoid caching issues and ensures new revisions are created reliably.

## Configuration

You take the following steps to configure a GitHub Actions workflow to deploy to Azure Container Apps.

- Create a GitHub repository for your app
- Create a container app with managed identity enabled
- Assign the `AcrPull` role for the Azure Container Registry to the container app's managed identity
- Configure secrets in your GitHub repository
- Create a GitHub Actions workflow

### Prerequisites

| Requirement | Instructions |
| --- | --- |
| Azure account | If you don't have one, [create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn). You need the *Contributor* or *Owner* permission on the Azure subscription to proceed. Refer to [Assign Azure roles using the Azure portal](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-portal?tabs=current) for details. |
| GitHub Account | Sign up for [free](https://github.com/join). |
| Azure CLI | Install the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli). |

### Create a GitHub repository and clone source code

Before you create the workflow, the source code for your app must be in a GitHub repository.

1. Sign in to Azure with the Azure CLI.

   ```azurecli
   az login
   ```
2. Next, install the latest Azure Container Apps extension for the CLI.

   ```azurecli
   az extension add --name containerapp --upgrade
   ```
3. If you don't have your own GitHub repository, create one from a sample.

   1. Navigate to the following location to create a new repository:
      - [https://github.com/Azure-Samples/containerapps-albumapi-csharp/generate](https://github.com/login?return_to=%2FAzure-Samples%2Fcontainerapps-albumapi-csharp%2Fgenerate)
   2. Name your repository `my-container-app`.
4. Clone the repository to your local machine.

   ```git
   git clone https://github.com/<YOUR_GITHUB_ACCOUNT_NAME>/my-container-app.git
   ```

### Create a container app with managed identity enabled

Create your container app using the `az containerapp up` command in the following steps. This command creates Azure resources, builds the container image, stores the image in a registry, and deploys to a container app.

After you create your app, you can add a managed identity to the app and assign the identity the `AcrPull` role to allow the identity to pull images from the registry.

1. Switch to the *src* folder of the cloned repository:

   ```bash
   cd my-container-app
   cd src
   ```
2. Create Azure resources and deploy a container app by using the [`az containerapp up` command](https://learn.microsoft.com/en-us/azure/container-apps/containerapp-up):

   ```azurecli
   az containerapp up \
     --name my-container-app \
     --source . \
     --ingress external
   ```

   Tip

   If the build fails with a Debian repository error, make sure you're using the latest Azure CLI version and containerapp extension by running `az extension add --name containerapp --upgrade`. Alternatively, add a Dockerfile to your project for more control over the build.
3. In the command output, note the name of the Azure container registry.
4. Get the full resource ID of the container registry:

   ```azurecli
   az acr show --name <ACR_NAME> --query id --output tsv
   ```

   Replace `<ACR_NAME>` with the name of your registry.
5. Enable managed identity for the container app:

   ```azurecli
   az containerapp identity assign \
     --name my-container-app \
     --resource-group my-container-app-rg \
     --system-assigned
   ```

   Note the principal ID of the managed identity in the command output.
6. Assign the `AcrPull` role for the Container Registry to the container app's managed identity:

   ```azurecli
   az role assignment create \
     --assignee <MANAGED_IDENTITY_PRINCIPAL_ID> \
     --role AcrPull \
     --scope <ACR_RESOURCE_ID>
   ```

   Replace `<MANAGED_IDENTITY_PRINCIPAL_ID>` with the principal ID of the managed identity and `<ACR_RESOURCE_ID>` with the resource ID of the Container Registry.
7. Configure the container app to use the managed identity to pull images from the container registry:

   ```azurecli
   az containerapp registry set \
     --name my-container-app \
     --resource-group my-container-app-rg \
     --server <ACR_NAME>.azurecr.io \
     --identity system
   ```

   Replace `<ACR_NAME>` with the name of your Azure container registry.

### Configure secrets in your GitHub repository

The GitHub workflow requires a secret named `AZURE_CREDENTIALS` to authenticate with Azure. The secret contains the credentials for a service principal with the *Contributor* role on the resource group containing the container app and container registry.

1. Create a service principal with the *Contributor* role on the resource group that contains the container app and container registry.

   ```azurecli
   az ad sp create-for-rbac \
     --name my-app-credentials \
     --role contributor \
     --scopes /subscriptions/<SUBSCRIPTION_ID>/resourceGroups/my-container-app-rg \
     --json-auth \
     --output json
   ```

   Replace `<SUBSCRIPTION_ID>` with the ID of your Azure subscription. If your container registry is in a different resource group, specify both resource groups in the `--scopes` parameter.
2. Copy the JSON output from the command.
3. In the GitHub repository, navigate to *Settings* > *Secrets* > *Actions* and select **New repository secret**.
4. Enter `AZURE_CREDENTIALS` as the name and paste the contents of the JSON output as the value.
5. Select **Add secret**.

### Create a GitHub Actions workflow

1. In the GitHub repository, navigate to *Actions* and select **New workflow**.
2. Select **Set up a workflow yourself**.
3. Paste the following YAML into the editor.

   ```yaml
   name: Azure Container Apps Deploy

   on:
     push:
       branches:
         - main

   jobs:
     build:
       runs-on: ubuntu-latest

       steps:
         - uses: actions/checkout@v3

         - name: Log in to Azure
           uses: azure/login@v1
           with:
             creds: ${{ secrets.AZURE_CREDENTIALS }}

         - name: Build and deploy Container App
           uses: azure/container-apps-deploy-action@v1
           with:
             appSourcePath: ${{ github.workspace }}/src
             acrName: <ACR_NAME>
             containerAppName: my-container-app
             resourceGroup: my-container-app-rg
   ```

   Replace `<ACR_NAME>` with the name of your Azure Container Registry. Confirm that the branch name under `branches` and values for `appSourcePath`, `containerAppName`, and `resourceGroup` match the values for your repository and Azure resources.
4. Commit the changes to the *main* branch.

A GitHub Actions workflow run should start to build and deploy your container app. To check its progress, navigate to *Actions*.

To deploy a new revision of your app, push a new commit to the *main* branch.
