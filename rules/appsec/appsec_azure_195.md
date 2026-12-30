# Azure Event Grid Domain Local Authentication Enabled misconfiguration detected in code

ID: appsec/appsec_azure_195
Severity: Medium
Tags: cortex-cloud, appsec

Ensure that Azure Event Grid Domain local Authentication is disabled

## Response

Resource: azurerm_eventgrid_domain Arguments: local_auth_enabled resource "azurerm_eventgrid_domain" "example" { name = "example-domain" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name # ... other configurations ... + local_auth_enabled = false # ... other configurations ... }
