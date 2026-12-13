---
layout: default
title: Deploy on AKS
nav_order: 4
parent: Choose your deployment
has_children: true
has_toc: false
---

# Deploy Migration Assistant on Azure Kubernetes Service

Azure Kubernetes Service (AKS) is the recommended production path on Azure. A Terraform module provisions the Azure infrastructure required for a migration: the cluster, networking, snapshot storage, and workload identity.

## AKS deployment components

The AKS path provisions the Azure infrastructure that the workflow engine depends on. The Terraform module provides the following components:

- A resource group and a virtual network with a subnet for the AKS nodes.
- An AKS cluster that uses Azure Container Networking Interface (CNI) overlay networking and an auto scaling node pool.
- Microsoft Entra Workload ID for the Migration Console and workflow pods, using a user-assigned managed identity.
- An Azure Blob Storage account and container for snapshots, and the role assignment that grants the migration pods read and write access to it.
- Optionally, Azure Monitor Logs resources for workload logs.
- Optionally, private connectivity to the source and target clusters, Blob Storage, and Azure Monitor, and a restricted or private API server.

Helm installation is disabled by default so that you can provision the infrastructure first. To have `terraform apply` also install the Migration Assistant Helm release, set `deploy_helm`. For instructions, see [Step 4: Install Migration Assistant](#step-4-install-migration-assistant).

## Prerequisites

Before you begin, ensure that you have the following:

- An Azure subscription and credentials, such as those from `az login`, that are authorized to create resource groups, AKS clusters, storage accounts, managed identities, and role assignments. Creating role assignments requires the `Microsoft.Authorization/roleAssignments/write` permission, which the Owner and User Access Administrator roles include.
- Permission to create Microsoft Entra application registrations if you plan to send workload logs to Azure Monitor.
- [Terraform](https://developer.hashicorp.com/terraform/install) 1.6 or later or [OpenTofu](https://opentofu.org/docs/intro/install/) 1.6 or later.
- The [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli), [`kubectl`](https://kubernetes.io/docs/tasks/tools/), and [Helm 3](https://helm.sh/docs/intro/install/).
- A Java Development Kit (JDK) to build the Helm chart from the cloned repository.
- Network access to public Helm and container registries if you install the chart using Terraform.
- Snapshot access configured on the source cluster. For instructions, see [Source cluster access to Blob Storage](#source-cluster-access-to-blob-storage).

The `kubernetes_version` variable defaults to `1.35`, the oldest version that the Helm chart supports. Override it if that version is not offered in your Azure region.
{: .note }

To keep migration traffic off the public internet, see [Private networking]({{site.url}}{{site.baseurl}}/migration-assistant/migration-phases/deploy/private-networking-on-aks/) before you begin. Two of the available options require coordination with another party: a private endpoint connection by alias stays pending until the cluster provider approves it, and virtual network peering requires the owner of the remote network to create the reciprocal peering.
{: .note }

## Step 1: Clone the module

The module is published in the [`opensearch-migrations` repository](https://github.com/opensearch-project/opensearch-migrations) under `deployment/terraform/azure`. Clone the release tag you want to deploy, replacing `<RELEASE_TAG>` with a published version (for example, `RELEASE_PIN`):

```bash
git clone --branch <RELEASE_TAG> --depth 1 --single-branch \
  https://github.com/opensearch-project/opensearch-migrations.git
```
{% include copy.html %}

Navigate to the Terraform module directory:

```bash
cd opensearch-migrations/deployment/terraform/azure
```
{% include copy.html %}

The module installs the Helm chart from the same clone, so do not delete or move the cloned repository until the deployment is complete.

## Step 2: Provision the infrastructure

The default configuration creates a resource group, a virtual network, an AKS cluster, a storage account and container for snapshots, and the managed identity that the migration pods use. Replace `<SUBSCRIPTION_ID>` with your Azure subscription ID, `<LOCATION>` with your Azure region (for example, `eastus`), and `<STAGE>` with a short identifier for the deployment (for example, `dev`):

```bash
terraform init
terraform apply \
  -var="subscription_id=<SUBSCRIPTION_ID>" \
  -var="location=<LOCATION>" \
  -var="stage=<STAGE>"
```
{% include copy.html %}

If you omit `subscription_id`, the module uses the `ARM_SUBSCRIPTION_ID` environment variable or the Azure CLI's current subscription.

The virtual network uses the Classless Inter-Domain Routing (CIDR) block `10.212.0.0/16`. Override `vnet_cidr` and `aks_subnet_cidr` if that range overlaps a source, target, or peered network. Pods use Azure CNI overlay addresses rather than addresses from the subnet.

### Common variables

The following table describes the frequently used variables. For the complete list, see the module's `variables.tf`.

| Variable | Default | Purpose |
|:---------|:--------|:--------|
| `subscription_id` | `null` | The Azure subscription for the deployment. When `null`, the module uses `ARM_SUBSCRIPTION_ID` or the Azure CLI's current subscription. |
| `location` | `eastus` | The Azure region for the infrastructure. |
| `stage` | `dev` | A short identifier used in resource names. |
| `kubernetes_version` | `1.35` | The AKS Kubernetes version. |
| `vnet_cidr` | `10.212.0.0/16` | The address space of the virtual network. |
| `node_vm_size` | `Standard_D4s_v5` | The virtual machine size for the node pool. Arm64 sizes, such as `Standard_D4ps_v5`, also work. |
| `node_min_count` and `node_max_count` | `3` and `6` | The auto scaling range of the node pool. |
| `create_storage_account` | `true` | Whether to create a storage account (`true`) or use an existing one (`false`). |
| `enable_azure_monitor_logs` | `false` | Whether to send workload logs to Azure Monitor Logs. |
| `deploy_helm` | `false` | Whether to install the Migration Assistant Helm chart after the cluster is ready. |
| `migration_assistant_version` | `null` | The image tag used when `deploy_helm` is `true`. Required when `deploy_helm` is `true`. |

### Using an existing storage account

To store snapshots in a storage account that you already have, set the following variables:

```bash
terraform apply \
  -var="create_storage_account=false" \
  -var="existing_storage_account_name=<ACCOUNT_NAME>" \
  -var="existing_storage_account_resource_group_name=<RESOURCE_GROUP>"
```
{% include copy.html %}

Terraform grants the workload identity the Storage Blob Data Contributor role on the account but does not create a container in it. The Helm chart creates the container named by `storage_container_name` if it does not exist.

## Step 3: Configure cluster access

Terraform generates the cluster name, so run the command that the module outputs:

```bash
$(terraform output -raw kubeconfig_command)
kubectl get nodes
```
{% include copy.html %}

## Step 4: Install Migration Assistant

The module installs the Helm chart that you build from the cloned repository. Build the chart from the root of the clone:

```bash
deployment/k8s/stageHelmChart.sh
```
{% include copy.html %}

To have Terraform install the chart using the images published to the Amazon Elastic Container Registry (Amazon ECR) Public Gallery, return to the module directory and set `deploy_helm` and a release tag:

```bash
terraform apply \
  -var="location=<LOCATION>" \
  -var="stage=<STAGE>" \
  -var="deploy_helm=true" \
  -var="migration_assistant_version=<RELEASE_TAG>"
```
{% include copy.html %}

Use a published Migration Assistant release tag. Terraform applies the `valuesAks.yaml` overlay, passes the workload identity client ID and the storage account and container to the chart, and waits up to `helm_timeout_seconds` (1,500 seconds, or 25 minutes) for the release.

Alternatively, leave `deploy_helm` at `false` and install the chart yourself. For the command and the values that Terraform would otherwise pass, see [Installing the chart on a private cluster]({{site.url}}{{site.baseurl}}/migration-assistant/migration-phases/deploy/private-networking-on-aks/#installing-the-chart-on-a-private-cluster).

### Using images from Azure Container Registry

To pull the Migration Assistant images from a registry that you control instead of the Amazon ECR Public Gallery, use an existing Azure Container Registry in the deployment's subscription. Build the images from the root of the clone and push them to the registry, replacing `<IMAGE_TAG>` with the tag to give the images:

```bash
az acr login --name <REGISTRY_NAME>
./gradlew buildImagesToRegistry -PregistryEndpoint=<REGISTRY_NAME>.azurecr.io -PimageVersion=<IMAGE_TAG>
```
{% include copy.html %}

The images are pushed under `<REGISTRY_NAME>.azurecr.io/migrations/`, tagged both `latest` and `<IMAGE_TAG>`. Then add the registry to the `terraform apply` command:

```bash
terraform apply \
  -var="location=<LOCATION>" \
  -var="stage=<STAGE>" \
  -var="deploy_helm=true" \
  -var="acr_name=<REGISTRY_NAME>" \
  -var="acr_resource_group_name=<REGISTRY_RESOURCE_GROUP>" \
  -var="migration_assistant_version=<IMAGE_TAG>"
```
{% include copy.html %}

Set `acr_name` and `acr_resource_group_name` together. When `acr_name` is set, Terraform grants the cluster's kubelet identity the `AcrPull` role on the registry, even if `deploy_helm` is `false`, so a chart that you install yourself can pull the same images. The chart's other dependencies still come from public registries.

### Optional: Keep migration traffic private

To keep migration traffic off the public internet, configure private networking before applying the Terraform configuration. The connectivity options use the same variables as [Step 2](#step-2-provision-the-infrastructure), so you can configure private connectivity independently for the source, target, snapshot storage, workload logs, and control plane paths. For instructions, see [Private networking on AKS]({{site.url}}{{site.baseurl}}/migration-assistant/migration-phases/deploy/private-networking-on-aks/).

## Step 5: Verify the deployment

Verify that the platform pods are running:

```bash
kubectl get pods -n ma
```
{% include copy.html %}

You should see the Migration Console, the Argo workflow controller, and the Argo server in `Running` state.

## Step 6: Access the Migration Console

Access the Migration Console:

```bash
kubectl exec -it migration-console-0 -n ma -- /bin/bash
```
{% include copy.html %}

After you access the console, the migration flow is identical across deployment paths: verify the version, load the sample configuration, run a pilot migration, validate it, and then run the full migration.

## Azure resources created by the deployment

Terraform creates a storage account with a random suffix in its name and a `migration-snapshots` Blob container for migration snapshots. The Helm chart exposes the container to workflows. In the workflow configuration, set the snapshot repository's `repoPathUri` to a path under the `snapshot_repo_uri` output, for example, `azure://<ACCOUNT_NAME>/migration-snapshots/<PATH>`. By default, the migration workflow creates a fresh snapshot in this container in its first step.

If you already have a snapshot in the container, you can configure the workflow to reuse it instead of creating a new one. For the workflow configuration, see [Using an existing snapshot]({{site.url}}{{site.baseurl}}/migration-assistant/migration-phases/backfill/#using-an-existing-snapshot). For best performance, keep the storage account in the same region as the AKS cluster.

### Source cluster access to Blob Storage

Backfill snapshots the source cluster to Blob Storage, so the source cluster must be able to write to the storage account:

- Elasticsearch 8.0 and later include Azure snapshot repository support. Elasticsearch 7.x and earlier and all versions of OpenSearch require the `repository-azure` plugin. Install it on every source node and then restart the node:

  ```bash
  bin/elasticsearch-plugin install --batch repository-azure
  ```
  {% include copy.html %}

  On an OpenSearch source, run `bin/opensearch-plugin` instead.
- Migration Assistant registers the snapshot repository using the source cluster's `default` Azure client and does not pass the storage account. Add the storage account name and an account key to the keystore on every source node, and then restart the node or reload the secure settings. The `--force` option creates the keystore if it does not exist and overwrites an existing value without prompting:

  ```bash
  echo "<ACCOUNT_NAME>" | bin/elasticsearch-keystore add --stdin --force azure.client.default.account
  echo "<ACCOUNT_KEY>" | bin/elasticsearch-keystore add --stdin --force azure.client.default.key
  ```
  {% include copy.html %}

  On an OpenSearch source, run `bin/opensearch-keystore` instead. Use `terraform output -raw storage_account_name` for the account name. To use a shared access signature (SAS) token instead of an account key, add it as `azure.client.default.sas_token`.

The migration pods read the snapshot using Workload ID and do not need these credentials. If you turn off the storage account's public access, the source cluster also needs a private path to the account. For more information, see [Snapshot storage using a Blob private endpoint]({{site.url}}{{site.baseurl}}/migration-assistant/migration-phases/deploy/private-networking-on-aks/#snapshot-storage-using-a-blob-private-endpoint).

### Workload logs in Azure Monitor

By default, workload logs are written to a shared logs volume in the cluster. To send them to Azure Monitor Logs instead, set `enable_azure_monitor_logs = true`. Terraform creates a Log Analytics workspace, a custom table named `MigrationAssistant_CL`, a data collection rule, and a Microsoft Entra application that has the Monitoring Metrics Publisher role on the rule. With `deploy_helm = true`, Terraform installs the chart using the `valuesAksMonitor.yaml` overlay.

Fluent Bit authenticates to Azure Monitor using only a client secret, so the application's client secret is the one Azure credential in the deployment that is not federated. Terraform stores the secret in the `azure-monitor-logs-credentials` Kubernetes secret and in the Terraform state. Protect the state accordingly.
{: .note }

## Authentication on AKS

Migration Assistant supports the following authentication methods on AKS.

### Basic authentication

Configure basic authentication by creating Kubernetes secrets and referencing them in `authConfig.basic.secretName`.

### Authentication for Azure services

For access to Azure services such as Blob Storage, the Terraform module federates the Kubernetes service accounts that run migrations to a user-assigned managed identity through Microsoft Entra Workload ID. As a result, the console and the migration jobs can reach Blob Storage without requiring long-lived credentials.

## Removing the AKS infrastructure

When you no longer need Migration Assistant for rollback, replay, or comparison, remove it. Do not remove it immediately after cutover. For the readiness checklist and removal steps, see [Removing migration infrastructure]({{site.url}}{{site.baseurl}}/migration-assistant/migration-phases/remove-migration-infrastructure/#removing-aks-deployments).

## Next steps

1. Open the Migration Console and run `console --version`.
2. Load the sample workflow using `workflow configure sample --load`.
3. Run `console clusters connection-check`.
4. Configure and run your first migration by following [Using the Workflow CLI]({{site.url}}{{site.baseurl}}/migration-assistant/workflow-cli/getting-started/).
