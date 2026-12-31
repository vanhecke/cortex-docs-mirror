# AKS Cluster Without Upgrade Channel misconfiguration detected in code
RuleID: APPSEC_AZURE_171
Sev: LOW
Cat: Public Exposure
Subcat: VPC VCN VNet
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-azure-171

## Impact

Ensure AKS cluster upgrade channel is chosen

## How to Fix

Resource: azurerm_kubernetes_cluster Arguments: automatic_upgrade_channel resource "azurerm_kubernetes_cluster" "example" { name = "example-aks1" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name # If using azurerm version below 4.0 + automatic_channel_upgrade = "stable" # If using azurerm version 4.0 and above + automatic_upgrade_channel = "stable" default_node_pool { name = "default" node_count = 1 vm_size = "Standard_D2_v2" } identity { type = "SystemAssigned" } tags = { Environment = "production" } }
