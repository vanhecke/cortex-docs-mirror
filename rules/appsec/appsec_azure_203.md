# Azure Service Bus with Local Authentication Enabled misconfiguration detected in code
RuleID: APPSEC_AZURE_203
Sev: LOW
Cat: IAM
Subcat: Authentication Policies
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-azure-203

## Impact

Ensure Azure Service Bus Local Authentication is disabled

## How to Fix

Resource: azurerm_servicebus_namespace Arguments: local_auth_enabled resource "azurerm_servicebus_namespace" "example" { name = "example-namespace" # ... other configurations ... + local_auth_enabled = false # ... other configurations ... }
