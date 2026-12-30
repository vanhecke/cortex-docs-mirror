# AKS Doesn't Use the Paid SKU for its SLA misconfiguration detected in code

ID: appsec/appsec_azure_170
Severity: Low
Tags: cortex-cloud, appsec

For production-grade Azure Kubernetes Service (AKS) deployments, it's recommended to use the Paid SKU to enable an Uptime SLA for the control plane components. The Uptime SLA ensures availability and redundancy for your AKS cluster, making it more resilient to outages. This rule checks to make sure that AKS clusters are configured to use the "Standard" SKU tier, which includes the Uptime SLA.

## Response

Resource: azurerm_kubernetes_cluster Arguments: sku_tier resource "azurerm_kubernetes_cluster" "example" { name = "example-aks1" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name + sku_tier = "Standard" default_node_pool { name = "default" node_count = 1 vm_size = "Standard_D2_v2" } identity { type = "SystemAssigned" } tags = { Environment = "production" } }
