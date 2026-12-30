# Azure Service Bus with Local Authentication Enabled misconfiguration detected in code

ID: appsec/appsec_azure_203
Severity: Low
Tags: cortex-cloud, appsec

Ensure Azure Service Bus Local Authentication is disabled

## Response

Resource: azurerm_servicebus_namespace Arguments: local_auth_enabled resource "azurerm_servicebus_namespace" "example" { name = "example-namespace" # ... other configurations ... + local_auth_enabled = false # ... other configurations ... }
