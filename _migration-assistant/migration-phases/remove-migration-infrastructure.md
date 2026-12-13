---
layout: default
title: Removing Migration Assistant
nav_order: 90
parent: Migration workflows
permalink: /migration-assistant/migration-phases/remove-migration-infrastructure/
redirect_from:
  - /migration-assistant/migration-phases/removing-migration-infrastructure/
  - /migration-phases/removing-migration-infrastructure/

---

# Removing migration infrastructure

Do not remove migration infrastructure immediately after a successful migration.

Before proceeding with removal, confirm the following conditions:

- Production traffic has been stable on the target.
- You no longer need the source for rollback.
- You no longer need replay or comparison checks.
- Any snapshot artifacts you want to keep have been retained intentionally.

## Removing deployments on other Kubernetes platforms

To remove the Helm deployment and persistent volumes, run the following commands.

Uninstall the Helm release:

```bash
helm uninstall -n ma ma
```
{% include copy.html %}

Delete the persistent volume claims:

```bash
kubectl -n ma delete pvc --all
```
{% include copy.html %}

Delete the namespace:

```bash
kubectl delete namespace ma
```
{% include copy.html %}

## Removing Amazon EKS deployments

If you used the [EKS bootstrap path]({{site.url}}{{site.baseurl}}/migration-assistant/migration-phases/deploy/deploying-to-eks/), remove the Helm release and then the AWS CloudFormation stack.

Uninstall the Helm release and delete the persistent volume claims:

```bash
helm uninstall -n ma ma
kubectl -n ma delete pvc --all
```
{% include copy.html %}

Delete the CloudFormation stack:

```bash
aws cloudformation delete-stack --stack-name <STACK_NAME>
```
{% include copy.html %}

Wait for the deletion to complete:

```bash
aws cloudformation wait stack-delete-complete --stack-name <STACK_NAME>
```
{% include copy.html %}

This removes the EKS platform resources created by the solution stack.

## Removing GKE deployments

The Google Kubernetes Engine (GKE) module creates the snapshot bucket with `force_destroy = true`, so `terraform destroy` deletes the bucket and every snapshot in it without prompting. Save any snapshots you still need before running the command.
{: .warning }

If you used the [GKE Terraform path]({{site.url}}{{site.baseurl}}/migration-assistant/migration-phases/deploy/deploying-to-gke/), uninstall the Helm release, delete the persistent volume claims, and then destroy the Terraform infrastructure.

Uninstall the Helm release:

```bash
helm uninstall -n ma ma
```
{% include copy.html %}

Delete the persistent volume claims while the cluster still exists:

```bash
kubectl -n ma delete pvc --all
```
{% include copy.html %}

Destroy the Terraform infrastructure:

```bash
terraform destroy \
  -var="project=<PROJECT_ID>" \
  -var="region=<REGION>"
```
{% include copy.html %}

This removes the GKE cluster, networking, and snapshot resources that Terraform created.

## Removing AKS deployments

`terraform destroy` deletes the storage account that the Azure Kubernetes Service (AKS) module created, including every snapshot in it. Save any snapshots you still need before running the command.
{: .warning }

If you used the [AKS Terraform path]({{site.url}}{{site.baseurl}}/migration-assistant/migration-phases/deploy/deploying-to-aks/), first delete any objects that Terraform does not manage:

- If you configured virtual network peering, ask the owner of each remote network to delete their side of the peering.
- If you installed the chart on a private cluster from a peered host, delete both sides of that peering and the private DNS link that you created.

From the module directory you deployed from (`opensearch-migrations/deployment/terraform/azure`), destroy the Terraform infrastructure. Terraform keeps the deployment's state in that directory:

```bash
terraform destroy
```
{% include copy.html %}

This removes the AKS cluster, networking, storage account, and any Helm release that Terraform installed. If you set `enable_azure_monitor_logs`, Azure soft-deletes the Log Analytics workspace, which remains recoverable for 14 days.

If the destroy fails with `ResourceGroupDeletionBlocked` and the node resource group's activity log shows an Azure virtual machine (VM) agent rolling upgrade in progress on the node scale set, Azure started that upgrade itself. Cancel it, and then run `terraform destroy` again:

```bash
az vmss rolling-upgrade cancel \
  --resource-group <NODE_RESOURCE_GROUP> \
  --name <NODE_SCALE_SET>
```
{% include copy.html %}

The node resource group is named `MC_<RESOURCE_GROUP>_<CLUSTER_NAME>_<LOCATION>`.

## Retaining snapshots and artifacts

Be deliberate about removing the snapshot bucket in object storage, such as Amazon S3, Google Cloud Storage, or Azure Blob Storage. The default migrations bucket is often still useful for:

- Audit and rollback investigation
- Preserving snapshots
- Comparing post-cutover behavior

Delete the bucket only after you are certain you no longer need its contents.
{: .warning }

{% include migration-phase-navigation.html %}