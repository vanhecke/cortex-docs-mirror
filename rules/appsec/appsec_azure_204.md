# Azure Service Bus with Public Network Access Enabled misconfiguration detected in code

ID: appsec/appsec_azure_204
Severity: Medium
Tags: cortex-cloud, appsec

Ensure 'public network access enabled' is set to 'False' for Azure Service Bus

## Response

Resource: azurerm_servicebus_namespace Arguments: public_network_access_enabled resource "azurerm_servicebus_namespace" "example" { name = "example-namespace" # ... other configurations ... + public_network_access_enabled = false # ... other configurations ... }
