# App Configuration Public Access Enabled misconfiguration detected in code

ID: appsec/appsec_azure_185
Severity: High
Tags: cortex-cloud, appsec

Ensure 'Public Access' is not Enabled for App configuration

## Response

Resource: azurerm_app_configuration Arguments: public_network_access resource "azurerm_app_configuration" "example" { name = "example-app-configuration" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name # ... other configurations ... + public_network_access = "Disabled" // Ensure public access is disabled }
