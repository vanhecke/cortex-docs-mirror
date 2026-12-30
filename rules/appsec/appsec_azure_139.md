# Azure Container registries Public access to All networks is enabled misconfiguration detected in cod

ID: appsec/appsec_azure_139
Severity: Medium
Tags: cortex-cloud, appsec

Disabling public network access improves security for your Azure Container Registry (ACRs).

## Response

Resource: azurerm_container_registry Arguments: public_network_access_enabled resource "azurerm_container_registry" "ckv_unittest_pass" { name = "containerRegistry1" resource_group_name = azurerm_resource_group.rg.name location = azurerm_resource_group.rg.location public_network_access_enabled = false }
