# Azure Service Bus with Public Network Access Enabled misconfiguration detected in code
RuleID: APPSEC_AZURE_204
Sev: MEDIUM
Cat: Public Exposure
Subcat: APIs
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-204

## Impact

Ensure 'public network access enabled' is set to 'False' for Azure Service Bus

## How to Fix

Resource: azurerm_servicebus_namespace Arguments: public_network_access_enabled resource "azurerm_servicebus_namespace" "example" { name = "example-namespace" # ... other configurations ... + public_network_access_enabled = false # ... other configurations ... }
