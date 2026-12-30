# Geo-Replicated Not Enabled for Azure Container Registry (ACR) misconfiguration detected in code

ID: appsec/appsec_azure_165
Severity: Medium
Tags: cortex-cloud, appsec

Ensure geo-replicated container registries to match multi-region container deployments.

## Response

Resource: azurerm_container_registry Arguments: sku, georeplications resource "azurerm_container_registry" "example" { name = "exampleContainerRegistry" resource_group_name = azurerm_resource_group.example.name location = azurerm_resource_group.example.location + sku = "Premium" admin_enabled = false + georeplications { + location = "East US" + zone_redundancy_enabled = true + tags = {} + } }
