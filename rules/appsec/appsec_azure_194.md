# Azure Event Grid Domain Managed Identity Provider is Disabled misconfiguration detected in code

ID: appsec/appsec_azure_194
Severity: Medium
Tags: cortex-cloud, appsec

Ensure that Managed identity provider is enabled for Azure Event Grid Domain

## Response

Resource: azurerm_eventgrid_domain Arguments: identity resource "azurerm_eventgrid_domain" "example" { name = "example-domain" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name # ... other configurations ... + identity { + type = "SystemAssigned" + } # ... other configurations ... }
