# Azure Service Bus Without Latest TLS Encryption misconfiguration detected in code

ID: appsec/appsec_azure_205
Severity: Medium
Tags: cortex-cloud, appsec

Ensure Azure Service Bus is using the latest version of TLS encryption

## Response

Resource: azurerm_servicebus_namespace Arguments: minimum_tls_version resource "azurerm_servicebus_namespace" "example" { name = "example-namespace" # ... other configurations ... + minimum_tls_version = "1.2" # ... other configurations ... }
