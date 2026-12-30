# Azure Service Bus Without Managed Identity Provider misconfiguration detected in code

ID: appsec/appsec_azure_202
Severity: Medium
Tags: cortex-cloud, appsec

Ensure that Managed identity provider is enabled for Azure Service Bus

## Response

Resource: azurerm_servicebus_namespace Arguments: identity resource "azurerm_servicebus_namespace" "example" { name = "example-namespace" # ... other configurations ... + identity { + type = "SystemAssigned" + } # ... other configurations ... }
