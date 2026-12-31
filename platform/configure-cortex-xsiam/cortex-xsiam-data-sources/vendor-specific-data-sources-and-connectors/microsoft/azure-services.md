# Azure Services
> Use Azure Services data with Cortex.
Applies to: XSIAM CLOUD-PM AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/azure-services, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/azure-services, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/microsoft/azure-services

**Warning:**
**Important**

[only XSIAM AGENTIX]

[shared B0041]

Integrate with Microsoft Azure services. Create and manage Azure Virtual Machines (Azure Compute), deploy and manage containerized applications with Azure Kubernetes Services (AKS), filter network traffic with Azure Network Security Groups, manage auditing and threat policies for Azure SQL, deploy and manage storage accounts, blob services, containers, file shares, tables, and queues (Azure Storage), query resources at scale with Azure Resource Graph, collect and analyze data in Azure Data Explorer clusters, and safeguard and manage cryptographic keys and secrets with Azure Key Vault.

[/only]

[only CLOUD-PM]

[shared B0042]

Integrate with Microsoft Azure services.

[/only]

[shared B0024]

[only XSIAM]

* [Azure Compute v2](https://xsoar.pan.dev/docs/reference/integrations/azure-compute-v2): Create and Manage Azure Virtual Machines. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Kubernetes Services](https://xsoar.pan.dev/docs/reference/integrations/azure-kubernetes-services): Deploy and manage containerized applications with a fully managed Kubernetes service. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Network Security Groups](https://xsoar.pan.dev/docs/reference/integrations/azure-network-security-groups): Azure network security groups are used to filter network traffic to and from Azure resources in an Azure virtual network. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Resource Graph](https://xsoar.pan.dev/docs/reference/integrations/azure-resource-graph): Azure Resource Graph integration is designed to allow for executing Azure Resource Graph commands, like querying resource data. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.
* [Azure SQL Management](https://xsoar.pan.dev/docs/reference/integrations/azure-sql-management): Microsoft Azure SQL Management Integration manages the Auditing and Threat Policies for Azure SQL. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Storage](https://xsoar.pan.dev/docs/reference/integrations/azure-storage): Deploy and manage storage accounts and blob services. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Storage Container](https://xsoar.pan.dev/docs/reference/integrations/azure-storage-container): Create and Manage Azure Storage Container services. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Storage FileShare](https://xsoar.pan.dev/docs/reference/integrations/azure-storage-file-share): Create and Manage Azure FileShare Files and Directories. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Storage Queue](https://xsoar.pan.dev/docs/reference/integrations/azure-storage-queue): Create and Manage Azure Storage Queues and Messages. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Storage Table](https://xsoar.pan.dev/docs/reference/integrations/azure-storage-table): Create and Manage Azure Storage Tables and Entities. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AzureDataExplorer](https://xsoar.pan.dev/docs/reference/integrations/azure-data-explorer): Use the Azure Data Explorer integration to collect and analyze data inside Azure Data Explorer clusters, and to manage search queries. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AzureKeyVault](https://xsoar.pan.dev/docs/reference/integrations/azure-key-vault): Use the Azure Key Vault integration to safeguard and manage cryptographic keys and secrets used by cloud applications and services. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.

[/only]

[only CLOUD-PM]

* [Azure Resource Graph](https://xsoar.pan.dev/docs/reference/integrations/azure-resource-graph): Azure Resource Graph integration is designed to allow for executing Azure Resource Graph commands, like querying resource data. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.
* [AzureKeyVault](https://xsoar.pan.dev/docs/reference/integrations/azure-key-vault): Use the Azure Key Vault integration to safeguard and manage cryptographic keys and secrets used by cloud applications and services. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.

[/only]

[only AGENTIX]

* [Azure Compute v2](https://xsoar.pan.dev/docs/reference/integrations/azure-compute-v2): Create and Manage Azure Virtual Machines. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Kubernetes Services](https://xsoar.pan.dev/docs/reference/integrations/azure-kubernetes-services): Deploy and manage containerized applications with a fully managed Kubernetes service. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Network Security Groups](https://xsoar.pan.dev/docs/reference/integrations/azure-network-security-groups): Azure network security groups are used to filter network traffic to and from Azure resources in an Azure virtual network. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Resource Graph](https://xsoar.pan.dev/docs/reference/integrations/azure-resource-graph): Azure Resource Graph integration is designed to allow for executing Azure Resource Graph commands, like querying resource data. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.
* [Azure SQL Management](https://xsoar.pan.dev/docs/reference/integrations/azure-sql-management): Microsoft Azure SQL Management Integration manages the Auditing and Threat Policies for Azure SQL. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Storage](https://xsoar.pan.dev/docs/reference/integrations/azure-storage): Deploy and manage storage accounts and blob services. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Storage Container](https://xsoar.pan.dev/docs/reference/integrations/azure-storage-container): Create and Manage Azure Storage Container services. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Storage FileShare](https://xsoar.pan.dev/docs/reference/integrations/azure-storage-file-share): Create and Manage Azure FileShare Files and Directories. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Storage Queue](https://xsoar.pan.dev/docs/reference/integrations/azure-storage-queue): Create and Manage Azure Storage Queues and Messages. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Storage Table](https://xsoar.pan.dev/docs/reference/integrations/azure-storage-table): Create and Manage Azure Storage Tables and Entities. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AzureDataExplorer](https://xsoar.pan.dev/docs/reference/integrations/azure-data-explorer): Use the Azure Data Explorer integration to collect and analyze data inside Azure Data Explorer clusters, and to manage search queries. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AzureKeyVault](https://xsoar.pan.dev/docs/reference/integrations/azure-key-vault): Use the Azure Key Vault integration to safeguard and manage cryptographic keys and secrets used by cloud applications and services. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.

[/only]

[shared B0025]
