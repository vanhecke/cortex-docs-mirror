# Azure Synapse Workspaces do not enable managed virtual networks misconfiguration detected in code
RuleID: APPSEC_AZURE_58
Sev: LOW
Cat: Public Exposure
Subcat: VPC VCN VNet
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/ai-and-machine-learning/appsec-azure-58

## Impact

Enabling managed virtual networks in Azure Synapse Workspaces can help to improve security and isolation for your data and workloads. By using a managed virtual network, you can control access to your data and resources by defining network security rules and configuring network routing. Managed virtual networks can also help to improve the performance of your data and analytics workloads by reducing network latency and optimizing network traffic.

## How to Fix

Terraform Resource: azurerm_synapse_workspace Arguments: managed_virtual_network_enabled resource "azurerm_synapse_workspace" "example" { ... + managed_virtual_network_enabled = true }
