# Azure Service Bus Without Latest TLS Encryption misconfiguration detected in code
RuleID: APPSEC_AZURE_205
Sev: MEDIUM
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-205

## Impact

Ensure Azure Service Bus is using the latest version of TLS encryption

## How to Fix

Resource: azurerm_servicebus_namespace Arguments: minimum_tls_version resource "azurerm_servicebus_namespace" "example" { name = "example-namespace" # ... other configurations ... + minimum_tls_version = "1.2" # ... other configurations ... }
