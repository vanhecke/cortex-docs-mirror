# Azure Event Grid Topic Public Network Access misconfiguration detected in code

ID: appsec/appsec_azure_193
Severity: Medium
Tags: cortex-cloud, appsec

Ensure public network access is disabled for Azure Event Grid Topic

## Response

Resource: azurerm_eventgrid_topic Arguments: public_network_access_enabled resource "azurerm_eventgrid_topic" "example" { name = "example-topic" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name # ... other configurations ... + public_network_access_enabled = false # ... other configurations ... }
