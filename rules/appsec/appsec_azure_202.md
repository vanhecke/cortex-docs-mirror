# Azure Service Bus Without Managed Identity Provider misconfiguration detected in code
RuleID: APPSEC_AZURE_202
Sev: MEDIUM
Cat: IAM
Subcat: Authentication Policies
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-azure-202

## Impact

Ensure that Managed identity provider is enabled for Azure Service Bus

## How to Fix

Resource: azurerm_servicebus_namespace Arguments: identity resource "azurerm_servicebus_namespace" "example" { name = "example-namespace" # ... other configurations ... + identity { + type = "SystemAssigned" + } # ... other configurations ... }
