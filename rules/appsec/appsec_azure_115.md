# AKS is not enabled for private clusters misconfiguration detected in code
RuleID: APPSEC_AZURE_115
Sev: LOW
Cat: Kubernetes
Subcat: Management Services Exposure
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/networking/appsec-azure-115

## Impact

Enable the private cluster feature for your Azure Kubernetes Service cluster to ensure network traffic between your API server and your node pools remains on the private network only. This is a common requirement in many regulatory and industry compliance standards.

## How to Fix

Resource: azurerm_kubernetes_cluster Arguments: private_cluster_enabled resource "azurerm_kubernetes_cluster" "example" { ... + private_cluster_enabled = true }
