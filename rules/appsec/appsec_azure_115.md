# AKS is not enabled for private clusters misconfiguration detected in code

ID: appsec/appsec_azure_115
Severity: Low
Tags: cortex-cloud, appsec

Enable the private cluster feature for your Azure Kubernetes Service cluster to ensure network traffic between your API server and your node pools remains on the private network only. This is a common requirement in many regulatory and industry compliance standards.

## Response

Resource: azurerm_kubernetes_cluster Arguments: private_cluster_enabled resource "azurerm_kubernetes_cluster" "example" { ... + private_cluster_enabled = true }
