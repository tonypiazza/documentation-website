---
layout: default
title: Private networking
nav_order: 1
parent: Deploy on AKS
grand_parent: Choose your deployment
---

# Private networking on AKS

By default, an Azure Kubernetes Service (AKS) migration deployment accesses the source cluster, target cluster, and Azure Blob Storage over routable (usually, public) endpoints. You can make each data leg private so that no migration data traverses the public internet. Private routing does not improve performance for same-region migrations. Instead, it provides a security and compliance control.

Configuring private connectivity is optional and applies per data path, or _leg_. The legs are independent, so you can make some private and leave others public. With the default settings, the module creates no private networking resources.

Follow [Deploy on Azure Kubernetes Service (AKS)]({{site.url}}{{site.baseurl}}/migration-assistant/migration-phases/deploy/deploying-to-aks/) for the full deployment and add the connectivity variables described on this page to the `terraform apply` command.
{: .note }

These connectivity mechanisms are specific to Azure. Azure Private Link and virtual network peering cannot provide connectivity to a source or target hosted on another cloud or on premises. Such connections require Azure ExpressRoute or a virtual private network (VPN) gateway, neither of which is configured by the AKS deployment path. Leave that leg's mode set to `none` and connect it separately.
{: .note }

## The data legs

The following table lists each data leg and its private configuration option.

| Leg | Traffic type | Private configuration |
|:----|:----------------|:-----------------------|
| Target write | Documents written to the target cluster | `target_connectivity` set to `private_endpoint` or `vnet_peering` |
| Source read | Data read from the source cluster (snapshots and proxy traffic) | `source_connectivity` set to `private_endpoint` or `vnet_peering` |
| Snapshot storage | Snapshot data written to and read from Blob Storage | `storage_connectivity` set to `private_endpoint` |
| Workload logs | Logs sent to Azure Monitor | `azure_monitor_private_link` set to `true` |
| Live capture-proxy ingress | Client traffic to the capture proxy | Internal load balancer on AKS (automatic) |
| Control plane | `kubectl` and Helm commands from operators | `api_server_authorized_ip_ranges` or `private_cluster_enabled` |

Terraform places private endpoints in a dedicated subnet, which it creates from `private_endpoint_subnet_cidr` (default `10.212.16.0/27`) only when at least one private endpoint is configured. The subnet must be inside `vnet_cidr`, so set both if you change `vnet_cidr`. Each private endpoint is billed hourly and per GB processed, and peering is billed per GB in each direction.

## Connecting source and target using Private Link

Use a private endpoint when the cluster is published as an Azure Private Link service, such as a managed OpenSearch offering that exposes a private endpoint. To configure Private Link connectivity, follow these steps:

1. Obtain the provider's Private Link service alias and the hostname that its Transport Layer Security (TLS) certificate is issued for. If the Private Link service is in a subscription where you have permissions on it, you can use its resource ID (`private_link_service_id`) instead of the alias.
1. Configure the leg, supplying `dns_name` so the endpoint is accessible by hostname using valid TLS:

   ```hcl
   target_connectivity = {
     mode                       = "private_endpoint"
     private_link_service_alias = "search-pls.11111111-1111-1111-1111-111111111111.eastus.azure.privatelinkservice"
     dns_name                   = "search.example.com"
   }
   ```
   {% include copy.html %}

   When you set `dns_name`, Terraform creates a private DNS zone, linked to the migration virtual network, that resolves the hostname to the private endpoint. Clients then validate TLS against the real certificate. The zone is named for the hostname, so other names in the same domain continue to resolve as before. To place the record in a zone for a parent domain instead, set `dns_zone_domain` (for example, `example.com`). That zone then answers for every name in the domain from inside the virtual network. The source and target legs cannot use the same zone. Omit `dns_name` only if you intend to connect by IP address without certificate verification.

   A connection by alias sends a request message to the provider. The message defaults to `Migration Assistant target connection` (or `source`). To change it, set `request_message` (up to 140 characters).
1. Apply the configuration, then read the endpoint and its connection status:

   ```bash
   terraform output target_private_endpoint          # hostname, or the IP address without dns_name
   terraform output target_private_endpoint_status
   ```
   {% include copy.html %}

1. Wait for the provider to approve the connection. A connection by alias is a manual request: it stays `Pending` and carries no traffic until the provider approves it. Providers that add your subscription to an allow list approve the connection automatically. A connection by resource ID is approved when it is created. After the provider approves the connection, refresh the status:

   ```bash
   terraform apply -refresh-only
   terraform output target_private_endpoint_status
   ```
   {% include copy.html %}

   The value must be `Approved`, not `Pending`.
1. Use the endpoint in your migration. Endpoints are not injected automatically. Add the hostname to your workflow configuration's `targetClusters` or `sourceClusters` entry as the cluster `endpoint`, for example, `https://search.example.com:9200`. Use the port on which the provider's service listens. Managed services often use a port other than 9200.

Private Link closes idle TCP connections after about 5 minutes. Clients that keep connections open longer require TCP keepalive intervals shorter than that.
{: .note }

## Connecting source and target using virtual network peering

Use virtual network peering when the cluster is located in another Azure virtual network that you can peer with. To configure peering for a source or target cluster, follow these steps:

1. Ensure that the remote network's address space does not overlap the deployment's `vnet_cidr` or its pod range. Pods use Azure Container Networking Interface (CNI) overlay addresses from `pod_cidr`, which defaults to `10.244.0.0/16`. If the remote network uses that range, set `pod_cidr` before you create the cluster, because changing it later replaces the cluster.
1. Configure the leg:

   ```hcl
   source_connectivity = {
     mode                      = "vnet_peering"
     remote_virtual_network_id = "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/<RESOURCE_GROUP>/providers/Microsoft.Network/virtualNetworks/<VNET_NAME>"
   }
   ```
   {% include copy.html %}

1. The configuration creates your side of the peering only. The owner of the remote network must create a peering from their network back to yours. Until then, the peering stays in the `Initiated` state and carries no traffic. Give the owner the migration network's ID:

   ```bash
   terraform output virtual_network_id
   ```
   {% include copy.html %}

   The owner of the remote network then runs the following command:

   ```bash
   az network vnet peering create --name to-migration \
     --resource-group <RESOURCE_GROUP> --vnet-name <VNET_NAME> \
     --remote-vnet <VIRTUAL_NETWORK_ID> --allow-vnet-access
   ```
   {% include copy.html %}

   The peering state becomes `Connected` after both sides exist. Azure allows only one peering between two networks. If the source and target share a network, peer only one leg and leave the other leg's mode set to `none`. Both clusters are then reachable over that peering.
1. Pod traffic leaves through the node's IP address, so the remote cluster's network security rules must allow `aks_subnet_cidr` (default `10.212.0.0/20`) on the cluster port.
1. Azure-provided DNS does not resolve names across a peering. Use the cluster's private IP address, or link the private DNS zone that holds the cluster's hostname to the migration virtual network. Add that address to your workflow configuration as usual. Traffic then routes privately over the peering.

Running `terraform destroy` removes only your side of the peering. Ask the owner of the remote network to delete their side as well. Otherwise, it remains in the `Disconnected` state.
{: .note }

## Snapshot storage using a Blob private endpoint

To add a private endpoint for the storage account's Blob service, set `storage_connectivity`:

```hcl
storage_connectivity = {
  mode                  = "private_endpoint"
  disable_public_access = true
}
```
{% include copy.html %}

Terraform also creates the `privatelink.blob.core.windows.net` private DNS zone, so pods continue to use the account's normal hostname, `<ACCOUNT_NAME>.blob.core.windows.net`, which resolves to the private endpoint inside the virtual network. The zone falls back to public DNS for names that it does not hold, so other storage accounts remain reachable. The private endpoint works both for an account that Terraform creates and for an existing account.

A private endpoint does not close the account's public endpoint. To close it, also set `disable_public_access = true`, as shown in the preceding example. This option applies only to an account that Terraform creates. With public access turned off, only clients in the migration virtual network can use the account:

- The source cluster writes its snapshot to this account. A source cluster outside the migration virtual network requires its own private path to the account: either a private endpoint in its network or a peering together with the `privatelink.blob.core.windows.net` zone linked to its network. Otherwise, snapshot creation fails.
- Tools on an operator workstation, such as `az storage blob`, cannot reach the account.
- Terraform continues to work from outside the network because it manages the account and container through Azure Resource Manager rather than the Blob endpoint.

The source cluster requires Azure snapshot repository support and credentials for the storage account regardless of whether you configure private networking. For more information, see [Source cluster access to Blob Storage]({{site.url}}{{site.baseurl}}/migration-assistant/migration-phases/deploy/deploying-to-aks/#source-cluster-access-to-blob-storage).
{: .note }

## Workload logs using Azure Monitor Private Link

When `enable_azure_monitor_logs` is `true`, set `azure_monitor_private_link = true` to send workload logs to Azure Monitor over Private Link. Terraform creates a data collection endpoint with public access turned off, an Azure Monitor Private Link Scope that holds the Log Analytics workspace and the endpoint, a private endpoint to the scope, and the scope's private DNS zones. Consider the following when using Azure Monitor Private Link:

- The scope accepts ingestion only over Private Link but leaves queries open, so you can still query the workspace from the Azure portal outside the virtual network.
- Private-only ingestion also prevents the migration virtual network from sending data to Azure Monitor resources outside the scope.
- The private DNS zones change how every Azure Monitor name resolves from the migration virtual network. A virtual network can connect to only one Private Link Scope, so do not link these zones to networks that use another scope.
- Fluent Bit still obtains its token from Microsoft Entra ID over the public endpoint, so the cluster requires outbound internet access for authentication.

## Live capture proxy ingress

Capture and Replay migrations place a capture proxy in front of the source cluster: source clients connect to the proxy, which forwards traffic to the source while mirroring it to Apache Kafka for the Traffic Replayer. The proxy is exposed by a Kubernetes Service.

On AKS, the proxy's Service is annotated to provision an internal load balancer based on the deployment's cloud provider, as specified by the `cloudProvider` Helm value. The proxy receives a private IP address within the migration virtual network, ensuring that ingress traffic does not traverse the public internet. No additional per-migration configuration is required. Deploying with the `valuesAks.yaml` overlay, which sets `cloudProvider: azure`, is sufficient.

Consider the following when using the internal load balancer:

- Source clients must access the load balancer over the virtual network (through peering, a VPN, or the same network), as with any other private connectivity path.
- Set the proxy's `internetFacing` option to `true` only if you need a public proxy endpoint. By default, this option is unset and the proxy remains private.
- The Traffic Replayer connection to the target uses the `target_connectivity` setting configured in the preceding sections. Kafka runs inside the cluster, so neither requires additional private network configuration.

## Control plane privacy

The following settings affect only how operators and continuous integration systems access the cluster using `kubectl` and Helm. The in-cluster migration workloads are unaffected:

- `api_server_authorized_ip_ranges` limits the public API server to the Classless Inter-Domain Routing (CIDR) ranges that you list. Include the address of every host that runs Terraform, `kubectl`, or Helm.
- `private_cluster_enabled = true` gives the API server only a private endpoint in the migration virtual network, with an AKS-managed private DNS zone. Access the cluster from a peered network, a VPN, or Azure Bastion. This path does not provision any of these. For one-off commands without network access, `az aks command invoke` runs `kubectl` through the Azure API.

You cannot combine the two settings because authorized ranges apply only to the public API server. Changing `private_cluster_enabled` replaces the cluster. The Azure provider cannot clear authorized ranges after they are set. To remove them, run `az aks update --resource-group <RESOURCE_GROUP> --name <CLUSTER_NAME> --api-server-authorized-ip-ranges ""`.

The machine running `terraform apply` must also have access to the API server. The module's Kubernetes and Helm providers connect to it for `deploy_helm = true` and to create the secret that `enable_azure_monitor_logs = true` requires. A private cluster's API server is reachable only from networks connected to the virtual network that the same `terraform apply` creates, so a first apply from elsewhere cannot use either option. Leave both options set to `false` and install the chart from a connected host, as described in the following section. If you use Azure Container Registry, keep `acr_name` set so that the cluster is still granted the `AcrPull` role.
{: .note }

### Installing the chart on a private cluster

To install the Helm chart on a private cluster, follow these steps:

1. Peer your host's network with the migration virtual network. The host network's address space must not overlap `vnet_cidr` or the pod range. The module creates neither side of this peering, so create both:

   ```bash
   vnet_id=$(terraform output -raw virtual_network_id)
   az network vnet peering create --name to-operator \
     --resource-group "$(terraform output -raw resource_group_name)" \
     --vnet-name "$(basename "$vnet_id")" \
     --remote-vnet <OPERATOR_VNET_ID> --allow-vnet-access
   az network vnet peering create --name to-migration \
     --resource-group <OPERATOR_RESOURCE_GROUP> --vnet-name <OPERATOR_VNET_NAME> \
     --remote-vnet "$vnet_id" --allow-vnet-access
   ```
   {% include copy.html %}

1. Link the cluster's private DNS zone, which AKS creates in the node resource group, to your host's network so that the API server name resolves there:

   ```bash
   node_rg=$(az aks show --resource-group <RESOURCE_GROUP> --name <CLUSTER_NAME> \
     --query nodeResourceGroup -o tsv)
   zone=$(az network private-dns zone list --resource-group "$node_rg" --query "[0].name" -o tsv)
   az network private-dns link vnet create --resource-group "$node_rg" --zone-name "$zone" \
     --name operator --virtual-network <OPERATOR_VNET_ID> --registration-enabled false
   ```
   {% include copy.html %}

1. On a machine with the cloned repository and a Java Development Kit (JDK), build the chart and copy it to the host:

   ```bash
   ma_chart=$(deployment/k8s/stageHelmChart.sh)
   tar -C "$(dirname "$ma_chart")" -cf - migrationAssistantWithArgo | ssh <HOST> 'tar -xf -'
   ```
   {% include copy.html %}

1. From the host, install the chart using the values that Terraform would otherwise pass. Replace the placeholders with the corresponding `terraform output` values, and replace `<IMAGE_TAG>` with the tag that you passed as `-PimageVersion` when you built the images:

   ```bash
   az aks get-credentials --resource-group <RESOURCE_GROUP> --name <CLUSTER_NAME>
   r=<REGISTRY_NAME>.azurecr.io/migrations
   tag=<IMAGE_TAG>
   chart=migrationAssistantWithArgo
   helm install --create-namespace -n ma ma "$chart" --values "$chart/valuesAks.yaml" \
     --set azure.workloadIdentityClientId=<WORKLOAD_IDENTITY_CLIENT_ID> \
     --set azureStorageConfiguration.accountName=<STORAGE_ACCOUNT_NAME> \
     --set azureStorageConfiguration.containerName=<STORAGE_CONTAINER_NAME> \
     --set azureStorageConfiguration.create=false \
     --set images.captureProxy.repository=$r/capture_proxy,images.captureProxy.tag=$tag \
     --set images.trafficReplayer.repository=$r/traffic_replayer,images.trafficReplayer.tag=$tag \
     --set images.reindexFromSnapshot.repository=$r/reindex_from_snapshot,images.reindexFromSnapshot.tag=$tag \
     --set images.migrationConsole.repository=$r/migration_console,images.migrationConsole.tag=$tag \
     --set images.installer.repository=$r/migration_console,images.installer.tag=$tag
   ```
   {% include copy.html %}

   Set `azureStorageConfiguration.create=false` for a storage account that the module created, because Terraform owns its container. If you use an existing storage account, set it to `true`. If you do not use Azure Container Registry, set the repositories to the published public ECR images: `public.ecr.aws/opensearchproject/opensearch-migrations-traffic-capture-proxy`, `opensearch-migrations-traffic-replayer`, `opensearch-migrations-reindex-from-snapshot`, and `opensearch-migrations-console` for both the Migration Console and the installer.

To send logs to Azure Monitor on a private cluster, let Terraform install the chart instead of performing steps 3 and 4. After steps 1 and 2, run `deployment/k8s/stageHelmChart.sh` on the connected host, and then run `terraform apply` from that host with `deploy_helm`, `enable_azure_monitor_logs`, and, for private ingestion, `azure_monitor_private_link` set to `true`. Later applies that keep these settings must also run from a connected host. To remove the deployment, first apply from that host with all three options set to `false`, which removes the Helm release and the secret.

Before you run `terraform destroy`, delete both sides of the operator peering and the DNS link. Terraform does not manage them, and the side in your network would otherwise remain after the cluster is removed.
{: .warning }
