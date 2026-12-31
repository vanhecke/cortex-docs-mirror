# Geo-Replicated Not Enabled for Azure Container Registry (ACR) misconfiguration detected in code
RuleID: APPSEC_AZURE_165
Sev: MEDIUM
Cat: Public Exposure
Subcat: Storage Buckets
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-azure-165

## Impact

Ensure geo-replicated container registries to match multi-region container deployments.

## How to Fix

Resource: azurerm_container_registry Arguments: sku, georeplications resource "azurerm_container_registry" "example" { name = "exampleContainerRegistry" resource_group_name = azurerm_resource_group.example.name location = azurerm_resource_group.example.location + sku = "Premium" admin_enabled = false + georeplications { + location = "East US" + zone_redundancy_enabled = true + tags = {} + } }
